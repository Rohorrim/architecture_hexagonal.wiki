# 📊 Modèles de Données

Le projet manipule **trois représentations** de la même information, une par couche. Cette page les décrit et explique pourquoi.

[[Home]] > Modèles de données

---

## 🧭 Trois représentations, trois responsabilités

```
   REST (adapters-in-rest)        DOMAIN                      MONGODB (adapters-out-bdd)
 ┌─────────────────────────┐   ┌──────────────────┐        ┌──────────────────────────┐
 │ ClientInput / Output    │◄─►│ Client           │◄──────►│ ClientEntity             │
 │ CompteInput / Output    │   │ Compte, Mouvement│        │ CompteEntity, Mouvement… │
 │ (String partout)        │   │ (types métier)   │        │ (String partout, @Document)│
 └─────────────────────────┘   └──────────────────┘        └──────────────────────────┘
        convert()/from()           modèle de référence          ClientBddMapper / CompteBddMapper
```

- Le **modèle métier** est la référence : types forts (`UUID`, enums), contraintes de validation.
- Les **DTO REST** et les **entités MongoDB** sont des détails techniques qui peuvent changer sans toucher au domain.
- Les conversions sont faites **aux frontières** : `ClientInput.convert()` / `ClientOutput.from()` côté REST, `ClientBddMapper` côté base.

---

## 🧑 `Client` (domain)

`domain/.../clients/model/Client.java` — immuable (`@Builder(toBuilder = true)`, champs `final`).

| Champ | Type | Contrainte / défaut |
|---|---|---|
| `identifier` | `UUID` | non nul ; généré (`UUID.randomUUID()`) par défaut |
| `lastname` | `String` | non nul ; lettres et espaces, 1 à 250 caractères |
| `firstname` | `String` | non nul ; lettres et espaces, 1 à 250 caractères |
| `genre` | `GenreEnum` | non nul |
| `comptes` | `Collection<Compte>` | vide par défaut |

Un client **contient** ses comptes : c'est un **agrégat**. Pour modifier un compte, on charge le client, on remplace le compte,
on sauvegarde le client entier (voir `ComptesService`).

```java
Client modifie = client.toBuilder().firstname("David2").build();   // jamais de setter : on dérive une nouvelle instance
```

## 🏦 `Compte` (domain)

| Champ | Type | Contrainte / défaut |
|---|---|---|
| `identifier` | `UUID` | non nul ; généré par défaut |
| `clientIdentifier` | `UUID` | non nul ; généré par défaut (⚠️ voir remarque ci-dessous) |
| `name` | `String` | non nul ; lettres, chiffres, `_` et `-`, 1 à 250 caractères |
| `type` | `TypeCompteEnum` | non nul |
| `solde` | `Double` | `0.0` par défaut — **aucune contrainte de signe** |
| `historique` | `Collection<Mouvement>` | vide par défaut |

> ⚠️ **Remarque** : `clientIdentifier` reçoit un UUID aléatoire par défaut et n'est pas renseigné par la conversion REST
> (`CompteInput.convert`) ; le lien réel client → compte est porté par l'imbrication dans `Client.comptes`. Ce champ est donc
> peu fiable : bon sujet de discussion (redondance, source de vérité).
> De même, le motif du nom (`[a-z-A-Z1-9_-]`) exclut le chiffre `0` et les espaces — probablement involontaire.

## 📝 `Mouvement` (domain)

Ligne d'historique d'un compte : `identifier` (UUID), `date` (`LocalDateTime.now()` par défaut), `message` (texte).
Ajoutée automatiquement par `MouvementCompteEventListener` (voir [[Evenements]]).

---

## 🔤 Énumérations

| Enum | Valeurs | Valeurs acceptées en entrée |
|---|---|---|
| `GenreEnum` | `HOMME`, `FEMME`, `NON_COMMUNIQUER`, `INCONNU` | `HOMME`, `FEMME`, `NON_COMMUNIQUER` |
| `TypeCompteEnum` | `COMPTE_COURANT`, `LIVRET_A`, `LDDS`, `INCONNU` | `COMPTE_COURANT`, `LIVRET_A`, `LDDS` |
| `MouvementCompteType` | `UTILISATEUR`, `AUTOMATIQUE` | — (usage interne) |

### Le pattern « valeur inconnue → `INCONNU` »

Une chaîne invalide n'est pas rejetée à la désérialisation : `GenreEnum.fromOrDefault("AUTRE")` renvoie `INCONNU`.
C'est ensuite un **validateur du domain** (`ClientGenreValidatorStep`, `CompteTypeValidatorStep`) qui refuse `INCONNU` avec un message
listant les valeurs acceptables. Avantage : la règle est dans le domain, pas dans le contrôleur — donc elle s'applique aussi
à un appel MCP. Voir [[Validation]].

---

## 💾 Entités MongoDB (adapters-out-bdd)

Collection `clients`, un document par client, comptes et historique **imbriqués** :

```json
{
  "_id": "d9eb1df0-09b3-4897-b761-b7aeb6c88b9c",
  "lastname": "Dupont", "firstname": "David", "genre": "HOMME",
  "comptes": [
    {
      "identifier": "1d9cd8e9-62bd-4359-b5bc-41eae9a9c2d4",
      "name": "Courant", "type": "COMPTE_COURANT", "solde": 125.0,
      "historique": [ { "identifier": "…", "date": "2026-12-10T18:00:00", "message": "Création du compte" } ]
    }
  ]
}
```

Les identifiants sont stockés en `String`, les enums par leur nom. Les entités (`ClientEntity`, `CompteEntity`, `MouvementEntity`)
sont de simples conteneurs sans logique ; `AbstractBddMapper<T, E>` impose le contrat `from(entité) → modèle` / `to(modèle) → entité`.

---

## 🌐 DTO REST (adapters-in-rest)

| DTO | Champs | Particularité |
|---|---|---|
| `ClientInput` | `lastname`, `firstname`, `genre` | création ; l'identifiant est généré côté serveur |
| `CompteInput` | `name`, `type` | création ; solde initial forcé à `0.0` |
| `ClientUpdateInput`, `CompteUpdateInput` | mêmes champs (+ `solde` pour un compte) | **PATCH partiel** via `UpdatableProperty` |
| `ClientOutput`, `ComptesOutput` | `identifier` + champs en `String` (+ `solde`) | l'historique n'est pas exposé par l'API REST |

> ✅ `CompteUpdateInput.from(...)` part de `alreadySaved.toBuilder()` (comme `ClientUpdateInput`) : un PATCH ne modifie que les champs envoyés
> et **conserve** l'historique et le `clientIdentifier` du compte. Ce comportement est verrouillé par `CompteUpdateInputTest`.
> (Une version antérieure reconstruisait un `Compte` à zéro et effaçait l'historique : voir [[Depuis-Architecture-En-Couches]].)

### `UpdatableProperty<T>` : distinguer « absent » de « null »

Dans un PATCH, `{"firstname": null}` et l'absence de `firstname` n'ont pas le même sens. `UpdatableProperty` mémorise si le champ a
été **fourni** (`makesChanges`) ou non (`empty`) ; `defaultIfNotOverwrite(valeurExistante)` renvoie la nouvelle valeur seulement si elle a été fournie.

---

[[Home]] | [[Validation]] | [[API-REST]]
