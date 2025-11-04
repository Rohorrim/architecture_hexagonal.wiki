# ✅ Validation Métier

Cette page décrit l'architecture de validation métier et les règles appliquées dans le projet.

[[Home]] > Validation

---

## Vue d'ensemble

Le projet utilise une **architecture de validation à plusieurs niveaux** pour garantir l'intégrité des données :

1. **Validation structurelle** : annotations Jakarta Bean Validation
2. **Validation métier** : validateurs personnalisés
3. **Validation de service** : décorateurs de services

---

## Architecture de validation

### Flux de validation

```
┌──────────────────┐
│   DTO (Input)    │
│  @NotNull, etc.  │
└────────┬─────────┘
         │ 1. Validation Jakarta
         ▼
┌──────────────────┐
│   Controller     │
└────────┬─────────┘
         │ 2. Conversion DTO → Model
         ▼
┌──────────────────────┐
│ ServiceValidator     │
└────────┬─────────────┘
         │ 3. Validation métier
         ▼
┌──────────────────────┐
│   Validator.validate │
│   ← AbstractValidator│
└────────┬─────────────┘
         │ 4. Règles spécifiques
         ▼
┌──────────────────────┐
│ ValidatorResult      │
│  valid + errors[]    │
└────────┬─────────────┘
         │ 5. Si valid = true
         ▼
┌──────────────────────┐
│      Service         │
│  Logique métier      │
└──────────────────────┘
```

---

## Niveaux de validation

### Niveau 1 : Validation Jakarta

Annotations sur les modèles et DTOs pour la validation structurelle.

#### Annotations utilisées

```java
public class Client {
    @NotNull(message = "L'identifiant ne peut pas être nul")
    private final UUID identifier;
    
    @NotNull(message = "Le nom ne peut pas être nul")
    @Pattern(
        regexp = "^[a-z-A-Z ]{1,250}$",
        message = "Le nom n'est pas valide : il doit être composé uniquement de lettre et d'espace et doit faire entre 1 et 250 caractères"
    )
    private final String lastname;
}
```

#### Annotations disponibles

| Annotation | Usage | Exemple |
|-----------|-------|---------|
| `@NotNull` | Valeur non nulle | `@NotNull private String name;` |
| `@NotEmpty` | Collection non vide | `@NotEmpty private List<String> items;` |
| `@Pattern` | Regex | `@Pattern(regexp = "^[A-Z].*")` |
| `@Min` / `@Max` | Valeur min/max | `@Min(0) private Double solde;` |
| `@Email` | Format email | `@Email private String email;` |
| `@Size` | Taille min/max | `@Size(min=1, max=250)` |

### Niveau 2 : Validateurs métier

Classes dédiées héritant de `AbstractValidator` pour les règles métier complexes.

#### AbstractValidator

```java
public abstract class AbstractValidator<T> {
    /**
     * Valide un objet métier
     * @param object l'objet à valider
     * @return ValidatorResult avec le résultat
     */
    public abstract ValidatorResult validate(T object);
    
    /**
     * Valide une collection d'objets
     */
    public ValidatorResult validateAll(Collection<T> objects) {
        // Implémentation par défaut
    }
}
```

#### ClientValidator

```java
@Component
public class ClientValidator extends AbstractValidator<Client> {
    
    @Override
    public ValidatorResult validate(Client client) {
        List<String> errors = new ArrayList<>();
        
        // Vérifier que le client n'est pas null
        if (client == null) {
            errors.add("Le client ne peut pas être nul");
            return ValidatorResult.invalid(errors);
        }
        
        // Vérifier le nom
        if (client.getLastname() == null || client.getLastname().isBlank()) {
            errors.add("Le nom est obligatoire");
        }
        
        // Vérifier le prénom
        if (client.getFirstname() == null || client.getFirstname().isBlank()) {
            errors.add("Le prénom est obligatoire");
        }
        
        // Vérifier le genre
        if (client.getGenre() == null) {
            errors.add("Le genre est obligatoire");
        }
        
        return errors.isEmpty() 
            ? ValidatorResult.valid() 
            : ValidatorResult.invalid(errors);
    }
}
```

#### CompteValidator

```java
@Component
public class CompteValidator extends AbstractValidator<Compte> {
    
    private final ClientsBddService clientsService;
    
    @Override
    public ValidatorResult validate(Compte compte) {
        List<String> errors = new ArrayList<>();
        
        // Vérifier que le compte n'est pas null
        if (compte == null) {
            errors.add("Le compte ne peut pas être nul");
            return ValidatorResult.invalid(errors);
        }
        
        // Vérifier que le client existe
        if (!clientsService.exists(compte.getClientIdentifier())) {
            errors.add("Le client propriétaire n'existe pas");
        }
        
        // Vérifier le nom du compte
        if (compte.getName() == null || compte.getName().isBlank()) {
            errors.add("Le nom du compte est obligatoire");
        }
        
        // Vérifier le type de compte
        if (compte.getTypeCompte() == null) {
            errors.add("Le type de compte est obligatoire");
        }
        
        // Vérifier le solde
        if (compte.getSolde() == null) {
            errors.add("Le solde ne peut pas être nul");
        }
        
        // Règle métier : Livret A et LDDS ne peuvent pas être négatifs
        if (compte.getSolde() != null && compte.getSolde() < 0) {
            if (compte.getTypeCompte() == TypeCompteEnum.LIVRET_A || 
                compte.getTypeCompte() == TypeCompteEnum.LDDS) {
                errors.add("Le solde d'un " + compte.getTypeCompte() + " ne peut pas être négatif");
            }
        }
        
        return errors.isEmpty() 
            ? ValidatorResult.valid() 
            : ValidatorResult.invalid(errors);
    }
}
```

### Niveau 3 : Services Validateurs

Décorateurs qui wrappent les services métier avec validation.

#### ClientsServiceValidator

```java
@Service
@AllArgsConstructor
public class ClientsServiceValidator {
    
    private final ClientsService service;
    private final ClientValidator validator;
    
    public Client create(Client client) {
        // Validation avant création
        ValidatorResult result = validator.validate(client);
        result.throwIfInvalid();
        
        // Appel au service métier
        return service.create(client);
    }
    
    public void update(Client client) {
        // Validation avant mise à jour
        ValidatorResult result = validator.validate(client);
        result.throwIfInvalid();
        
        // Vérifier que le client existe
        if (!service.exists(client.getIdentifier())) {
            throw new NotFoundException("Client non trouvé");
        }
        
        service.update(client);
    }
    
    public void delete(UUID identifier) {
        // Vérifier que le client existe
        if (!service.exists(identifier)) {
            throw new NotFoundException("Client non trouvé");
        }
        
        service.delete(identifier);
    }
    
    // Délégation sans validation pour les lectures
    public Collection<Client> getAll() {
        return service.getAll();
    }
    
    public Optional<Client> getOne(UUID identifier) {
        return service.getOne(identifier);
    }
}
```

---

## ValidatorResult

Classe centrale pour retourner les résultats de validation.

### Structure

```java
@Getter
@Builder
@AllArgsConstructor
public class ValidatorResult {
    private final boolean valid;
    private final Collection<String> errors;
    
    // Méthodes statiques factory
    public static ValidatorResult valid() {
        return new ValidatorResult(true, Collections.emptyList());
    }
    
    public static ValidatorResult invalid(Collection<String> errors) {
        return new ValidatorResult(false, errors);
    }
    
    public static ValidatorResult invalid(String error) {
        return new ValidatorResult(false, Collections.singletonList(error));
    }
}
```

### Méthodes utilitaires

```java
public class ValidatorResult {
    
    /**
     * Lance une exception si la validation a échoué
     */
    public void throwIfInvalid() {
        if (!valid) {
            throw new ValidationException(errors);
        }
    }
    
    /**
     * Combine plusieurs résultats de validation
     */
    public static ValidatorResult combine(ValidatorResult... results) {
        List<String> allErrors = new ArrayList<>();
        boolean allValid = true;
        
        for (ValidatorResult result : results) {
            if (!result.isValid()) {
                allValid = false;
                allErrors.addAll(result.getErrors());
            }
        }
        
        return allValid ? valid() : invalid(allErrors);
    }
}
```

### Utilisation

```java
// Validation simple
ValidatorResult result = validator.validate(client);
if (result.isValid()) {
    // OK, continuer
} else {
    // Erreurs
    result.getErrors().forEach(System.out::println);
}

// Avec exception
validator.validate(client).throwIfInvalid();

// Combiner plusieurs validations
ValidatorResult combined = ValidatorResult.combine(
    clientValidator.validate(client),
    compteValidator.validate(compte)
);
```

---

## Règles de validation

### Clients

#### Règles structurelles

| Champ | Règle | Message d'erreur |
|-------|-------|------------------|
| `identifier` | Non null | "L'identifiant ne peut pas être nul" |
| `lastname` | Non null, Pattern `^[a-z-A-Z ]{1,250}$` | "Le nom n'est pas valide..." |
| `firstname` | Non null, Pattern `^[a-z-A-Z ]{1,250}$` | "Le prénom n'est pas valide..." |
| `genre` | Non null, Enum valide | "Le genre est obligatoire" |

#### Règles métier

- ✅ Le client doit avoir un nom et un prénom
- ✅ Le genre doit être HOMME ou FEMME
- ✅ L'identifiant doit être unique
- ✅ Le client ne peut être supprimé que s'il n'a pas de comptes

### Comptes

#### Règles structurelles

| Champ | Règle | Message d'erreur |
|-------|-------|------------------|
| `identifier` | Non null | "L'identifiant ne peut pas être nul" |
| `clientIdentifier` | Non null | "L'identifiant du client ne peut pas être nul" |
| `name` | Non null, Pattern `^[a-z-A-Z1-9_-]{1,250}$` | "Le nom n'est pas valide..." |
| `typeCompte` | Non null, Enum valide | "Le type de compte est obligatoire" |
| `solde` | Non null | "Le solde ne peut pas être nul" |

#### Règles métier

- ✅ Le client propriétaire doit exister
- ✅ Le nom du compte doit être unique pour un client
- ✅ Le solde d'un Livret A ne peut pas être négatif
- ✅ Le solde d'un LDDS ne peut pas être négatif
- ✅ Un compte courant peut avoir un solde négatif (avec agios)
- ✅ Le solde doit être suffisant pour les retraits

### Mouvements

#### Règles métier

- ✅ Le montant ne peut pas être nul
- ✅ Le montant ne peut pas être zéro
- ✅ Le compte doit exister
- ✅ Pour un retrait, le solde doit être suffisant (sauf compte courant)
- ✅ Un retrait sur Livret A/LDDS ne peut pas rendre le solde négatif

---

## Gestion des erreurs de validation

### ValidationException

```java
public class ValidationException extends RuntimeException {
    private final Collection<String> errors;
    
    public ValidationException(Collection<String> errors) {
        super(String.join(", ", errors));
        this.errors = errors;
    }
    
    public Collection<String> getErrors() {
        return errors;
    }
}
```

### RestExceptionHandler

```java
@RestControllerAdvice
public class RestExceptionHandler {
    
    @ExceptionHandler(ValidationException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public Map<String, Object> handleValidationException(ValidationException ex) {
        return Map.of(
            "message", ex.getMessage(),
            "errors", ex.getErrors()
        );
    }
    
    @ExceptionHandler(NotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public Map<String, String> handleNotFoundException(NotFoundException ex) {
        return Map.of("message", ex.getMessage());
    }
}
```

### Réponse HTTP en cas d'erreur

```json
{
  "message": "Le nom est obligatoire, Le genre est obligatoire",
  "errors": [
    "Le nom est obligatoire",
    "Le genre est obligatoire"
  ]
}
```

---

## Bonnes pratiques

### ✅ À faire

1. **Valider tôt** : valider dès la réception des données
2. **Messages clairs** : fournir des messages d'erreur explicites
3. **Séparer les concerns** : validation structurelle ≠ validation métier
4. **Tester les validations** : tests unitaires pour chaque règle
5. **Utiliser ValidatorResult** : retour standard pour toutes les validations

### ❌ À éviter

1. ❌ Valider dans les constructeurs (privilégier les validateurs)
2. ❌ Mélanger validation et logique métier
3. ❌ Lancer des exceptions génériques
4. ❌ Messages d'erreur techniques non compréhensibles
5. ❌ Validation partielle (tout valider ou rien)

---

## Tests de validation

### Test de ClientValidator

```java
@Test
void testValidate_WithValidClient_ShouldReturnValid() {
    // Given
    Client client = Client.builder()
        .lastname("Dupont")
        .firstname("Jean")
        .genre(GenreEnum.HOMME)
        .build();
    
    // When
    ValidatorResult result = validator.validate(client);
    
    // Then
    assertTrue(result.isValid());
    assertTrue(result.getErrors().isEmpty());
}

@Test
void testValidate_WithInvalidLastname_ShouldReturnInvalid() {
    // Given
    Client client = Client.builder()
        .lastname("")  // Invalid
        .firstname("Jean")
        .genre(GenreEnum.HOMME)
        .build();
    
    // When
    ValidatorResult result = validator.validate(client);
    
    // Then
    assertFalse(result.isValid());
    assertTrue(result.getErrors().contains("Le nom est obligatoire"));
}
```

---

## Voir aussi

- [[Modeles-Donnees]] - Description des modèles validés
- [[Architecture]] - Où se situe la validation dans l'architecture
- [[Tests]] - Tests de validation

---

[[Home]] | ← [[Modeles-Donnees]] | [[Evenements]] →

