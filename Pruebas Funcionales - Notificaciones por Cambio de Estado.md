# Pruebas Funcionales — Notificaciones por Cambio de Estado

| Campo               | Valor                                                            |
|---------------------|-------------------------------------------------------------------|
| Versión             | 1.0                                                                |
| Fecha               | 2026-07-08                                                         |
| Estado              | Definición                                                         |
| Documento base      | [Notificaciones por Cambio de Estado.md](./Notificaciones%20por%20Cambio%20de%20Estado.md) (v1.0) |
| Autor               | QA                                                                  |
| Rol de referencia   | Analista de Pruebas Funcionales (caja negra, basado en CA/RN)      |

---

## 1. Objetivo

Definir los casos de prueba funcionales necesarios para validar RF-01 (Notificaciones por Cambio de Estado) y RF-02 (Centro de Notificaciones en InnovApp y Business Suite), a partir de las Reglas de Negocio (RN) y Criterios de Aceptación (CA) descritos en el documento base, y estimar el esfuerzo de ejecución para un único colaborador de QA.

## 2. Alcance de las pruebas

**Incluye:**
- Validación funcional de la tabla de disparadores de RF-01: por cada uno de los estatus incluidos en la tabla, para las tres entidades (Ticket, Solicitud de Servicio — Proyecto, Solicitud de Servicio — Equipo de Cómputo), que se genere (o no) notificación en cada canal (Push + Centro de Notificaciones, Correo electrónico) conforme corresponda.
- Validación de que el motivo capturado por el usuario se incluye en la notificación cuando la transición es Cancelado, Autorización Rechazada o Stop Estratégico (CA-1.1.6).
- Validación de que los estatus no incluidos en la tabla de disparadores no generan notificación por ningún canal (CA-1.1.7).
- Validación funcional del Centro de Notificaciones (RF-02): indicador con contador, listado con secciones "No Leídas"/"Leídas", campos de cada entrada, detalle y navegación a Trayectoria, gestión de Leído/No Leído (automática y manual), acciones "Marcar leídas", eliminación individual y "Limpiar todas", protección de las notificaciones no leídas ante eliminación, y vista de estado vacío.
- Validación de la consistencia multiplataforma (InnovApp y Business Suite) del estado de lectura y de la eliminación de notificaciones (RN-2.8, RN-2.12).
- Validación del alcance por usuario (RN-2.1): el Centro de Notificaciones solo muestra notificaciones de peticiones donde el usuario autenticado es quien reporta.
- Validación de las dos fuentes adicionales de entradas al Centro de Notificaciones: actividad de Ticket marcada "Notificación a usuario" y registro de Seguimiento Ejecutivo marcado "Notificar a Usuario".

**No incluye:**
- **Anexo A (Mecanismo de Envío de Notificaciones — Cola de Mensajes)**: es un requerimiento técnico no funcional; su comportamiento (publicación en cola, payload estandarizado, resiliencia ante canal caído) no es observable ni verificable mediante pruebas funcionales de caja negra desde la UI. Se excluye del alcance de este documento; de requerirse validación, correspondería a pruebas técnicas/de integración a cargo de desarrollo.
- El diseño visual y de contenido exacto (mensaje, colores, ícono) de cada entrada del Centro de Notificaciones, de las notificaciones Push, ni de la vista de estado vacío (definidos por UI/UX).
- El contenido exacto (redacción, plantilla, diseño) de los correos electrónicos.
- El flujo completo de estados de la petición, el Ticket y la Solicitud de Servicio (variantes Proyecto y Equipo de Cómputo); solo se usan como mecanismo para llevar cada entidad a los estatus necesarios para validar este RF.
- El Bloque de Notificación del timeline de Trayectoria en sí (su contenido/condiciones ya existentes); solo se valida que el mismo evento también genere entrada en el Centro de Notificaciones.
- El catálogo de estados (color, ícono) del cual el Centro de Notificaciones toma el ícono/color de cada entrada.
- Pruebas de carga, rendimiento o seguridad (penetration testing).
- Un segundo ciclo de retest de defectos ni regresión formal; el estimado cubre únicamente el diseño de este documento y **una primera pasada de ejecución**.
- El despliegue en sí de los cambios de RF-01/RF-02 en el ambiente de QA/Staging (responsabilidad de desarrollo/infraestructura); se asume completado antes de iniciar la preparación de datos (ver Supuesto 1).

## 3. Supuestos y prerrequisitos

1. El ambiente de pruebas (QA/Staging) tiene desplegados los cambios de RF-01 y RF-02 en InnovApp y Business Suite. **Nota:** a la fecha de este documento, el Centro de Notificaciones no existe en el código fuente (desarrollo 100% nuevo) y el estatus "Autorización Financiera" del Ticket tampoco existe todavía en el catálogo de estatus del sistema (está definido como estatus **nuevo** en el documento de flujo de estados, fuera del alcance de este RF); ambos deben estar disponibles antes de ejecutar los casos que dependen de ellos (ver Riesgos, Sección 9).
2. Existen al menos **2 usuarios de prueba distintos que reportan** ("Usuario A" y "Usuario B"), cada uno con capacidad de registrar peticiones, para validar el alcance por usuario (CA-2.1.5).
3. El "Usuario A" cuenta con acceso simultáneo a InnovApp (dispositivo físico o emulador, con notificaciones Push habilitadas) y a Business Suite (web), con las mismas credenciales, para validar la consistencia multiplataforma (RN-2.8, RN-2.12).
4. Se cuenta con acceso a la bandeja de correo del Usuario A (o a un buzón de pruebas configurado para recibir sus notificaciones) para confirmar el envío/no envío de correo según la tabla de disparadores.
5. Existe al menos **1 usuario con rol de agente de Ticket** con acceso a registrar una actividad marcada "Notificación a usuario" (campo `EnviarNotificacion` ya existente en el sistema), y **1 usuario con rol de responsable de Seguimiento Ejecutivo** con acceso a marcar un registro como "Notificar a Usuario" (mismo campo, ya existente para Solicitud de Servicio).
6. Es posible llevar (o el equipo de datos/QA prepara de antemano) peticiones de prueba del Usuario A hasta cada uno de los estatus disparadores señalados en la tabla de RF-01, para las tres entidades, así como a al menos un estatus no incluido en dicha tabla por entidad (para CA-1.1.7).
7. El mecanismo de correo ya existente (reutilizado por este RF) está operativo en el ambiente de pruebas.
8. El panel de "Trayectoria" (documentado en el RF de Rediseño UX-UI de Mis Tickets) está disponible en el ambiente, ya que es el destino de navegación al abrir el detalle de una notificación (Componente 3 de RF-02); a la fecha de este documento dicho panel tampoco existe en el código fuente y depende de su propio RF (ver Riesgos, Sección 9).

Si alguno de estos supuestos no se cumple al iniciar la ejecución, el tiempo estimado en la Sección 8 deberá ajustarse.

## 4. Preparación de ambiente y datos de prueba

Este RF requiere llevar entidades a un número elevado de estatus específicos (17 estatus disparadores distintos entre las tres entidades, más estatus no disparadores de control), por lo que la preparación de datos se estima de forma explícita, igual que en otros documentos de pruebas de este proyecto con requisitos de datos variados.

| Actividad | Detalle | Estimado |
|---|---|---|
| Confirmar despliegue de RF-01/RF-02 y del panel de Trayectoria | Verificar con desarrollo que los tres elementos estén desplegados en InnovApp y Business Suite antes de iniciar | 0.02 día |
| Preparar usuarios de prueba | Confirmar/crear Usuario A y Usuario B (reportan), usuario agente de Ticket, usuario responsable de Seguimiento Ejecutivo; habilitar Push en el dispositivo/emulador de Usuario A y confirmar acceso a su bandeja de correo | 0.06 día |
| Preparar Tickets en cada estatus disparador | Llevar Tickets del Usuario A a Registrado, Autorización Financiera, Autorización Rechazada, En Espera, En Validación y Atendido (6 registros) | 0.15 día |
| Preparar Solicitudes de Servicio — Proyecto en cada estatus disparador | Llevar SS-Proyecto del Usuario A a Registrado, Autorización Rechazada, Cancelado, Análisis Técnico, Stop Estratégico y Entregado (6 registros) | 0.15 día |
| Preparar Solicitudes de Servicio — Equipo de Cómputo en cada estatus disparador | Llevar SS-EC del Usuario A a Registrado, Autorización Rechazada, Cancelado, Pendiente de Surtir y Entregado (5 registros) | 0.13 día |
| Preparar estatus no disparadores (caso negativo) | Un Ticket, una SS-Proyecto y una SS-EC en un estatus fuera de la tabla de disparadores (por ejemplo Investigación CAU, En Proceso, Proceso Compra) | 0.06 día |
| Preparar actividad de Ticket y registro de Seguimiento Ejecutivo con notificación marcada | Registrar una actividad de Ticket con "Notificación a usuario" y un registro de Seguimiento Ejecutivo con "Notificar a Usuario" | 0.04 día |
| Generar notificaciones adicionales para prueba de orden | Asegurar al menos 3 notificaciones generadas en momentos distintos, para validar el orden descendente por fecha (RN-2.4) | 0.03 día |
| **Subtotal preparación de ambiente y datos** |  | **≈ 0.64 día** |

## 5. Estrategia

- Pruebas funcionales de caja negra: un caso de prueba por cada Criterio de Aceptación del documento base, agrupando en un mismo caso los distintos canales que aplican a una misma transición de estatus (para no duplicar innecesariamente la preparación de datos), más casos adicionales para Reglas de Negocio no cubiertas explícitamente por un CA (p. ej. RN-2.4, campos del listado).
- Ejecución manual, un solo colaborador, con evidencia (capturas de pantalla, y del correo recibido cuando aplique) por caso.
- Prioridad **Alta** para los casos que validan el disparo/no disparo de notificación por estatus y entidad, y las reglas de protección de no leídas; **Media** para componentes del listado, consistencia multiplataforma y casos de Seguimiento Ejecutivo/actividad; **Baja** para verificaciones puramente visuales ya cubiertas indirectamente por otro caso.

*Nota: los estimados se expresan en días considerando una jornada laboral de 8 horas (480 minutos = 1 día).*

## 6. Casos de prueba — RF-01 Notificaciones por Cambio de Estado

### Ticket

| ID | Caso de prueba | Pasos resumidos | Resultado esperado | CA / RN | Prioridad | Estimado |
|----|-----------------|------------------|---------------------|---------|-----------|----------|
| TC-01.01 | Ticket → Registrado | Llevar un Ticket del Usuario A a estatus Registrado | Se genera Push, entrada en Centro de Notificaciones y correo electrónico | CA-1.1.1 / CA-1.1.2 | Alta | 0.03 día |
| TC-01.02 | Ticket → Autorización Financiera | Llevar el Ticket a Autorización Financiera | Se genera Push y entrada en Centro de Notificaciones; **no** se envía correo | CA-1.1.1 / CA-1.1.3 | Alta | 0.03 día |
| TC-01.03 | Ticket → Autorización Rechazada | Llevar el Ticket a Autorización Rechazada capturando motivo | Se genera Push y entrada en Centro de Notificaciones con el motivo incluido; **no** se envía correo | CA-1.1.1 / CA-1.1.3 / CA-1.1.6 | Alta | 0.04 día |
| TC-01.04 | Ticket → En Espera | Llevar el Ticket a En Espera | Se genera Push y entrada en Centro de Notificaciones; **no** se envía correo | CA-1.1.1 / CA-1.1.3 | Alta | 0.03 día |
| TC-01.05 | Ticket → En Validación | Llevar el Ticket a En Validación | Se genera Push y entrada en Centro de Notificaciones; **no** se envía correo | CA-1.1.1 / CA-1.1.3 | Alta | 0.03 día |
| TC-01.06 | Ticket → Atendido | Llevar el Ticket a Atendido | Se genera Push, entrada en Centro de Notificaciones y correo electrónico | CA-1.1.1 / CA-1.1.2 | Alta | 0.03 día |

**Subtotal Ticket:** 6 casos — **0.19 día**

### Solicitud de Servicio — Proyecto

| ID | Caso de prueba | Pasos resumidos | Resultado esperado | CA / RN | Prioridad | Estimado |
|----|-----------------|------------------|---------------------|---------|-----------|----------|
| TC-01.07 | SS-Proyecto → Registrado | Llevar una SS-Proyecto del Usuario A a Registrado | Se genera notificación en los tres canales (Push, Centro de Notificaciones, correo) | CA-1.1.4 | Alta | 0.04 día |
| TC-01.08 | SS-Proyecto → Autorización Rechazada | Llevar la SS-Proyecto a Autorización Rechazada capturando motivo | Se genera notificación en los tres canales, con el motivo incluido | CA-1.1.4 / CA-1.1.6 | Alta | 0.05 día |
| TC-01.09 | SS-Proyecto → Cancelado | Llevar la SS-Proyecto a Cancelado capturando motivo | Se genera notificación en los tres canales, con el motivo incluido | CA-1.1.4 / CA-1.1.6 | Alta | 0.05 día |
| TC-01.10 | SS-Proyecto → Análisis Técnico | Llevar la SS-Proyecto a Análisis Técnico | Se genera notificación en los tres canales | CA-1.1.4 | Alta | 0.04 día |
| TC-01.11 | SS-Proyecto → Stop Estratégico | Llevar la SS-Proyecto a Stop Estratégico capturando motivo | Se genera notificación en los tres canales, con el motivo incluido | CA-1.1.4 / CA-1.1.6 | Alta | 0.05 día |
| TC-01.12 | SS-Proyecto → Entregado | Llevar la SS-Proyecto a Entregado | Se genera notificación en los tres canales | CA-1.1.4 | Alta | 0.04 día |

**Subtotal SS-Proyecto:** 6 casos — **0.27 día**

### Solicitud de Servicio — Equipo de Cómputo

| ID | Caso de prueba | Pasos resumidos | Resultado esperado | CA / RN | Prioridad | Estimado |
|----|-----------------|------------------|---------------------|---------|-----------|----------|
| TC-01.13 | SS-EC → Registrado | Llevar una SS-EC del Usuario A a Registrado | Se genera notificación en los tres canales | CA-1.1.5 | Alta | 0.04 día |
| TC-01.14 | SS-EC → Autorización Rechazada | Llevar la SS-EC a Autorización Rechazada capturando motivo | Se genera notificación en los tres canales, con el motivo incluido | CA-1.1.5 / CA-1.1.6 | Alta | 0.05 día |
| TC-01.15 | SS-EC → Cancelado | Llevar la SS-EC a Cancelado capturando motivo | Se genera notificación en los tres canales, con el motivo incluido | CA-1.1.5 / CA-1.1.6 | Alta | 0.05 día |
| TC-01.16 | SS-EC → Pendiente de Surtir | Llevar la SS-EC a Pendiente de Surtir | Se genera notificación en los tres canales | CA-1.1.5 | Alta | 0.04 día |
| TC-01.17 | SS-EC → Entregado | Llevar la SS-EC a Entregado | Se genera notificación en los tres canales | CA-1.1.5 | Alta | 0.04 día |

**Subtotal SS-EC:** 5 casos — **0.22 día**

### Estatus sin notificación (caso negativo)

| ID | Caso de prueba | Pasos resumidos | Resultado esperado | CA / RN | Prioridad | Estimado |
|----|-----------------|------------------|---------------------|---------|-----------|----------|
| TC-01.18 | Ticket en estatus no disparador | Llevar un Ticket a un estatus fuera de la tabla (p. ej. Investigación CAU) | No se genera Push, entrada en Centro de Notificaciones ni correo por ese cambio | CA-1.1.7 | Media | 0.03 día |
| TC-01.19 | SS-Proyecto en estatus no disparador | Llevar una SS-Proyecto a un estatus fuera de la tabla (p. ej. En Proceso) | No se genera notificación en ningún canal por ese cambio | CA-1.1.7 | Media | 0.03 día |
| TC-01.20 | SS-EC en estatus no disparador | Llevar una SS-EC a un estatus fuera de la tabla (p. ej. Proceso Compra) | No se genera notificación en ningún canal por ese cambio | CA-1.1.7 | Media | 0.03 día |

**Subtotal casos negativos:** 3 casos — **0.09 día**

**Subtotal RF-01:** 20 casos — **0.77 día**

## 7. Casos de prueba — RF-02 Centro de Notificaciones

### US-2.1 Bandeja centralizada

| ID | Caso de prueba | Pasos resumidos | Resultado esperado | CA / RN | Prioridad | Estimado |
|----|-----------------|------------------|---------------------|---------|-----------|----------|
| TC-02.01 | Entrada generada tras cambio de estatus | Sobre una de las transiciones ya ejecutadas en la Sección 6 (p. ej. TC-01.01), consultar el Centro de Notificaciones | La transición aparece como entrada nueva en el Centro de Notificaciones del Usuario A | CA-2.1.1 | Alta | 0.02 día |
| TC-02.02 | Entrada desde actividad de Ticket | El agente registra una actividad marcada "Notificación a usuario" sobre un Ticket del Usuario A | Se crea entrada nueva en el Centro de Notificaciones del Usuario A, además del Bloque de Notificación en el timeline de Trayectoria | CA-2.1.2 | Media | 0.04 día |
| TC-02.03 | Entrada desde Seguimiento Ejecutivo | El responsable captura un registro de Seguimiento Ejecutivo con "Notificar a Usuario" marcado, sobre una SS del Usuario A | Se crea entrada nueva en el Centro de Notificaciones del Usuario A, además del Bloque de Notificación en el timeline | CA-2.1.3 | Media | 0.04 día |
| TC-02.04 | Disponibilidad multiplataforma de una misma entrada | Generar una notificación y consultarla primero en InnovApp y después en Business Suite (o viceversa) | La misma entrada está disponible en ambas plataformas | CA-2.1.4 | Alta | 0.04 día |
| TC-02.05 | Alcance por usuario | El Usuario B consulta su propio Centro de Notificaciones | No se muestra ninguna notificación de peticiones reportadas por el Usuario A | CA-2.1.5 | Alta | 0.03 día |
| TC-02.06 | Estado vacío sin notificaciones previas | Un usuario que nunca ha tenido notificaciones consulta el Centro de Notificaciones en InnovApp y en Business Suite | Se muestra la vista de estado vacío en ambas plataformas, en lugar del listado | CA-2.1.6 | Alta | 0.03 día |
| TC-02.07 | Orden del listado | Con al menos 3 notificaciones generadas en momentos distintos (preparadas en Sección 4), consultar el listado | Las notificaciones se muestran ordenadas de la más reciente a la más antigua | RN-2.4 | Media | 0.03 día |
| TC-02.08 | Secciones, contadores y campos del listado | Con notificaciones en ambos estados, abrir el listado y revisar secciones y campos de cada entrada | Se muestran las secciones "No Leídas"/"Leídas" con su contador respectivo; cada entrada muestra ícono/color, título, mensaje, folio relacionado, fecha/hora y estado de lectura | RN-2.2 (tabla de campos) | Media | 0.04 día |
| TC-02.09 | Detalle y navegación a Trayectoria | Seleccionar una notificación del listado | El sistema navega al detalle de Trayectoria de la petición/Ticket/SS relacionada, ubicando el nodo del timeline correspondiente al evento | Componente 3 (Detalle y navegación) | Alta | 0.03 día |

**Subtotal US-2.1:** 9 casos — **0.30 día**

### US-2.2 Gestión de Leído / No Leído

| ID | Caso de prueba | Pasos resumidos | Resultado esperado | CA / RN | Prioridad | Estimado |
|----|-----------------|------------------|---------------------|---------|-----------|----------|
| TC-02.10 | Contador de no leídas | Con notificaciones "No Leídas" existentes, consultar el indicador (campana) | El contador refleja la cantidad de notificaciones "No Leídas" | CA-2.2.1 | Alta | 0.02 día |
| TC-02.11 | Marca automática al abrir detalle | Seleccionar una notificación "No Leída" y navegar a su detalle | La notificación cambia a estado "Leído" | CA-2.2.2 | Alta | 0.03 día |
| TC-02.12 | Marca manual sin abrir detalle | Sobre una notificación "No Leída", usar la acción de marcar como leída sin abrir el detalle | La notificación cambia a "Leído" y el contador se actualiza | CA-2.2.3 | Alta | 0.03 día |
| TC-02.13 | Ausencia de contador sin pendientes | Sin notificaciones "No Leídas", consultar el indicador | El contador no se muestra | CA-2.2.4 | Media | 0.02 día |
| TC-02.14 | Consistencia de lectura entre plataformas | Marcar una notificación como "Leído" en InnovApp y consultar de inmediato en Business Suite (y viceversa) | La notificación se muestra como "Leído" en ambas plataformas y no se contabiliza en el contador de no leídas de ninguna de las dos | CA-2.2.5 | Alta | 0.04 día |

**Subtotal US-2.2:** 5 casos — **0.14 día**

### US-2.3 Marcar leídas, eliminar y "Limpiar todas"

| ID | Caso de prueba | Pasos resumidos | Resultado esperado | CA / RN | Prioridad | Estimado |
|----|-----------------|------------------|---------------------|---------|-----------|----------|
| TC-02.15 | Sin acción de eliminar sobre no leídas | Consultar las acciones disponibles sobre una notificación de la sección "No Leídas" | No se ofrece la acción de eliminar para esa notificación | CA-2.3.1 | Alta | 0.02 día |
| TC-02.16 | Eliminación individual y consistencia multiplataforma | Eliminar una notificación de la sección "Leídas" desde una plataforma y consultar la otra | La notificación se elimina del listado en ambas plataformas (InnovApp y Business Suite) | CA-2.3.2 | Alta | 0.04 día |
| TC-02.17 | Marcar leídas (acción masiva) | Con notificaciones en "No Leídas", ejecutar "Marcar leídas" | Todas las notificaciones de "No Leídas" cambian a "Leído", el contador queda en cero y pasan a la sección "Leídas" | CA-2.3.3 | Alta | 0.03 día |
| TC-02.18 | "Limpiar todas" respeta las no leídas | Con notificaciones en ambas secciones, ejecutar "Limpiar todas" | Se eliminan únicamente las notificaciones de "Leídas"; las de "No Leídas" permanecen sin cambios | CA-2.3.4 | Alta | 0.03 día |
| TC-02.19 | "Limpiar todas" sin no leídas → estado vacío | Sin notificaciones en "No Leídas", ejecutar "Limpiar todas" | Se eliminan todas las notificaciones y el sistema muestra la vista de estado vacío, en InnovApp y en Business Suite | CA-2.3.5 | Media | 0.03 día |
| TC-02.20 | Estado vacío tras eliminar la última notificación individual | Sin notificaciones en "No Leídas", eliminar de forma individual la última notificación restante de "Leídas" | El listado queda sin notificaciones y se muestra la vista de estado vacío | CA-2.3.6 | Media | 0.03 día |

**Subtotal US-2.3:** 6 casos — **0.18 día**

**Subtotal RF-02:** 20 casos — **0.62 día**

## 8. Estimación de esfuerzo (1 colaborador de QA)

| Actividad | Estimado |
|---|---|
| Revisión del documento de requerimientos y de este documento de pruebas | 0.06 día |
| Preparación de ambiente y datos de prueba (Sección 4) | 0.64 día |
| Ejecución de casos RF-01 (20 casos) | 0.77 día |
| Ejecución de casos RF-02 (20 casos) | 0.62 día |
| Registro de resultados y evidencias (capturas por caso, comprobante de correo, bitácora de ejecución) | 0.20 día |
| Reporte de defectos encontrados (si los hubiera) | 0.10 día |
| **Total estimado — primera pasada de ejecución (40 casos)** | **≈ 2.39 días laborales** |

Este estimado **no incluye**:
- Validación del Anexo A (cola de mensajes); ver Sección 2.
- El despliegue en sí de los cambios de RF-01/RF-02 en el ambiente de QA/Staging, ni del panel de Trayectoria (ver Supuestos 1 y 8).
- Retest de defectos ni regresión formal; deberá estimarse aparte según el número y severidad de los defectos encontrados en la primera pasada.

## 9. Riesgos / notas

- **Dependencias sobre RFs no incluidos en este documento, aún no desarrollados:** al revisar el código fuente actual se confirmó que (a) el estatus "Autorización Financiera" del Ticket no existe todavía en el catálogo de estatus del sistema —está definido como estatus nuevo en el documento de flujo de estados vigente, fuera de este RF— y (b) el panel de "Trayectoria" (destino de navegación de toda notificación, Componente 3 de RF-02) tampoco existe en el código fuente; ambos dependen de sus propios RFs. Si cualquiera de los dos no está desplegado al iniciar la ejecución, los casos TC-01.02 y TC-02.09 (además de la navegación implícita en el resto de los casos de RF-02) deberán reprogramarse o ejecutarse de forma parcial.
- **El Centro de Notificaciones es desarrollo 100% nuevo:** no existe hoy ningún componente de bandeja, campana o listado de notificaciones en el código fuente; todos los casos de la Sección 7 (RF-02) dependen de que esta funcionalidad quede completamente construida antes de iniciar su ejecución, no solo desplegada de forma parcial.
- **Mecanismos que sí existen y se reutilizan (menor riesgo):** el envío de correo (helper ya usado en el flujo de Ticket) y el campo "Notificación a usuario"/"Notificar a Usuario" en actividades de Ticket y en Seguimiento Ejecutivo ya existen en el sistema; esto reduce el riesgo de que TC-01.01, TC-01.06, TC-02.02 y TC-02.03 encuentren un mecanismo base inexistente, aunque los puntos de disparo exactos definidos por este RF sí son nuevos y deben confirmarse contra el código antes de dar por válido un caso.
- **Volumen de datos de prueba:** este RF requiere 17 combinaciones distintas de entidad/estatus disparador más 3 de control (Sección 4); si llevar una entidad a un estatus específico requiere pasar por varios pasos previos o depender de otro rol/área (autorización, agente CAU, etc.), el tiempo real de preparación puede superar el estimado de 0.64 día.
- **Verificación de Push y correo reales:** los casos que verifican Push dependen de un dispositivo/emulador con InnovApp instalado y notificaciones habilitadas (Supuesto 3); los que verifican correo dependen de acceso a la bandeja del Usuario A (Supuesto 4). Si alguno de los dos no está disponible, esos casos deberán limitarse a validar únicamente la entrada en el Centro de Notificaciones, y se debe dejar constancia explícita de la verificación no realizada en la bitácora de ejecución.
- Los casos están diseñados 1:1 (o agrupados por transición) contra los CA/RN del documento base; cualquier cambio en la versión del documento base (actualmente v1.0) debe reflejarse actualizando esta tabla.
