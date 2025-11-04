
[[Home]] | ← [[Validation]] | [[Tests]] →
# 🔔 Gestion des Événements

Cette page décrit l'architecture événementielle du projet et l'implémentation du pattern Observer.

[[Home]] > Événements

---

## Vue d'ensemble

Le projet utilise **Spring Events** pour implémenter une architecture événementielle basée sur le **pattern Observer**. Cette approche permet un découplage entre les composants et un traitement asynchrone des événements métier.

---

## Architecture événementielle

### Principe

```
┌─────────────────┐
│   Publisher     │ ─┐
│  (Émetteur)     │  │
└─────────────────┘  │
                     │ publish()
                     ▼
           ┌──────────────────┐
           │  Event Bus       │
           │  (Spring Events) │
           └──────────────────┘
                     │
        ┌────────────┼────────────┐
        │            │            │
        ▼            ▼            ▼
┌─────────────┐ ┌──────────┐ ┌──────────┐
│ Listener 1  │ │Listener 2│ │Listener 3│
│ (Observeur) │ │(Observeur│ │(Observeur│
└─────────────┘ └──────────┘ └──────────┘
```

### Avantages

✅ **Découplage** : le publisher ne connaît pas les listeners  
✅ **Extensibilité** : ajout de listeners sans modifier le publisher  
✅ **Asynchrone** : traitement non-bloquant avec `@Async`  
✅ **Testabilité** : chaque composant est testable indépendamment  
✅ **Maintenabilité** : séparation claire des responsabilités

---

## Configuration

### Activation du support asynchrone

```java
@SpringBootApplication
@EnableAsync
public class ArchitectureApplication {
    public static void main(String[] args) {
        SpringApplication.run(ArchitectureApplication.class, args);
    }
}
```

### Configuration du pool de threads

Dans `application.properties` :

```properties
# Configuration événements asynchrones
spring.task.execution.pool.core-size=2
spring.task.execution.pool.max-size=5
spring.task.execution.pool.queue-capacity=500
spring.task.execution.thread-name-prefix=async-
```

---

## Événements disponibles

### MouvementCompteEvent

Événement déclenché à chaque mouvement sur un compte (dépôt ou retrait).

#### Structure

```java
@Getter
@Builder
@AllArgsConstructor
public class MouvementCompteEvent {

    /**
     * Identifiant du compte concerné
     */
    private final UUID compteIdentifier;

    /**
     * Identifiant du client propriétaire
     */
    private final UUID clientIdentifier;
}
```

#### TypeMouvement

```java
public enum TypeMouvement {
    DEPOT,
    RETRAIT
}
```

#### Exemple de création

```java
MouvementCompteEvent event = MouvementCompteEvent.builder()
        .compteIdentifier(compte.getIdentifier())
        .clientIdentifier(compte.getClientIdentifier())
        .build();
```

---

## Publishers (Émetteurs)

### MouvementCompteEventPublisher

Composant responsable de la publication des événements de mouvement.

```java
@Component
@AllArgsConstructor
public class MouvementCompteEventPublisher {

    private final ApplicationEventPublisher eventPublisher;

    /**
     * Publie un événement de mouvement de compte de manière asynchrone
     *
     * @param event l'événement à publier
     */
    @Async
    public void publishMouvementEvent(MouvementCompteEvent event) {
        eventPublisher.publishEvent(event);
    }

    /**
     * Publie un événement de mouvement créé à partir des données
     */
    @Async
    public void publishMouvement(UUID compteId, UUID clientId) {
        MouvementCompteEvent event = MouvementCompteEvent.builder()
                .compteIdentifier(compteId)
                .clientIdentifier(clientId)
                .build();

        eventPublisher.publishEvent(event);
    }
}
```

### Utilisation dans un service

```java
@Service
@AllArgsConstructor
public class ComptesService {

    private final MouvementCompteEventPublisher eventPublisher;

    public Compte effectuerMouvement(UUID compteId, Double montant) {
        Compte compte = getCompte(compteId);

        // Mise à jour du compte
        Compte compteUpdated = compte.toBuilder()
                .solde(nouveauSolde)
                .build();

        // Sauvegarde
        save(compteUpdated);

        // Publication de l'événement (asynchrone)
        eventPublisher.accept(
                compteId,
                compte.getClientIdentifier()
        );

        return compteUpdated;
    }
}
```

---

## Listeners (Observeurs)

### CompteMouvementEventListener

Composant qui réagit aux événements de mouvement.

```java
@Component
@Slf4j
public class CompteMouvementEventListener {

    /**
     * Gère les événements de mouvement de compte
     * Traitement asynchrone pour ne pas bloquer l'émetteur
     *
     * @param event l'événement de mouvement
     */
    @EventListener
    @Async
    public void handleMouvementCompte(MouvementCompteEvent event) {
        log.info("Mouvement détecté sur le compte {} : {} €",
                event.getCompteIdentifier(),
                event.getMontant());

        // Traitement métier asynchrone
        if (event.getTypeMouvement() == TypeMouvement.RETRAIT) {
            handleRetrait(event);
        } else {
            handleDepot(event);
        }
    }

    private void handleRetrait(MouvementCompteEvent event) {
        log.info("Retrait de {} € effectué", Math.abs(event.getMontant()));

        // Vérifier si le compte est passé en négatif
        if (event.getNouveauSolde() < 0 && event.getAncienSolde() >= 0) {
            log.warn("⚠️ Le compte {} est passé en négatif", event.getCompteIdentifier());
            appliquerAgios(event);
        }
    }

    private void handleDepot(MouvementCompteEvent event) {
        log.info("Dépôt de {} € effectué", event.getMontant());

        // Vérifier si le compte redevient positif
        if (event.getNouveauSolde() >= 0 && event.getAncienSolde() < 0) {
            log.info("✅ Le compte {} est redevenu positif", event.getCompteIdentifier());
        }
    }

    private void appliquerAgios(MouvementCompteEvent event) {
        // Logique d'application des agios
        log.info("Application des agios sur le compte {}", event.getCompteIdentifier());
        // ... calcul et application des agios
    }
}
```

### Listeners multiples

Vous pouvez avoir plusieurs listeners pour le même événement :

```java
@Component
public class NotificationListener {

    @EventListener
    @Async
    public void notifyClient(MouvementCompteEvent event) {
        // Envoyer une notification au client
        sendEmail(event.getClientIdentifier(), event);
    }
}

@Component
public class AuditListener {

    @EventListener
    @Async
    public void auditMouvement(MouvementCompteEvent event) {
        // Enregistrer le mouvement dans les logs d'audit
        saveAuditLog(event);
    }
}

@Component
public class StatisticsListener {

    @EventListener
    @Async
    public void updateStatistics(MouvementCompteEvent event) {
        // Mettre à jour les statistiques
        updateStats(event);
    }
}
```

---

## Exemples d'utilisation

### Scénario 1 : Retrait avec agios

```java
// 1. Le client effectue un retrait
POST /clients/{id}/comptes/{id}/mouvement
{
    "montant": -1500.0  // Retrait
}

// 2. Le service effectue le mouvement
ComptesService.effectuerMouvement(compteId, -1500.0)

// 3. Le publisher émet l'événement (asynchrone)
eventPublisher.publishMouvement(...)

// 4. Le listener réagit (asynchrone)
CompteMouvementEventListener.handleMouvementCompte(event)
  → handleRetrait(event)
  → appliquerAgios(event)  // Si solde négatif

// 5. Autres listeners réagissent en parallèle
NotificationListener.notifyClient(event)  // Email au client
AuditListener.auditMouvement(event)       // Log d'audit
```

### Scénario 2 : Dépôt important

```java
// 1. Dépôt de 5000€
POST /clients/{id}/comptes/{id}/mouvement
{
    "montant": 5000.0
}

// 2. Événement publié
MouvementCompteEvent {
    clientIdentifier: d9eb1df0-09b3-4897-b761-b7aeb6c88b9c,
    compteIdentifier: 1d9cd8e9-62bd-4359-b5bc-41eae9a9c2d4
}

// 3. Réactions asynchrones
→ Notification au client
→ Mise à jour des statistiques
→ Audit du mouvement
```

---

## Gestion des erreurs

### Gestion des exceptions dans les listeners

```java
@Component
@Slf4j
public class CompteMouvementEventListener {

    @EventListener
    @Async
    public void handleMouvementCompte(MouvementCompteEvent event) {
        try {
            // Traitement
            processEvent(event);
        } catch (Exception e) {
            log.error("Erreur lors du traitement de l'événement: {}",
                    event.getCompteIdentifier(), e);
            // L'erreur est loggée mais ne bloque pas le flux principal
        }
    }
}
```

### Retry avec Spring Retry

```java
@Component
public class NotificationListener {

    @EventListener
    @Async
    @Retryable(
            value = {MailException.class},
            maxAttempts = 3,
            backoff = @Backoff(delay = 2000)
    )
    public void notifyClient(MouvementCompteEvent event) {
        sendEmail(event.getClientIdentifier(), event);
    }

    @Recover
    public void recoverNotification(MailException e, MouvementCompteEvent event) {
        log.error("Impossible d'envoyer la notification après 3 tentatives");
        // Enregistrer dans une file d'attente pour retry ultérieur
    }
}
```

---

## Cas d'usage

### 1. Agios automatiques

Lorsqu'un compte courant passe en négatif, des agios sont automatiquement appliqués.

```java
@EventListener
@Async
public void appliquerAgios(MouvementCompteEvent event) {
    if (event.getNouveauSolde() < 0) {
        // Calculer les agios
        Double agios = Math.abs(event.getNouveauSolde()) * 0.10; // 10%

        // Appliquer les agios
        comptesService.ajouterAgios(event.getCompteIdentifier(), agios);
    }
}
```

### 2. Notifications client

Envoyer une notification au client après chaque mouvement.

```java
@EventListener
@Async
public void notifyClient(MouvementCompteEvent event) {
    Client client = clientsService.getOne(event.getClientIdentifier());

    String message = String.format(
            "Mouvement de %,.2f € sur votre compte. Nouveau solde: %,.2f €",
            event.getMontant(),
            event.getNouveauSolde()
    );

    emailService.send(client.getEmail(), "Mouvement détecté", message);
}
```

### 3. Audit et traçabilité

Enregistrer tous les mouvements dans un journal d'audit.

```java
@EventListener
@Async
public void auditMouvement(MouvementCompteEvent event) {
    AuditLog log = AuditLog.builder()
            .timestamp(event.getTimestamp())
            .entityType("COMPTE")
            .entityId(event.getCompteIdentifier())
            .action(event.getTypeMouvement().name())
            .montant(event.getMontant())
            .build();

    auditRepository.save(log);
}
```

---

## Tests

### Test du Publisher

```java
@SpringBootTest
class MouvementCompteEventPublisherTest {

    @MockBean
    private ApplicationEventPublisher eventPublisher;

    @Autowired
    private MouvementCompteEventPublisher publisher;

    @Test
    void testPublishMouvementEvent() {
        // Given
        MouvementCompteEvent event = MouvementCompteEvent.builder()
                .compteIdentifier(UUID.randomUUID())
                .montant(500.0)
                .build();

        // When
        publisher.publishMouvementEvent(event);

        // Then
        verify(eventPublisher, times(1)).publishEvent(event);
    }
}
```

### Test du Listener

```java
@SpringBootTest
class CompteMouvementEventListenerTest {

    @Autowired
    private CompteMouvementEventListener listener;

    @Test
    void testHandleRetrait_ShouldLogWarning_WhenAccountBecomesNegative() {
        // Given
        MouvementCompteEvent event = MouvementCompteEvent.builder()
                .compteIdentifier(UUID.randomUUID())
                .montant(-1500.0)
                .ancienSolde(1000.0)
                .nouveauSolde(-500.0)
                .build();

        // When
        listener.handleMouvementCompte(event);

        // Then
        // Vérifier les logs ou les effets de bord
        // (utiliser un appender de log pour vérifier)
    }
}
```

---

## Bonnes pratiques

### ✅ À faire

1. **Asynchrone par défaut** : utiliser `@Async` sur les listeners
2. **Immutabilité** : les événements doivent être immuables
3. **Gestion d'erreurs** : try/catch dans les listeners
4. **Logging** : logger les événements importants
5. **Tests** : tester publishers et listeners séparément

### ❌ À éviter

1. ❌ Logique métier critique dans les listeners (préférer les services)
2. ❌ Listeners synchrones sauf si nécessaire
3. ❌ Dépendances circulaires entre listeners
4. ❌ Modification de l'événement dans les listeners
5. ❌ Oublier la gestion d'erreurs

---

## Voir aussi

- [[Architecture]] - Pattern Observer dans l'architecture
- [[Technologies]] - Spring Events
- [[Tests]] - Tester les événements

---

