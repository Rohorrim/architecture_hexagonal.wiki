# 🌐 API REST

Référence de l'adaptateur `adapters-in-rest`.

[[Home]] > API REST

---

## 📍 Généralités

- **URL de base** : `http://localhost:8080/api/imt/v1`
- **Format** : JSON (`Content-Type: application/json`)
- **Identifiants** : UUID, générés par le serveur
- **Authentification** : aucune
- **Collection Postman** : `externals/postman/architecture.postman_collection.json`

| Ressource | Chemin |
|---|---|
| Clients | `/clients` |
| Comptes d'un client | `/clients/{idClient}/comptes` |

> L'API **ne propose pas** d'endpoint de dépôt/retrait. Le solde se modifie par `PATCH` sur le compte.

---

## 👤 Clients

| Méthode | Chemin | Corps | Succès |
|---|---|---|---|
| `GET` | `/clients` | — | `200` + liste |
| `POST` | `/clients` | `ClientInput` | `201` + client créé |
| `GET` | `/clients/{idClient}` | — | `200` + client |
| `PATCH` | `/clients/{idClient}` | champs à modifier | `204` |
| `DELETE` | `/clients/{idClient}` | — | `204` |

**Créer un client**

```bash
curl -X POST http://localhost:8080/api/imt/v1/clients -H "Content-Type: application/json" \
     -d '{"lastname":"Dupont","firstname":"David","genre":"HOMME"}'
```
```json
{ "identifier": "d9eb1df0-09b3-4897-b761-b7aeb6c88b9c", "lastname": "Dupont", "firstname": "David", "genre": "HOMME" }
```

| Champ | Règles |
|---|---|
| `lastname`, `firstname` | obligatoires ; lettres et espaces, 1 à 250 caractères |
| `genre` | `HOMME`, `FEMME` ou `NON_COMMUNIQUER` |

**Modifier partiellement** — seuls les champs fournis changent :

```bash
curl -X PATCH http://localhost:8080/api/imt/v1/clients/{idClient} -H "Content-Type: application/json" -d '{"firstname":"David2"}'
```

---

## 🏦 Comptes

| Méthode | Chemin | Corps | Succès |
|---|---|---|---|
| `GET` | `/clients/{idClient}/comptes` | — | `200` + liste |
| `POST` | `/clients/{idClient}/comptes` | `CompteInput` | `201` + compte créé |
| `GET` | `/clients/{idClient}/comptes/{idCompte}` | — | `200` + compte |
| `PATCH` | `/clients/{idClient}/comptes/{idCompte}` | champs à modifier | `204` |
| `DELETE` | `/clients/{idClient}/comptes/{idCompte}` | — | `204` |

**Créer un compte** (le solde initial est toujours `0.0`)

```bash
curl -X POST http://localhost:8080/api/imt/v1/clients/{idClient}/comptes -H "Content-Type: application/json" \
     -d '{"name":"Courant","type":"COMPTE_COURANT"}'
```
```json
{ "identifier": "1d9cd8e9-62bd-4359-b5bc-41eae9a9c2d4", "name": "Courant", "type": "COMPTE_COURANT", "solde": 0.0 }
```

| Champ | Règles |
|---|---|
| `name` | obligatoire ; lettres, chiffres (sauf `0`), `_` et `-`, **sans espace** ; 1 à 250 caractères ; unique par client pour un type donné |
| `type` | `COMPTE_COURANT`, `LIVRET_A` ou `LDDS` |

**Modifier un compte** (nom, type et/ou solde)

```bash
curl -X PATCH http://localhost:8080/api/imt/v1/clients/{idClient}/comptes/{idCompte} -H "Content-Type: application/json" \
     -d '{"solde": -50.0}'
```

Effets asynchrones après un `POST` ou un `PATCH` de compte (voir [[Evenements]]) : ajout d'une ligne d'historique, et, si le solde est
négatif, prélèvement de 5 € d'agios. Ils sont visibles quelques instants plus tard dans la base ; l'API REST n'expose pas
l'historique.

---

## ❗ Erreurs

Toutes les erreurs ont ce format (`ExceptionOutput`) :

```json
{ "type": "NotFoundException", "message": "Le client d'identifiant … n'a pas été trouvé.", "timestamp": "2026-12-10T19:00:00", "path": "/api/imt/v1/clients/…" }
```

| Code | `type` | Quand |
|---|---|---|
| `400` | `BadRequestException` | contrainte non respectée, genre ou type inconnu |
| `404` | `NotFoundException` | client inexistant (GET/PATCH client, création de compte) |
| `409` | `ConflictException` | client ou compte déjà existant |
| `500` | `RuntimeException`, `IllegalArgumentException`… | voir ci-dessous |

### 🐞 Limites connues (pistes d'amélioration)

Ces comportements sont couverts par les tests actuels mais ne sont probablement pas ceux que l'on souhaiterait :

- Un **compte inexistant** (ou appartenant à un autre client) renvoie **500 `RuntimeException`** au lieu de 404 — voir
  `shouldNotExposeAccountThroughAnotherClient` dans `ClientsAndComptesControllerIntegrationTest`. Le contrôleur lève une
  `RuntimeException` là où il devrait lever `NotFoundException`.
- Un **identifiant qui n'est pas un UUID** déclenche `UUID.fromString` → exception non métier → 500 (devrait être 400).

---

## 🧪 Parcours de test

1. `POST /clients` → noter `identifier` (`$CLIENT_ID`)
2. `POST /clients/$CLIENT_ID/comptes` `{"name":"Courant","type":"COMPTE_COURANT"}` → noter `identifier` (`$COMPTE_ID`)
3. `PATCH /clients/$CLIENT_ID/comptes/$COMPTE_ID` `{"solde": -100}`
4. Attendre une seconde, puis `GET /clients/$CLIENT_ID/comptes/$COMPTE_ID` → `solde` vaut `-105.0` (agios appliqués)

---

[[Home]] | [[Modeles-Donnees]] | [[Validation]]
