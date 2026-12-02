### 5.2.1. Sprint 1

#### *5.2.1.1. Sprint Planning 1*

Para el desarrollo del primer sprint nos centramos en el desarrollo de la landing page de nuestra aplicación. Para ello designamos tareas específicas para cada sección, de modo que podamos repartirnos estas tareas entre los integrantes del grupo por sección de la landing, agilizando su desarrollo. Dentro de la landing se presenta quienes somos, funcionalidades, planes, manera de contactarnos y sobre la organización.

| **Sprint #** | 1                                                                                                                                                                                                                                        |
| --- |------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Sprint Planning Background** |                                                                                                                                                                                                                                          |
| **Date** | 2026-09-10                                                                                                                                                                                                                               |
| **Time** | 4:00 PM                                                                                                                                                                                                                                  |
| **Location** | Reunión virtual                                                                                                                                                                                                                          |
| **Prepared By** | Giancarlo Verastigue Martinez                                                                                                                                                                                                            |
| **Attendees** | Giancarlo Verastigue Martinez, Matias Carrillo Acho, Frank Anthony Huingo Tello, Manuel Alejandro Molina Vasquez, Tony Jhunior Quispe Palomino                                                                                                                                                                     |
| **Sprint n – 1 Review Summary** | N/A (Primer Sprint del proyecto. Se establecieron las bases de la arquitectura, infraestructura en la nube y repositorios).                                                                                                              |
| **Sprint n – 1 Retrospective Summary** | N/A (Primer Sprint. El equipo acordó usar GitFlow y Conventional Commits rigurosamente desde el primer día).                                                                                                                             |
| **Sprint Goal & User Stories** |                                                                                                                                                                                                                                          |
| **Sprint 1 Goal** | Our focus is on delivering a fast, static Landing Page (HTML/CSS/JS) with language support to attract clients and validate our value proposition. This will be confirmed when the Landing Page is deployed and fully navigable by users. |
| **Sprint 1 Velocity** | 10 Story Points (Velocidad estimada para el primer ciclo del equipo).                                                                                                                                                                    |
| **Sum of Story Points** | 10                                                                                                                                                                                                                                       |

#### *5.2.1.2. Aspect Leaders and Collaborators*

A continuación se detalla la matriz de liderazgo y colaboración (LACX) para brindar claridad en la comunicación del equipo durante el desarrollo de las tareas de este Sprint.

| Team Member (Last Name, First Name) | GitHub Username | Landing Page UI/UX | Landing Page Structure | Basic Funcs | Special Funcs |
|-------------------------------------|-----------------| --- | --- | --- | --- |
| Verastigue Martinez, Giancarlo      | @CaLoVM         | C | L | C | C |
| Carrillo Acho, Matias               | @lonybreux      | C | C | C | L |
| Huingo Tello, Frank Anthony         | @Franz2308      | C | C | L | C |
| Molina Vasquez, Manuel Alejandro    | @AleDusty       | C | C | L | C |
| Quispe Palomino, Tony Jhunior     | @GonzJunior18p  | L | C | C | C |

#### *5.2.1.3. Sprint Backlog 1*


El objetivo principal de este Sprint es desarrollar el sitio web estático (Landing Page) de TourMate, encargado de comunicar la propuesta de valor de la plataforma a los dos segmentos objetivo: turistas y agencias. Durante este Sprint se implementarán las secciones de contenido principal, navegación, beneficios diferenciados por segmento, funcionalidades del producto, testimonios, información del equipo y el formulario de contacto, además de los flujos de acceso al registro y el manejo de estados de error/no disponibilidad definidos en las User Stories asociadas a EP06.

**Trello link:** [https://trello.com/b/gCKcMjVR/tourmate-sprint-1)

![Sprint Backlog 1](../assets/images/s1-sprint-backlog.png)
## Sprint 1

| User Story Id | User Story Title | Work-Item / Task Id | Work-Item / Task Title | Description                                                                                    | Estimation (Hours) | Assigned To | Status |
| --- | --- |---------------------| --- |------------------------------------------------------------------------------------------------| --- | --- |--------|
| US-LP01 | Conocer la propuesta de valor | TS-LP01.1           | Setup base del proyecto Landing | Inicializar el repositorio con la estructura base HTML5/CSS para la Landing Page.              | 2 | @lonybreux | Done   |
| US-LP01 | Conocer la propuesta de valor | TS-LP01.2           | Implementar Hero Section | Desarrollar la sección principal con el propósito y beneficio central de TourMate.             | 4 | @lonybreux | Done  |
| US-LP02 | Navegar entre secciones | TS-LP02.1           | Implementar Navbar | Crear el componente de navegación con enlaces a cada sección de la Landing.                    | 2 | @Franz2308 | Done  |
| US-LP03 | Conocer beneficios para turistas | TS-LP03.1           | Diseñar sección de beneficios – Turista | Maquetar la sección con los beneficios orientados al segmento turista.                         | 3 | @GonzJunior18p | Done  |
| US-LP03 | Conocer beneficios para turistas | TS-LP03.2           | Contenido de seguridad y navegación offline | Redactar e integrar el contenido sobre funcionalidades de seguridad y modo offline.            | 2 | @lonybreux | Done  |
| US-LP03 | Conocer beneficios para turistas | TS-LP03.3           | CTA de registro – Turista | Implementar botón que redirige al proceso de registro del segmento turista.                    | 1 | @CaLoVM | Done  |
| US-LP04 | Conocer beneficios para agencias | TS-LP04.1           | Diseñar sección de beneficios – Agencia | Maquetar la sección con los beneficios orientados al segmento agencia.                         | 3 | @Franz2308 | Done  |
| US-LP04 | Conocer beneficios para agencias | TS-LP04.2           | Contenido de monitoreo, alertas y gestión | Redactar e integrar el contenido sobre funcionalidades de monitoreo y gestión de expediciones. | 2 | @Franz2308 | Done  |
| US-LP04 | Conocer beneficios para agencias | TS-LP04.3           | CTA de registro – Agencia | Implementar botón que redirige al proceso de registro del segmento agencia.                    | 1 | @AleDusty | Done  |
| US-LP05 | Conocer las funcionalidades principales | TS-LP05.1           | Sección de funcionalidades principales | Desarrollar grid/cards con las funcionalidades clave de TourMate.                              | 3 | @AleDusty | Done  |
| US-LP05 | Conocer las funcionalidades principales | TS-LP05.2           | Contenido de operatividad offline | Integrar contenido claro sobre la compatibilidad y uso sin conexión.                           | 2 | @GonzJunior18p | Done  |
| US-LP08 | Contactar al equipo de Tourmate | TS-LP08.1           | Formulario de contacto | Maquetar el formulario de contacto con los campos requeridos.                                  | 3 | @Franz2308 | Done  |
| US-LP08 | Contactar al equipo de Tourmate | TS-LP08.2           | Endpoint de envío de mensaje | Implementar el servicio que registra el mensaje y retorna confirmación de recepción.           | 4 | @GonzJunior18p | Done  |
| US-LP09 | Conocer al equipo de la startup | TS-LP09.1           | Sección "Sobre el equipo" | Maquetar la sección con la información de los miembros de Axiom.                               | 2 | @CaLoVM | Done  |

#### *5.2.1.4. Development Evidence for Sprint Review*

En la siguiente tabla se resumen los principales commits realizados en los repositorios de Axiom correspondientes al alcance del primer Sprint, aplicando Conventional Commits.


| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on |
|---|---|---|---|---|---|
| axiom/tourmate-landing | feature/plans-section | da1f6c1 | style: add smooth scrolling and enhance plans section layout and resp... | Añade desplazamiento suave (smooth scrolling) y mejora el diseño y la adaptabilidad de la sección de planes. | 2026-09-17 |
| axiom/tourmate-landing | feature/plans-section | d820385 | feat: add plans section with pricing options for tourists and agencies | Implementa la sección de planes con las opciones de precios para turistas y agencias. | 2026-09-17 |
| axiom/tourmate-landing | feature/team-development-section | b9d8364 | feat: add social media links for team members in the team section | Añade los enlaces a las redes sociales de los miembros en la sección del equipo. | 2026-09-16 |
| axiom/tourmate-landing | feature/team-development-section | 0cb46b6 | style: enhance team section layout and responsiveness | Mejora el diseño y la adaptabilidad de la sección del equipo para dispositivos móviles. | 2026-09-16 |
| axiom/tourmate-landing | feature/navigation | 9208502 | style: enhance navigation links with hover effects and transitions | Mejora los enlaces de navegación añadiendo efectos hover y transiciones visuales. | 2026-09-16 |
| axiom/tourmate-landing | refactor | e4f16c0 | refactor: rename sections for clarity and consistency in index.html | Refactoriza y renombra las secciones en el archivo index.html para mantener consistencia y claridad. | 2026-09-16 |
| axiom/tourmate-landing | main | 8b89273 | fix(i18n): move team-dev block out of nested plans object in en.json | Corrige la ubicación del bloque team-dev sacándolo del objeto anidado en el archivo de traducciones al inglés. | 2026-09-16 |
| axiom/tourmate-landing | main | c343560 | chore: delete docs file | Elimina el archivo de documentación innecesario del repositorio. | 2026-09-16 |
| axiom/tourmate-landing | feature/team-development-section | 83b3f1d | feat: add Matias Carrillo photo in team development section | Añade la fotografía de Matias Carrillo a la sección del equipo de desarrollo. | 2026-09-16 |
| axiom/tourmate-landing | feature/inicio-section | 16c1f03 | fix: resolve i18n error in hero section | Resuelve un error de internacionalización (i18n) en la sección hero. | 2026-09-16 |
| axiom/tourmate-landing | feature/team-development-section | c764aa8 | fix: delete team section styles and put it on global styles css | Elimina los estilos locales de la sección de equipo y los unifica en los estilos globales. | 2026-09-16 |
| axiom/tourmate-landing | develop | 898542c | Merge branch 'feature/team-development-section' into develop | Integra los cambios de la rama de la sección de equipo de desarrollo en la rama develop. | 2026-09-16 |
| axiom/tourmate-landing | feature/agencias-viajeros-section | aaa60ed | fix: delete test button in viajeros-turistas section | Elimina un botón de prueba que había quedado en la sección de viajeros/turistas. | 2026-09-16 |
| axiom/tourmate-landing | develop | 99e6cd7 | Merge branch 'feature/inicio-section' into develop | Integra los cambios de la rama de la sección de inicio en la rama develop. | 2026-09-16 |
| axiom/tourmate-landing | feature/agencias-viajeros-section | 2d01fd1 | fix: add agencias-viajeros section styles to global styles | Mueve y añade los estilos de la sección de agencias y viajeros a los estilos globales. | 2026-09-16 |
| axiom/tourmate-landing | develop | 651f25e | Merge branch 'feature/agencias-viajeros-section' into develop | Integra los cambios de la rama de la sección de agencias y viajeros en la rama develop. | 2026-09-16 |
| axiom/tourmate-landing | feature/inicio-section | 9da572d | Merge branch 'develop' into feature/inicio-section | Actualiza la rama de la sección de inicio con los últimos cambios de develop. | 2026-09-16 |
| axiom/tourmate-landing | feature/vision-section | 79a74f9 | feat: add i18n to vision section | Implementa el soporte de múltiples idiomas (i18n) para la sección de visión. | 2026-09-16 |
| axiom/tourmate-landing | feature/team-development-section | 7a20af0 | feat: add team development section with responsive design | Implementa la sección del equipo de desarrollo asegurando que su diseño sea responsivo. | 2026-09-15 |
| axiom/tourmate-landing | feature/agencias-viajeros-section | f5d0426 | feat(landing): add agencias and viajeros sections with language support and structure | Añade la estructura y soporte de idiomas para las secciones de agencias y viajeros en la landing. | 2026-09-15 |
| axiom/tourmate-landing | main | 0ede294 | feat(i18n): implement core i18n engine with language toggle and DOM translation support | Implementa el motor central de internacionalización, incluyendo el cambio de idioma y soporte de traducción en el DOM. | 2026-09-15 |
| axiom/tourmate-landing | feature/agencias-viajeros-section | b12acba | feat(i18n): add Spanish translations for agencias and viajeros sections | Añade las traducciones al español para los textos de las secciones de agencias y viajeros. | 2026-09-15 |
| axiom/tourmate-landing | feature/agencias-viajeros-section | 314f9f5 | feat(i18n): add English translations for agencias and viajeros sections | Añade las traducciones al inglés para los textos de las secciones de agencias y viajeros. | 2026-09-15 |
| axiom/tourmate-landing | feature/agencias-viajeros-section | 54d6f63 | feat(styles): add agencia-viajeros section styles | Implementa los estilos visuales principales para la sección de agencias y viajeros. | 2026-09-15 |
| axiom/tourmate-landing | feature/agencias-viajeros-section | d727252 | feat(assets): add viajeros-mockup.png | Agrega la imagen de mockup correspondiente a la sección de viajeros a los recursos del proyecto. | 2026-09-15 |
| axiom/tourmate-landing | feature/inicio-section | c983833 | feat(landing): add hero-expedition.png | Agrega la imagen hero-expedition a los recursos del proyecto para la sección de inicio. | 2026-09-15 |
| axiom/tourmate-landing | main | eea0313 | add | Añade archivos o cambios generales al repositorio. | 2026-09-15 |
| axiom/tourmate-landing | main | 1da7469 | added the logo | Añade el archivo del logo oficial al proyecto. | 2026-09-15 |
| axiom/tourmate-landing | feature/inicio-section | 672a92f | feat: add hero section and navigation to feature/inicio-section | Implementa la sección hero y la barra de navegación dentro de la rama de inicio. | 2026-09-15 |
| axiom/tourmate-landing | feature/contact-footer | ab8aed9 | feat: add contact and footer sections with responsive design | Implementa las secciones de contacto y el footer garantizando un diseño adaptable a diferentes dispositivos. | 2026-09-14 |
| axiom/tourmate-landing | feature/vision-section | a300ccd | feat: add vision section styles | Implementa y aplica los estilos visuales para la sección de visión. | 2026-09-14 |
| axiom/tourmate-landing | feature/vision-section | 2e2e0c2 | Merge branch 'develop' into feature/vision-section | Actualiza la rama de la sección de visión con los cambios más recientes de la rama develop. | 2026-09-14 |
| axiom/tourmate-landing | feature/vision-section | 65c74bd | feat: add vision section structure | Construye el marcado HTML y la estructura principal para la sección de visión. | 2026-09-14 |
| axiom/tourmate-landing | main | 01f9539 | chore: add project directories | Crea y organiza los directorios y carpetas base del proyecto. | 2026-09-14 |
| axiom/tourmate-landing | main | 1ad6c2b | add initial structure | Implementa la estructura base y los archivos iniciales del código. | 2026-09-14 |
| axiom/tourmate-landing | main | 1607422 | Initial commit | Realiza el commit inicial configurando la base del repositorio. | 2026-09-01 |

#### *5.2.1.5. Execution Evidence for Sprint Review*

Durante este Sprint, el equipo logró implementar la versión inicial del Landing Page funcional, rápido y estático, incluido el sistema de idiomas.

*Figura  (Landing Page)*
![Landing Page](../assets/images/landing-page-full.png)

**Landing Page Demonstration Video:** [https://upcedupe-my.sharepoint.com/:v:/g/personal/u202419483_upc_edu_pe/IQDPy8lARpAQRp4FrzFWEwqxAe1KOWcMdKkZwhyLW45DKmo?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=jmEFH0](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202419483_upc_edu_pe/IQDPy8lARpAQRp4FrzFWEwqxAe1KOWcMdKkZwhyLW45DKmo?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=jmEFH0)

#### *5.2.1.6. Services Documentation Evidence for Sprint Review*

Durante el Sprint 1 el esfuerzo de desarrollo se enfocó exclusivamente en la creación del sitio web estático promocional (Landing Page), por lo que aún no se han implementado APIs RESTful ni Endpoints backend que requieran ser documentados a través de Swagger/OpenAPI. Esta documentación se estructurará a partir del Sprint 2.

#### *5.2.1.7. Software Deployment Evidence for Sprint Review*

#### Despliegue de la Landing Page
El despliegue de la Landing Page de TourMate se realizó utilizando GitHub Pages, aprovechando sus capacidades para publicar sitios web estáticos directamente desde un repositorio. Este enfoque permitió una implementación sencilla, automatizada y accesible sin necesidad de servicios externos adicionales.

#### Infraestructura de Despliegue

- **Repositorio de código fuente:** GitHub
- **Plataforma de despliegue:** GitHub Pages
- **Tipo de aplicación:** Landing Page estática (HTML, CSS, JavaScript)
- **Acceso:** URL pública generada por GitHub

#### Proceso de Despliegue

1. **Creación del repositorio**
    - Se creó un repositorio en GitHub que contiene todos los archivos de la Landing Page (HTML, CSS, imágenes y scripts).
    - Se organizó el proyecto asegurando que el archivo principal sea `index.html`, requerido por GitHub Pages.

   ![Deployment](../assets/images/Deployment-Create-Repository.png)

2. **Subida del código**
    - Se realizó el `push` del proyecto a la rama principal (`main`) del repositorio.
    - Se verificó que todos los recursos estén correctamente enlazados (rutas relativas).

   ![Deployment](../assets/images/Deployment-Push.png)

3. **Configuración de GitHub Pages**
    - En la sección *Settings* del repositorio, se habilitó **GitHub Pages**.
    - Se seleccionó la rama `main` como fuente de despliegue.
    - Se definió la carpeta raíz (`/root`) como directorio de publicación.

   ![Deployment](../assets/images/Deployment-GHPages.png)

4. **Publicación automática**
    - GitHub Pages procesó automáticamente el contenido del repositorio.
    - En pocos minutos, generó una URL pública donde la Landing Page quedó disponible.

   ![Deployment](../assets/images/Deployment-URL.png)

5. **Actualizaciones**
    - Cada vez que se realiza un nuevo `push` a la rama `main`, GitHub Pages actualiza automáticamente la página.
    - Esto permite mantener la Landing Page sincronizada con los cambios del repositorio sin intervención manual adicional.

#### Resultado
La Landing Page de TourMate fue desplegada exitosamente mediante GitHub Pages, permitiendo su acceso público a través de una URL estable. Esto facilita la presentación del producto a usuarios potenciales y valida la propuesta de valor del sistema de manera rápida y efectiva.

URL: [https://axiom-daos.github.io/tourmate-landing/](https://axiom-daos.github.io/tourmate-landing/)

#### *5.2.1.8. Team Collaboration Insights during Sprint*

Todos los miembros del equipo han participado activamente en la implementación de los productos del Sprint 1, lo cual se evidencia mediante los reportes de actividad y contribución del repositorio de GitHub de la organización Axiom.

**Insights**
![Team Insights Sprint 1](../assets/images/insights-landing.png)

**Contributors**
![Team Insights Sprint 1](../assets/images/contribuciones-landing.png)

**Network graph**
![Team Insights Sprint 1](../assets/images/gitflow-sprint1.png)



### 5.2.2. Sprint 2

#### *5.2.2.1. Sprint Planning 2*
Para el desarrollo del segundo sprint, nos centraremos en la implementación del frontend de nuestra aplicación web. Hemos diseñado tareas específicas basadas en las historias de usuario orientadas a la gestión de tours, el monitoreo en tiempo real, el soporte de rutas offline y la configuración de perfiles. Al subdividir cada historia de usuario en múltiples tareas técnicas, podemos distribuir la carga de trabajo de manera eficiente entre los desarrolladores del equipo, asegurando la construcción de una interfaz interactiva, escalable y lista para integrarse con nuestra API.

| **Sprint #** | 2 |
| --- |------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Sprint Planning Background** | |
| **Date** | 2026-09-28 |
| **Time** | 4:00 PM |
| **Location** | Reunión virtual |
| **Prepared By** | Giancarlo Verastigue Martinez |
| **Attendees** | Giancarlo Verastigue Martinez, Matias Carrillo Acho, Frank Anthony Huingo Tello, Manuel Alejandro Molina Vasquez, Tony Jhunior Quispe Palomino |
| **Sprint n – 1 Review Summary** | La Landing Page fue completada y desplegada exitosamente. Se lograron los objetivos de comunicar la propuesta de valor y habilitar las rutas de redirección hacia el registro para turistas y agencias. |
| **Sprint n – 1 Retrospective Summary** | El equipo mantuvo una buena comunicación y uso de GitFlow. Se acordó mejorar la granularidad de las estimaciones dividiendo obligatoriamente cada Historia de Usuario en al menos dos tareas (Tasks) para un seguimiento más preciso. |
| **Sprint Goal & User Stories** | |
| **Sprint 2 Goal** | Our focus is on delivering the core frontend application for TourMate, including tour management, interactive live maps, offline capabilities, and user profiles. This will be confirmed when all UI components are built and functional mockups are ready. |
| **Sprint 2 Velocity** | 133 Story Points (Velocidad estimada sumando la carga completa de las vistas e integraciones Frontend proyectadas para este ciclo). |
| **Sum of Story Points** | 133 |

#### *5.2.2.2. Aspect Leaders and Collaborators*

A continuación se detalla la matriz de liderazgo y colaboración (LACX) para brindar claridad en la comunicación del equipo durante el desarrollo de las tareas de este Sprint.

Para este segundo sprint, los aspectos se han definido en base a los módulos principales del Frontend: Gestión de Tours (Tour Management), Mapas y Monitoreo (Maps & Tracking), Capacidades Offline (Offline & Sync), y Perfiles y Alertas (Profile & Alerts).

| Team Member (Last Name, First Name) | GitHub Username | Tour Management Views | Maps & Tracking UI | Offline & Sync Modules | Profile & Alerts Settings |
|-------------------------------------|-----------------| --- | --- | --- | --- |
| Verastigue Martinez, Giancarlo      | @CaLoVM         | C | C | C | L |
| Carrillo Acho, Matias               | @lonybreux      | C | L | C | C |
| Huingo Tello, Frank Anthony         | @Franz2308      | L | C | C | C |
| Molina Vasquez, Manuel Alejandro    | @AleDusty       | L | C | C | C |
| Quispe Palomino, Tony Jhunior       | @GonzJunior18p  | C | C | L | C |

#### *5.2.2.3. Sprint Backlog 2*

El objetivo principal de este segundo Sprint es desarrollar e implementar la primera versión completamente funcional de la aplicación web (*Frontend Web Application*) de TourMate utilizando Angular y Angular Material, orientada a los dos segmentos principales de usuarios: turistas y agencias operadoras. A lo largo de este ciclo, el equipo se enfoca en materializar las interfaces de usuario interactivas para la gestión integral de paquetes turísticos (creación, edición, visualización detallada y eliminación estructurada de tours correspondientes a la épica EP02), el catálogo dinámico con filtrado de expediciones, la visualización de rutas geográficas mediante componentes de mapas y el diseño base de los tableros de control (*dashboards*) para el turista y la agencia. Todas las User Stories asignadas a este Sprint han sido descompuestas en tareas de ingeniería frontend (*Engineering Tasks* identificadas como `TS-Fxx.x`), abarcando maquetación de vistas, lógica de componentes reactivos, validación en tiempo real de formularios y consumo de servicios simulados (mocking de API).

**Trello link:** [https://trello.com/b/5MJg6UUc](https://trello.com/b/5MJg6UUc)

![Sprint Backlog 2](../assets/images/s2-sprint-backlog.png)


| User Story Id | User Story Title | Work-Item / Task Id | Work-Item / Task Title | Description | Estimation (Hours) | Assigned To | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| US09 | Crear tour | TS-F09.1 | Maquetar formulario de creación | Desarrollar la interfaz (UI) del formulario con campos estructurados para crear un tour. | 4 | @lonybreux | To Do |
| US09 | Crear tour | TS-F09.2 | Integración y validaciones (Crear Tour) | Implementar validaciones en el cliente y enviar el payload al endpoint correspondiente. | 3 | @CaLoVM | To Do |
| US10 | Editar tour | TS-F10.1 | Interfaz de edición de tour | Reutilizar el componente de formulario y adaptarlo para pre-poblar los datos del tour existente. | 2 | @AleDusty | To Do |
| US10 | Editar tour | TS-F10.2 | Lógica de actualización (Editar Tour) | Capturar los cambios del formulario y enviarlos a la API para confirmar la actualización. | 2 | @Franz2308 | To Do |
| US11 | Eliminar tour | TS-F11.1 | Modal de confirmación de eliminación | Diseñar e implementar el cuadro de diálogo para evitar eliminaciones accidentales. | 1 | @GonzJunior18p | To Do |
| US11 | Eliminar tour | TS-F11.2 | Integración de eliminación | Conectar la acción del modal con el endpoint DELETE y actualizar el listado de la UI localmente. | 2 | @lonybreux | To Do |
| US12 | Duplicar tour | TS-F12.1 | Acción de duplicar en listado | Agregar la opción visual de duplicado en el menú de acciones de la tarjeta/tabla de tour. | 1 | @CaLoVM | To Do |
| US12 | Duplicar tour | TS-F12.2 | Lógica de duplicación | Consumir el endpoint de clonación y redirigir al usuario al nuevo tour en estado borrador. | 3 | @AleDusty | To Do |
| US13 | Asignar turistas a un tour | TS-F13.1 | Buscador y selector de turistas | Construir el componente UI que permite buscar turistas registrados y seleccionarlos. | 3 | @Franz2308 | To Do |
| US13 | Asignar turistas a un tour | TS-F13.2 | Envío de asignación a API | Vincular la lista seleccionada con la API de gestión para actualizar los participantes del tour. | 2 | @GonzJunior18p | To Do |
| US14 | Desasignar turista de un tour | TS-F14.1 | Botón de remoción en tabla de participantes | Añadir la opción gráfica para quitar a un turista de la lista del tour activo. | 1 | @lonybreux | To Do |
| US14 | Desasignar turista de un tour | TS-F14.2 | Lógica de desasignación | Enviar la solicitud de remoción a la API y refrescar la tabla de la interfaz. | 2 | @CaLoVM | To Do |
| US15 | Confirmar asistencia | TS-F15.1 | Vista de tours asignados al turista | Diseñar la pantalla donde el turista visualiza sus invitaciones pendientes con botones de acción. | 3 | @AleDusty | To Do |
| US15 | Confirmar asistencia | TS-F15.2 | Integración de confirmación/cancelación | Conectar las acciones de aceptar/rechazar con los estados en el backend. | 2 | @Franz2308 | To Do |
| US16 | Buscar y filtrar tours | TS-F16.1 | Barra de búsqueda y panel de filtros | Desarrollar los inputs reactivos (texto, selects, checkboxes) para la búsqueda de tours. | 4 | @GonzJunior18p | To Do |
| US16 | Buscar y filtrar tours | TS-F16.2 | Lógica de filtrado en cliente | Manejar el estado del filtro e integrar la llamada a la API con query params. | 4 | @lonybreux | To Do |
| US17 | Consultar detalle del tour | TS-F17.1 | Maquetación de página de detalles | Diseñar la estructura visual completa (ruta, checkpoints, descripción) del tour. | 3 | @CaLoVM | To Do |
| US17 | Consultar detalle del tour | TS-F17.2 | Carga dinámica de información | Consumir los datos del tour específico desde la API y renderizarlos en la vista de detalle. | 2 | @AleDusty | To Do |
| US18 | Consultar tours de la agencia | TS-F18.1 | Grid/Tabla de dashboard de agencia | Crear la vista estructurada para listar todos los tours propios con soporte de paginación UI. | 3 | @Franz2308 | To Do |
| US18 | Consultar tours de la agencia | TS-F18.2 | Integración del catálogo | Conectar el grid con el listado de la API y manejar estados de carga y error. | 3 | @GonzJunior18p | To Do |
| US19 | Iniciar expedición | TS-F19.1 | Vista previa a la expedición | Implementar la pantalla con los detalles y el botón principal "Iniciar Expedición". | 2 | @lonybreux | To Do |
| US19 | Iniciar expedición | TS-F19.2 | Controlador de inicio | Consumir el endpoint de inicio y redirigir automáticamente a la interfaz del mapa en vivo. | 2 | @CaLoVM | To Do |
| US20 | Visualizar ruta del tour | TS-F20.1 | Integración de motor de mapas | Añadir librería de mapas (ej. Leaflet/Mapbox) y configurar vista base en la interfaz. | 4 | @AleDusty | To Do |
| US20 | Visualizar ruta del tour | TS-F20.2 | Renderizado de ruta (Polylines) | Dibujar los trazados del tour sobre el mapa utilizando las coordenadas obtenidas del backend. | 3 | @Franz2308 | To Do |
| US21 | Descargar ruta offline | TS-F21.1 | Gestor de caché local | Configurar IndexedDB o Cache API para almacenar la información de rutas y mapas base. | 5 | @GonzJunior18p | To Do |
| US21 | Descargar ruta offline | TS-F21.2 | Interfaz de gestión de descargas | Crear un panel donde el turista pueda descargar, ver y borrar sus rutas offline. | 4 | @lonybreux | To Do |
| US22 | Visualizar checkpoints del recorrido | TS-F22.1 | Marcadores en mapa interactivo | Desarrollar componentes visuales para colocar los checkpoints sobre la interfaz de mapa. | 3 | @CaLoVM | To Do |
| US22 | Visualizar checkpoints del recorrido | TS-F22.2 | Estilizado dinámico de estado | Cambiar el color/icono del checkpoint en tiempo real según pase de pendiente a completado. | 2 | @AleDusty | To Do |
| US23 | Visualizar progreso del recorrido | TS-F23.1 | Componente de barra de progreso | Diseñar un indicador circular o lineal (progress bar) fijo en la interfaz de expedición. | 2 | @Franz2308 | To Do |
| US23 | Visualizar progreso del recorrido | TS-F23.2 | Cálculo reactivo de avance | Actualizar dinámicamente la barra de progreso a medida que el estado global de checkpoints avanza. | 2 | @GonzJunior18p | To Do |
| US24 | Registrar checkpoint manual | TS-F24.1 | Botón de check-in de guía | Añadir la acción de validación manual accesible desde la tarjeta de detalle de cada checkpoint. | 2 | @lonybreux | To Do |
| US24 | Registrar checkpoint manual | TS-F24.2 | Integración del registro manual | Ejecutar llamada a API y actualizar el estado visual para todo el grupo localmente. | 2 | @CaLoVM | To Do |
| US25 | Registrar experiencia del recorrido | TS-F25.1 | Formulario de notas flotante | Crear un modal de acceso rápido que permita ingresar texto/notas durante la expedición activa. | 2 | @AleDusty | To Do |
| US25 | Registrar experiencia del recorrido | TS-F25.2 | Envío e historial de experiencias | Conectar el formulario al backend y crear una lista UI para que el usuario visualice sus notas. | 2 | @Franz2308 | To Do |
| US26 | Consultar clima del recorrido | TS-F26.1 | Widget visual de clima | Maquetar el componente que mostrará iconos climáticos, temperaturas y advertencias. | 3 | @GonzJunior18p | To Do |
| US26 | Consultar clima del recorrido | TS-F26.2 | Integración de servicio climático | Consumir la API de clima y adaptar los datos para renderizarlos en el widget. | 3 | @lonybreux | To Do |
| US27 | Sincronización asincrónica de datos offline | TS-F27.1 | Listener de estado de red | Implementar lógica para detectar eventos 'online'/'offline' y mostrar alertas al usuario en UI. | 3 | @CaLoVM | To Do |
| US27 | Sincronización asincrónica de datos offline | TS-F27.2 | Cola de peticiones en background | Implementar sistema para encolar acciones localmente y procesarlas al recuperar la conexión. | 6 | @AleDusty | To Do |
| US28 | Finalizar expedición | TS-F28.1 | Componente de finalización | Diseñar botón de "Cerrar Expedición" con modal de doble confirmación para el guía. | 2 | @Franz2308 | To Do |
| US28 | Finalizar expedición | TS-F28.2 | Cierre y redirección | Llamar al endpoint de finalización y transicionar la vista a la pantalla de resumen del tour. | 2 | @GonzJunior18p | To Do |
| US29 | Monitorear ubicación de turistas | TS-F29.1 | Captura de geolocalización | Utilizar Geolocation API en el cliente para emitir coordenadas constantemente a la app. | 4 | @lonybreux | To Do |
| US29 | Monitorear ubicación de turistas | TS-F29.2 | Vista de rastreo en agencia | Mostrar avatares o marcadores de los turistas sobre el mapa del panel de administración en vivo. | 5 | @CaLoVM | To Do |
| US30 | Consultar estado general del grupo | TS-F30.1 | Dashboard de métricas del grupo | Crear un grid con tarjetas de estado simplificadas por cada turista asignado a la expedición. | 4 | @AleDusty | To Do |
| US30 | Consultar estado general del grupo | TS-F30.2 | Lógica de refresco (Polling/Sockets) | Implementar actualizaciones periódicas en el cliente para refrescar los datos del panel en vivo. | 4 | @Franz2308 | To Do |
| US31 | Recibir alertas por anomalías | TS-F31.1 | Componente visual de alerta crítica | Diseñar notificaciones intrusivas (banners rojos/modales) para advertir riesgos de seguridad. | 2 | @GonzJunior18p | To Do |
| US31 | Recibir alertas por anomalías | TS-F31.2 | Procesamiento de eventos anómalos | Escuchar los eventos de alerta generados por la telemetría y disparar el componente de alerta UI. | 4 | @lonybreux | To Do |
| US32 | Consultar estado de salud básico | TS-F32.1 | Tarjetas de biométricos en UI | Maquetar indicadores de frecuencia cardíaca/oxígeno dentro de la lista de turistas del guía. | 2 | @CaLoVM | To Do |
| US32 | Consultar estado de salud básico | TS-F32.2 | Binding de datos de salud | Enlazar el flujo de datos para actualizar los iconos y valores de salud dinámicamente. | 2 | @AleDusty | To Do |
| US33 | Reportar incidente | TS-F33.1 | UI de botón de pánico / SOS | Implementar un formulario de acceso súper rápido desde la vista de turista para emergencias. | 2 | @Franz2308 | To Do |
| US33 | Reportar incidente | TS-F33.2 | Envío de incidente y cache offline | Enviar el payload a la API, manejando fallos de red con almacenamiento temporal seguro. | 3 | @GonzJunior18p | To Do |
| US34 | Reportar incidente desde el rol guía | TS-F34.1 | Panel de gestión de incidentes | Construir la tabla visual para que el guía visualice, edite y cierre reportes en el terreno. | 2 | @lonybreux | To Do |
| US34 | Reportar incidente desde el rol guía | TS-F34.2 | Integración del workflow del incidente | Conectar las acciones (abrir, actualizar notas, marcar como resuelto) a la API REST. | 2 | @CaLoVM | To Do |
| US35 | Recibir datos biométricos del wearable | TS-F35.1 | Integración con Web Bluetooth API | Implementar la clase/servicio en el frontend capaz de descubrir y parear el wearable. | 5 | @AleDusty | To Do |
| US35 | Recibir datos biométricos del wearable | TS-F35.2 | Transmisión de telemetría | Capturar el flujo de datos (stream) del dispositivo, formatear JSON y enviarlo al backend. | 5 | @Franz2308 | To Do |
| US36 | Consultar estado del wearable | TS-F36.1 | Icono de batería y conectividad | Maquetar indicadores en la barra superior (navbar/status bar) para el hardware emparejado. | 2 | @GonzJunior18p | To Do |
| US36 | Consultar estado del wearable | TS-F36.2 | Lógica de refresco de hardware | Interpretar la data básica del reloj/pulsera para pintar dinámicamente su porcentaje y status. | 2 | @lonybreux | To Do |
| US37 | Exportar reportes de expedición | TS-F37.1 | Controles de exportación | Colocar menú con opciones (Descargar PDF, Exportar CSV) en expediciones finalizadas. | 2 | @CaLoVM | To Do |
| US37 | Exportar reportes de expedición | TS-F37.2 | Manejo de descarga de archivos Blob | Consumir el endpoint de exportación, convertir la respuesta y forzar la descarga en el navegador. | 3 | @AleDusty | To Do |
| US38 | Gestionar perfil personal | TS-F38.1 | Maquetación del formulario de perfil | Diseñar la página principal de configuración personal con validación de inputs gráficos. | 2 | @Franz2308 | To Do |
| US38 | Gestionar perfil personal | TS-F38.2 | Integración de actualización | Recuperar datos para precargar y enviar el payload del formulario a la API del usuario. | 2 | @GonzJunior18p | To Do |
| US39 | Actualizar foto de perfil | TS-F39.1 | Componente uploader con previsualización | Desarrollar un drag & drop/file input que renderice localmente la foto seleccionada. | 2 | @lonybreux | To Do |
| US39 | Actualizar foto de perfil | TS-F39.2 | Lógica de subida multipart | Manejar y procesar el envío del archivo como FormData hacia los servidores. | 1 | @CaLoVM | To Do |
| US40 | Configurar preferencias de notificaciones | TS-F40.1 | Vista de 'Switches' (Toggles) | Diseñar los selectores booleanos (on/off) para las distintas categorías de alertas de la cuenta. | 2 | @AleDusty | To Do |
| US40 | Configurar preferencias de notificaciones | TS-F40.2 | Sincronización de preferencias | Conectar los cambios de UI inmediatamente con el backend del usuario para guardado automático. | 2 | @Franz2308 | To Do |
| US41 | Recibir notificaciones de seguridad | TS-F41.1 | Layout de notificaciones críticas | Crear plantillas diferenciadas (colores llamativos, iconos de alerta) en el gestor de notificaciones UI. | 3 | @GonzJunior18p | To Do |
| US41 | Recibir notificaciones de seguridad | TS-F41.2 | Interceptor de sockets/alertas | Suscribir el cliente a los eventos críticos para desplegar el modal sin importar en qué vista esté. | 3 | @lonybreux | To Do |
| US42 | Recibir notificaciones de tour | TS-F42.1 | Dropdown de campana (Notificaciones) | Añadir la "campanita" y su respectiva lista desplegable rápida en la navegación del usuario. | 2 | @CaLoVM | To Do |
| US42 | Recibir notificaciones de tour | TS-F42.2 | Acciones 'Marcar leída' / Polling | Implementar la funcionalidad para descontar el contador rojo y leer desde la API. | 2 | @AleDusty | To Do |
| US43 | Consultar historial de notificaciones | TS-F43.1 | Página dedicada al historial | Maquetar una sección de lista extendida con filtros y ordenación por fecha. | 2 | @Franz2308 | To Do |
| US43 | Consultar historial de notificaciones | TS-F43.2 | Integración de listado completo | Consumir la API de notificaciones implementando infinite scroll o paginación estándar. | 2 | @GonzJunior18p | To Do |

#### *5.2.2.4. Development Evidence for Sprint Review*

En la siguiente tabla evidencia los commits realizados en los repositorios de Axiom correspondientes al alcance del Sprint 2, aplicando Conventional Commits.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on |
|---|---|---|---|---|---|
| axiom/tourmate-frontend | develop | a37c3c3[cite: 9] | Merge branch 'feature/fix' into develop # Please enter a commit message[cite: 9] | Integra la rama de correcciones hacia la rama de desarrollo (develop). | 2026-10-06[cite: 9] |
| axiom/tourmate-frontend | feature/api-endpoints | 560d09c[cite: 9] | feat(api-endpoints): update API base URLs for active tours, agencies, checkpoints, incidents, participants, payments, plans, subscriptions, tour guides, tour schedules, and users[cite: 9] | Actualiza las URLs base de la API para todos los módulos de gestión principales. | 2026-10-06[cite: 9] |
| axiom/tourmate-frontend | main | 7be53fc[cite: 9] | Merge pull request #2 from axiom-daos/feedback-and-tour-reviews2[cite: 9] | Integra el pull request #2 asociado al módulo de reseñas y feedback. | 2026-10-06[cite: 9] |
| axiom/tourmate-frontend | fix/reviews | 82d824f[cite: 9] | fix(reviews): fix store delete and create id synchronization issues[cite: 9] | Corrige problemas de sincronización de IDs al crear y eliminar elementos en el store de reseñas. | 2026-10-06[cite: 9] |
| axiom/tourmate-frontend | feature/accessibility | cf3a3f3[cite: 9] | feat(accessibility): improve accessibility features across various components[cite: 9] | Mejora las características de accesibilidad en múltiples componentes de la aplicación. | 2026-10-06[cite: 9] |
| axiom/tourmate-frontend | feature/review-list | 87aa8ee[cite: 9] | feat(review-list): enhance review list with improved UI, translations, and dynamic user/tour information[cite: 9] | Mejora la lista de reseñas agregando una interfaz optimizada, traducciones e información dinámica. | 2026-10-06[cite: 9] |
| axiom/tourmate-frontend | feature/active-tour-list | 7eef9ac[cite: 9] | feat(active-tour-list): enhance active tour list with responsive card layout and sorting functionality[cite: 9] | Mejora la lista de tours activos implementando diseño responsivo de tarjetas y ordenamiento. | 2026-10-05[cite: 9] |
| axiom/tourmate-frontend | feature/active-tour | 88f10a2[cite: 9] | feat(active-tour): enhance active tour form with improved validation and UI elements[cite: 9] | Mejora el formulario de tour activo incluyendo validaciones avanzadas y elementos de interfaz. | 2026-10-05[cite: 9] |
| axiom/tourmate-frontend | feature/styles | 67fad92[cite: 9] | feat(styles): add feedback and reviews link in sidebar[cite: 9] | Añade enlaces visuales en la barra lateral para la sección de feedback y reseñas. | 2026-10-05[cite: 9] |
| axiom/tourmate-frontend | fix/incident-form | a963a19[cite: 9] | fix(incident-form): dix duplicate import TranslatePipe[cite: 9] | Corrige la importación duplicada de TranslatePipe en el formulario de incidentes. | 2026-10-05[cite: 9] |
| axiom/tourmate-frontend | develop | 618dc53[cite: 9] | Merge branch 'feature/desing' into develop[cite: 9] | Integra la rama con actualizaciones de diseño general hacia la rama develop. | 2026-10-05[cite: 9] |
| axiom/tourmate-frontend | main | 8f28c87[cite: 10] | Merge pull request #1 from axiom-daos/feedback-and-tour-reviews2[cite: 10] | Integra el pull request #1 relacionado al sistema de retroalimentación de tours. | 2026-10-05[cite: 10] |
| axiom/tourmate-frontend | feature/reviews | 7a1f832[cite: 10] | feat(reviews): implement complete CRUD, i18n support, and UI design parity[cite: 10] | Implementa operaciones CRUD completas, soporte de idiomas y paridad de diseño para reseñas. | 2026-10-05[cite: 10] |
| axiom/tourmate-frontend | feature/tour-schedule | b1b9300[cite: 10] | (tour-schedule-list): change font weight to max capacity cell[cite: 10] | Modifica el peso de la fuente en la celda de capacidad máxima de la lista de horarios. | 2026-10-05[cite: 10] |
| axiom/tourmate-frontend | feature/tour-list | 877e82e[cite: 10] | feat: add tour-list cards grid[cite: 10] | Añade una estructura de cuadrícula de tarjetas (grid) para la vista de listado de tours. | 2026-10-05[cite: 10] |
| axiom/tourmate-frontend | feature/feedback | 9f4b701[cite: 10] | Merge remote-tracking branch 'origin/develop' into feedback-and-tour-reviews2[cite: 10] | Sincroniza la rama de reseñas con los últimos cambios remotos de develop. | 2026-10-05[cite: 10] |
| axiom/tourmate-frontend | feature/incident-list | 5a27732[cite: 10] | feat(incident-list): add translation support for incident list component[cite: 10] | Implementa soporte de traducciones para el componente de lista de incidentes. | 2026-10-05[cite: 10] |
| axiom/tourmate-frontend | feature/incident-form | 443edeb[cite: 10] | feat(incident-form): implement translation for incident form labels and placeholders[cite: 10] | Aplica traducciones en las etiquetas y textos temporales del formulario de incidentes. | 2026-10-05[cite: 10] |
| axiom/tourmate-frontend | feature/incident | 73294db[cite: 10] | feat(incident): add English and Spanish translations for incident management[cite: 10] | Agrega soporte en inglés y español para el gestor de incidentes. | 2026-10-05[cite: 10] |
| axiom/tourmate-frontend | feature/active-tour | b02edb6[cite: 10] | feat(active-tour): redesign active tour list with enhanced UI and new columns for tour title and guide name[cite: 10] | Rediseña la lista de tours activos agregando columnas de título y nombre del guía. | 2026-10-05[cite: 10] |
| axiom/tourmate-frontend | feature/active-tour | 19f91be[cite: 10] | feat(active-tour): enhance active tour list with tour title and guide name columns[cite: 10] | Optimiza las columnas de nombre de guía y título en el registro de tours. | 2026-10-05[cite: 10] |
| axiom/tourmate-frontend | feature/active-tour | 89ae3dc[cite: 10] | feat(active-tour): integrate TourGuide entity and update active tour management[cite: 10] | Integra la entidad de guía de turismo dentro de la gestión de tours activos. | 2026-10-05[cite: 10] |
| axiom/tourmate-frontend | feature/live-monitoring | 87f06bd[cite: 10] | feat(live-monitoring): add navigation to live monitoring and update translations[cite: 10] | Añade navegación y actualizaciones de texto al sistema de monitoreo en tiempo real. | 2026-10-05[cite: 10] |
| axiom/tourmate-frontend | feature/reviews | c6bfde0[cite: 10] | feat(reviews): stabilize feedback and tour reviews UI and JSON server integration[cite: 10] | Estabiliza la vista de reseñas y su integración de datos con el servidor JSON. | 2026-10-04[cite: 10] |
| axiom/tourmate-frontend | style/reviews | 7fd0fff[cite: 10, 11] | style(reviews): align review-form layout and solid dark buttons with team UI standards[cite: 10, 11] | Alinea los estilos del formulario de revisión y botones oscuros a los estándares del equipo. | 2026-10-04[cite: 10, 11] |
| axiom/tourmate-frontend | fix/layout | cec70c4[cite: 10, 11] | fix: resolve merge conflicts with develop on layout and include feedback reviews navigation[cite: 10, 11] | Resuelve conflictos de integración de diseño en develop y añade la navegación de reseñas. | 2026-10-04[cite: 10, 11] |
| axiom/tourmate-frontend | feature/reviews | 47527cb[cite: 11] | feat(reviews): fix mat-table rendering and integrate ReviewStore signals for feedback and tour reviews[cite: 11] | Arregla el renderizado de la tabla material e integra señales (signals) de ReviewStore. | 2026-10-04[cite: 11] |
| axiom/tourmate-frontend | feature/tour-list | d0093f2[cite: 11] | add status-tag-inactive in tour-list[cite: 11] | Añade la etiqueta visual de estado inactivo dentro del listado de tours. | 2026-10-04[cite: 11] |
| axiom/tourmate-frontend | feature/live-monitoring | 8c84e1f[cite: 11] | feat(live-monitoring): implement live monitoring component with participant management and route visualization[cite: 11] | Implementa el componente de monitoreo en vivo con visualización de participantes y rutas. | 2026-10-04[cite: 11] |
| axiom/tourmate-frontend | feature/agency | 0c0f5ac[cite: 11] | feat(agency): add Agency entity, assembler, and API endpoint for managing agencies[cite: 11] | Agrega entidades, adaptadores y rutas de API para administrar el módulo de agencias. | 2026-10-04[cite: 11] |
| axiom/tourmate-frontend | feature/tour-guide | 0434f68[cite: 11] | feat(tour-guide): add TourGuide entity, assembler, and API endpoint for managing tour guides[cite: 11] | Implementa la base de datos local y endpoints para administrar los guías turísticos. | 2026-10-04[cite: 11] |
| axiom/tourmate-frontend | feature/environment | cbaee66[cite: 11] | feat(environment, localization): update environment variables and add live monitoring translations for enhanced functionality[cite: 11] | Actualiza variables de entorno y añade traducciones del módulo de monitoreo. | 2026-10-04[cite: 11] |
| axiom/tourmate-frontend | feature/app | 53ff216[cite: 11] | feat(app): enhance application shell and localization support for improved user experience[cite: 11] | Refuerza la estructura general de la app (app shell) y mejora el manejo de localización. | 2026-10-04[cite: 11] |
| axiom/tourmate-frontend | feature/incident | d675610[cite: 11] | feat(incident): enhance incident form and list UI for improved usability and responsiveness[cite: 11] | Optimiza los componentes de formulario y lista de incidentes mejorando usabilidad y adaptabilidad. | 2026-10-04[cite: 11] |
| axiom/tourmate-frontend | feature/tour | 6efac0d[cite: 11] | feat(tour): enhance tour form and list UI for improved usability and responsiveness[cite: 11] | Optimiza los componentes de interfaz para la gestión general de listado y formularios de tour. | 2026-10-04[cite: 11] |
| axiom/tourmate-frontend | feature/active-tour | 404d7bd[cite: 12] | feat(active-tour): redesign active tour form and list for improved usability and responsiveness[cite: 12] | Aplica rediseño general a los formularios de administración de tours activos. | 2026-10-04[cite: 12] |
| axiom/tourmate-frontend | feature/core | c59b001[cite: 12] | feat(about, home, not-found): enhance UI components and layout for improved user experience[cite: 12] | Añade y mejora las vistas estáticas principales como Home, About y vista de errores 404. | 2026-10-04[cite: 12] |
| axiom/tourmate-frontend | refactor/tour | a00f9f5[cite: 12] | refactor(tour): remove TourSchedule entity and related components for simplification[cite: 12] | Simplifica el sistema eliminando la entidad compleja TourSchedule y sus dependencias. | 2026-10-04[cite: 12] |
| axiom/tourmate-frontend | refactor/tour | 8c02bd7[cite: 12] | refactor(tour): update import paths for TourSchedule and streamline tour response structure[cite: 12] | Arregla rutas de importación afectadas y optimiza la estructura de respuestas. | 2026-10-04[cite: 12] |
| axiom/tourmate-frontend | refactor/tour | 7a0d396[cite: 12] | refactor(tour): update import paths for TourSchedule and streamline tour response structure[cite: 12] | Consolida los ajustes en rutas de importaciones tras la eliminación de módulos previos. | 2026-10-04[cite: 12] |
| axiom/tourmate-frontend | feature/environment | c1efc6f[cite: 12] | feat(environment): add new API endpoints for subscriptions, active tours, and payments[cite: 12] | Conecta las variables de entorno para manejar llamadas sobre pagos, suscripciones y tours. | 2026-10-04[cite: 12] |
| axiom/tourmate-frontend | refactor/routes | c3c7810[cite: 12] | refactor(routes): update tour monitoring paths for consistency[cite: 12] | Estandariza la estructura de rutas (URLs internas) para el área de monitoreo. | 2026-10-04[cite: 12] |
| axiom/tourmate-frontend | feature/tour-monitoring | 4a06b66[cite: 12] | Merge branch 'develop' into feature/tour-monitoring[cite: 12] | Actualiza la rama de monitoreo con las bases más recientes provenientes de develop. | 2026-10-04[cite: 12] |
| axiom/tourmate-frontend | develop | 0494a5d[cite: 12] | Merge branch 'feature/subscriptions-and-payment-management' into develop[cite: 12] | Integra todo el desarrollo de suscripciones y pagos hacia la rama principal de pruebas. | 2026-10-04[cite: 12] |
| axiom/tourmate-frontend | refactor/incident-form | 83cddba[cite: 12] | refactor(incident-form): remove unused NgIf import[cite: 12] | Limpia el código eliminando importaciones de NgIf sin utilizar en incidentes. | 2026-10-03[cite: 12] |
| axiom/tourmate-frontend | fix/subscription | cfeaf37[cite: 12] | fix(subscription): replace mat-error with error-banner to avoid unnecessary form-field dependency[cite: 12] | Cambia el sistema de alertas de error nativo por componentes globales tipo banner. | 2026-10-03[cite: 12] |
| axiom/tourmate-frontend | feature/subscriptions | 1585b1c[cite: 12] | Merge branch 'develop' into feature/subscriptions-and-payment-management[cite: 12] | Sincroniza la rama de pagos y suscripciones antes de integrarla definitivamente. | 2026-10-03[cite: 12] |
| axiom/tourmate-frontend | feature/layout | 477d197[cite: 12] | feat: add left sidebar with main content[cite: 12] | Construye la estructura visual de navegación lateral izquierda (sidebar) para usuarios logueados. | 2026-10-03[cite: 12] |
| axiom/tourmate-frontend | chore/subscription | 5977824[cite: 13] | chore(subscription): clean up unused imports and optimize component declarations[cite: 13] | Optimiza y purga el código sin usar en los componentes del módulo de suscripciones. | 2026-10-03[cite: 13] |
| axiom/tourmate-frontend | fix/subscription | b8bd5d9[cite: 13] | fix(subscription): resolve text spacing, horizontal overflow, and footer overlap[cite: 13] | Soluciona desbordamientos horizontales de texto y colisiones visuales con el pie de página. | 2026-10-03[cite: 13] |
| axiom/tourmate-frontend | feature/subscription | c2b6db4[cite: 13] | feat(subscription): integrate subscription navigation and i18n translations[cite: 13] | Habilita traducciones en múltiples idiomas y enlaces directos para el gestor de suscripciones. | 2026-10-03[cite: 13] |
| axiom/tourmate-frontend | feature/subscription | 095526a[cite: 13] | feat(subscription): add subscription dashboard and plan selection views with routing[cite: 13] | Añade vistas principales para elegir planes de agencia con su enrutado correspondiente. | 2026-10-03[cite: 13] |
| axiom/tourmate-frontend | feature/subscription | db2856e[cite: 13] | feat(subscription): implement SubscriptionStore with Angular signals and state management[cite: 13] | Establece un store reactivo usando Angular Signals para controlar los datos de pagos locales. | 2026-10-03[cite: 13] |
| axiom/tourmate-frontend | feature/subscription | 6e43cd7[cite: 13] | feat(subscription): add response contracts, assemblers, endpoints and API facade[cite: 13] | Crea interfaces base, mapeadores y la fachada para consumir APIs financieras. | 2026-10-03[cite: 13] |
| axiom/tourmate-frontend | feature/subscription | 92a4fca[cite: 13] | feat(subscription): add domain entities and value objects for plans, subscriptions and payments[cite: 13] | Modela las entidades de negocio asociadas a los pagos y planes de suscripción. | 2026-10-03[cite: 13] |
| axiom/tourmate-frontend | fix/routes | df60668[cite: 13] | fix(routes): add management deleted route[cite: 13] | Restaura una ruta de administración accidentalmente eliminada. | 2026-10-03[cite: 13] |
| axiom/tourmate-frontend | feature/safety | be9671e[cite: 13] | Merge branch 'develop' into feature/safety-and-incident-management[cite: 13] | Mantiene actualizada la rama de incidentes de seguridad absorbiendo bases de develop. | 2026-10-03[cite: 13] |
| axiom/tourmate-frontend | feature/safety | e8bb0ec[cite: 13, 14] | feat(safety): update incident list component with English translations[cite: 13, 14] | Incorpora archivos de internacionalización (inglés) a la tabla de reportes de anomalías. | 2026-10-03[cite: 13, 14] |
| axiom/tourmate-frontend | feature/safety | a24bfbf[cite: 13, 14] | feat(safety): update incident list component with English translations[cite: 13, 14] | Ajustes secundarios de traducciones en el listado de fallos y problemas. | 2026-10-03[cite: 13, 14] |
| axiom/tourmate-frontend | feature/safety | d0c7506[cite: 13, 14] | feat(safety): update incident list component with English translations[cite: 13, 14] | Refuerza la cobertura del idioma en toda la grilla de alertas. | 2026-10-03[cite: 13, 14] |
| axiom/tourmate-frontend | feature/safety | e36389f[cite: 13, 14] | feat(safety): update incident form component with improved layout and English translations[cite: 13, 14] | Repara y traduce los diseños internos del formulario de creación de advertencias. | 2026-10-03[cite: 13, 14] |
| axiom/tourmate-frontend | feature/safety | cdbc4dd[cite: 13, 14] | feat(safety): enhance styling and layout for incident form component[cite: 13, 14] | Potencia la apariencia gráfica y estructura base de formularios vinculados a la seguridad del tour. | 2026-10-03[cite: 13, 14] |
| axiom/tourmate-frontend | chore | f04ccc8[cite: 13, 14] | chore: stop tracking environment files[cite: 13, 14] | Excluye del repositorio en línea los archivos de entorno (variables sensibles). | 2026-10-03[cite: 13, 14] |
| axiom/tourmate-frontend | chore | 65817c7[cite: 14] | update .gitignore[cite: 14] | Configura el sistema de exclusiones de git para ignorar binarios y configuraciones locales. | 2026-10-03[cite: 14] |
| axiom/tourmate-frontend | feature/tour-schedule | f7ed4ac[cite: 14] | feat: add tour schedule form[cite: 14] | Añade el formulario especializado en registrar calendarios de visitas turísticas. | 2026-10-03[cite: 14] |
| axiom/tourmate-frontend | feature/tour-schedule | b4a0d95[cite: 14] | feat: add tour schedule list view[cite: 14] | Construye la vista visual para leer los cronogramas registrados. | 2026-10-03[cite: 14] |
| axiom/tourmate-frontend | feature/tour-schedule | acf7063[cite: 14] | feat: add tour schedules http methods in tour-management-store[cite: 14] | Expande el store central habilitando lógica de llamadas HTTP hacia calendarios. | 2026-10-03[cite: 14] |
| axiom/tourmate-frontend | feature/tour-schedule | 2b5a2fa[cite: 14] | feat: add tour schedules http methods in tour-management-api[cite: 14] | Crea la conexión interna para que Angular invoque los endpoints. | 2026-10-03[cite: 14] |
| axiom/tourmate-frontend | feature/tour-schedule | 8a153e7[cite: 14] | feat: add tour schedule api endpoint[cite: 14] | Enruta el endpoint consumible hacia el área de cronograma. | 2026-10-03[cite: 14] |
| axiom/tourmate-frontend | feature/tour-schedule | 936ae0e[cite: 14] | feat: add tour schedule assembler[cite: 14] | Diseña adaptadores (assemblers) que formatean los esquemas recibidos. | 2026-10-03[cite: 14] |
| axiom/tourmate-frontend | feature/tour-schedule | 392d147[cite: 15] | feat: add tour schedule domain model[cite: 15] | Modela matemáticamente o define lógicamente cómo interactúan las fechas. | 2026-10-03[cite: 15] |
| axiom/tourmate-frontend | feature/tour-schedule | 0885af5[cite: 15] | feat: add tour schedule response[cite: 15] | Tipa correctamente las respuestas del servidor orientadas al módulo. | 2026-10-03[cite: 15] |
| axiom/tourmate-frontend | feature/tour | 6c94e6f[cite: 15] | feat: add tour form view[cite: 15] | Implementa y expone al navegador el formulario base de expediciones y tours genéricos. | 2026-10-02[cite: 15] |
| axiom/tourmate-frontend | feature/safety | be26205[cite: 15] | feat(safety): simplify routing for safety and incident management[cite: 15] | Redirige más fácilmente las URLs a los submódulos de seguridad acortando los paths. | 2026-10-02[cite: 15] |
| axiom/tourmate-frontend | feature/safety | 8e999ef[cite: 15] | feat(safety): add routing for incident list and form components[cite: 15] | Enlaza los componentes visuales de listar/crear con sus direcciones web internas en Angular. | 2026-10-02[cite: 15] |
| axiom/tourmate-frontend | feature/safety | 662813a[cite: 15] | feat(safety): add incident list component with table actions and pagination[cite: 15] | Dota a la tabla de anomalías de soporte visual para cambiar de páginas y presionar botones. | 2026-10-02[cite: 15] |
| axiom/tourmate-frontend | feature/safety | b66820a[cite: 15] | feat(safety): add incident list component with table layout and actions[cite: 15] | Completa la plantilla principal HTML para visualizar reportes. | 2026-10-02[cite: 15] |
| axiom/tourmate-frontend | feature/safety | 3a34f5f[cite: 15] | feat(safety): add CSS styles for incident list layout[cite: 15] | Adiciona capas de CSS para dejar limpio y ordenado el diseño tabular. | 2026-10-02[cite: 15] |
| axiom/tourmate-frontend | feature/safety | 646fe82[cite: 15] | feat(safety): implement incident form component for creating and editing incidents[cite: 15] | Construye un elemento TS capaz de manejar eventos de creación de avisos manuales. | 2026-10-02[cite: 15] |
| axiom/tourmate-frontend | feature/safety | b98b880[cite: 15] | feat(safety): add incident management form layout in incident-form.html[cite: 15] | Estructura los inputs y contenedores para avisos y pánicos de tour. | 2026-10-02[cite: 15] |
| axiom/tourmate-frontend | feature/safety | 0196b88[cite: 15] | feat(safety): add CSS styles for incident management form layout[cite: 15] | Aplica hojas de estilo de manera focalizada para el área de reportes. | 2026-10-02[cite: 15] |
| axiom/tourmate-frontend | fix/safety | 95b33d7[cite: 15] | fix(safety): update default incident status from REPORTED to OPEN[cite: 15] | Homologa los valores estándar (modificando reportado por abierto) en la lógica empresarial. | 2026-10-02[cite: 15] |
| axiom/tourmate-frontend | feature/safety | 4d18cb7[cite: 15] | feat(safety): add route for safety and incident management module[cite: 15] | Introduce la ruta padre en el proyecto orientada netamente al área de seguridad de campo. | 2026-10-02[cite: 15] |
| axiom/tourmate-frontend | feature/active-tour | 7ead078[cite: 16] | add max capacity column to active tours list[cite: 16] | Renderiza una celda con el indicador del aforo o cantidad límite permitida por grupo turístico. | 2026-10-02[cite: 16] |
| axiom/tourmate-frontend | feature/active-tour | c8eb5e6[cite: 16] | add tour schedule association to active tours[cite: 16] | Liga o amarra las entidades de tours disponibles a sus fechas y horas establecidas en calendario. | 2026-10-02[cite: 16] |
| axiom/tourmate-frontend | feature/safety | 48a18e6[cite: 16] | feat(safety): implement IncidentStore with Angular signals and state management[cite: 16] | Utiliza reactividad moderna de Angular para almacenar temporalmente reportes de anomalías. | 2026-10-02[cite: 16] |
| axiom/tourmate-frontend | feature/safety | 7999ac8[cite: 16] | feat(safety): implement IncidentApi infrastructure facade[cite: 16] | Instala el servicio de consumo REST diseñado expresamente para incidentes. | 2026-10-02[cite: 16] |
| axiom/tourmate-frontend | feature/safety | eadac6b[cite: 16] | feat(safety): create IncidentApiEndpoint for REST operations[cite: 16] | Conecta el endpoint oficial que recibirá notificaciones y reportes generados. | 2026-10-02[cite: 16] |
| axiom/tourmate-frontend | refactor/safety | 07b51a0[cite: 16] | refactor(safety): implement IncidentAssembler for data mapping[cite: 16] | Refina y limpia cómo la data externa se mapea a los modelos del frontend en incidentes. | 2026-10-02[cite: 16] |
| axiom/tourmate-frontend | refactor/safety | fdaeecf[cite: 16] | refactor(safety): add incident response and resource contracts[cite: 16] | Clarifica mediante contratos (interfaces) qué estructura devuelve el servidor. | 2026-10-02[cite: 16] |
| axiom/tourmate-frontend | feature/safety | 35dc5b9[cite: 16] | feat(safety): implement Incident aggregate root entity[cite: 16] | Genera el objeto de negocio principal que regirá sobre eventos y advertencias. | 2026-10-02[cite: 16] |
| axiom/tourmate-frontend | feature/safety | 8f09151[cite: 16] | feat(safety): add IncidentStatus enumeration[cite: 16] | Inserta una enumeración (ENUM) para estandarizar etiquetas (abierto, resuelto, ignorado). | 2026-10-02[cite: 16] |
| axiom/tourmate-frontend | feature/safety | 0d78263[cite: 16] | feat(safety): add IncidentId value object[cite: 16] | Configura patrones de diseño implementando ID específicos e inmutables para reportes. | 2026-10-02[cite: 16] |
| axiom/tourmate-frontend | feature/participants | 46d187d[cite: 16] | add participants management functionality with CRUD operations[cite: 16] | Dota al panel del guía con opciones completas para modificar o remover integrantes del viaje. | 2026-10-02[cite: 16] |
| axiom/tourmate-frontend | feature/participants | 036d469[cite: 16, 17] | add participant entity, assembler, and API endpoint for CRUD operations[cite: 16, 17] | Complementa las opciones visuales mapeando toda su respectiva lógica hacia la base de datos externa. | 2026-10-02[cite: 16, 17] |
| axiom/tourmate-frontend | feature/tour | 9c2cd9e[cite: 16, 17] | feat: add tour list view[cite: 16, 17] | Configura el contenedor general que alberga múltiples expediciones resumidas. | 2026-10-02[cite: 16, 17] |
| axiom/tourmate-frontend | feature/tour-schedule | b27f929[cite: 16, 17] | add tour schedules management functionality with CRUD operations[cite: 16, 17] | Incluye vistas funcionales e interactivas de calendarios operativos al administrador. | 2026-10-02[cite: 16, 17] |
| axiom/tourmate-frontend | feature/environment | 104a018[cite: 16, 17] | add tour guides endpoint path to environment configurations[cite: 16, 17] | Provee a la aplicación central de la URL adecuada para ubicar empleados. | 2026-10-02[cite: 16, 17] |
| axiom/tourmate-frontend | feature/tour-guide | f51cbc0[cite: 17] | add tour guide management functionality with CRUD operations[cite: 17] | Permite a la agencia crear, consultar, modificar y remover guías de su equipo desde el panel. | 2026-10-02[cite: 17] |
| axiom/tourmate-frontend | feature/tour-guide | 83857df[cite: 17] | add tour guide entity, assembler, and response definitions[cite: 17] | Habilita todo el flujo tipado en Typescript para recibir data de guías con exactitud. | 2026-10-02[cite: 17] |
| axiom/tourmate-frontend | feature/tour | 938779b[cite: 17] | feat: add tour-management store with loadTours function[cite: 17] | Introduce en memoria global una rutina optimizada para cargar listados asíncronos. | 2026-10-02[cite: 17] |
| axiom/tourmate-frontend | feature/tour | 09042f5[cite: 17] | feat: add tour management api and tours api endpoint[cite: 17] | Finaliza el flujo de comunicación vinculando los archivos locales TS a la red de backend. | 2026-10-01[cite: 17] |
| axiom/tourmate-frontend | feature/tour | c5e2257[cite: 17] | feat: add tour-assembler[cite: 17] | Acondiciona y formatea el JSON puro enviado por TourMate al modelo local esperado. | 2026-10-01[cite: 17] |
| axiom/tourmate-frontend | feature/tour | ab11ae8[cite: 17] | feat: add tour entity model[cite: 17] | Describe propiedades como latitud, nombre, descripción para el modelo principal de ruta. | 2026-10-01[cite: 17] |
| axiom/tourmate-frontend | feature/tour | 8a208d7[cite: 18] | feat: add BaseResource and BaseResponse in tours-response[cite: 18] | Implementa clases universales genéricas para que todos los fetch cuenten con metadatos. | 2026-10-01[cite: 18] |
| axiom/tourmate-frontend | feature/tour | 6eaf560[cite: 18] | feat: add tour-response interface[cite: 18] | Desarrolla la máscara técnica obligatoria para entender la carga JSON orientada a tours. | 2026-10-01[cite: 18] |
| axiom/tourmate-frontend | chore/db | 6be8f5e[cite: 18] | chore(server/db.json): fix tours json structure[cite: 18] | Alinea y arregla los objetos estáticos mockeados utilizados en pruebas de red locales. | 2026-10-01[cite: 18] |
| axiom/tourmate-frontend | feature/active-tour | edc07b4[cite: 18] | rename active tours entity and assembler to singular form; update types and routes accordingly[cite: 18] | Mejora la convención de nombramiento pasándolo a singular en todo el ecosistema de tours en tránsito. | 2026-10-01[cite: 18] |
| axiom/tourmate-frontend | chore/db | 4ef601d[cite: 18] | chore(server/db.json): fix tours and tour_schedules status field[cite: 18] | Corrige datos de simulación inválidos reemplazando estados obsoletos en el archivo db.json. | 2026-10-01[cite: 18] |
| axiom/tourmate-frontend | chore/db | decf51c[cite: 18] | update user and agency IDs in db.json for consistency and clarity[cite: 18] | Asegura que la información de agencias y perfiles simulados guarden relación íntegra entre sí. | 2026-10-01[cite: 18] |
| axiom/tourmate-frontend | feature/active-tour | 560e199[cite: 18] | add active tours entity, assembler, and response definitions[cite: 18] | Crea la base estructural TS para diferenciar y manipular expediciones que actualmente están en ruta. | 2026-10-01[cite: 18] |
| axiom/tourmate-frontend | refactor/core | eb07343[cite: 18] | refactor JSON keys for consistency in naming conventions[cite: 18] | Reemplaza o modifica nombres de atributos generales (ej. camelCase) para facilitar su mantenimiento. | 2026-10-01[cite: 18] |
| axiom/tourmate-frontend | refactor/core | b33165a[cite: 18] | refactor JSON keys for consistency and clarity[cite: 18] | Continúa los procesos de limpieza semántica en archivos fuente principales. | 2026-10-01[cite: 18] |
| axiom/tourmate-frontend | feature/core | 4f9460a[cite: 18] | add initial project structure with core components, styles, and routing[cite: 18] | Configura la cascada de directorios, librerías, y módulos de diseño básicos para iniciar. | 2026-10-01[cite: 18] |
| axiom/tourmate-frontend | main | e3fbdca[cite: 18] | initial structure[cite: 18] | Crea y registra la versión fundacional del repositorio. | 2026-09-30[cite: 18] |

#### *5.2.2.5. Execution Evidence for Sprint Review*

En este segundo Sprint, el equipo se enfocó de lleno en la construcción y desarrollo del Frontend core de TourMate, logrando consolidar la interfaz de usuario y la interactividad de los módulos principales de la plataforma. Se alcanzó satisfactoriamente el objetivo del Sprint al entregar componentes visuales funcionales, responsivos y estructurados, dejándolos listos para su futura integración con la API REST.

Entre los logros más destacados de este ciclo se encuentra el módulo de Gestión de Tours, donde se implementaron las vistas dinámicas para que las agencias puedan crear, editar, duplicar y administrar recorridos, además de gestionar la asignación de turistas. Asimismo, se avanzó significativamente en el módulo de Mapas y Monitoreo, integrando visores interactivos que permiten renderizar rutas (polylines), visualizar checkpoints y proyectar el progreso de la expedición en tiempo real.

*Figura  (Home)*
![Home](../assets/images/wepapp-home.png)

*Figura  (Gestion de Tours)*
![Gestion de Tours](../assets/images/gestion.png)

*Figura  (Monitoreo de Tours)*
![Monitoreo de Tours](../assets/images/monitoreo.png)

*Figura  (Incidentes)*
![Incidentes](../assets/images/incidentes.png)

*Figura  (Planes)*
![Planes](../assets/images/planes.png)

**Web Application Demonstration Video:** [https://upcedupe-my.sharepoint.com/personal/u20221g231_upc_edu_pe/_layouts/15/stream.aspx?id=%2Fpersonal%2Fu20221g231%5Fupc%5Fedu%5Fpe%2FDocuments%2FDAOS%2Fvideo%20de%20presentaci%C3%B3n%20TourMate%20DAOS%2Emp4&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&ga=1&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2E4e7e89ea%2D2cfe%2D4bbb%2D9ff3%2De20be40ad469](https://upcedupe-my.sharepoint.com/personal/u20221g231_upc_edu_pe/_layouts/15/stream.aspx?id=%2Fpersonal%2Fu20221g231%5Fupc%5Fedu%5Fpe%2FDocuments%2FDAOS%2Fvideo%20de%20presentaci%C3%B3n%20TourMate%20DAOS%2Emp4&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&ga=1&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2E4e7e89ea%2D2cfe%2D4bbb%2D9ff3%2De20be40ad469)

#### *5.2.2.6. Services Documentation Evidence for Sprint Review*

Durante este segundo Sprint, la documentación y estructuración de los Web Services se abordó mediante la creación de un Mock API (JSON Server y MockAPI.io) fundamentado en nuestro esquema central `db.json`.Esta implementación nos permitió establecer y probar los contratos de datos (Data Contracts) reales que regirán la comunicación cliente-servidor, desbloqueando así el desarrollo interactivo de las vistas. Se han definido los esquemas de petición y respuesta para los módulos de gestión de tours, monitoreo en vivo (incidentes), perfiles (agencias/usuarios) y calendarios operativos.

**Repositorio y Commits Relacionados**
La configuración de estos servicios, al estar orientada al consumo del cliente en esta fase, se encuentra versionada en el repositorio del Frontend:
* **URL del Repositorio:** `https://github.com/axiom-daos/tourmate-web-application`
* **Commits de Configuración de Endpoints:** `560d09c` (Actualización de URLs base de la API para active tours, agencies, checkpoints, incidents, etc.), `c1efc6f` (Adición de endpoints de subscriptions y payments).

#### Tabla General de Endpoints (Mock API)

| Módulo / Recurso | Base URL / Entorno de Pruebas | Endpoint Path | Acciones Soportadas |
|---|---|---|---|
| **Users** | `https://6a06fa34c83ba8ad9b3e3ccf.mockapi.io/api/v1` | `/users` | GET, POST, PUT, DELETE |
| **Agencies** | `https://6ac5699354a61668c5f7294a.mockapi.io/api/v1` | `/agencies` | GET, POST, PUT, DELETE |
| **Tours** | `https://6ac551d354a61668c5f71aa1.mockapi.io/api/v1` | `/tours` | GET, POST, PUT, DELETE |
| **Active Tours** | `https://6ac55bd454a61668c5f72410.mockapi.io/api/v1` | `/active_tours` | GET, POST, PUT |
| **Incidents** | `https://6ac551e654a61668c5f71abf.mockapi.io/api/v1` | `/incidents` | GET, POST, PUT, DELETE |
| **Participants** | `https://6ac55bd454a61668c5f72410.mockapi.io/api/v1` | `/participants` | GET, POST, DELETE |
| **Tour Schedules** | `https://6ac551d354a61668c5f71aa1.mockapi.io/api/v1` | `/tour_schedules` | GET, POST, PUT, DELETE |
| **Checkpoints** | `https://6ac5699354a61668c5f7294a.mockapi.io/api/v1` | `/checkpoints` | GET, POST, PUT, DELETE |

---

#### Especificación de Acciones y Contratos de Datos

A continuación, se detallan las especificaciones de llamada basándonos en el esquema oficial de datos establecido en este Sprint para dos recursos principales: `Tours` e `Incidents`.

##### 1. Gestión de Tours (`/tours`)
Permite al administrador de agencia consultar el catálogo de expediciones disponibles y registrar nuevas rutas.

*   **GET `/tours`**
    *   **Descripción:** Retorna la lista de todos los tours registrados en el sistema con su estructura detallada.
    *   **Parámetros:** Opcionales vía Query String para filtros.
    *   **Ejemplo de Response (200 OK):**
        El sistema devuelve un arreglo de objetos JSON con la estructura validada en base de datos.
        ```json
        [
          {
            "id": 1,
            "agencyId": 1,
            "title": "Machu Picchu Clásico",
            "description": "Visita guiada a la ciudadela inca de Machu Picchu.",
            "duration": "1 día",
            "difficulty": "MEDIUM",
            "priceAmount": 180,
            "priceCurrency": "USD",
            "status": "ACTIVE"
          }
        ]
        ```

*   **POST `/tours`**
    *   **Descripción:** Crea un nuevo registro de tour en el sistema para una agencia específica.
    *   **Sintaxis de Llamada (Payload):**
        ```json
        {
          "agencyId": 3,
          "title": "Ascenso al Misti",
          "description": "Ascenso al volcán Misti (5,822 m).",
          "duration": "2 días",
          "difficulty": "HARD",
          "priceAmount": 320,
          "priceCurrency": "USD",
          "status": "INACTIVE"
        }
        ```
    *   **Explicación del Response (201 Created):** Retorna el mismo objeto enviado, anexando el identificador único (`id`) generado automáticamente por el servidor.


*Incidents*
![Incidents Endpoint](../assets/images/incidents-endpoint.png)

---

##### 2. Gestión de Incidentes de Seguridad (`/incidents`)
Recurso utilizado por turistas y guías para reportar emergencias u observaciones de seguridad asociadas a una expedición activa.

*   **POST `/incidents`**
    *   **Descripción:** Registra un nuevo incidente detectado en el terreno vinculándolo al tour activo correspondiente.
    *   **Sintaxis de Llamada (Payload):** Debe incluir las coordenadas de geolocalización, el ID del reporte, descripción y estado inicial.
        ```json
        {
          "uuid": "",
          "activeTourId": 1,
          "reportedByUserId": 9,
          "description": "Un participante se torció el tobillo en el sendero.",
          "latitude": -13.156,
          "longitude": -72.526,
          "reportedAt": "2026-10-01T09:20:00",
          "status": "RESOLVED"
        }
        ```
    *   **Explicación del Response (201 Created):** El sistema confirma la recepción guardando el registro y asignándole un `id` secuencial para futuros rastreos y actualizaciones por parte del administrador de la agencia.

*   **PUT `/incidents/:id`**
    *   **Descripción:** Actualiza un incidente existente. Habitualmente utilizado para cambiar la trazabilidad del estado.
    *   **Sintaxis de Llamada (Payload parcial):**
        ```json
        {
          "activeTourId": 2,
          "reportedByUserId": 8,
          "description": "Retraso por bloqueo en la vía hacia Chivay.",
          "latitude": -15.7,
          "longitude": -71.55,
          "reportedAt": "2026-10-01T08:40:00",
          "status": "IN_REVIEW"
        }
        ```

*Tours*
![Tours Endpoint](../assets/images/tours-endpoint.png)

**MockApi Evidencia**

*Active Tours*
![Active Tours Endpoint](../assets/images/active-tours-endpoint.png)

*Participants*
![Participants Endpoint](../assets/images/participants-endpoint.png)

#### *5.2.2.7. Software Deployment Evidence for Sprint Review*


Durante este Sprint, las actividades de despliegue se centraron en la puesta en producción de la aplicación web principal (Frontend) utilizando Firebase Hosting y en la actualización continua de la Landing Page a través de GitHub Pages. Para los Web Services, se mantuvo el alojamiento automático en la nube provisto por la plataforma MockAPI.io. A continuación, se detallan los procesos, herramientas y configuraciones implementadas para la distribución de cada producto.

#### 1. Web Services (Mock API)
Como se detalló en la sección de documentación de servicios, el backend actual opera sobre MockAPI. El despliegue de esta herramienta es automático y gestionado directamente por la plataforma en la nube tan pronto como se definen los esquemas de datos.

#### 2. Landing Page (GitHub Pages)
El sitio web estático promocional (Landing Page) fue desplegado durante el primer Sprint utilizando GitHub Pages. Durante este segundo Sprint, la actualización del despliegue fue completamente automática. Las nuevas características, traducciones y ajustes de diseño integrados en la rama principal (`main`) dispararon la reconstrucción y publicación automática del sitio gracias a las integraciones nativas de GitHub.

![Deployment](../assets/images/Deployment-GHPages.png)

#### 3. Web Application (Firebase Hosting)
Para el despliegue del Frontend interactivo de la plataforma TourMate, se optó por Firebase Hosting debido a su optimización para aplicaciones Single-Page Application (SPA) desarrolladas en Angular. El proceso consistió en la compilación del proyecto, configuración del entorno cloud y ejecución mediante la interfaz de línea de comandos (CLI).

**Paso 1: Build del Proyecto**
Se generó la versión optimizada para producción del código fuente ejecutando el siguiente comando en la terminal del IDE:
```bash
ng build
```
Este proceso empaquetó la aplicación y la depositó en el directorio de salida por defecto (`dist/tourmate-web-application/browser`).

![Build](../assets/images/build.png)

**Paso 2: Creación de Hosting en Firebase Console**
Se accedió a la consola web de Firebase (`https://firebase.google.com/`) autenticando con una cuenta de Google autorizada por el equipo.
* Se seleccionó la opción **Create a new Firebase project**.
* Se ingresó el identificador del proyecto ( `tourmate`).
* Se deshabilitaron las opciones *Enable Gemini in Firebase* y *Enable Google Analytics for this project* para mantener el entorno ligero, procediendo con la creación del proyecto.
* En el panel lateral, se navegó a **Hosting** y se inicializó el servicio seleccionando **Get started**.

*Firebase creación*
![Firebase](../assets/images/firebase1.png)

**Paso 3: Instalación y Configuración del CLI de Firebase**
Se instalaron las herramientas de Firebase globalmente en el entorno de desarrollo y se realizó la vinculación de credenciales:
```bash
npm install -g firebase-tools
firebase login
```


Posteriormente, se inicializó la configuración del proyecto en el directorio raíz de la aplicación Angular:
```bash
firebase init
```
Durante el asistente de inicialización, se aplicaron las siguientes configuraciones críticas para una SPA:
* **Feature:** `Hosting: Configure files for Firebase Hosting...`
* **Project Setup:** `Use an existing project` (Se seleccionó el proyecto `tourmate-frontend` creado en el paso 2).
* **Public directory:** `dist/tourmate-frontend/browser` (Apuntando directamente a los archivos estáticos compilados por Angular).
* **Single-page app configuration:** `Y` (Para reescribir todas las rutas hacia `index.html`, evitando errores 404 al navegar).
* **GitHub Actions deploy:** `N` (Despliegue manual para este Sprint).
* **Overwrite index.html:** `N` (Para preservar el archivo generado por el build de Angular).

*Firebase Init*
![Firebase](../assets/images/firebase2.png)

**Paso 4: Deployment en Firebase**
Una vez enlazado el proyecto local con la nube y definidos los directorios, se procedió a subir los archivos a los servidores de Firebase:
```bash
firebase deploy
```
El proceso finalizó exitosamente, proveyendo la URL pública de producción. La aplicación TourMate ahora se encuentra accesible y operando correctamente en su entorno real.

*Firebase Deploy*
![Firebase](../assets/images/firebase3.png)

*Web Application*
![Home](../assets/images/wepapp-home.png)

**URL Web Application desplegada:** [https://tourmate-e66ff.web.app/](https://tourmate-e66ff.web.app/)

#### *5.2.2.8. Team Collaboration Insights during Sprint*

Todos los miembros del equipo han participado activamente en la implementación de los productos del Sprint 2, lo cual se evidencia mediante los reportes de actividad y contribución del repositorio de GitHub de la organización Axiom.

**Insights**
![Team Insights Sprint 2](../assets/images/insights2.png)

**Contributors**
![Team Insights Sprint 2](../assets/images/contribuciones2.png)

**Commits**
![Team Insights Sprint 2](../assets/images/commits2.png)



### 5.2.3. Sprint 3

#### *5.2.3.1. Sprint Planning 3*

Para el desarrollo del tercer sprint, nuestro esfuerzo se dividirá y centrará en dos aspectos fundamentales para la plataforma. Por el lado del frontend (Web Application), terminaremos de implementar la lógica de negocio pendiente, asegurando que la interactividad y los flujos de datos en las vistas sean precisos. Por el lado del backend (Web Services), nos enfocaremos en la construcción de nuestra API RESTful, implementando los endpoints CRUD reales y los controladores necesarios. Esta evolución nos permitirá migrar de los servicios simulados (MockAPI) a nuestra propia infraestructura backend, integrando ambas capas para consolidar el funcionamiento real de TourMate.

| **Sprint #** | 3 |
| --- |------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Sprint Planning Background** | |
| **Date** | 2026-10-30 |
| **Time** | 4:00 PM |
| **Location** | Reunión virtual |
| **Prepared By** | Giancarlo Verastigue Martinez |
| **Attendees** | Giancarlo Verastigue Martinez, Matias Carrillo Acho, Frank Anthony Huingo Tello, Manuel Alejandro Molina Vasquez, Tony Jhunior Quispe Palomino |
| **Sprint n – 1 Review Summary** | El Frontend de la aplicación web fue estructurado exitosamente y conectado a servicios simulados (MockAPI). Se lograron los objetivos visuales, de navegación y de diseño responsivo para los módulos de gestión de tours, monitoreo en vivo y perfiles. |
| **Sprint n – 1 Retrospective Summary** | El equipo mantuvo un excelente ritmo de trabajo gracias a la división detallada de tareas. Se acordó que para este nuevo ciclo es crítico priorizar la construcción del backend real para reemplazar los mocks y evitar cuellos de botella en la integración final de la lógica de negocio. |
| **Sprint Goal & User Stories** | |
| **Sprint 3 Goal** | Our focus is on finalizing the frontend business logic and developing the backend RESTful API with core CRUD operations for TourMate. This will be confirmed when frontend components successfully consume the real backend endpoints and business rules are fully functional. |
| **Sprint 3 Velocity** | 120 Story Points (Velocidad estimada sumando la carga de finalización de lógica Frontend y la construcción completa de los controladores y servicios Backend proyectados para este ciclo). |
| **Sum of Story Points** | 120 |

#### *5.2.3.2. Aspect Leaders and Collaborators*


A continuación se detalla la matriz de liderazgo y colaboración (LACX) para brindar claridad en la comunicación del equipo durante el desarrollo de las tareas de este Sprint.

Para este tercer sprint, los aspectos se han redefinido para alinearse con los objetivos duales del ciclo: finalizar el lado cliente y construir el backend real. Por ello, las áreas clave son: Lógica de Negocio Frontend (Frontend Business Logic), Servicios de Tours y Monitoreo (Tours & Tracking API), Servicios de Seguridad e Incidentes (Safety & Incidents API), y Arquitectura Core y Perfiles (Core API & Profiles).

| Team Member (Last Name, First Name) | GitHub Username | Frontend Business Logic | Tours & Tracking API | Safety & Incidents API | Core API & Profiles |
|-------------------------------------|-----------------| --- | --- | --- | --- |
| Verastigue Martinez, Giancarlo      | @CaLoVM         | C | L | C | C |
| Carrillo Acho, Matias               | @lonybreux      | C | C | L | C |
| Huingo Tello, Frank Anthony         | @Franz2308      | L | C | C | C |
| Molina Vasquez, Manuel Alejandro    | @AleDusty       | L | C | C | C |
| Quispe Palomino, Tony Jhunior       | @GonzJunior18p  | C | C | C | L |

#### *5.2.3.3. Sprint Backlog 3*

El objetivo principal de este tercer Sprint se dividió en dos frentes complementarios: por un lado, la evolución de la *Landing Page* institucional mediante la incorporación de secciones multimedia interactivas (*About-the-Team* y *About-the-Product*) para consolidar la propuesta de valor; y por otro lado, la construcción, integración y despliegue de los servicios backend RESTful (*Server-Side Software*) de la plataforma TourMate, estableciendo una arquitectura robusta basada en *Domain-Driven Design* (DDD) y el patrón CQRS (*Command Query Responsibility Segregation*) desarrollada con Spring Boot 3.x, Java 21 y persistencia relacional en PostgreSQL. Durante este ciclo se implementa la lógica de negocio y persistencia transversal dividida en cuatro *Bounded Contexts* clave: la asignación, confirmación y consulta paramétrica de tours (*BC: Tour Management*), el seguimiento en tiempo real y transiciones de estado de expediciones activas (*BC: Tour Monitoring*), la gestión de alertas, persistencia de incidentes y umbrales biométricos (*BC: Safety & Incidents*), y el control de perfiles, bitácoras de experiencia y servicios de geolocalización (*BC: IAM & Profiles*). Las User Stories y Technical Stories planificadas han sido rigurosamente descompuestas en tareas de ingeniería (*Engineering Tasks* bajo las nomenclaturas `TS-LPxx.x` para Landing Page y `TS-Bxx.x` para Backend), cubriendo la creación de controladores REST, casos de uso/servicios de aplicación, modelos y agregados del dominio, validación de reglas de negocio, componentes de interfaz interactivos y documentación viva bajo OpenAPI/Swagger.

**Trello link:** [https://trello.com/b/GFgdnufq/tourmate-sprint-3](https://trello.com/b/GFgdnufq/tourmate-sprint-3)

![Sprint Backlog 3](../assets/images/s3-sprint-backlog.png)
*Figura 5.7. Vista panorámica del Sprint Backlog 3 en Trello reflejando las tareas de desarrollo y flujo Scrum.*

| User Story Id | User Story Title | Work-Item / Task Id | Work-Item / Task Title | Description | Estimation (Hours) | Assigned To | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| US-LP11 | Visualizar video institucional 'About-the-Team' | TS-LP11.1 | Integración multimedia de video About-the-Team | Desarrollar el contenedor multimedia e insertar el video institucional en la sección del equipo. | 3 | @Franz2308 | Done |
| US-LP11 | Visualizar video institucional 'About-the-Team' | TS-LP11.2 | Optimización y adaptabilidad móvil de video | Ajustar relación de aspecto responsiva (16:9) y controles de reproducción para dispositivos móviles. | 2 | @Franz2308 | Done |
| US-LP12 | Visualizar video demostrativo 'About-the-Product' | TS-LP12.1 | Integración de modal interactivo About-the-Product | Implementar el componente modal interactivo con overlay para reproducir el video demostrativo del producto. | 3 | @CaLoVM | Done |
| US-LP12 | Visualizar video demostrativo 'About-the-Product' | TS-LP12.2 | Vinculación con Call-to-Action y registro | Conectar los botones de acción del modal para redirigir fluidamente al flujo de planes y registro. | 2 | @CaLoVM | Done |
| US13 | Asignar turistas a un tour | TS-B13.1 | Implementar servicio de asignación | Desarrollar la lógica de negocio en el backend para vincular turistas a un tour específico. | 3 | @lonybreux | Done |
| US13 | Asignar turistas a un tour | TS-B13.2 | Validaciones de capacidad y estado | Implementar reglas de negocio para evitar sobrecupo o asignación a tours ya cerrados/cancelados. | 2 | @CaLoVM | To Do |
| US14 | Desasignar turista de un tour | TS-B14.1 | Implementar servicio de remoción | Crear el método en el backend para eliminar de forma segura la relación entre turista y tour. | 2 | @AleDusty | To Do |
| US14 | Desasignar turista de un tour | TS-B14.2 | Validación de expedición en curso | Agregar lógica para denegar o requerir confirmación extra si se intenta desasignar con la expedición iniciada. | 2 | @Franz2308 | To Do |
| US15 | Confirmar asistencia | TS-B15.1 | Lógica de confirmación de estado | Desarrollar el servicio para actualizar y persistir el estado de confirmación de asistencia del participante. | 2 | @GonzJunior18p | To Do |
| US15 | Confirmar asistencia | TS-B15.2 | Manejo de cancelaciones | Implementar regla de negocio que permita cancelar asistencia notificando al administrador correspondiente. | 3 | @lonybreux | To Do |
| US16 | Buscar y filtrar tours | TS-B16.1 | Implementar consultas JPQL/SQL dinámicas | Crear repositorios con soporte de filtros paramétricos para búsquedas complejas de tours. | 4 | @CaLoVM | To Do |
| US16 | Buscar y filtrar tours | TS-B16.2 | Optimización y paginación de resultados | Aplicar soporte de paginación (ej. Pageable) a los resultados devueltos por la base de datos. | 3 | @AleDusty | To Do |
| US19 | Iniciar expedición | TS-B19.1 | Transición de estado a 'IN_PROGRESS' | Implementar servicio para actualizar el estado del schedule y generar el registro histórico de la expedición. | 3 | @Franz2308 | To Do |
| US19 | Iniciar expedición | TS-B19.2 | Validación de permisos de guía | Verificar mediante control de roles que únicamente el guía asignado pueda disparar el evento de inicio. | 2 | @GonzJunior18p | To Do |
| US20 | Visualizar ruta del tour | TS-B20.1 | Modelo de datos de ruta y waypoints | Configurar entidades espaciales y mapeos de JPA para almacenar secuencias de coordenadas ordenadas. | 4 | @lonybreux | To Do |
| US20 | Visualizar ruta del tour | TS-B20.2 | Servicio de serialización geográfica | Preparar los datos y construir respuestas en formato JSON eficiente para el motor de mapas del cliente. | 3 | @CaLoVM | To Do |
| US23 | Visualizar progreso del recorrido | TS-B23.1 | Motor de cálculo de avance | Crear un servicio interno que evalúe y calcule el porcentaje de avance en base a checkpoints validados. | 3 | @AleDusty | To Do |
| US23 | Visualizar progreso del recorrido | TS-B23.2 | Eventos de finalización automática | Implementar triggers para marcar hitos de avance o detectar el 100% para notificar el cierre. | 2 | @Franz2308 | To Do |
| US25 | Registrar experiencia del recorrido | TS-B25.1 | Repositorio de notas y experiencias | Configurar la entidad, relaciones y el acceso a datos para las anotaciones textuales de cada turista. | 2 | @GonzJunior18p | To Do |
| US25 | Registrar experiencia del recorrido | TS-B25.2 | Validaciones de contexto activo | Restringir y validar que el registro de experiencias se asocie obligatoriamente a una expedición en curso. | 2 | @lonybreux | To Do |
| US28 | Finalizar expedición | TS-B28.1 | Transición de estado a 'FINISHED' | Desarrollar servicio para cerrar formalmente el tour, detener rastreos y asentar el evento. | 3 | @CaLoVM | To Do |
| US28 | Finalizar expedición | TS-B28.2 | Consolidación de reporte final | Implementar lógica para consolidar métricas de la expedición (avance logrado, horas, incidencias). | 3 | @AleDusty | To Do |
| US29 | Monitorear ubicación de turistas | TS-B29.1 | Servicio de ingesta de coordenadas | Desarrollar la lógica optimizada para persistir en lote (batch) o streaming las coordenadas recibidas. | 5 | @Franz2308 | To Do |
| US29 | Monitorear ubicación de turistas | TS-B29.2 | Agrupación de ubicaciones por tour | Construir consultas de alta velocidad que retornen únicamente la última coordenada conocida por turista. | 4 | @GonzJunior18p | To Do |
| US30 | Consultar estado general del grupo | TS-B30.1 | Agregación de métricas de grupo | Crear un Data Transfer Object (DTO) y servicio para resumir el estado de salud y posición de todo el grupo. | 4 | @lonybreux | To Do |
| US30 | Consultar estado general del grupo | TS-B30.2 | Cacheo de estado en tiempo real | Configurar un mecanismo de caché en memoria (ej. Redis) para soportar accesos concurrentes de monitoreo. | 4 | @CaLoVM | To Do |
| US32 | Consultar estado de salud básico | TS-B32.1 | Motor de umbrales biométricos | Desarrollar algoritmos base para clasificar los signos vitales obtenidos como valores normales o de riesgo. | 3 | @AleDusty | To Do |
| US32 | Consultar estado de salud básico | TS-B32.2 | Servicio de consulta de salud | Mapear la última lectura biométrica registrada para ser expuesta rápidamente al rol del guía. | 2 | @Franz2308 | To Do |
| US33 | Reportar incidente | TS-B33.1 | Persistencia de incidentes de seguridad | Modelar la entidad, el repositorio y el servicio de creación para guardar los reportes de anomalías (SOS). | 3 | @GonzJunior18p | To Do |
| US33 | Reportar incidente | TS-B33.2 | Despacho de notificaciones a agencia | Configurar eventos de dominio para alertar internamente a la agencia inmediatamente al crearse un reporte. | 3 | @lonybreux | To Do |
| TS02 | Endpoint de gestión de tours | TS-B02.1 | API REST Controllers de Tours | Construir y exponer formalmente los endpoints GET, POST, PUT, DELETE asociándolos a los servicios creados. | 4 | @CaLoVM | To Do |
| TS02 | Endpoint de gestión de tours | TS-B02.2 | Documentación OpenAPI de Tours | Anotar los controladores con definiciones Swagger para tipar respuestas y requerimientos JSON. | 2 | @AleDusty | To Do |
| TS03 | Endpoint de gestión de expediciones | TS-B03.1 | API REST Controllers de Expediciones | Exponer las rutas HTTP correspondientes para el control del ciclo de vida (iniciar, finalizar) de expediciones. | 4 | @Franz2308 | To Do |
| TS03 | Endpoint de gestión de expediciones | TS-B03.2 | Manejo global de excepciones | Configurar controladores de consejo (Advices) para devolver códigos HTTP correctos (400, 401, 404, 409). | 3 | @GonzJunior18p | To Do |
| TS04 | Endpoint de monitoreo de ubicación | TS-B04.1 | API REST Controllers de Localización | Implementar el endpoint POST preparado para alta concurrencia desde los dispositivos de campo. | 4 | @lonybreux | To Do |
| TS04 | Endpoint de monitoreo de ubicación | TS-B04.2 | Endpoint GET de estado geoespacial | Construir la interfaz de salida HTTP para que la UI de monitoreo consuma posiciones en vivo (polling). | 3 | @CaLoVM | To Do |
| TS07 | Endpoint de gestión de alertas | TS-B07.1 | API REST Controllers de Alertas | Configurar y exponer las rutas REST encargadas de servir el registro activo de alertas generadas. | 3 | @AleDusty | To Do |
| TS07 | Endpoint de gestión de alertas | TS-B07.2 | Validación de payloads (DTOs) | Aplicar decoradores de validación estricta a las cargas útiles de entrada para garantizar la integridad. | 2 | @Franz2308 | To Do |
| TS09 | Endpoint de perfil y notificaciones | TS-B09.1 | API REST Controllers de Perfiles | Implementar los endpoints seguros que permitan exponer y actualizar la información de cuenta del usuario logueado. | 3 | @GonzJunior18p | To Do |
| TS09 | Endpoint de perfil y notificaciones | TS-B09.2 | Endpoints de historial de notificaciones | Exponer el listado de eventos de sistema ordenados para alimentar el panel de notificaciones frontend. | 3 | @lonybreux | To Do |

#### *5.2.3.4. Development Evidence for Sprint Review*

Durante el Sprint 3, el equipo de desarrollo aplicó la metodología GitFlow y el estándar de Conventional Commits (`feat`, `fix`, `docs`, `chore`, `test`) para asegurar la trazabilidad, atomicidad y consistencia del código fuente a través de los tres repositorios que conforman la plataforma TourMate: la página de aterrizaje institucional (`tourmate-landing`), la aplicación web de cara al usuario (`tourmate-web-application`) y los servicios backend RESTful (`tourmate-platform`).

A continuación, se presentan las secciones correspondientes a la evidencia de desarrollo y commits organizados por repositorio:

##### 1. Repositorio Landing Page: `tourmate-landing`

*Trazabilidad de modificaciones y despliegue continuo en la Landing Page orientados a la incorporación de recursos multimedia (videos About-the-Team y About-the-Product) y ajustes de diseño responsivo.*

| Hash | Tipo | Módulo / Componente | Descripción del Commit | Autor |
| :--- | :---: | :--- | :--- | :---: |
| `8351e9c` | Merge | Multimedia / Landing Videos | Merge pull request #2 from axiom-daos/feature/landing-video-sections | @GonzJunior18p |
| `d865891` | Feat | Multimedia / About-the-Team | feat(landing): update news section and integrate team video | @GonzJunior18p |
| `73850a1` | Fix | Layout & Conflicts | fix: resolve merge conflict in index.html | @CarrilloMatias |
| `8c37b66` | Merge | Multimedia / Landing Videos | Merge pull request #1 from axiom-daos/feature/landing-video-sections | @GonzJunior18p |
| `25dcc2f` | Feat | Multimedia / About-the-Product | feat(landing): add product presentation video | @GonzJunior18p |
| `b94eec2` | Feat | Multimedia / About-the-Team & Sections | feat(landing): update landing page with video sections | @GonzJunior18p |
| `641f9f3` | Feat | Navigation & Call to Action | feat: update join button link to external home page with target and rel attributes | @CaLoVM |

##### 2. Repositorio Frontend: `tourmate-web-application`

*Trazabilidad de desarrollo en la aplicación Single Page Application construida en Angular 19, cubriendo la lógica de negocio, integración con servicios REST y componentes de presentación.*

| Hash | Tipo | Módulo / Bounded Context | Descripción del Commit | Autor |
| :--- | :---: | :--- | :--- | :---: |
| `71c65bb` | Merge | Infrastructure / Fix | Merge branch 'feature/fix' into develop | @CaLoVM |
| `2272a67` | Fix | Environment / API Config | fix(environment): update tourmate provider API base URL for development and production environments | @CaLoVM |
| `8f57e28` | Fix | Endpoints & Gateway | fix(api-endpoints): update API base URL to use tourmate provider endpoint for comments, incidents, payments, plans, reviews, and subscriptions | @CaLoVM |
| `50f8878` | Fix | Profiles & IAM | fix(profiles): update profile role constants and API base URL for consistency | @CaLoVM |
| `21eacb0` | Fix | Safety Monitoring | fix(safety-monitoring): update API base URL to use tourmate provider endpoint | @CaLoVM |
| `106e1c5` | Fix | Tour Management | fix(tours-api): update API base URL for tourmate provider endpoint | @CaLoVM |
| `38281aa` | Fix | IAM / Assemblers | fix(assemblers): normalize user and tour guide IDs and roles for consistency | @CaLoVM |
| `0ce0bc7` | Fix | Localization / i18n | fix(localization): update role keys in English and Spanish translation files | @CaLoVM |
| `2e705bb` | Fix | Active Tours | fix(active-tours): update finishedAt to allow null and adjust guideId handling | @CaLoVM |
| `f69fd8e` | Merge | Subscriptions & Payment Management | Merge branch 'feature/subscriptions-and-payment-management-business-logic' into develop | @Franz2308 |
| `bcb2323` | Feat | Subscriptions & Payment Management | feat(subscription): enhance API endpoints and assemblers for resilient backend and query integration | @Franz2308 |
| `4581dc2` | Merge | Feedback and Tour Reviews | Merge branch 'feedback-and-tour-reviews2-business-logic' into develop | @GonzJunior18p |
| `0bdf0b6` | Fix | Feedback and Tour Reviews | fix(feedback-and-tour-reviews): sanitize review creation payload and optimize comment queries by review id | @GonzJunior18p |
| `b25aac9` | Fix | Profiles & IAM | fix(profiles): update difficulty translation key to difficulty_label in localization files | @CaLoVM |
| `0bc589e` | Feat | Profiles & IAM | feat(profiles): add routing and localization for My Profile section | @CaLoVM |
| `2464e2c` | Feat | Profiles & IAM | feat(profiles): add ProfileTours component with HTML, CSS, and TypeScript logic for managing assigned tours | @CaLoVM |
| `c995159` | Feat | Profiles & IAM | feat(profiles): add ProfileToursStore and assigned tour management logic | @CaLoVM |
| `8398c25` | Feat | Profiles & IAM | feat(profiles): implement ProfileAssembler and related API endpoint for profile management | @CaLoVM |
| `2c507a3` | Feat | Profiles & IAM | feat(profiles): add Profile entity and ProfileRole enum for user profiles | @CaLoVM |
| `090df13` | Feat | Subscriptions & Payment Management | feat(subscription): add digital payment receipt modal with fiscal details and print action | @Franz2308 |
| `ec273bc` | Feat | Subscriptions & Payment Management | feat(subscription): introduce financial KPI summary cards and cancellation dialog in subscription dashboard | @Franz2308 |
| `0837984` | Feat | Subscriptions & Payment Management | feat(subscription): add interactive checkout confirmation modal and localized plan features in plan selection view | @Franz2308 |
| `a047d3f` | Feat | Subscriptions & Payment Management | feat(subscription): implement expenditure computation, renewal date estimation, and cancellation reason logging in store | @Franz2308 |
| `cd814c8` | Feat | Subscriptions & Payment Management | feat(subscription): add comprehensive i18n keys for subscription metrics, receipts, and checkout dialogs | @Franz2308 |
| `8089825` | Feat | Safety Monitoring | feat(safety-monitoring): enhance Spanish localization for safety monitoring features | @AleDusty |
| `033cc7f` | Feat | Safety Dashboard | feat(safety-dashboard): add SafetyDashboard component for managing incidents and safety data | @AleDusty |
| `f80b3d3` | Feat | Safety Monitoring | feat(safety-monitoring): implement safety monitoring store with location and telemetry management | @AleDusty |
| `58c6272` | Feat | Safety & Incidents | feat(incident-list): enhance incident resolution with user prompt for notes | @AleDusty |
| `def8543` | Feat | Safety & Incidents | feat(incident-store): enhance offline incident synchronization with duplicate checks and automatic retries | @AleDusty |
| `b1d6f79` | Feat | Safety & Incidents | feat(incident-list): enhance UI with sync button, offline banner, and status badges | @AleDusty |
| `1501fcb` | Feat | Tour Monitoring | feat(active-tour-form): add loading state and enhance form handling for active tours | @CaLoVM |
| `5cf550b` | Feat | Feedback and Tour Reviews | feat(feedback-and-tour-reviews): enhance UI and visual design of the dashboard | @GonzJunior18p |

##### 3. Repositorio Backend: `tourmate-platform`

*Trazabilidad de desarrollo en la API RESTful construida con Spring Boot 3 y arquitectura Domain-Driven Design (DDD), cubriendo controladores, casos de uso, agregados del dominio y persistencia JPA.*

| Hash | Tipo | Módulo / Bounded Context | Descripción del Commit | Autor |
| :--- | :---: | :--- | :--- | :---: |
| `693b63a` | Merge | Tour Management | Merge branch 'feature/tour-management' into develop | @CarrilloMatias |
| `a7e602c` | Feat | Tour Management | feat: add addCheckpoint function in tour controller | @CarrilloMatias |
| `441f794` | Feat | Tour Management | feat: add add checkpoint command from resource assembler | @CarrilloMatias |
| `66a6d19` | Feat | Tour Management | feat: add addCheckpointResource | @CarrilloMatias |
| `6a47617` | Feat | Tour Management | feat: add handle function with add checkpoint command implementation | @CarrilloMatias |
| `e7812d9` | Feat | Tour Management | feat: add handle function to add a checkpoint command in tour command service interface | @CarrilloMatias |
| `f7546bf` | Refactor | Tour Management | refactor: map checkpoint persistence entities with tour persistence entity | @CarrilloMatias |
| `67d0b74` | Feat | Tour Management | feat: add command to add a checkpoint | @CarrilloMatias |
| `6640ea0` | Merge | Core / Fix | Merge branch 'feature/fix' into develop | @CaLoVM |
| `82d9671` | Feat | DevOps / Infrastructure | feat: add Dockerfile for building and running the application, update ActiveToursController and Roles | @CaLoVM |
| `a01a307` | Merge | Subscriptions & Payment Management | Merge branch 'feature/subscriptions-and-payment-management' into develop | @Franz2308 |
| `c15d41d` | Fix | Subscriptions & Payment Management | fix(subscription): configure resilient deserialization and ignore unknown payload properties | @Franz2308 |
| `df57ebd` | Merge | Feedback and Tour Reviews | Merge branch 'feature/feedback-and-tour-reviews' into develop | @GonzJunior18p |
| `1bc5d06` | Fix | Feedback and Tour Reviews | fix(feedback-and-tour-reviews): make review and comment request resources ignore unknown properties | @GonzJunior18p |
| `868aaaa` | Chore | Infrastructure / DevOps | chore: add compose.yaml for PostgreSQL runtime containerization | @CarrilloMatias |
| `279ea83` | Chore | Configuration | chore: remove docker compose from tracking | @CarrilloMatias |
| `b42bfcc` | Feat | Tour Management | feat: add tour controller with full CRUD endpoints | @CarrilloMatias |
| `4d37d6a` | Feat | Tour Management | feat: add tour transforms and resource assemblers | @CarrilloMatias |
| `b0c70e9` | Feat | Tour Management | feat: add tour resources and OpenAPI schema definitions | @CarrilloMatias |
| `cf184ac` | Feat | Tour Management | feat: add tour services implementations and application layer | @CarrilloMatias |
| `69565db` | Feat | Tour Management | feat: add tour query service interface | @CarrilloMatias |
| `8d2931b` | Feat | Tour Management | feat: add tour command service interface | @CarrilloMatias |
| `9313dc5` | Feat | Subscriptions & Payment Management | feat(subscription): add subscription plans database seeder for runtime bootstrap | @Franz2308 |
| `a3a473e` | Feat | Subscriptions & Payment Management | feat(subscription): implement rest controllers and resource assemblers for plans, subscriptions, and payments | @Franz2308 |
| `de9f352` | Feat | Subscriptions & Payment Management | feat(subscription): declare rest request and response resources with openapi schema documentation | @Franz2308 |
| `55faaba` | Feat | Subscriptions & Payment Management | feat(subscription): implement command and query application services with result handling | @Franz2308 |
| `708e7b5` | Feat | Subscriptions & Payment Management | feat(subscription): implement repository adapters connecting domain contracts with jpa persistence | @Franz2308 |
| `81492c0` | Refactor | Tour Monitoring | Refactor ActiveToursController and resources to standardize terminology and improve documentation clarity | @CaLoVM |
| `3a44f6b` | Merge | Tour Monitoring | Merge branch 'feature/tour-monitoring' into develop | @CaLoVM |
| `d04a1fb` | Feat | Tour Monitoring | Add ActiveToursController with CRUD operations for ActiveTour resources | @CaLoVM |
| `9d95082` | Feat | Tour Monitoring | Add ActiveTour command and query services for create, update, and delete operations | @CaLoVM |
| `2c33f15` | Feat | Safety and Incident Management | feat: add detailed documentation for UpdateIncidentResource parameters | @AleDusty |
| `af157bc` | Feat | Safety and Incident Management | feat: add detailed documentation for SafetyMonitoringController endpoints | @AleDusty |
| `c059112` | Feat | Safety and Incident Management | feat: enhance IncidentsController with detailed documentation for incident management endpoints | @AleDusty |
| `71bbce3` | Feat | Safety and Incident Management | feat: add SafetyMonitoringController for managing safety monitoring and locations CRUD operations | @AleDusty |
| `d97ca14` | Feat | Safety and Incident Management | feat: add IncidentsController for managing incident CRUD operations | @AleDusty |
| `22665d6` | Feat | Safety and Incident Management | feat: add IncidentRepositoryAdapter for incident data access | @AleDusty |

---

#### *5.2.3.5. Execution Evidence for Sprint Review*

Durante el tercer Sprint, la validación de la solución se estructuró a través de la ejecución integrada de los tres productos de software que componen la plataforma TourMate: la Landing Page institucional, la Web Application (Frontend Angular) y los Web Services RESTful con persistencia relacional en PostgreSQL. A continuación, se detallan los resultados y evidencias de ejecución en cada frente tecnológico:

##### 1. Evidencia de Ejecución de la Landing Page
La Landing Page institucional (`tourmate-landing`) fue validada en producción, verificando la carga asíncrona de los reproductores multimedia embebidos para las secciones *About-the-Team* y *About-the-Product*, la correcta navegación entre anclas y la adaptabilidad responsiva en pantallas de escritorio y dispositivos móviles:

*   **Sección About-the-Team:** Reproducción fluida del video institucional y renderizado dinámico de tarjetas de desarrolladores.
*   **Sección About-the-Product:** Despliegue interactivo del modal de video demostrativo y enlaces directos hacia el catálogo comercial de planes.
*   **Internacionalización (i18n):** Conmutación instantánea de textos entre español e inglés sin recarga de página.

Las capturas de ejecución en producción de las secciones integradas *About the Product* y *About the Team* se muestran en la sección *5.2.3.7 Software Deployment Evidence for Sprint Review* (Figuras 5.23 y 5.24).

##### 2. Evidencia de Ejecución de la Web Application (Frontend)
La aplicación web interactiva desarrollada en Angular 19 (`tourmate-web-application`) fue ejecutada en el entorno de pruebas y producción (Firebase Hosting), interactuando con los contratos de datos de la API:

*   **Módulo de Gestión de Tours y Checkpoints:** Creación de tours con itinerarios, waypoints geográficos y asignación de guías líderes.
*   **Módulo de Monitoreo de Expediciones e Incidentes:** Visualización en vivo del estado de expediciones activas y registro de reportes de anomalías en campo.
*   **Módulo de Suscripciones y Pagos:** Selección interactiva de planes de agencia, simulación de pasarela de pago y generación de recibo digital.
*   **Módulo de Reseñas y Perfiles:** Registro de calificaciones por estrellas, comentarios colaborativos y panel de administración de perfil.

A continuación, se presentan las capturas de pantalla de los módulos funcionales ejecutándose en tiempo real sobre la aplicación web desarrollada en Angular 19:

![Pantalla de Inicio de la Web Application](../assets/images/tourmate-inicio.jpeg)
*Figura 5.14. Pantalla principal y panel de control de la Web Application TourMate en producción.*

![Gestión de Tours y Expediciones](../assets/images/tourmate-gestion-tours.jpeg)
*Figura 5.15. Módulo de Gestión de Tours: creación de itinerarios, waypoints geográficos y asignación operativa.*

![Monitoreo en Tiempo Real de Expediciones](../assets/images/tourmate-monitoreo.jpeg)
*Figura 5.16. Módulo de Monitoreo: telemetría en vivo, seguimiento de expediciones activas y geolocalización.*

![Monitoreo de Seguridad e Incidentes](../assets/images/tourmate-incidentes.jpeg)
*Figura 5.17. Módulo de Seguridad: registro de incidentes, niveles de severidad y protocolos de contingencia.*

![Gestión de Suscripciones y Facturación](../assets/images/tourmate-facturacion.jpeg)
*Figura 5.18. Módulo de Suscripciones: selección de planes de agencia, simulación de facturación y estados transaccionales.*

![Reseñas y Calificaciones de Tours](../assets/images/tourmate-comentarios.jpeg)
*Figura 5.19. Módulo de Feedback: valoraciones por estrellas y testimonios de usuarios en la plataforma.*

##### 3. Evidencia de Ejecución de Web Services y Base de Datos (Backend Spring Boot & PostgreSQL)
Para certificar el correcto funcionamiento de la arquitectura backend bajo DDD y CQRS, se ejecutó un protocolo de pruebas sobre los controladores REST y el motor de persistencia relacional:

*   **Persistencia Relacional (PostgreSQL en Render):** Verificación de la inicialización de esquemas mediante Hibernate JPA (`ddl-auto=update`), creación de llaves foráneas y ejecución de seeders de catálogo (`plans`, `roles`, `users`).
*   **Peticiones REST POST (Creación de Recursos):** Verificación de respuestas con código de estado HTTP `201 Created` y payload serializado en JSON.
*   **Peticiones REST GET (Consulta y Listado):** Verificación de respuestas con código de estado HTTP `200 OK` retornando colecciones de entidades y Value Objects.

**Persistencia en Base de Datos PostgreSQL:**

*A continuación, se documenta la estructura de tablas relacionales generadas y pobladas automáticamente durante la inicialización de la plataforma:*

![Tablas de Base de Datos PostgreSQL](../assets/images/sprint3-database-evidence.png)
*Figura 5.14. Esquema de tablas generadas por JPA/Hibernate en la base de datos PostgreSQL `tour_mate`.*

**Ejecución de Petición HTTP POST (Creación Exitosa):**

*A continuación, se presentan las capturas de peticiones REST ejecutadas de forma satisfactoria sobre los controladores de la plataforma:*

![Ejecución de Petición REST - Creación Exitosa](../assets/images/sprint3-postman-execution-1.png)
*Figura 5.15. Ejecución de petición HTTP POST devolviendo código de estado 201 Created con el DTO serializado en JSON.*

**Ejecución de Petición HTTP GET (Consulta de Recursos):**

![Ejecución de Petición REST - Consulta de Recursos](../assets/images/sprint3-postman-execution-2.png)
*Figura 5.16. Ejecución de petición HTTP GET devolviendo código de estado 200 OK con el listado de recursos persistidos.*

##### 4. Video de Demostración y Ejecución del Sprint 3
Siguiendo los lineamientos de evaluación del Sprint Review, se estableció el registro audiovisual técnico demostrando la operatividad integrada de los tres productos (Landing Page, Web Application y Backend RESTful con PostgreSQL):

**Sprint 3 Live Demonstration Video:** [TourMate – About the Product (OneDrive)](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202323010_upc_edu_pe/IQAPtJVrqwuGTZCCC9fHlhMBARrVqF87HanSRUyzDOXRLus?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=IhZXfd) — https://upcedupe-my.sharepoint.com/:v:/g/personal/u202323010_upc_edu_pe/IQAPtJVrqwuGTZCCC9fHlhMBARrVqF87HanSRUyzDOXRLus?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=IhZXfd

---

#### *5.2.3.6. Services Documentation Evidence for Sprint Review*

El backend de TourMate cuenta con documentación interactiva estandarizada bajo la especificación **OpenAPI 3.1**, generada dinámicamente mediante la dependencia `springdoc-openapi-starter-webmvc-ui` y desplegada públicamente en la nube en el entorno de producción de Render:  
**URL de Swagger UI en Producción:** [https://tourmate-platform.onrender.com/swagger-ui/index.html#](https://tourmate-platform.onrender.com/swagger-ui/index.html#)

##### Características Clave de la Documentación OpenAPI Implementada:

* **Categorización por Bounded Contexts y Controladores:** Los controladores REST están etiquetados mediante la anotación `@Tag` (`Users`, `Tokens`, `Incidents`, `Plans`, `ActiveTours`, `Payments`, `Reviews`, `Comments`, `Safety Monitoring`, `Roles`, `Subscriptions`, `Tours`), agrupando lógicamente las operaciones del sistema.
* **Especificación de Contratos de Datos (Schemas / DTOs):** Cada DTO de entrada (*Request*) y salida (*Response*) está tipado con `@Schema`, documentando tipos de datos, ejemplos representativos (`example`) y restricciones de obligatoriedad (`requiredMode`).
* **Códigos de Estado HTTP Documentados:** Se documentan explícitamente los códigos de respuesta esperados mediante `@ApiResponses` y `@ApiResponse` (`200 OK`, `201 Created`, `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`).
* **Seguridad y Autorización:** Se incorpora el esquema de seguridad global `bearerAuth` (`@SecurityRequirement(name = "bearerAuth")`), indicando qué endpoints exigen cabeceras HTTP `Authorization: Bearer <token_jwt>` para su consumo.

##### Catálogo de Servicios RESTful y Endpoints Desplegados en Producción:

A continuación, se documenta la totalidad de los controladores y endpoints interactivos expuestos en Swagger UI en el servicio activo en la nube:

**1. Vista Panorámica General de la Plataforma y Autenticación:**  
Muestra la cabecera del servicio, especificación OpenAPI 3.1, configuración del servidor en la nube y los endpoints iniciales de gestión de usuarios (`Users`) y generación de tokens de autenticación (`Tokens`).

![Vista Panorámica de Swagger UI en Producción](../assets/images/sprint3-swagger-ui-overview.png)
*Figura 5.17. Vista general de la especificación OpenAPI 3.1 y cabecera de TourMate Platform en Render.*

**2. Endpoints de Usuarios, Tokens e Incidentes:**  
Endpoints para registro y consulta de usuarios (`Users`), autenticación de credenciales (`Tokens`) y gestión completa de incidentes de seguridad en campo (`Incidents`).

![Endpoints de Usuarios, Tokens e Incidentes](../assets/images/sprint3-swagger-users-incidents.png)
*Figura 5.18. Endpoints interactivos documentados para Users, Tokens e Incident Management.*

**3. Endpoints de Planes Comerciales y Monitoreo de Expediciones:**  
Endpoints CRUD para el catálogo de planes de suscripción de agencias (`Plans`) y administración del ciclo de vida de expediciones activas (`ActiveTours`).

![Endpoints de Planes y Expediciones Activas](../assets/images/sprint3-swagger-plans-activetours.png)
*Figura 5.19. Endpoints interactivos documentados para Plans y Active Tours.*

**4. Endpoints de Transacciones de Pago, Reseñas y Comentarios:**  
Endpoints para el libro mayor de pagos de agencias (`Payments`), calificación de experiencias turísticas (`Reviews`) y comentarios colaborativos (`Comments`).

![Endpoints de Pagos, Reseñas y Comentarios](../assets/images/sprint3-swagger-payments-reviews.png)
*Figura 5.20. Endpoints interactivos documentados para Payments, Reviews y Comments.*

**5. Endpoints de Telemetría de Seguridad, Roles, Suscripciones y Tours:**  
Endpoints para ingesta de coordenadas y telemetría (`Safety Monitoring`), asignación de roles IAM (`Roles`), ciclo de vida y cancelación de suscripciones (`Subscriptions`) y catálogo principal de tours (`Tours`).

![Endpoints de Seguridad, Roles, Suscripciones y Tours](../assets/images/sprint3-swagger-subscriptions-tours.png)
*Figura 5.21. Endpoints interactivos documentados para Safety Monitoring, Roles, Subscriptions y Tour Management.*

---

#### *5.2.3.7. Software Deployment Evidence for Sprint Review*

Durante este tercer Sprint, el proceso de despliegue (Deployment) marcó un hito fundamental para el proyecto con la puesta en producción de nuestra primera versión real del Web Service y su respectiva base de datos relacional. Además, se dio continuidad a los despliegues de la Landing Page y la Web Application, aplicando un enfoque de entrega continua e iterativa para integrar las correcciones solicitadas por el docente y la nueva lógica de negocio. A continuación, se detallan las actividades, configuraciones en los proveedores de nube y los procesos realizados para cada uno de los productos de software.

##### Tabla Resumen de Despliegue de la Plataforma TourMate

A fin de facilitar la evaluación de los entregables y garantizar el acceso directo a los servicios en producción, se consolida la siguiente matriz con las URLs públicas de despliegue y repositorios asociados:

| Componente | Entorno / Plataforma | URL de Producción | Repositorio GitHub | Estado |
| :--- | :--- | :--- | :--- | :---: |
| **Landing Page** | GitHub Pages / Hosting | https://axiom-daos.github.io/tourmate-landing/ | [axiom-daos/tourmate-landing](https://github.com/axiom-daos/tourmate-landing) — https://github.com/axiom-daos/tourmate-landing | *Desplegado* |
| **Frontend Web Application** | Firebase Hosting / Cloud | https://tourmate-e66ff.web.app/home | [axiom-daos/tourmate-web-application](https://github.com/axiom-daos/tourmate-web-application) — https://github.com/axiom-daos/tourmate-web-application | *Desplegado* |
| **Backend RESTful API & Swagger UI** | Render Cloud Services | https://tourmate-platform.onrender.com/swagger-ui/index.html# | [axiom-daos/tourmate-platform](https://github.com/axiom-daos/tourmate-platform) — https://github.com/axiom-daos/tourmate-platform | *Desplegado* |

##### Credenciales de Acceso para Evaluación (Cuentas Demo)

A continuación, se proporcionan las cuentas de demostración configuradas para la evaluación de los diferentes roles del sistema, tanto en el consumo directo de la API RESTful (a través de Swagger UI) como en la interacción de las interfaces de usuario:

| Rol de Usuario | Entorno de Aplicación | Usuario / Correo Electrónico | Contraseña de Prueba | Alcance y Flujo de Evaluación |
| :--- | :--- | :--- | :--- | :--- |
| **Administrador del Sistema (`ROLE_ADMIN`)** | Frontend Web & Backend API | `demo.admin@tourmate.pe` | `SecurePass123!` | Acceso a métricas globales, catálogos y auditoría transversal del sistema. |
| **Dueño de Agencia (`ROLE_AGENCY_OWNER`)** | Frontend Web & Backend API | `demo.agency@tourmate.pe` | `SecurePass123!` | Gestión completa de suscripciones, planes comerciales y catálogo de tours. |
| **Guía de Expedición (`ROLE_TOUR_GUIDE`)** | Frontend Web & Backend API | `demo.guide@tourmate.pe` | `SecurePass123!` | Monitoreo en tiempo real de expediciones, telemetría y alertas de incidentes. |
| **Turista / Cliente (`ROLE_USER`)** | Frontend Web & Backend API | `demo.tourist@tourmate.pe` | `SecurePass123!` | Exploración paramétrica de tours, checkout simulado y registro de reseñas. |

##### Detalle de Despliegue por Componente:

#### 1. Landing Page (GitHub Pages)
Nuestra Landing Page ya se encontraba configurada y desplegada en GitHub Pages desde el primer sprint. Para esta tercera iteración, los trabajos se centraron en aplicar las mejoras recomendadas por el docente y en la integración de los videos promocionales y explicativos: *"About the Product"* y *"About the Team"*.

**Proceso de Despliegue:**
Dado que la integración continua (CI/CD) ya estaba configurada nativamente con el repositorio, no fue necesario realizar configuraciones adicionales en la nube. El despliegue de esta nueva versión fue completamente automático:
1.  Se integraron los cambios y nuevos recursos multimedia en la rama de desarrollo.
2.  Se realizó el *Merge* hacia la rama `main`.
3.  GitHub Actions detectó los cambios y disparó automáticamente el *build* y despliegue del sitio estático.

![Despliegue de Landing Page con GitHub Actions](../assets/images/landing-deploy-3.png)
*Figura 5.22. Flujo de despliegue automatizado de la Landing Page mediante GitHub Actions.*

![Sección About the Product en Landing Page](../assets/images/landing-ap.png)
*Figura 5.23. Sección integrada About the Product en la Landing Page con reproductor de video.*

![Sección About the Team en Landing Page](../assets/images/landing-at.png)
*Figura 5.24. Sección integrada About the Team en la Landing Page con perfil del equipo.*

URL: [https://axiom-daos.github.io/tourmate-landing/](https://axiom-daos.github.io/tourmate-landing/)

#### 2. Web Application - Frontend (Firebase Hosting)
La aplicación web interactiva (Frontend desarrollado en Angular) ya contaba con su infraestructura configurada en Firebase Hosting desde el Sprint 2. En este ciclo, se implementó la lógica de negocio restante y se aplicaron mejoras de usabilidad (UI/UX) basadas en el feedback del docente.

**Proceso de Despliegue:**
Al tratarse de una actualización sobre un servicio ya aprovisionado, el despliegue consistió en la compilación local optimizada y la subida de los nuevos artefactos mediante la interfaz de línea de comandos (CLI) de Firebase:
1.  **Build:** Se compiló el proyecto para producción ejecutando `ng build`, generando los archivos estáticos optimizados en la carpeta `dist`.
2.  **Deploy:** Se ejecutó el comando `firebase deploy --only hosting` para subir la nueva versión a los servidores de Google.

![Compilación de Producción en Angular CLI](../assets/images/web-build-2.png)
*Figura 5.25. Compilación y optimización de producción de la Web Application mediante Angular CLI.*

![Despliegue en Firebase Hosting](../assets/images/web-deploy-2.png)
*Figura 5.26. Despliegue exitoso del frontend distribuido en los servidores de Firebase Hosting.*

![Interfaz de Web Application Desplegada](../assets/images/web-sprint3.png)
*Figura 5.27. Interfaz funcional de la Web Application desplegada en producción sobre Firebase Hosting.*

URL: [https://tourmate-e66ff.web.app/home](https://tourmate-e66ff.web.app/home)


#### 3. Web Services y Base de Datos (Render)
Para el despliegue del backend real y la base de datos relacional de TourMate se utilizó la plataforma en la nube **Render**, aprovisionando tanto la instancia de PostgreSQL como el servicio web RESTful desarrollado en Spring Boot 3 con Java 21.

**Paso 1: Despliegue de la Base de Datos (PostgreSQL)**
1. En el dashboard de Render se creó un nuevo servicio seleccionando **New > PostgreSQL** dentro del proyecto TourMate.
2. Se asignó como nombre de base de datos `tour_mate` y un usuario administrador, seleccionando la región de Oregon con PostgreSQL versión 16.
3. Una vez aprovisionada la instancia, Render generó la cadena de conexión interna (`Internal Database URL`) con soporte SSL activo (`sslmode=require`), utilizada para enlazar el backend de forma segura y sin exponer credenciales en la red pública.

![Instancia de Base de Datos PostgreSQL en Render](../assets/images/tourmate-db-render.png)
*Figura 5.28. Aprovisionamiento e instancia de base de datos PostgreSQL `tour_mate` en Render.*

**Paso 2: Despliegue del Web Service (Backend Spring Boot)**
1. Se seleccionó **New > Web Service** y se vinculó directamente el repositorio de GitHub `axiom-daos/tourmate-platform`.
2. Se configuraron los comandos de construcción y arranque de la aplicación:
   * **Build Command:** `mvn clean package -DskipTests` (compila el proyecto y empaqueta el artefacto `.jar`).
   * **Start Command:** `java -jar target/tourmate-platform-0.0.1-SNAPSHOT.jar` (inicia el servicio web en el puerto configurado).
3. **Variables de Entorno (Environment Variables):** Se inyectaron en el panel de Render las variables necesarias para la conexión y seguridad:
   * `DATABASE_URL`: Cadena de conexión JDBC hacia la instancia PostgreSQL aprovisionada en el Paso 1.
   * `DATABASE_USER` y `DATABASE_PASSWORD`: Credenciales de acceso a la base de datos.
   * `PORT`: Puerto de escucha del servicio (`8092`), mapeado automáticamente al dominio HTTPS de Render.
   * `JWT_SECRET`: Clave secreta para la firma y validación de tokens de autenticación.
4. Render ejecutó el despliegue continuo mediante build automático, asignando el dominio seguro con certificado SSL: `https://tourmate-platform.onrender.com`.

![Configuración de Variables de Entorno en Render](../assets/images/render-enviroment.png)
*Figura 5.29. Variables de entorno configuradas para la conexión a base de datos y puertos en Render.*

![Despliegue y Build Exitoso del Web Service](../assets/images/render-deploy.png)
*Figura 5.30. Log de construcción y despliegue exitoso del servicio backend en Render.*

![Verificación de Swagger UI en Producción](../assets/images/web-services-swagger.png)
*Figura 5.31. Verificación de la disponibilidad de la API y Swagger UI en el dominio de producción.*

URL: [https://tourmate-platform.onrender.com/swagger-ui/index.html#](https://tourmate-platform.onrender.com/swagger-ui/index.html#)

---

#### *5.2.3.8. Team Collaboration Insights during Sprint*

Durante el Sprint 3, el equipo mantuvo una participación activa y coordinada a través de la organización de GitHub `axiom-daos`. A continuación, se presenta el análisis de las métricas de colaboración y contribución por cada repositorio del proyecto:

##### 1. Repositorio Landing Page (`tourmate-landing`)
La actividad en la página de aterrizaje se concentró en la integración de los videos institucionales (*About-the-Team* y *About-the-Product*), la adaptación responsiva para dispositivos móviles y la actualización de los textos de la propuesta de valor. La gráfica refleja commits organizados y revisiones puntuales que permitieron desplegar las mejoras de forma continua vía GitHub Pages.

![Métricas de Colaboración - Landing Page Sprint 3](../assets/images/landing-sprint3.png)
*Figura 5.32. Registro de actividad y frecuencia de commits en el repositorio de la Landing Page.*

##### 2. Repositorio Frontend (`tourmate-web-application`)
El desarrollo de la aplicación web en Angular reflejó un ritmo constante de trabajo para culminar la lógica de negocio pendiente. Las gráficas de *Pulse* y *Contributors* evidencian una distribución equilibrada de tareas entre los desarrolladores para los módulos de suscripciones, monitoreo de expediciones, reporte de incidentes y reseñas, integrando las ramas de características mediante Pull Requests hacia la rama `develop`.

![Métricas de Actividad - Web Application Sprint 3](../assets/images/web-sprint3-1.png)
*Figura 5.33. Frecuencia y ritmo de contribuciones en la aplicación web durante el Sprint 3.*

![Contribuciones por Desarrollador - Web Application](../assets/images/web-sprint3-2.png)
*Figura 5.34. Distribución de commits y aportes de código por integrante en el frontend.*

##### 3. Repositorio Backend (`tourmate-platform`)
El repositorio del Web Service en Spring Boot registró la mayor densidad de actividad técnica del sprint. Los picos de contribución corresponden a la estructuración de la arquitectura DDD por capas (controladores REST, servicios de aplicación, agregados del dominio y adaptadores de persistencia JPA). Las métricas confirman la participación colaborativa de los integrantes en la implementación de sus respectivos Bounded Contexts y la preparación del despliegue en Render.

![Métricas de Actividad - Web Service Sprint 3](../assets/images/back-sprint3-1.png)
*Figura 5.35. Frecuencia de commits y picos de desarrollo en la API RESTful durante el Sprint 3.*

![Contribuciones por Desarrollador - Web Service](../assets/images/back-sprint3-2.png)
*Figura 5.36. Registro de aportes y líneas de código por desarrollador en el backend.*

## Sprint 4
### 5.2.4. Sprint 4

#### *5.2.4.1. Sprint Planning 4*

Para el desarrollo del cuarto Sprint, el esfuerzo del equipo se concentró en consolidar la seguridad transversal, el desacoplamiento entre contextos y la lógica de negocio completa de la plataforma TourMate tanto en el Backend (`tourmate-platform`, Spring Boot 4.1.1 / Java 27) como en el Frontend (`tourmate-web-application`, Angular 22). En concreto, se completó el *Bounded Context* de **Identity & Access Management (IAM)** con autenticación JWT, control de acceso basado en roles (*RBAC* / Route Guards), recuperación y restablecimiento de contraseñas y fachada `IamContextFacade`; se implementaron **Anti-Corruption Layers (ACL)** bidireccionales en todos los *Bounded Contexts* (`ProfilesExternalIamService`, `ProfilesContextFacade`, `ExternalIamService`, `TourManagementContextFacade`, `ExternalTourManagementService`, `SubscriptionsContextFacade` y `ReviewEligibilityService`); y se incorporaron **Domain Events y Event Handlers** (`PaymentCompletedEvent`, `TourCreatedEvent`, `TourDeletedEvent` con eliminación en cascada de programaciones, `TourScheduleCreatedEvent`, eventos de ciclo de vida de `TourExecution` y publicación de eventos desde `IncidentRepositoryAdapter`), respaldados por pruebas unitarias automatizadas con JUnit 5 y Jasmine/Karma.

| **Sprint #** | 4 |
| --- |------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Sprint Planning Background** | |
| **Date** | 2026-11-16 |
| **Time** | 4:00 PM |
| **Location** | Reunión virtual |
| **Prepared By** | Giancarlo Verastigue Martinez |
| **Attendees** | Giancarlo Verastigue Martinez, Matias Carrillo Acho, Frank Anthony Huingo Tello, Manuel Alejandro Molina Vasquez, Tony Jhunior Quispe Palomino |
| **Sprint n – 1 Review Summary** | Se desplegó la primera versión productiva del Web Service RESTful en Render con PostgreSQL, documentación OpenAPI 3.1 en Swagger UI, aplicación web Angular en Firebase Hosting y Landing Page multimedia en GitHub Pages. |
| **Sprint n – 1 Retrospective Summary** | El equipo identificó la necesidad de desacoplar las llamadas entre *Bounded Contexts* mediante fachadas ACL y eventos de dominio, reforzar la autorización por roles en todos los módulos y respaldar las reglas críticas con pruebas unitarias automatizadas. |
| **Sprint Goal & User Stories** | |
| **Sprint 4 Goal** | Our focus is on implementing Identity & Access Management (IAM), cross-context Anti-Corruption Layers (ACL), Domain Events, and complete business rules across all Bounded Contexts in both Backend and Frontend. This will be confirmed when role-based guards, cross-context integrations, event handlers, and automated unit tests are verified in production. |
| **Sprint 4 Velocity** | 135 Story Points (Velocidad estimada sumando las historias de IAM, cierre de reglas de negocio Core Business, ACLs entre contextos, eventos de dominio y pruebas automatizadas). |
| **Sum of Story Points** | 135 |

#### *5.2.4.2. Aspect Leaders and Collaborators*

A continuación se detalla la matriz de liderazgo y colaboración (LACX) para el cuarto Sprint, alineada con los cuatro frentes técnicos del ciclo: **IAM, Profiles & Monitoring Events**, **Tour Management ACL & Events**, **Subscriptions ACL, Events & Tests**, y **Safety RBAC & Reviews ACL**.

| Team Member (Last Name, First Name) | GitHub Username | IAM, Profiles & Monitoring Events | Tour Management ACL & Events | Subscriptions ACL, Events & Tests | Safety RBAC & Reviews ACL |
|-------------------------------------|-----------------|:---------------------------------:|:----------------------------:|:---------------------------------:|:-------------------------:|
| Verastigue Martinez, Giancarlo      | @CaLoVM         | L                                 | C                            | C                                 | C                         |
| Carrillo Acho, Matias               | @lonybreux      | C                                 | L                            | C                                 | C                         |
| Huingo Tello, Frank Anthony         | @Franz2308      | C                                 | C                            | L                                 | C                         |
| Molina Vasquez, Manuel Alejandro    | @AleDusty       | C                                 | C                            | C                                 | L                         |
| Quispe Palomino, Tony Jhunior       | @GonzJunior18p  | C                                 | C                            | C                                 | L                         |

#### *5.2.4.3. Sprint Backlog 4*

El objetivo principal del cuarto Sprint es completar la seguridad basada en identidad (IAM), la integración desacoplada entre los distintos *Bounded Contexts* mediante capas anticorrupción (ACL) y eventos de dominio reactivos, y las reglas de negocio avanzadas junto con su cobertura de pruebas unitarias. Las *User Stories* y *Technical Stories* planificadas del Product Backlog se desglosan en tareas de ingeniería (`TS-Ixx.x` para IAM/Seguridad, `TS-Bxx.x` para Backend/ACLs/Eventos y `TS-Fxx.x` para Frontend/Guards/Tests) asignadas equitativamente a los cinco integrantes del equipo.

**Trello link:** [https://trello.com/b/XQHgOelg/tourmate-sprint-4](https://trello.com/b/XQHgOelg/tourmate-sprint-4)

![Sprint Backlog 4](../assets/images/s4-sprint-backlog.jpg)
*Figura 5.37. Vista panorámica del Sprint Backlog 4 en Trello reflejando las 36 tareas completadas en Done y flujo Scrum.*

| User Story Id | User Story Title | Work-Item / Task Id | Work-Item / Task Title | Description | Estimation (Hours) | Assigned To | Status |
| --- | --- | --- | --- | --- | :---: | --- | :---: |
| US01 | Registro de turista | TS-I01.1 | Endpoint y comando `SignUpCommand` con roles | Implementar el registro de usuarios con hashing BCrypt y asignación de roles en `UsersController` e `IamContextFacade`. | 3 | @CaLoVM | Done |
| US01 | Registro de turista | TS-I01.2 | Vista y flujo de registro en Frontend | Desarrollar el componente de registro (`SignUp`) integrado con `IamStore` y creación automática de perfil. | 3 | @CaLoVM | Done |
| US02 | Registro de administrador de agencia | TS-I02.1 | Seeder inicial de roles y credenciales demo | Configurar `ApplicationReadyEventHandler` y `SeedRolesCommand` para inicializar los 4 roles (`ROLE_ADMIN`, `ROLE_AGENCY_OWNER`, `ROLE_TOUR_GUIDE`, `ROLE_USER`). | 3 | @CaLoVM | Done |
| US02 | Registro de administrador de agencia | TS-I02.2 | Integración ACL Profiles-IAM | Implementar `ProfilesExternalIamService` para verificar existencia y resolver `UserId` desde IAM al registrar perfiles de agencia y usuario. | 2 | @CaLoVM | Done |
| US03 | Inicio de sesión | TS-I03.1 | Autenticación JWT (`TokensController`) | Implementar emisión y validación de tokens Bearer JWT (`BearerTokenService`, `BearerAuthorizationRequestFilter`) y configuración de rutas en `WebSecurityConfiguration`. | 4 | @CaLoVM | Done |
| US03 | Inicio de sesión | TS-I03.2 | Interceptor HTTP y Guards de ruta por rol | Integrar `authenticationInterceptor` y `monitoringRoleGuard` / `subscriptionRoleGuard` en Angular para filtrar vistas y adjuntar el token JWT. | 3 | @Franz2308 | Done |
| US04 | Recuperación de contraseña | TS-I04.1 | Endpoints de restablecimiento de contraseña | Exponer `POST/PUT /api/v1/users/reset-password` y `ResetUserPasswordCommand` con `UserId` Value Object en el módulo IAM. | 3 | @CaLoVM | Done |
| US04 | Recuperación de contraseña | TS-I04.2 | Formulario de recuperación en Angular | Implementar la vista y feedback interactivo de recuperación y restablecimiento de credenciales en IAM Frontend. | 2 | @CaLoVM | Done |
| US06 | Cambio de contraseña | TS-I06.1 | Actualización segura de credenciales | Exponer `PUT /api/v1/users/{userId}/password` y `POST /api/v1/users/reset-all-passwords` validando codificación BCrypt. | 2 | @CaLoVM | Done |
| TS01 | Endpoint de registro y autenticación | TS-I00.1 | Extensión de `IamContextFacade` (`existsUserById`) | Incorporar `existsUserById` en la fachada ACL de IAM para permitir validaciones desacopladas desde otros contextos. | 2 | @lonybreux | Done |
| TS01 | Endpoint de registro y autenticación | TS-I00.2 | Recarga reactiva de sesión IAM y pruebas | Sincronizar `SubscriptionStore` ante cambios de sesión IAM y añadir pruebas unitarias para guards y checkout en Angular. | 3 | @Franz2308 | Done |
| US13 | Asignar turistas a un tour | TS-B13.3 | Validación de usuario vía ACL `ExternalIamService` | Implementar `ExternalIamService` en `tour_management` consumiendo `IamContextFacade` para validar turistas/usuarios antes de asignarlos. | 3 | @lonybreux | Done |
| US13 | Asignar turistas a un tour | TS-F13.3 | Gestión UI de participantes en programaciones | Desarrollar `ParticipantForm`, `ParticipantList`, assembler y store en Angular para inscribir participantes a un `TourSchedule`. | 4 | @lonybreux | Done |
| US14 | Desasignar turista de un tour | TS-B14.3 | Eventos `TourDeletedEvent` y cascada de horarios | Implementar `TourDeletedEventHandler` y `DeleteAllTourSchedulesCommand` para limpiar horarios asociados al eliminar un tour. | 4 | @lonybreux | Done |
| US15 | Confirmar asistencia | TS-B15.3 | Ciclo de vida de `TourSchedule` y Check-in | Implementar comandos `OpenTourSchedule`, `CloseTourSchedule`, `AddParticipantToTourSchedule` y check-in en `TourExecutionsController`. | 3 | @lonybreux | Done |
| US18 | Consultar tours de la agencia | TS-B18.1 | Fachada ACL `TourManagementContextFacade` | Exponer `countActiveToursByAgencyId` y corregir consultas `@Transactional(readOnly = true)` + `@EntityGraph` en tours y horarios. | 3 | @Franz2308 | Done |
| US18 | Consultar tours de la agencia | TS-B18.2 | Publicación y disponibilidad de tours + Checkpoints | Implementar `PublishTourCommand`, `MakeTourUnavailableCommand`, `DeleteCheckpointCommand` y eventos `TourCreatedEvent` / `TourScheduleCreatedEvent`. | 4 | @lonybreux | Done |
| TS02 | Endpoint de gestión de tours | TS-B02.3 | Endpoints de Agencias, Guías y Checkpoints UI | Exponer `AgenciesController` y `TourGuidesController` en backend e integrar vistas CRUD de checkpoints en Angular. | 4 | @CaLoVM | Done |
| US19 | Iniciar expedición | TS-B19.3 | Comandos de ejecución y evento `TourStarted` | Implementar `TourExecutionsController` (`start`, `pause`, `resume`) emitiendo eventos de dominio capturados por `TourExecutionEventHandler`. | 4 | @CaLoVM | Done |
| US24 | Registrar checkpoint manual | TS-B24.1 | Evento `CheckpointReached` y cálculo de retraso | Implementar el endpoint `POST /{id}/checkpoints/{checkpointId}/reach` publicando `CheckpointReached` vía `@TransactionalEventListener`. | 3 | @CaLoVM | Done |
| US28 | Finalizar expedición | TS-B28.3 | Eventos `TourCompleted` / `TourAborted` y resumen | Implementar cierre/aborto de expedición con generación de resumen en vivo, timeline y pruebas unitarias de `TourExecution`. | 4 | @CaLoVM | Done |
| US29 | Monitorear ubicación de turistas | TS-B29.3 | Regla de conflicto diario de guía y vistas en vivo | Validar que un guía no tenga múltiples expediciones el mismo día y desarrollar vistas `GuideCurrentTour` y `AdminMonitoringDashboard`. | 4 | @CaLoVM | Done |
| US30 | Consultar estado general del grupo | TS-B30.3 | ACL `ProfilesContextFacade` en monitoreo | Consultar nombres completos de participantes desde `ProfilesContextFacade` dentro de `TourExecutionQueryServiceImpl`. | 3 | @CaLoVM | Done |
| TS03 | Endpoint de gestión de expediciones | TS-B03.3 | Endpoints `GuideMonitoring` y `TouristMonitoring` | Exponer `/api/v1/guides/me/current-tour` y `/api/v1/tourists/me/tour-progress` para seguimiento específico por rol. | 3 | @CaLoVM | Done |
| TS04 | Endpoint de monitoreo de ubicación | TS-B04.3 | Control de acceso por rol en `SafetyMonitoring` | Integrar `SafetyAccessPolicyService`, `SafetyAccessContextResolver` y `SafetyActorRole` para filtrar ubicaciones por alcance del actor. | 4 | @AleDusty | Done |
| US31 | Recibir alertas por anomalías | TS-B31.1 | Ciclo de vida de alertas (`SafetyAlertsController`) | Implementar `SafetyAlertsController` con transiciones `ACTIVE`, `ACKNOWLEDGED` y `RESOLVED` más evaluador `SafetyAlertEvaluator`. | 4 | @AleDusty | Done |
| US33 | Reportar incidente | TS-B33.3 | Publicación de eventos en `IncidentRepositoryAdapter` | Integrar `DomainEventPublisher.publishAndClearEvents` en la persistencia de `Incident` y emitir `IncidentReported` / `SosTriggered`. | 4 | @AleDusty | Done |
| US34 | Reportar incidente desde el rol guía | TS-F34.3 | Control RBAC en UI de incidentes y dashboard | Implementar contexto `safety-role` con decodificación JWT en Angular para habilitar acciones según rol (`GUIDE`, `AGENCY_OWNER`, `ADMIN`). | 3 | @AleDusty | Done |
| US35 | Recibir datos biométricos del wearable | TS-B35.1 | Gestión de telemetría y wearables REST | Exponer `TelemetryAndWearablesController` (`/api/v1/telemetry` y `/api/v1/wearables`) con persistencia JPA y soporte UI en `SafetyDashboard`. | 3 | @AleDusty | Done |
| US37 | Exportar reportes de expedición | TS-B37.1 | Snapshot y exportación CSV de seguridad | Implementar `SafetyMonitoringSummaryController` (`/summary/{expeditionId}` y `/export/{expeditionId}.csv`). | 3 | @AleDusty | Done |
| TS05 | Endpoint de gestión de incidentes | TS-B05.1 | Manejador de excepciones y UUID en `IncidentsController` | Añadir identificador `UUID`, validación estricta de DTOs y `SafetyAccessExceptionHandler` (`403 Forbidden`) en incidentes. | 3 | @AleDusty | Done |
| TS07 | Endpoint de gestión de alertas | TS-B07.3 | Umbrales configurables `TourMonitoringProperties` | Parametrizar umbrales de riesgo y alertas mediante propiedades de configuración y reglas de escalamiento `RiskLevelChanged`. | 2 | @CaLoVM | Done |
| TS08 | Endpoint de ingesta de telemetría IoT | TS-B08.1 | Integración de registros biométricos en UI | Actualizar tipos opcionales de alertas/wearables y manejo de errores de acceso en `SafetyMonitoringStore`. | 2 | @AleDusty | Done |
| TS10 | Endpoint de exportación de reportes | TS-B10.1 | ACL `ReviewEligibilityService` y estadísticas | Validar mediante ACL hacia `TourExecutionPersistenceRepository` que el turista asistió (`PRESENT`) a un tour `COMPLETED` antes de reseñar, y exponer estadísticas. | 4 | @GonzJunior18p | Done |
| US38 | Gestionar perfil personal | TS-B38.1 | CRUD de perfiles y `ReviewActorResolver` | Implementar `ProfilesController`, resolver de actor en reseñas (`ReviewActorResolver`) y 10 suites de pruebas unitarias JUnit 5 para `Feedback & Reviews`. | 4 | @GonzJunior18p | Done |
| TS09 | Endpoint de perfil y notificaciones | TS-B09.3 | ACL `ExternalTourManagementService` y evento `PaymentCompletedEvent` | Implementar `PaymentCompletedEventHandler` para activar suscripciones tras confirmar pago, validar cuota máxima de tours vía ACL al cambiar de plan y añadir pruebas JUnit 5. | 5 | @Franz2308 | Done |

---

#### *5.2.4.4. Development Evidence for Sprint Review*

Durante el Sprint 4, el equipo consolidó la arquitectura *Domain-Driven Design* (DDD) y *CQRS* mediante la implementación integral de IAM, capas anticorrupción (ACL), eventos de dominio y pruebas unitarias bajo GitFlow y *Conventional Commits*. Cabe precisar que la Landing Page institucional (`tourmate-landing`) completó su alcance funcional en el Sprint 3 (`b720e37`), por lo que toda la actividad de ingeniería del Sprint 4 se centró en los repositorios de la aplicación web (`tourmate-web-application`) y del servicio backend (`tourmate-platform`).

##### 1. Repositorio Frontend: `tourmate-web-application`

*Trazabilidad de desarrollo en Angular 22 cubriendo el módulo IAM (autenticación, recuperación de contraseñas, interceptor JWT), Route Guards por rol, lógica de negocio avanzada y pruebas unitarias en Karma/Jasmine.*

| Hash | Tipo | Módulo / Bounded Context | Descripción del Commit | Autor |
| :--- | :---: | :--- | :--- | :---: |
| `3351dc6` | Merge | Subscriptions & Payment Management | merge(feature/subscriptions-and-payment-management): integrate reactive session reload and tests | `@Franz2308` |
| `05029c5` | Test | Subscriptions & Payment Management | test(subscriptions): add unit tests for reactive session reload, checkout, plan-change and cancel | `@Franz2308` |
| `9bece3f` | Fix | Subscriptions & IAM | fix(subscriptions): reload subscription state reactively on IAM session changes | `@Franz2308` |
| `38902fa` | Feat | Core / API Endpoints | feat(api-endpoints): update API base URLs for agencies, participants, tour guides, and tour schedules | `@CaLoVM` |
| `bbd0f90` | Merge | Tour Management | Merge branch 'feature/tour-management' into develop | `@lonybreux` |
| `953999a` | Feat | Tour Management | feat: add buttom navigator to participant form and participant list | `@lonybreux` |
| `77f5815` | Feat | Tour Management | feat(tour-management-store): add function subscription to add a participant | `@lonybreux` |
| `1c46c85` | Feat | Tour Monitoring | feat(tour-monitoring): display tour start time in active tour list | `@CaLoVM` |
| `a4ab568` | Feat | Tour Monitoring | feat(tour-monitoring): add validation for guide assignment on the same day and improve error handling | `@CaLoVM` |
| `0055e3a` | Feat | Tour Management / Shared | feat: add new format error function for backend messages | `@lonybreux` |
| `7fb6c2c` | Feat | Tour Management | feat: add checkpoint list | `@lonybreux` |
| `645b4a5` | Merge | Feedback & Tour Reviews | Merge pull request #14 from axiom-daos/feedback-and-tour-reviews2-business-logic | `@GonzJunior18p` |
| `0d8308b` | Feat | Feedback & Tour Reviews | feat: improve feedback and tour reviews business logic, authentication, statistics and unit tests | `@GonzJunior18p` |
| `d53ec2b` | Feat | Safety Dashboard | feat(safety-dashboard): enhance role-based UI elements and telemetry handling in safety dashboard | `@AleDusty` |
| `794c3b4` | Feat | Safety & Incidents (RBAC) | feat(incident-management): implement role-based access control for incident operations and enhance error handling | `@AleDusty` |
| `4322f3e` | Feat | Safety & IAM | feat(safety-role): implement safety role context with role management and JWT handling | `@AleDusty` |
| `e0f34b6` | Merge | Subscriptions & Payment Management | Merge pull request #13 from axiom-daos/feature/subscriptions-and-payment-management | `@Franz2308` |
| `04da350` | Feat | Subscriptions & IAM | feat(subscriptions): connect store to IAM session and backend confirmation, plan-change, and cancel endpoints | `@Franz2308` |
| `1cfdc49` | Feat | Subscriptions & IAM | feat(subscriptions): add role-based guard and filter sidebar option by agency role | `@Franz2308` |
| `3baa16a` | Feat | IAM | feat(iam): add reset password functionality with user feedback and bulk reset option | `@CaLoVM` |
| `6a186f4` | Feat | IAM | feat(iam): integrate authentication interceptor and enhance IAM routing and UI elements | `@CaLoVM` |
| `c9ba450` | Feat | IAM | feat(iam): implement user authentication and role management with sign-in, sign-up, and password reset functionalities | `@CaLoVM` |
| `f676b85` | Feat | IAM & Role Guards | feat(role-management): implement role-based access control with monitoring role guard and role entity definitions | `@CaLoVM` |
| `9b8facc` | Feat | Profiles | feat(profiles): enhance profile management with CRUD operations and user role handling | `@CaLoVM` |

##### 2. Repositorio Backend: `tourmate-platform`

*Trazabilidad de desarrollo en Spring Boot 4.1.1 (Java 27) evidenciando la implementación transversal de IAM, Anti-Corruption Layers (ACL), Domain Events con `@EventListener` / `@TransactionalEventListener`, reglas de negocio y pruebas unitarias JUnit 5.*

| Hash | Tipo | Módulo / Bounded Context | Descripción del Commit | Autor |
| :--- | :---: | :--- | :--- | :---: |
| `864edc4` | Feat | Tour Management | feat: enhance TourSchedulePersistenceRepository with entity graph support for findAll and findById methods | `@CaLoVM` |
| `acf0870` | Merge | Subscriptions & Tour Management | merge(origin/develop): combine Giancarlo EntityGraph TourRepository fix with TourSchedule & November billing updates | `@Franz2308` |
| `d573c6b` | Feat | Subscriptions & Payment Management | feat(subscriptions): normalize pre-November billing dates to November 2026 on startup | `@Franz2308` |
| `f534bc4` | Fix | Tour Management | fix(tour-management): keep read-only transaction active for tour and schedule queries | `@Franz2308` |
| `392aa1b` | Feat | Tour Management (Events) | feat: add tour management event handlers | `@lonybreux` |
| `477c853` | Feat | Tour Management (Events) | feat: add event publisher in handle functions | `@lonybreux` |
| `2df773f` | Feat | Tour Management (Events) | feat: add tour management domain events | `@lonybreux` |
| `e6fb9d9` | Feat | Profiles (ACL) | feat: rename ExternalIamService to ProfilesExternalIamService and update references in ProfileCommandServiceImpl and tests | `@CaLoVM` |
| `0cb731e` | Merge | Tour Management | Merge branch 'feature/tour-management' into develop | `@lonybreux` |
| `f2f44d7` | Feat | Tour Monitoring | feat: implement business rule to prevent multiple tours for the same guide on the same day and enhance repository methods for tour guide retrieval | `@CaLoVM` |
| `22a9665` | Feat | Profiles & Monitoring (ACL) | feat: add methods to fetch full names by user and profile IDs in ProfilesContextFacade and update TourExecutionQueryServiceImpl to include participant names | `@CaLoVM` |
| `1c9136f` | Merge | Feedback & Tour Reviews | Merge pull request #6 from axiom-daos/feature/feedback-and-tour-reviews | `@GonzJunior18p` |
| `1dc4c73` | Feat | Feedback & Reviews (ACL & Tests) | feat: improve feedback and tour reviews business logic, authorization, eligibility, statistics and unit tests | `@GonzJunior18p` |
| `34f4a7e` | Merge | Safety & Incident Management | Merge branch 'feature/security-and-incident-management-business-logic' into develop | `@AleDusty` |
| `8f8481b` | Feat | Safety & Incident Management | feat(safety): update incident and monitoring logic | `@AleDusty` |
| `1c316e4` | Feat | Safety & Incidents (Events) | feat(incidents): enhance IncidentRepositoryAdapter to publish domain events on save | `@AleDusty` |
| `49c2bc8` | Feat | Safety & Incident Management | feat(incidents): refactor IncidentsController to enhance API documentation and error handling | `@AleDusty` |
| `d044b54` | Merge | Subscriptions & Payment Management | Merge pull request #5 from axiom-daos/feature/subscriptions-and-payment-management | `@Franz2308` |
| `c60115c` | Test | Subscriptions & Payment Management | test(subscriptions): add unit tests for payment events, plan quota ACL, and facades | `@Franz2308` |
| `209084f` | Feat | Subscriptions & Payment Management | feat(subscriptions): expose payment confirmation and plan change endpoints | `@Franz2308` |
| `02cb1b7` | Feat | Subscriptions (ACL & Events) | feat(subscriptions): handle PaymentCompletedEvent and enforce tour quota on plan change | `@Franz2308` |
| `9c9e264` | Feat | Payments (Events) | feat(payments): add payment confirmation lifecycle and PaymentCompletedEvent | `@Franz2308` |
| `2b55be7` | Feat | ACL Facades | feat(acl): expose tour management and subscriptions context facades | `@Franz2308` |
| `54f5815` | Feat | IAM & Tour Monitoring | feat: implement ParticipantStatus entity and update security configuration for password reset endpoints | `@CaLoVM` |
| `239c622` | Feat | IAM | feat: implement user password reset functionality and add UserId value object | `@CaLoVM` |
| `0365dba` | Feat | Tour Monitoring (Events) | feat: add TourMonitoringProperties configuration and events for tour lifecycle management | `@CaLoVM` |
| `2aa6ac7` | Feat | Tour Monitoring (Events) | feat: add TourAborted and TourCompleted events, along with TourExecution repository and command service interfaces | `@CaLoVM` |
| `30d0346` | Feat | Profiles | feat: introduce Profile management with value objects and persistence layers | `@CaLoVM` |
| `7dcc905` | Feat | Tour Management (ACL) | feat: add acl with external iam service in tour management | `@lonybreux` |
| `7f2ba2d` | Feat | IAM (ACL) | feat: add existsUserById in IAM context facade | `@lonybreux` |

---

#### *5.2.4.5. Execution Evidence for Sprint Review*

Durante el Sprint 4, la validación técnica se centró en certificar la comunicación desacoplada entre *Bounded Contexts*, la aplicación estricta de políticas de seguridad basadas en JWT/roles y la ejecución exitosa de las reglas de negocio en producción.

##### 1. Evidencia de Ejecución de IAM, ACLs y Eventos de Dominio (Backend Spring Boot)

Se verificaron en tiempo de ejecución las integraciones transversales implementadas en `tourmate-platform`:

*   **Seguridad IAM y Bootstrap (`ApplicationReadyEventHandler`):** Generación de tokens JWT en `POST /api/v1/tokens`, inicialización automática de roles (`ROLE_ADMIN`, `ROLE_AGENCY_OWNER`, `ROLE_TOUR_GUIDE`, `ROLE_USER`), restablecimiento de contraseñas y validación externa vía `IamContextFacade`.
*   **Integración mediante Anti-Corruption Layers (ACL):**
    *   `ProfilesExternalIamService` y `ExternalIamService` (Tour Management) validando existencia y resolución de usuarios en IAM.
    *   `ProfilesContextFacade` proveyendo nombres completos de participantes hacia `TourExecutionQueryServiceImpl`.
    *   `ExternalTourManagementService` consumiendo `TourManagementContextFacade` para impedir cambios/descensos de plan si la agencia supera el límite `maxActiveTours`.
    *   `ReviewEligibilityServiceImpl` validando contra `TourExecutionPersistenceRepository` que el turista tenga asistencia `PRESENT` en un tour `COMPLETED` antes de publicar una reseña.
    *   `SafetyAccessPolicyService` restringiendo consultas de ubicaciones e incidentes según `SafetyActorRole`.
*   **Eventos de Dominio y Listeners Reactivos:**
    *   `PaymentCompletedEvent` $\rightarrow$ `PaymentCompletedEventHandler` activando o actualizando la suscripción automáticamente al confirmar un pago (`POST /api/v1/payments/{paymentId}/confirmations`).
    *   `TourDeletedEvent` $\rightarrow$ `TourDeletedEventHandler` ejecutando `DeleteAllTourSchedulesCommand` en cascada, además de `TourCreatedEvent` y `TourScheduleCreatedEvent`.
    *   `TourExecutionEventHandler` procesando mediante `@TransactionalEventListener(AFTER_COMMIT)` los eventos `TourStarted`, `CheckpointReached`, `IncidentReported`, `IncidentResolved`, `RiskLevelChanged`, `SosTriggered`, `TourPaused`, `TourResumed`, `TourCompleted` y `TourAborted`.
    *   `IncidentRepositoryAdapter` despachando eventos de dominio vía `DomainEventPublisher.publishAndClearEvents`.

> **[PENDIENTE — FALTAN CAPTURAS BACKEND]: Colocar aquí capturas de ejecución real de Sprint 4:**
> 1. Autenticación IAM (`POST /api/v1/tokens` en Postman/Swagger devolviendo JWT + petición autenticada con Bearer Token).
> 2. Ejecución de ACL / Eventos de Dominio (ej. confirmación de pago / cambio de plan o logs en Render de `PaymentCompletedEventHandler`, `TourDeletedEventHandler` o `TourExecutionEventHandler`).
> 3. *(Opcional)* Tablas actualizadas en PostgreSQL (`profiles`, `tour_executions`, `participants`).

##### 2. Evidencia de Ejecución de la Web Application (Frontend Angular 22)

La aplicación web desplegada en Firebase Hosting (`https://tourmate-e66ff.web.app/home`) integró la autenticación real contra el backend y el filtrado reactivo de navegación y acciones según el rol del usuario autenticado:

*   **Módulo IAM (`SignIn`, `SignUp`, `ResetPassword`):** Inicio de sesión con almacenamiento de token JWT e inyección automática mediante `authenticationInterceptor`.
*   **Control de Acceso por Rol (`Guards`):** Restricción de rutas administrativas y financieras mediante `monitoringRoleGuard`, `subscriptionRoleGuard` y el contexto `safety-role`.
*   **Reglas de Negocio Integradas:** Asignación de participantes y gestión de checkpoints en `Tour Management`, seguimiento en vivo para guías (`/guides/me/current-tour`) y turistas (`/tourists/me/tour-progress`), cambio de plan con validación de cuota en `Subscriptions`, y estadísticas de reseñas con validación de elegibilidad en `Feedback & Reviews`.

> **[PENDIENTE — FALTAN CAPTURAS WEB APP SPRINT 4]: Colocar aquí capturas de `https://tourmate-e66ff.web.app` mostrando:**
> 1. Pantalla de inicio de sesión / registro / reset password (IAM).
> 2. Gestión de Tours, Checkpoints y Participantes.
> 3. Monitoreo en vivo (`Guide Current Tour` / `Admin Monitoring Dashboard`).
> 4. Suscripciones como `ROLE_AGENCY_OWNER` (`maria.huaman@tourmate.pe`).
> 5. Safety Dashboard y/o Reseñas con estadísticas por rol.

##### 3. Evidencia de Pruebas Unitarias Automatizadas (JUnit 5 & Jasmine/Karma)

Para garantizar la confiabilidad de las reglas de negocio, ACLs y manejadores de eventos, se incorporaron suites de pruebas unitarias automatizadas en ambos repositorios:

*   **Backend (`tourmate-platform` - JUnit 5 & Mockito):** 23 clases de prueba que cubren `IAM` (`UserCommandServiceImplTest`), `Profiles` (`ProfileCommandServiceImplTest`, `ProfileTest`, `ProfilesControllerTest`), `Subscriptions & Payments` (`SubscriptionsContextFacadeImplTest`, `SubscriptionCommandServiceImplTest`, `PaymentCompletedEventHandlerTest`, `PaymentTest`, `SubscriptionPlansSeederTest`), `Tour Monitoring` (`TourExecutionCommandServiceImplTest`, `TourExecutionTest`, `TourExecutionsControllerTest`) y `Feedback & Reviews` (`ReviewEligibilityServiceImplTest`, `ReviewCommandServiceImplTest`, `CommentCommandServiceImplTest`, `ReviewActorResolverTest`, `ReviewsControllerTest`, `CommentsControllerTest`, entre otras).
*   **Frontend (`tourmate-web-application` - Jasmine/Karma):** Pruebas unitarias para recarga reactiva de sesión IAM, checkout, cambio de plan y cancelación en `subscription.store.spec.ts`, validación de acceso por rol en `subscription-role.guard.spec.ts`, y lógica de autenticación/estadísticas en `feedback-and-tour-reviews`.

> **[PENDIENTE — FALTAN CAPTURAS DE PRUEBAS UNITARIAS]: Colocar aquí capturas de ejecución en verde de `mvn test` (`tourmate-platform` — JUnit 5) y `ng test` (`tourmate-web-application` — Jasmine/Karma).**

##### 4. Video de Demostración y Ejecución del Sprint 4

> **[PENDIENTE — FALTA ENLACE DE VIDEO]: `Sprint 4 Live Demonstration Video` (OneDrive / SharePoint).**

---

#### *5.2.4.6. Services Documentation Evidence for Sprint Review*

La documentación interactiva OpenAPI 3.1 de `tourmate-platform` fue actualizada en Render (`https://tourmate-platform.onrender.com/swagger-ui/index.html#`), exponiendo un total de **23 controladores RESTful** protegidos bajo el esquema de seguridad `bearerAuth` (JWT).

##### Catálogo Consolidado de Controladores RESTful en Producción (Sprint 4):

| Bounded Context | Controlador / `@Tag` | Ruta Base | Endpoints Principales Documentados |
| :--- | :--- | :--- | :--- |
| **IAM** | `Tokens` | `/api/v1/tokens` | `POST` (autenticación y emisión de JWT) |
| **IAM** | `Users` | `/api/v1/users` | `POST`, `GET`, `GET /{userId}`, `POST/PUT /reset-password`, `PUT /{userId}/password`, `POST /reset-all-passwords` |
| **IAM** | `Roles` | `/api/v1/roles` | `GET` (listado de roles del sistema) |
| **Profiles** | `Profiles` | `/api/v1/profiles` | `POST`, `GET`, `GET /{profileId}`, `GET /user/{userId}`, `PUT /{profileId}`, `DELETE /{profileId}` |
| **Tour Management** | `Tours` | `/api/v1/tours` | `POST`, `GET`, `GET /{tourId}`, `PUT /{tourId}`, `DELETE /{tourId}`, `POST /{tourId}/checkpoints`, `DELETE /{tourId}/checkpoints/{checkpointId}`, `POST /{tourId}/publish`, `POST /{tourId}/make-unavailable` |
| **Tour Management** | `Tour Schedules` | `/api/v1/tour-schedules` | `POST`, `GET`, `GET /{tourScheduleId}`, `PUT /{tourScheduleId}`, `DELETE /{tourScheduleId}`, `POST /{tourScheduleId}/open`, `POST /{tourScheduleId}/close`, `POST /{tourScheduleId}/participants` |
| **Tour Monitoring** | `Agencies` | `/api/v1/agencies` | `GET` (consulta de agencias operadoras) |
| **Tour Monitoring** | `Tour Guides` | `/api/v1/tour-guides` | `POST`, `GET`, `GET /{tourGuideId}`, `PUT /{tourGuideId}`, `DELETE /{tourGuideId}` |
| **Tour Monitoring** | `Participants` | `/api/v1/participants` | `POST`, `GET`, `GET /{participantId}` |
| **Tour Monitoring** | `ActiveTours` | `/api/v1/active-tours` | `POST`, `GET`, `GET /{activeTourId}`, `PUT /{activeTourId}`, `DELETE /{activeTourId}` |
| **Tour Monitoring** | `Tour Executions` | `/api/v1/tour-executions` | `POST`, `GET /active`, `POST /{id}/start`, `POST /{id}/participants/{participantId}/check-in`, `POST /{id}/checkpoints/{checkpointId}/reach`, `POST /{id}/incidents`, `POST /{id}/incidents/{incidentId}/resolve`, `POST /{id}/sos`, `POST /{id}/pause`, `POST /{id}/resume`, `POST /{id}/complete`, `POST /{id}/abort`, `GET /{id}/live`, `GET /{id}/timeline`, `GET /{id}/participants/status`, `GET /{id}/summary` |
| **Tour Monitoring** | `Guide Monitoring` | `/api/v1/guides` | `GET /me/current-tour` |
| **Tour Monitoring** | `Tourist Monitoring` | `/api/v1/tourists` | `GET /me/tour-progress` |
| **Safety & Incidents** | `Incidents` | `/api/v1/incidents` | `GET`, `GET /{id}`, `GET /by-uuid/{uuid}`, `POST`, `PUT /{id}`, `DELETE /{id}` |
| **Safety & Incidents** | `Safety Alerts` | `/api/v1/alerts` | `GET`, `POST`, `PATCH /{id}/acknowledge`, `PATCH /{id}/resolve`, `DELETE /{id}` |
| **Safety & Incidents** | `Safety Monitoring` | `/api/v1/locations` | `GET`, `GET /{id}`, `POST`, `PUT /{id}`, `DELETE /{id}` |
| **Safety & Incidents** | `Safety Monitoring Summary` | `/api/v1/safety-monitoring` | `GET /summary/{expeditionId}`, `GET /export/{expeditionId}.csv` |
| **Safety & Incidents** | `Telemetry & Wearables` | `/api/v1` | `GET/POST /telemetry`, `GET/POST /wearables`, `DELETE /wearables/{id}` |
| **Subscriptions & Payments** | `Plans` | `/api/v1/plans` | `POST`, `GET`, `GET /{planId}`, `PUT /{planId}`, `DELETE /{planId}` |
| **Subscriptions & Payments** | `Subscriptions` | `/api/v1/subscriptions` | `POST`, `GET`, `GET /{subscriptionId}`, `POST /{subscriptionId}/cancel`, `POST /{subscriptionId}/plan-changes` |
| **Subscriptions & Payments** | `Payments` | `/api/v1/payments` | `POST`, `GET`, `GET /{paymentId}`, `POST /{paymentId}/confirmations` |
| **Feedback & Reviews** | `Reviews` | `/api/v1/reviews` | `GET`, `GET /{reviewId}`, `GET /tour/{tourId}/statistics`, `POST`, `PUT /{reviewId}`, `DELETE /{reviewId}` |
| **Feedback & Reviews** | `Comments` | `/api/v1/comments` | `GET`, `GET /{commentId}`, `POST`, `PUT /{commentId}`, `DELETE /{commentId}` |

![Endpoints de Profiles, Safety Monitoring Summary, Tourist Monitoring y Safety Monitoring en Swagger UI](../assets/images/web-services-swagger-2.png)
*Figura 5.38. Documentación interactiva OpenAPI 3.1 en producción mostrando los nuevos endpoints de Profiles, Safety Monitoring Summary, Tourist Monitoring y Safety Monitoring.*

> **[PENDIENTE — FALTAN CAPTURAS COMPLEMENTARIAS DE SWAGGER UI]: Agregar capturas de los endpoints de `Tour Executions` / `Guide Monitoring`, `Users` (`reset-password`), `Subscriptions` (`plan-changes`), `Payments` (`confirmations`) y `Reviews` (`statistics`).**

---

#### *5.2.4.7. Software Deployment Evidence for Sprint Review*
Durante este cuarto Sprint, el desarrollo del proyecto se enfocó principalmente en consolidar la seguridad IAM, las capas anticorrupción (ACL), los eventos de dominio, los endpoints CRUD restantes y las pruebas automatizadas tanto en el Web Service como en la aplicación web. A continuación, se detallan las URLs productivas, las credenciales de evaluación actualizadas y las evidencias de despliegue continuo en producción para este Sprint.

##### Tabla Resumen de Despliegue de la Plataforma TourMate

A fin de facilitar la evaluación de los entregables y garantizar el acceso directo a los servicios en producción, se consolida la siguiente matriz con las URLs públicas de despliegue y repositorios asociados:

| Componente | Entorno / Plataforma | URL de Producción | Repositorio GitHub | Estado |
| :--- | :--- | :--- | :--- | :---: |
| **Landing Page** | GitHub Pages / Hosting | https://axiom-daos.github.io/tourmate-landing/ | [axiom-daos/tourmate-landing](https://github.com/axiom-daos/tourmate-landing) — https://github.com/axiom-daos/tourmate-landing | *Desplegado* |
| **Frontend Web Application** | Firebase Hosting / Cloud | https://tourmate-e66ff.web.app/home | [axiom-daos/tourmate-web-application](https://github.com/axiom-daos/tourmate-web-application) — https://github.com/axiom-daos/tourmate-web-application | *Desplegado* |
| **Backend RESTful API & Swagger UI** | Render Cloud Services | https://tourmate-platform.onrender.com/swagger-ui/index.html# | [axiom-daos/tourmate-platform](https://github.com/axiom-daos/tourmate-platform) — https://github.com/axiom-daos/tourmate-platform | *Desplegado* |

##### Credenciales de Acceso para Evaluación (Cuentas Demo)

A continuación, se proporcionan las cuentas de demostración configuradas para la evaluación de los diferentes roles del sistema, tanto en el consumo directo de la API RESTful (a través de Swagger UI) como en la interacción de las interfaces de usuario (con contraseña inicializada por `ApplicationReadyEventHandler`):

| Rol de Usuario | Entorno de Aplicación | Usuario / Correo Electrónico | Contraseña de Prueba | Alcance y Flujo de Evaluación |
| :--- | :--- | :--- | :--- | :--- |
| **Administrador del Sistema (`ROLE_ADMIN`)** | Frontend Web & Backend API | `demo.admin@tourmate.pe` | `12345678` | Acceso a métricas globales, catálogos y auditoría transversal del sistema. |
| **Dueño de Agencia (`ROLE_AGENCY_OWNER`)** | Frontend Web & Backend API | `demo.agency@tourmate.pe` / `maria.huaman@tourmate.pe` | `12345678` | Gestión completa de suscripciones, planes comerciales, tours y monitoreo de agencia. |
| **Guía de Expedición (`ROLE_TOUR_GUIDE`)** | Frontend Web & Backend API | `demo.guide@tourmate.pe` / `pedro.condori@tourmate.pe` | `12345678` | Monitoreo en tiempo real de expediciones, check-in, telemetría y alertas de incidentes. |
| **Turista / Cliente (`ROLE_USER`)** | Frontend Web & Backend API | `demo.tourist@tourmate.pe` / `diego.castillo@tourmate.pe` | `12345678` | Exploración paramétrica de tours, progreso de tour, reportes de incidentes y registro de reseñas. |

##### Detalle de Despliegue por Componente:

#### 1. Landing Page (GitHub Pages)
La Landing Page institucional (`tourmate-landing`) mantuvo su despliegue continuo activo en GitHub Pages desde el cierre del Sprint 3, sin requerir modificaciones de código ni redespliegues adicionales durante el Sprint 4.

URL: [https://axiom-daos.github.io/tourmate-landing/](https://axiom-daos.github.io/tourmate-landing/)

#### 2. Web Application - Frontend (Firebase Hosting)
La aplicación web interactiva (Frontend desarrollado en Angular 22) fue actualizada en Firebase Hosting tras integrar el módulo IAM, los guards de acceso por rol, la recarga reactiva de suscripciones y las mejoras en gestión de tours, monitoreo, incidentes y reseñas.

**Proceso de Despliegue:**
1.  **Build:** Se compiló el proyecto para producción ejecutando `ng build`, generando los bundles optimizados y chunks *lazy-loaded* (`iam-routes`, `subscription-dashboard`, `safety-dashboard`, `feedback-review-routes`, `profiles-routes`, `guide-current-tour`, `admin-monitoring-dashboard`) en la carpeta `dist`.
2.  **Deploy:** Se ejecutó el comando `firebase deploy --only hosting` para publicar los 69 archivos de la nueva versión en los servidores de Firebase Hosting.

![Compilación de Producción en Angular CLI](../assets/images/web-build-3.png)
*Figura 5.39. Compilación y optimización de producción de la Web Application Sprint 4 mediante Angular CLI.*

![Despliegue en Firebase Hosting](../assets/images/web-deploy-3.png)
*Figura 5.40. Despliegue exitoso del frontend Sprint 4 en los servidores de Firebase Hosting (`tourmate-e66ff`).*

> **[PENDIENTE — FALTA CAPTURA WEB APP DESPLEGADA]: Colocar aquí la captura actualizada de la interfaz principal de la Web Application Sprint 4 en producción (`https://tourmate-e66ff.web.app/home`).**

URL: [https://tourmate-e66ff.web.app/home](https://tourmate-e66ff.web.app/home)

#### 3. Web Services y Base de Datos (Render)
El backend RESTful desarrollado en Spring Boot 4.1.1 con Java 27 y base de datos PostgreSQL fue desplegado nuevamente en **Render** integrando IAM, ACLs, eventos de dominio y la normalización de fechas de facturación a noviembre 2026 en el arranque.

**Proceso de Actualización en Producción:**
1. Se integraron las ramas de cada *Bounded Context* en `develop` y `main` dentro de `axiom-daos/tourmate-platform` (incluyendo los manejadores de eventos `c4bf211` y las correcciones de repositorios JPA).
2. Render ejecutó el empaquetado Maven y levantó el servicio en `https://tourmate-platform.onrender.com`, verificándose en los logs el arranque de `ApplicationReadyEventHandler` y la disponibilidad de SpringDoc OpenAPI (`/v3/api-docs` y `/swagger-ui.html`).

![Despliegue y Build Exitoso del Web Service en Sprint 4](../assets/images/render-deploy-2.png)
*Figura 5.41. Log de construcción y despliegue exitoso (`Deploy succeeded | Live`) del servicio backend en Render durante el Sprint 4.*

URL: [https://tourmate-platform.onrender.com/swagger-ui/index.html#](https://tourmate-platform.onrender.com/swagger-ui/index.html#)

---
#### *5.2.4.8. Team Collaboration Insights during Sprint*

Durante el Sprint 4, el equipo mantuvo una participación activa y coordinada a través de la organización de GitHub `axiom-daos`. A continuación, se presenta el análisis de las métricas de colaboración y contribución en los repositorios activos durante este ciclo:

##### 1. Repositorio Frontend (`tourmate-web-application`)
El desarrollo de la aplicación web en Angular reflejó un ritmo sostenido de trabajo (76 commits y 2 Pull Requests fusionados en la ventana del 24 de noviembre al 1 de diciembre de 2026) para integrar IAM, guards por rol, gestión de participantes/checkpoints, monitoreo en vivo y pruebas unitarias. Las gráficas de *Pulse* y *Contributors* evidencian la participación de los cinco integrantes del equipo integrando sus ramas hacia `develop`.

![Métricas de Actividad - Web Application Sprint 4](../assets/images/web-sprint4-1.png)
*Figura 5.42. Frecuencia y ritmo de contribuciones (*Pulse*) en la aplicación web durante el Sprint 4.*

![Contribuciones por Desarrollador - Web Application Sprint 4](../assets/images/web-sprint4-2.png)
*Figura 5.43. Distribución de commits y aportes de código por integrante en el frontend durante el Sprint 4.*

##### 2. Repositorio Backend (`tourmate-platform`)
El repositorio del Web Service en Spring Boot concentró la mayor actividad técnica del Sprint 4 (89 commits en `main` y 111 commits en todas las ramas entre el 24 de noviembre y el 1 de diciembre de 2026). Los picos de contribución reflejan la implementación transversal de IAM, capas anticorrupción (ACL), eventos de dominio, reglas de negocio y suites de pruebas unitarias por parte de los cinco integrantes, culminando con el despliegue verificado en Render.

![Métricas de Actividad - Web Service Sprint 4](../assets/images/back-sprint4-1.png)
*Figura 5.44. Frecuencia de commits y resumen de actividad (*Pulse*) en la API RESTful durante el Sprint 4.*

![Contribuciones por Desarrollador - Web Service Sprint 4](../assets/images/back-sprint4-2.png)
*Figura 5.45. Registro de aportes y líneas de código por desarrollador en el backend durante el Sprint 4.*
