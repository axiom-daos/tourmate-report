# 4.4. Web Applications UX/UI Design



# 4.4. Web Applications UX/UI Design

## 4.4.1. Web Applications Wireframes

Los siguientes *low-fi wireframes* definen la arquitectura funcional, jerarquía de información, distribución espacial y puntos de interacción de cada vista de la aplicación web de TourMate antes de aplicar la capa visual de alta fidelidad:

- **Wireframe 1 — Inicio de Sesión (Authentication Portal):** Pantalla de acceso centrada con campos de correo electrónico y contraseña, selector de recordatorio de sesión, enlace de recuperación de acceso, botón primario de ingreso (*Login*) y acceso secundario para registro de nuevas agencias.
![wirefrane 1.png](../assets/images/wirefrane%201.png)

- **Wireframe 2 — Centro de Monitoreo en Vivo (Mapa Topográfico y Telemetría):** Vista operativa principal compuesta por barra lateral de navegación, barra superior de estado de expedición, mapa topográfico interactivo central con trazado de ruta, balizas BLE y vectores de alerta por desvío, acompañado de un panel derecho con tarjetas biométricas en vivo por turista.
![wireframe 2.png](../assets/images/wireframe%202.png)

- **Wireframe 3 — Administración y Catálogo de Tours:** Vista tabular administrativa con barra de búsqueda, filtros por dificultad y estado, botón de creación de nuevo tour y tabla paginada que detalla identificador, región, nivel de dificultad, número de puntos BLE, guía asignado y acciones rápidas (ver, editar, duplicar).
![wireframe 3.png](../assets/images/wireframe%203.png)

- **Wireframe 4 — Creación de Tour: Paso 2 (Trazado de Ruta y Checkpoints BLE):** Flujo guiado con mapa interactivo de trazado de ruta y perfil altimétrico de elevación, integrado a un panel lateral de configuración de ruta, región, dificultad y gestión de balizas BLE físicas (UUID, altitud y modo de sincronización).
![wireframe 4.png](../assets/images/wireframe%204.png)

- **Wireframe 5 — Centro de Respuesta ante Alertas e Incidentes:** Módulo de atención dividida por pestañas (*Abiertos* e *Historial Resueltos*) con listado priorizado de incidentes en la columna izquierda y panel de detalle clínico-operativo a la derecha, lista de verificación de protocolo, reporte de acciones y botones de evacuación o cierre.
![wireframe 5.png](../assets/images/wireframe%205.png)

- **Wireframe 6 — Auditoría Operativa y Reportes de Expedición:** Panel analítico con selectores de rango de fechas, tour y guía; tres tarjetas de indicadores clave (tours ejecutados, efectividad de *checkpoints* e incidentes registrados); gráfico comparativo de tiempos proyectados frente a reales; y controles de exportación en CSV y PDF.
![wireframe6.png](../assets/images/wireframe6.png)

- **Wireframe 7 — Registro de Nueva Agencia Operadora (B2B):** Formulario corporativo centrado que recopila razón social, RUC (11 dígitos), región operativa, teléfono, correo institucional, contraseña con indicador de fortaleza, declaración jurada DIRCETUR/MINCETUR y acción de creación de cuenta.
![wireframe 7.png](../assets/images/wireframe%207.png)

- **Wireframe 8 — Recuperación de Contraseña:** Vista simplificada de recuperación de acceso mediante validación de correo corporativo, botón de envío de enlace seguro, mensaje de confirmación y retorno directo al inicio de sesión.
![wireframe 8.png](../assets/images/wireframe%208.png)

- **Wireframe 9 — Detalle Integral del Tour:** Ficha técnica completa de la ruta seleccionada con acciones de duplicación y edición, cuatro tarjetas métricas (región, dificultad, distancia y elevación máxima), listado de *checkpoints* BLE configurados y resumen de logística de personal y capacidad de participantes.
![wireframe 9.png](../assets/images/wireframe%209.png)

- **Wireframe 10 — Gestión de Expedición y Asignación de Nómina:** Interfaz de doble panel para vincular turistas inscritos disponibles (panel izquierdo con búsqueda y estado de pago) con la nómina oficial de la expedición (panel derecho con selector de guía líder VHF, emparejamiento con dispositivos wearables y bloqueo de nómina).
![wireframe 10.png](../assets/images/wireframe%2010.png)

- **Wireframe 11 — Detalle Biométrico Individual del Turista:** Vista clínica focalizada por participante que muestra identificador wearable/UHF, tres tarjetas de métricas en vivo (frecuencia cardíaca, saturación SpO2 y nivel de batería), barra de última sincronización BLE, gráfico histórico de ritmo cardíaco e indicadores complementarios de altitud y recuperación.
![wireframe 11.png](../assets/images/wireframe%2011.png)

- **Wireframe 12 — Registro Manual de Paso Grupal en Checkpoint (Modo Offline):** Formulario de contingencia para operación sin conectividad con selector de punto de control, registro horario por GPS satelital, lista de asistencia y estado físico de los participantes, notas de campo, indicador de búfer local y confirmación de paso.
![wireframe 12.png](../assets/images/wireframe%2012.png)

- **Wireframe 13 — Apertura de Expediente de Incidente en Campo:** Vista rápida de reporte de emergencias con selección de expedición y participante afectado, tipo y prioridad del incidente, telemetría adjunta desde el último nodo BLE, protocolo sugerido y botones para guardar borrador o publicar alerta inmediata.
![wireframe 13.png](../assets/images/wireframe%2013.png)

- **Wireframe 14 — Inventario de Equipos IoT (Wearables y Balizas BLE):** Consola administrativa con pestañas para relojes wearables y balizas de punto de control, tarjetas de resumen operativo (operativos, mantenimiento y batería baja), tabla de estado y asignación de dispositivos, y acceso para registrar nuevo hardware.
![wireframe 14.png](../assets/images/wireframe%2014.png)

- **Wireframe 15 — Ajustes de Agencia y Reglas de Monitoreo Preventivo:** Panel de configuración dividido en dos bloques: datos corporativos y canal radial VHF de la agencia (izquierda), y umbrales parametrizables de alerta temprana para frecuencia cardíaca, SpO2, desvío de ruta y tiempo máximo sin sincronización BLE (derecha).
![wireframe 15.png](../assets/images/wireframe%2015.png)



## 4.4.2. Web Applications Wireflow Diagrams

User Goal: Crear una ruta comercial con puntos de control BLE preconfigurados, verificar el inventario de hardware IoT y conformar el grupo de turistas asignando dispositivos y un guía líder antes de la salida a campo.
![wireflow 1.png](../assets/images/wireflow%201.png)

User Goal: Supervisar la posición y constantes vitales de los participantes en rutas de baja conectividad, detectar desvíos o anomalías biométricas de manera oportuna y ejecutar el protocolo de emergencia hasta el cierre formal del incidente.
![wireflow 2.png](../assets/images/wireflow%202.png)

User Goal: Finalizar administrativamente un tour completado, auditar los tiempos reales frente a los proyectados y generar informes técnicos en PDF y CSV para clientes y auditorías de seguridad.
![wireflow 3.png](../assets/images/wireflow%203.png)

## 4.4.3. Web Applications Mock-ups

Los *high-fi mock-ups* materializan la identidad visual de TourMate definida en la sección 4.1 (*Branding*, paleta cromática basada en verde bosque `#29433A`, superficies claras `#F8F7F2`/`#FFFFFF` y semántica de alertas en rojo/ámbar/esmeralda, junto con tipografía legible) aplicada sobre la estructura funcional validada en los *wireframes*. Cada pantalla implementa principios de diseño inclusivo, contraste accesible, arquitectura de información clara y adaptabilidad *responsive* en web:

- **Mock-up 1 — Inicio de Sesión:** Portal de autenticación de alta fidelidad con jerarquía visual limpia, tarjeta centrada de acceso para agencias y guías, enlaces secundarios de recuperación de clave y registro B2B.
![mock-up 1.png](../assets/images/mock-up%201.png)

- **Mock-up 2 — Centro de Monitoreo en Vivo (Mapa Topográfico y Telemetría):** Interfaz operativa con mapa topográfico interactivo, trazado georreferenciado de ruta (*Mollepata* – *Soraypampa*), visualización de balizas BLE, vector de alerta por desvío (`120 m`) y tarjetas laterales con frecuencia cardíaca, SpO2 y batería en tiempo real.
![mock-up 2.png](../assets/images/mock-up%202.png)

- **Mock-up 3 — Administración y Catálogo de Tours:** Tabla interactiva estilizada con insignias semánticas por dificultad (*Difícil*, *Moderado*) y estado (*Activo*, *Borrador*, *En Revisión*), filtros combinados y controles rápidos de gestión de catálogo.
![mock-up 3.png](../assets/images/mock-up%203.png)

- **Mock-up 4 — Creación de Tour: Paso 2 (Trazado de Ruta y Checkpoints BLE):** Asistente de creación con editor cartográfico de puntos de control, gráfico altimétrico de elevación acumulado y panel derecho de asignación de balizas físicas BLE (UUID, altitud en msnm y sincronización).
![mock-up 4.png](../assets/images/mock-up%204.png)

- **Mock-up 5 — Centro de Respuesta ante Alertas e Incidentes:** Consola de emergencia con tarjetas priorizadas por severidad (`CRÍTICO`), ficha médica/biométrica del turista afectado, lista de verificación guiada de tres pasos y acciones directas de evacuación o cierre documentado.
![mock-up 5.png](../assets/images/mock-up%205.png)

- **Mock-up 6 — Auditoría Operativa y Reportes de Expedición:** Tablero post-expedición con tarjetas KPI de cumplimiento (`98.2 %` efectividad de *checkpoints*), gráfico comparativo de tiempo real vs. proyectado por tramo y botones de descarga formal en CSV y PDF.
![mock-up 6.png](../assets/images/mock-up%206.png)

- **Mock-up 7 — Registro de Nueva Agencia Operadora (B2B):** Formulario de alta empresarial con validación de formato RUC (11 dígitos), medidor visual de fortaleza de contraseña, selección de región operativa y aceptación explícita de autorización DIRCETUR/MINCETUR.
![mock-up 7.png](../assets/images/mock-up%207.png)

- **Mock-up 8 — Recuperación de Contraseña:** Pantalla de restablecimiento de credenciales con indicador visual de correo verificado (`VERIFICADO`), confirmación inmediata de envío del enlace de recuperación y retorno seguro al login.
![mock-up 8.png](../assets/images/mock-up%208.png)

- **Mock-up 9 — Detalle Integral del Tour:** Vista consolidada de la expedición (*Salkantay Trek 5 Días / 4 Noches*) con tarjetas métricas clave, listado secuencial de los 8 puntos de control BLE configurados y resumen de logística asignada.
![mock-up 9.png](../assets/images/mock-up%209.png)

- **Mock-up 10 — Gestión de Expedición y Asignación de Nómina:** Tablero maestro-detalle para conformar expediciones mediante asignación directa de turistas pagados al grupo oficial, selección de guía líder con canal VHF y emparejamiento nominal de dispositivos wearables (`W-01`..`W-03`).
![mock-up 10.png](../assets/images/mock-up%2010.png)

- **Mock-up 11 — Detalle Biométrico Individual del Turista:** Ficha clínica detallada del participante con tarjetas destacadas de signos vitales (`78 bpm`, `97 % SpO2`, `88 %` batería), historial gráfico de frecuencia cardíaca de las últimas 4 horas y registro de última sincronización BLE.
![mock-up 11.png](../assets/images/mock-up%2011.png)

- **Mock-up 12 — Registro Manual de Paso Grupal en Checkpoint (Modo Offline):** Vista de contingencia diseñada para operación en campo sin red celular, con confirmación de asistencia grupal, marca horaria satelital GPS e indicador de respaldo en memoria local previo a la sincronización.
![mock-up 12.png](../assets/images/mock-up%2012.png)

- **Mock-up 13 — Apertura de Expediente de Incidente en Campo:** Formulario ágil para reportar incidencias durante la ruta asociando expedición, turista, wearable, severidad y protocolo de contingencia sugerido (`PCO-EMERG-04`), con opción de borrador o publicación inmediata.
![mock-up 13.png](../assets/images/mock-up%2013.png)

- **Mock-up 14 — Inventario de Equipos IoT (Wearables y Balizas BLE):** Consola de gestión de activos físicos con estado de carga, modelo, último ping de sincronización, turista o punto asignado e indicadores preventivos de mantenimiento o batería baja.
![mock-up 14.png](../assets/images/mock-up%2014.png)

- **Mock-up 15 — Ajustes de Agencia y Reglas de Monitoreo Preventivo:** Módulo de configuración operativa donde el dueño de agencia actualiza sus datos institucionales/VHF y personaliza los umbrales de alerta temprana (taquicardia, hipoxia, desvío geográfico y latencia BLE).
![mock-up 15.png](../assets/images/mock-up%2015.png)

## 4.4.4. Web Applications User Flow Diagrams

User Goal: Crear una ruta comercial con puntos de control BLE preconfigurados, verificar el inventario de hardware IoT y conformar el grupo de turistas asignando dispositivos y un guía líder antes de la salida a campo.
![User Flow Diagrams 1.png](../assets/images/User%20Flow%20Diagrams%201.png)

User Goal: Supervisar la posición y constantes vitales de los participantes en rutas de baja conectividad, detectar desvíos o anomalías biométricas de manera oportuna y ejecutar el protocolo de emergencia hasta el cierre formal del incidente.
![User Flow Diagrams 2.png](../assets/images/User%20Flow%20Diagrams%202.png)

User Goal: Finalizar administrativamente un tour completado, auditar los tiempos reales frente a los proyectados y generar informes técnicos en PDF y CSV para clientes y auditorías de seguridad.
![User Flow Diagrams 3.png](../assets/images/User%20Flow%20Diagrams%203.png)