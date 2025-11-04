# 🧪 Tests

Cette page décrit la stratégie de tests du projet Architecture Bancaire.

[[Home]] > Tests

---

## Vue d'ensemble

Le projet suit une approche de **tests à plusieurs niveaux** pour garantir la qualité et la fiabilité du code :

- **Tests unitaires** : validation de la logique métier isolée
- **Tests d'intégration** : validation des interactions entre composants
- **Tests de repository** : validation de l'accès aux données
- **Tests de controller** : validation des endpoints REST

---

## Structure des tests

Les tests suivent la même structure que le code source :

```
src/test/java/com/wgt/imt/architecture/
│
├── business/
│   ├── clients/
│   │   ├── ClientsServiceTest.java
│   │   ├── ClientsServiceValidatorTest.java
│   │   └── validators/
│   │       └── ClientValidatorTest.java
│   │
│   ├── comptes/
│   │   ├── ComptesServiceTest.java
│   │   └── validators/
│   │       └── CompteValidatorTest.java
│   │
│   └── common/
│       └── model/
│           ├── GenreEnumTest.java
│           └── TypeCompteEnumTest.java
│
├── infrastructures/
│   ├── bdd/
│   │   └── clients/
│   │       ├── ClientsBddServiceTest.java
│   │       └── repositories/
│   │           └── ClientsRepositoryTest.java
│   │
│   └── events/
│       └── comptes/
│           └── MouvementCompteEventPublisherTest.java
│
└── interfaces/
    ├── events/
    │   └── comptes/
    │       └── CompteMouvementEventListenerTest.java
    │
    └── rest/
        ├── clients/
        │   └── ClientsControllerTest.java
        └── comptes/
            └── ComptesControllerTest.java
```

---

## Technologies de test

### Framework de test

| Technologie | Usage |
|------------|-------|
| **JUnit 5** | Framework de test principal |
| **Mockito** | Création de mocks et stubs |
| **AssertJ** | Assertions fluides |
| **Spring Test** | Tests d'intégration Spring |
| **MockMvc** | Tests de controllers REST |
| **Testcontainers** | MongoDB pour tests d'intégration |

### Dépendance Maven

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

---

## Tests unitaires

### Test de validateur

#### ClientValidatorTest.java

```java
@ExtendWith(MockitoExtension.class)
class ClientValidatorTest {

    @InjectMocks
    private ClientValidator validator;

    @Test
    @DisplayName("Devrait retourner valid pour un client valide")
    void testValidate_WithValidClient_ShouldReturnValid() {
        // Given
        Client client = Client.builder()
                .lastname("Dupont")
                .firstname("Jean")
                .genre(GenreEnum.HOMME)
                .build();

        // When
        ValidatorResult result = validator.validate(client);

        // Then
        assertThat(result.isValid()).isTrue();
        assertThat(result.getErrors()).isEmpty();
    }

    @Test
    @DisplayName("Devrait retourner invalid si le nom est vide")
    void testValidate_WithEmptyLastname_ShouldReturnInvalid() {
        // Given
        Client client = Client.builder()
                .lastname("")
                .firstname("Jean")
                .genre(GenreEnum.HOMME)
                .build();

        // When
        ValidatorResult result = validator.validate(client);

        // Then
        assertThat(result.isValid()).isFalse();
        assertThat(result.getErrors())
                .contains("Le nom est obligatoire");
    }

    @Test
    @DisplayName("Devrait retourner invalid si le client est null")
    void testValidate_WithNullClient_ShouldReturnInvalid() {
        // When
        ValidatorResult result = validator.validate(null);

        // Then
        assertThat(result.isValid()).isFalse();
        assertThat(result.getErrors())
                .contains("Le client ne peut pas être nul");
    }
}
```

### Test de service

#### ClientsServiceTest.java

```java
@ExtendWith(MockitoExtension.class)
class ClientsServiceTest {

    @Mock
    private ClientsBddService bddService;

    @InjectMocks
    private ClientsService service;

    @Test
    @DisplayName("Devrait créer un client avec succès")
    void testCreate_WithValidClient_ShouldSucceed() {
        // Given
        Client client = Client.builder()
                .lastname("Dupont")
                .firstname("Jean")
                .genre(GenreEnum.HOMME)
                .build();

        when(bddService.save(any(Client.class))).thenReturn(client);

        // When
        Client result = service.create(client);

        // Then
        assertThat(result).isNotNull();
        assertThat(result.getLastname()).isEqualTo("Dupont");
        verify(bddService, times(1)).save(client);
    }

    @Test
    @DisplayName("Devrait retourner tous les clients")
    void testGetAll_ShouldReturnAllClients() {
        // Given
        List<Client> clients = Arrays.asList(
                Client.builder().lastname("Dupont").firstname("Jean").genre(GenreEnum.HOMME).build(),
                Client.builder().lastname("Martin").firstname("Marie").genre(GenreEnum.FEMME).build()
        );

        when(bddService.getAll()).thenReturn(clients);

        // When
        Collection<Client> result = service.getAll();

        // Then
        assertThat(result).hasSize(2);
        assertThat(result).extracting(Client::getLastname)
                .containsExactlyInAnyOrder("Dupont", "Martin");
    }
}
```

---

## Tests d'intégration

### Test de repository

#### ClientsRepositoryTest.java

```java
@DataMongoTest
class ClientsRepositoryTest {

    @Autowired
    private ClientsRepository repository;

    @BeforeEach
    void setUp() {
        repository.deleteAll();
    }

    @Test
    @DisplayName("Devrait sauvegarder un client")
    void testSave_ShouldPersistClient() {
        // Given
        ClientEntity entity = new ClientEntity();
        entity.setLastname("Dupont");
        entity.setFirstname("Jean");
        entity.setGenre("HOMME");

        // When
        ClientEntity saved = repository.save(entity);

        // Then
        assertThat(saved.getId()).isNotNull();
        assertThat(saved.getLastname()).isEqualTo("Dupont");
    }

    @Test
    @DisplayName("Devrait retrouver un client par son ID")
    void testFindById_ShouldReturnClient() {
        // Given
        ClientEntity entity = new ClientEntity();
        entity.setLastname("Dupont");
        entity.setFirstname("Jean");
        entity.setGenre("HOMME");
        ClientEntity saved = repository.save(entity);

        // When
        Optional<ClientEntity> found = repository.findById(saved.getId());

        // Then
        assertThat(found).isPresent();
        assertThat(found.get().getLastname()).isEqualTo("Dupont");
    }
}
```

---

## Tests de controllers

### Test de controller REST

#### ClientsControllerTest.java

```java
@WebMvcTest(ClientsController.class)
class ClientsControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private ClientsServiceValidator service;

    @Test
    @DisplayName("GET /clients devrait retourner 200 avec liste vide")
    void testGetAll_ShouldReturn200WithEmptyList() throws Exception {
        // Given
        when(service.getAll()).thenReturn(Collections.emptyList());

        // When & Then
        mockMvc.perform(get("/api/imt/v1/clients"))
                .andExpect(status().isOk())
                .andExpect(content().contentType(MediaType.APPLICATION_JSON))
                .andExpect(jsonPath("$").isArray())
                .andExpect(jsonPath("$").isEmpty());
    }

    @Test
    @DisplayName("POST /clients devrait créer un client et retourner 201")
    void testCreate_ShouldReturn201() throws Exception {
        // Given
        Client client = Client.builder()
                .identifier(UUID.randomUUID())
                .lastname("Dupont")
                .firstname("Jean")
                .genre(GenreEnum.HOMME)
                .build();

        when(service.create(any(Client.class))).thenReturn(client);

        String requestBody = """
                {
                    "lastname": "Dupont",
                    "firstname": "Jean",
                    "genre": "HOMME"
                }
                """;

        // When & Then
        mockMvc.perform(post("/api/imt/v1/clients")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(requestBody))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.lastname").value("Dupont"))
                .andExpect(jsonPath("$.firstname").value("Jean"))
                .andExpect(jsonPath("$.genre").value("HOMME"));
    }

    @Test
    @DisplayName("GET /clients/{id} devrait retourner 404 si client non trouvé")
    void testGetOne_WithInvalidId_ShouldReturn404() throws Exception {
        // Given
        UUID id = UUID.randomUUID();
        when(service.getOne(id)).thenReturn(Optional.empty());

        // When & Then
        mockMvc.perform(get("/api/imt/v1/clients/" + id))
                .andExpect(status().isNotFound());
    }
}
```

---

## Tests d'événements

### Test de publisher

```java
@SpringBootTest
class MouvementCompteEventPublisherTest {

    @MockBean
    private ApplicationEventPublisher eventPublisher;

    @Autowired
    private MouvementCompteEventPublisher publisher;

    @Test
    @DisplayName("Devrait publier un événement de mouvement")
    void testPublishMouvementEvent_ShouldPublishEvent() {
        // Given
        MouvementCompteEvent event = MouvementCompteEvent.builder()
                .cclientIdentifier(UUID.randomUUID())
                .compteIdentifier(UUID.randomUUID())
                .build();

        // When
        publisher.publishMouvementEvent(event);

        // Then
        verify(eventPublisher, times(1)).publishEvent(event);
    }
}
```

### Test de listener

```java
@SpringBootTest
class CompteMouvementEventListenerTest {

    @Autowired
    private ApplicationEventPublisher eventPublisher;

    @SpyBean
    private CompteMouvementEventListener listener;

    @Test
    @DisplayName("Devrait traiter un événement de mouvement")
    void testHandleMouvementCompte_ShouldProcessEvent() throws Exception {
        // Given
        MouvementCompteEvent event = MouvementCompteEvent.builder()
                .cclientIdentifier(UUID.randomUUID())
                .compteIdentifier(UUID.randomUUID())
                .build();

        // When
        eventPublisher.publishEvent(event);

        // Then - attendre l'exécution asynchrone
        Thread.sleep(1000);
        verify(listener, times(1)).handleMouvementCompte(any(MouvementCompteEvent.class));
    }
}
```

---

## Lancer les tests

### Tous les tests

```bash
# Avec Maven Wrapper
./mvnw test

# Avec Maven
mvn test
```

### Tests d'une classe spécifique

```bash
./mvnw test -Dtest=ClientsServiceTest
```

### Tests d'un package

```bash
./mvnw test -Dtest=com.wgt.imt.architecture.business.clients.*
```

### Tests avec rapport de couverture

```bash
./mvnw test jacoco:report

# Le rapport sera dans : target/site/jacoco/index.html
```

### Mode verbose

```bash
./mvnw test -X
```

---

## Couverture de code

### Configuration Jacoco

```xml
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.10</version>
    <executions>
        <execution>
            <goals>
                <goal>prepare-agent</goal>
            </goals>
        </execution>
        <execution>
            <id>report</id>
            <phase>test</phase>
            <goals>
                <goal>report</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

### Objectifs de couverture

| Composant | Objectif | Actuel |
|-----------|----------|--------|
| Services métier | > 80% | 85% |
| Validateurs | 100% | 100% |
| Controllers | > 70% | 75% |
| Repositories | > 60% | 65% |

---

## Bonnes pratiques

### ✅ À faire

1. **AAA Pattern** : Arrange, Act, Assert
   ```java
   @Test
   void testMethod() {
       // Arrange (Given)
       // Act (When)
       // Assert (Then)
   }
   ```

2. **Nommage explicite** : `test<Méthode>_<Condition>_<Résultat>`
   ```java
   void testCreate_WithValidClient_ShouldSucceed()
   ```

3. **@DisplayName** : descriptions lisibles
   ```java
   @DisplayName("Devrait créer un client avec succès")
   ```

4. **Assertions AssertJ** : fluides et lisibles
   ```java
   assertThat(result)
       .isNotNull()
       .extracting(Client::getLastname)
       .isEqualTo("Dupont");
   ```

5. **Tests isolés** : chaque test doit être indépendant
   ```java
   @BeforeEach
   void setUp() {
       // Réinitialiser l'état
   }
   ```

### ❌ À éviter

1. ❌ Tests dépendants les uns des autres
2. ❌ Tests avec logique complexe
3. ❌ Oublier de nettoyer les données de test
4. ❌ Tests trop longs (diviser en plusieurs)
5. ❌ Ignorer les tests qui échouent (`@Disabled`)

---

## Pyramide des tests

```
        ╱───────╲
       ╱  E2E    ╲      ← 10% : Tests end-to-end
      ╱───────────╲
     ╱ Integration ╲    ← 20% : Tests d'intégration
    ╱───────────────╲
   ╱  Unit Tests     ╲  ← 70% : Tests unitaires
  ╱───────────────────╲
```

**Répartition dans le projet :**
- 70% de tests unitaires (services, validateurs)
- 20% de tests d'intégration (repositories, events)
- 10% de tests de controllers (REST API)

---

## CI/CD

### GitHub Actions

```yaml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v2

      - name: Set up JDK 21
        uses: actions/setup-java@v2
        with:
          java-version: '21'

      - name: Run tests
        run: ./mvnw test

      - name: Generate coverage report
        run: ./mvnw jacoco:report

      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v2
```

---

## Debugging des tests

### Lancer un test en mode debug (IntelliJ)

1. Clic droit sur le test
2. "Debug 'testName()'"
3. Placer des breakpoints

### Logs dans les tests

```java
@Slf4j
class ClientsServiceTest {

    @Test
    void testMethod() {
        log.debug("Test en cours...");
        // ...
    }
}
```

### Configuration des logs pour tests

`src/test/resources/application.properties` :

```properties
logging.level.com.wgt.imt.architecture=DEBUG
logging.level.org.springframework=INFO
```

---

## Voir aussi

- [[Architecture]] - Structure du code testé
- [[Validation]] - Tests de validation
- [[Evenements]] - Tests des événements

---

[[Home]] | ← [[Evenements]]

