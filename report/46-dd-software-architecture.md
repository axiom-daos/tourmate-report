## 4.6. Domain-Driven Software Architecture

### 4.6.1. Design-Level EventStorming

En esta sección se presenta el Design-Level EventStorming del proyecto Tourmate, el cúal se desarrollo en 4 pasos, los cúales se van a explicar a continuación:

* Para empezar, identificamos todos los Domain Events de Tourmate. En esta etapa analizamos cada funcionalidad obtenida durante el análisis del negocio y registramos todos los eventos importantes que modifican el estado del sistema, como el registro de usuarios, la creación de tours, el inicio de recorridos, el reporte de incidentes o la generación de reportes:

![Event Storming](../assets/images/Design-Level-EventStorming-1.png)

* Luego, procedimos a organizar los Domain Events, eliminando los eventos repetidos, agrupamos aquellos que pertenecían al mismo flujo de negocio y ordenamos la secuencia lógica de cada proceso. Este refinamiento permitió obtener una visión más clara de los distintos procesos que forman parte de Tourmate antes de incorporar elementos adicionales del modelo:

![Event Storming](../assets/images/Design-Level-EventStorming-2.png)


* Después de esto, comenzamos a construir cada flujo funcional. Para cada Domain Event identificamos el comando que lo desencadena, representado por notas azules. Además, agregamos los actores responsables de ejecutar cada comando mediante notas amarillas, cada Read Model para la toma de decisiones de los actores antes de realizar un comando y las políticas representadas en color morado, las cuales automatizan determinadas acciones cuando ocurre un evento. De esta manera logramos modelar el comportamiento completo de cada proceso de negocio:

![Event Storming](../assets/images/Design-Level-EventStorming-3.png)

* Finalmente, integramos todos los flujos individuales en los respectivos Bounded Context del dominio:

![Event Storming](../assets/images/Design-Level-EventStorming-4.png)

Enlace para acceder al tablero de Miro:
https://miro.com/app/board/uXjVHrbqRdA=/?share_link_id=127054225300

### 4.6.2. Software Architecture Context Level Diagram

El diagrama de contexto (C4 Nivel 1) delimita el ecosistema completo de **TourMate** como sistema de software central y su interacción con los tres actores principales (**Tour Agency**, **Tour Guide** y **Tourist**), así como con los tres sistemas externos críticos mediante protocolos HTTP/JSON: **OpenWeatherMap** (consulta de pronóstico y condiciones climáticas en ruta), **IoT System** (ingesta de telemetría biométrica y ubicación proveniente de wearables/balizas BLE) y **Stripe** (procesamiento de pagos recurrentes de suscripciones B2B).

![Context Level Diagram](../assets/images/context-level-diagram.png)

### 4.6.3. Software Architecture Container Level Diagrams

El diagrama de contenedores (C4 Nivel 2) descompone el sistema TourMate en unidades desplegables independientes, diseñadas bajo un enfoque **Domain-Driven Design (DDD)** mediante arquitectura de **Monolito Modular** en el backend:

- **Landing Page (Static Web — GitHub Pages):** Sitio informativo público desarrollado con HTML5, CSS3 y JavaScript ES6+ orientado a la captación y redirección de agencias y viajeros hacia la plataforma.
- **Web Application (Angular SPA — Firebase Hosting):** Aplicación web interactiva construida con Angular 20 y TypeScript, organizada internamente por módulos funcionales alineados a los *Bounded Contexts* del dominio (gestión de rutas, monitoreo en vivo, seguridad/incidentes, reseñas, IAM y suscripciones), comunicándose vía HTTPS/REST con tokens JWT.
- **Backend API (Spring Boot Modular Monolith — Render/Docker):** Contenedor principal en Java 27 + Spring Boot 4 que encapsula los **6 Bounded Contexts autónomos** (*Identity and Access Management*, *Tour Management*, *Tour Monitoring*, *Safety and Incident Management*, *Feedback and Tour Reviews* y *Subscriptions and Payment Management*) junto con un **Shared Kernel** transversal. Cada contexto delimitado mantiene fronteras estrictas de paquete y modelo: ninguna entidad de un contexto referencia directamente objetos de otro, sino únicamente identificadores tipados (`AgencyId`, `UserId`, `TourId`, `TourScheduleId`, `PlanId`), **Anti-Corruption Layers (ACLs)** para consultas síncronas y **Domain Events** para propagación asíncrona.
- **Relational Database (PostgreSQL 18):** Motor relacional gestionado donde cada Bounded Context administra sus propias tablas de persistencia sin acoplamiento de claves foráneas de dominio a nivel de objetos JPA, enlazando entidades entre contextos únicamente por IDs inmutables.
- **Sistemas Externos:** Integración desacoplada a través de adaptadores de infraestructura hacia Stripe (pasarela de pagos), OpenWeatherMap (datos meteorológicos) e IoT System (telemetría BLE/wearables).

![Container Level Diagram](../assets/images/container-level-diagram.png)

La siguiente vista complementaria ilustra la organización interna del contenedor **Backend API** bajo el enfoque estratégico de **Domain-Driven Design (Monolito Modular)**, explicitando sus *Bounded Contexts*, *Shared Kernel*, *ACLs* y flujo de *Domain Events*:

```mermaid
flowchart TB
    Client["Web Application (Angular SPA / REST + JWT)"]

    subgraph Backend["Backend API Container — Spring Boot Modular Monolith (DDD)"]
        direction TB
        SK["Shared Kernel (Money, Currency, Coordinates, Typed IDs, DomainEventPublisher)"]

        subgraph BCs["Autonomous Bounded Contexts"]
            direction LR
            IAM["IAM Context\n(Users, Agencies, TourGuides, JWT)"]
            TM["Tour Management\n(Tours, Checkpoints, Schedules)"]
            MON["Tour Monitoring\n(ActiveTours, IoT Telemetry, Weather)"]
            SAF["Safety & Incidents\n(Incidents, Alerts, Resolution)"]
            FDB["Feedback & Reviews\n(Reviews, Ratings, Comments)"]
            SUB["Subscriptions & Payments\n(Plans, Subscriptions, Payments)"]
        end

        ACL["Anti-Corruption Layers (Interfaces/ACL + Outbound Services)"]
        EV["Spring Domain Events Bus\n(PaymentCompletedEvent, TourStarted, IncidentReported)"]
    end

    DB[("PostgreSQL 18\n(Isolated Context Tables)")]
    EXT["External Systems\n(Stripe / OpenWeatherMap / IoT Hardware)"]

    Client --> BCs
    BCs <--> ACL
    BCs <--> EV
    BCs --> SK
    BCs --> DB
    MON --> EXT
    SUB --> EXT
```

### 4.6.4. Software Architecture Component Level Diagrams

A nivel de componentes (C4 Nivel 3), cada *Bounded Context* dentro del **Backend API** implementa de forma uniforme un conjunto de patrones tácticos y arquitectónicos que garantizan bajo acoplamiento, alta cohesión y trazabilidad de negocio:

1. **CQRS (Command Query Responsibility Segregation):** Todas las operaciones de negocio se dividen explícitamente en **Comandos** (mutaciones de estado como `CreateTourCommand`, `UpgradeSubscriptionCommand`, `StartActiveTourCommand`, ejecutadas por `*CommandService` sobre los *Aggregate Roots*) y **Consultas** (lecturas optimizadas sin efectos secundarios como `GetToursByAgencyQuery`, `GetAgencySubscriptionQuery`, atendidas por `*QueryService`). Los controladores REST actúan únicamente como adaptadores de entrada delegando al servicio CQRS correspondiente.
2. **Arquitectura en 4 Capas DDD:** Cada módulo organiza su código fuente en cuatro subpaquetes estrictos:
   - `interfaces` (*REST Controllers*, *Request/Response Resources*, *Assemblers* DTO-a-Command/Query y *ACL Facades*).
   - `application` (*CommandServices*, *QueryServices*, *EventHandlers* y *Outbound ACL Services*).
   - `domain` (*Aggregate Roots*, *Entities*, *Value Objects*, *Domain Events*, *Repository Ports* y reglas invariantes).
   - `infrastructure` (adaptadores de persistencia *Spring Data JPA*, pasarelas externas como Stripe/OpenWeatherMap, seguridad JWT/BCrypt y utilidades técnicas).
3. **Repository Pattern & Persistence Isolation:** El dominio declara interfaces de repositorio puras (`*Repository`), desacoplando las reglas de negocio del motor PostgreSQL y de anotaciones específicas de JPA o migraciones.
4. **Anti-Corruption Layer (ACL):** Ningún contexto accede directamente a repositorios internos de otro contexto. La comunicación síncrona inter-contexto utiliza contratos expuestos en `interfaces.acl` (ej. `TourContextFacade` para validar cuotas de tours antes de degradar un plan en *Subscriptions*, o `IamContextFacade` para verificar titularidad de agencia), consumidos a través de `application.internal.outboundservices.acl`.
5. **Domain Events Pattern (`DomainEventPublisher`):** Los cambios de estado significativos publican eventos inmutables de dominio procesados de forma desacoplada por `@EventListener` en la capa de aplicación (por ejemplo, `PaymentCompletedEvent` activa la suscripción tras confirmar el pago sin acoplar los agregados `Payment` y `Subscription`).
6. **Result Pattern & RFC 9457 Problem Details:** La validación de reglas invariantes y errores de negocio retorna respuestas estructuradas estandarizadas (`ProblemDetail` con códigos `400`, `403`, `404`, `409`, `422`), preservando consistencia en la API REST.

El siguiente diagrama detalla la estructura estándar de patrones **DDD + CQRS + ACL + Domain Events** replicada internamente en los componentes de cada *Bounded Context*:

```mermaid
flowchart LR
    CTRL["interfaces.rest\nControllers & Resources"] -->|Command| CS["application.commandservices\nCommandService (Write Model)"]
    CTRL -->|Query| QS["application.queryservices\nQueryService (Read Model)"]
    CS -->|Enforce Invariants| AGG["domain.model.aggregates\nAggregate Root & Value Objects"]
    AGG -->|Publish| EVT["Domain Events\n(DomainEventPublisher)"]
    EVT -->|React| EH["application.eventhandlers\nEvent Listeners"]
    CS -->|Cross-BC Check| OUT["application.outboundservices.acl\nExternal Context Adapter"]
    OUT -->|Contracts| ACLF["Other BC interfaces.acl\nContextFacade"]
    CS --> REPO["domain.repositories\nRepository Interface"]
    QS --> REPO
    REPO <-->|Implemented by| JPA["infrastructure.persistence.jpa\nSpring Data PostgreSQL"]
```

A continuación se presenta la vista consolidada de componentes del ecosistema TourMate seguida por el desglose detallado de cada *Bounded Context*:

![Component Level Diagram](../assets/images/component-level-diagram.png)

#### 4.6.4.1. Subscriptions and Payment Management Component Diagram
Integra los componentes de gestión de planes (`PlanCommandService`/`QueryService`), ciclo de vida de suscripciones (`SubscriptionCommandService`/`QueryService`), procesamiento de pagos (`PaymentCommandService` con adaptador Stripe), **ACL hacia Tour Management** para verificar límites de cuota de tours al cambiar de plan y escucha del evento `PaymentCompletedEvent`.

![ComponentDiagram](../assets/images/subscriptions-payment-components.png)

#### 4.6.4.2. Tour Monitoring Component Diagram
Coordina la supervisión en tiempo real mediante `ActiveTourManagement`, ingesta de telemetría IoT (`IoT Data Processing`), seguimiento geográfico (`Location Tracking`) y adaptador ACL/externo hacia **OpenWeatherMap** (`Weather Monitoring`) siguiendo el flujo CQRS sobre agregados de expedición activa.

![ComponentDiagram](../assets/images/tour-monitoring-components.png)

#### 4.6.4.3. Safety Incident Component Diagram
Agrupa los componentes CQRS para el reporte inmediato de incidentes (`Incident Reporting`), administración del expediente (`Incident Management`), transiciones de estado (`Incident Status Management`) y cierre documentado (`Incident Resolution`), emitiendo eventos de alerta de seguridad hacia los responsables.

![ComponentDiagram](../assets/images/safety-incident-components.png)

#### 4.6.4.4. Tour Management Component Diagram
Administra el catálogo comercial de rutas (`Tour Management`), la secuencia de balizas y paradas (`Checkpoint Management`), la programación de salidas (`Tour Schedule Management`) y el control de nómina e inscripciones (`Participant Management`), exponiendo su fachada ACL para validaciones de cuota y disponibilidad.

![ComponentDiagram](../assets/images/tour-management-components.png)

#### 4.6.4.5. Feedback and Review Component Diagram
Separa comandos y consultas para la creación y moderación de reseñas (`Review Management`), cálculo y validación de calificaciones (`Rating Management`) y gestión de comentarios asociados (`Comment Management`), vinculándose al catálogo mediante identificadores `TourId` y `UserId`.

![ComponentDiagram](../assets/images/feedback-review-components.png)

#### 4.6.4.6. IAM Component Diagram
Centraliza la autenticación mediante JWT (`Authentication`), autorización basada en roles RBAC (`Authorization`), gestión de cuentas (`User Management`), registro empresarial (`Agency Management`) y perfiles de guías (`Tour Guide Management`), actuando como proveedor de identidad vía ACL para todos los demás contextos.

![ComponentDiagram](../assets/images/iam-components.png)
