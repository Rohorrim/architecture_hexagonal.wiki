
[[Home]] | ← [[API-REST]] | [[Validation]] →
# 📊 Modèles de Données

Cette page décrit les modèles de données utilisés dans le projet Architecture Bancaire.

[[Home]] > Modèles de Données

---

## Vue d'ensemble

Le projet utilise deux modèles principaux :
- **Client** : représente un client de la banque
- **Compte** : représente un compte bancaire

Ces modèles sont complétés par des énumérations et des classes utilitaires.

---

## Client

Représente un client de la banque avec ses informations personnelles et ses comptes bancaires.

### Structure

```java
public class Client {
    private UUID identifier;              // Identifiant unique
    private String lastname;              // Nom de famille
    private String firstname;             // Prénom
    private GenreEnum genre;              // Genre (M/F)
    private Collection<Compte> comptes;   // Liste des comptes
}
```

### Attributs

| Attribut | Type | Description | Contraintes |
|----------|------|-------------|-------------|
| `identifier` | `UUID` | Identifiant unique du client | Généré automatiquement, non null |
| `lastname` | `String` | Nom de famille | Regex: `^[a-z-A-Z ]{1,250}$` |
| `firstname` | `String` | Prénom | Regex: `^[a-z-A-Z ]{1,250}$` |
| `genre` | `GenreEnum` | Genre du client | `HOMME` ou `FEMME` |
| `comptes` | `Collection<Compte>` | Comptes bancaires du client | Peut être vide |

### Validations

✅ **Lastname**
- Non null
- Uniquement des lettres et espaces
- Longueur : 1 à 250 caractères
- Message d'erreur : "Le nom n'est pas valide : il doit être composé uniquement de lettre et d'espace et doit faire entre 1 et 250 caractères"

✅ **Firstname**
- Non null
- Uniquement des lettres et espaces
- Longueur : 1 à 250 caractères
- Message d'erreur : "Le prenom n'est pas valide : il doit être composé uniquement de lettre et d'espace et doit faire entre 1 et 250 caractères"

✅ **Genre**
- Non null
- Valeurs possibles : `HOMME` ou `FEMME`

✅ **Identifier**
- Non null
- Généré automatiquement via `UUID.randomUUID()`

### Exemple JSON

```json
{
  "identifier": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "lastname": "Dupont",
  "firstname": "Jean",
  "genre": "HOMME",
  "comptes": [
    {
      "identifier": "7f8d9e4a-1234-5678-9abc-def012345678",
      "name": "Compte Courant",
      "typeCompte": "COMPTE_COURANT",
      "solde": 1500.0
    }
  ]
}
```

### Construction avec Builder

```java
Client client = Client.builder()
    .lastname("Dupont")
    .firstname("Jean")
    .genre(GenreEnum.HOMME)
    .build();

// L'identifier est généré automatiquement
// comptes est initialisé à une collection vide
```

---

## Compte

Représente un compte bancaire appartenant à un client.

### Structure

```java
public class Compte {
    private UUID identifier;           // Identifiant unique
    private UUID clientIdentifier;     // ID du client propriétaire
    private String name;               // Nom du compte
    private TypeCompteEnum typeCompte; // Type de compte
    private Double solde;              // Solde actuel
}
```

### Attributs

| Attribut | Type | Description | Contraintes |
|----------|------|-------------|-------------|
| `identifier` | `UUID` | Identifiant unique du compte | Généré automatiquement, non null |
| `clientIdentifier` | `UUID` | Identifiant du client propriétaire | Non null |
| `name` | `String` | Nom du compte | Regex: `^[a-z-A-Z1-9_-]{1,250}$` |
| `typeCompte` | `TypeCompteEnum` | Type de compte | `COMPTE_COURANT`, `LIVRET_A`, ou `LDDS` |
| `solde` | `Double` | Solde actuel du compte | Non null, peut être négatif pour compte courant |

### Validations

✅ **Name**
- Non null
- Lettres, chiffres, underscore, tiret uniquement
- Longueur : 1 à 250 caractères
- Message d'erreur : "Le nom n'est pas valide : il doit être composé de lettre, de chiffre, d'underscore ou de tiré et doit faire entre 1 et 250 caractères"

✅ **TypeCompte**
- Non null
- Valeurs possibles : `COMPTE_COURANT`, `LIVRET_A`, `LDDS`

✅ **Solde**
- Non null
- Peut être négatif (uniquement pour compte courant)

✅ **ClientIdentifier**
- Non null
- Doit correspondre à un client existant

### Exemple JSON

```json
{
  "identifier": "7f8d9e4a-1234-5678-9abc-def012345678",
  "clientIdentifier": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "Mon_Compte_Courant",
  "typeCompte": "COMPTE_COURANT",
  "solde": 1500.50
}
```

### Construction avec Builder

```java
Compte compte = Compte.builder()
    .clientIdentifier(clientId)
    .name("Mon Compte Courant")
    .typeCompte(TypeCompteEnum.COMPTE_COURANT)
    .solde(1000.0)
    .build();

// L'identifier est généré automatiquement
```

---

## Énumérations

### GenreEnum

Représente le genre d'un client.

```java
public enum GenreEnum {
    HOMME,
    FEMME
}
```

**Utilisation :**
```java
Client client = Client.builder()
    .genre(GenreEnum.HOMME)
    .build();
```

**Valeurs JSON :**
- `"HOMME"`
- `"FEMME"`

---

### TypeCompteEnum

Représente le type de compte bancaire.

```java
public enum TypeCompteEnum {
    COMPTE_COURANT,
    LIVRET_A,
    LDDS
}
```

#### COMPTE_COURANT

**Caractéristiques :**
- ✅ Aucune limite de retrait
- ✅ Peut avoir un solde négatif
- ⚠️ Agios automatiques si solde négatif
- ✅ Dépôts et retraits illimités

**Cas d'usage :** Compte pour les opérations courantes

#### LIVRET_A

**Caractéristiques :**
- ✅ Compte d'épargne réglementé
- ❌ Ne peut pas avoir de solde négatif
- ✅ Plafond réglementé (hors scope du projet)
- ✅ Taux d'intérêt réglementé

**Cas d'usage :** Épargne de précaution

#### LDDS

**Caractéristiques :**
- ✅ Livret de Développement Durable et Solidaire
- ❌ Ne peut pas avoir de solde négatif
- ✅ Financement de projets durables
- ✅ Taux d'intérêt identique au Livret A

**Cas d'usage :** Épargne solidaire

**Valeurs JSON :**
- `"COMPTE_COURANT"`
- `"LIVRET_A"`
- `"LDDS"`

---

## ValidatorResult

Classe utilisée pour retourner le résultat d'une validation métier.

### Structure

```java
public class ValidatorResult {
    private boolean valid;              // true si validation OK
    private Collection<String> errors;  // Liste des erreurs
}
```

### Utilisation

```java
// Validation réussie
ValidatorResult success = ValidatorResult.builder()
    .valid(true)
    .errors(Collections.emptyList())
    .build();

// Validation échouée
ValidatorResult failure = ValidatorResult.builder()
    .valid(false)
    .errors(Arrays.asList(
        "Le nom est obligatoire",
        "Le genre doit être HOMME ou FEMME"
    ))
    .build();

// Vérification
if (!result.isValid()) {
    throw new ValidationException(result.getErrors());
}
```

### Méthodes utilitaires

```java
// Lancer une exception si invalide
result.throwIfInvalid();

// Combiner plusieurs résultats
ValidatorResult combined = ValidatorResult.combine(result1, result2, result3);
```

---

## DTOs (Data Transfer Objects)

Les DTOs sont utilisés pour la communication REST et sont différents des modèles métier.

### ClientInput

DTO pour la création d'un client.

```java
public class ClientInput {
    private String lastname;
    private String firstname;
    private String genre;  // String converti en GenreEnum
}
```

### ClientOutput

DTO pour l'exposition d'un client.

```java
public class ClientOutput {
    private String identifier;  // UUID converti en String
    private String lastname;
    private String firstname;
    private String genre;
    private Collection<CompteOutput> comptes;
}
```

### Conversion

```java
// Input → Model
Client client = ClientInput.convert(clientInput);

// Model → Output
ClientOutput output = ClientOutput.from(client);
```

---

## Relations entre modèles

```
┌─────────────────┐
│     Client      │
│─────────────────│
│ UUID identifier │
│ String lastname │
│ String firstname│
│ GenreEnum genre │
└────────┬────────┘
         │ 1
         │
         │ *
         ▼
┌─────────────────────────┐
│        Compte           │
│─────────────────────────│
│ UUID identifier         │
│ UUID clientIdentifier   │◄─── Référence au client
│ String name             │
│ TypeCompteEnum type     │
│ Double solde            │
└─────────────────────────┘
```

**Relation :** Un client peut avoir plusieurs comptes (1-N)

---

## Immutabilité

Les modèles métier sont **immuables** :

```java
@Getter
@Builder(toBuilder = true)
@AllArgsConstructor
public class Client {
    private final UUID identifier;      // final = immutable
    private final String lastname;      // final = immutable
    private final String firstname;     // final = immutable
    private final GenreEnum genre;      // final = immutable
    // ...
}
```

### Modification d'un modèle

Pour modifier un objet, on crée une nouvelle instance :

```java
Client client = // ... client existant

// Modification avec toBuilder()
Client updatedClient = client.toBuilder()
    .lastname("Nouveau Nom")
    .build();

// L'objet original n'est pas modifié
```

---

## Bonnes pratiques

### ✅ À faire

- Utiliser les builders pour construire les objets
- Valider les données avant de créer les objets
- Utiliser les DTOs pour l'exposition REST
- Préférer l'immutabilité (`final` fields)
- Documenter les contraintes avec Javadoc

### ❌ À éviter

- Modifier directement les attributs (pas de setters)
- Exposer les entités BDD dans l'API REST
- Mélanger les modèles métier et les DTOs
- Valider dans les constructeurs (utiliser des validateurs)
- Créer des objets avec des données invalides

---

