# 🎨 Design Patterns du GOF

Cette page recense les **Design Patterns du Gang of Four (GOF)** utilisés dans le projet Architecture Bancaire.

[[Home]] > Design Patterns

---

## 📚 Introduction

Le Gang of Four (Erich Gamma, Richard Helm, Ralph Johnson, John Vlissides) a défini 23 design patterns dans leur ouvrage "Design Patterns: Elements of Reusable Object-Oriented Software" (1994). Ces patterns sont organisés en trois catégories :

- **Créationnels** : création d'objets
- **Structurels** : composition de classes et d'objets  
- **Comportementaux** : interaction et responsabilités entre objets

Ce projet utilise plusieurs de ces patterns pour améliorer la maintenabilité, l'extensibilité et la clarté du code.

---

## 🏗️ Patterns Créationnels

### Builder Pattern

**Objectif** : Séparer la construction d'un objet complexe de sa représentation.

**Utilisation dans le projet** : Construction des objets métier `Client` et `Compte` avec Lombok `@Builder`.

**Exemple** :
```java
@Builder(toBuilder = true)
public class Client {
    private final UUID identifier;
    private final String lastname;
    private final String firstname;
    private final GenreEnum genre;
    private final Collection<Compte> comptes;
}
```

**Avantages** :
- ✅ Construction fluide et lisible
- ✅ Gestion des paramètres optionnels
- ✅ Immutabilité des objets créés
- ✅ Valeurs par défaut (`@Builder.Default`)

**Où le trouver** :
- `Client.java` - Modèle métier Client
- `Compte.java` - Modèle métier Compte

---

## 🔧 Patterns Structurels

### Decorator Pattern

**Objectif** : Ajouter dynamiquement des responsabilités à un objet.

**Utilisation dans le projet** : Les classes `ClientsServiceValidator` et `ComptesServiceValidator` décorent les services métier en ajoutant une couche de validation.

**Exemple** :
```java
@Service
public class ClientsServiceValidator extends ClientsService {
    
    public ClientsServiceValidator(final ClientsBddService service) {
        super(service);
    }
    
    @Override
    public Client create(final Client newClient) {
        // Décoration : ajout de validation avant l'appel au service
        new ConstraintValidatorStep<Client>()
                .linkWith(new ClientAlreadyExistValidatorStep(this.service))
                .linkWith(new ClientGenreValidatorStep())
                .validate(newClient)
                .throwIfInvalid();
        
        return super.create(newClient);  // Délégation au service décoré
    }
}
```

**Avantages** :
- ✅ Ajout de comportement sans modifier le service original
- ✅ Respect du principe Open/Closed
- ✅ Séparation des préoccupations (validation vs logique métier)

**Où le trouver** :
- `ClientsServiceValidator.java`
- `ComptesServiceValidator.java`

---

## 🎭 Patterns Comportementaux

### Chain of Responsibility Pattern

**Objectif** : Éviter de coupler l'émetteur d'une requête à son récepteur en permettant à plusieurs objets de traiter la requête.

**Utilisation dans le projet** : Système de validation avec chaînage d'étapes de validation.

**Exemple** :
```java
public abstract class AbstractValidatorStep<T> {
    private AbstractValidatorStep<T> nextStep;
    
    public abstract void check(final T toValidate);
    
    public ValidatorResult validate(final T toValidate) {
        try {
            this.check(toValidate);
        } catch (final AbstractRestException e) {
            return ValidatorResult.invalid(e);
        }
        
        // Continue avec la prochaine étape
        if (Objects.nonNull(this.nextStep)) {
            return this.nextStep.validate(toValidate);
        }
        return ValidatorResult.valid();
    }
    
    public AbstractValidatorStep<T> linkWith(final AbstractValidatorStep<T> nextStep) {
        if (Objects.isNull(this.nextStep)) {
            this.nextStep = nextStep;
        } else {
            this.nextStep.linkWith(nextStep);
        }
        return this;
    }
}
```

**Utilisation concrète** :
```java
new ConstraintValidatorStep<Client>()
    .linkWith(new ClientAlreadyExistValidatorStep(service))
    .linkWith(new ClientGenreValidatorStep())
    .validate(client)
    .throwIfInvalid();
```

**Avantages** :
- ✅ Flexibilité dans l'ordre et la combinaison des validations
- ✅ Facilité d'ajout de nouvelles étapes de validation
- ✅ Chaque validateur a une responsabilité unique
- ✅ Arrêt de la chaîne dès qu'une validation échoue

**Où le trouver** :
- `AbstractValidatorStep.java` - Classe abstraite pour la chaîne
- `ConstraintValidatorStep.java` - Validation des contraintes Jakarta
- `ClientAlreadyExistValidatorStep.java` - Vérification d'existence client
- `ClientGenreValidatorStep.java` - Validation du genre
- `CompteAlreadyExistValidatorStep.java` - Vérification d'existence compte
- `CompteTypeValidatorStep.java` - Validation du type de compte

---

### Observer Pattern

**Objectif** : Définir une dépendance un-à-plusieurs entre objets, de sorte que lorsqu'un objet change d'état, tous ses dépendants soient notifiés.

**Utilisation dans le projet** : Système d'événements Spring pour la gestion des mouvements de compte.

**Exemple** :

**Publisher (Sujet Observable)** :
```java
@Service
@AllArgsConstructor
public class MouvementCompteEventPublisher {
    private final ApplicationEventPublisher publisher;
    
    public void publish(final UUID clientIdentifier, final UUID compteIdentifier) {
        MouvementCompteEvent event = MouvementCompteEvent.builder()
            .clientIdentifier(clientIdentifier)
            .compteIdentifier(compteIdentifier)
            .build();
        
        publisher.publishEvent(event);
    }
}
```

**Observer (Observateur)** :
```java
@Service
@AllArgsConstructor
public class MouvementCompteEventListener implements ApplicationListener<MouvementCompteEvent> {
    
    private final ComptesService comptesService;
    
    @Async
    @Override
    public void onApplicationEvent(final MouvementCompteEvent event) {
        // Réaction à l'événement : application des agios
        this.comptesService.applyAgios(
            event.getClientIdentifier(), 
            event.getCompteIdentifier()
        );
    }
}
```

**Avantages** :
- ✅ Découplage entre l'émetteur et les récepteurs
- ✅ Traitement asynchrone avec `@Async`
- ✅ Facilité d'ajout de nouveaux observateurs
- ✅ Respect du principe Open/Closed

**Où le trouver** :
- `MouvementCompteEvent.java` - Événement métier
- `MouvementCompteEventPublisher.java` - Publisher d'événements
- `MouvementCompteEventListener.java` - Listener d'événements

---

### Template Method Pattern

**Objectif** : Définir le squelette d'un algorithme dans une méthode, en déléguant certaines étapes aux sous-classes.

**Utilisation dans le projet** : La classe abstraite `AbstractBddMapper<T, E>` définit le contrat de conversion bidirectionnelle entre objets métier et entités.

**Exemple** :
```java
public abstract class AbstractBddMapper<T, E> {
    /**
     * Template method : conversion Entity → Model
     */
    public abstract T from(final E input);
    
    /**
     * Template method : conversion Model → Entity
     */
    public abstract E to(final T object);
}
```

**Implémentation concrète** :
```java
@Component
public class ClientBddMapper extends AbstractBddMapper<Client, ClientEntity> {
    
    @Override
    public Client from(final ClientEntity input) {
        return Client.builder()
            .identifier(input.getIdentifier())
            .lastname(input.getLastname())
            .firstname(input.getFirstname())
            .genre(input.getGenre())
            .comptes(/* ... */)
            .build();
    }
    
    @Override
    public ClientEntity to(final Client object) {
        return ClientEntity.builder()
            .identifier(object.getIdentifier())
            .lastname(object.getLastname())
            .firstname(object.getFirstname())
            .genre(object.getGenre())
            .comptes(/* ... */)
            .build();
    }
}
```

**Avantages** :
- ✅ Structure commune pour tous les mappers
- ✅ Contrat clair de conversion bidirectionnelle
- ✅ Facilité de maintenance et de test

**Où le trouver** :
- `AbstractBddMapper.java` - Template abstrait
- `ClientBddMapper.java` - Implémentation pour Client
- `CompteBddMapper.java` - Implémentation pour Compte

---

## 📊 Récapitulatif des Patterns

| Pattern | Catégorie | Classe principale | Bénéfice principal |
|---------|-----------|-------------------|-------------------|
| **Builder** | Créationnel | `Client`, `Compte` | Construction fluide d'objets complexes |
| **Decorator** | Structurel | `ClientsServiceValidator` | Ajout de validation sans modifier le service |
| **Chain of Responsibility** | Comportemental | `AbstractValidatorStep` | Validation flexible et extensible |
| **Observer** | Comportemental | `MouvementCompteEventListener` | Découplage événementiel asynchrone |
| **Template Method** | Comportemental | `AbstractBddMapper` | Structure commune pour les mappers |

---

## 🎯 Autres Patterns (non-GOF)

Le projet utilise également d'autres patterns architecturaux qui ne font pas partie du catalogue GOF :

- **Repository Pattern** : Abstraction de l'accès aux données
- **Service Layer Pattern** : Encapsulation de la logique métier
- **DTO Pattern** : Séparation modèle métier / exposition

---

## 📚 Références

- **Design Patterns: Elements of Reusable Object-Oriented Software**  
  Erich Gamma, Richard Helm, Ralph Johnson, John Vlissides (Gang of Four)  
  Addison-Wesley, 1994

- **Refactoring Guru - Design Patterns**  
  [https://refactoring.guru/design-patterns](https://refactoring.guru/design-patterns)

- **Spring Framework Documentation**  
  [https://spring.io/projects/spring-framework](https://spring.io/projects/spring-framework)

---

[[Home]] | [[Architecture]] | [[Validation]]

