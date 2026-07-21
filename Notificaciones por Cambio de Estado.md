# Requerimientos Funcionales — Notificaciones por Cambio de Estado

| Campo       | Valor                                                            |
|-------------|-------------------------------------------------------------------|
| Versión     | 1.0                                                                |
| Fecha       | 2026-07-07                                                         |
| Estado      | Definición                                                         |
| Módulo      | Innovación & Negocios — Cómputo / Gestión de Proyectos             |
| Autor       | Análisis de Negocio                                                |

---

## 1. Propósito del documento

Este documento describe dos requerimientos funcionales relacionados entre sí:

- **RF-01 — Notificaciones por Cambio de Estado**, que define en cuáles transiciones de estatus de la petición del cliente, el Ticket y la Solicitud de Servicio se genera notificación, por canal (Push, Centro de Notificaciones y Correo electrónico) y por entidad.
- **RF-02 — Centro de Notificaciones en InnovApp y Business Suite**, que define la bandeja centralizada donde el usuario que reportó la petición consulta, administra (Leído/No Leído) y elimina las notificaciones generadas conforme a RF-01, disponible tanto en InnovApp como en Business Suite.

El objetivo es que cualquier persona del negocio pueda entender, sin necesidad de consultar otro documento, en qué momentos del ciclo de vida de una petición se genera notificación, por qué canal, y cómo el usuario consulta y administra esas notificaciones desde una bandeja centralizada.

## 2. Alcance del documento

**Incluye:**
- La tabla de disparadores de notificación por canal (Push + Centro de Notificaciones, Correo electrónico) y por entidad (Ticket, Solicitud de Servicio — Proyecto, Solicitud de Servicio — Equipo de Cómputo).
- El componente de bandeja de notificaciones (indicador, listado, detalle y navegación, gestión de Leído/No Leído, eliminación controlada y vista de estado vacío), disponible en InnovApp y Business Suite.
- Las reglas de negocio y los Criterios de Aceptación asociados a ambos requerimientos.

**No incluye:**
- El flujo completo de estados de la petición del cliente, el Ticket y la Solicitud de Servicio (variantes Proyecto y Equipo de Cómputo); este documento únicamente referencia sus estatus como disparadores de notificación, sin redefinir el flujo completo ni las condiciones de cada transición.
- El diseño visual y de contenido exacto (mensaje, colores, ícono) de cada entrada del Centro de Notificaciones, ni de las notificaciones Push; se referencian únicamente como mecanismos ya existentes/documentados aparte que consumen los eventos descritos en este documento.
- El contenido exacto (redacción, plantilla, diseño) de los correos electrónicos enviados conforme a este documento; dicho contenido será definido por el equipo de Marca e Identidad Corporativa. Este documento únicamente define en qué transiciones de estatus se dispara el envío de correo (ver tabla de disparadores de RF-01), sin fijar su mensaje ni su formato.
- El Bloque de Notificación mostrado dentro del timeline de Trayectoria; se referencia únicamente como el origen adicional de eventos de actividades de Ticket y de Seguimiento Ejecutivo que también alimentan el Centro de Notificaciones.
- El catálogo de estados (color, ícono y demás atributos) del cual el Centro de Notificaciones toma el ícono/color de cada entrada cuando corresponde a un cambio de estatus.

## 3. Entidades y conceptos a los que aplica

Para que este documento se entienda sin depender de otros, se definen los siguientes conceptos:

- **Petición del cliente**: registro que crea el usuario al solicitar un servicio; según su clasificación deriva en un Ticket o en una Solicitud de Servicio.
- **Ticket**: registro derivado de la petición del cliente para soporte/acceso, aplicable de forma unificada a tickets internos y externos.
- **Solicitud de Servicio**: registro derivado de la petición del cliente, en su variante **Proyecto** o en su variante **Equipo de Cómputo (EC)**.
- **Usuario que reporta**: la persona que registró la petición del cliente y a quien se dirigen las notificaciones descritas en este documento.
- **Trayectoria**: panel de seguimiento visual del estatus vigente de la petición, el Ticket o la Solicitud de Servicio, al que el usuario navega al abrir el detalle de una notificación.

Este documento no requiere conocer el detalle completo del flujo de estados de cada entidad; únicamente los nombres de los estatus que aparecen en la tabla de disparadores de RF-01, cuyo significado de negocio ya está definido en el flujo vigente de cada entidad (documentado aparte).

## 4. Índice de requerimientos

| RF | Título | Sistema | Aplica a |
|----|--------|---------|----------|
| [RF-01](#rf-01--notificaciones-por-cambio-de-estado) | Notificaciones por Cambio de Estado | InnovApp, Business Suite | Ticket, SS |
| [RF-02](#rf-02--centro-de-notificaciones-en-innovapp-y-business-suite) | Centro de Notificaciones en InnovApp y Business Suite | InnovApp, Business Suite | Servicio Cliente, Ticket, SS |

---
---

# RF-01 — Notificaciones por Cambio de Estado

| Campo          | Valor              |
|----------------|---------------------|
| Prioridad      | Alta                 |
| Estado         | Definición           |
| Dependencias   | Ninguna              |

**Descripción:** El sistema debe generar notificación únicamente cuando una entidad (petición del cliente, Ticket, Solicitud de Servicio) alcanza alguno de los estatus señalados en la tabla de disparadores de este RF. El listado de estatus disparadores se define **por canal y por entidad**: el canal Push + Centro de Notificaciones (InnovApp y Business Suite, RF-02) no siempre dispara en los mismos puntos que el canal de Correo Electrónico, según se detalla a continuación.

### Tabla de disparadores de notificación por canal y por entidad

| Entidad | Push + Centro de Notificaciones (RF-02) | Correo electrónico |
|---|---|---|
| Ticket | Registrado, Autorización Financiera, Autorización Rechazada, En Espera, En Validación, Atendido | Registrado, Atendido |
| Solicitud de Servicio — Proyecto | Registrado, Autorización Rechazada, Cancelado, Análisis Técnico, Stop Estratégico, Entregado | Mismo listado que Push + Centro de Notificaciones |
| Solicitud de Servicio — Equipo de Cómputo | Registrado, Autorización Rechazada, Cancelado, Pendiente de Surtir, Entregado | Mismo listado que Push + Centro de Notificaciones |

> Para el **Ticket**, el correo electrónico es un subconjunto del listado de Push/Centro de Notificaciones: Autorización Financiera, Autorización Rechazada, En Espera y En Validación generan Push y entrada en el Centro de Notificaciones, pero **no** generan correo. Para las dos variantes de **Solicitud de Servicio**, los tres canales (Push, Centro de Notificaciones y Correo) comparten el mismo listado de disparo.
>
> El estatus terminal de cierre exitoso de la Solicitud de Servicio es **Entregado** para ambas variantes (Proyecto y Equipo de Cómputo), conforme al flujo de estados vigente de cada variante; el nombre "Completado" ya no aplica como disparador de notificación de esta tabla.
>
> Todos los estatus de esta tabla son "estatus externos al usuario": representan hitos que el usuario que reportó debe conocer. Las transiciones a cualquier otro estatus del flujo de cada entidad no generan notificación en ningún canal.

> **Nota de alcance:** el contenido exacto del correo electrónico (redacción del mensaje, plantilla y diseño) enviado en cada uno de los disparadores de la columna "Correo electrónico" será definido por el equipo de Marca e Identidad Corporativa. Este RF únicamente define en qué transiciones de estatus, por entidad, se dispara el envío del correo; no fija su contenido.

---

## US-1.1

Como usuario que reportó la petición, quiero recibir notificación cuando mi Ticket o Solicitud de Servicio alcance alguno de los estatus relevantes para mí, para no tener que estar consultando manualmente el sistema.

### Reglas de negocio

**RN-1.1.1** El listado de estatus disparadores de la tabla de este RF es específico por entidad (Ticket, Solicitud de Servicio — Proyecto, Solicitud de Servicio — Equipo de Cómputo); un estatus incluido para una entidad no implica que también notifique para las demás.

**RN-1.1.2** El listado de estatus disparadores también es específico **por canal**: que un estatus dispare Push y Centro de Notificaciones no implica que también dispare correo electrónico para esa misma entidad; ambos listados se evalúan de forma independiente conforme a la tabla de este RF.

**RN-1.1.3** Para el Ticket, únicamente Registrado y Atendido disparan correo electrónico; Autorización Financiera, Autorización Rechazada, En Espera y En Validación disparan Push y Centro de Notificaciones, pero no correo.

**RN-1.1.4** Para ambas variantes de Solicitud de Servicio (Proyecto y Equipo de Cómputo), los tres canales (Push, Centro de Notificaciones y Correo) comparten el mismo listado de disparo; no existe un estatus que dispare unos canales sin disparar los otros para estas dos entidades.

### Criterios de Aceptación

**CA-1.1.1 — Ticket: Push y Centro de Notificaciones**
Dado que un Ticket cambia a alguno de los estatus Registrado, Autorización Financiera, Autorización Rechazada, En Espera, En Validación o Atendido
Cuando el sistema procesa la transición
Entonces se genera una notificación Push y una entrada en el Centro de Notificaciones (RF-02) para el personal que reporta.

**CA-1.1.2 — Ticket: Correo electrónico**
Dado que un Ticket cambia a Registrado o a Atendido
Cuando el sistema procesa la transición
Entonces se envía un correo electrónico al personal que reporta.

**CA-1.1.3 — Ticket: estatus con Push/Centro pero sin correo**
Dado que un Ticket cambia a Autorización Financiera, Autorización Rechazada, En Espera o En Validación
Cuando el sistema procesa la transición
Entonces se genera Push y entrada en el Centro de Notificaciones, pero **no** se envía correo electrónico.

**CA-1.1.4 — Solicitud de Servicio, variante Proyecto**
Dado que una Solicitud de Servicio de tipo Proyecto cambia a alguno de los estatus Registrado, Autorización Rechazada, Cancelado, Análisis Técnico, Stop Estratégico o Entregado
Cuando el sistema procesa la transición
Entonces se envía notificación en los tres canales (Push, Centro de Notificaciones y Correo) al personal solicitante.

**CA-1.1.5 — Solicitud de Servicio, variante Equipo de Cómputo**
Dado que una Solicitud de Servicio de tipo Equipo de Cómputo cambia a alguno de los estatus Registrado, Autorización Rechazada, Cancelado, Pendiente de Surtir o Entregado
Cuando el sistema procesa la transición
Entonces se envía notificación en los tres canales (Push, Centro de Notificaciones y Correo) al personal solicitante.

**CA-1.1.6 — Motivo incluido en la notificación**
Dado que la transición notificada corresponde a Cancelado, Aut. Rechazada o Stop Estratégico
Cuando el sistema envía la notificación
Entonces se incluye el motivo capturado por el usuario, en todos los canales por los que se envíe conforme a la tabla de este RF.

**CA-1.1.7 — Estatus sin notificación**
Dado que la transición corresponde a un estatus no incluido en la tabla de disparadores de este RF para la entidad y canal correspondiente (por ejemplo Investigación CAU, Ing. Traslado, En Proceso, Proceso Compra)
Cuando el sistema procesa el cambio
Entonces no se genera notificación por ese canal, salvo lo indicado para el Bloque de Notificación de actividades de Ticket o de Seguimiento Ejecutivo (mecanismo ya existente en el sistema) y para el Centro de Notificaciones (RF-02).

---

**Regla transversal:**
Las notificaciones descritas en este RF reutilizan el mecanismo de correo ya implementado hoy, y alimentan además el Centro de Notificaciones (RF-02) y el canal Push de InnovApp (mecanismo ya existente/documentado aparte); no se requiere un canal de notificación nuevo aparte de estos. Lo que se delimita en esta versión del RF es que el punto de disparo **no es necesariamente el mismo para los tres canales**: para el Ticket, el correo dispara en un subconjunto de los estatus que disparan Push/Centro de Notificaciones (RN-1.1.3); para ambas variantes de Solicitud de Servicio, los tres canales comparten el mismo listado (RN-1.1.4).

---
---

# RF-02 — Centro de Notificaciones en InnovApp y Business Suite

| Campo          | Valor              |
|----------------|---------------------|
| Prioridad      | Alta                 |
| Estado         | Definición           |
| Dependencias   | RF-01                |

## Objetivo

Incorporar un Centro de Notificaciones (bandeja) para el usuario que reporta la petición, disponible tanto en **InnovApp** como en **Business Suite**, que le permita consultar de forma centralizada los eventos relevantes de sus Tickets y Solicitudes de Servicio (cambios de estatus y notificaciones enviadas por el equipo que atiende), administrar cuáles ya revisó (Leído / No Leído), y eliminar del listado las notificaciones que ya no necesita consultar, protegiendo siempre a las notificaciones no leídas de ser eliminadas. Cuando no existan notificaciones que mostrar, ya sea porque nunca se generaron o porque el usuario las eliminó todas, el Centro de Notificaciones debe mostrar una vista de estado vacío en lugar de un listado sin contenido.

## Descripción

Este RF documenta el componente de bandeja de notificaciones (ícono con contador, listado, detalle y gestión de leído/no leído) mostrado en las imágenes de referencia, y su disponibilidad simultánea en InnovApp (vista móvil) y Business Suite (vista web). No redefine en qué estatus específicos se genera una notificación de cambio de estatus: esa regla continúa gobernada por RF-01 (y, para las variantes de Solicitud de Servicio y Ticket, por las reglas de notificación ya vigentes en cada flujo). Este RF tampoco modifica el contenido ni las condiciones de aparición del Bloque de Notificación dentro del timeline de Trayectoria (mecanismo ya existente en el sistema, documentado aparte); lo que agrega es que ese mismo evento, además de mostrarse en el timeline, genere una entrada visible en el Centro de Notificaciones.

> **Nota de alcance:** el mensaje, colores, ícono y diseño mostrados en cada entrada del Centro de Notificaciones serán definidos por el equipo de UI/UX; este documento no fija su contenido exacto.

### Fuentes que generan una entrada en el Centro de Notificaciones

1. **Cambio de estatus** de la petición del cliente, el Ticket o la Solicitud de Servicio, en cualquiera de los puntos incluidos en la columna "Push + Centro de Notificaciones" de la tabla de disparadores de RF-01 (dicho listado puede ser más amplio que el de correo electrónico para una misma entidad, conforme a RF-01).
2. **Notificación desde actividades de Ticket**, cuando el agente que atiende el Ticket marca una actividad como "Notificación a usuario" (mecanismo ya existente en el sistema, mismo origen del Bloque de Notificación del timeline de Trayectoria).
3. **Notificación desde Seguimiento Ejecutivo**, cuando el responsable marca un registro como "Notificar a Usuario" (mismo mecanismo ya existente referido en el punto anterior).

### Componentes del Centro de Notificaciones

**1. Indicador de notificaciones**

Ícono de campana visible en la barra superior de InnovApp y de Business Suite, con un contador de notificaciones No Leídas. El contador se oculta cuando no hay notificaciones pendientes.

**2. Listado de notificaciones**

Al seleccionar el indicador, se despliega el listado de notificaciones del usuario autenticado, agrupado en dos secciones: **"No Leídas"** y **"Leídas"**, cada una con un contador del total de notificaciones que contiene. Dentro de cada sección, las notificaciones se ordenan de la más reciente a la más antigua. Cada entrada del listado muestra:

| Campo | Obligatorio | Descripción |
|---|---|---|
| Ícono/color | Sí | Provienen del estado asociado (catálogo de estados del sistema) cuando la entrada es un cambio de estatus; ícono genérico de aviso cuando la entrada proviene de una actividad o de Seguimiento Ejecutivo. |
| Título | Sí | Nombre del evento (por ejemplo, nombre del estatus alcanzado, o "Aviso" cuando proviene de actividad/Seguimiento Ejecutivo). |
| Mensaje | Sí | Texto descriptivo del evento, orientado al usuario. |
| Folio relacionado | Sí | Folio de la petición, Ticket o Solicitud de Servicio a la que pertenece la notificación. |
| Fecha y hora | Sí | Fecha/hora en que se generó el evento. |
| Estado de lectura | Sí | Leído / No Leído (determina en cuál de las dos secciones se ubica). |
| Acción de eliminar (individual) | No | Disponible únicamente en las notificaciones de la sección "Leídas" (ver "Acciones de administración del listado"). |

**3. Detalle y navegación**

Al seleccionar una notificación del listado, el sistema navega al detalle de "Trayectoria" de la petición, Ticket o Solicitud de Servicio relacionada, ubicando el nodo del timeline correspondiente al evento que originó la notificación.

**4. Gestión de Leído / No Leído**

El usuario puede marcar una notificación individual como leída (de forma automática al abrir su detalle, o manual) y consultar el histórico de notificaciones ya leídas.

**5. Acciones de administración del listado**

El Centro de Notificaciones ofrece, además, las siguientes acciones:

- **"Marcar leídas"**: acción masiva, visible en el encabezado del listado, que marca como "Leídas" todas las notificaciones que se encuentren en la sección "No Leídas".
- **Eliminar notificación (individual)**: acción disponible únicamente sobre notificaciones de la sección "Leídas"; elimina esa entrada del listado. Las notificaciones de la sección "No Leídas" no ofrecen esta acción.
- **"Limpiar todas"**: acción masiva, ubicada al pie del listado, que elimina del listado todas las notificaciones de la sección "Leídas". Las notificaciones que permanezcan en "No Leídas" no se ven afectadas por esta acción.

**6. Estado vacío del listado**

Cuando el usuario autenticado no tiene ninguna notificación (ni "Leídas" ni "No Leídas") que mostrar en el Centro de Notificaciones, el sistema reemplaza el listado por una vista de estado vacío, en lugar de mostrar las secciones "No Leídas"/"Leídas" sin contenido. Esta vista aplica tanto si el usuario nunca ha tenido notificaciones, como si las tuvo y quedaron en cero como resultado de eliminarlas (individualmente o mediante "Limpiar todas").

> **Nota de alcance:** el mensaje, ícono y diseño exactos de la vista de estado vacío serán definidos por el equipo de UI/UX; este documento no fija su contenido exacto, únicamente la condición que la origina (ausencia total de notificaciones) y su disponibilidad en ambas plataformas.

---

## US-2.1

Como usuario que reportó una petición, quiero recibir en un solo lugar (bandeja de notificaciones) todos los avisos de mis Tickets y Solicitudes de Servicio, tanto en InnovApp como en Business Suite, para no tener que revisar cada petición por separado buscando qué cambió.

### Reglas de negocio

**RN-2.1** El Centro de Notificaciones muestra únicamente las notificaciones generadas a partir de peticiones, Tickets o Solicitudes de Servicio donde el usuario autenticado es quien reporta.

**RN-2.2** Toda transición incluida en la columna "Push + Centro de Notificaciones" de la tabla de disparadores de RF-01 debe reflejarse como una entrada en el Centro de Notificaciones, independientemente de si ese mismo estatus también dispara o no un correo electrónico conforme a la columna "Correo electrónico" de esa misma tabla.

**RN-2.3** Toda notificación generada desde una actividad de Ticket marcada "Notificación a usuario" o desde un registro de Seguimiento Ejecutivo marcado "Notificar a Usuario" (mecanismos ya existentes en el sistema) debe reflejarse también como una entrada en el Centro de Notificaciones, además de mostrarse en el Bloque de Notificación del timeline.

**RN-2.4** El listado se ordena de la notificación más reciente a la más antigua.

**RN-2.13** Cuando el usuario autenticado no tiene ninguna notificación (en ninguna de las dos secciones), el sistema muestra la vista de estado vacío en lugar del listado, sin importar si la ausencia de notificaciones se debe a que nunca se generaron o a que fueron eliminadas.

### Criterios de Aceptación

**CA-2.1.1 — Notificación por cambio de estatus**
Dado que una petición, Ticket o Solicitud de Servicio cambia a un estatus que conforme a RF-01 genera notificación
Cuando el sistema procesa la transición
Entonces se crea una entrada nueva en el Centro de Notificaciones del usuario que reporta.

**CA-2.1.2 — Notificación desde actividad de Ticket**
Dado que el agente que atiende un Ticket registra una actividad marcada "Notificación a usuario"
Cuando el sistema procesa el registro
Entonces se crea una entrada nueva en el Centro de Notificaciones del usuario que reportó el Ticket, además del Bloque de Notificación mostrado en el timeline.

**CA-2.1.3 — Notificación desde Seguimiento Ejecutivo**
Dado que se captura un registro de Seguimiento Ejecutivo con la opción "Notificar a Usuario" marcada
Cuando el sistema procesa el registro
Entonces se crea una entrada nueva en el Centro de Notificaciones del usuario que reportó la Solicitud de Servicio, además del Bloque de Notificación mostrado en el timeline.

**CA-2.1.4 — Disponibilidad multiplataforma**
Dado que se genera una entrada en el Centro de Notificaciones
Cuando el usuario consulta el indicador de notificaciones en InnovApp o en Business Suite
Entonces la misma entrada está disponible en ambas plataformas.

**CA-2.1.5 — Alcance por usuario**
Dado que el usuario autenticado consulta su Centro de Notificaciones
Cuando el sistema arma el listado
Entonces únicamente incluye notificaciones de peticiones, Tickets o Solicitudes de Servicio donde dicho usuario es quien reporta.

**CA-2.1.6 — Estado vacío sin notificaciones previas**
Dado que el usuario autenticado nunca ha tenido notificaciones generadas a su nombre
Cuando consulta el Centro de Notificaciones
Entonces el sistema muestra la vista de estado vacío en lugar del listado, en InnovApp y en Business Suite.

---

## US-2.2

Como usuario que reportó una petición, quiero distinguir entre las notificaciones que ya revisé y las que no, para identificar rápidamente qué es nuevo.

### Reglas de negocio

**RN-2.5** Toda notificación se crea con estado de lectura "No Leído".

**RN-2.6** Al abrir el detalle de una notificación (navegar a su Trayectoria), el sistema marca dicha notificación como "Leído".

**RN-2.7** El usuario puede marcar manualmente una notificación como "Leído" sin necesidad de abrir su detalle.

**RN-2.8** El estado de lectura de una notificación (Leído / No Leído) es único y compartido entre InnovApp y Business Suite: una misma entrada no puede estar "Leída" en una plataforma y "No Leída" en la otra. Cualquier acción que marque una notificación como "Leído" (automática o manual) en una de las dos plataformas actualiza de inmediato su estado de lectura en ambas.

### Criterios de Aceptación

**CA-2.2.1 — Contador de no leídas**
Dado que existen notificaciones en estado "No Leído" para el usuario autenticado
Cuando consulta el indicador de notificaciones
Entonces el contador refleja la cantidad de notificaciones "No Leídas".

**CA-2.2.2 — Marca automática al abrir**
Dado que el usuario selecciona una notificación "No Leída"
Cuando el sistema navega a su detalle en la Trayectoria
Entonces la notificación cambia a estado "Leído".

**CA-2.2.3 — Marca manual**
Dado que el usuario selecciona la acción de marcar como leída sobre una notificación "No Leída", sin abrir su detalle
Cuando confirma la acción
Entonces la notificación cambia a estado "Leído" y el contador se actualiza.

**CA-2.2.4 — Ausencia de notificaciones pendientes**
Dado que el usuario no tiene notificaciones "No Leídas"
Cuando consulta el indicador de notificaciones
Entonces el contador no se muestra.

**CA-2.2.5 — Consistencia de lectura entre plataformas**
Dado que una notificación se marca como "Leído" (de forma automática o manual) en InnovApp
Cuando el mismo usuario consulta el Centro de Notificaciones en Business Suite (o viceversa)
Entonces dicha notificación se muestra como "Leído" y ya no se contabiliza dentro del contador de "No Leídas" en ninguna de las dos plataformas.

---

## US-2.3

Como usuario que reportó una petición, quiero marcar todas mis notificaciones como leídas de una sola vez y eliminar del listado las que ya no necesito consultar, sin correr el riesgo de perder de vista una notificación que aún no he revisado, para mantener mi bandeja ordenada.

### Reglas de negocio

**RN-2.9** Únicamente las notificaciones en estado "Leído" pueden eliminarse del listado, ya sea de forma individual o mediante "Limpiar todas"; una notificación en estado "No Leído" no puede eliminarse por ninguna de las dos vías.

**RN-2.10** La acción "Marcar leídas" cambia a "Leído" el estado de todas las notificaciones que se encuentren en la sección "No Leídas" del usuario autenticado, en una sola acción.

**RN-2.11** La acción "Limpiar todas" elimina únicamente las notificaciones de la sección "Leídas"; no elimina ni modifica las notificaciones que permanezcan en "No Leídas".

**RN-2.12** La eliminación de una notificación (individual o mediante "Limpiar todas") es compartida entre InnovApp y Business Suite, con el mismo criterio de consistencia multiplataforma ya definido para el estado de lectura (RN-2.8): una notificación eliminada deja de mostrarse en ambas plataformas.

### Criterios de Aceptación

**CA-2.3.1 — Sin acción de eliminar sobre no leídas**
Dado que el usuario consulta una notificación en la sección "No Leídas"
Cuando revisa las acciones disponibles sobre esa entrada
Entonces el sistema no ofrece la acción de eliminar para esa notificación.

**CA-2.3.2 — Eliminación individual de una notificación leída**
Dado que el usuario selecciona la acción de eliminar sobre una notificación de la sección "Leídas"
Cuando confirma la acción
Entonces la notificación se elimina del listado en ambas plataformas (InnovApp y Business Suite).

**CA-2.3.3 — Marcar todas como leídas**
Dado que el usuario selecciona "Marcar leídas"
Cuando el sistema procesa la acción
Entonces todas las notificaciones de la sección "No Leídas" cambian a "Leído", el contador de no leídas se actualiza a cero, y dichas notificaciones pasan a mostrarse en la sección "Leídas".

**CA-2.3.4 — Limpiar todas respeta las no leídas**
Dado que el usuario selecciona "Limpiar todas" mientras existen notificaciones tanto en "Leídas" como en "No Leídas"
Cuando el sistema procesa la acción
Entonces se eliminan únicamente las notificaciones de la sección "Leídas"; las notificaciones de la sección "No Leídas" permanecen visibles sin cambios.

**CA-2.3.5 — Limpiar todas sin notificaciones no leídas**
Dado que el usuario selecciona "Limpiar todas" y no existen notificaciones en la sección "No Leídas"
Cuando el sistema procesa la acción
Entonces se eliminan todas las notificaciones del listado y el sistema muestra la vista de estado vacío (RN-2.13), en InnovApp y en Business Suite.

**CA-2.3.6 — Estado vacío tras eliminación individual de la última notificación**
Dado que el usuario elimina la última notificación restante de la sección "Leídas" mediante la acción de eliminar individual, sin que existan notificaciones en "No Leídas"
Cuando el sistema procesa la eliminación
Entonces el listado queda sin notificaciones y el sistema muestra la vista de estado vacío (RN-2.13).

---

**Regla transversal:**
Este RF no crea nuevos estados, grupos de estados ni puntos de disparo de notificación adicionales a los ya definidos en RF-01 (cambio de estatus) y en el Bloque de Notificación por actividad de Ticket o Seguimiento Ejecutivo (mecanismo ya existente en el sistema); únicamente define la bandeja centralizada donde dichas notificaciones ya existentes se reflejan, se administran como Leídas/No Leídas, se eliminan de forma controlada (protegiendo siempre a las no leídas) y se consultan de manera consistente entre InnovApp y Business Suite. La vista de estado vacío (RN-2.13) es consecuencia directa de las reglas de eliminación ya definidas en esta sección; no introduce un mecanismo de eliminación adicional.

---
---

# Anexo A — Mecanismo de Envío de Notificaciones (Cola de Mensajes)

| Campo          | Valor              |
|----------------|---------------------|
| Prioridad      | Media                |
| Estado         | Definición           |
| Dependencias   | RF-01, RF-02         |
| Tipo           | Requerimiento técnico de soporte (no funcional) |

## Objetivo

Garantizar que ninguna notificación generada conforme a RF-01 se pierda cuando el canal de destino (correo, Push o Centro de Notificaciones) no esté disponible en el momento del disparo, enviando las notificaciones a través de una cola de mensajes en lugar de entregarlas directamente al canal.

## Descripción

Cada vez que se dispara una notificación conforme a RF-01, el sistema publica el evento en una cola de mensajes en lugar de intentar entregarlo directamente al canal correspondiente. Así, el envío queda desacoplado: si el canal destino no puede procesar el mensaje en el momento del disparo, este permanece en la cola hasta ser procesado, sin perderse ni bloquear el resto de la operación del sistema.

Adicionalmente, toda notificación publicada en la cola sigue una misma estructura de datos (payload), sin importar la entidad (Ticket, Solicitud de Servicio — Proyecto, Solicitud de Servicio — Equipo de Cómputo) o el canal (Push, Centro de Notificaciones, Correo) que la originó, de forma que cualquier canal consumidor la interprete de la misma manera.

> **Nota de alcance:** el detalle técnico de configuración de la cola de mensajes, así como la estructura exacta (nombres de campos, tipos de dato) del payload estandarizado, corresponden al diseño del equipo de desarrollo/infraestructura; este documento únicamente establece que debe existir un envío desacoplado vía cola y una estructura única y consistente para todas las notificaciones.

### Reglas de negocio

**RN-A.1** Toda notificación disparada conforme a RF-01 se envía a través de una cola de mensajes antes de llegar a su canal destino (correo, Push, Centro de Notificaciones); ningún canal recibe la notificación de forma directa sin pasar por la cola.

**RN-A.2** El contenido (payload) de toda notificación publicada en la cola sigue una estructura única y estandarizada, sin importar la entidad o el canal que la originó.

### Criterios de Aceptación

**CA-A.1 — Envío a través de cola**
Dado que se dispara una notificación conforme a RF-01
Cuando el sistema procesa el evento
Entonces la notificación se publica en la cola de mensajes antes de entregarse a su canal destino.

**CA-A.2 — Payload estandarizado**
Dado que se publican notificaciones de distintas entidades o distintos canales
Cuando se compara la estructura de los mensajes publicados en la cola
Entonces todos siguen la misma estructura de datos (payload).

**CA-A.3 — Disponibilidad ante canal caído**
Dado que el canal destino de una notificación no está disponible en el momento del disparo
Cuando el sistema intenta entregar la notificación
Entonces el mensaje permanece en la cola hasta que el canal pueda procesarlo, sin perderse.
