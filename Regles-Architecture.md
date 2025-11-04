# ⚠️ Règles de l'Architecture Hexagonale

Ce document liste les règles strictes à respecter dans le projet pour maintenir une architecture hexagonale pure.

[[Home]] > [[Architecture]] > Règles

---

## 🎯 Les 3 Règles d'Or

### 1️⃣ Le Domain ne dépend de RIEN

**✅ AUTORISÉ dans le domain** :
- Jakarta Validation API
- Lombok (génération de code)
- Java standard library

**❌ INTERDIT dans le domain** :
```xml
<!-- ❌ PAS DE SPRING dans domain/pom.xml -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter</artifactId>
</dependency>

<!-- ❌ PAS DE MONGO dans domain/pom.xml -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-mongodb</artifactId>
</dependency>
```

```java
// ❌ PAS D'ANNOTATIONS SPRING dans le domain
@Service  // NON !
@Component  // NON !
@Repository  // NON !
public class ClientsService { ... }

// ✅ Classe POJO simple
public class ClientsService {
    private final ClientStorageProvider storage;
    
    public ClientsService(ClientStorageProvider storage) {
        this.storage = storage;
    }
}
```

---

### 2️⃣ Les Adapters dépendent du Domain (via Ports)

**Structure correcte** :

```
domain/
└── business/
    └── clients/
        ├── ClientsService.java           ← Service métier
        └── ClientStorageProvider.java    ← PORT (interface)

adapters-out-bdd/
└── bdd/
    └── clients/
        └── ClientsBddService.java        ← Implémente ClientStorageProvider
```

**Code** :

```java
// ✅ BON : Port défini dans le domain
// domain/business/clients/ClientStorageProvider.java
public interface ClientStorageProvider {
    Client save(Client client);
    Optional<Client> get(UUID id);
}

// ✅ BON : Adapter implémente le port
// adapters-out-bdd/bdd/clients/ClientsBddService.java
@Service
public class ClientsBddService implements ClientStorageProvider {
    @Override
    public Client save(Client client) {
        // Logique MongoDB
    }
}
```

**❌ MAUVAIS : Service directement dans l'adapter**

```java
// ❌ NON : Le domain ne doit PAS dépendre de l'adapter
// domain/business/clients/ClientsService.java
public class ClientsService {
    private final ClientsBddService service;  // NON !
}
```

---

### 3️⃣ Les Adapters IN et OUT ne se connaissent PAS

**Dépendances Maven correctes** :

```xml
<!-- ✅ BON : adapters-in-rest/pom.xml -->
<dependencies>
    <dependency>
        <groupId>com.wgt.imt</groupId>
        <artifactId>architecture-domain</artifactId>  ← Seulement domain
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
</dependencies>
```

```xml
<!-- ❌ INTERDIT : adapters-in-rest/pom.xml -->
<dependencies>
    <dependency>
        <groupId>com.wgt.imt</groupId>
        <artifactId>architecture-adapters-out-bdd</artifactId>  ← NON !!!
    </dependency>
</dependencies>
```

**Injection de dépendances correcte** :

```java
// ✅ BON : Le contrôleur reçoit le service métier
@RestController
public class ClientsController {
    private final ClientsServiceValidator service;
    
    public ClientsController(ClientsServiceValidator service) {
        this.service = service;
    }
}
```

```java
// ❌ MAUVAIS : Le contrôleur reçoit directement l'adapter-out
@RestController
public class ClientsController {
    private final ClientsBddService bddService;  // NON !
    
    public ClientsController(ClientsBddService bddService) {
        this.bddService = bddService;
    }
}
```

---

## 🚀 Le Module Application : Point de Composition

**Rôle** : Le module `application` est le SEUL endroit où tout s'assemble.

### Configuration des Beans

```java
// application/config/ControllerConfiguration.java
@Configuration
public class ControllerConfiguration {
    
    // ✅ C'est ICI qu'on crée les services métier
    @Bean
    public ClientsServiceValidator clientsServiceValidator(
            ClientStorageProvider clientStorageProvider) {  // ← Spring injecte l'implémentation
        return new ClientsServiceValidator(clientStorageProvider);
    }
}
```

**Comment ça marche ?** :

1. Spring détecte `ClientsBddService` (qui a `@Service`)
2. Spring voit qu'il implémente `ClientStorageProvider`
3. Spring l'injecte automatiquement dans la méthode `@Bean`
4. Le service métier reçoit l'implémentation sans la connaître !

---

## 📋 Checklist de Validation

Avant de committer, vérifiez :

### ✅ Module `domain`

- [ ] Aucune annotation Spring (`@Service`, `@Component`, etc.)
- [ ] Aucune dépendance Spring dans `pom.xml`
- [ ] Aucune dépendance MongoDB/JPA/HTTP
- [ ] Seulement Jakarta Validation et Lombok
- [ ] Les Ports (interfaces) sont bien définis

### ✅ Module `adapters-in-rest`

- [ ] Dépend UNIQUEMENT de `domain` (pas des adapters-out)
- [ ] Les contrôleurs injectent des services métier (pas des BddService)
- [ ] Conversion DTO ↔ Model métier

### ✅ Module `adapters-in-listeners`

- [ ] Dépend de `domain`
- [ ] Peut dépendre de `adapters-out-writers` pour partager les events

### ✅ Module `adapters-out-bdd`

- [ ] Dépend UNIQUEMENT de `domain`
- [ ] Implémente les Ports définis dans `domain`
- [ ] Contient `@Service` pour être détecté par Spring

### ✅ Module `adapters-out-writers`

- [ ] Dépend UNIQUEMENT de `domain`
- [ ] Implémente les Ports définis dans `domain`

### ✅ Module `application`

- [ ] Dépend de TOUS les modules
- [ ] Contient `@Configuration` pour créer les Beans
- [ ] Contient la classe `@SpringBootApplication`

---

## 🎓 Exemples Concrets

### ✅ CORRECT : Ajout d'une nouvelle fonctionnalité

**Besoin** : Envoyer un email quand un client est créé.

**Étapes** :

1. **Domain** : Créer le Port
```java
// domain/business/clients/EmailProvider.java
public interface EmailProvider {
    void sendWelcomeEmail(Client client);
}
```

2. **Adapter-out** : Implémenter
```java
// adapters-out-email/email/EmailService.java
@Service
public class EmailService implements EmailProvider {
    @Override
    public void sendWelcomeEmail(Client client) {
        // Logique d'envoi email
    }
}
```

3. **Application** : Configurer
```java
// application/config/ControllerConfiguration.java
@Bean
public ClientsServiceValidator clientsServiceValidator(
        ClientStorageProvider storage,
        EmailProvider emailProvider) {  // ← Ajout du nouveau port
    return new ClientsServiceValidator(storage, emailProvider);
}
```

### ❌ INCORRECT : Court-circuiter l'architecture

```java
// ❌ NON : Appeler directement MongoDB depuis le contrôleur
@RestController
public class ClientsController {
    private final ClientRepository repository;  // NON !
    
    @PostMapping
    public void create(@RequestBody ClientInput input) {
        repository.save(new ClientEntity(...));  // NON !
    }
}
```

**Pourquoi c'est mal ?**
- Le contrôleur connaît MongoDB
- Pas de validation métier
- Impossible de tester sans MongoDB
- Couplage fort

---

## 🛡️ Protection via ArchUnit (Optionnel)

Vous pouvez ajouter des tests automatiques pour vérifier l'architecture :

```java
@Test
public void domainShouldNotDependOnSpring() {
    noClasses()
        .that().resideInAPackage("..domain..")
        .should().dependOnClassesThat().resideInAPackage("org.springframework..")
        .check(classes);
}

@Test
public void adaptersInShouldNotDependOnAdaptersOut() {
    noClasses()
        .that().resideInAPackage("..adapters.in..")
        .should().dependOnClassesThat().resideInAPackage("..adapters.out..")
        .check(classes);
}
```

---

## 📚 Ressources

- [Architecture Hexagonale - Alistair Cockburn](https://alistair.cockburn.us/hexagonal-architecture/)
- [Domain-Driven Design - Eric Evans](https://www.domainlanguage.com/ddd/)
- [Clean Architecture - Robert C. Martin](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)

---

[[Home]] | [[Architecture]] | [[Design-Patterns]]

