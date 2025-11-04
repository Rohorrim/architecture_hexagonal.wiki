# 🎨 Design Patterns

Les patterns du Gang of Four (GoF) rencontrés dans le code, avec **où les trouver** et **une réserve** quand le nom est discutable.
Un pattern n'est pas un but : c'est un nom donné à une solution qui revient souvent.

[[Home]] > Design Patterns

---

## 📌 Vue d'ensemble

| Pattern | Catégorie | Où ? | Remarque |
|---|---|---|---|
| **Builder** | Création | `Client`, `Compte`, `Mouvement` (Lombok `@Builder`) | ✅ classique |
| **Chain of Responsibility** | Comportement | `AbstractValidatorStep` et ses sous-classes | ✅ classique (variante : arrêt à la 1ʳᵉ erreur) |
| **Observer** | Comportement | `MouvementCompteEvent` + listeners | ✅ via Spring Events, déclenché par un aspect |
| **Adapter** | Structure | `ClientsBddService` implémente `ClientStorageProvider` | ✅ c'est *le* pattern de l'hexagonal |
| **Proxy** (AOP) | Structure | `MouvementCompteEventPublisher` (aspect) | ⚠️ fourni par Spring, non écrit à la main |
| **Template Method** (variante) | Comportement | `XxxServiceValidator extends XxxService` | ⚠️ souvent appelé « Decorator », voir ci-dessous |
| **Mapper** (non-GoF) | — | `AbstractBddMapper`, `ClientBddMapper` | ⚠️ pas un Template Method au sens strict |

Autres patterns non-GoF présents : **Repository** (`ClientRepository`), **DTO** (`ClientInput`/`ClientOutput`), **Dependency Injection**,
**Value Object** (record `MouvementCompteEvent`), **Specification-like** (étapes de validation).

---

## 🏗️ Builder

**Problème** : construire des objets immuables à plusieurs champs sans constructeur à 6 paramètres.

```java
// domain — Compte.java
@Builder(toBuilder = true)
public class Compte { @Builder.Default private final UUID identifier = UUID.randomUUID(); private final String name; … }

Compte c = Compte.builder().name("Courant").type(TypeCompteEnum.COMPTE_COURANT).build();
Compte renomme = c.toBuilder().name("Principal").build();      // « modification » = nouvelle instance
```

`toBuilder()` est la pièce maîtresse : les modèles sont **immuables**, on les fait évoluer en les dupliquant avec un changement.
⚠️ Piège rencontré dans ce projet : reconstruire un objet avec `builder()` au lieu de `toBuilder()` perd les champs non recopiés
(voir la section « Défaut constaté » de [[Modeles-Donnees]]).

---

## ⛓️ Chain of Responsibility

**Problème** : appliquer plusieurs règles de validation dans un ordre défini, extensible, sans `if` imbriqués.

```java
new ConstraintValidatorStep<Client>()
        .linkWith(new ClientAlreadyExistValidatorStep(service))
        .linkWith(new ClientGenreValidatorStep())
        .validate(client)
        .throwIfInvalid();
```

Chaque `AbstractValidatorStep` exécute sa règle (`check`) puis passe au maillon suivant. **Variante** : dans le pattern d'origine, un maillon
*décide s'il traite* la requête ; ici **tous** les maillons s'appliquent, et la chaîne s'interrompt à la première erreur (c'est plutôt
un *pipeline de contrôles*). Détail : [[Validation]].

---

## 📡 Observer

**Problème** : prévenir plusieurs composants d'un fait métier sans que l'émetteur les connaisse.

- **Sujet** : le service métier, qui déclare `@MouvementCompteObserver` ;
- **Bus** : `ApplicationEventPublisher` de Spring ;
- **Observeurs** : `MouvementCompteEventListener`, `AgiosEventListener` (`@EventListener` + `@Async`).

Particularité : le sujet ne publie pas lui-même — un **aspect** le fait pour lui, d'où un domain sans dépendance au bus d'événements
mais un flux moins lisible. Détail et discussion : [[Evenements]].

---

## 🔌 Adapter

**Problème** : le domain exprime un besoin (`ClientStorageProvider.save(Client)`), MongoDB offre autre chose (`MongoRepository<ClientEntity, String>.save`).

`ClientsBddService` **adapte** l'un à l'autre : il convertit `Client` ↔ `ClientEntity` et délègue au repository. C'est le sens littéral de
« Ports & **Adapters** ». Voir [[Architecture]].

---

## 🪞 Proxy (via AOP)

Spring enveloppe les beans concernés dans un **proxy** qui intercepte les appels. C'est ce qui permet à l'aspect de s'exécuter
*après* `ComptesService.create(...)` sans que le service le sache. Conséquence classique à connaître : seuls les appels qui **passent par
le proxy** sont interceptés ; un appel interne (`this.update(...)`) ne l'est pas.

---

## 🧱 `XxxServiceValidator extends XxxService` : Decorator ou Template Method ?

```java
public class ClientsServiceValidator extends ClientsService {
    @Override public Client create(final Client newClient) throws ImtException {
        /* valider */ ;
        return super.create(newClient);        // puis déléguer
    }
}
```

On lit souvent « Decorator ». Mais un décorateur GoF **contient** l'objet décoré (composition) et implémente la même interface ;
ici on **hérite**. Cela se rapproche d'un *Template Method* dont les étapes seraient « valider » puis « créer ». Les deux marchent ;
la composition aurait l'avantage de ne pas figer la hiérarchie de classes. Question de discussion : lequel choisiriez-vous, et pourquoi ?

---

## 🗺️ Mapper

```java
public abstract class AbstractBddMapper<T, E> {
    public abstract T from(final E input);     // entité → modèle métier
    public abstract E to(final T object);      // modèle métier → entité
}
```

Un contrat commun pour les conversions. Ce n'est **pas** un Template Method (aucune méthode concrète n'orchestre des étapes abstraites) :
c'est une simple abstraction. Elle sert surtout à garder `ClientEntity` et les autres entités **enfermées dans `adapters-out-bdd`**.

---

## 📚 Pour aller plus loin

- *Design Patterns : catalogue de modèles de conception réutilisables* — Gamma, Helm, Johnson, Vlissides (1994)
- [Refactoring Guru — Design Patterns](https://refactoring.guru/fr/design-patterns)

---

[[Home]] | [[Architecture]] | [[Validation]]
