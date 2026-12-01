## 4.8. Database Design

### 4.8.1. Database Diagrams

El diseño de base de datos de TourMate se organiza en seis Bounded Contexts, siguiendo los principios de Domain-Driven Design (DDD) para favorecer la modularidad, mantenibilidad y separación de responsabilidades del sistema.

La persistencia de la información se realiza mediante PostgreSQL, utilizando un modelo relacional que permite almacenar los datos correspondientes a cada contexto del negocio.

Cada Bounded Context agrupa sus propios objetos de persistencia según las responsabilidades de su modelo de dominio. La integración entre contextos se representa mediante identificadores que permiten mantener la trazabilidad de las operaciones sin generar dependencias directas entre sus modelos de dominio.

A continuación, se presentan los diagramas de base de datos del diseño propuesto y la descripción de sus principales objetos de persistencia.

**Bounded Context: Identity and Access Management**

Este contexto almacena la información relacionada con la identidad de los usuarios, las agencias de turismo y los perfiles de los guías turísticos.

Los principales objetos de persistencia son:

- `users`: almacena la información personal, las credenciales de acceso y los roles de los usuarios.
- `agencies`: almacena los datos empresariales y de contacto de las agencias de turismo.
- `tour_guides`: registra la información de los guías turísticos y su vinculación con los usuarios y agencias.

Las relaciones mediante `user_id`, `owner_id` y `agency_id` permiten identificar a los usuarios responsables de las agencias y a los guías asociados.

![IAM](../assets/images/IAM_database.png)

**Bounded Context: Tour Management**

Este contexto almacena la información correspondiente a la creación, configuración y programación de las expediciones turísticas.

Los principales objetos de persistencia son:

- `tours`: almacena los datos generales del tour, descripción, duración, dificultad, precio y estado.
- `checkpoints`: registra los puntos de control que conforman la ruta, incluyendo sus coordenadas y orden dentro del recorrido.
- `tour_schedules`: almacena las fechas programadas, capacidad y estado de las expediciones.
- `participants`: representa, dentro del diseño propuesto, la inscripción de los usuarios en las salidas programadas.

Un tour puede contener múltiples checkpoints y contar con diferentes salidas programadas. Las referencias mediante `tour_id` y `tour_schedule_id` permiten mantener la trazabilidad de los recorridos y sus participantes.

![tour-management](../assets/images/tour-management-database.png)

**Bounded Context: Tour Monitoring**

Este contexto almacena la información operativa de las expediciones durante su ejecución.

El principal objeto de persistencia representado en el diagrama es:

- `active_tours`: almacena el estado de la expedición, las coordenadas actuales, el guía responsable y las fechas de inicio y finalización del recorrido.

Las referencias mediante `tour_schedule_id` y `guide_id` permiten identificar la salida programada y al guía responsable de la expedición.

Estos datos proporcionan información para el seguimiento del recorrido y la supervisión de las operaciones turísticas.

![tour-monitoring](../assets/images/tour-monitoring.png)

**Bounded Context: Safety and Incident Management**

Este contexto almacena la información relacionada con los incidentes reportados durante las expediciones turísticas.

El principal objeto de persistencia representado en el diagrama es:

- `incidents`: registra la descripción del incidente, su ubicación geográfica, la fecha del reporte, el usuario responsable del registro y su estado de resolución.

Las referencias mediante `active_tour_id` y `reported_by_user_id` permiten identificar la expedición y el usuario asociados al incidente.

La persistencia de estos registros facilita el seguimiento de las situaciones de riesgo y mantiene un historial de los incidentes ocurridos durante las expediciones.

![safety-and-incident-management](../assets/images/safety-and-incident-management.png)

**Bounded Context: Feedback and Tour Reviews**

Este contexto almacena las valoraciones y comentarios realizados por los turistas sobre las experiencias turísticas.

Los principales objetos de persistencia son:

- `reviews`: almacena la calificación otorgada al tour, el identificador del usuario, el identificador del tour y la fecha de creación.
- `comments`: almacena el contenido textual asociado a una reseña y su fecha de creación.

Ambos objetos mantienen su propia identidad y se relacionan mediante `review_id`.

Las referencias `user_id` y `tour_id` permiten identificar al autor de la reseña y al tour evaluado, sin establecer asociaciones directas entre los modelos de dominio de diferentes contextos.

![feedback-and-tour-review](../assets/images/feedback-and-tour-review.png)

**Bounded Context: Subscriptions and Payment Management**

Este contexto almacena la información comercial y financiera relacionada con los planes, suscripciones y pagos de las agencias de turismo.

Los principales objetos de persistencia son:

- `plans`: almacena los planes comerciales disponibles, sus precios y monedas.
- `plan_features`: registra las características y beneficios incluidos en cada plan.
- `subscriptions`: almacena el plan contratado por una agencia, su estado y fecha de activación.
- `payments`: registra las transacciones realizadas, incluyendo el monto, moneda, estado y fecha de solicitud.

Las referencias mediante `plan_id` permiten identificar el plan asociado a sus características, suscripciones y pagos. Por otro lado, `agency_id` permite identificar a la agencia responsable de la contratación.

![subscriptions-and-payment-management](../assets/images/subscriptions-and-payment-management.png)

<div style="page-break-before: always;"></div>

### 4.8.2. Database Dictionary

El diccionario de base de datos describe los principales objetos de persistencia representados en los diagramas, identificando el Bounded Context al que pertenecen y su responsabilidad dentro del sistema.

| Entidad | Bounded Context | Descripción |
|---|---|---|
| `users` | Identity and Access Management | Almacena la información personal, credenciales y roles de los usuarios. |
| `agencies` | Identity and Access Management | Almacena los datos empresariales y de contacto de las agencias. |
| `tour_guides` | Identity and Access Management | Registra los perfiles de los guías y su vinculación con usuarios y agencias. |
| `tours` | Tour Management | Almacena el catálogo de tours ofrecidos por las agencias. |
| `checkpoints` | Tour Management | Registra los puntos de control y sus coordenadas dentro de una ruta. |
| `tour_schedules` | Tour Management | Almacena las salidas programadas, capacidad y estado de las expediciones. |
| `participants` | Tour Management | Representa la inscripción de usuarios en las salidas programadas dentro del diseño propuesto. |
| `active_tours` | Tour Monitoring | Almacena los datos operativos y de seguimiento de las expediciones. |
| `incidents` | Safety and Incident Management | Registra los incidentes, su ubicación, descripción y estado de resolución. |
| `reviews` | Feedback and Tour Reviews | Almacena las calificaciones realizadas por los turistas sobre los tours. |
| `comments` | Feedback and Tour Reviews | Almacena los comentarios asociados a las reseñas. |
| `plans` | Subscriptions and Payment Management | Almacena los planes comerciales disponibles para las agencias. |
| `plan_features` | Subscriptions and Payment Management | Registra las características y beneficios de cada plan. |
| `subscriptions` | Subscriptions and Payment Management | Almacena las suscripciones contratadas por las agencias. |
| `payments` | Subscriptions and Payment Management | Registra las transacciones económicas asociadas a los planes. |

---