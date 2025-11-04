# 🧪 Tests

L'architecture hexagonale se juge aussi à ce qu'elle permet de tester. Cette page décrit la stratégie réelle du projet, ses forces et ses trous.

[[Home]] > Tests

---

## 🎯 Idée directrice

| Niveau | Outil | Ce qu'on teste | Vitesse |
|---|---|---|---|
| **Unitaire — domain** | JUnit 5 + Mockito + AssertJ, **sans Spring** | services, validateurs, utilitaires, avec le **port mocké** | ms |
| **Unitaire — adaptateurs** | JUnit 5 + Mockito | contrôleurs, mappers, listeners, aspect, avec le **service du domain mocké** | ms |
| **Intégration** | `@SpringBootTest` + MockMvc + **Testcontainers** (MongoDB réel) | de l'HTTP à la base, événements asynchrones inclus | secondes |
| **Architecture** | ArchUnit | les règles de dépendances ([[Regles-Architecture]]) | < 1 s |

L'intérêt de l'hexagonal est visible ici : le domain se teste en isolation totale parce que son seul collaborateur est une
**interface** (`ClientStorageProvider`) qu'un `@Mock` remplace.

---

## 🗂️ Où sont les tests

| Module | Classes de test | Ce qu'elles couvrent |
|---|---|---|
| `domain` (10) | `ClientsServiceTest`, `ComptesServiceTest`, `ClientsServiceValidatorTest`, `ComptesServiceValidatorTest`, 4 `*ValidatorStepTest`, `ConstraintValidatorStepTest`, `CollectionImtUtilsTest` | logique métier et validation |
| `adapters-in-rest` (3) | `ClientsControllerTest`, `ComptesControllerTest`, `ControllerExceptionHandlerTest` | conversion DTO ↔ modèle, appel du service, traduction des exceptions |
| `adapters-out-bdd` (4) | `ClientsBddServiceTest`, `ClientBddMapperTest`, `CompteBddMapperTest`, `MouvementBddMapperTest` | adaptation du port, mapping entité ↔ modèle |
| `adapters-in-listeners` (2) | `MouvementCompteEventListenerTest`, `AgiosEventListenerTest` | chaque listener appelle le bon service |
| `adapters-out-writers` (1) | `MouvementCompteEventPublisherTest` | l'aspect publie, ou pas, selon `doesPublish` |
| `application` (2) | `ClientsAndComptesControllerIntegrationTest`, `ArchitectureRulesTest` | bout en bout ; règles d'architecture |
| `adapters-in-mcp` | **aucun** | ⚠️ voir « Trous » |

---

## 🔍 Exemples

### Domain : un validateur, sans Spring

```java
class ClientGenreValidatorStepTest {
    private final ClientGenreValidatorStep validator = new ClientGenreValidatorStep();

    @Test void shouldAcceptClientWithGenreHomme() throws Exception {
        validator.check(Client.builder().lastname("Dupont").firstname("Jean").genre(GenreEnum.HOMME).build());
    }
}
```

Les tests utilisent `@Nested` + `@DisplayName` pour regrouper les cas par méthode testée.

### Domain : un service avec un port mocké

```java
@ExtendWith(MockitoExtension.class)
class ClientsServiceTest {
    @Mock private ClientStorageProvider storage;          // le PORT : aucune base, aucun Spring
    @InjectMocks private ClientsService service;
    …
}
```

### Contrôleur : testé comme une classe Java

`ClientsControllerTest` n'utilise **pas** MockMvc : le contrôleur est instancié avec un `@Mock ClientsServiceValidator` et ses méthodes sont appelées
directement. C'est rapide, mais cela ne teste ni le routage, ni la sérialisation JSON, ni les codes HTTP : c'est le rôle du test d'intégration.

### Intégration : HTTP → domain → MongoDB réel

`ClientsAndComptesControllerIntegrationTest` démarre toute l'application (`@SpringBootTest`), un conteneur `mongo:8.0.4` (Testcontainers) et
exerce 16 scénarios via MockMvc : création, doublon, genre inconnu → 400, client inconnu → 404, PATCH partiel, suppression…
Les effets **asynchrones** (historique) sont attendus avec Awaitility :

```java
await().atMost(Duration.ofSeconds(5)).untilAsserted(() -> { /* historique présent en base */ });
```

> 🐳 **Docker obligatoire** pour ce test (Docker Desktop démarré). Sans Docker, Testcontainers échoue avec
> `Could not find a valid Docker environment`. Détail d'installation : `application/src/test/README.md`.

### Architecture : ArchUnit

Voir [[Regles-Architecture]] : 10 règles, exécutées à chaque `mvn test`.

---

## ▶️ Lancer les tests

```bash
mvn test                                   # tout (Docker requis pour le test d'intégration)

# architecture seulement (rapide, sans Docker)
mvn -pl application -am test -Dtest=ArchitectureRulesTest -Dsurefire.failIfNoSpecifiedTests=false

# intégration seulement
mvn -pl application -am test -Dtest=ClientsAndComptesControllerIntegrationTest -Dsurefire.failIfNoSpecifiedTests=false

# un module et ses dépendances
mvn -pl domain test
```

Rapports : `<module>/target/surefire-reports/`.

---

## 🕳️ Trous actuels (exercices)

1. **Le module MCP n'a aucun test.** Écrire un test unitaire par `ToolHandler` (service mocké) et un test vérifiant que `tools/list` expose bien les 4 outils et
   `prompts/list` le prompt. *(Une erreur d'enregistrement du prompt est passée inaperçue pour cette raison : voir le README du module MCP.)*
2. **Le test d'intégration `shouldPatchAccountAndKeepUnspecifiedFields` ne contrôle que `name`, `type` et `solde`** : la conservation de l'historique n'est
   vérifiée qu'au niveau unitaire (`CompteUpdateInputTest`). L'ajouter au test d'intégration (avec Awaitility, l'historique est asynchrone).
3. **Les tests de contrôleur figent des comportements discutables** : `shouldNotExposeAccountThroughAnotherClient` attend un **500**. Faut-il le
   changer en 404 ? (Voir [[API-REST]].)
4. **Concurrence** : aucun test n'exerce deux événements simultanés sur le même compte.
5. **Tests de `ControllerExceptionHandlerTest`** : trois tests attendaient un **400** pour une `NotFoundException` alors que le handler renvoie **404**.
   Ils ont été corrigés (le test était resté sur une ancienne version du handler) et un test vérifie désormais les trois correspondances
   `BadRequestException` → 400, `NotFoundException` → 404, `ConflictException` → 409.

*État constaté lors de la dernière vérification (Docker arrêté)* : domain 199 tests ✅ · listeners 4 ✅ · rest 48 ✅ · bdd 39 ✅ · writers 2 ✅ ·
ArchUnit 10 ✅ · test d'intégration non exécuté (pas de moteur Docker).

---

## ✅ Bonnes pratiques à retenir

- Un test unitaire ne démarre **jamais** Spring : s'il en a besoin, c'est souvent que la classe testée a trop de responsabilités.
- Mocker des **interfaces** (ports) plutôt que des classes concrètes.
- Un nom de test = un comportement (`shouldRejectClientWithUnknownGenre`), pas une méthode.
- Les tests asynchrones **attendent** (Awaitility) ; ils ne dorment pas (`Thread.sleep`).
- Les règles d'architecture sont des tests comme les autres : elles échouent *avant* la revue de code.

---

[[Home]] | ← [[Evenements]] | [[Home]]
