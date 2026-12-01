## 4.4. Web Applications UX/UI Design

El diseño de la aplicación web de TourMate está orientado principalmente a la gestión de tours, la supervisión de expediciones y la atención de incidentes por parte de las agencias y operadores turísticos.

La interfaz considera los lineamientos establecidos en la guía de estilos y la arquitectura de información, priorizando la facilidad de navegación, la organización de los contenidos y el acceso a las funcionalidades principales.

Se propone una navegación lateral que facilita el acceso a los diferentes módulos, manteniendo una distribución consistente de formularios, tablas, indicadores y componentes visuales.

### 4.4.1. Web Applications Wireframes

Los wireframes de baja fidelidad (Low-Fi) permiten definir la arquitectura funcional, jerarquía de información, distribución espacial y puntos de interacción de cada pantalla antes de incorporar los elementos visuales de alta fidelidad.

Su elaboración permite establecer la ubicación de los componentes y organizar las acciones que realizan los usuarios dentro de la aplicación web.

**Wireframe 1 - Inicio de sesión**

Presenta un formulario centralizado con campos de correo electrónico y contraseña, opción de recordar sesión, enlace de recuperación de acceso, botón principal de ingreso y acceso secundario para el registro de nuevas agencias.

![wirefrane 1.png](../assets/images/wirefrane%201.png)

**Wireframe 2 - Centro de monitoreo en vivo**

Presenta una navegación lateral, una barra superior con el estado de la expedición y un área central destinada al mapa topográfico, trazado de ruta y checkpoints BLE. El panel derecho permite consultar los indicadores biométricos y el estado de los participantes.

![wireframe 2.png](../assets/images/wireframe%202.png)

**Wireframe 3 - Administración y catálogo de tours**

Organiza los tours mediante una tabla administrativa que incluye campos de búsqueda, filtros por dificultad y estado, información del recorrido, guía asignado y acciones para consultar, editar o duplicar tours.

![wireframe 3.png](../assets/images/wireframe%203.png)

**Wireframe 4 - Creación y configuración de rutas**

Presenta un área central destinada al trazado del recorrido, un panel lateral para configurar checkpoints y balizas BLE, y una sección inferior para representar el perfil de elevación de la ruta.

![wireframe 4.png](../assets/images/wireframe%204.png)

**Wireframe 5 - Centro de respuesta ante alertas e incidentes**

Distribuye los incidentes abiertos y resueltos mediante pestañas y un listado lateral. El área principal permite consultar los detalles del incidente, revisar el protocolo de atención, registrar observaciones y gestionar su resolución.

![wireframe 5.png](../assets/images/wireframe%205.png)

**Wireframe 6 - Auditoría operativa y reportes de expedición**

Organiza los indicadores operativos mediante tarjetas, filtros por fechas, tour y guía, gráficos comparativos de tiempos proyectados y reales, y opciones de exportación en PDF y CSV.

![wireframe6.png](../assets/images/wireframe6.png)

**Wireframe 7 - Registro de nueva agencia operadora**

Presenta un formulario corporativo para registrar la razón social, RUC, región operativa, teléfono, correo institucional y credenciales de acceso. También contempla la declaración de autorización correspondiente y la acción de creación de cuenta.

![wireframe 7.png](../assets/images/wireframe%207.png)

**Wireframe 8 - Recuperación de contraseña**

Presenta un formulario simplificado para solicitar la recuperación de credenciales mediante el correo electrónico registrado, un mensaje de confirmación y una opción de retorno al inicio de sesión.

![wireframe 8.png](../assets/images/wireframe%208.png)

**Wireframe 9 - Detalle integral del tour**

Organiza la información general del recorrido mediante tarjetas que representan la región, dificultad, distancia y elevación. Incluye un listado de checkpoints BLE, información del personal asignado y capacidad de participantes.

![wireframe 9.png](../assets/images/wireframe%209.png)

**Wireframe 10 - Gestión de expedición y asignación de participantes**

Utiliza dos paneles para diferenciar a los turistas disponibles de los participantes asignados a una expedición. También contempla la selección del guía responsable y la vinculación de dispositivos wearables.

![wireframe 10.png](../assets/images/wireframe%2010.png)

**Wireframe 11 - Monitoreo biométrico individual**

Presenta indicadores de frecuencia cardíaca, saturación de oxígeno (SpO2), nivel de batería y última sincronización del dispositivo. Incluye gráficos históricos para facilitar la consulta del estado individual del participante.

![wireframe 11.png](../assets/images/wireframe%2011.png)

**Wireframe 12 - Registro manual de checkpoints**

Presenta un formulario de contingencia para registrar el paso por un punto de control, la hora del registro, asistencia y estado de los participantes, observaciones del guía e información de sincronización offline.

![wireframe 12.png](../assets/images/wireframe%2012.png)

**Wireframe 13 - Registro de incidentes**

Presenta un formulario para seleccionar la expedición, participante afectado, tipo de incidente y nivel de prioridad. Contempla información de telemetría, protocolos sugeridos y acciones para guardar o publicar el reporte.

![wireframe 13.png](../assets/images/wireframe%2013.png)

**Wireframe 14 - Inventario de dispositivos IoT**

Distribuye los indicadores generales y el inventario de dispositivos mediante tarjetas informativas, pestañas para wearables y balizas BLE, y una tabla que presenta su estado, disponibilidad y asignación.

![wireframe 14.png](../assets/images/wireframe%2014.png)

**Wireframe 15 - Configuración de agencia y monitoreo preventivo**

Organiza la información corporativa de la agencia y las preferencias de monitoreo mediante dos paneles independientes. Contempla parámetros de alerta relacionados con frecuencia cardíaca, saturación de oxígeno, desvíos de ruta y sincronización BLE.

![wireframe 15.png](../assets/images/wireframe%2015.png)

### 4.4.2. Web Applications Wireflow Diagrams

Los wireflow diagrams representan la secuencia de pantallas y acciones necesarias para completar los principales objetivos operativos de los usuarios, relacionando la estructura de los wireframes con los flujos de navegación.

**User Goal:** Crear una ruta comercial con puntos de control BLE preconfigurados, verificar el inventario de hardware IoT y conformar el grupo de turistas asignando dispositivos y un guía líder antes de la salida a campo.

![wireflow 1.png](../assets/images/wireflow%201.png)

**User Goal:** Supervisar la posición y constantes vitales de los participantes en rutas de baja conectividad, detectar desvíos o anomalías biométricas de manera oportuna y ejecutar el protocolo de emergencia hasta el cierre formal del incidente.

![wireflow 2.png](../assets/images/wireflow%202.png)

**User Goal:** Finalizar administrativamente un tour completado, auditar los tiempos reales frente a los proyectados y generar informes técnicos en PDF y CSV para clientes y auditorías de seguridad.

![wireflow 3.png](../assets/images/wireflow%203.png)

### 4.4.3. Web Applications Mock-ups

Los mockups de alta fidelidad (High-Fi) trasladan las decisiones estructurales de los wireframes a una propuesta visual detallada, incorporando la identidad de TourMate definida en la sección 4.1.

La propuesta aplica los siguientes criterios de diseño:

- **Paleta cromática:** verde bosque (#29433A), fondos claros (#F8F7F2 y #FFFFFF), y colores semánticos como rojo, ámbar y verde para representar alertas y estados operativos.

- **Jerarquía visual:** utilización de títulos, tarjetas, indicadores, gráficos, botones y etiquetas de estado para destacar la información relevante.

- **Consistencia:** utilización de componentes reutilizables, navegación lateral, formularios organizados y acciones visualmente diferenciadas.

- **Diseño inclusivo:** consideración de textos legibles, contraste entre elementos y controles claramente identificables.

- **Diseño responsive:** adaptación prevista de los componentes y contenidos a diferentes tamaños de pantalla.

Los siguientes mockups representan la propuesta de interfaz para los principales procesos de la aplicación web.

**Mock-up 1 - Inicio de sesión**

Presenta una interfaz de autenticación con una tarjeta centralizada, campos de correo electrónico y contraseña, botón principal de ingreso y enlaces secundarios de recuperación de acceso y registro de agencias.

![mock-up 1.png](../assets/images/mock-up%201.png)

**Mock-up 2 - Centro de monitoreo en vivo**

Presenta un mapa topográfico con el trazado de la ruta, checkpoints y balizas BLE. Las tarjetas laterales muestran indicadores biométricos, batería y estado de los participantes. Las alertas se destacan visualmente para facilitar su identificación.

![mock-up 2.png](../assets/images/mock-up%202.png)

**Mock-up 3 - Administración y catálogo de tours**

Presenta una tabla administrativa con información de los tours, filtros de búsqueda, etiquetas semánticas de dificultad y estado, y acciones para crear, consultar, editar o duplicar recorridos.

![mock-up 3.png](../assets/images/mock-up%203.png)

**Mock-up 4 - Creación y configuración de rutas**

Presenta un asistente de creación de tours con un editor cartográfico, perfil altimétrico de elevación y un panel lateral para configurar checkpoints y asignar balizas físicas BLE.

![mock-up 4.png](../assets/images/mock-up%204.png)

**Mock-up 5 - Centro de respuesta ante alertas e incidentes**

Presenta tarjetas de incidentes diferenciadas según su severidad, información del participante afectado y una lista de verificación del protocolo de atención. Los botones principales representan las acciones de evacuación y cierre del incidente.

![mock-up 5.png](../assets/images/mock-up%205.png)

**Mock-up 6 - Auditoría operativa y reportes de expedición**

Presenta un tablero con indicadores clave de desempeño, gráficos comparativos de tiempos reales y proyectados, filtros de consulta y opciones de exportación de reportes en PDF y CSV.

![mock-up 6.png](../assets/images/mock-up%206.png)

**Mock-up 7 - Registro de nueva agencia operadora**

Presenta un formulario organizado para ingresar datos empresariales, información de contacto, región operativa y credenciales. Incluye elementos visuales para representar la validación del RUC y la fortaleza de la contraseña.

![mock-up 7.png](../assets/images/mock-up%207.png)

**Mock-up 8 - Recuperación de contraseña**

Presenta un formulario de recuperación mediante correo electrónico, indicadores visuales de verificación, mensajes de confirmación y una opción para regresar al inicio de sesión.

![mock-up 8.png](../assets/images/mock-up%208.png)

**Mock-up 9 - Detalle integral del tour**

Presenta la información técnica del recorrido mediante tarjetas de dificultad, distancia, región y elevación. Incluye un listado secuencial de checkpoints BLE y un resumen de los recursos logísticos y personal asignado.

![mock-up 9.png](../assets/images/mock-up%209.png)

**Mock-up 10 - Gestión de expedición y asignación de participantes**

Presenta una interfaz de doble panel que diferencia a los turistas disponibles de la nómina oficial de la expedición. También incorpora la selección del guía líder y la vinculación de dispositivos wearables con los participantes.

![mock-up 10.png](../assets/images/mock-up%2010.png)

**Mock-up 11 - Monitoreo biométrico individual**

Presenta tarjetas destacadas de frecuencia cardíaca, saturación de oxígeno y nivel de batería, junto con gráficos históricos y registros de última sincronización BLE para facilitar la supervisión individual del participante.

![mock-up 11.png](../assets/images/mock-up%2011.png)

**Mock-up 12 - Registro manual de paso por checkpoint**

Presenta una interfaz de contingencia que contempla el registro de asistencia grupal, selección del punto de control, información horaria y observaciones del guía. Incluye indicadores de almacenamiento local y sincronización posterior.

![mock-up 12.png](../assets/images/mock-up%2012.png)

**Mock-up 13 - Apertura de expediente de incidente**

Presenta un formulario para registrar incidentes, asociar la expedición y participante afectado, establecer su severidad, describir la situación y consultar el protocolo de atención correspondiente. Incluye opciones para guardar un borrador o publicar el reporte.

![mock-up 13.png](../assets/images/mock-up%2013.png)

**Mock-up 14 - Inventario de dispositivos IoT**

Presenta una consola administrativa para consultar wearables y balizas BLE, mostrando información sobre su modelo, estado de carga, sincronización, disponibilidad, asignación y necesidades de mantenimiento.

![mock-up 14.png](../assets/images/mock-up%2014.png)

**Mock-up 15 - Configuración de agencia y monitoreo preventivo**

Presenta los datos corporativos de la agencia y las opciones de configuración de parámetros de monitoreo preventivo, incluyendo umbrales de frecuencia cardíaca, saturación de oxígeno, desvíos geográficos y tiempos de sincronización BLE.

![mock-up 15.png](../assets/images/mock-up%2015.png)

La consistencia visual se mantiene mediante componentes reutilizables, formularios organizados, navegación lateral y botones diferenciados. Las etiquetas de estado y los indicadores visuales permiten interpretar la información y reconocer las acciones prioritarias.

Las funcionalidades descritas corresponden a la propuesta de diseño de la interfaz. Su implementación efectiva y el cumplimiento de los criterios de accesibilidad deberán verificarse durante el desarrollo y las pruebas de la aplicación.

### 4.4.4. Web Applications User Flow Diagrams

Los user flow diagrams representan las acciones, decisiones y recorridos que realizan los usuarios para alcanzar sus objetivos dentro de la aplicación web.

Estos diagramas permiten comprender las posibles rutas de interacción, las decisiones que debe realizar el usuario y la secuencia de acciones necesaria para completar los principales procesos del negocio.

**User Goal:** Crear una ruta comercial con puntos de control BLE preconfigurados, verificar el inventario de hardware IoT y conformar el grupo de turistas asignando dispositivos y un guía líder antes de la salida a campo.

![User Flow Diagrams 1.png](../assets/images/User%20Flow%20Diagrams%201.png)

**User Goal:** Supervisar la posición y constantes vitales de los participantes en rutas de baja conectividad, detectar desvíos o anomalías biométricas de manera oportuna y ejecutar el protocolo de emergencia hasta el cierre formal del incidente.

![User Flow Diagrams 2.png](../assets/images/User%20Flow%20Diagrams%202.png)

**User Goal:** Finalizar administrativamente un tour completado, auditar los tiempos reales frente a los proyectados y generar informes técnicos en PDF y CSV para clientes y auditorías de seguridad.

![User Flow Diagrams 3.png](../assets/images/User%20Flow%20Diagrams%203.png)