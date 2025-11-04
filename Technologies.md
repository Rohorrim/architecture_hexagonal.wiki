# 🚀 Technologies & Architecture Modulaire

Cette page présente la stack technique utilisée dans le projet Architecture Bancaire et comment elle s'intègre dans l'architecture hexagonale.

[[Home]] > Technologies

---

## 📦 Stack Technique Globale

| Technologie | Version | Usage |
|------------|---------|-------|
| **Java** | 21 | Langage de programmation |
| **Spring Boot** | 3.5.6 | Framework applicatif (uniquement dans les adapters) |
| **Spring Data MongoDB** | - | Persistance NoSQL (adapters-out-bdd) |
| **Jakarta Validation** | - | Validation métier (domain) |
| **Spring Web** | - | REST API (adapters-in-rest) |
| **Spring Context** | - | Gestion événementielle (adapters-out-writers) |
| **Lombok** | - | Réduction boilerplate code (tous modules) |
| **MongoDB** | 7.0+ | Base de données NoSQL |
| **Maven** | 3.8+ | Build multi-module |

---

## 🎯 Répartition par Module

### Module : `domain`

**Philosophie** : Framework-agnostic, pur Java

| Dépendance | Usage |
|-----------|-------|
| `jakarta.validation-api` | Annotations de validation (`@NotNull`, `@Size`, etc.) |
| `lombok` | Génération de code (`@Builder`, `@Getter`, etc.) |

**Aucune dépendance Spring !** Le domain doit rester pur pour être :
- Testable sans Spring
- Réutilisable dans n'importe quel contexte (batch, desktop, serverless)
- Indépendant des frameworks

```xml
<dependencies>
    <dependency>
        <groupId>jakarta.validation</groupId>
        <artifactId>jakarta.validation-api</artifactId>
    </dependency>
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

---

### Module : `adapters-in-rest`

**Responsabilité** : Exposition HTTP REST

| Dépendance | Usage |
|-----------|-------|
| `architecture-domain` | Accès aux services métier et modèles |
| `spring-boot-starter-web` | Contrôleurs REST, Jackson, Tomcat |
| `spring-boot-starter-validation` | Validation des DTOs |

```xml
<dependencies>
    <dependency>
        <groupId>com.wgt.imt</groupId>
        <artifactId>architecture-domain</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>
</dependencies>
```

**Technologies clés** :
- **Spring MVC** : `@RestController`, `@GetMapping`, `@PostMapping`
- **Jackson** : Sérialisation/Désérialisation JSON automatique
- **Tomcat** : Serveur web embarqué
- **Bean Validation** : Validation des DTOs avant traitement

---

### Module : `adapters-in-listeners`

**Responsabilité** : Écoute des événements asynchrones

| Dépendance | Usage |
|-----------|-------|
| `architecture-domain` | Services métier |
| `architecture-adapters-out-writers` | Modèle d'événement partagé |
| `spring-context` | `ApplicationListener`, `@Async` |

```xml
<dependencies>
    <dependency>
        <groupId>com.wgt.imt</groupId>
        <artifactId>architecture-domain</artifactId>
    </dependency>
    <dependency>
        <groupId>com.wgt.imt</groupId>
        <artifactId>architecture-adapters-out-writers</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-context</artifactId>
    </dependency>
</dependencies>
```

**Technologies clés** :
- **Spring Events** : Pattern Observer natif de Spring
- **@Async** : Traitement asynchrone des événements
- **ApplicationListener** : Interface pour écouter les événements

---

### Module : `adapters-out-bdd`

**Responsabilité** : Persistance MongoDB

| Dépendance | Usage |
|-----------|-------|
| `architecture-domain` | Implémentation des Ports (interfaces) |
| `spring-boot-starter-data-mongodb` | Repository, Entities, Mappers |

```xml
<dependencies>
    <dependency>
        <groupId>com.wgt.imt</groupId>
        <artifactId>architecture-domain</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-mongodb</artifactId>
    </dependency>
</dependencies>
```

**Technologies clés** :
- **Spring Data MongoDB** : Abstraction de MongoDB
- **MongoRepository** : Requêtes automatiques (`findById`, `save`, etc.)
- **@Document** : Mapping objet-document
- **Mappers** : Conversion Entity ↔ Model métier

---

### Module : `adapters-out-writers`

**Responsabilité** : Publication d'événements

| Dépendance | Usage |
|-----------|-------|
| `architecture-domain` | Implémentation des Ports |
| `spring-context` | `ApplicationEventPublisher` |

```xml
<dependencies>
    <dependency>
        <groupId>com.wgt.imt</groupId>
        <artifactId>architecture-domain</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-context</artifactId>
    </dependency>
</dependencies>
```

**Technologies clés** :
- **ApplicationEventPublisher** : Publication d'événements Spring
- **ApplicationEvent** : Classe de base pour les événements

---

### Module : `application`

**Responsabilité** : Composition et démarrage

| Dépendance | Usage |
|-----------|-------|
| Tous les modules | Agrégation complète |
| `spring-boot-starter` | Démarrage Spring Boot |

```xml
<dependencies>
    <!-- Tous les modules internes -->
    <dependency>
        <groupId>com.wgt.imt</groupId>
        <artifactId>architecture-domain</artifactId>
    </dependency>
    <dependency>
        <groupId>com.wgt.imt</groupId>
        <artifactId>architecture-adapters-in-rest</artifactId>
    </dependency>
    <dependency>
        <groupId>com.wgt.imt</groupId>
        <artifactId>architecture-adapters-in-listeners</artifactId>
    </dependency>
    <dependency>
        <groupId>com.wgt.imt</groupId>
        <artifactId>architecture-adapters-out-bdd</artifactId>
    </dependency>
    <dependency>
        <groupId>com.wgt.imt</groupId>
        <artifactId>architecture-adapters-out-writers</artifactId>
    </dependency>
</dependencies>
```

**Technologies clés** :
- **@SpringBootApplication** : Point d'entrée
- **@Configuration** : Création des Beans métier
- **Spring Dependency Injection** : Assemblage automatique

---

## 🔧 Outils de Build et Qualité

### Maven Multi-Module

Le projet utilise un POM parent pour gérer les versions :

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.5.6</version>
</parent>

<packaging>pom</packaging>

<modules>
    <module>domain</module>
    <module>adapters-in-rest</module>
    <module>adapters-in-listeners</module>
    <module>adapters-out-bdd</module>
    <module>adapters-out-writers</module>
    <module>application</module>
</modules>
```

**Avantages** :
- Versions centralisées
- Build de tous les modules : `mvn clean install`
- Gestion cohérente des dépendances

---

## 🎯 Principes Techniques Appliqués

### 1. Dependency Inversion via Spring

Spring injecte automatiquement les implémentations :

```java
@Configuration
public class ControllerConfiguration {
    
    @Bean
    public ClientsServiceValidator clientsServiceValidator(
            ClientStorageProvider provider) {  // ← Spring trouve ClientsBddService
        return new ClientsServiceValidator(provider);
    }
}
```

### 2. Framework-Agnostic Domain

Le domain ne connaît pas Spring :

```java
// ✅ Domain : Classe POJO simple
public class ClientsService {
    private final ClientStorageProvider storage;
    
    public ClientsService(ClientStorageProvider storage) {
        this.storage = storage;
    }
}
```

### 3. Event-Driven avec Spring Events

Communication asynchrone découplée :

```java
// Publication (adapters-out-writers)
@Service
public class MouvementCompteEventPublisher implements MouvementCompteProvider {
    private final ApplicationEventPublisher publisher;
    
    public void accept(UUID clientId, Compte compte) {
        publisher.publishEvent(new MouvementCompteEvent(this, clientId, compte.getIdentifier()));
    }
}

// Écoute (adapters-in-listeners)
@Service
public class MouvementCompteEventListener implements ApplicationListener<MouvementCompteEvent> {
    @Async
    public void onApplicationEvent(MouvementCompteEvent event) {
        // Traitement asynchrone
    }
}
```

---

## 📚 Voir Aussi

- [[Architecture]] - Description de l'architecture hexagonale
- [[Design-Patterns]] - Patterns utilisés
- [[Installation]] - Guide d'installation

---

[[Home]] | [[Architecture]]
- Mapping objet-document automatique
- Requêtes dérivées des noms de méthodes

### Spring Boot Starter Validation

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

**Utilisation :**
- Validation avec Jakarta Bean Validation
- Annotations `@NotNull`, `@Pattern`, etc.
- Validation automatique des DTOs
- Messages d'erreur personnalisés

### Lombok

```xml
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <optional>true</optional>
</dependency>
```

**Utilisation :**
- `@Getter` / `@Setter` : génération automatique
- `@Builder` : pattern Builder
- `@AllArgsConstructor` / `@NoArgsConstructor`
- `@ToString`, `@EqualsAndHashCode`
- Réduction significative du code boilerplate

### Spring Boot Starter Test

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

**Utilisation :**
- JUnit 5 pour les tests unitaires
- Mockito pour les mocks
- AssertJ pour les assertions
- Spring Test pour les tests d'intégration

## Technologies par couche

### Couche Interface (REST)

| Technologie | Usage |
|------------|-------|
| **Spring Web MVC** | Contrôleurs REST |
| **Jackson** | Sérialisation/désérialisation JSON |
| **Jakarta Validation** | Validation des DTOs |
| **Spring Events** | Event listeners |

**Annotations principales :**
- `@RestController` : définit un contrôleur REST
- `@RequestMapping` : mapping des routes
- `@GetMapping`, `@PostMapping`, `@PatchMapping`, `@DeleteMapping`
- `@RequestBody`, `@PathVariable`
- `@ResponseStatus`

### Couche Business

| Technologie | Usage |
|------------|-------|
| **Spring Core** | Injection de dépendances |
| **Jakarta Validation** | Annotations de validation |
| **Lombok** | Réduction du boilerplate |
| **Java Streams** | Manipulation de collections |

**Annotations principales :**
- `@Service` : marque un service métier
- `@Component` : composant Spring
- `@NotNull`, `@Pattern` : validation
- `@Builder`, `@Getter` : Lombok

### Couche Infrastructure

| Technologie | Usage |
|------------|-------|
| **Spring Data MongoDB** | Accès aux données |
| **MongoDB Driver** | Communication avec MongoDB |
| **Spring Events** | Publication d'événements |
| **Spring Async** | Traitement asynchrone |

**Annotations principales :**
- `@Repository` : repository Spring Data
- `@Document` : entité MongoDB
- `@Id`, `@Field` : mapping MongoDB
- `@EventListener` : écoute d'événements
- `@Async` : méthode asynchrone

## Configuration Spring Boot

### application.properties

```properties
# Configuration MongoDB
spring.data.mongodb.uri=mongodb://localhost:27017/architecture
spring.data.mongodb.database=architecture

# Configuration serveur
server.port=8080

# Configuration événements asynchrones
spring.task.execution.pool.core-size=2
spring.task.execution.pool.max-size=5
spring.task.execution.pool.queue-capacity=500
spring.task.execution.thread-name-prefix=async-
```

### Classe principale

```java
@SpringBootApplication
@EnableAsync
public class ArchitectureApplication {
    public static void main(String[] args) {
        SpringApplication.run(ArchitectureApplication.class, args);
    }
}
```

**Annotations :**
- `@SpringBootApplication` : active l'auto-configuration Spring Boot
- `@EnableAsync` : active le support asynchrone

## Outils de développement

### Maven

Gestionnaire de dépendances et build tool.

**Commandes principales :**
```bash
mvnw clean install      # Compile et installe
mvnw spring-boot:run    # Lance l'application
mvnw test               # Lance les tests
mvnw package            # Crée le JAR
```

### Lombok

Configuration dans `lombok.config` :
```properties
lombok.addLombokGeneratedAnnotation = true
```

**Configuration IDE :**
- IntelliJ IDEA : installer le plugin Lombok
- Enable annotation processing

### MongoDB

Base de données NoSQL orientée documents.

**Avantages pour le projet :**
- Schema flexible (pas de migration)
- Performance sur les lectures
- Facilité de développement
- Support natif des collections

## Versions Java

Le projet utilise **Java 21** avec les fonctionnalités modernes :

- **Records** : pour les DTOs immuables
- **Pattern Matching** : pour les switch expressions
- **Text Blocks** : pour les chaînes multi-lignes
- **Sealed Classes** : pour le contrôle d'héritage
- **Virtual Threads** : support des threads légers

## Bonnes pratiques

### Dépendances

✅ Utiliser les starters Spring Boot  
✅ Éviter les dépendances en conflit  
✅ Maintenir les versions à jour  
✅ Utiliser `<scope>` approprié (test, runtime)

### Configuration

✅ Externaliser la configuration  
✅ Utiliser des profils Spring (`dev`, `prod`)  
✅ Ne jamais commiter les secrets  
✅ Documenter les propriétés

### Code

✅ Utiliser Lombok avec modération  
✅ Préférer l'immutabilité (`final`)  
✅ Utiliser les annotations Spring appropriées  
✅ Gérer les exceptions correctement

## Voir aussi

- [[Architecture]] - Architecture du projet
- [[Installation]] - Guide d'installation
- [[API-REST]] - Documentation de l'API

---

[[Home]] | ← [[Architecture]] | [[Installation]] →

