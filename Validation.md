# ✅ Validation Métier

Les règles métier sont appliquées **dans le domain**, par une chaîne d'étapes (pattern *Chain of Responsibility*). Ainsi, qu'une
requête arrive par REST ou par MCP, les mêmes règles s'appliquent.

[[Home]] > Validation

---

## 🧩 Le mécanisme

### Une étape = une règle

```java
// domain/.../common/validators/AbstractValidatorStep.java
public abstract class AbstractValidatorStep<T> {
    private AbstractValidatorStep<T> nextStep;

    public abstract void check(T toValidate) throws ImtException;     // la règle, à écrire

    public ValidatorResult validate(T toValidate) {                   // déroulé de la chaîne
        try { this.check(toValidate); }
        catch (ImtException e) { return ValidatorResult.invalid(e); } // échec → on s'arrête ici
        return nextStep != null ? nextStep.validate(toValidate) : ValidatorResult.valid();
    }

    public AbstractValidatorStep<T> linkWith(AbstractValidatorStep<T> next) { … }   // chaînage fluide
}
```

**La chaîne s'arrête à la première erreur** : l'appelant ne reçoit qu'un seul message à la fois (choix de simplicité ; accumuler
toutes les erreurs serait une évolution possible).

### Utilisation

```java
// domain — ClientsServiceValidator.create(...)
new ConstraintValidatorStep<Client>()                       // 1. contraintes Jakarta (@NotNull, @Pattern…)
        .linkWith(new ClientAlreadyExistValidatorStep(this.service))   // 2. doublon ?
        .linkWith(new ClientGenreValidatorStep())                      // 3. genre connu ?
        .validate(newClient)
        .throwIfInvalid();                                  // ValidatorResult → lève l'ImtException de l'étape fautive

return super.create(newClient);                             // seulement si tout est valide
```

---

## 📋 Les étapes existantes

| Étape | Vérifie | Exception |
|---|---|---|
| `ConstraintValidatorStep<T>` | annotations Jakarta Validation du modèle (voir [[Modeles-Donnees]]) | `BadRequestException` |
| `ClientAlreadyExistValidatorStep` | pas de client avec mêmes nom, prénom (insensible à la casse) et genre | `ConflictException` |
| `ClientGenreValidatorStep` | le genre n'est pas `INCONNU` | `BadRequestException` |
| `CompteAlreadyExistValidatorStep` | pas de compte de même nom (insensible à la casse) **et** même type pour ce client | `ConflictException` |
| `CompteTypeValidatorStep` | le type n'est pas `INCONNU` | `BadRequestException` |

### Quelle chaîne pour quelle opération ?

| Opération | Chaîne |
|---|---|
| Créer un client | Contraintes → Déjà existant → Genre |
| Modifier un client | Contraintes → Genre |
| Créer un compte | Contraintes → Déjà existant → Type |
| Modifier un compte | Contraintes → Type |
| Lire / supprimer | aucune validation |

---

## 🔗 Du domain au code HTTP

Les exceptions sont des classes **du domain** (`ImtException` et ses 3 sous-classes) : le domain ne parle pas HTTP.
C'est l'adaptateur REST qui traduit (`RestControllerExceptionHandler`) :

| Exception du domain | Code HTTP |
|---|---|
| `BadRequestException` | 400 |
| `NotFoundException` | 404 |
| `ConflictException` | 409 |
| autre `ImtException` | 400 |
| toute autre exception (`RuntimeException`…) | 500 |

Corps de réponse d'erreur (`ExceptionOutput`) :

```json
{ "type": "BadRequestException", "message": "Le genre communiqué ne correspond pas aux valeurs acceptables : HOMME, FEMME, NON_COMMUNIQUER",
  "timestamp": "2026-12-10T19:00:00", "path": "/api/imt/v1/clients" }
```

Un autre adaptateur (MCP, batch…) traduirait les mêmes exceptions à sa manière : c'est tout l'intérêt de la séparation.

---

## 🏛️ Pourquoi `XxxServiceValidator extends XxxService` ?

`ClientsServiceValidator` hérite de `ClientsService`, surcharge `create` et `update` pour valider **puis** déléguer à `super`.
Les contrôleurs REST reçoivent la version validée ; les adaptateurs en lecture seule (MCP) reçoivent `ClientsService`.

> Remarque de vocabulaire : on parle souvent de *Decorator*, mais un décorateur GoF s'obtient par **composition** (il *contient*
> le service décoré). Ici c'est de l'**héritage**, plus proche d'une variante de *Template Method*. Les deux fonctionnent ; la
> composition évite d'être lié à une classe parente. À discuter.

---

## ➕ Ajouter une règle (exemple)

*« Un client ne peut pas avoir deux comptes `LIVRET_A`. »*

1. Créer `LivretAUniqueValidatorStep extends AbstractValidatorStep<Compte>` dans `domain/.../comptes/validators/` :
   `check()` lève `new ConflictException("…")` si le client a déjà un `LIVRET_A`.
2. L'insérer dans `ComptesServiceValidator.create` : `.linkWith(new LivretAUniqueValidatorStep(this.service, clientIdentifier))`.
3. Écrire `LivretAUniqueValidatorStepTest` (Mockito sur `ClientStorageProvider`, **sans Spring**).

Aucun contrôleur, aucun adaptateur à modifier : le REST renverra 409 et le MCP appliquera la règle, sans un changement.

---

## 🧪 Tests

Chaque étape a son test unitaire dans `domain/src/test/.../validators/` (ex. `ClientGenreValidatorStepTest`), et chaque
`*ServiceValidator` a le sien (`ClientsServiceValidatorTest`, `ComptesServiceValidatorTest`). Voir [[Tests]].

---

[[Home]] | ← [[Modeles-Donnees]] | [[Evenements]] →
