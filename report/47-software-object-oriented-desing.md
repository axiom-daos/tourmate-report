## 4.7. Software Object-Oriented Design

El diseño orientado a objetos de TourMate aplica estrictamente los bloques constructivos del **Diseño Táctico de Domain-Driven Design (DDD)**: **Aggregate Roots**, **Entities**, **Value Objects**, **Enumerations** y **Domain Events**. La arquitectura desacopla el modelo de dominio en **6 Bounded Contexts** autónomos más un **Shared Kernel** transversal; en estricto cumplimiento de las fronteras de contexto, **ninguna entidad o agregado de un Bounded Context mantiene asociaciones directas o referencias de objeto hacia entidades de otro Bounded Context**. Toda colaboración entre contextos se modela exclusivamente mediante **Identificadores fuertemente tipados (Identity Value Objects)** e intercambio asíncrono de **Domain Events**.

### 4.7.1. Class Diagrams

A continuación se presenta en primer lugar el mapa táctico de integración entre *Bounded Contexts* mediante Value Objects de identidad y eventos de dominio, seguido del modelo de clases táctico interno de cada contexto delimitado:

#### Integración Táctica entre Bounded Contexts (IDs y Domain Events)

```mermaid
classDiagram
    direction LR
    class IAM_Context["IAM Bounded Context"] {
        <<Bounded Context>>
        +AggregateRoot User
        +Entity Agency
        +Entity TourGuide
        +ValueObject UserId
        +ValueObject AgencyId
    }
    class TourMgmt_Context["Tour Management Context"] {
        <<Bounded Context>>
        +AggregateRoot Tour
        +AggregateRoot TourSchedule
        +Entity Checkpoint
        +Entity Participant
        +ValueObject TourId
        +ValueObject TourScheduleId
    }
    class Monitoring_Context["Tour Monitoring Context"] {
        <<Bounded Context>>
        +AggregateRoot ActiveTour
        +ValueObject ActiveTourId
        +DomainEvent TourStarted
        +DomainEvent ActiveTourCreatedEvent
    }
    class Safety_Context["Safety & Incidents Context"] {
        <<Bounded Context>>
        +AggregateRoot Incident
        +ValueObject IncidentId
        +DomainEvent IncidentReported
    }
    class Feedback_Context["Feedback & Reviews Context"] {
        <<Bounded Context>>
        +AggregateRoot Review
        +Entity Comment
        +ValueObject Rating
    }
    class Subs_Context["Subscriptions & Payments Context"] {
        <<Bounded Context>>
        +AggregateRoot Subscription
        +AggregateRoot Plan
        +AggregateRoot Payment
        +DomainEvent PaymentCompletedEvent
    }

    IAM_Context ..> TourMgmt_Context : "AgencyId / UserId (VO ref)"
    TourMgmt_Context ..> Monitoring_Context : "TourScheduleId + TourStarted (Event)"
    IAM_Context ..> Monitoring_Context : "GuideId / UserId (VO ref)"
    Monitoring_Context ..> Safety_Context : "ActiveTourId + IncidentReported (Event)"
    TourMgmt_Context ..> Feedback_Context : "TourId / UserId (VO ref)"
    IAM_Context ..> Subs_Context : "AgencyId (VO ref)"
    Subs_Context ..> Subs_Context : "PaymentCompletedEvent -> Activate Subscription"
```

---

#### 4.7.1.1. Bounded Context: Shared Kernel

Agrupa los Value Objects transversales compartidos por todos los módulos del dominio para garantizar consistencia semántica, validaciones encapsuladas e inmutabilidad, erradicando el antipatrón *Primitive Obsession*:
- **Value Objects de Dominio:** `Money` (monto `BigDecimal` + moneda con operaciones aritméticas seguras e invariante no negativa), `Currency` (código ISO 4217 normalizado) y `Coordinates` (latitud/longitud geográficas válidas con cálculo de distancia *haversine*).
- **Identity Value Objects (Referencias inter-contexto):** `UserId`, `AgencyId`, `TourId`, `TourScheduleId`, `ActiveTourId`, `PlanId`, `SubscriptionId` y `PaymentId`, utilizados como únicos vínculos permitidos entre *Bounded Contexts*.
- **Infraestructura de Eventos:** Interfaz base `DomainEvent` y puerto `DomainEventPublisher` para desacoplar la publicación de eventos entre agregados y contextos.

![Shared Class Diagram](../assets/images/TourMate_Shared_ClassDiagram.png)

---

#### 4.7.1.2. Bounded Context: Identity and Access Management (IAM)

Gestiona el registro, autenticación, control de acceso basado en roles y ciclo de vida de cuentas, agencias operadoras y guías de campo:
- **Aggregate Root:** `User` (custodia credenciales cifradas, estado de activación, rol único y valida invariantes de autenticación/bloqueo).
- **Aggregate Roots / Entities de Perfil:** `Agency` (encapsula titularidad por `ownerId: UserId`, razón social, datos fiscales y contacto comercial) y `TourGuide` (vincula `userId: UserId` y `agencyId: AgencyId` por identidad tipada, idiomas certificados y teléfono operativo).
- **Value Objects:** `EmailAddress`, `Password`, `PersonName`, `PhoneNumber`, `ContactInfo`, `BusinessName`.
- **Enumeraciones:** `Role` (`ADMIN`, `TOURIST`, `AGENCY_OWNER`, `TOUR_GUIDE`).
- **Aislamiento DDD:** No mantiene referencias directas a objetos de *Tour Management* o *Subscriptions*; otros contextos solo referencian `UserId` y `AgencyId`.

![Identity & Access Class Diagram](../assets/images/iam_lucid.png)

---

#### 4.7.1.3. Bounded Context: Tour Management

Controla la definición, configuración de puntos de control, programación de fechas y conformación de nóminas de expedición:
- **Aggregate Roots:** `Tour` (titularidad vía `agencyId: AgencyId`, metadatos del recorrido, nivel de dificultad, tarifa en `Money`, estado de ciclo de vida y colección ordenada de `Checkpoint`) y `TourSchedule` (programación de fecha/hora de salida asociada vía `tourId: TourId`, control de cupo máximo e invariante de no sobreventa respecto a la lista de `Participant`).
- **Entities (internas a los agregados):** `Checkpoint` (pertenece exclusivamente al agregado `Tour`; almacena nombre, `Coordinates` y orden secuencial) y `Participant` (pertenece exclusivamente al agregado `TourSchedule`; referencia al turista únicamente por `userId: UserId`).
- **Value Objects:** `TourId`, `TourScheduleId`, `CheckpointId`, `TourDetails`, `DepartureDateTime`.
- **Enumeraciones:** `TourStatus` (`DRAFT`, `PUBLISHED`, `UNAVAILABLE`), `TourScheduleStatus` (`OPENED`, `CLOSED`).

![Tour Management Class Diagram](../assets/images/tour_management_lucid.png)

---

#### 4.7.1.4. Bounded Context: Tour Monitoring

Supervisa en tiempo real la ejecución en campo de las expediciones activas, su posicionamiento geográfico y la sincronización con balizas/condiciones climáticas:
- **Aggregate Root:** `ActiveTour` (encapsula el ciclo operacional en campo mediante referencias por identidad `tourScheduleId: TourScheduleId` y `guideId: UserId`, sin acoplarse a entidades JPA de *Tour Management* o *IAM*; mantiene `currentCoordinates: Coordinates`, marcas temporales `startedAt`/`finishedAt` y estado operativo).
- **Entities / Registros de Telemetría:** Entradas de seguimiento por punto de control y registros de posición georreferenciada pertenecientes al agregado `ActiveTour`.
- **Value Objects:** `ActiveTourId`, `Coordinates`, `MonitoringTimestamp`.
- **Domain Events:** `ActiveTourCreatedEvent` y `TourStarted` / `TourFinished`, emitidos al cambiar el estado de la expedición para habilitar la trazabilidad en *Safety & Incidents*.

![Tour Monitoring Class Diagram](../assets/images/tour_monitoring_lucid.png)

---

#### 4.7.1.5. Bounded Context: Safety and Incident Management

Administra el registro formal, seguimiento y cierre operativo de incidentes y anomalías biométricas o de ruta durante expediciones activas:
- **Aggregate Root:** `Incident` (modela la eventualidad referenciando exclusivamente los identificadores `activeTourId: ActiveTourId` y `reportedByUserId: UserId`, descripción clínica/operativa, `Coordinates` del evento, marca temporal `reportedAt` y transiciones válidas de estado).
- **Value Objects:** `IncidentId`, `Coordinates`, `IncidentDescription`.
- **Enumeraciones:** `IncidentStatus` (`REPORTED`, `RESOLVED`).
- **Domain Events:** `IncidentReported` e `IncidentResolved`, utilizados para disparar alertas de respuesta temprana sin acoplar dependencias directas hacia *IAM* o *Tour Monitoring*.

![Safety & Incident Management Class Diagram](../assets/images/safety_and_incident_lucid.png)

---

#### 4.7.1.6. Bounded Context: Feedback and Tour Reviews

Gestiona las evaluaciones cualitativas y cuantitativas emitidas por los turistas al completar una experiencia:
- **Aggregate Root:** `Review` (referencia el tour evaluado vía `tourId: TourId` y al autor vía `userId: UserId`, asegurando unicidad e invariantes de calificación sobre `Rating`).
- **Entities (internas al agregado):** `Comment` (comentario textual subordinado al ciclo de vida del agregado `Review`, encargado de validar longitud y contenido).
- **Value Objects:** `ReviewId`, `CommentId`, `Rating` (entero encapsulado con invariante estricta en rango `[0..5]`).

![Feedback & Tour Reviews Class Diagram](../assets/images/feedback_and_tour_review_lucid.png)

---

#### 4.7.1.7. Bounded Context: Subscriptions and Payment Management

Controla el catálogo de planes B2B, suscripciones vigentes de agencias y procesamiento transaccional de pagos:
- **Aggregate Roots:**
  - `Plan` (define nombre comercial, tarifa base en `Money`, límite de cuota operativa e incluye la colección de entidades/VOs `PlanFeature`).
  - `Subscription` (vinculada únicamente por `agencyId: AgencyId` y `planId: PlanId`, controla estado de vigencia, fecha de activación y transiciones de cambio/cancelación validadas mediante reglas de cuota vía ACL contra *Tour Management*).
  - `Payment` (gestiona la orden de cobro referenciando `agencyId: AgencyId` y `planId: PlanId`, monto `Money`, pasarela Stripe y transición de estados).
- **Entities / Value Objects:** `PlanFeature`, `SubscriptionId`, `PlanId`, `PaymentId`, `Feature`, `Money`.
- **Enumeraciones:** `SubscriptionStatus` (`ACTIVE`, `CANCELLED`, `EXPIRED`) y `PaymentStatus` (`REQUESTED`, `PROCESSED`, `REJECTED`).
- **Domain Events:** `PaymentCompletedEvent` (emitido cuando `Payment` transiciona a `PROCESSED`; un *EventHandler* del contexto reacciona activando o actualizando el agregado `Subscription` de forma desacoplada).

![Subscriptions & Payment Class Diagram](../assets/images/subscriptions_lucid.png)