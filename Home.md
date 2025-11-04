# 🏦 Architecture Bancaire — Architecture Hexagonale

Bienvenue sur le wiki du projet **Architecture Bancaire**, support du cours d'architecture logicielle (cycle ingénieur, IMT).
L'application gère des clients et leurs comptes bancaires. Son intérêt n'est pas le métier, volontairement simple,
mais la **façon dont le code est organisé** : une architecture hexagonale (Ports & Adapters) en modules Maven.

> 🧭 **Source de vérité** : le code. Ce wiki l'explique ; en cas de doute, ouvrez le fichier cité.

> 🔀 **Suite d'un TP** : cette application est la version hexagonale du projet en couches [`architecture`](https://github.com/Narandil/architecture). Voir [[Depuis-Architecture-En-Couches]].

---

## 🎯 Objectifs pédagogiques

À la fin du TP, vous savez :

- ✅ expliquer ce qu'est un **port** et un **adaptateur**, et pourquoi le sens des dépendances est inversé ;
- ✅ distinguer adaptateurs **primaires** (IN : REST, listeners, MCP) et **secondaires** (OUT : MongoDB, événements) ;
- ✅ garder un **domaine sans framework** et le tester sans Spring ni base de données ;
- ✅ **faire respecter** l'architecture automatiquement (tests ArchUnit) plutôt que par convention ;
- ✅ reconnaître les **design patterns** utilisés (Chain of Responsibility, Observer, Template Method, Builder…) ;
- ✅ discuter les **compromis** : où l'architecture est pure, où elle fait des concessions.

---

## 🏗️ Les 7 modules Maven

| Module | Rôle | Sens |
|---|---|---|
| `domain` | Cœur métier : modèles, services, validateurs, **ports**. Aucune dépendance Spring. | — |
| `adapters-in-rest` | API REST (`/api/imt/v1`) | IN |
| `adapters-in-listeners` | Réagit aux événements métier (asynchrone) | IN |
| `adapters-in-mcp` | Serveur **MCP** pour agents LLM (`/mcp`) | IN |
| `adapters-out-bdd` | Persistance MongoDB (implémente le port `ClientStorageProvider`) | OUT |
| `adapters-out-writers` | Publie les événements métier (aspect Spring AOP) | OUT |
| `application` | **Point de composition** : assemble tout, démarre Spring Boot, héberge les tests d'architecture | — |

```
   adapters-in-rest ──────┐
   adapters-in-listeners ─┼──►   domain   ◄──┬── adapters-out-bdd
   adapters-in-mcp ───────┘     (ports)      └── adapters-out-writers

                  application  (dépend de tous, assemble)
```

**Règle d'or** : toutes les flèches pointent vers le `domain`. Détail dans [[Architecture]] et [[Regles-Architecture]].

---

## 📚 Parcours conseillé

0. [[Depuis-Architecture-En-Couches]] — d'où vient ce projet, et pourquoi
1. [[Installation]] — lancer MongoDB et l'application, appeler l'API
2. [[Architecture]] — modules, ports, flux d'une requête
3. [[Regles-Architecture]] — les règles et les **tests ArchUnit** qui les vérifient
4. [[Modeles-Donnees]] puis [[Validation]] — le domaine et sa chaîne de validation
5. [[Evenements]] — la partie asynchrone (et ses compromis)
6. [[Design-Patterns]] puis [[Tests]] — patterns rencontrés, stratégie de test
7. [[MCP]] — exposer le domaine à un agent LLM

Pages de référence : [[API-REST]], [[Technologies]].

---

## ✨ Ce que fait l'application

- **Clients** : créer, lister, consulter, modifier (PATCH partiel), supprimer — avec validation métier.
- **Comptes** (rattachés à un client) : créer, lister, consulter, modifier, supprimer. Types : `COMPTE_COURANT`, `LIVRET_A`, `LDDS`.
- **Historique des comptes** : chaque création ou modification de compte ajoute une ligne d'historique (asynchrone).
- **Agios** : après une création/modification de compte faite par un utilisateur, si le solde est négatif, **5 €** d'agios
  sont prélevés automatiquement (asynchrone).
- **MCP** : un agent LLM peut consulter clients et comptes (lecture seule).

---

## 🚀 Démarrage rapide

```powershell
# 1. MongoDB (depuis la racine du dépôt)
./externals/start-mongo.ps1

# 2. Application (autre terminal)
mvn -pl application -am spring-boot:run
```

- API REST : `http://localhost:8080/api/imt/v1/clients`
- Serveur MCP : `http://localhost:8080/mcp`
- Collection Postman : `externals/postman/architecture.postman_collection.json`

Détails, prérequis et dépannage : [[Installation]].

---

## 🔗 Ressources

- [Hexagonal Architecture — Alistair Cockburn](https://alistair.cockburn.us/hexagonal-architecture/)
- [Clean Architecture — Robert C. Martin](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [ArchUnit](https://www.archunit.org/)

## 👨‍💻 Auteur

**Emmanuel WAGUET** — projet réalisé dans le cadre du cours d'Architecture Logicielle, IMT.
