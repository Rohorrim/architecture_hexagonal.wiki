# ⚠️ Règles de l'Architecture Hexagonale

Les règles à respecter pour que l'architecture reste hexagonale, et **les tests automatiques qui les vérifient**.

[[Home]] > [[Architecture]] > Règles

---

## 🎯 Les 3 règles d'or

### 1️⃣ Le `domain` ne dépend de rien

Autorisé : JDK, `jakarta.validation`, `slf4j`, Lombok. Interdit : Spring, MongoDB, HTTP, et bien sûr tout adaptateur.

```java
// ✅ Classe Java ordinaire : instanciée à la main par le module application
public class ClientsService {
    protected ClientStorageProvider service;       // dépend du PORT, pas de MongoDB
}

// ❌ Interdit dans le domain
@Service                                           // pas d'annotation Spring
public class ClientsService { private ClientsBddService bdd; }   // pas de dépendance vers un adaptateur
```

### 2️⃣ Les adaptateurs dépendent du domain (via ses ports), jamais l'inverse

Le **port** est une interface *dans le domain* ; l'**adaptateur** l'implémente *dans son module*.

```java
// domain/.../clients/ClientStorageProvider.java          ← le besoin, exprimé par le métier
public interface ClientStorageProvider { Optional<Client> get(UUID identifier); Client save(Client client); /* … */ }

// adapters-out-bdd/.../clients/ClientsBddService.java    ← la réponse technique
@Service
public class ClientsBddService implements ClientStorageProvider { /* Spring Data MongoDB */ }
```

### 3️⃣ Les adaptateurs IN et OUT ne se connaissent pas

Un contrôleur ne reçoit **jamais** un `ClientsBddService` ni un `ClientRepository` : il reçoit un service métier.

```java
// ✅
public ClientsController(ClientsServiceValidator service) { … }
// ❌
public ClientsController(ClientsBddService bddService) { … }
```

Corollaire : les adaptateurs d'un même sens sont aussi indépendants entre eux (`adapters-in-rest` ne connaît pas
`adapters-in-mcp`).

---

## 🛡️ Ces règles sont testées : `ArchitectureRulesTest`

Énoncer une règle dans un wiki ne la fait pas respecter. Le module `application` contient
`application/src/test/java/com/wgt/imt/architecture/ArchitectureRulesTest.java`, écrit avec [ArchUnit](https://www.archunit.org/) :
il analyse le *bytecode* de tous les modules et **fait échouer le build** si une règle est violée.

| Test | Règle vérifiée |
|---|---|
| `domain_ne_depend_que_du_jdk_et_de_quelques_api_neutres` | le domain n'utilise que `java.*`, `jakarta.validation`, `slf4j`, Lombok |
| `domain_ne_connait_aucun_adaptateur` | aucun import de `rest`, `mcp`, `listeners`, `bdd`, `writers` depuis le domain |
| `domain_sans_annotation_spring` | pas de `@Component`/`@Service`/`@Repository`/`@Configuration` dans le domain |
| `adaptateurs_in_ne_dependent_pas_des_adaptateurs_out` | REST / MCP / listeners ↛ bdd / writers |
| `adaptateurs_out_ne_dependent_pas_des_adaptateurs_in` | bdd / writers ↛ REST / MCP / listeners |
| `rest_ne_depend_ni_du_mcp_ni_des_listeners` | adaptateurs IN indépendants |
| `mcp_ne_depend_pas_de_rest_ni_des_listeners` | adaptateurs IN indépendants |
| `bdd_et_writers_sont_independants` | adaptateurs OUT indépendants |
| `seul_l_adaptateur_bdd_connait_mongodb` | `org.springframework.data.mongodb` et `com.mongodb` uniquement dans `bdd` |
| `seuls_les_adaptateurs_rest_et_mcp_connaissent_spring_web` | Spring MVC / Servlet uniquement dans `rest` et `mcp` |

```bash
mvn -pl application -am test -Dtest=ArchitectureRulesTest -Dsurefire.failIfNoSpecifiedTests=false
```

Ils vivent dans `application` car c'est le seul module qui voit tous les autres.

### 🧪 Exercice : casser une règle pour voir le test échouer

1. Dans `adapters-in-rest/pom.xml`, ajoutez la dépendance `architecture-adapters-out-bdd`.
2. Dans `ClientsController`, injectez `ClientsBddService` à la place de `ClientsServiceValidator`.
3. Lancez la commande ci-dessus : `adaptateurs_in_ne_dependent_pas_des_adaptateurs_out` échoue et cite la classe fautive.
4. Annulez vos modifications.

Question : Maven aurait-il empêché l'étape 1 ? (Non : rien dans le POM n'interdit la dépendance. C'est pourquoi ArchUnit est utile.)

---

## 🚀 Le module `application` : seul point de composition

C'est le seul endroit qui connaît tous les modules. Il instancie les services du domain et laisse Spring brancher les ports :

```java
@Configuration
public class ControllerConfiguration {
    @Bean
    public ClientsServiceValidator clientsServiceValidator(final ClientStorageProvider clientStorageProvider) {
        return new ClientsServiceValidator(clientStorageProvider);
    }
    @Bean
    public ComptesServiceValidator comptesServiceValidator(final ClientStorageProvider clientStorageProvider) {
        return new ComptesServiceValidator(clientStorageProvider);
    }
}
```

---

## 📋 Checklist avant de committer

**`domain`**
- [ ] aucune annotation ni dépendance Spring / MongoDB / HTTP
- [ ] les besoins externes sont des **interfaces** (ports) définies ici

**Adaptateurs IN (`rest`, `listeners`, `mcp`)**
- [ ] ne dépendent que de `domain` (+ leur technologie)
- [ ] reçoivent des **services métier**, jamais un repository ni un adaptateur OUT
- [ ] convertissent DTO ↔ modèle métier ; le modèle métier ne sort pas tel quel dans l'API

**Adaptateurs OUT (`bdd`, `writers`)**
- [ ] ne dépendent que de `domain` (+ leur technologie)
- [ ] implémentent un port du domain (ou, pour `writers`, publient ce que le domain déclare)
- [ ] les entités de stockage ne sortent jamais de leur module (mappers)

**`application`**
- [ ] crée les beans des services du domain ; `ArchitectureRulesTest` passe

---

## 🎓 Exemple : ajouter l'envoi d'un e-mail à la création d'un client

1. **domain** — exprimer le besoin :
   ```java
   // domain/.../clients/WelcomeNotifier.java
   public interface WelcomeNotifier { void notify(Client client); }
   ```
   puis l'appeler depuis `ClientsService.create(...)` (le service reçoit le port dans son constructeur).
2. **nouvel adaptateur OUT** `adapters-out-email` : une classe `@Service implements WelcomeNotifier`, dépendant **uniquement** de `domain`.
3. **application** — passer le nouveau port au constructeur dans `ControllerConfiguration` et déclarer la dépendance Maven vers `adapters-out-email`.
4. **tests** — dans le domain, mocker `WelcomeNotifier` (aucun serveur SMTP) ; dans `ArchitectureRulesTest`, ajouter le package du
   nouveau module aux règles OUT.

### ❌ Contre-exemple : court-circuiter l'architecture

```java
@RestController
public class ClientsController {
    private final ClientRepository repository;                 // le contrôleur connaît MongoDB
    @PostMapping
    public void create(@RequestBody ClientInput input) {
        repository.save(new ClientEntity(/* … */));            // aucune validation métier
    }
}
```

Conséquences : validation métier contournée, impossible à tester sans MongoDB, remplacer la base oblige à réécrire le contrôleur.

---

## 📚 Ressources

- [Architecture Hexagonale — Alistair Cockburn](https://alistair.cockburn.us/hexagonal-architecture/)
- [ArchUnit — guide utilisateur](https://www.archunit.org/userguide/html/000_Index.html)

---

[[Home]] | [[Architecture]] | [[Design-Patterns]]
