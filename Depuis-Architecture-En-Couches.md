# 🔀 Depuis l'architecture en couches

Ce projet est la **suite** du TP [`architecture`](https://github.com/Narandil/architecture), construit commit par commit
(REST → métier → BDD → validateurs → événements → tests). C'est **la même application**, mêmes URL, mêmes règles ;
seule l'organisation du code change. Cette page montre le chemin de l'un à l'autre.

[[Home]] > Depuis l'architecture en couches

---

## 🧭 Pourquoi migrer ?

Dans le projet en couches, le schéma « interfaces → métier → infrastructure » est respecté **sur le papier**. Une mesure par `import`
montre que :

| Constat dans `architecture` | Conséquence |
|---|---|
| `business` importe `infrastructures` (6 classes) **et** `infrastructures` importe `business` (6 classes) | un **cycle** : on ne peut pas isoler le métier |
| `ClientsService` possède un attribut de type `ClientsBddService` (classe concrète) | changer de base = modifier le métier |
| `@Service` (Spring) dans le métier | le métier dépend du framework |
| aucun test ne vérifie le sens des dépendances | la règle n'est qu'une convention |

L'hexagonal répond à chacun : **port** (interface) dans le domaine, dépendance **inversée**, domaine sans Spring, règles
**vérifiées** par ArchUnit ([[Regles-Architecture]]).

---

## 🗺️ Où est passé chaque élément ?

| Projet en couches (`architecture`) | Projet hexagonal (ce dépôt) |
|---|---|
| `business/**` (services, validateurs, modèles, exceptions) | module `domain` — **mêmes noms de packages** (`business/…`) |
| `ClientsBddService` utilisé directement par le métier | **port** `ClientStorageProvider` (dans `domain`), implémenté par `ClientsBddService` (module `adapters-out-bdd`) |
| `infrastructures/bdd/**` (repository, entités, mappers) | module `adapters-out-bdd` |
| `infrastructures/events/**` — aspect `MouvementCompteEventPublisher` | module `adapters-out-writers` |
| `MouvementCompteEvent` (dans `infrastructures`) | `domain` : `business/comptes/events/MouvementCompteEvent` — **le contrat appartient au domaine** |
| `interfaces/rest/**` | module `adapters-in-rest` |
| `interfaces/events/**` (listeners) | module `adapters-in-listeners` |
| `@Service` sur les services métier | supprimé : les services sont créés par `ControllerConfiguration` (module `application`) |
| `ArchitectureApplication` | module `application` (point de composition) |
| *(rien)* | `ArchitectureRulesTest` : tests ArchUnit |
| *(rien)* | module `adapters-in-mcp` : nouvel adaptateur entrant, **sans toucher au domaine** |

---

## 🔬 Le changement clé, en code

**Avant** (`architecture`) — le métier connaît l'infrastructure :

```java
@Service
public class ClientsService {
    protected ClientsBddService service;          // classe concrète, couche infrastructure
```

**Après** (ce dépôt) — le métier déclare un besoin, l'infrastructure s'y plie :

```java
// domain : un port (interface), aucune dépendance technique
public interface ClientStorageProvider {
    boolean exist(UUID id);  Collection<Client> getAll();  Optional<Client> get(UUID id);  Client save(Client c);  void delete(UUID id);
}

// domain : le service dépend du port
public class ClientsService {
    protected ClientStorageProvider service;
```

```java
// adapters-out-bdd : l'adaptateur implémente le port (la flèche pointe vers le domaine)
public class ClientsBddService implements ClientStorageProvider { … }
```

Le sens de la dépendance **s'inverse** : `adapters-out-bdd` dépend de `domain`, plus l'inverse. Maven refuse même de compiler un
`domain` qui importerait un adaptateur, puisqu'il ne l'a pas dans son `pom.xml`.

---

## 🧗 Exercice : faire la migration

Sur une copie du projet `architecture` (état final), dans cet ordre, en gardant les tests verts :

1. Extraire une interface `ClientStorageProvider` à partir des méthodes de `ClientsBddService` utilisées par le métier.
2. Faire dépendre `ClientsService`/`ComptesService` de l'interface ; faire implémenter l'interface par `ClientsBddService`.
3. Déplacer `MouvementCompteEvent` dans le métier (le publisher et les listeners en dépendent, pas l'inverse).
4. Retirer `@Service` du métier et instancier les services dans une classe de configuration.
5. Découper en modules Maven et vérifier que le compilateur refuse les mauvaises dépendances.
6. Écrire les règles ArchUnit de [[Regles-Architecture]] et casser volontairement une règle pour voir le test échouer.

---

## 🔍 Ce que la migration a changé… et cassé

Une migration à comportement constant se vérifie en comparant les deux projets. Une différence est apparue puis a été corrigée :

- **`PATCH` d'un compte** : dans `architecture`, `CompteUpdateInput.from` part de `alreadySaved.toBuilder()` et **conserve l'historique**.
  Lors de la migration, il avait été réécrit avec `Compte.builder()` : l'historique et le `clientIdentifier` n'étaient plus recopiés, et
  **le PATCH effaçait l'historique du compte**. Corrigé (retour à `toBuilder()`) et verrouillé par `CompteUpdateInputTest`.

Moralité : changer l'architecture sans changer le comportement exige des **tests de caractérisation**. Ici, aucun test ne couvrait
l'historique après un PATCH ; le défaut est passé inaperçu jusqu'à une comparaison manuelle. Voir aussi [[Tests]].

---

[[Home]] | [[Architecture]] | [[Regles-Architecture]]
