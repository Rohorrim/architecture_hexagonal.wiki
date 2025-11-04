# 🔔 Gestion des Événements

Comment le projet réagit à un mouvement sur un compte, **sans que le service métier ne sache qui réagit** (pattern Observer).

[[Home]] > Événements

---

## 🎯 Ce que ça fait, concrètement

Quand un **utilisateur** crée ou modifie un compte :

1. le compte est enregistré (réponse HTTP immédiate) ;
2. en tâche de fond, une **ligne d'historique** est ajoutée au compte ;
3. en tâche de fond aussi, si le solde est **négatif**, **5 € d'agios** sont prélevés (constante `MONTANT_AGIOS` de `ComptesService`) ;
4. ce prélèvement est lui-même un événement (type `AUTOMATIQUE`) : il est inscrit dans l'historique, mais ne redéclenche pas d'agios.

---

## 🧩 Les acteurs

| Rôle | Classe | Module |
|---|---|---|
| **Déclaration** (quoi publier) | annotation `@MouvementCompteObserver` posée sur les méthodes de `ComptesService` | `domain` |
| **Événement** | `MouvementCompteEvent(clientIdentifier, compteIdentifier, message, type)` — un `record`, donc immuable | `domain` |
| **Type** | `MouvementCompteType` : `UTILISATEUR` ou `AUTOMATIQUE` | `domain` |
| **Publication** | `MouvementCompteEventPublisher` — un **aspect** Spring AOP (`@AfterReturning`) | `adapters-out-writers` |
| **Observeur 1** | `MouvementCompteEventListener` — ajoute le message à l'historique | `adapters-in-listeners` |
| **Observeur 2** | `AgiosEventListener` — applique les agios si type `UTILISATEUR` | `adapters-in-listeners` |
| **Asynchronisme** | `@EnableAsync` sur `ArchitectureApplication` + `@Async` sur les listeners | `application`, `adapters-in-listeners` |

---

## 🔍 Le code, pas à pas

### 1. Le service *déclare* qu'un événement doit partir

```java
// domain — ComptesService
@MouvementCompteObserver(
        message = "Création du compte",
        type = MouvementCompteType.UTILISATEUR,
        compteIdentifierExpression = "#p1.identifier"      // expression SpEL : identifiant du 2ᵉ paramètre
)
public Compte create(final UUID clientIdentifier, final Compte newCompte) throws ImtException { … }
```

Valeurs par défaut de l'annotation : `clientIdentifierExpression = "#p0"` (1ᵉʳ paramètre) et `doesPublish = "true"`.
Pour `applyAgiosIfNeeded`, `doesPublish = "#result"` : **on ne publie que si des agios ont réellement été prélevés**.

### 2. L'aspect *publie* après le succès

```java
// adapters-out-writers — MouvementCompteEventPublisher
@AfterReturning(value = "@annotation(observer)", returning = "result", argNames = "joinPoint,observer,result")
public void publierMouvement(JoinPoint joinPoint, MouvementCompteObserver observer, Object result) {
    // évalue doesPublish ; si vrai, évalue les expressions SpEL, puis :
    publisher.publishEvent(new MouvementCompteEvent(clientId, compteId, observer.message(), observer.type()));
}
```

`@AfterReturning` : rien n'est publié si la méthode lève une exception (ex. client inconnu).

### 3. Les listeners *réagissent*, en parallèle

```java
// adapters-in-listeners — AgiosEventListener
@Async
@EventListener
public void onMouvementCompteEvent(final MouvementCompteEvent event) {
    if (event.type() == null || MouvementCompteType.AUTOMATIQUE.equals(event.type())) return;   // anti-boucle
    comptesService.applyAgiosIfNeeded(event.clientIdentifier(), event.compteIdentifier());
}
```

L'**anti-boucle** est essentiel : sans lui, prélever des agios publierait un événement qui prélèverait des agios…

---

## 🔁 Scénario complet

```
PATCH /clients/C/comptes/A   {"solde": -50}
   │
   ▼ ComptesServiceValidator.update()   (@MouvementCompteObserver, UTILISATEUR)           ← HTTP 204
   │
   ▼ aspect → MouvementCompteEvent(C, A, "Mise à jour du compte", UTILISATEUR)
        ├──► MouvementCompteEventListener : historique += "Mise à jour du compte"
        └──► AgiosEventListener           : solde -50 < 0 → solde = -55
                                              └─► aspect (doesPublish = #result = true)
                                                  → MouvementCompteEvent(…, "Application automatique des agios", AUTOMATIQUE)
                                                       ├──► MouvementCompteEventListener : historique += "Application automatique des agios"
                                                       └──► AgiosEventListener           : AUTOMATIQUE → ignoré
```

---

## ⚖️ Pourquoi cette conception ? Et ses limites

**Ce qui est bien**
- Le service métier ne connaît ni Spring Events, ni les listeners : on ajoute un observeur (audit, notification…) sans le modifier.
- L'événement est un contrat du **domain** : publisher et listeners dépendent de lui, pas l'un de l'autre.
- Les listeners appellent des **services métier** (`ComptesService`) : la logique reste dans le domain.

**À discuter** (voir aussi [[Architecture]], section « Compromis »)
- 🔸 **Couplage caché** : `@MouvementCompteObserver` est une annotation du domain mais son *sens* n'existe que grâce à un aspect
  Spring. Variante plus explicite : un port sortant `MouvementPublisher` appelé dans le service.
- 🔸 **Flux invisible** : à la lecture de `create()`, rien n'indique les effets de bord asynchrones.
- 🔸 **Concurrence (risque)** : les deux listeners lisent puis réécrivent le `Client` complet en parallèle ; une mise à jour peut
  en écraser une autre (*lost update*). Une ligne d'historique peut ainsi manquer si deux événements se suivent de très près.
- 🔸 **Erreurs silencieuses** : une exception dans un listener `@Async` ne remonte pas à l'appelant HTTP ; elle est seulement journalisée.
- 🔸 **Tests** : l'asynchronisme impose d'attendre le résultat (voir `awaitAccountHistory` dans `ClientsAndComptesControllerIntegrationTest`, qui utilise Awaitility) plutôt que d'asserter immédiatement.

---

## 🧪 Tester

| Test | Ce qu'il vérifie |
|---|---|
| `MouvementCompteEventPublisherTest` (`adapters-out-writers`) | l'aspect publie (ou non) selon `doesPublish` |
| `MouvementCompteEventListenerTest`, `AgiosEventListenerTest` (`adapters-in-listeners`) | chaque listener appelle bien le service attendu |
| `ComptesServiceTest` (`domain`) | `applyAgiosIfNeeded` et `addIntoHistory` sans Spring |
| `ClientsAndComptesControllerIntegrationTest` (`application`) | de bout en bout, avec attente de l'historique |

---

## 🧗 Pistes d'exercice

1. Ajouter un listener d'**audit** qui journalise chaque événement : combien de fichiers modifiez-vous dans `domain` ? (zéro attendu.)
2. Remplacer l'annotation par un port `MouvementPublisher` : qu'y gagne-t-on, qu'y perd-on ?
3. Provoquer un *lost update* (deux événements simultanés) et le corriger avec un champ `@Version` côté MongoDB.

---

[[Home]] | ← [[Validation]] | [[Tests]] →
