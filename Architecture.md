# 🏗️ Architecture Hexagonale (Ports & Adapters)

Cette page décrit l'architecture hexagonale du projet Architecture Bancaire, également connue sous le nom de **Ports & Adapters**.

[[Home]] > Architecture

---

## 🎯 Qu'est-ce que l'Architecture Hexagonale ?

L'architecture hexagonale, proposée par Alistair Cockburn, vise à créer des applications **découplées des technologies externes**. Le cœur métier (domain) est au centre, et les adaptateurs permettent de communiquer avec l'extérieur.

### Principes Fondamentaux

1. **Le Domain ne dépend de RIEN** (pas de framework, pas de base de données)
2. **Les Adapters dépendent du Domain via des Ports (interfaces)**
3. **Les Adapters IN et OUT ne se connaissent PAS entre eux**
4. **L'Application assemble tous les composants via l'injection de dépendances**

---

## 🏛️ Architecture Modulaire Maven

Le projet est divisé en **6 modules Maven** pour une séparation stricte des responsabilités :

```
┌─────────────────────────────────────────────────────────────────────┐
│                         MODULE : application                        │
│                    (Composition & Démarrage Spring)                 │
│  - ArchitectureApplication.java                                     │
│  - ControllerConfiguration.java  ← Assemble tous les composants     │
└────────────┬────────────────────────────────────────┬───────────────┘
             │                                        │
             │                                        │
    ┌────────▼────────┐                     ┌─────────▼─────────┐
    │  ADAPTERS IN    │                     │   ADAPTERS OUT    │
    │   (Primaires)   │                     │  (Secondaires)    │
    └─────────────────┘                     └───────────────────┘
             │                                        │
             │                                        │
┌────────────▼──────────────┐          ┌─────────────▼──────────────┐
│ adapters-in-rest          │          │ adapters-out-bdd           │
│ - ClientsController       │          │ - ClientsBddService        │
│ - ComptesController       │          │ - ClientRepository         │
│ - DTO Input/Output        │          │ - Entities & Mappers       │
│                           │          │                            │
│ ⚠️ Dépend SEULEMENT       │          │ ⚠️ Implémente les Ports    │
│    du domain              │          │    définis dans domain     │
└───────────────────────────┘          └────────────────────────────┘
             │                                        │
┌────────────▼──────────────┐          ┌─────────────▼──────────────┐
│ adapters-in-listeners     │          │ adapters-out-writers       │
│ - Event Listeners         │          │ - Event Publishers         │
│ - Traitement asynchrone   │          │ - Spring Events            │
└───────────────────────────┘          └────────────────────────────┘
             │                                        │
             │                                        │
             └────────────┬───────────────────────────┘
                          │
                 ┌────────▼────────┐
                 │     DOMAIN      │
                 │  (Cœur Métier)  │
                 │                 │
                 │  🎯 PAS DE      │
                 │     SPRING !    │
                 └─────────────────┘
                          │
        ┌─────────────────┼─────────────────┐
        │                 │                 │
   ┌────▼────┐      ┌────▼────┐      ┌────▼────┐
   │ MODELS  │      │  PORTS  │      │ SERVICES│
   │         │      │(Interfaces)     │         │
   │ Client  │      │ClientStorage    │Clients  │
   │ Compte  │      │Provider         │Service  │
   └─────────┘      │Mouvement        │Comptes  │
                    │CompteProvider   │Service  │
                    └─────────┘       └─────────┘
```

### Flux de Dépendances Maven

```
adapters-in-rest ────────┐
                         │
adapters-in-listeners ───┼────► domain ◄────┬─── adapters-out-bdd
                         │                   │
                         │                   └─── adapters-out-writers
                         │                               ▲
                         └───────────────────────────────┘
                                     │
                              application
                    (agrège tout et démarre)
```

**Règle d'or** : Toutes les flèches pointent vers le `domain` !

---

## 📦 Description des Modules

### 🎯 Module : `domain` (Cœur Métier)

**Responsabilité** : Contient TOUTE la logique métier, les modèles et les règles de validation.

**Caractéristiques** :
- ✅ **AUCUNE dépendance Spring** (framework-agnostic)
- ✅ Seulement Jakarta Validation et Lombok
- ✅ Définit les **Ports** (interfaces) pour communiquer avec l'extérieur
- ✅ Contient les modèles métier (`Client`, `Compte`)
- ✅ Contient les services métier (`ClientsService`, `ComptesService`)
- ✅ Contient les validateurs métier (Chain of Responsibility)

**Structure** :
```
domain/
└── src/main/java/
    └── com.wgt.imt.architecture.business/
        ├── clients/
        │   ├── model/
        │   │   └── Client.java
        │   ├── validators/
        │   │   ├── ClientAlreadyExistValidatorStep.java
        │   │   └── ClientGenreValidatorStep.java
        │   ├── ClientsService.java
        │   ├── ClientsServiceValidator.java
        │   └── ClientStorageProvider.java  ← PORT (interface)
        │
        ├── comptes/
        │   ├── model/
        │   │   └── Compte.java
        │   ├── validators/
        │   ├── ComptesService.java
        │   ├── ComptesServiceValidator.java
        │   └── MouvementCompteProvider.java  ← PORT (interface)
        │
        └── common/
            ├── exception/
            │   ├── ImtException.java
            │   ├── NotFoundException.java
            │   ├── BadRequestException.java
            │   └── ConflictException.java
            ├── model/
            │   ├── GenreEnum.java
            │   ├── TypeCompteEnum.java
            │   └── ValidatorResult.java
            ├── validators/
            │   ├── AbstractValidatorStep.java
            │   └── ConstraintValidatorStep.java
            └── utils/
                └── CollectionImtUtils.java
```

**Dépendances Maven** :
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

### 🔌 Module : `adapters-in-rest` (Adaptateur Primaire)

**Responsabilité** : Expose l'application via des endpoints HTTP REST.

**Caractéristiques** :
- ✅ Contient les contrôleurs REST Spring (`@RestController`)
- ✅ Gère la conversion DTO ↔ Model métier
- ✅ Gère les erreurs HTTP via `@ControllerAdvice`
- ⚠️ **NE DÉPEND QUE DU `domain`** (pas des adapters-out)

**Structure** :
```
adapters-in-rest/
└── src/main/java/
    └── com.wgt.imt.architecture.rest/
        ├── clients/
        │   ├── ClientsController.java
        │   └── model/
        │       ├── input/
        │       │   ├── ClientInput.java
        │       │   └── ClientUpdateInput.java
        │       └── output/
        │           └── ClientOutput.java
        │
        ├── comptes/
        │   ├── ComptesController.java
        │   └── model/
        │       ├── input/
        │       │   ├── CompteInput.java
        │       │   └── CompteUpdateInput.java
        │       └── output/
        │           └── ComptesOutput.java
        │
        └── common/
            ├── ControllerExceptionHandler.java
            └── model/
                ├── input/
                │   ├── AbstractInput.java
                │   ├── AbstractUpdateInput.java
                │   └── UpdatableProperty.java
                └── output/
                    ├── AbstractOutput.java
                    └── ExceptionOutput.java
```

**Dépendances Maven** :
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

---

### 📡 Module : `adapters-in-listeners` (Adaptateur Primaire)

**Responsabilité** : Écoute les événements métier et déclenche des actions asynchrones.

**Caractéristiques** :
- ✅ Traitement asynchrone des événements avec `@Async`
- ✅ Applique les agios automatiquement en cas de mouvement de compte
- ✅ Pattern Observer avec Spring Events

**Structure** :
```
adapters-in-listeners/
└── src/main/java/
    └── com.wgt.imt.architecture.listeners/
        └── comptes/
            └── MouvementCompteEventListener.java
```

**⚠️ Cas particulier** : Dépend de `adapters-out-writers` pour partager le modèle d'événement (`MouvementCompteEvent`). C'est acceptable car c'est un **contrat technique partagé** entre le publisher et le listener.

**Dépendances Maven** :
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

---

### 💾 Module : `adapters-out-bdd` (Adaptateur Secondaire)

**Responsabilité** : Implémente la persistance des données avec MongoDB.

**Caractéristiques** :
- ✅ Implémente `ClientStorageProvider` (Port défini dans domain)
- ✅ Contient les Repositories Spring Data MongoDB
- ✅ Mappers pour convertir Entity ↔ Model métier
- ✅ Gère la persistance complète (clients + comptes imbriqués)

**Structure** :
```
adapters-out-bdd/
└── src/main/java/
    └── com.wgt.imt.architecture.bdd/
        ├── clients/
        │   ├── ClientsBddService.java  ← Implémente ClientStorageProvider
        │   └── repositories/
        │       ├── ClientRepository.java
        │       ├── entities/
        │       │   ├── ClientEntity.java
        │       │   └── CompteEntity.java
        │       └── mappers/
        │           ├── ClientBddMapper.java
        │           └── CompteBddMapper.java
        │
        └── common/
            └── model/
                └── mappers/
                    └── AbstractBddMapper.java
```

**Dépendances Maven** :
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

---

### 📤 Module : `adapters-out-writers` (Adaptateur Secondaire)

**Responsabilité** : Publie des événements métier vers le système d'information.

**Caractéristiques** :
- ✅ Implémente `MouvementCompteProvider` (Port défini dans domain)
- ✅ Utilise Spring Events (`ApplicationEventPublisher`)
- ✅ Communication asynchrone découplée

**Structure** :
```
adapters-out-writers/
└── src/main/java/
    └── com.wgt.imt.architecture.writers/
        └── comptes/
            ├── MouvementCompteEventPublisher.java  ← Implémente MouvementCompteProvider
            └── model/
                └── MouvementCompteEvent.java
```

**Dépendances Maven** :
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

---

### 🚀 Module : `application` (Composition)

**Responsabilité** : Assemble tous les composants et démarre l'application Spring Boot.

**Caractéristiques** :
- ✅ Contient la classe principale `@SpringBootApplication`
- ✅ **`ControllerConfiguration.java`** : Crée les Beans des services métier
- ✅ C'est ICI que les Ports sont connectés aux Adapters via Spring DI

**Structure** :
```
application/
└── src/main/java/
    └── com.wgt.imt.architecture/
        ├── ArchitectureApplication.java
        └── config/
            └── ControllerConfiguration.java
```

**Exemple de Configuration** :
```java
@Configuration
public class ControllerConfiguration {
    
    /**
     * Crée le bean du service de gestion des clients avec validation.
     * Spring injecte automatiquement l'implémentation de ClientStorageProvider.
     */
    @Bean
    public ClientsServiceValidator clientsServiceValidator(
            ClientStorageProvider clientStorageProvider) {
        return new ClientsServiceValidator(clientStorageProvider);
    }
    
    /**
     * Crée le bean du service de gestion des comptes avec validation.
     */
    @Bean
    public ComptesServiceValidator comptesServiceValidator(
            ClientStorageProvider clientStorageProvider,
            MouvementCompteProvider mouvementCompteProvider) {
        return new ComptesServiceValidator(clientStorageProvider, mouvementCompteProvider);
    }
}
```

**Dépendances Maven** : Agrège TOUS les modules
```xml
<dependencies>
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

---

## 🔑 Les Ports (Interfaces) - Le Cœur de l'Hexagonale

Les **Ports** sont des interfaces définies dans le `domain` qui décrivent les besoins du métier sans connaître les détails techniques.

### Port Sortant : `ClientStorageProvider`

Défini dans `domain`, implémenté dans `adapters-out-bdd`.

```java
// domain/business/clients/ClientStorageProvider.java
public interface ClientStorageProvider {
    boolean exist(UUID identifier);
    Collection<Client> getAll();
    Optional<Client> get(UUID identifier);
    Client save(Client client);
    void delete(UUID identifier);
}
```

**Implémentation** :
```java
// adapters-out-bdd/bdd/clients/ClientsBddService.java
@Service
public class ClientsBddService implements ClientStorageProvider {
    private ClientRepository repository;
    private ClientBddMapper mapper;
    
    @Override
    public Client save(Client client) {
        return mapper.from(
            repository.save(mapper.to(client))
        );
    }
    
    @Override
    public Optional<Client> get(UUID identifier) {
        return Optional.ofNullable(identifier)
                .map(UUID::toString)
                .flatMap(repository::findById)
                .map(mapper::from);
    }
    // ... autres méthodes
}
```

### Port Sortant : `MouvementCompteProvider`

Défini dans `domain`, implémenté dans `adapters-out-writers`.

```java
// domain/business/comptes/MouvementCompteProvider.java
public interface MouvementCompteProvider {
    void accept(UUID clientIdentifier, Compte compte);
}
```

**Implémentation** :
```java
// adapters-out-writers/writers/comptes/MouvementCompteEventPublisher.java
@Service
public class MouvementCompteEventPublisher implements MouvementCompteProvider {
    private final ApplicationEventPublisher publisher;
    
    @Override
    public void accept(UUID clientIdentifier, Compte compte) {
        publisher.publishEvent(
            new MouvementCompteEvent(this, clientIdentifier, compte.getIdentifier())
        );
    }
}
```

---

## 🎯 Principes SOLID Appliqués

### Single Responsibility (S)
Chaque module a une seule responsabilité :
- **domain** : Logique métier uniquement
- **adapters-in-rest** : Exposition HTTP uniquement
- **adapters-out-bdd** : Persistance uniquement

### Open/Closed (O)
- Ajout de nouveaux adaptateurs sans modifier le domain
- Ajout de nouveaux validateurs via Chain of Responsibility
- Extension possible sans modification du code existant

### Liskov Substitution (L)
- Tous les validateurs héritent de `AbstractValidatorStep` et sont substituables
- Tous les services de stockage implémentent `ClientStorageProvider`
- Les implémentations respectent les contrats des interfaces

### Interface Segregation (I)
- Ports spécifiques par domaine : `ClientStorageProvider`, `MouvementCompteProvider`
- Pas d'interface monolithique ou "god interface"
- Chaque interface a un rôle précis et limité

### Dependency Inversion (D)
- Le domain définit les interfaces (Ports)
- Les adapters dépendent des abstractions, pas des implémentations concrètes
- L'injection de dépendances se fait via `ControllerConfiguration`

---

## 🎓 Cas d'Usage : Création d'un Client

Voici le flux complet d'une requête HTTP de création de client :

```
┌──────────┐
│ POSTMAN  │ POST /api/imt/v1/clients
└─────┬────┘
      │
      ▼
┌──────────────────────────────────────────┐
│ adapters-in-rest                         │
│ ClientsController.create()               │
│  - Reçoit ClientInput (DTO)              │
│  - Convertit en Client (Model métier)    │
└────┬─────────────────────────────────────┘
     │
     │ clientsServiceValidator.create(client)
     ▼
┌──────────────────────────────────────────┐
│ domain                                   │
│ ClientsServiceValidator.create()         │
│  - Validation métier (Chain of Resp.)    │
│    • ConstraintValidatorStep             │
│    • ClientAlreadyExistValidatorStep     │
│    • ClientGenreValidatorStep            │
│  - Appelle ClientsService.create()       │
│  - Utilise le PORT ClientStorageProvider │
└────┬─────────────────────────────────────┘
     │
     │ clientStorageProvider.save(client)
     ▼
┌──────────────────────────────────────────┐
│ adapters-out-bdd                         │
│ ClientsBddService.save()                 │
│  - Implémente ClientStorageProvider      │
│  - Convertit Client → ClientEntity       │
│  - Sauvegarde avec ClientRepository      │
│  - Retourne Client                       │
└────┬─────────────────────────────────────┘
     │
     ▼
┌──────────┐
│ MongoDB  │
└──────────┘
```

**Points clés** :
1. Le contrôleur ne connaît que le service métier
2. Le service métier ne connaît que le port (interface)
3. L'implémentation MongoDB est complètement cachée
4. Spring connecte automatiquement les implémentations

---

## ✨ Avantages de l'Architecture Hexagonale

### 🔄 Changement de Technologie Facile

**Exemple** : Remplacer MongoDB par PostgreSQL

1. Créer un nouveau module `adapters-out-postgresql`
2. Implémenter `ClientStorageProvider` avec JPA/Hibernate
3. Modifier la dépendance dans `application/pom.xml`

**Aucune modification du domain, des services métier ou des contrôleurs !**

### 🧪 Testabilité Exceptionnelle

Le domain peut être testé **sans Spring**, **sans MongoDB**, **sans HTTP** :

```java
// Test unitaire pur - pas de @SpringBootTest
class ClientsServiceTest {
    @Test
    void shouldCreateClient() {
        // Mock du port
        ClientStorageProvider mockStorage = mock(ClientStorageProvider.class);
        when(mockStorage.save(any())).thenReturn(new Client(...));
        
        // Service métier pur (pas de Spring)
        ClientsService service = new ClientsService(mockStorage);
        
        // Test de la logique métier
        Client client = service.create(new Client(...));
        
        assertNotNull(client);
        verify(mockStorage).save(any());
    }
}
```

### 📦 Réutilisabilité du Domain

Le module `domain` peut être réutilisé dans différents contextes :
- **Application web** (Spring Boot) ← actuel
- **Application batch** (Spring Batch)
- **Application desktop** (JavaFX)
- **Fonction serverless** (AWS Lambda)
- **Application CLI** (ligne de commande)

### 🛡️ Protection du Code Métier

Le domain est isolé des frameworks et technologies :
- **Pas de dépendance Spring** → Pas de couplage au framework
- **Migration vers Quarkus/Micronaut** possible sans refonte du métier
- **Le code métier survit** aux changements technologiques
- **Pérennité** : La logique métier reste stable

---

## 📋 Règles d'Or

### ✅ À FAIRE

1. **Domain = Framework-Agnostic**
   - Pas d'annotation Spring dans le domain (`@Service`, `@Component`, etc.)
   - Seulement des POJO et des interfaces

2. **Ports = Interfaces dans le Domain**
   - Les ports sont définis par le métier, pas par la technique
   - Les noms reflètent le besoin métier, pas la technologie

3. **Configuration Centralisée**
   - Créer les Beans dans le module `application`
   - Utiliser l'injection de dépendances Spring

4. **Adapters Indépendants**
   - Les adapters IN ne connaissent pas les adapters OUT
   - Chaque adapter ne dépend que du domain

### ❌ À NE PAS FAIRE

1. **Domain dépend d'un Framework**
   ```java
   // ❌ MAUVAIS
   @Service  // Annotation Spring dans le domain
   public class ClientsService { ... }
   ```

2. **Adapter IN dépend d'Adapter OUT**
   ```xml
   <!-- ❌ MAUVAIS dans adapters-in-rest/pom.xml -->
   <dependency>
       <artifactId>adapters-out-bdd</artifactId>
   </dependency>
   ```

3. **Injection directe d'implémentation**
   ```java
   // ❌ MAUVAIS
   public ClientsController(ClientsBddService service) { ... }
   
   // ✅ BON
   public ClientsController(ClientsServiceValidator service) { ... }
   ```

---

## 📚 Voir Aussi

- [[Regles-Architecture]] - Règles détaillées avec exemples
- [[Technologies]] - Stack technique par module
- [[Design-Patterns]] - Patterns GOF utilisés
- [[Validation]] - Architecture de validation métier
- [[Evenements]] - Gestion événementielle
- [[Tests]] - Stratégie de test

---

[[Home]] | [[Technologies]] | [[Regles-Architecture]] →

