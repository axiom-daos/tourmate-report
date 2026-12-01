## Capítulo V: Product Implementation, Validation & Deployment
### 5.1. Software Configuration Management
#### 5.1.1. Software Development Environment Configuration
Con el objetivo de garantizar un desarrollo fluido, estandarizado y consistente entre todos los miembros del equipo, se ha definido el siguiente entorno de desarrollo para el ecosistema TourMate:

| Actividad                              | Producto                 | Propósito / Uso                                                                 |
|---------------------------------------|--------------------------|----------------------------------------------------------------------------------|
| Project Management                    | Trello                   | Gestión del Product Backlog, planificación de Sprints y seguimiento de tareas.  |
| Requirements Management               | UXPressia                | Elaboración de artefactos de descubrimiento (User Personas, Empathy Maps, Journey Maps) para la definición de requisitos. |
| UX/UI Design                          | Figma                    | Diseño de la guía de estilo, prototipos de baja fidelidad (wireframes) y alta fidelidad (mockups). |
| User Flows & Wireflows                | LucidChart               | Elaboración de Wireflows y User Flows.                                          |
| Class Diagrams & Data Base Design     | PlantUML                 | Elaboración de diagramas de clases y diseño de base de datos.                   |
| Software Development (Backend)        | IntelliJ IDEA / VS Code  | IDE para el desarrollo de Web Services bajo estilo RESTful utilizando Java 21, Spring Boot 3.x, Spring Data JPA y PostgreSQL. |
| Software Development (Frontend)       | Visual Studio Code       | IDE para el desarrollo de la Web Application SPA con Angular 19, TypeScript, Angular Material y SCSS. |
| Software Development (Landing Page)   | Visual Studio Code       | IDE para el desarrollo de la Landing Page con HTML5, CSS3 y JavaScript vanilla. |
| Version Control                       | GitHub                   | Alojamiento de repositorios y gestión de versiones aplicando GitFlow y Conventional Commits. |
| Continuous Deployment & Hosting       | Firebase Hosting / GitHub Pages | Alojamiento y entrega continua de la aplicación Web Frontend y la Landing Page. |
| Documentation                         | Markdown                 | Documentación del reporte del proyecto.                                         |

#### 5.1.2. Source Code Management

El código fuente del proyecto se gestionará utilizando **Git** como sistema de control de versiones y **GitHub** como plataforma de alojamiento, bajo una organización pública. Se adoptará un enfoque estructurado que favorezca la colaboración, la modularidad y el despliegue continuo mediante repositorios independientes para cada componente del sistema.

- **Report:** [https://github.com/axiom-daos/tourmate-report](https://github.com/axiom-daos/tourmate-report)
- **Landing Page:** [https://github.com/axiom-daos/tourmate-landing](https://github.com/axiom-daos/tourmate-landing)
- **Frontend Web Application:** [https://github.com/axiom-daos/tourmate-web-application](https://github.com/axiom-daos/tourmate-web-application)
- **RESTful Web Services:** [https://github.com/axiom-daos/tourmate-platform](https://github.com/axiom-daos/tourmate-platform)

#### Estrategia de Ramas y Flujo de Colaboración (GitFlow Workflow)

Para asegurar la integridad, trazabilidad y estabilidad del código fuente a lo largo del ciclo de vida del desarrollo, el equipo adopta el modelo **GitFlow** como flujo de trabajo estándar de ramificación (*branching*) y colaboración. Este flujo define reglas estrictas para el aislamiento de funcionalidades, la integración continua y el despliegue seguro a producción:

```mermaid
gitGraph
    commit id: "v0.1.0" tag: "v0.1.0"
    branch develop
    checkout develop
    commit id: "init-develop"
    branch feature/tour-mgmt
    checkout feature/tour-mgmt
    commit id: "feat: tour entity"
    commit id: "feat: tour service"
    checkout develop
    merge feature/tour-mgmt id: "PR #1 merge"
    branch feature/tour-tracking
    checkout feature/tour-tracking
    commit id: "feat: tracking gps"
    checkout develop
    merge feature/tour-tracking id: "PR #2 merge"
    branch release/v1.0.0
    checkout release/v1.0.0
    commit id: "chore: bump version"
    checkout main
    merge release/v1.0.0 id: "release v1.0.0" tag: "v1.0.0"
    checkout develop
    merge release/v1.0.0 id: "sync develop"
    checkout main
    branch hotfix/fix-auth
    checkout hotfix/fix-auth
    commit id: "fix: token auth"
    checkout main
    merge hotfix/fix-auth id: "merge hotfix" tag: "v1.0.1"
    checkout develop
    merge hotfix/fix-auth id: "sync hotfix"
```

##### Roles y Ciclo de Vida de las Ramas

1. **Ramas Principales (Permanentes):**
   - **`main`**: Alberga exclusivamente el código en estado de producción. Todo commit en esta rama corresponde a una versión estable, probada y empaquetada, acompañada de un tag semántico (ej. `v1.0.0`). Los desarrolladores tienen prohibido realizar commits directos sobre `main`.
   - **`develop`**: Rama base de integración continua. Refleja el estado consolidado de las funcionalidades desarrolladas para el próximo Sprint o entrega. Todo el trabajo nuevo se desprende de `develop` y se reintegra a ella tras pasar por revisión de código.

2. **Ramas de Soporte (Temporales / Efímeras):**
   - **`feature/[nombre-funcionalidad]`**: Ramas creadas exclusivamente a partir de `develop` para desarrollar una User Story o tarea de ingeniería específica (ej. `feature/US13-tour-assignment`, `feature/subscriptions-and-payment-management`). Al concluirse y superar las pruebas locales, se solicita su fusión hacia `develop` mediante un Pull Request. Una vez fusionada, la rama remota se elimina.
   - **`release/[versión]`**: Ramas destinadas a la estabilización previa a un hito o entrega de Sprint (ej. `release/sprint-3`). Permiten pulir documentación, corregir detalles menores de configuración y preparar los metadatos de versión sin bloquear el trabajo de nuevas features en `develop`. Al finalizar, se fusiona tanto a `main` (creando el tag) como de regreso a `develop`.
   - **`hotfix/[nombre-incidencia]`**: Ramas críticas generadas a partir de `main` para solventar errores severos detectados en producción que no pueden esperar al siguiente ciclo de desarrollo. Una vez solucionado el fallo, se integran inmediatamente a `main` y a `develop`.

##### Políticas de Colaboración y Revisión de Código (Code Review)

- **Pull Requests (PR) Obligatorios:** Ningún miembro del equipo puede fusionar código directamente sobre `develop` o `main`. Todo cambio debe tramitarse mediante un Pull Request en GitHub.
- **Revisión por Pares (Peer Review):** Todo PR requiere al menos una aprobación explícita de un compañero de equipo antes del merge, verificando el cumplimiento de la guía de estilos, la arquitectura DDD/Clean Architecture y la ausencia de deuda técnica.
- **Trazabilidad y Conventional Commits:** Los títulos de los PR y los commits deben referenciar la tarea o User Story correspondiente y adherirse a Conventional Commits.
- **Resolución de Conflictos:** En caso de conflicto de integración, el autor de la rama feature debe actualizar su rama con la última versión de `develop` (`git merge develop` o `git rebase develop`) y resolver los conflictos localmente antes de solicitar la fusión.

#### Convención de Commits (Conventional Commits)

Para mantener un historial claro, consistente y facilitar la generación automática de *changelogs*, todos los commits deberán seguir el estándar de **Conventional Commits**:

#### Tipos permitidos

- **feat**: Nueva funcionalidad  
  (ej. *feat(ordering): add automated order validation policy*)

- **fix**: Corrección de errores  
  (ej. *fix(auth): resolve token expiration on mobile devices*)

- **docs**: Cambios en documentación  
  (ej. *docs(interviews): update stakeholder interview records*)

- **style**: Cambios de formato que no afectan la lógica del código (espacios, indentación, etc.)

#### 5.1.3. Source Code Style Guide & Conventions

Para garantizar legibilidad, coherencia inter-repositorio y facilidad de mantenimiento, todo el equipo aplica **nomenclatura estrictamente en inglés** (*Ubiquitous Language*) para identificadores de código (clases, interfaces, métodos, variables, rutas REST, eventos y tablas/columnas de base de datos), respaldada por los siguientes estándares oficiales para los cinco lenguajes principales de la solución:

| Lenguaje / Capa | Guía Oficial de Estilo y Convenciones | Reglas Clave Aplicadas en TourMate |
| :--- | :--- | :--- |
| **HTML5** | [Google HTML/CSS Style Guide](https://google.github.io/styleguide/htmlcssguide.html) — https://google.github.io/styleguide/htmlcssguide.html y [W3C HTML Syntax Conventions](https://www.w3schools.com/html/html5_syntax.asp) — https://www.w3schools.com/html/html5_syntax.asp | Etiquetas semánticas (`header`, `main`, `section`, `nav`, `footer`), atributos y etiquetas en minúsculas, comillas dobles, atributos `alt` obligatorios e indentación de 2 espacios. |
| **CSS3** | [Google HTML/CSS Style Guide (CSS)](https://google.github.io/styleguide/htmlcssguide.html#CSS_Style_Rules) — https://google.github.io/styleguide/htmlcssguide.html#CSS_Style_Rules y [BEM Naming Convention](https://getbem.com/naming/) — https://getbem.com/naming/ | Nomenclatura de clases en `kebab-case` (ej. `.hero-banner`, `.tour-card__badge`), variables CSS personalizadas (`--color-forest: #29433A`), diseño *mobile-first* con `rem`/`%` y ausencia de reglas `!important` injustificadas. |
| **JavaScript (ES6+)** | [Google JavaScript Style Guide](https://google.github.io/styleguide/jsguide.html) — https://google.github.io/styleguide/jsguide.html y [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript) — https://github.com/airbnb/javascript | Uso estricto de `const`/`let` (prohibido `var`), funciones puras y *arrow functions*, módulos ES6, `camelCase` para variables y funciones, `PascalCase` para clases y prefijo `is`/`has` para booleanos (Landing Page). |
| **TypeScript (Angular 20)** | [Angular Coding Style Guide](https://angular.dev/style-guide) — https://angular.dev/style-guide y [TypeScript Handbook Conventions](https://www.typescriptlang.org/docs/handbook/intro.html) — https://www.typescriptlang.org/docs/handbook/intro.html | Tipado estricto (`strict: true`), *standalone components* y *Angular Signals*, archivos en `kebab-case` con sufijos de rol (`*.component.ts`, `*.store.ts`, `*.guard.ts`, `*.resource.ts`), `PascalCase` en clases/interfaces y `camelCase` en propiedades/métodos, formateados con Prettier y ESLint. |
| **Java 27 (Spring Boot)** | [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html) — https://google.github.io/styleguide/javaguide.html | Paquetización DDD por *Bounded Context* (`domain`, `application`, `infrastructure`, `interfaces`), `PascalCase` en clases/records/enums, `camelCase` en métodos/atributos, `UPPER_SNAKE_CASE` en constantes, verbos imperativos para *Commands/Queries* CQRS y endpoints REST en sustantivos plurales `kebab-case` (`/api/v1/subscriptions`). |
| **SQL & Gherkin** | [SQL Style Guide](https://www.sqlstyle.guide/) — https://www.sqlstyle.guide/ y [Cucumber Gherkin Reference](https://cucumber.io/docs/gherkin/reference/) — https://cucumber.io/docs/gherkin/reference/ | Tablas en plural `snake_case` (`tour_schedules`, `active_tours`), claves primarias `id` e integridad auditada (`created_at`, `updated_at`); criterios de aceptación en formato estructurado `Given / When / Then`. |


#### 5.1.4. Software Deployment Configuration

En esta sección se describe la arquitectura y configuración técnica del despliegue en producción de los tres productos de software que integran el ecosistema **TourMate**:

1. **Landing Page y Documentación del Proyecto (GitHub Pages):** Alojamiento estático directo desde repositorio para la comunicación comercial.
2. **Frontend Web Application (Firebase Hosting — Google Cloud Platform):** Despliegue optimizado de la *Single Page Application (SPA)* desarrollada en Angular, con distribución por CDN, reglas de reescritura HTML5 y certificado SSL automático.
3. **Backend RESTful API & Base de Datos (Render — Docker + PostgreSQL 18):** Contenerización con Docker del monolito modular Spring Boot / Java y aprovisionamiento de instancia gestionada **PostgreSQL 18** en región *Oregon (US West)*.

---

#### 5.1.4.1. Despliegue de la Landing Page (GitHub Pages)

El despliegue de la Landing Page institucional se gestiona directamente desde su repositorio de control de versiones mediante **GitHub Pages**:

1. **Repositorio Fuente:** El código fuente reside en el repositorio oficial `https://github.com/axiom-daos/tourmate-landing`.
2. **Definición de Rama de Despliegue:** Desde *Settings $\rightarrow$ Pages* se selecciona *Deploy from a branch* apuntando a la rama `main` y al directorio raíz (`/ (root)`), donde se ubica `index.html` junto a sus hojas de estilo, scripts e imágenes.
3. **Automatización y Seguridad:** Cada *commit* enviado a la rama `main` dispara automáticamente el flujo `pages build and deployment`, con **Enforce HTTPS** activado.
4. **URL Pública de Producción:** [https://axiom-daos.github.io/tourmate-landing/](https://axiom-daos.github.io/tourmate-landing/)

![Configuración de GitHub Pages en tourmate-landing](../assets/images/Deployment-GHPages.png)

![Confirmación de URL pública desplegada en GitHub Pages](../assets/images/Deployment-URL.png)

---

#### 5.1.4.2. Despliegue del Frontend Web Application (Firebase Hosting)

La aplicación web de TourMate es una *Single Page Application (SPA)* desarrollada en Angular. Para garantizar enrutamiento fluido mediante HTML5 PushState, CDN global y despliegue reproducible vía CLI, se utiliza **Firebase Hosting**:

##### Infraestructura y Requisitos Previos

- **Repositorio de Código Fuente:** `https://github.com/axiom-daos/tourmate-web-application`
- **Plataforma Cloud:** Firebase Hosting (Google Cloud Platform — Plan Spark)
- **ID del Proyecto Firebase:** `tourmate-e66ff` (`tourmate`)
- **Herramientas requeridas:** Node.js (v20+), Angular CLI (`@angular/cli`), Firebase Tools (`firebase-tools`).

##### Archivos de Configuración de Despliegue

Para asegurar que todas las rutas internas de Angular (`/login`, `/dashboard`, `/tours`, `/subscriptions`, `/incidents`) se resuelvan hacia `index.html` sin producir errores HTTP 404, se configuró `firebase.json`:

```json
{
  "hosting": {
    "public": "dist/tourmate-web-app/browser",
    "ignore": [
      "firebase.json",
      "**/.*",
      "**/node_modules/**"
    ],
    "rewrites": [
      {
        "source": "**",
        "destination": "/index.html"
      }
    ]
  }
}
```

El archivo `.firebaserc` vincula el espacio de trabajo local con el proyecto en la nube:

```json
{
  "projects": {
    "default": "tourmate-e66ff"
  }
}
```

##### Flujo de Despliegue Paso a Paso

1. **Instalación y autenticación de Firebase CLI:**
   ```bash
   npm install -g firebase-tools
   firebase login
   ```
2. **Inicialización del proyecto (`firebase init`):** Vinculación con `tourmate-e66ff`, selección de `dist/tourmate-web-app/browser` como directorio público y activación de reescritura SPA.
3. **Compilación de producción (`ng build`):** Generación de artefactos optimizados con *tree-shaking* y minificación en `dist/tourmate-web-app/browser`:
   ```bash
   npm run build -- --configuration production
   ```
4. **Publicación (`firebase deploy`):** Carga de archivos compilados al CDN de Firebase Hosting:
   ```bash
   firebase deploy --only hosting
   ```
5. **URL Pública de Producción:** [https://tourmate-e66ff.web.app/](https://tourmate-e66ff.web.app/)

![Consola del proyecto tourmate en Firebase Hosting](../assets/images/firebase1.png)

![Inicialización de Firebase Hosting mediante firebase init](../assets/images/firebase2.png)

![Ejecución exitosa de firebase deploy hacia tourmate-e66ff.web.app](../assets/images/firebase3.png)

---

#### 5.1.4.3. Despliegue de Web Services y Base de Datos (Render + Docker + PostgreSQL 18)

Los servicios backend (API RESTful desarrollada en Java + Spring Boot bajo arquitectura DDD) y su base de datos relacional se encuentran desplegados en **Render** dentro del proyecto *Tour Mate* (`Production` — región *Oregon (US West)*):

- **Repositorio Fuente:** `https://github.com/axiom-daos/tourmate-platform` (despliegue sincronizado desde la rama `main`).
- **Contenerización (Docker Runtime):** El servicio web `tourmate-platform` utiliza compilación multi-etapa con Maven y JDK/JRE para empaquetar el artefacto JAR ejecutable de Spring Boot de forma determinística e independiente del entorno local.
- **Variables de Entorno en Producción:** Las credenciales y parámetros sensibles se inyectan de forma segura en tiempo de ejecución desde el panel *Environment Variables* de Render (sin exponer secretos en Git):
  - `DATABASE_URL`, `DATABASE_NAME`, `DATABASE_PORT`, `DATABASE_USER`, `DATABASE_PASSWORD`: cadena JDBC y credenciales hacia la instancia PostgreSQL gestionada.
  - `JWT_SECRET`: clave criptográfica de firma y verificación para tokens de autenticación Bearer JWT.
- **Base de Datos Relacional (`tour_mate`):** Instancia gestionada **PostgreSQL 18** alojada en *Oregon (US West)* en estado *Available*, encargada de persistir las tablas de los 6 *Bounded Contexts*.
- **Documentación OpenAPI / Swagger UI en Producción:** [https://tourmate-platform.onrender.com/swagger-ui/index.html](https://tourmate-platform.onrender.com/swagger-ui/index.html)

![Vista general de servicios en producción en Render (tourmate-platform y tour_mate PostgreSQL 18)](../assets/images/render.png)

![Configuración de variables de entorno en Render para tourmate-platform](../assets/images/render-enviroment.png)

![Instancia gestionada de PostgreSQL 18 tour_mate en Render](../assets/images/tourmate-db-render.png)

---

#### 5.1.4.4. Consideraciones Técnicas de Despliegue

- **Gestión de Rutas SPA (HTML5 PushState):** La regla `** -> /index.html` en Firebase Hosting permite que el enrutador de Angular gestione rutas profundas sin errores 404 al recargar la página.
- **Seguridad TLS/HTTPS y Gestión de Secretos:** GitHub Pages, Firebase Hosting y Render aprovisionan certificados SSL/TLS automáticos; las credenciales de base de datos y firma JWT permanecen aisladas como variables de entorno en la nube.
- **Portabilidad y Separación de Entornos:** El uso de Docker en backend y variables por entorno (`environment.ts` / `environment.prod.ts` en frontend) garantiza paridad entre desarrollo local y producción.
- **Red de Distribución de Contenido (CDN):** Los activos estáticos de la Landing Page y de la Web App se sirven desde nodos CDN globales para minimizar la latencia de carga inicial (*First Contentful Paint*).