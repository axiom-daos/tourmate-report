## 4.7. Software Object-Oriented Design

El diseño orientado a objetos de TourMate se fundamenta en los principios de Domain-Driven Design (DDD), organizando el modelo de dominio mediante Bounded Contexts con responsabilidades específicas.

El diseño identifica los agregados, entidades, Value Objects y eventos de dominio, manteniendo la separación entre contextos y utilizando referencias mediante identificadores y contratos de integración.

### 4.7.1. Class Diagrams

Los diagramas de clases representan la estructura del dominio, sus atributos, operaciones principales y relaciones, aplicando los siguientes patrones tácticos de DDD:

- **Aggregate Root:** raíz responsable de mantener la consistencia y las reglas de negocio de un agregado.
- **Entity:** objeto de dominio identificado de manera única.
- **Value Object:** objeto definido por sus valores y no por una identidad propia.
- **Domain Event:** acontecimiento relevante producido dentro del dominio.

Las relaciones entre diferentes Bounded Contexts se representan mediante dependencias lógicas y referencias por identificadores, evitando asociaciones estructurales directas entre sus entidades.

#### Diagrama de Clases General de TourMate

El diagrama general presenta los principales elementos del dominio, distribuidos en los seis Bounded Contexts y el módulo Shared Kernel.

Las flechas discontinuas representan dependencias y referencias entre contextos, mientras que las relaciones internas muestran la organización de sus respectivos modelos de dominio.

![TourMate General Class Diagram](../assets/images/New-ClassDiagram-General.png)

---

#### 4.7.1.1. Shared Kernel

El Shared Kernel contiene elementos reutilizables que permiten mantener la consistencia entre los diferentes módulos del sistema.

- **Value Objects:** Money, Currency y Coordinates.
- **Abstract Class:** AbstractDomainAggregateRoot, que proporciona operaciones para registrar y administrar eventos de dominio.

Money representa cantidades monetarias asociadas a una moneda, mientras que Coordinates permite representar posiciones y calcular distancias.

![Shared Kernel Class Diagram](../assets/images/New-ClassDiagram-Shared.png)

---

#### 4.7.1.2. Bounded Context: Identity and Access Management

Este contexto administra la identidad, autenticación y roles de los usuarios. Para efectos del reporte, se presenta junto con el módulo Profiles, encargado de gestionar la información personal.

- **Aggregate Roots:** User y Profile.
- **Entities:** Role.
- **Value Objects:** PersonName, EmailAddress, UserId y ProfileId.
- **Enumerations:** Roles.

La relación entre Profile y User se establece mediante UserId, respetando la separación entre ambos módulos.

![Identity and Access Management Class Diagram](../assets/images/New-ClassDiagram-IdentityAccess.png)

---

#### 4.7.1.3. Bounded Context: Tour Management

Este contexto administra la creación, configuración, publicación y programación de los tours ofrecidos por las agencias.

- **Aggregate Roots:** Tour y TourSchedule.
- **Entities:** Checkpoint y Participant.
- **Value Objects:** TourDetails, DepartureDateTime, AgencyId, TourId, UserId y CheckpointId.
- **Enumerations:** TourStatus, TourScheduleStatus y DifficultyLevel.

El agregado Tour contiene los checkpoints y detalles del recorrido, mientras que TourSchedule administra las salidas programadas y sus participantes. Ambos agregados mantienen su independencia mediante referencias por identificador.

![Tour Management Class Diagram](../assets/images/New-ClassDiagram-TourManagement.png)

---

#### 4.7.1.4. Bounded Context: Tour Monitoring

Este contexto gestiona la ejecución de las expediciones, el seguimiento de participantes, el progreso del recorrido y las situaciones de riesgo.

- **Aggregate Roots:** TourExecution, ActiveTour y Participant.
- **Entities:** Checkpoint, ParticipantStatus, Incident, Alert y TimelineEntry.
- **Value Objects:** GeoLocation y TimeWindow.
- **Enumerations:** TourStatus, RiskLevel y ParticipantAttendanceStatus.

TourExecution administra las reglas relacionadas con el inicio, desarrollo y finalización de las expediciones, manteniendo la consistencia de sus entidades internas.

Las referencias hacia otros contextos se realizan mediante identificadores de tours, usuarios y perfiles.

![Tour Monitoring Class Diagram](../assets/images/New-ClassDiagram-TourMonitoring.png)

---

#### 4.7.1.5. Bounded Context: Safety and Incident Management

Este contexto administra los incidentes, alertas de seguridad, registros de ubicación y telemetría asociados a las expediciones.

- **Aggregate Root:** Incident.
- **Enumerations:** IncidentStatus, IncidentSeverity, AlertType y AlertStatus.
- **Persistence Entities:** LocationReportJpaEntity, SafetyAlertJpaEntity, TelemetryRecordJpaEntity y WearableRecordJpaEntity.

El agregado Incident concentra las reglas relacionadas con el registro y resolución de incidentes. Las entidades JPA se presentan separadamente debido a su responsabilidad dentro de la infraestructura de persistencia.

La identificación de expediciones y usuarios se realiza mediante sus respectivos identificadores.

![Safety and Incident Management Class Diagram](../assets/images/New-ClassDiagram-SafetyIncident.png)

---

#### 4.7.1.6. Bounded Context: Feedback and Tour Reviews

Este contexto administra las reseñas, comentarios y valoraciones realizadas por los turistas sobre las expediciones.

- **Aggregate Root:** Review.
- **Entity:** Comment.
- **Value Objects:** Rating y TourReviewStatistics.

Review administra las valoraciones de los tours, mientras que Rating garantiza que la puntuación se encuentre dentro del rango de 0 a 5 estrellas.

Comment mantiene su identidad independiente y se relaciona con Review mediante reviewId. Las referencias a usuarios y tours utilizan identificadores de tipo Long.

TourReviewStatistics representa los resultados de las consultas estadísticas sobre las valoraciones de cada tour.

![Feedback and Tour Reviews Class Diagram](../assets/images/New-ClassDiagram-FeedbackReviews.png)

---

#### 4.7.1.7. Bounded Context: Subscriptions and Payment Management

Este contexto administra los planes comerciales, las suscripciones y los pagos realizados por las agencias de turismo.

- **Aggregate Roots:** Plan, Subscription y Payment.
- **Value Object compartido:** Money.
- **Enumerations:** SubscriptionStatus y PaymentStatus.
- **Domain Event:** PaymentCompletedEvent.

Cada agregado mantiene sus propias responsabilidades y reglas de negocio. Las referencias entre planes, suscripciones y pagos se realizan mediante identificadores.

El evento PaymentCompletedEvent representa la confirmación de un pago y permite ejecutar las acciones correspondientes dentro del proceso de suscripción.

![Subscriptions and Payment Management Class Diagram](../assets/images/New-ClassDiagram-Subscriptions.png)