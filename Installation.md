# ⚙️ Installation et Configuration

Cette page explique comment installer et configurer le projet Architecture Bancaire.

[[Home]] > Installation

---

## 🚀 Démarrage Rapide

Voici les étapes minimales pour démarrer le projet :

### Option 1 : Avec les scripts fournis (Windows) - Recommandé

Le projet inclut des scripts batch pour faciliter le démarrage :

**1. Terminal 1 - Démarrer MongoDB**
```bash
# Double-cliquer sur le fichier ou exécuter dans un terminal
start-mongodb.bat
```

**2. Terminal 2 - Compiler et lancer l'application**
```bash
# Double-cliquer sur le fichier ou exécuter dans un terminal
start-application.bat
```

Les scripts vont :
- ✅ Vérifier/créer le répertoire de données MongoDB
- ✅ Démarrer MongoDB sur le port 27017
- ✅ Compiler tous les modules Maven
- ✅ Lancer l'application Spring Boot

### Option 2 : Manuellement

### 1. Terminal 1 - Démarrer MongoDB

```bash
# Démarrer MongoDB avec le répertoire de données du projet
mongod.exe --dbpath /c/Users/A388771/local/IMT/architecture/externals/mongo
```

**Important** : Laissez ce terminal ouvert pendant toute la durée d'utilisation de l'application.

### 2. Terminal 2 - Compiler et lancer l'application

```bash
# Se placer dans le répertoire du projet
cd C:\Users\A388771\local\IMT\architecture

# Compiler tous les modules
mvn clean install

# Lancer l'application
cd application
mvn spring-boot:run
```

### 3. Tester l'API

Ouvrez votre navigateur ou Postman :
- **URL de base** : `http://localhost:8080/api/imt/v1`
- **Endpoint test** : `GET http://localhost:8080/api/imt/v1/clients`

---

## Prérequis

Avant de commencer, assurez-vous d'avoir installé :

- ☑️ **Java 21** ou supérieur
- ☑️ **Maven 3.6+** (ou utilisez le wrapper Maven fourni)
- ☑️ **MongoDB 4.4+** (ou Docker pour l'exécuter en conteneur)
- ☑️ **Git** pour cloner le projet

### Vérification des prérequis

```bash
# Vérifier Java
java -version

# Vérifier Maven
mvn -version

# Vérifier MongoDB
mongod --version

# Vérifier Git
git --version
```

## Installation

### 1. Cloner le projet

```bash
git clone <url-du-projet>
cd architecture
```

### 2. Installer et démarrer MongoDB

Vous avez plusieurs options pour installer MongoDB :

#### Option A : Installation locale avec répertoire de données personnalisé (utilisé dans ce projet)

```bash
# Démarrer MongoDB avec le chemin de données du projet
mongod.exe --dbpath /c/Users/A388771/local/IMT/architecture/externals/mongo
```

**Avantages :**
- ✅ Données isolées par projet
- ✅ Sauvegarde facile (copie du répertoire)
- ✅ Pas besoin de service Windows

**Note** : Laissez cette fenêtre de terminal ouverte pendant l'utilisation de l'application.

#### Option B : Avec Docker (alternative)

```bash
# Télécharger et démarrer MongoDB
docker run -d -p 27017:27017 --name mongodb mongo:latest

# Vérifier que MongoDB fonctionne
docker ps
```

**Avantages :**
- ✅ Installation rapide
- ✅ Isolation complète
- ✅ Facile à supprimer

#### Option C : Service Windows

1. Télécharger MongoDB depuis [mongodb.com](https://www.mongodb.com/try/download/community)
2. Installer MongoDB Community Edition
3. Démarrer le service MongoDB :

```cmd
net start MongoDB
```


### 3. Vérifier MongoDB

```bash
# Se connecter à MongoDB
mongosh

# Dans le shell MongoDB
> show dbs
> exit
```

## Configuration

### Fichier de configuration

Le fichier principal de configuration est `src/main/resources/application.properties`.

#### Configuration par défaut

```properties
# ===================================
# Configuration MongoDB
# ===================================
spring.data.mongodb.uri=mongodb://localhost:27017/architecture
spring.data.mongodb.database=architecture

# ===================================
# Configuration Serveur
# ===================================
server.port=8080

# ===================================
# Configuration Événements Asynchrones
# ===================================
spring.task.execution.pool.core-size=2
spring.task.execution.pool.max-size=5
spring.task.execution.pool.queue-capacity=500
spring.task.execution.thread-name-prefix=async-

# ===================================
# Configuration Logging
# ===================================
logging.level.com.wgt.imt.architecture=INFO
logging.level.org.springframework=WARN
```

### Configuration avec profils

Vous pouvez créer des profils différents pour dev/prod :

#### application-dev.properties

```properties
spring.data.mongodb.uri=mongodb://localhost:27017/architecture-dev
logging.level.com.wgt.imt.architecture=DEBUG
```

#### application-prod.properties

```properties
spring.data.mongodb.uri=mongodb://prod-server:27017/architecture
logging.level.com.wgt.imt.architecture=WARN
```

**Activation d'un profil :**

```bash
# Via ligne de commande
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev

# Via variable d'environnement
export SPRING_PROFILES_ACTIVE=dev
./mvnw spring-boot:run
```

### Configuration MongoDB avancée

#### Avec authentification

```properties
spring.data.mongodb.uri=mongodb://username:password@localhost:27017/architecture?authSource=admin
```

#### Avec MongoDB Atlas (cloud)

```properties
spring.data.mongodb.uri=mongodb+srv://username:password@cluster.mongodb.net/architecture?retryWrites=true&w=majority
```

#### Avec réplica set

```properties
spring.data.mongodb.uri=mongodb://host1:27017,host2:27017,host3:27017/architecture?replicaSet=myReplicaSet
```

## Compilation et lancement

### Avec Maven Wrapper (recommandé)

Le projet inclut Maven Wrapper pour ne pas nécessiter d'installation Maven globale.

```bash
# Windows
mvnw.cmd clean install
mvnw.cmd spring-boot:run

# Linux/macOS
./mvnw clean install
./mvnw spring-boot:run
```

### Avec Maven installé

```bash
mvn clean install
mvn spring-boot:run
```

### Créer un JAR exécutable

```bash
./mvnw clean package

# Le JAR sera créé dans target/
java -jar target/architecture-0.0.1-SNAPSHOT.jar
```

## Vérification de l'installation

### 1. Vérifier que l'application démarre

Vous devriez voir dans les logs :

```
Started ArchitectureApplication in X.XXX seconds
```

### 2. Tester l'API

```bash
# Récupérer tous les clients (liste vide au départ)
curl http://localhost:8080/api/imt/v1/clients
```

**Réponse attendue :** `[]`

### 3. Créer un client de test

```bash
curl -X POST http://localhost:8080/api/imt/v1/clients \
  -H "Content-Type: application/json" \
  -d '{
    "lastname": "Dupont",
    "firstname": "Jean",
    "genre": "HOMME"
  }'
```

**Réponse attendue :** Le client créé avec un UUID

### 4. Vérifier MongoDB

```bash
# Se connecter à MongoDB
mongosh

# Utiliser la base de données
> use architecture

# Voir les collections
> show collections

# Voir les clients
> db.clients.find()
```

## Configuration IDE
**Problème** : Le port 27017 est déjà utilisé


# Windows : Vérifier que le port 27017 n'est pas utilisé

1. **Importer le projet**
# Tuer le processus si nécessaire
taskkill /PID <PID> /F
```

**Problème** : Le répertoire dbpath n'existe pas

```bash
# Créer le répertoire s'il n'existe pas
mkdir -p /c/Users/A388771/local/IMT/architecture/externals/mongo
```

**Problème** : Permissions insuffisantes

```bash
# Vérifier les permissions du répertoire
icacls C:\Users\A388771\local\IMT\architecture\externals\mongo
```

   - File → Open → Sélectionner le dossier du projet
   - Maven sera détecté automatiquement

2. **Installer le plugin Lombok**
   - File → Settings → Plugins
   - Rechercher "Lombok"
   - Installer et redémarrer

3. **Activer Annotation Processing**
   - File → Settings → Build, Execution, Deployment → Compiler → Annotation Processors
   - Cocher "Enable annotation processing"

4. **Configurer le SDK**
   - File → Project Structure → Project
   - Sélectionner Java 21

### Visual Studio Code

1. **Installer les extensions**
   - Extension Pack for Java
   - Spring Boot Extension Pack
   - Lombok Annotations Support

2. **Ouvrir le projet**
   - File → Open Folder
   - Sélectionner le dossier du projet

## Résolution des problèmes

### MongoDB ne démarre pas

```bash
# Vérifier que le port 27017 n'est pas utilisé
netstat -ano | findstr :27017

# Windows : arrêter le processus si nécessaire
taskkill /PID <PID> /F

# Redémarrer MongoDB
docker restart mongodb
```

### Erreur de connexion MongoDB

**Symptôme :** `MongoSocketOpenException`

**Solution :**
1. Vérifier que MongoDB est démarré
2. Vérifier l'URI dans `application.properties`
3. Vérifier le pare-feu

### Port 8080 déjà utilisé

**Solution 1 :** Changer le port dans `application.properties`

```properties
server.port=8081
```

**Solution 2 :** Arrêter le processus sur le port 8080

```bash
# Windows
netstat -ano | findstr :8080
taskkill /PID <PID> /F

# Linux/macOS
lsof -i :8080
kill -9 <PID>
```

### Problème de compilation Lombok

**Solution :**
1. Vérifier que le plugin Lombok est installé
2. Activer annotation processing
3. Nettoyer et recompiler :

```bash
./mvnw clean install -U
```

## Variables d'environnement

Vous pouvez surcharger la configuration via des variables d'environnement :

```bash
# Windows
set SPRING_DATA_MONGODB_URI=mongodb://localhost:27017/architecture
set SERVER_PORT=8081

# Linux/macOS
export SPRING_DATA_MONGODB_URI=mongodb://localhost:27017/architecture
export SERVER_PORT=8081
```

## Déploiement

### Créer un package de déploiement

```bash
./mvnw clean package -DskipTests

# Le JAR exécutable est créé
target/architecture-0.0.1-SNAPSHOT.jar
```

### Lancer en production

```bash
java -jar architecture-0.0.1-SNAPSHOT.jar \
  --spring.profiles.active=prod \
  --server.port=80
```

### Avec Docker

Créer un `Dockerfile` :

```dockerfile
FROM openjdk:21-jdk-slim
WORKDIR /app
COPY target/architecture-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

Construire et lancer :

```bash
docker build -t architecture-bancaire .
docker run -p 8080:8080 architecture-bancaire
```

## Voir aussi

- [[API-REST]] - Tester l'API
- [[Technologies]] - Stack technique
- [[Tests]] - Lancer les tests

---

[[Home]] | ← [[Technologies]] | [[API-REST]] →

