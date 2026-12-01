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

El diagrama de contexto representa a TourMate como un sistema de software y muestra su relación con los actores principales y los sistemas externos considerados en la solución.

![Context Diagram](../assets/images/context-level-diagram.png)

### 4.6.3. Software Architecture Container Level Diagrams

El diagrama de contenedores corresponde al segundo nivel del modelo C4 y representa las principales unidades de software que conforman la arquitectura de TourMate, sus responsabilidades, tecnologías y mecanismos de comunicación.

La arquitectura del backend sigue un enfoque de monolito modular basado en Domain-Driven Design (DDD), donde los Bounded Contexts delimitan las responsabilidades del negocio sin constituir microservicios independientes.

Los contenedores principales son:

- **Landing Page:** desarrollada con HTML, CSS y JavaScript, permite presentar la propuesta de valor de TourMate y orientar a los usuarios hacia la aplicación web.

- **Web Application:** desarrollada con Angular y TypeScript, proporciona las interfaces de usuario y consume los servicios del backend mediante peticiones HTTP y recursos JSON.

- **Backend API:** desarrollado con Java y Spring Boot, contiene la lógica de negocio organizada en los Bounded Contexts definidos para la solución.

- **Database:** PostgreSQL, encargado de almacenar la información persistente mediante JPA y JDBC.

El backend se organiza en los siguientes Bounded Contexts:

- Identity and Access Management.
- Tour Management.
- Tour Monitoring.
- Safety and Incident Management.
- Feedback and Tour Reviews.
- Subscriptions and Payment Management.

El módulo Profiles se presenta agrupado con Identity and Access Management para mantener la organización del reporte, aunque ambos se encuentran separados en el código fuente.

Asimismo, se representan los sistemas externos de IoT, OpenWeatherMap y Stripe como integraciones previstas, diferenciándolas de las relaciones verificadas en la implementación.

![Container Level Diagram](../assets/images/New-container-level-diagram.png)

### 4.6.4. Software Architecture Component Level Diagrams

Los diagramas de componentes corresponden al tercer nivel del modelo C4 y permiten visualizar la organización interna del Backend API de TourMate.

La arquitectura se estructura siguiendo los principios de Domain-Driven Design, separando las responsabilidades de presentación, aplicación, dominio e infraestructura dentro de los Bounded Contexts.

**Patrones arquitectónicos y de diseño**

- **Domain-Driven Design (DDD):** organiza la lógica de negocio mediante Bounded Contexts, modelos de dominio y reglas específicas.

- **Command Query Responsibility Segregation (CQRS):** separa las operaciones de escritura mediante Command Services y las operaciones de lectura mediante Query Services, utilizando una base de datos compartida.

- **Repository Pattern:** abstrae las operaciones de persistencia mediante contratos y repositorios implementados con Spring Data JPA.

- **Anti-Corruption Layer (ACL):** facilita la integración entre contextos y reduce el acoplamiento entre sus modelos de dominio.

- **Facade Pattern:** proporciona puntos de acceso para consultar información o funcionalidades de otros contextos.

- **Domain Events:** representan acontecimientos relevantes del negocio y permiten ejecutar acciones asociadas mediante manejadores de eventos.

#### Component Level Diagram - Backend API

El diagrama general presenta los seis Bounded Contexts del reporte, sus interfaces REST, servicios de aplicación y componentes de persistencia. También muestra la comunicación entre la aplicación web, el Backend API y PostgreSQL.

![Component Level Diagram](../assets/images/New-component-level-diagram.png)

#### Bounded Context: Identity and Access Management

Este contexto gestiona la identidad, autenticación, roles y acceso de los usuarios. El módulo Profiles complementa estas funcionalidades mediante la administración de los datos personales.

Se aplican Command Services y Query Services, repositorios de dominio, servicios de seguridad mediante BCrypt y JWT, y fachadas para la integración con otros contextos.

![IAM Components](../assets/images/components-iam.png)

#### Bounded Context: Tour Management

Este contexto administra la creación, consulta, actualización y eliminación de tours, así como la programación de las expediciones.

Utiliza CQRS para separar las operaciones de lectura y escritura, Repository Pattern para la persistencia y una fachada que permite exponer consultas a otros contextos.

![Tour Management Components](../assets/images/components-tour-management.png)

#### Bounded Context: Tour Monitoring

Este contexto gestiona la ejecución de las expediciones, el seguimiento de los participantes, los checkpoints y los estados de riesgo.

Aplica CQRS, repositorios y Domain Events para representar acontecimientos como el inicio y finalización de una expedición, el registro de checkpoints y las alertas SOS.

La integración con otros módulos se realiza mediante fachadas y, en determinados casos de la implementación actual, mediante accesos directos a repositorios que representan oportunidades de mejora del desacoplamiento.

![Tour Monitoring Components](../assets/images/components-tour-monitoring.png)

#### Bounded Context: Safety and Incident Management

Este contexto administra los incidentes, alertas de seguridad, información de ubicación y registros de telemetría.

La gestión de incidentes utiliza Command Services, Query Services, repositorios y adaptadores de persistencia. Asimismo, incorpora mecanismos de validación del usuario mediante IAM y componentes de integración.

Algunos controladores de alertas, ubicación y telemetría acceden directamente a repositorios JPA, por lo que la aplicación de CQRS es parcial dentro de este contexto.

![Safety and Incident Management Components](../assets/images/components-safety.png)

#### Bounded Context: Feedback and Tour Reviews

Este contexto gestiona las reseñas, comentarios y valoraciones realizadas por los turistas sobre los tours.

Aplica CQRS para separar el registro, actualización y eliminación de reseñas de las operaciones de consulta. También utiliza repositorios independientes para Review y Comment.

La integración con IAM permite identificar al usuario, mientras que el servicio de elegibilidad consulta información de Tour Monitoring para verificar que el turista haya asistido a una expedición finalizada antes de publicar una reseña.

![Feedback and Tour Reviews Components](../assets/images/components-feedback.png)

#### Bounded Context: Subscriptions and Payment Management

Este contexto administra los planes, suscripciones y pagos asociados a las agencias de turismo.

Utiliza Command Services y Query Services, repositorios de dominio y fachadas para la comunicación con otros contextos. Asimismo, emplea Domain Events, como PaymentCompletedEvent, para gestionar acciones relacionadas con los pagos completados y la actualización de las suscripciones.

La integración con Stripe forma parte del diseño previsto de la solución.

![Subscriptions and Payment Management Components](../assets/images/components-subscriptions.png)