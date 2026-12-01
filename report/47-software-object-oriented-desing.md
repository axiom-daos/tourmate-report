## 4.7. Software Object-Oriented Design

El diseño orientado a objetos de TourMate se fundamenta en los principios de Domain-Driven Design (DDD), organizando el modelo de dominio en seis Bounded Contexts con responsabilidades específicas y un Shared Kernel que proporciona elementos reutilizables.

El diseño táctico permite representar las reglas del negocio mediante agregados, entidades, Value Objects, enumeraciones y eventos de dominio, favoreciendo la cohesión interna y la separación de responsabilidades entre contextos.

### 4.7.1. Class Diagrams

Los diagramas de clases representan la estructura del dominio, sus atributos, operaciones principales y relaciones, considerando los siguientes patrones tácticos de DDD:

- **Aggregate:** conjunto de objetos de dominio relacionados que se administran como una unidad de consistencia.
- **Aggregate Root:** entidad principal responsable de mantener las reglas e invariantes de un agregado.
- **Entity:** objeto de dominio que posee una identidad propia.
- **Value Object:** objeto definido por sus valores y no por una identidad propia.
- **Enumeration:** conjunto de valores que representa estados o categorías del dominio.
- **Domain Event:** acontecimiento relevante producido dentro del dominio.

Las relaciones entre diferentes Bounded Contexts se representan mediante referencias por identificadores, contratos de integración y eventos de dominio, evitando asociaciones estructurales directas entre sus entidades.

#### Integración Táctica entre Bounded Contexts (IDs y Domain Events)

El diagrama general presenta los principales elementos del dominio distribuidos en los seis Bounded Contexts y el Shared Kernel.

Las flechas discontinuas representan dependencias lógicas y referencias entre contextos, mientras que las relaciones internas muestran la organización de sus respectivos modelos de dominio.

Los límites de los agregados permiten identificar las entidades y Value Objects que participan en una misma unidad de consistencia.

![TourMate General Class Diagram](../assets/images/New-ClassDiagram-General.png)

---

#### 4.7.1.1. Shared Kernel

El Shared Kernel contiene elementos reutilizables que permiten mantener la consistencia semántica y técnica entre los diferentes módulos del sistema.

**Value Objects:**

- `Money`: representa una cantidad monetaria asociada a una moneda.
- `Currency`: representa la moneda utilizada en las operaciones económicas.
- `Coordinates`: representa coordenadas geográficas y permite realizar operaciones relacionadas con distancias.

**Abstract Class:**

- `AbstractDomainAggregateRoot`: proporciona operaciones para registrar y administrar eventos de dominio de los agregados.

La reutilización de estos elementos permite centralizar responsabilidades comunes y reducir la duplicación de código.

![Shared Kernel Class Diagram](../assets/images/New-ClassDiagram-Shared.png)

---

#### 4.7.1.2. Bounded Context: Identity and Access Management (IAM)

Este contexto administra la identidad, autenticación, autorización y roles de los usuarios. Para efectos del reporte, se presenta junto con el módulo Profiles, encargado de gestionar la información personal.

**Aggregate Roots:**

- `User`: administra las credenciales de acceso y los roles asociados al usuario.
- `Profile`: administra la información personal, nombres y correo electrónico del usuario.

**Entities:**

- `Role`: representa los roles disponibles dentro del sistema.

**Value Objects:**

- `PersonName`.
- `EmailAddress`.
- `UserId`.
- `ProfileId`.

**Enumerations:**

- `Roles`: representa los roles de usuario, administrador, guía turístico y propietario de agencia.

La relación entre Profile y User se establece mediante UserId, manteniendo la separación entre ambos módulos.

Los demás contextos utilizan identificadores y contratos de integración para consultar la información de identidad requerida por sus operaciones.

![Identity and Access Management Class Diagram](../assets/images/New-ClassDiagram-IdentityAccess.png)

---

#### 4.7.1.3. Bounded Context: Tour Management

Este contexto administra la creación, configuración, publicación y programación de los tours ofrecidos por las agencias de turismo.

**Aggregate Roots:**

- `Tour`: administra la información general, características, estado y checkpoints del recorrido.
- `TourSchedule`: administra las salidas programadas, capacidad y participantes asociados.

**Entities:**

- `Checkpoint`: representa un punto de control perteneciente al recorrido de un tour.
- `Participant`: representa a un turista asociado a una salida programada.

**Value Objects:**

- `TourDetails`.
- `DepartureDateTime`.
- `AgencyId`.
- `TourId`.
- `UserId`.
- `CheckpointId`.

**Enumerations:**

- `TourStatus`.
- `TourScheduleStatus`.
- `DifficultyLevel`.

El agregado Tour contiene los checkpoints y detalles del recorrido, mientras que TourSchedule administra la programación y los participantes.

Ambos agregados mantienen sus propias reglas de negocio y se relacionan mediante TourId, evitando dependencias estructurales innecesarias.

![Tour Management Class Diagram](../assets/images/New-ClassDiagram-TourManagement.png)

---

#### 4.7.1.4. Bounded Context: Tour Monitoring

Este contexto administra la ejecución de las expediciones, el seguimiento de participantes, el progreso del recorrido y las situaciones de riesgo.

**Aggregate Roots:**

- `TourExecution`: administra el ciclo de vida de la expedición, su estado, nivel de riesgo, checkpoints, participantes y acontecimientos registrados durante el recorrido.
- `ActiveTour`: representa una expedición activa y su información operativa.
- `Participant`: administra la identificación de los participantes asociados a una salida programada.

**Entities del agregado TourExecution:**

- `Checkpoint`.
- `ParticipantStatus`.
- `Incident`.
- `Alert`.
- `TimelineEntry`.

**Value Objects:**

- `GeoLocation`: representa una ubicación geográfica.
- `TimeWindow`: representa el intervalo temporal esperado para alcanzar un punto de control.

**Enumerations:**

- `TourStatus`.
- `RiskLevel`.
- `ParticipantAttendanceStatus`.

TourExecution concentra las reglas relacionadas con el inicio, pausa, reanudación y finalización de las expediciones, manteniendo la consistencia de sus entidades internas.

Los eventos de dominio permiten representar acontecimientos relevantes, como el inicio de una expedición, el registro de checkpoints, las alertas SOS y la finalización del recorrido.

Las referencias hacia otros contextos se realizan mediante identificadores de tours, usuarios y perfiles.

![Tour Monitoring Class Diagram](../assets/images/New-ClassDiagram-TourMonitoring.png)

---

#### 4.7.1.5. Bounded Context: Safety and Incident Management

Este contexto administra los incidentes, alertas de seguridad, registros de ubicación y telemetría asociados a las expediciones turísticas.

**Aggregate Root:**

- `Incident`: administra la información del incidente, su descripción, ubicación, usuario responsable, prioridad y estado de resolución.

**Enumerations:**

- `IncidentStatus`.
- `IncidentSeverity`.
- `AlertType`.
- `AlertStatus`.

**Persistence Entities:**

- `LocationReportJpaEntity`: almacena los registros de ubicación.
- `SafetyAlertJpaEntity`: almacena las alertas de seguridad.
- `TelemetryRecordJpaEntity`: almacena los registros de telemetría.
- `WearableRecordJpaEntity`: almacena información relacionada con los dispositivos wearables.

El agregado Incident concentra las reglas correspondientes al registro, seguimiento y resolución de incidentes.

Las entidades JPA se presentan separadamente debido a su responsabilidad dentro de la infraestructura de persistencia y no se consideran automáticamente entidades del modelo de dominio.

La identificación de las expediciones y usuarios asociados se realiza mediante sus respectivos identificadores.

![Safety and Incident Management Class Diagram](../assets/images/New-ClassDiagram-SafetyIncident.png)

---

#### 4.7.1.6. Bounded Context: Feedback and Tour Reviews

Este contexto administra las reseñas, comentarios y valoraciones realizadas por los turistas sobre las experiencias turísticas.

**Aggregate Root:**

- `Review`: administra la calificación de un tour, el usuario responsable y la fecha de creación de la reseña.

**Entity:**

- `Comment`: administra el contenido textual asociado a una reseña, manteniendo su propia identidad.

**Value Objects y modelos de consulta:**

- `Rating`: encapsula la calificación numérica y garantiza que se encuentre dentro del rango de 0 a 5 estrellas.
- `TourReviewStatistics`: representa las estadísticas de valoración de un tour, incluyendo la cantidad de reseñas, promedio y distribución de calificaciones.

Review y Comment se mantienen como modelos independientes y se relacionan mediante reviewId, sin incorporar una colección de comentarios dentro del agregado Review.

Las referencias a los usuarios y tours utilizan identificadores de tipo Long.

Las reglas de negocio consideran la publicación de una reseña por usuario y tour, así como la validación de que el turista haya asistido a una expedición finalizada.

![Feedback and Tour Reviews Class Diagram](../assets/images/New-ClassDiagram-FeedbackReviews.png)

---

#### 4.7.1.7. Bounded Context: Subscriptions and Payment Management

Este contexto administra los planes comerciales, suscripciones y pagos realizados por las agencias de turismo.

**Aggregate Roots:**

- `Plan`: administra las características, condiciones y precios de los planes comerciales.
- `Subscription`: administra el plan contratado, su vigencia y estado.
- `Payment`: administra la información económica y el estado de las transacciones.

**Value Object compartido:**

- `Money`: representa el monto y moneda utilizados en las operaciones comerciales.

**Enumerations:**

- `SubscriptionStatus`.
- `PaymentStatus`.

**Domain Event:**

- `PaymentCompletedEvent`: representa la confirmación de un pago y permite ejecutar las acciones correspondientes dentro del proceso de suscripción.

Cada agregado mantiene sus propias responsabilidades e invariantes de negocio. Las referencias entre planes, suscripciones, pagos y agencias se realizan mediante identificadores.

La comunicación con otros contextos mediante contratos de integración permite consultar información necesaria para las reglas comerciales sin acoplar directamente sus modelos de dominio.

![Subscriptions and Payment Management Class Diagram](../assets/images/New-ClassDiagram-Subscriptions.png)