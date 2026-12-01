## 4.8. Database Design

### 4.8.1. Database Diagrams

El diseño de persistencia de **TourMate** está estructurado en **6 Bounded Contexts** sobre **PostgreSQL**, agrupando **15 tablas relacionales** bajo los principios de **Domain-Driven Design (DDD)**. Cada contexto delimitado es propietario exclusivo de sus tablas, reglas de integridad y atributos de auditoría (`created_at`, `updated_at`), mientras que las referencias hacia agregados pertenecientes a otros contextos se materializan únicamente mediante identificadores UUID lógicos (`agency_id`, `user_id`, `tour_id`, `tour_schedule_id`, `active_tour_id`, `plan_id`) sin acoplamiento de claves foráneas entre módulos independientes en código de dominio.

#### 4.8.1.1. Bounded Context: Identity and Access Management (IAM)
Administra las entidades de identidad, autenticación y perfiles organizacionales a través de tres tablas principales:
- **`users`**: Almacena las cuentas del sistema con clave primaria `id (uuid)`, `first_name`, `last_name`, identificador único de acceso `email`, hash criptográfico `password_hash` (BCrypt) y el atributo `role` (`ADMIN`, `TOURIST`, `AGENCY_OWNER`, `TOUR_GUIDE`).
- **`agencies`**: Representa a las agencias operadoras B2B mediante `id (uuid)`, clave foránea interna `owner_id -> users.id`, razón social `business_name`, `description`, `phone`, `contact_email`, `website` y `address`.
- **`tour_guides`**: Especializa el perfil operativo de los guías usando `user_id -> users.id`, vínculo interno `agency_id -> agencies.id`, idiomas certificados (`languages`) y número telefónico (`phone_number`).

![IAM](../assets/images/db_IAM.png)

#### 4.8.1.2. Bounded Context: Tour Management
Gestiona el catálogo comercial de expediciones y sus salidas programadas mediante tres tablas autónomas:
- **`tours`**: Contiene la definición del producto turístico (`id`, referencia externa lógica a `agencies(id)` vía `agency_id`, `title`, `description`, `duration`, `difficulty`, `price_amount`, `price_currency` y ciclo de vida `status`).
- **`checkpoints`**: Modela las paradas físicas y nodos BLE ordenados de cada ruta (`id`, clave foránea interna `tour_id -> tours.id`, `name`, coordenadas `latitude`/`longitude`, `order_index` y `description`).
- **`tour_schedules`**: Registra las fechas de salida habilitadas para reserva (`id`, `tour_id -> tours.id`, `departure_datetime`, `max_capacity` y estado `status`).

![tour-management](../assets/images/db_TourManagement.png)

#### 4.8.1.3. Bounded Context: Tour Monitoring
Persiste el estado en tiempo real y la trazabilidad operativa de las expediciones en ejecución mediante dos tablas:
- **`active_tours`**: Controla la instancia activa de una salida (`id`, referencias lógicas `tour_schedule_id` hacia *Tour Management* y `guide_id` hacia *IAM*, estado operacional `status`, geoposicionamiento `current_latitude`/`current_longitude`, y marcas `started_at`/`finished_at`).
- **`participants`**: Registra la asistencia efectiva de los turistas en la expedición (`tour_schedule_id`, `user_id` como clave compuesta lógica y marca de ingreso `joined_at`).

![tour-monitoring](../assets/images/db_TourMonitoring.png)

#### 4.8.1.4. Bounded Context: Safety and Incident Management
Soporta la documentación formal y respuesta ante emergencias o anomalías de ruta a través de la tabla principal del contexto:
- **`incidents`**: Registra cada eventualidad reportada en campo (`id`, referencias lógicas `active_tour_id` hacia *Tour Monitoring* y `reported_by_user_id` hacia *IAM*, `description` clínica/operativa, coordenadas `latitude`/`longitude`, fecha de reporte `reported_at` y estado de atención `status`).

![safety-and-incident-management](../assets/images/db_SafetyIncidents.png)

#### 4.8.1.5. Bounded Context: Feedback and Tour Reviews
Almacena la retroalimentación cualitativa y cuantitativa posterior a las expediciones en dos tablas interrelacionadas:
- **`reviews`**: Registra las valoraciones emitidas por los participantes (`id`, referencias lógicas `user_id` y `tour_id`, calificación numérica `rating` en escala de 0 a 5 y `created_at`).
- **`comments`**: Permite anexar comentarios y respuestas sobre una reseña existente (`id`, clave foránea interna `review_id -> reviews.id`, `content` y `created_at`).

![feedback-and-tour-review](../assets/images/db_feedbackTour.png)

#### 4.8.1.6. Bounded Context: Subscriptions and Payment Management
Soporta la monetización B2B, gestión de planes y trazabilidad financiera mediante cuatro tablas especializadas:
- **`plans`**: Define los planes comerciales disponibles (`id`, `name`, monto base `price_amount` y moneda `price_currency`).
- **`plan_features`**: Desglosa las capacidades y límites operativos por plan (`id`, `plan_id -> plans.id`, `description` y `value`).
- **`subscriptions`**: Controla el contrato vigente de cada agencia (`id`, referencia lógica `agency_id` hacia *IAM*, `plan_id -> plans.id`, estado `status` y fecha `activated_at`).
- **`payments`**: Registra las órdenes de cobro procesadas (`id`, `agency_id`, `plan_id -> plans.id`, `amount`, `currency`, estado de transacción `status` y marca `requested_at`).

![subscriptions-and-payment-management](../assets/images/db_Subscriptions.png)

> [!NOTE]
> A nivel de implementación en runtime (Spring Boot + PostgreSQL 18), las entidades JPA extienden `AuditableAbstractAggregateRoot`, añadiendo columnas automáticas de auditoría (`created_at`, `updated_at`) e índices sobre claves primarias y referencias lógicas entre *Bounded Contexts*.

<div style="page-break-before: always;"></div>

### 4.8.2 Database Dictionary

| Entidad | Descripción |
|---|---|
| `users` | Usuarios de la plataforma |
| `agencies` | Agencias de turismo registradas |
| `tour_guides` | Perfil de guía asociado a un usuario y a una agencia |
| `tours` | Catálogo de tours ofrecidos por las agencias |
| `checkpoints` | Puntos de control/paradas que componen la ruta de un tour |
| `tour_schedules` | Salidas programadas de un tour |
| `participants` | Usuarios inscritos en una salida programada |
| `active_tours` | Tours en ejecución, con seguimiento de ubicación en tiempo real |
| `incidents` | Incidentes reportados durante un tour activo |
| `plans` | Planes de suscripción disponibles para agencias |
| `plan_features` | Características incluidas en cada plan |
| `subscriptions` | Suscripción de una agencia a un plan |
| `payments` | Pagos realizados por las agencias por un plan |
| `reviews` | Calificaciones de usuarios sobre tours |
| `comments` | Comentarios asociados a una reseña |

---