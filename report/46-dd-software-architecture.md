## 4.6. Domain-Driven Software Architecture

### 4.6.1. Design-Level EventStorming

En esta sección se presenta el Design-Level EventStorming del proyecto TourMate, el cual se desarrolló en cuatro pasos:

* Para empezar, identificamos todos los Domain Events de TourMate. En esta etapa analizamos cada funcionalidad obtenida durante el análisis del negocio y registramos los eventos importantes que modifican el estado del sistema, como el registro de usuarios, la creación de tours, el inicio de recorridos, el reporte de incidentes o la generación de reportes.

![Event Storming](../assets/images/Design-Level-EventStorming-1.png)

* Luego, procedimos a organizar los Domain Events, eliminando los eventos repetidos, agrupando aquellos que pertenecían al mismo flujo de negocio y ordenando la secuencia lógica de cada proceso. Este refinamiento permitió obtener una visión más clara de los distintos procesos que forman parte de TourMate.

![Event Storming](../assets/images/Design-Level-EventStorming-2.png)

* Después, comenzamos a construir cada flujo funcional. Para cada Domain Event identificamos el comando que lo desencadena, representado por notas azules. Además, agregamos los actores responsables mediante notas amarillas, los Read Models para la toma de decisiones y las políticas representadas en color morado, las cuales automatizan determinadas acciones cuando ocurre un evento.

![Event Storming](../assets/images/Design-Level-EventStorming-3.png)

* Finalmente, integramos todos los flujos individuales en los respectivos Bounded Contexts del dominio.

![Event Storming](../assets/images/Design-Level-EventStorming-4.png)

Enlace para acceder al tablero de Miro:

https://miro.com/app/board/uXjVHrbqRdA=/?share_link_id=127054225300

### 4.6.2. Software Architecture Context Level Diagram

El diagrama de contexto corresponde al primer nivel del modelo C4 y representa a TourMate como un sistema de software central, identificando sus principales actores y sistemas externos.

Los actores principales son:

- **Tour Agency:** administra los tours, participantes, expediciones y suscripciones.
- **Tour Guide:** supervisa la ejecución de las expediciones, registra checkpoints y reporta incidentes.
- **Tourist:** consulta información sobre los tours, participa en expediciones y registra valoraciones sobre sus experiencias.

Asimismo, el diseño contempla la interacción con sistemas externos como OpenWeatherMap para información meteorológica, IoT System para datos de telemetría y Stripe para el procesamiento de pagos.

Estas integraciones representan funcionalidades previstas dentro de la arquitectura de la solución.

![Context Level Diagram](../assets/images/context-level-diagram.png)

### 4.6.3. Software Architecture Container Level Diagrams

El diagrama de contenedores corresponde al segundo nivel del modelo C4 y representa las principales unidades de software que conforman la arquitectura de TourMate, identificando sus responsabilidades, tecnologías y mecanismos de comunicación.

La arquitectura del backend sigue un enfoque de Monolito Modular basado en Domain-Driven Design (DDD), donde los Bounded Contexts delimitan las responsabilidades y modelos de dominio sin constituir microservicios independientes.

**Contenedores principales**

- **Landing Page:** sitio web informativo desarrollado con HTML, CSS y JavaScript, desplegado mediante GitHub Pages. Su finalidad es presentar la propuesta de valor de TourMate y orientar a los visitantes hacia la aplicación web.

- **Web Application:** aplicación desarrollada con Angular y TypeScript, desplegada mediante Firebase Hosting. Proporciona las interfaces de usuario y consume los servicios del backend mediante peticiones REST y recursos JSON.

- **Backend API:** desarrollado con Java y Spring Boot. Contiene la lógica de negocio organizada en Bounded Contexts, aplicando los principios de DDD, separación de responsabilidades y patrones de integración entre módulos.

- **Relational Database:** PostgreSQL, encargado de almacenar la información persistente del sistema mediante Spring Data JPA y JDBC.

**Organización del dominio**

El Backend API se organiza en los siguientes Bounded Contexts:

- Identity and Access Management.
- Tour Management.
- Tour Monitoring.
- Safety and Incident Management.
- Feedback and Tour Reviews.
- Subscriptions and Payment Management.

Asimismo, se cuenta con un Shared Kernel que proporciona elementos reutilizables para los diferentes módulos.

El módulo Profiles se presenta agrupado con Identity and Access Management para mantener la organización del reporte, aunque ambos se encuentran separados en el código fuente.

La comunicación entre contextos utiliza identificadores, fachadas, servicios de integración y eventos de dominio según las necesidades de cada módulo. Estas estrategias buscan mantener la independencia de los modelos de dominio y reducir el acoplamiento.

**Comunicación entre contenedores**

La aplicación web consume los servicios del Backend API mediante REST y JSON. El backend utiliza JPA y JDBC para acceder a PostgreSQL, mientras que la autenticación considera mecanismos de seguridad basados en JWT.

Los sistemas externos IoT System, OpenWeatherMap y Stripe se representan mediante líneas discontinuas, diferenciando las integraciones previstas de las relaciones identificadas en la implementación actual.

![Container Level Diagram](../assets/images/New-container-level-diagram.png)

### 4.6.4. Software Architecture Component Level Diagrams

Los diagramas de componentes corresponden al tercer nivel del modelo C4 y permiten visualizar la organización interna del Backend API de TourMate.

La arquitectura se fundamenta en Domain-Driven Design, organizando los componentes según sus responsabilidades dentro de los Bounded Contexts y aplicando patrones arquitectónicos que favorecen la modularidad, mantenibilidad y separación de la lógica de negocio.

**Organización por capas**

Los Bounded Contexts se estructuran considerando cuatro capas principales:

- **Interfaces:** contiene los controladores REST, recursos de entrada y salida, assemblers y contratos de integración. Su responsabilidad es recibir las solicitudes y delegarlas a los servicios correspondientes.

- **Application:** contiene Command Services, Query Services, manejadores de eventos y servicios de integración. Coordina los casos de uso y las operaciones del negocio.

- **Domain:** contiene Aggregate Roots, Entities, Value Objects, Commands, Queries, Domain Events y contratos de repositorios. Representa las reglas y modelos del negocio.

- **Infrastructure:** contiene las implementaciones de persistencia, repositorios Spring Data JPA, adaptadores técnicos y componentes de seguridad.

**Patrones arquitectónicos y de diseño**

- **Domain-Driven Design (DDD):** organiza la lógica de negocio mediante Bounded Contexts, agregados, entidades, Value Objects y reglas específicas del dominio.

- **Command Query Responsibility Segregation (CQRS):** separa las operaciones de escritura mediante Command Services y las operaciones de lectura mediante Query Services. TourMate aplica CQRS a nivel lógico, utilizando una base de datos compartida.

- **Repository Pattern:** abstrae las operaciones de acceso y persistencia de información mediante contratos de repositorios e implementaciones basadas en Spring Data JPA.

- **Anti-Corruption Layer (ACL):** facilita la integración entre contextos mediante servicios y contratos que buscan reducir el acoplamiento entre sus modelos de dominio.

- **Facade Pattern:** proporciona interfaces de acceso a las funcionalidades de otros contextos, evitando exponer innecesariamente sus detalles internos.

- **Domain Events:** representan acontecimientos relevantes del negocio y permiten ejecutar acciones asociadas mediante manejadores de eventos, como la finalización de una expedición o la confirmación de un pago.

- **Assembler Pattern:** facilita la transformación entre los recursos utilizados por la API REST y los comandos, consultas y modelos utilizados por las capas internas.

La aplicación de estos patrones presenta variaciones según el Bounded Context y su estado de implementación.

#### Component Level Diagram - Backend API

El diagrama general presenta los seis Bounded Contexts del reporte, sus interfaces REST, servicios de aplicación y componentes de persistencia.

Los controladores reciben las solicitudes de la aplicación web y delegan las operaciones a los servicios correspondientes. Los componentes de persistencia permiten almacenar y recuperar la información mediante PostgreSQL.

![Component Level Diagram](../assets/images/New-component-level-diagram.png)

#### 4.6.4.1. Subscriptions and Payment Management Component Diagram

Este contexto administra los planes comerciales, suscripciones y pagos asociados a las agencias de turismo.

Sus principales componentes son:

- Plan Command Services y Query Services.
- Subscription Command Services y Query Services.
- Payment Command Services y Query Services.
- Repositorios de planes, suscripciones y pagos.
- Servicios ACL y fachadas de integración.
- Manejadores de eventos de dominio.

Aplica CQRS para separar las operaciones de lectura y escritura, Repository Pattern para la persistencia y ACL para consultar información de Tour Management relacionada con los planes y límites de operación.

El evento PaymentCompletedEvent permite gestionar las acciones correspondientes a los pagos completados y la actualización de las suscripciones.

La integración con Stripe forma parte del diseño previsto de la solución.

![Subscriptions and Payment Management Components](../assets/images/components-subscriptions.png)

#### 4.6.4.2. Tour Monitoring Component Diagram

Este contexto gestiona la ejecución de las expediciones, el seguimiento de los participantes, los checkpoints y los estados de riesgo.

Sus principales componentes son:

- Active Tour Command Services y Query Services.
- Participant Command Services y Query Services.
- Tour Execution Command Services y Query Services.
- Repositorios de expediciones y participantes.
- Domain Events y Event Handlers.
- Servicios de integración con otros módulos.

Aplica CQRS para separar las operaciones de seguimiento y modificación del estado de las expediciones de las operaciones de consulta.

Los eventos de dominio representan acontecimientos como el inicio y finalización de una expedición, el registro de checkpoints y las alertas SOS.

La integración con otros módulos utiliza fachadas y, en determinados casos de la implementación actual, accesos directos a repositorios que constituyen oportunidades de mejora del desacoplamiento.

![Tour Monitoring Components](../assets/images/components-tour-monitoring.png)

#### 4.6.4.3. Safety and Incident Management Component Diagram

Este contexto administra los incidentes, alertas de seguridad, información de ubicación y registros de telemetría.

Sus principales componentes son:

- Incident Command Service.
- Incident Query Service.
- Incident Repository.
- Adaptadores de persistencia.
- Controladores de alertas, ubicación y telemetría.
- Componentes de integración con IAM.

La gestión de incidentes utiliza CQRS para separar el registro y resolución de incidentes de las operaciones de consulta.

Asimismo, incorpora mecanismos de validación de identidad y acceso mediante IAM y componentes de integración.

Algunos controladores de alertas, ubicación y telemetría acceden directamente a repositorios JPA, por lo que la aplicación de CQRS es parcial dentro de este contexto.

![Safety and Incident Management Components](../assets/images/components-safety.png)

#### 4.6.4.4. Tour Management Component Diagram

Este contexto administra la creación, consulta, actualización y eliminación de tours, así como la configuración de rutas y programación de expediciones.

Sus principales componentes son:

- Tour Command Services y Query Services.
- Tour Schedule Command Services y Query Services.
- Tour Repository.
- Tour Schedule Repository.
- Tour Management Context Facade.

Utiliza CQRS para separar las operaciones de lectura y escritura, Repository Pattern para la persistencia y una fachada que permite exponer consultas a otros contextos.

El modelo de dominio concentra las reglas relacionadas con la administración del catálogo de tours y sus salidas programadas.

![Tour Management Components](../assets/images/components-tour-management.png)

#### 4.6.4.5. Feedback and Tour Reviews Component Diagram

Este contexto administra las reseñas, comentarios y valoraciones realizadas por los turistas sobre los tours.

Sus principales componentes son:

- Review Command Services y Query Services.
- Comment Command Services y Query Services.
- Review Repository.
- Comment Repository.
- Review Eligibility Service.
- Review Actor Resolver.

Aplica CQRS para separar el registro, actualización y eliminación de reseñas de las operaciones de consulta y generación de estadísticas.

Los modelos Review y Comment utilizan repositorios independientes y se relacionan mediante identificadores.

La integración con IAM permite identificar al usuario responsable de la operación. Asimismo, el servicio de elegibilidad consulta información de Tour Monitoring para verificar que el turista haya asistido a una expedición finalizada antes de publicar una reseña.

![Feedback and Tour Reviews Components](../assets/images/components-feedback.png)

#### 4.6.4.6. Identity and Access Management Component Diagram

Este contexto administra la identidad, autenticación, roles y acceso de los usuarios de la plataforma.

El módulo Profiles complementa estas responsabilidades mediante la administración de la información personal.

Sus principales componentes son:

- User Command Services y Query Services.
- Role Command Services y Query Services.
- Profile Command Services y Query Services.
- Repositorios de usuarios, roles y perfiles.
- Servicios de seguridad mediante BCrypt y JWT.
- IAM Context Facade y Profiles Context Facade.

Aplica CQRS para separar las operaciones de administración de usuarios y perfiles de las operaciones de consulta.

El patrón Repository permite gestionar la persistencia de la información, mientras que las fachadas proporcionan contratos de integración para los demás Bounded Contexts.

![Identity and Access Management Components](../assets/images/components-iam.png)