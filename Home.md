# 🏦 Architecture Bancaire - Gestion de Clients et Comptes

Bienvenue sur le wiki du projet **Architecture Bancaire** ! Cette application démontre l'utilisation de l'**Architecture Hexagonale** (Ports & Adapters) avec une séparation modulaire stricte.

## 📖 Vue d'ensemble

Application Spring Boot de gestion de clients et de comptes bancaires, développée dans le cadre d'un cours universitaire sur l'architecture logicielle à l'IMT.

### 🎯 Objectifs pédagogiques

- ✅ Démonstration d'une **Architecture Hexagonale** complète
- ✅ Séparation stricte en **6 modules Maven**
- ✅ Domain **framework-agnostic** (sans Spring)
- ✅ Application des principes **SOLID**
- ✅ Utilisation des **Design Patterns** (Chain of Responsibility, Observer)
- ✅ **Ports & Adapters** pour découpler le métier des technologies

---

## 🏗️ Architecture Modulaire

```
┌─────────────────────────────────────────┐
│          application                    │
│   (Composition & Démarrage Spring)      │
└────────────┬────────────────────────────┘
             │
    ┌────────┴────────┐
    │                 │
┌───▼────┐       ┌───▼─────┐
│Adapters│       │ Adapters│
│  IN    │       │  OUT    │
└───┬────┘       └────┬────┘
    │                 │
    │    ┌──────┐     │
    └────► domain◄────┘
         │🎯 PUR │
         └───────┘
```

### 📦 Les 6 Modules Maven

1. **`domain`** - Cœur métier pur (PAS de Spring)
2. **`adapters-in-rest`** - API REST (contrôleurs)
3. **`adapters-in-listeners`** - Event Listeners asynchrones
4. **`adapters-out-bdd`** - Persistance MongoDB
5. **`adapters-out-writers`** - Publication d'événements
6. **`application`** - Assemblage et démarrage

---

## 📚 Documentation

### 🏗️ Architecture et Conception

- **[[Architecture]]** - Architecture hexagonale détaillée, modules Maven, flux de données
- **[[Design-Patterns]]** - Design Patterns du Gang of Four (GOF) utilisés
- **[[Technologies]]** - Stack technique et dépendances

### 🚀 Démarrage

- **[[Installation]]** - Guide d'installation et configuration
- **[[API-REST]]** - Documentation complète de l'API REST

### 📘 Référence Technique

- **[[Modeles-Donnees]]** - Description des modèles Client, Compte et énumérations
- **[[Validation]]** - Architecture de validation métier (Chain of Responsibility)
- **[[Evenements]]** - Gestion événementielle avec Spring Events (Pattern Observer)

### 🧪 Tests et Qualité

- **[[Tests]]** - Guide des tests et bonnes pratiques

---

## ✨ Fonctionnalités principales

### Gestion des clients
- ✅ Créer un nouveau client avec validation métier
- ✅ Consulter tous les clients ou un client spécifique
- ✅ Modifier les informations d'un client (PATCH)
- ✅ Supprimer un client

### Gestion des comptes bancaires
- ✅ Créer un compte bancaire pour un client
- ✅ Consulter les comptes d'un client
- ✅ Effectuer des mouvements (dépôts/retraits)
- ✅ Application automatique des agios (événementiel asynchrone)

### Types de comptes supportés
- **Compte Courant** : sans limite de retrait, agios automatiques
- **Livret A** : compte d'épargne réglementé
- **LDDS** : Livret de Développement Durable et Solidaire

### Fonctionnalités avancées (Architecture)
- 🎯 **Domain pur** : Logique métier sans dépendance framework
- 🔌 **Ports & Adapters** : Découplage complet métier/technique
- 📦 **Modules Maven** : Séparation stricte des responsabilités
- ✅ **Validation robuste** : Chain of Responsibility + Jakarta Validation
- 📡 **Événements asynchrones** : Pattern Observer avec Spring Events
- 🧪 **Testabilité** : Tests unitaires du domain sans Spring

---

## 🚀 Démarrage rapide

### 🪟 Windows - Avec les scripts fournis (Recommandé)

**Terminal 1 - MongoDB**
```bash
start-mongodb.bat
```

**Terminal 2 - Application**
```bash
start-application.bat
```

### 🛠️ Manuel - Ligne de commande

**Terminal 1 - MongoDB**

```bash
# Démarrer MongoDB avec le répertoire de données du projet
mongod.exe --dbpath /c/Users/A388771/local/IMT/architecture/externals/mongo
```

**Terminal 2 - Application**

```bash
# Cloner le projet (si pas déjà fait)
git clone <url-du-projet>
cd architecture

# Compiler tous les modules
mvn clean install

# Lancer l'application
cd application
mvn spring-boot:run
```

### 🎯 Accès

L'application sera accessible sur : `http://localhost:8080/api/imt/v1`

**Alternative avec Docker** : Vous pouvez aussi utiliser MongoDB via Docker :
```bash
docker run -d -p 27017:27017 --name mongodb mongo:latest
```

---

## 🎓 Points Clés pour le Cours

### Architecture Hexagonale
- **Le domain ne connaît PAS Spring** → Framework-agnostic
- **Les Ports** sont des interfaces définies dans le domain
- **Les Adapters** implémentent les ports (IN = primaires, OUT = secondaires)
- **L'Application** assemble tout via `ControllerConfiguration.java`

### Avantages Pédagogiques
1. **Changement de BDD facile** : MongoDB → PostgreSQL sans toucher au domain
2. **Tests unitaires purs** : Tester le métier sans Spring/MongoDB
3. **Réutilisabilité** : Le domain peut servir dans une app batch/desktop
4. **Protection du métier** : Le code métier survit aux changements technologiques

---

## 🔗 Ressources

- [Collection Postman](../externals/postman/architecture.postman_collection.json) - Tests de l'API
- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Spring Data MongoDB](https://spring.io/projects/spring-data-mongodb)

## 👨‍💻 Auteur

**Emmanuel WAGUET**  
Projet réalisé dans le cadre du TP Architecture - IMT

---

_Dernière mise à jour : Octobre 2025_

