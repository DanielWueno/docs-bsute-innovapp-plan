# Requerimientos Funcionales — Rediseño UX/UI de "Mis Tickets": Línea de Tiempo de Trayectoria

| Campo       | Valor                                                            |
|-------------|-------------------------------------------------------------------|
| Versión     | 1.0                                                                |
| Fecha       | 2026-07-07                                                         |
| Estado      | Definición                                                         |
| Módulo      | Innovación & Negocios — Cómputo / Gestión de Proyectos             |
| Autor       | Análisis de Negocio                                                |

---

## 1. Propósito del documento

Este documento describe un único requerimiento funcional:

- **RF-01 — Rediseño UX/UI de "Mis Tickets": Línea de tiempo de Trayectoria**, que rediseña el panel de Trayectoria de la pantalla "Mis Tickets" para presentar el historial de una petición como una línea de tiempo (timeline), integrando en un mismo componente por evento el cambio de estatus, el detalle de autorizadores digitales, las notificaciones dirigidas a quien reporta y los documentos/evidencias asociados a ese evento.

El objetivo es que cualquier persona del negocio pueda entender, sin necesidad de consultar otro documento, qué información debe mostrar cada componente del timeline y cómo reacciona a los datos del proceso, sin depender del detalle completo de los flujos de estados de cada entidad.

## 2. Alcance del documento

**Incluye:**
- El diseño funcional del panel de Trayectoria de "Mis Tickets" como línea de tiempo (timeline), aplicable a la petición del cliente, al Ticket y a la Solicitud de Servicio (variantes Proyecto y Equipo de Cómputo).
- La especificación de los componentes del timeline: el nodo de evento, el bloque de Autorizaciones Digitales, el bloque de Notificación, el bloque de Documentos/Evidencias y el panel "Información del ticket".
- El bloque de Validación de Usuario que aparece en el nodo "En Validación" del Ticket.
- Las reglas de negocio y los Criterios de Aceptación asociados a este requerimiento.
- Qué información debe mostrar cada componente y cómo reacciona a los datos del proceso (contenido, condiciones de aparición, origen del dato).

**No incluye:**
- El diseño visual/maquetas gráficas de las vistas (mockups pixel-perfect, paleta de colores exacta, tipografía, espaciados); únicamente el comportamiento funcional de los componentes.
- El comportamiento de la acción que permite al propio usuario cancelar su petición; dicha acción se renderiza visualmente dentro del mismo panel de Trayectoria, pero su lógica (visibilidad, validaciones, catálogo de causas) está documentada aparte y no forma parte de este requerimiento.
- El flujo completo de estados de la petición del cliente, el Ticket y la Solicitud de Servicio; este documento únicamente consume esos estatus como fuente de datos del timeline, sin redefinir el flujo ni las condiciones de cada transición.
- El catálogo administrable de estados (nombre, color, ícono) del cual el timeline toma la configuración visual de cada nodo; se referencia únicamente como el origen de esos datos.
- El mecanismo de notificaciones (Push, correo electrónico, Centro de Notificaciones); se referencia únicamente como un canal ya existente, distinto de los bloques de información del timeline.
- La Encuesta de Satisfacción al cierre del Ticket; se referencia únicamente para distinguirla del bloque de Validación de Usuario, ya que ambas son secciones distintas dentro de la Trayectoria.

## 3. Entidades y conceptos a los que aplica

Para que este documento se entienda sin depender de otros, se definen los siguientes conceptos:

- **Petición del cliente**: registro que crea el usuario al solicitar un servicio; según su clasificación deriva en un Ticket o en una Solicitud de Servicio.
- **Ticket**: registro derivado de la petición del cliente para soporte/acceso, aplicable de forma unificada a tickets internos y externos.
- **Solicitud de Servicio**: registro derivado de la petición del cliente, en su variante **Proyecto** o en su variante **Equipo de Cómputo (EC)**.
- **Usuario que reporta**: la persona que registró la petición del cliente y para quien se construye la Trayectoria descrita en este documento.
- **Trayectoria**: panel de seguimiento visual del historial de estatus de la petición, el Ticket o la Solicitud de Servicio, al que accede el usuario que reporta desde "Mis Tickets".
- **Bitácora de estatus**: registro histórico, ya existente, de cada transición de estatus de una entidad (quién la ejecutó y cuándo); el timeline de este documento se construye a partir de dicha bitácora, sin requerir una fuente de datos adicional.
- **Catálogo de estados**: catálogo administrable, ya existente, donde cada estatus tiene configurado su nombre, color e ícono; el timeline consume esta configuración para representar cada nodo, sin codificarla de forma fija por pantalla.
- **Estatus terminales**: Atendido, Entregado, Cancelado y Aut. Rechazada — los estatus que cierran el ciclo de vida de la entidad correspondiente y a partir de los cuales no es posible transicionar nuevamente.
- **Autorización digital / Autorizador**: mecanismo ya existente por el cual una o varias personas asignadas deben validar una transición cuando el estatus alcanzado pertenece al grupo "En Autorización" (por ejemplo En Autorización, Autorización Interna INN, Autorización Financiera).
- **Actividades del Ticket** y **Seguimiento Ejecutivo**: mecanismos ya existentes mediante los cuales, respectivamente, el agente que atiende un Ticket o el responsable de una Solicitud de Servicio puede marcar un registro para notificar al usuario que reporta.

Este documento no requiere conocer el detalle completo del flujo de estados de cada entidad; únicamente los conceptos anteriores, cuyo significado de negocio ya está definido en el flujo vigente de cada entidad (documentado aparte).

## 4. Índice de requerimientos

| RF | Título | Sistema | Aplica a |
|----|--------|---------|----------|
| [RF-01](#rf-01--rediseño-uxui-de-mis-tickets-línea-de-tiempo-de-trayectoria) | Rediseño UX/UI de "Mis Tickets": Línea de tiempo de Trayectoria | InnovApp, Business Suite | Servicio Cliente, Ticket, SS |

---
---

# RF-01 — Rediseño UX/UI de "Mis Tickets": Línea de Tiempo de Trayectoria

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Alta         |
| Estado         | Definición   |
| Dependencias   | Ninguna      |

## Objetivo

Rediseñar el panel de **Trayectoria** de la pantalla "Mis Tickets" para presentar el historial de una petición como una línea de tiempo (timeline) que integre, en un mismo componente por evento, el cambio de estatus, el detalle de autorizadores digitales y su tiempo de expiración, las notificaciones enviadas a quien reporta, y los documentos/evidencias asociados a ese evento.

## Descripción

Este requerimiento no tiene relación funcional con la acción que permite al propio usuario cancelar su petición: aunque el botón correspondiente se renderiza visualmente dentro del mismo panel de Trayectoria, su comportamiento (visibilidad, validaciones, catálogo de causas de cancelación) es exclusivo de esa acción, documentada aparte, y no se ve alcanzado ni modificado por este requerimiento. Este documento describe únicamente el timeline general y los tipos de bloque de información que lo componen.

Conforme a la sección 2 (Alcance) de este documento, aquí se especifica **qué información muestra cada componente y cómo reacciona a los datos del proceso** (contenido, condiciones de aparición, origen del dato), no el acabado visual final (colores exactos, tipografía, iconografía gráfica), que queda para la etapa de diseño UI.

### Componentes del Timeline de Trayectoria

**1. Nodo de evento (Timeline)**

Cada transición de estatus registrada en la bitácora de estatus de la entidad correspondiente se representa como un nodo dentro de la línea de tiempo, ordenado del más reciente al más antiguo. Cada nodo muestra:

| Campo | Obligatorio | Descripción |
|---|---|---|
| Nombre del estatus | Sí | Nombre del estado alcanzado en ese evento, tomado del catálogo de estados del sistema. |
| Insignia de progreso | Sí | Indica si el evento está "En curso" (es el estatus vigente) o "Finalizada" (el estatus alcanzado es uno de los estatus terminales: Atendido, Entregado, Cancelado o Aut. Rechazada). Un nodo que ya fue superado por una transición posterior, pero cuyo estatus no es terminal, no muestra ninguna insignia. |
| Actualizado por | Sí | Usuario o grupo responsable que ejecutó la transición (por ejemplo, un colaborador, o el nombre del área/equipo si la transición fue ejecutada por un proceso de grupo). |
| Fecha y hora | Sí | Fecha/hora en que se registró la transición en bitácora. |
| Mensaje descriptivo | Sí | Texto orientado al usuario que reporta, describiendo el evento en lenguaje de negocio (por ejemplo, "Tu proyecto ya fue atendido exitosamente"). |
| Ícono y color del nodo | Sí | Provienen de la configuración del estado en el catálogo de estados del sistema (color e ícono definidos para ese estatus). |

> **Motivo en el nodo:** cuando el evento corresponde a un estatus que exige captura de motivo, el nodo muestra dicho motivo como parte de su información, además del mensaje descriptivo estándar: el nodo "Cancelado" originado por una cancelación que solicita motivo muestra la causa de cancelación y el texto adicional capturados, y el nodo "Aut. Rechazada" muestra el motivo del rechazo, ya sea manual o por expiración del plazo de autorización.

**2. Bloque de Autorizaciones Digitales**

Cuando el evento del timeline corresponde a un estatus del grupo "En Autorización" (por ejemplo En Autorización, Autorización Interna INN, Autorización Financiera), el nodo incluye un bloque colapsable/desplegable de autorizadores con:

| Campo | Obligatorio | Descripción |
|---|---|---|
| Lista de autorizadores | Sí | Nombre y rol/puesto de cada autorizador asignado al grupo autorizador correspondiente a esa transición. |
| Estatus individual del autorizador | Sí | Autorizó / Rechazó / Pendiente / En espera (no le corresponde turno aún). |
| Fecha/hora de la acción | No | Se muestra únicamente para autorizadores que ya autorizaron o rechazaron. |
| Contador de autorizadores | Sí | Total de autorizadores asignados a esa autorización (por ejemplo, "Autorizadores 3"); se muestra siempre, tanto colapsado como desplegado. |
| Tiempo restante para autorizar | Sí, solo mientras el nodo está "En curso" | Cuenta regresiva del plazo configurado (ver RN-1.4) para que los autorizadores pendientes resuelvan la autorización. |

**Estado inicial del bloque:**
- Si el nodo con estatus de autorización es el estatus **vigente ("En curso")**, el bloque se muestra **desplegado por defecto**, con la lista completa de autorizadores y el temporizador de tiempo restante.
- Si el nodo con estatus de autorización ya **dejó de ser el vigente** (fue superado por una transición posterior; sin insignia, salvo que dicho estatus sea además uno de los estatus terminales de RN-1.2, en cuyo caso muestra "Finalizada"), el bloque se muestra **colapsado por defecto**, visible únicamente como encabezado con el contador de autorizadores; deja de mostrarse el temporizador. El usuario puede desplegarlo manualmente para consultar el detalle histórico de cada autorizador (sin temporizador).

**3. Bloque de Notificación**

Cuando el evento requiere una acción o información adicional de quien reporta, el nodo incluye un bloque de notificación resaltado, distinto visualmente del mensaje descriptivo estándar, con el texto de la solicitud. El origen de este texto depende de la entidad:

- **Ticket:** proviene de las **actividades** que registra el agente que atiende el Ticket, únicamente cuando el agente marca esa actividad como **"Notificación a usuario"**.
- **Solicitud de Servicio:** proviene de los registros capturados desde la opción **"Seguimiento ejecutivo"**, únicamente cuando el registro tiene marcada la opción **"Notificar a Usuario"**.

**4. Bloque de Documentos/Evidencias**

Cuando el evento tiene archivos adjuntos (evidencias capturadas al registrar la petición, o adjuntos agregados en transiciones posteriores), el nodo muestra la lista de documentos con:

| Campo | Obligatorio | Descripción |
|---|---|---|
| Nombre del archivo | Sí | Nombre del documento adjunto. |
| Tamaño del archivo | Sí | Tamaño en la unidad correspondiente (KB/MB). |
| Ícono por tipo de archivo | Sí | Ícono distinto según la extensión (imagen, documento, PDF, etc.). |
| Acción de descarga | Sí | Permite descargar el documento. No se contempla previsualización/visualización en línea. |

**5. Panel "Información del ticket"**

Panel complementario, accesible desde un botón fijo en la parte superior del timeline ("Información del ticket"), que muestra el detalle general de la petición sin necesidad de desplazarse por el timeline:

| Campo | Obligatorio | Descripción |
|---|---|---|
| Folio | Sí | Identificador de la petición. |
| Tipo de servicio | Sí | Clasificación del servicio conforme al catálogo de Servicios de Innovación & Negocios. |
| Estatus vigente | Sí | Estatus actual de la petición. |
| Fecha de registro | Sí | Fecha/hora en que se registró la petición. |
| Descripción | Sí | Descripción completa capturada por quien reporta. |
| Datos de quien reporta | Sí | Nombre, puesto, correo y teléfono. |
| Ubicación | Sí | Empresa, sitio/corporativo y ciudad asociados a la petición. |

---

## US-1.1

Como usuario que reportó una petición, quiero ver el historial completo de mi ticket como una línea de tiempo con un evento por cada cambio de estatus, para entender de un vistazo en qué momento se encuentra mi solicitud y qué ha pasado con ella.

### Reglas de negocio

**RN-1.1** El timeline debe construirse a partir de la bitácora de estatus de la entidad correspondiente (petición del cliente, Ticket o Solicitud de Servicio), sin requerir una fuente de datos adicional.

**RN-1.2** El evento correspondiente al estatus vigente se marca como "En curso". La insignia "Finalizada" se muestra únicamente cuando el estatus alcanzado por ese nodo es uno de los estatus terminales: Atendido, Entregado, Cancelado o Aut. Rechazada.

**RN-1.3** El mensaje descriptivo, ícono y color de cada nodo provienen de la configuración del estado en el catálogo de estados del sistema; no se codifican de forma fija por pantalla.

**RN-1.11** Un nodo que ya fue superado por una transición posterior (por lo tanto no es el estatus vigente) y cuyo estatus no es uno de los estatus terminales de RN-1.2, no muestra ninguna insignia (ni "En curso" ni "Finalizada").

### Criterios de Aceptación

**CA-1.1.1 — Construcción del timeline**
Dado que una petición tiene una o más transiciones registradas en su bitácora
Cuando el usuario abre el detalle de "Trayectoria" en Mis Tickets
Entonces el sistema muestra un nodo por cada transición, ordenados del más reciente al más antiguo.

**CA-1.1.2 — Marca de estatus vigente**
Dado que una petición tiene varias transiciones registradas
Cuando el usuario consulta el timeline
Entonces únicamente el nodo del estatus actual se muestra con la insignia "En curso".

**CA-1.1.3 — Origen de la configuración visual**
Dado un nodo del timeline
Cuando el sistema lo renderiza
Entonces el color, ícono y mensaje descriptivo corresponden a la configuración vigente de ese estado en el catálogo de estados del sistema.

**CA-1.1.4 — Insignia "Finalizada" solo en estatus terminales**
Dado un nodo cuyo estatus es uno de los estatus terminales: Atendido, Entregado, Cancelado o Aut. Rechazada
Cuando el usuario consulta el timeline
Entonces dicho nodo se muestra con la insignia "Finalizada".

**CA-1.1.5 — Nodo intermedio sin insignia**
Dado un nodo que ya fue superado por una transición posterior y cuyo estatus no es uno de los estatus terminales de CA-1.1.4
Cuando el usuario consulta el timeline
Entonces dicho nodo no muestra ninguna insignia.

---

## US-1.2

Como usuario que reportó una petición en autorización, quiero ver quiénes son los autorizadores, cuál ya resolvió y cuánto tiempo queda para que se resuelva mi autorización, para dar seguimiento sin tener que preguntar directamente a los autorizadores.

### Reglas de negocio

**RN-1.4** El plazo máximo para resolver una autorización es un **parámetro configurable del sistema** (no un valor fijo en código), administrable sin requerir despliegue.

**RN-1.5** El bloque de Autorizadores se muestra en todo nodo cuyo estatus pertenezca al grupo "En Autorización", sin importar si ya dejó de ser el vigente; lo que cambia según el estado del nodo es si se muestra desplegado o colapsado (ver "Estado inicial del bloque"), no su presencia.

**RN-1.6** El estatus individual de cada autorizador se limita a: Autorizó, Rechazó, Pendiente (le corresponde resolver y aún no lo hace) o En espera (aún no le corresponde turno, si el grupo autorizador es secuencial).

**RN-1.7** El contador de tiempo restante solo se calcula y se muestra mientras el nodo de autorización es el estatus vigente ("En curso"); en cuanto el nodo deja de ser vigente (la autorización se resolvió y el timeline avanzó a un estatus posterior), el temporizador deja de mostrarse de forma permanente para ese nodo, incluso si el usuario lo despliega manualmente.

### Criterios de Aceptación

**CA-1.2.1 — Despliegue automático del nodo vigente**
Dado que una petición se encuentra en un estatus del grupo "En Autorización" y ese estatus es el vigente
Cuando el usuario abre el timeline
Entonces el bloque "Autorizadores" de ese nodo se muestra desplegado por defecto, con el nombre, puesto y estatus individual de cada autorizador, y el temporizador de tiempo restante.

**CA-1.2.2 — Conteo regresivo**
Dado que una autorización está en curso
Cuando el usuario consulta el nodo vigente
Entonces el sistema muestra el tiempo restante para autorizar, calculado contra el parámetro configurable de plazo máximo (RN-1.4).

**CA-1.2.3 — Actualización de estatus por autorizador**
Dado que un autorizador registra su decisión (autoriza o rechaza)
Cuando el usuario vuelve a consultar el timeline
Entonces el estatus individual de ese autorizador refleja la decisión tomada y la fecha/hora en que se registró.

**CA-1.2.4 — Colapso automático al dejar de ser vigente**
Dado que un nodo de autorización deja de ser el estatus vigente porque el timeline avanzó a una transición posterior
Cuando el usuario consulta el timeline
Entonces el bloque "Autorizadores" de ese nodo se muestra colapsado por defecto (solo el encabezado con el contador de autorizadores) y ya no se muestra el temporizador de tiempo restante.

**CA-1.2.5 — Consulta histórica manual**
Dado que un nodo de autorización se encuentra colapsado por haber dejado de ser vigente
Cuando el usuario despliega manualmente el bloque
Entonces visualiza el detalle histórico de cada autorizador (nombre, puesto, estatus individual y fecha/hora de su decisión) sin temporizador.

---

## US-1.3

Como usuario que reportó una petición, quiero que el sistema resalte dentro del timeline cuando se me solicita información adicional, para no pasarla por alto entre el resto del historial.

### Reglas de negocio

**RN-1.8** Para un Ticket, el bloque de notificación se alimenta de las actividades que registra el agente que atiende el Ticket, y únicamente de aquellas que el agente marca explícitamente como **"Notificación a usuario"**; las actividades que no llevan esa marca no generan bloque de notificación en el timeline.

**RN-1.9** Para una Solicitud de Servicio, el bloque de notificación se alimenta de los registros capturados desde la opción **"Seguimiento ejecutivo"**, y únicamente de aquellos registros donde el responsable marca la opción **"Notificar a Usuario"**; los registros de seguimiento ejecutivo sin esa marca no generan bloque de notificación en el timeline.

### Criterios de Aceptación

**CA-1.3.1 — Bloque de notificación en Ticket**
Dado que el agente que atiende un Ticket registra una actividad marcada como "Notificación a usuario"
Cuando el usuario que reportó el Ticket consulta el nodo correspondiente del timeline
Entonces el sistema muestra un bloque de notificación resaltado, visualmente distinto del mensaje descriptivo estándar, con el texto de esa actividad.

**CA-1.3.2 — Bloque de notificación en Solicitud de Servicio**
Dado que se captura un registro desde "Seguimiento ejecutivo" para una Solicitud de Servicio con la opción "Notificar a Usuario" marcada
Cuando el usuario que reportó la petición consulta el nodo correspondiente del timeline
Entonces el sistema muestra un bloque de notificación resaltado con el texto de ese registro.

**CA-1.3.3 — Ausencia de bloque de notificación**
Dado que un evento del timeline no tiene una actividad marcada como "Notificación a usuario" (Ticket) ni un registro de "Seguimiento ejecutivo" con "Notificar a Usuario" marcado (Solicitud de Servicio)
Cuando el usuario consulta ese nodo
Entonces el sistema no muestra el bloque de notificación resaltado.

---

## US-1.4

Como usuario que reportó una petición, quiero ver y descargar los documentos adjuntos asociados a cada evento del timeline, para revisar la evidencia capturada sin salir de la Trayectoria.

### Reglas de negocio

**RN-1.10** La acción sobre un documento adjunto es únicamente de **descarga**; no se contempla previsualización/visualización en línea dentro del timeline.

### Criterios de Aceptación

**CA-1.4.1 — Visualización de documentos**
Dado que un evento del timeline tiene documentos adjuntos
Cuando el usuario consulta ese nodo
Entonces el sistema muestra la lista de documentos con nombre, tamaño e ícono según su tipo.

**CA-1.4.2 — Descarga**
Dado que el usuario selecciona un documento adjunto en el timeline
Cuando confirma la acción
Entonces el sistema descarga el archivo.

**CA-1.4.3 — Evento sin adjuntos**
Dado que un evento del timeline no tiene documentos adjuntos
Cuando el usuario consulta ese nodo
Entonces el sistema no muestra el bloque de Documentos/Evidencias para ese evento.

---

## US-1.5

Como usuario que reportó una petición, quiero consultar el detalle general de mi ticket (folio, descripción completa, quién reporta, ubicación) en un panel aparte, sin tener que buscar esa información dentro del timeline, para ubicar rápidamente los datos generales de mi solicitud.

### Criterios de Aceptación

**CA-1.5.1 — Apertura del panel**
Dado que el usuario está en el detalle de "Trayectoria" de una petición
Cuando selecciona la acción "Información del ticket"
Entonces el sistema muestra un panel con folio, tipo de servicio, estatus vigente, fecha de registro, descripción completa, datos de quien reporta y ubicación.

**CA-1.5.2 — Consistencia con el timeline**
Dado que el estatus vigente de la petición cambia
Cuando el usuario vuelve a abrir el panel "Información del ticket"
Entonces el estatus mostrado corresponde al mismo estatus vigente reflejado en el nodo "En curso" del timeline.

---

## US-1.6

Como usuario que reportó un Ticket, quiero que el nodo "En Validación" de mi Trayectoria me pregunte directamente si mi solicitud quedó resuelta, para confirmarlo o indicar que no se resolvió sin salir de la pantalla de Mis Tickets.

### Reglas de negocio

**RN-1.12** Mientras el nodo "En Validación" es el estatus vigente ("En curso"), el sistema muestra dentro de ese nodo un bloque de Validación de Usuario con dos opciones de respuesta: **"Sí, quedó resuelta"** y **"No se resolvió"**. Este bloque es exclusivo del estatus En Validación del Ticket y es distinto del bloque de Autorizadores (ver US-1.2) y del bloque de Encuesta de Satisfacción al cierre del Ticket, documentado aparte.

**RN-1.13** Al seleccionar "No se resolvió", el bloque despliega un campo de texto libre obligatorio para capturar el motivo; el botón de envío permanece deshabilitado hasta que el motivo se capture.

**RN-1.14** El plazo máximo para que el usuario responda el bloque de Validación es el "Plazo máximo de validación", un parámetro configurable por tipo de servicio del Ticket; a diferencia del plazo máximo de autorización (ver RN-1.4), este plazo no es un único valor global, sino que puede variar por tipo de servicio.

**RN-1.15** En cuanto el usuario responde cualquiera de las dos opciones, o el plazo máximo configurado expira sin respuesta, el bloque de opciones deja de mostrarse en ese nodo y el timeline avanza al nodo resultante (Atendido o En Proceso, según corresponda).

### Criterios de Aceptación

**CA-1.6.1 — Aparición del bloque de Validación**
Dado que un Ticket alcanza el estatus En Validación y este es el vigente
Cuando el usuario que reportó abre la Trayectoria
Entonces el nodo muestra las dos opciones de respuesta "Sí, quedó resuelta" y "No se resolvió".

**CA-1.6.2 — Confirmación positiva**
Dado que el usuario selecciona "Sí, quedó resuelta"
Cuando el sistema procesa la selección
Entonces el bloque de opciones deja de mostrarse y el timeline agrega el nodo "Atendido".

**CA-1.6.3 — Envío bloqueado sin motivo**
Dado que el usuario selecciona "No se resolvió"
Cuando intenta enviar la respuesta sin capturar el motivo
Entonces el sistema no permite el envío y mantiene el campo de motivo visible.

**CA-1.6.4 — Envío con motivo capturado**
Dado que el usuario selecciona "No se resolvió" y captura el motivo
Cuando envía la respuesta
Entonces el bloque de opciones deja de mostrarse, el timeline agrega un nuevo nodo "En Proceso" y dicho nodo muestra el motivo capturado.

**CA-1.6.5 — Cierre automático por expiración sin interacción del usuario**
Dado que el usuario no responde el bloque de Validación dentro del plazo máximo configurado
Cuando el sistema detecta la expiración
Entonces el bloque de opciones deja de mostrarse, el timeline agrega el nodo "Atendido" y dicho nodo refleja que el cierre fue automático.

---

**Regla transversal:**
Este requerimiento no introduce nuevos estados, grupos de estados ni transiciones; reutiliza la bitácora de estatus y las notificaciones ya existentes de cada entidad, y el catálogo de estados del sistema como fuente de color, ícono y mensaje de cada nodo. No tiene relación funcional con la acción de cancelación ejecutada por el propio usuario: el botón correspondiente puede coexistir visualmente dentro del mismo panel de Trayectoria, pero su comportamiento se rige íntegramente por esa acción, documentada aparte, y no forma parte del alcance de este requerimiento.
