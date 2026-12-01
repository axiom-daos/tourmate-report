## 4.8. Database Design

### 4.8.1. Database Diagrams

El diseño de base de datos de TourMate está estructurado en seis bounded contexts, siguiendo los principios de Domain-Driven Design para garantizar la modularidad, escalabilidad y mantenibilidad del sistema.

Cada contexto gestiona de forma autónoma una parte específica del negocio: Identity and Access Management, Tour Management, Tour Monitoring, Safety and Incident Management, Feedback and Tour Reviews y Subscriptions and Payment Management.

La integración lógica entre estos contextos permite mantener la trazabilidad de las operaciones, desde el registro del usuario y la configuración del tour hasta la ejecución de las expediciones, el monitoreo de seguridad y la creación de reseñas.

**Bounded Context: Identity and Access Management**

![IAM](../assets/images/IAM_database.png)

**Bounded Context: Tour Management**

![tour-management](../assets/images/tour-management-database.png)

**Bounded Context: Tour Monitoring**

![tour-monitoring](../assets/images/tour-monitoring.png)

**Bounded Context: Safety and Incident Management**

![safety-and-incident-management](../assets/images/safety-and-incident-management.png)

**Bounded Context: Feedback and Tour Reviews**

![feedback-and-tour-review](../assets/images/feedback-and-tour-review.png)

**Bounded Context: Subscriptions and Payment Management**

![subscriptions-and-payment-management](../assets/images/subscriptions-and-payment-management.png)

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