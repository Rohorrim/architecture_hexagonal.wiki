# ⚙️ Installation et Configuration

Lancer MongoDB et l'application en local, puis vérifier que tout répond.

[[Home]] > Installation

---

## ✅ Prérequis

| Outil | Version | Vérification |
|---|---|---|
| JDK | **21** | `java -version` |
| Maven | 3.6.3 ou plus | `mvn -v` |
| MongoDB | version récente (Community) | `mongod --version` |
| Docker *(optionnel)* | Docker Desktop démarré | `docker info` — **requis seulement** pour le test d'intégration |
| Postman *(optionnel)* | 12+ | pour la collection REST et le client MCP |

---

## 🚀 Démarrage en 3 étapes

Depuis la racine du dépôt (`architecture_hexagonal`).

### 1. Démarrer MongoDB

**Option A — script fourni** (Windows, `mongod` dans le `PATH`) :

```powershell
./externals/start-mongo.ps1
```

Il lance `mongod --dbpath externals/mongo` : les données restent dans le dépôt (dossier `externals/mongo`, non versionné).
Si PowerShell refuse d'exécuter le script : `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`.

**Option B — Docker** :

```bash
docker run -d --name mongodb -p 27017:27017 mongo:8
```

**Option C — service MongoDB déjà installé** sur `localhost:27017` : rien à faire.

L'application se connecte à `mongodb://127.0.0.1:27017/architecture` (voir `application/src/main/resources/application.properties`).

### 2. Compiler et lancer l'application

```powershell
mvn -pl application -am spring-boot:run
```

- `-pl application -am` : construit le module `application` **et** tous les modules dont il dépend.
- Le plugin ouvre aussi un port de **debug distant `5005`** et active le profil `local` (voir `application/pom.xml`).

Variante : un JAR exécutable.

```powershell
mvn clean package -DskipTests
java -jar application/target/architecture-application-0.0.1-SNAPSHOT.jar
```

Au démarrage, le log doit contenir `Registered tools: 4` et `Registered prompts: 1` (serveur MCP) puis `Started ArchitectureApplication`.

### 3. Vérifier

```bash
curl http://localhost:8080/api/imt/v1/clients                       # → []
curl -X POST http://localhost:8080/api/imt/v1/clients -H "Content-Type: application/json" \
     -d '{"lastname":"Dupont","firstname":"David","genre":"HOMME"}'
```

| Quoi | Où |
|---|---|
| API REST | `http://localhost:8080/api/imt/v1` — voir [[API-REST]] |
| Serveur MCP | `http://localhost:8080/mcp` — voir [[MCP]] |
| Collection Postman | `externals/postman/architecture.postman_collection.json` |

---

## 🔧 Configuration

Tout tient dans `application/src/main/resources/application.properties` :

| Propriété | Valeur par défaut | Usage |
|---|---|---|
| `spring.data.mongodb.uri` | `mongodb://127.0.0.1:27017/architecture` | base MongoDB |
| `spring.ai.mcp.server.*` | `STREAMABLE`, nom `architecture-mcp` | serveur MCP |
| `server.port` *(non défini)* | `8080` | port HTTP (défaut Spring Boot) |

Surcharger sans modifier le fichier :

```powershell
mvn -pl application -am spring-boot:run "-Dspring-boot.run.arguments=--server.port=9090 --spring.data.mongodb.uri=mongodb://localhost:27017/autre_base"
```

---

## 🧰 IDE (IntelliJ IDEA)

1. *Open* → sélectionner le `pom.xml` racine (projet Maven multi-modules).
2. *Project Structure* → SDK **21**.
3. Installer le plugin **Lombok** et activer *Annotation Processing* (*Settings → Build → Compiler → Annotation Processors*).
4. Lancer `ArchitectureApplication` (module `application`).

---

## 🩺 Résolution de problèmes

| Symptôme | Cause probable | Solution |
|---|---|---|
| `MongoTimeoutException` / `Connection refused` à la première requête | MongoDB non démarré | étape 1 ; l'application **démarre quand même** (connexion paresseuse) |
| `Port 8080 was already in use` | autre processus | arrêter le processus ou `--server.port=9090` |
| `Address already in use` sur le port `5005` | un debugger/une autre instance écoute déjà | arrêter l'autre instance, ou utiliser `java -jar` |
| `cannot find symbol` sur des getters / `builder()` | Lombok non actif dans l'IDE | plugin Lombok + annotation processing |
| `invalid target release: 21` | JDK < 21 | installer un JDK 21 et le sélectionner (`JAVA_HOME`) |
| `Could not find a valid Docker environment` | Docker Desktop arrêté | démarrer Docker Desktop (seul le test d'intégration en a besoin) |
| Maven ne résout pas les dépendances | dépôt d'entreprise du `pom.xml` injoignable | normalement repli sur Maven Central ; sinon vérifier le proxy / `~/.m2/settings.xml` |
| `mongod` introuvable | pas dans le `PATH` | ajouter `C:\Program Files\MongoDB\Server\<version>\bin` au `PATH` |

---

## 🧪 Lancer les tests

```bash
mvn test        # voir la page Tests pour les détails et l'état actuel
```

---

[[Home]] | [[Technologies]] | [[API-REST]]
