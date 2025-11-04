# 🚀 Technologies

La stack, **module par module** : le choix des dépendances est la traduction concrète de l'architecture.
Source de vérité : les `pom.xml` (parent à la racine, un par module).

[[Home]] > Technologies

---

## 📦 Stack globale

| Technologie | Version | Rôle |
|---|---|---|
| Java | 21 | Langage (records, `switch` à motifs, blocs de texte) |
| Spring Boot | 3.5.6 | Framework, **uniquement dans les adaptateurs et `application`** |
| Spring AI | 1.1.8 | Serveur MCP (`adapters-in-mcp`) |
| Spring Data MongoDB | (Boot) | Persistance (`adapters-out-bdd`) |
| Jakarta Validation | (Boot) | Contraintes sur les modèles du domain |
| Lombok | (Boot) | Réduction du code répétitif (`@Builder`, `@Getter`…) |
| MongoDB | version récente (exécution vérifiée avec 9.0) ; image `mongo:8.0.4` pour les tests | Base de données documentaire |
| Log4j2 | (Boot) | Journalisation (module `application`) |
| Maven | 3.6+ | Build multi-modules |
| JUnit 5, Mockito, AssertJ, Awaitility | (Boot) | Tests |
| Testcontainers | 2.0.5 | MongoDB jetable pour le test d'intégration |
| ArchUnit | 1.4.1 | Tests d'architecture |

Les versions sont centralisées dans le `pom.xml` racine (propriétés `spring-ai.version`, `testcontainers.version`, `archunit.version`).

---

## 🧩 Dépendances par module

| Module | Dépendances principales | À remarquer |
|---|---|---|
| `domain` | `jakarta.validation-api`, `slf4j-api`, Lombok (*provided*) | **Aucun Spring en compilation.** En test seulement : JUnit, Mockito, AssertJ et `spring-boot-starter-validation` (fournit l'implémentation du validateur Jakarta) |
| `adapters-in-rest` | `architecture-domain`, `spring-boot-starter-web`, `…-validation`, `swagger-annotations` | HTTP / Jackson / Tomcat |
| `adapters-in-listeners` | `architecture-domain`, `spring-context`, `slf4j-api` | `@EventListener`, `@Async` ; `awaitility` en test |
| `adapters-in-mcp` | `architecture-domain`, `spring-boot-starter-web`, `spring-ai-starter-mcp-server-webmvc`, `…-validation` | Serveur MCP en Streamable HTTP |
| `adapters-out-bdd` | `architecture-domain`, `spring-boot-starter-data-mongodb` | Seul module qui connaît MongoDB |
| `adapters-out-writers` | `architecture-domain`, `spring-context`, `spring-boot-starter-aop` | Aspect AspectJ de publication d'événements |
| `application` | **tous** les modules, `spring-boot-starter-log4j2`, `spring-boot-maven-plugin` | Seul module exécutable ; tests : Testcontainers, ArchUnit |

Chaque module interne ne dépend que de `architecture-domain` (jamais d'un autre adaptateur) : c'est exactement ce que vérifie
[[Regles-Architecture]].

> 💡 Le domain a besoin d'une *implémentation* du validateur Jakarta à l'exécution (`ConstraintValidatorStep` appelle
> `Validation.buildDefaultValidatorFactory()`). Il n'en embarque pas : elle arrive par les adaptateurs (`…-starter-validation`). À discuter :
> est-ce une dépendance cachée du domain ?

---

## 🔧 Points techniques utiles

### Du bean Spring au service du domain
Les classes du domain n'ont pas d'annotation Spring ; `ControllerConfiguration` (module `application`) les instancie et Spring injecte les ports.
Voir [[Architecture]].

### Événements asynchrones
`@EnableAsync` sur `ArchitectureApplication`, `@Async` sur les listeners. Sans configuration particulière, Spring Boot fournit un pool de threads par défaut.
Voir [[Evenements]].

### Configuration (`application/src/main/resources/application.properties`)

```properties
spring.application.name=architecture

# Serveur MCP Spring AI (transport HTTP Streamable)
spring.ai.mcp.server.name=architecture-mcp
spring.ai.mcp.server.version=0.0.1
spring.ai.mcp.server.type=SYNC
spring.ai.mcp.server.protocol=STREAMABLE
spring.ai.mcp.server.capabilities.prompt=true

# MongoDB
spring.data.mongodb.uri=mongodb://127.0.0.1:27017/architecture
```

Le port HTTP est celui par défaut de Spring Boot : **8080**.

### Build
- `mvn clean install` compile et teste les 7 modules, **y compris** `ArchitectureRulesTest`.
- Le `spring-boot-maven-plugin` est désactivé (`skip`) dans le parent et activé dans `application` seulement : les autres modules sont de
  simples bibliothèques.
- Le `pom.xml` racine déclare aussi un dépôt Maven d'entreprise (`dsp-artifacts…`) ; hors du réseau de l'entreprise, Maven se rabat
  sur Maven Central.

---

## 🛠️ Fonctionnalités Java 21 utilisées

| Fonctionnalité | Exemple |
|---|---|
| `record` | `MouvementCompteEvent` |
| `switch` à motifs | `RestControllerExceptionHandler` : `case ConflictException ignored -> HttpStatus.CONFLICT` |
| Blocs de texte | prompt `analyse-client`, JSON des tests |

---

[[Home]] | [[Architecture]] | [[Installation]]
