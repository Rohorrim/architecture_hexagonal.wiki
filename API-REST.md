# 🌐 API REST

Documentation complète de l'API REST du projet Architecture Bancaire.

[[Home]] > API REST

---

## Base URL

```
http://localhost:8080/api/imt/v1
```

## Table des matières

- [Endpoints Clients](#endpoints-clients)
- [Endpoints Comptes](#endpoints-comptes)
- [Codes de réponse HTTP](#codes-de-réponse-http)
- [Gestion des erreurs](#gestion-des-erreurs)
- [Collection Postman](#collection-postman)

---

## Endpoints Clients

### 📋 Récupérer tous les clients

Retourne la liste de tous les clients enregistrés.

```http
GET /clients
```

**Réponse 200 OK :**
```json
[
  {
    "identifier": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "lastname": "Dupont",
    "firstname": "Jean",
    "genre": "HOMME"
  }
]
```

**Exemple cURL :**
```bash
curl http://localhost:8080/api/imt/v1/clients
```

---

### 📄 Récupérer un client spécifique

Retourne les détails d'un client par son identifiant.

```http
GET /clients/{idClient}
```

**Paramètres :**
- `idClient` (path) : UUID du client

**Réponse 200 OK :**
```json
{
  "identifier": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "lastname": "Dupont",
  "firstname": "Jean",
  "genre": "HOMME"
}
```

**Réponse 404 Not Found :**
```json
{
  "message": "Le client d'identifiant 3fa85f64-5717-4562-b3fc-2c963f66afa6 n'a pas été trouvé."
}
```

**Exemple cURL :**
```bash
curl http://localhost:8080/api/imt/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6
```

---

### ➕ Créer un client

Crée un nouveau client dans le système.

```http
POST /clients
Content-Type: application/json
```

**Body :**
```json
{
  "lastname": "Dupont",
  "firstname": "Jean",
  "genre": "HOMME"
}
```

**Champs :**
- `lastname` (string, required) : Nom de famille (lettres et espaces, 1-250 caractères)
- `firstname` (string, required) : Prénom (lettres et espaces, 1-250 caractères)
- `genre` (string, required) : Genre du client (`HOMME` ou `FEMME`)

**Réponse 201 Created :**
```json
{
  "identifier": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "lastname": "Dupont",
  "firstname": "Jean",
  "genre": "HOMME"
}
```

**Réponse 400 Bad Request :**
```json
{
  "message": "Le nom n'est pas valide : il doit être composé uniquement de lettre et d'espace et doit faire entre 1 et 250 caractères"
}
```

**Exemple cURL :**
```bash
curl -X POST http://localhost:8080/api/imt/v1/clients \
  -H "Content-Type: application/json" \
  -d '{
    "lastname": "Dupont",
    "firstname": "Jean",
    "genre": "HOMME"
  }'
```

---

### ✏️ Modifier un client

Met à jour partiellement les informations d'un client existant (PATCH).

```http
PATCH /clients/{idClient}
Content-Type: application/json
```

**Paramètres :**
- `idClient` (path) : UUID du client

**Body (tous les champs sont optionnels) :**
```json
{
  "lastname": "Martin",
  "firstname": "Pierre",
  "genre": "HOMME"
}
```

**Réponse 204 No Content**

Pas de corps de réponse. Le client a été mis à jour avec succès.

**Réponse 404 Not Found :**
```json
{
  "message": "Le client d'identifiant 3fa85f64-5717-4562-b3fc-2c963f66afa6 n'a pas été trouvé."
}
```

**Exemple cURL :**
```bash
curl -X PATCH http://localhost:8080/api/imt/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6 \
  -H "Content-Type: application/json" \
  -d '{
    "lastname": "Martin"
  }'
```

---

### ❌ Supprimer un client

Supprime un client du système.

```http
DELETE /clients/{idClient}
```

**Paramètres :**
- `idClient` (path) : UUID du client

**Réponse 204 No Content**

Pas de corps de réponse. Le client a été supprimé avec succès.

**Réponse 404 Not Found :**
```json
{
  "message": "Le client d'identifiant 3fa85f64-5717-4562-b3fc-2c963f66afa6 n'a pas été trouvé."
}
```

**Exemple cURL :**
```bash
curl -X DELETE http://localhost:8080/api/imt/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6
```

---

## Endpoints Comptes

### 📋 Récupérer les comptes d'un client

Retourne tous les comptes bancaires d'un client spécifique.

```http
GET /clients/{idClient}/comptes
```

**Paramètres :**
- `idClient` (path) : UUID du client

**Réponse 200 OK :**
```json
[
  {
    "identifier": "7f8d9e4a-1234-5678-9abc-def012345678",
    "clientIdentifier": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "name": "Compte Courant",
    "typeCompte": "COMPTE_COURANT",
    "solde": 1500.0
  },
  {
    "identifier": "8a9b0c1d-2345-6789-abcd-ef0123456789",
    "clientIdentifier": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "name": "Livret A",
    "typeCompte": "LIVRET_A",
    "solde": 5000.0
  }
]
```

**Exemple cURL :**
```bash
curl http://localhost:8080/api/imt/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/comptes
```

---

### 📄 Récupérer un compte spécifique

Retourne les détails d'un compte bancaire.

```http
GET /clients/{idClient}/comptes/{idCompte}
```

**Paramètres :**
- `idClient` (path) : UUID du client
- `idCompte` (path) : UUID du compte

**Réponse 200 OK :**
```json
{
  "identifier": "7f8d9e4a-1234-5678-9abc-def012345678",
  "clientIdentifier": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "Compte Courant",
  "typeCompte": "COMPTE_COURANT",
  "solde": 1500.0
}
```

---

### ➕ Créer un compte

Crée un nouveau compte bancaire pour un client.

```http
POST /clients/{idClient}/comptes
Content-Type: application/json
```

**Paramètres :**
- `idClient` (path) : UUID du client propriétaire

**Body :**
```json
{
  "name": "Mon Compte Courant",
  "typeCompte": "COMPTE_COURANT",
  "solde": 1000.0
}
```

**Champs :**
- `name` (string, required) : Nom du compte (lettres, chiffres, underscore, tiret, 1-250 car.)
- `typeCompte` (string, required) : Type de compte (`COMPTE_COURANT`, `LIVRET_A`, ou `LDDS`)
- `solde` (number, required) : Solde initial du compte

**Réponse 201 Created :**
```json
{
  "identifier": "7f8d9e4a-1234-5678-9abc-def012345678",
  "clientIdentifier": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "Mon Compte Courant",
  "typeCompte": "COMPTE_COURANT",
  "solde": 1000.0
}
```

**Exemple cURL :**
```bash
curl -X POST http://localhost:8080/api/imt/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/comptes \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Mon Compte Courant",
    "typeCompte": "COMPTE_COURANT",
    "solde": 1000.0
  }'
```

---

### 💰 Effectuer un mouvement

Effectue un dépôt ou un retrait sur un compte.

```http
POST /clients/{idClient}/comptes/{idCompte}/mouvement
Content-Type: application/json
```

**Paramètres :**
- `idClient` (path) : UUID du client
- `idCompte` (path) : UUID du compte

**Body :**
```json
{
  "montant": 500.0
}
```

**Champs :**
- `montant` (number, required) : Montant du mouvement
  - **Positif** = dépôt
  - **Négatif** = retrait

**Réponse 200 OK :**
```json
{
  "identifier": "7f8d9e4a-1234-5678-9abc-def012345678",
  "clientIdentifier": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "Mon Compte Courant",
  "typeCompte": "COMPTE_COURANT",
  "solde": 1500.0
}
```

**Exemple cURL (dépôt) :**
```bash
curl -X POST http://localhost:8080/api/imt/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/comptes/7f8d9e4a-1234-5678-9abc-def012345678/mouvement \
  -H "Content-Type: application/json" \
  -d '{
    "montant": 500.0
  }'
```

**Exemple cURL (retrait) :**
```bash
curl -X POST http://localhost:8080/api/imt/v1/clients/3fa85f64-5717-4562-b3fc-2c963f66afa6/comptes/7f8d9e4a-1234-5678-9abc-def012345678/mouvement \
  -H "Content-Type: application/json" \
  -d '{
    "montant": -200.0
  }'
```

---

## Codes de réponse HTTP

| Code | Nom | Description |
|------|-----|-------------|
| `200` | OK | Succès - ressource récupérée |
| `201` | Created | Ressource créée avec succès |
| `204` | No Content | Succès - pas de contenu à retourner (update/delete) |
| `400` | Bad Request | Données invalides (validation échouée) |
| `404` | Not Found | Ressource non trouvée |
| `500` | Internal Server Error | Erreur serveur interne |

---

## Gestion des erreurs

### Format des erreurs

Toutes les erreurs retournent un objet JSON avec le message d'erreur :

```json
{
  "message": "Description de l'erreur"
}
```

### Erreurs de validation

Lorsque les données ne passent pas la validation :

**Exemple - nom invalide :**
```json
{
  "message": "Le nom n'est pas valide : il doit être composé uniquement de lettre et d'espace et doit faire entre 1 et 250 caractères"
}
```

**Exemple - genre invalide :**
```json
{
  "message": "Le genre doit être HOMME ou FEMME"
}
```

### Erreurs métier

**Exemple - client non trouvé :**
```json
{
  "message": "Le client d'identifiant 3fa85f64-5717-4562-b3fc-2c963f66afa6 n'a pas été trouvé."
}
```

**Exemple - solde insuffisant :**
```json
{
  "message": "Solde insuffisant pour effectuer ce retrait"
}
```

---

## Types de données

### GenreEnum

Valeurs possibles :
- `HOMME`
- `FEMME`

### TypeCompteEnum

Valeurs possibles :
- `COMPTE_COURANT` : Compte courant sans limite de retrait, agios si négatif
- `LIVRET_A` : Compte d'épargne réglementé
- `LDDS` : Livret de Développement Durable et Solidaire

---

## Collection Postman

Une collection Postman complète est disponible pour tester l'API.

**Emplacement :** `externals/postman/architecture.postman_collection.json`

### Import dans Postman

1. Ouvrir Postman
2. File → Import
3. Sélectionner le fichier `architecture.postman_collection.json`
4. La collection "Architecture Bancaire" sera importée avec tous les endpoints

### Utilisation

La collection contient des exemples pour :
- ✅ CRUD complet des clients
- ✅ CRUD complet des comptes
- ✅ Mouvements (dépôts/retraits)
- ✅ Gestion des erreurs

---

## Exemples de scénarios

### Scénario 1 : Créer un client avec compte

```bash
# 1. Créer le client
CLIENT_ID=$(curl -X POST http://localhost:8080/api/imt/v1/clients \
  -H "Content-Type: application/json" \
  -d '{"lastname":"Dupont","firstname":"Jean","genre":"HOMME"}' \
  | jq -r '.identifier')

# 2. Créer un compte pour ce client
curl -X POST http://localhost:8080/api/imt/v1/clients/$CLIENT_ID/comptes \
  -H "Content-Type: application/json" \
  -d '{"name":"Compte Principal","typeCompte":"COMPTE_COURANT","solde":1000.0}'
```

### Scénario 2 : Effectuer des opérations bancaires

```bash
# Dépôt de 500€
curl -X POST http://localhost:8080/api/imt/v1/clients/$CLIENT_ID/comptes/$COMPTE_ID/mouvement \
  -H "Content-Type: application/json" \
  -d '{"montant":500.0}'

# Retrait de 200€
curl -X POST http://localhost:8080/api/imt/v1/clients/$CLIENT_ID/comptes/$COMPTE_ID/mouvement \
  -H "Content-Type: application/json" \
  -d '{"montant":-200.0}'
```

---

## Voir aussi

- [[Modeles-Donnees]] - Description des modèles
- [[Validation]] - Règles de validation
- [[Installation]] - Configuration de l'API

---

[[Home]] | ← [[Installation]] | [[Modeles-Donnees]] →

