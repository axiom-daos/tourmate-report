## 4.8. Database Design

### 4.8.1. Database Diagrams

El diseño de base de datos de TourMate se organiza en seis Bounded Contexts, siguiendo los principios de Domain-Driven Design (DDD) para favorecer la modularidad, mantenibilidad y separación de responsabilidades del sistema.

La persistencia de la información se realiza mediante PostgreSQL, utilizando un modelo relacional que permite almacenar y recuperar los datos correspondientes a cada contexto del negocio.

El diseño presentado comprende 15 tablas principales, distribuidas según las responsabilidades de los seis Bounded Contexts. Cada contexto administra sus propios objetos de persistencia y establece relaciones internas mediante claves primarias y foráneas.

Las referencias entre diferentes contextos se representan mediante identificadores, como `agency_id`, `user_id`, `tour_id` y `tour_schedule_id`, permitiendo mantener la trazabilidad de las operaciones sin establecer asociaciones directas entre sus modelos de dominio.

A continuación, se presentan los diagramas del diseño de persistencia propuesto, detallando las tablas, atributos y relaciones principales de cada Bounded Context.

#### 4.8.1.1. Bounded Context: Identity and Access Management (IAM)

Este contexto administra la información relacionada con la identidad, autenticación, agencias operadoras y perfiles de los guías turísticos.

**Objetos de persistencia:**

- **`users`:** almacena las cuentas de los usuarios mediante una clave primaria `id`, nombres (`first_name`), apellidos (`last_name`), correo electrónico (`email`), contraseña protegida mediante hash (`password_hash`) y rol asignado (`role`).

- **`agencies`:** almacena la información empresarial de las agencias mediante `id`, `owner_id`, razón social (`business_name`), descripción, teléfono, correo de contacto, sitio web y dirección.

- **`tour_guides`:** registra la información operativa de los guías turísticos mediante `user_id`, `agency_id`, idiomas y número telefónico.

**Relaciones de persistencia:**

- `agencies.owner_id` referencia a `users.id`.
- `tour_guides.user_id` referencia a `users.id`.
- `tour_guides.agency_id` referencia a `agencies.id`.

Estas relaciones permiten identificar a los propietarios de las agencias y a los guías turísticos asociados, manteniendo la trazabilidad de las cuentas y perfiles organizacionales.

![IAM Database Diagram](../assets/images/IAM_database.png)

---

#### 4.8.1.2. Bounded Context: Tour Management

Este contexto administra la información correspondiente al catálogo de tours, configuración de rutas, puntos de control y programación de expediciones turísticas.

**Objetos de persistencia:**

- **`tours`:** almacena la información general del tour mediante `id`, `agency_id`, título, descripción, duración, dificultad, precio, moneda y estado.

- **`checkpoints`:** registra los puntos de control que conforman el recorrido mediante `id`, `tour_id`, nombre, latitud, longitud, orden secuencial y descripción.

- **`tour_schedules`:** almacena las salidas programadas mediante `id`, `tour_id`, fecha y hora de salida (`departure_datetime`), capacidad máxima (`max_capacity`) y estado.

- **`participants`:** representa la inscripción de los turistas en las salidas programadas mediante `tour_schedule_id`, `user_id` y fecha de incorporación (`joined_at`).

**Relaciones de persistencia:**

- `checkpoints.tour_id` referencia a `tours.id`.
- `tour_schedules.tour_id` referencia a `tours.id`.
- `participants.tour_schedule_id` referencia a `tour_schedules.id`.
- `tours.agency_id` identifica a la agencia perteneciente al contexto IAM.
- `participants.user_id` identifica al usuario registrado en IAM.

Un tour puede contener múltiples checkpoints y contar con diferentes salidas programadas. Asimismo, cada salida puede registrar múltiples participantes.

Esta organización permite almacenar de manera estructurada la planificación de los recorridos y mantener la trazabilidad de las expediciones.

![Tour Management Database Diagram](../assets/images/tour-management-database.png)

---

#### 4.8.1.3. Bounded Context: Tour Monitoring

Este contexto administra la información operativa correspondiente al seguimiento y ejecución de las expediciones turísticas.

**Objeto de persistencia:**

- **`active_tours`:** almacena la información de una expedición activa mediante `id`, `tour_schedule_id`, `guide_id`, estado operacional (`status`), coordenadas actuales (`current_latitude` y `current_longitude`), fecha de inicio (`started_at`) y fecha de finalización (`finished_at`).

**Referencias entre contextos:**

- `tour_schedule_id` identifica la salida programada correspondiente a Tour Management.
- `guide_id` identifica al guía responsable registrado en IAM.

La persistencia de esta información permite mantener un registro del estado operativo de las expediciones, sus ubicaciones y tiempos de ejecución.

Las referencias mediante identificadores permiten integrar la información de planificación y seguimiento sin establecer asociaciones directas entre las entidades de diferentes Bounded Contexts.

![Tour Monitoring Database Diagram](../assets/images/tour-monitoring.png)

---

#### 4.8.1.4. Bounded Context: Safety and Incident Management

Este contexto administra la información relacionada con los incidentes y situaciones de riesgo reportadas durante las expediciones turísticas.

**Objeto de persistencia:**

- **`incidents`:** almacena los incidentes mediante `id`, `active_tour_id`, `reported_by_user_id`, descripción, coordenadas geográficas (`latitude` y `longitude`), fecha del reporte (`reported_at`) y estado de atención (`status`).

**Referencias entre contextos:**

- `active_tour_id` identifica la expedición correspondiente a Tour Monitoring.
- `reported_by_user_id` identifica al usuario responsable del reporte registrado en IAM.

La persistencia de estos registros permite mantener un historial de los incidentes ocurridos durante las expediciones, facilitar su seguimiento y registrar su estado de resolución.

El contexto mantiene la responsabilidad sobre sus propios registros de incidentes, utilizando identificadores para consultar información relacionada con otros módulos.

![Safety and Incident Management Database Diagram](../assets/images/safety-and-incident-management.png)

---

#### 4.8.1.5. Bounded Context: Feedback and Tour Reviews

Este contexto administra la información correspondiente a las valoraciones y comentarios realizados por los turistas sobre las experiencias turísticas.

**Objetos de persistencia:**

- **`reviews`:** almacena las reseñas mediante `id`, `user_id`, `tour_id`, calificación numérica (`rating`) dentro del rango de 0 a 5 estrellas y fecha de creación (`created_at`).

- **`comments`:** almacena los comentarios mediante `id`, `review_id`, contenido textual (`content`) y fecha de creación (`created_at`).

**Relaciones de persistencia:**

- `comments.review_id` referencia a `reviews.id`.
- `reviews.user_id` identifica al autor de la reseña registrado en IAM.
- `reviews.tour_id` identifica al tour evaluado perteneciente a Tour Management.

Review y Comment mantienen su propia identidad y se relacionan mediante el identificador de la reseña.

Las reglas de negocio consideran una reseña por usuario y tour, así como la validación de que el turista haya asistido a una expedición finalizada.

La información almacenada permite realizar consultas sobre las valoraciones y obtener estadísticas relacionadas con la satisfacción de los turistas.

![Feedback and Tour Reviews Database Diagram](../assets/images/feedback-and-tour-review.png)

---

#### 4.8.1.6. Bounded Context: Subscriptions and Payment Management

Este contexto administra la información comercial y financiera relacionada con los planes, suscripciones y pagos realizados por las agencias de turismo.

**Objetos de persistencia:**

- **`plans`:** almacena los planes comerciales disponibles mediante `id`, nombre (`name`), precio (`price_amount`) y moneda (`price_currency`).

- **`plan_features`:** registra las características y beneficios de cada plan mediante `id`, `plan_id`, descripción (`description`) y valor (`value`).

- **`subscriptions`:** almacena las suscripciones contratadas mediante `id`, `agency_id`, `plan_id`, estado (`status`) y fecha de activación (`activated_at`).

- **`payments`:** registra las transacciones económicas mediante `id`, `agency_id`, `plan_id`, monto (`amount`), moneda (`currency`), estado de la transacción (`status`) y fecha de solicitud (`requested_at`).

**Relaciones de persistencia:**

- `plan_features.plan_id` referencia a `plans.id`.
- `subscriptions.plan_id` referencia a `plans.id`.
- `payments.plan_id` referencia a `plans.id`.
- `subscriptions.agency_id` identifica a la agencia que contrata el servicio.
- `payments.agency_id` identifica a la agencia responsable del pago.

Un plan puede contener múltiples características y estar asociado a diferentes suscripciones y pagos.

Esta organización permite mantener la trazabilidad de las contrataciones, características comerciales y operaciones financieras de la plataforma.

![Subscriptions and Payment Management Database Diagram](../assets/images/subscriptions-and-payment-management.png)

---

**Consideraciones de implementación**

Los diagramas anteriores representan el diseño de persistencia propuesto para TourMate. La implementación del backend utiliza Spring Boot, Spring Data JPA y PostgreSQL.

Los repositorios permiten administrar las operaciones de persistencia de cada Bounded Context, manteniendo la separación de responsabilidades entre la lógica del dominio y los mecanismos de almacenamiento.

Asimismo, los mecanismos de auditoría permiten registrar información temporal de creación (`created_at`) y actualización (`updated_at`) en las entidades que los incorporan.

Los tipos de identificadores, restricciones, cardinalidades y objetos de persistencia pueden presentar diferencias entre el diseño inicial y la implementación actual del backend. Por ejemplo, determinados identificadores implementados en Feedback and Tour Reviews utilizan el tipo Long, mientras que los diagramas iniciales representan identificadores UUID.

<div style="page-break-before: always;"></div>

### 4.8.2. Database Dictionary

El diccionario de base de datos describe los principales objetos de persistencia representados en los diagramas, identificando el Bounded Context al que pertenecen y su responsabilidad dentro del sistema.

| Entidad | Bounded Context | Descripción |
|---|---|---|
| `users` | Identity and Access Management | Almacena las cuentas, información personal, credenciales y roles de los usuarios. |
| `agencies` | Identity and Access Management | Almacena los datos empresariales y de contacto de las agencias turísticas. |
| `tour_guides` | Identity and Access Management | Registra los perfiles de los guías turísticos y su vinculación con usuarios y agencias. |
| `tours` | Tour Management | Almacena el catálogo de tours, características, precios y estados. |
| `checkpoints` | Tour Management | Registra los puntos de control, coordenadas y orden dentro de cada ruta. |
| `tour_schedules` | Tour Management | Almacena las salidas programadas, fechas, capacidad y estado de las expediciones. |
| `participants` | Tour Management | Representa la inscripción de los turistas en las salidas programadas dentro del diseño propuesto. |
| `active_tours` | Tour Monitoring | Almacena el estado operativo, ubicación y tiempos de ejecución de las expediciones. |
| `incidents` | Safety and Incident Management | Registra los incidentes, descripción, ubicación, fecha y estado de resolución. |
| `reviews` | Feedback and Tour Reviews | Almacena las valoraciones realizadas por los turistas sobre los tours. |
| `comments` | Feedback and Tour Reviews | Registra los comentarios asociados a las reseñas. |
| `plans` | Subscriptions and Payment Management | Almacena los planes comerciales, precios y monedas. |
| `plan_features` | Subscriptions and Payment Management | Registra las características y beneficios incluidos en cada plan. |
| `subscriptions` | Subscriptions and Payment Management | Almacena las suscripciones contratadas por las agencias y su estado. |
| `payments` | Subscriptions and Payment Management | Registra las transacciones económicas asociadas a los planes. |

---