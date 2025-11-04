# 🏗️ Architecture Hexagonale (Ports & Adapters)

Cette page décrit comment le projet applique l'architecture hexagonale d'Alistair Cockburn.

[[Home]] > Architecture

---

## 🎯 Le principe en 4 phrases

1. Le **domain** (le métier) est au centre et ne dépend de rien.
2. Il exprime ses besoins sous forme d'interfaces : les **ports** (ex. `ClientStorageProvider`).
3. Les **adaptateurs** branchent le monde extérieur sur ces ports. Les **IN** (primaires) *appellent* le domain (REST, MCP, listeners) ;
   les **OUT** (secondaires) sont *appelés par* le domain (base de données, publication d'événements).
4. Un module **application** assemble le tout au démarrage (injection de dépendances).

Conséquence : on peut changer MongoDB, ajouter une API ou un agent LLM **sans toucher au domain**. C'est exactement ce qui s'est
passé avec le module `adapters-in-mcp`, ajouté après coup.

---

## 🏛️ Les 7 modules

```
┌──────────────────────────────────────────────────────────────────────────┐
│ application — ArchitectureApplication, ControllerConfiguration, tests    │
│ d'architecture. Seul module qui connaît tous les autres.                 │
└──────────────────────────────────────────────────────────────────────────┘

  ADAPTATEURS IN (appellent le domain)              ADAPTATEURS OUT (appelés par le domain)
 ┌──────────────────────────┐                      ┌───────────────────────────┐
 │ adapters-in-rest         │                      │ adapters-out-bdd          │
 │ adapters-in-listeners    │──────┐      ┌────────│ adapters-out-writers      │
 │ adapters-in-mcp          │      ▼      ▼        └───────────────────────────┘
 └──────────────────────────┘   ┌──────────────┐
                                │    domain    │  ← modèles, services, validateurs, ports
                                └──────────────┘
```

Chaque module n'a **qu'une dépendance interne : `domain`** (voir leurs `pom.xml`). `application` dépend de tous.

### `domain` — le cœur

Package racine `com.wgt.imt.architecture.business`.

| Contenu | Exemples |
|---|---|
| Modèles | `Client`, `Compte`, `Mouvement` (immuables, `@Builder`) |
| Services | `ClientsService`, `ComptesService` et leurs versions validées `ClientsServiceValidator`, `ComptesServiceValidator` |
| **Port sortant** | `ClientStorageProvider` : `exist`, `getAll`, `get`, `save`, `delete` |
| Validateurs | `AbstractValidatorStep`, `ConstraintValidatorStep`, `ClientAlreadyExistValidatorStep`… (voir [[Validation]]) |
| Événements | `MouvementCompteEvent` (record) et l'annotation `@MouvementCompteObserver` (voir [[Evenements]]) |
| Exceptions | `ImtException` → `BadRequestException`, `NotFoundException`, `ConflictException` |

Dépendances autorisées : `jakarta.validation-api`, `slf4j-api`, Lombok (compilation seulement). **Pas de Spring.**

### Adaptateurs IN

| Module | Ce qu'il fait |
|---|---|
| `adapters-in-rest` | `ClientsController`, `ComptesController` : convertit DTO ↔ modèle métier, appelle `*ServiceValidator`, traduit les `ImtException` en codes HTTP (`RestControllerExceptionHandler`). Voir [[API-REST]]. |
| `adapters-in-listeners` | `MouvementCompteEventListener` (historique) et `AgiosEventListener` (agios), `@Async`. Appellent `ComptesService`. |
| `adapters-in-mcp` | Outils et prompt MCP pour agents LLM. Appellent `ClientsService` / `ComptesService`. Voir [[MCP]]. |

### Adaptateurs OUT

| Module | Ce qu'il fait |
|---|---|
| `adapters-out-bdd` | `ClientsBddService` **implémente `ClientStorageProvider`** avec Spring Data MongoDB. `ClientEntity`/`CompteEntity`/`MouvementEntity` + mappers (`AbstractBddMapper`) isolent le modèle de stockage du modèle métier. |
| `adapters-out-writers` | `MouvementCompteEventPublisher` : un **aspect** qui publie un `MouvementCompteEvent` après le succès d'une méthode annotée `@MouvementCompteObserver`. |

### `application` — le point de composition

`ControllerConfiguration` instancie à la main les services du domain (qui, sans annotation Spring, ne sont pas des beans) :

```java
@Bean
public ClientsServiceValidator clientsServiceValidator(final ClientStorageProvider clientStorageProvider) {
    return new ClientsServiceValidator(clientStorageProvider);   // Spring fournit ClientsBddService
}
```

Le domain demande un `ClientStorageProvider` ; Spring trouve l'unique bean qui l'implémente (`ClientsBddService`) et l'injecte.
Le domain ne sait pas que MongoDB existe.

---

## 🔁 Flux 1 — créer un client (synchrone)

```
POST /api/imt/v1/clients
  │
  ▼  adapters-in-rest
ClientsController.create()          reçoit ClientInput (DTO) → ClientInput.convert() → Client (modèle métier)
  │
  ▼  domain
ClientsServiceValidator.create()    chaîne de validation : contraintes Jakarta → client déjà existant ? → genre valide ?
  │                                 (une exception ImtException interrompt tout)
  ▼
ClientsService.create()             appelle le PORT : clientStorageProvider.save(client)
  │
  ▼  adapters-out-bdd
ClientsBddService.save()            Client → ClientEntity (mapper) → ClientRepository.save() → MongoDB
```

Points à retenir : le contrôleur ne connaît que le service métier ; le service ne connaît que le port ; MongoDB est invisible.

## 🔁 Flux 2 — créer un compte (synchrone + asynchrone)

```
POST /api/imt/v1/clients/{id}/comptes
  ▼
ComptesController → ComptesServiceValidator.create() → ComptesService.create() → port.save()      ← réponse HTTP 201
                                   │
                                   │ la méthode porte @MouvementCompteObserver(type = UTILISATEUR)
                                   ▼
        MouvementCompteEventPublisher (aspect, adapters-out-writers)
                                   │ publie MouvementCompteEvent
                    ┌──────────────┴───────────────┐        (en tâche de fond, @Async)
                    ▼                              ▼
   MouvementCompteEventListener          AgiosEventListener
   → ajoute une ligne d'historique       → si UTILISATEUR et solde < 0 : ComptesService.applyAgiosIfNeeded()
                                           → publie un événement AUTOMATIQUE (ignoré par AgiosEventListener,
                                             ajouté à l'historique par l'autre listener)
```

Détail et discussion dans [[Evenements]].

---

## ⚖️ Compromis et concessions (à discuter)

Une architecture n'est jamais « pure » à 100 %. Voici ce que ce projet assume — ou cache :

1. **Annotations dans le domain.** `@MouvementCompteObserver` est une annotation Java standard (donc autorisée), mais ses
   paramètres sont des **expressions SpEL en chaînes** (`"#p1.identifier"`) évaluées par l'aspect Spring. Le domain ne dépend
   pas de Spring *à la compilation*, mais il est couplé à lui *par convention*. Alternative « pure » : un port sortant
   explicite `MouvementPublisher` appelé par le service — plus verbeux, mais le flux devient lisible et testable sans AOP.
2. **Événements implicites.** Rien dans `ComptesService.create()` ne montre qu'un événement part, ni que deux listeners
   modifieront ensuite le compte. C'est le prix du découplage.
3. **Accès concurrents.** Les deux listeners relisent puis réécrivent le `Client` entier (comptes imbriqués) en parallèle :
   deux écritures simultanées peuvent s'écraser (*lost update*). Pistes : version optimiste (`@Version`), granularité
   d'agrégat, ou traitement séquentiel.
4. **Trois représentations d'un client.** DTO (REST), modèle métier, entité MongoDB : trois classes et deux mappers pour une
   même notion. C'est le coût de l'isolation ; sur un petit projet, on peut juger qu'il est excessif.
5. **Un seul port.** `ClientStorageProvider` sert à la fois clients et comptes, car le compte est imbriqué dans le client
   (agrégat). C'est cohérent avec MongoDB, moins avec une base relationnelle.

---

## 🎯 SOLID dans le projet

| Principe | Illustration |
|---|---|
| **S** — responsabilité unique | un module = une raison de changer ; un validateur = une règle |
| **O** — ouvert/fermé | ajouter un adaptateur ou un validateur sans modifier l'existant (ex. le module MCP) |
| **L** — substitution | `ClientsServiceValidator` remplace `ClientsService` partout où ce dernier est attendu |
| **I** — ségrégation | port étroit et ciblé (`ClientStorageProvider`), pas d'interface « fourre-tout » |
| **D** — inversion des dépendances | le domain *définit* `ClientStorageProvider`, `adapters-out-bdd` *l'implémente* |

---

## 📚 Voir aussi

[[Regles-Architecture]] · [[Evenements]] · [[Validation]] · [[Design-Patterns]] · [[Technologies]] · [[Tests]]
