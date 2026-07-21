# Requerimientos Funcionales — Encuesta de Satisfacción al Cierre de Ticket

| Campo       | Valor                                                            |
|-------------|-------------------------------------------------------------------|
| Versión     | 1.2                                                                |
| Fecha       | 2026-07-07                                                         |
| Estado      | Definición                                                         |
| Módulo      | Innovación & Negocios — Cómputo / Gestión de Proyectos             |
| Autor       | Análisis de Negocio                                                |

---

## 1. Propósito del documento

Este documento describe cuatro requerimientos funcionales relacionados entre sí:

- **RF-01 — Administración del Catálogo de Preguntas de la Encuesta de Satisfacción**, que permite mantener administrable el listado de preguntas disponibles para componer encuestas, sin requerir despliegue de código.
- **RF-02 — Administración del Catálogo de Encuestas de Satisfacción**, que permite componer una o varias encuestas a partir de las preguntas del catálogo de RF-01, y controlar cuál de ellas se encuentra vigente (visible para los usuarios) en un momento dado.
- **RF-03 — Encuesta de Satisfacción al Cierre de Ticket**, que muestra automáticamente la Encuesta vigente dentro de la Trayectoria del usuario cuando su Ticket o Solicitud de Servicio alcanza su estatus terminal de cierre exitoso, y captura sus respuestas.
- **RF-04 — Consulta de Respuestas de la Encuesta de Satisfacción**, que permite visualizar las respuestas capturadas por los usuarios, tanto el detalle de un folio específico como mediante un listado general.

El objetivo es que cualquier persona del negocio pueda entender, sin necesidad de consultar otro documento, cómo se administran las preguntas y las encuestas, cómo se define cuál encuesta está activa, cuándo se muestra al usuario y cómo se consultan posteriormente las respuestas registradas.

## 2. Alcance del documento

**Incluye:**
- La administración del catálogo de Preguntas de la Encuesta de Satisfacción (alta, consulta, edición, eliminación/inactivación).
- La administración del catálogo de Encuestas de Satisfacción, incluyendo la composición de cada encuesta a partir de preguntas del catálogo y el control de cuál encuesta se encuentra vigente.
- La aparición automática del bloque de encuesta (con las preguntas de la Encuesta vigente) en la Trayectoria al cerrarse exitosamente un Ticket o una Solicitud de Servicio.
- La captura y el almacenamiento de las respuestas del usuario.
- La visualización de las respuestas registradas, por folio específico y mediante un listado general.
- Las reglas de negocio y los Criterios de Aceptación asociados a los cuatro requerimientos.

**No incluye:**
- El diseño visual completo del bloque de encuesta dentro de la Trayectoria (mockups, paleta de colores, tipografía).
- El flujo completo de estados del Ticket y de la Solicitud de Servicio; este documento únicamente referencia sus estatus terminales de cierre exitoso como disparador de la encuesta.
- El mecanismo general de notificaciones del sistema (Centro de Notificaciones, correo, Push); se referencia únicamente para aclarar que el envío de la encuesta no genera ese tipo de eventos.

## 3. Entidades y conceptos a los que aplica

Para que este documento se entienda sin depender de otros, se definen los siguientes conceptos:

- **Pregunta**: unidad reutilizable de contenido (texto, tipo de respuesta, obligatoriedad) administrada en el catálogo de RF-01.
- **Encuesta**: agrupación ordenada de Preguntas administrada en el catálogo de RF-02. El catálogo puede contener varias Encuestas, pero **solo una puede estar Vigente** (visible para los usuarios) en un momento dado; esto permite sustituir dinámicamente el contenido completo de la encuesta mostrada sin afectar el historial de respuestas ya capturado.
- **Ticket** y **Solicitud de Servicio** (variantes Proyecto y Equipo de Cómputo): entidades que dan seguimiento a una petición de servicio en Innovación & Negocios hasta su cierre. El **estatus terminal de cierre exitoso** que activa la encuesta es **Atendido** en el caso del Ticket, y **Entregado** en el caso de la Solicitud de Servicio, tanto para la variante Proyecto como para la variante Equipo de Cómputo.
- **Trayectoria**: panel donde el usuario que reportó la petición da seguimiento visual al estatus vigente de su Ticket o Solicitud de Servicio; la encuesta se integra como un bloque adicional dentro de ese mismo panel.

## 4. Índice de requerimientos

| RF | Título | Sistema | Aplica a |
|----|--------|---------|----------|
| [RF-01](#rf-01--administración-del-catálogo-de-preguntas-de-la-encuesta-de-satisfacción) | Administración del Catálogo de Preguntas de la Encuesta de Satisfacción | Business Suite | Transversal |
| [RF-02](#rf-02--administración-del-catálogo-de-encuestas-de-satisfacción) | Administración del Catálogo de Encuestas de Satisfacción | Business Suite | Transversal |
| [RF-03](#rf-03--encuesta-de-satisfacción-al-cierre-de-ticket) | Encuesta de Satisfacción al Cierre de Ticket | InnovApp, Business Suite | Servicio Cliente, Ticket, SS |
| [RF-04](#rf-04--consulta-de-respuestas-de-la-encuesta-de-satisfacción) | Consulta de Respuestas de la Encuesta de Satisfacción | Business Suite | Servicio Cliente, Ticket, SS |

---
---

# RF-01 — Administración del Catálogo de Preguntas de la Encuesta de Satisfacción

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Media        |
| Estado         | Definición   |
| Dependencias   | Ninguna      |

## Objetivo

Permitir la administración centralizada del catálogo de Preguntas reutilizables con las que se componen las Encuestas de Satisfacción descritas en RF-02, sin requerir despliegue de código.

## Descripción

El sistema deberá proporcionar un módulo para administrar el catálogo de Preguntas, permitiendo registrar, consultar, editar, eliminar (con la restricción de RN-1.2) e inactivar/reactivar cada pregunta. Las preguntas de este catálogo son la unidad reutilizable de contenido: una misma pregunta puede incluirse en una o varias Encuestas (RF-02).

### Información del catálogo

Cada registro deberá contener como mínimo los siguientes atributos:

| Campo | Obligatorio | Descripción |
|---|---|---|
| Clave de la pregunta | Sí | Identificador único de la pregunta. |
| Texto de la pregunta | Sí | Texto mostrado al usuario (por ejemplo "¿Qué te pareció el servicio?"). |
| Tipo de respuesta | Sí | Escala/Estrellas, Sí/No, o Texto libre. |
| Obligatoria | Sí | Sí / No. Indica si, en cualquier Encuesta donde se incluya, el usuario debe responderla para poder enviarla. |
| Estado del Registro | Sí | Activo / Inactivo. |

### Operaciones

El catálogo deberá permitir:
- Registrar
- Consultar
- Editar
- Eliminar (sujeto a RN-1.2)
- Inactivar / Reactivar

---

## US-1.1 — Administración del catálogo de preguntas

Como administrador del sistema, quiero administrar el catálogo de Preguntas, para disponer de un banco de preguntas reutilizable con el que componer las Encuestas de Satisfacción sin requerir cambios de desarrollo.

### Reglas de negocio

**RN-1.1** La clave de la pregunta deberá ser única dentro del catálogo.

**RN-1.2** Una pregunta que ya tiene respuestas registradas no podrá eliminarse físicamente; en ese caso, el administrador solo podrá marcarla como Estado del Registro = Inactivo. Una pregunta sin respuestas registradas sí podrá eliminarse físicamente del catálogo.

**RN-1.3** El texto de la pregunta, el tipo de respuesta y si es obligatoria serán datos obligatorios al registrar o editar una pregunta.

**RN-1.4** Cada pregunta define su propio Tipo de respuesta (Escala/Estrellas, Sí/No, Texto libre) de forma independiente a las demás preguntas del catálogo.

**RN-1.5** Una pregunta con Estado del Registro = Inactivo no podrá agregarse a la composición de nuevas Encuestas (RF-02); si ya formaba parte de una Encuesta vigente, deja de incluirse en el bloque mostrado al usuario sin eliminarse de la composición de esa Encuesta ni afectar las respuestas ya registradas con ella.

**RN-1.6** Todo cambio realizado en el catálogo deberá registrarse en la bitácora de auditoría.

### Criterios de Aceptación

**CA-1.1.1 — Alta de pregunta**
Dado que el administrador captura la información obligatoria de una nueva pregunta
Cuando selecciona Registrar
Entonces la pregunta queda disponible en el catálogo para poder incluirse en la composición de una Encuesta (RF-02).

**CA-1.1.2 — Edición de pregunta**
Dado una pregunta existente
Cuando el administrador modifica su texto, tipo de respuesta u obligatoriedad
Entonces el sistema actualiza la configuración sin afectar las respuestas ya registradas con la configuración anterior.

**CA-1.1.3 — Eliminación sin respuestas registradas**
Dado una pregunta que no tiene respuestas registradas
Cuando el administrador selecciona Eliminar
Entonces el sistema elimina físicamente la pregunta del catálogo y de la composición de cualquier Encuesta que la incluyera.

**CA-1.1.4 — Restricción de eliminación con respuestas registradas**
Dado una pregunta que ya tiene respuestas registradas
Cuando el administrador intenta eliminarla
Entonces el sistema impide la eliminación física y sugiere marcarla como Inactiva.

**CA-1.1.5 — Inactivación y efecto en la Encuesta vigente**
Dado una pregunta activa incluida en la Encuesta vigente
Cuando el administrador la marca como Inactiva
Entonces la pregunta deja de mostrarse en el bloque de encuesta de peticiones que aún no la hayan respondido, sin eliminarse de la composición de esa Encuesta.

**CA-1.1.6 — Consulta**
Dado que existen preguntas registradas en el catálogo
Cuando el administrador lo consulta
Entonces visualiza la información configurada de cada pregunta, incluyendo texto, tipo de respuesta, obligatoriedad y Estado del Registro.

---

**Regla transversal:**
El catálogo de Preguntas es prerrequisito de RF-02: toda pregunta incluida en la composición de una Encuesta debe existir y estar activa en este catálogo; una pregunta no puede definirse de forma independiente dentro de una Encuesta.

---
---

# RF-02 — Administración del Catálogo de Encuestas de Satisfacción

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Media        |
| Estado         | Definición   |
| Dependencias   | RF-01        |

## Objetivo

Permitir administrar el catálogo de Encuestas de Satisfacción, cada una compuesta por una selección ordenada de preguntas del catálogo de RF-01, controlando cuál de ellas se encuentra **Vigente** para mostrarse a los usuarios en un momento dado.

## Descripción

El sistema deberá proporcionar un módulo para administrar el catálogo de Encuestas de Satisfacción. Cada Encuesta agrupa una selección de preguntas del catálogo de Preguntas (RF-01), cada una con su propio orden de aparición dentro de esa Encuesta específica (una misma pregunta puede reutilizarse en varias Encuestas con distinto orden en cada una).

El catálogo es dinámico: el administrador puede crear nuevas Encuestas, modificar su composición, o cambiar cuál es la Encuesta vigente, sin requerir despliegue de código. **En todo momento, solo una Encuesta del catálogo puede estar Vigente**; es la única que se muestra a los usuarios en el bloque de encuesta descrito en RF-03.

### Información del catálogo

Cada registro deberá contener como mínimo los siguientes atributos:

| Campo | Obligatorio | Descripción |
|---|---|---|
| Clave de la Encuesta | Sí | Identificador único de la encuesta. |
| Nombre de la Encuesta | Sí | Nombre interno mostrado al administrador. |
| Descripción | No | Descripción del propósito o contexto de uso de la encuesta. |
| Estado del Registro | Sí | Activo / Inactivo. |
| Vigente | Sí | Sí / No. Indica si es la encuesta actualmente mostrada a los usuarios. Solo una Encuesta del catálogo puede tener Vigente = Sí. |

### Composición de la Encuesta

Por cada Encuesta, el administrador deberá definir la lista de preguntas incluidas, seleccionadas del catálogo de RF-01, y el orden de cada una dentro de esa Encuesta:

| Campo | Obligatorio | Descripción |
|---|---|---|
| Pregunta | Sí | Referencia a una pregunta activa del catálogo de RF-01. |
| Orden | Sí | Posición de la pregunta dentro del bloque de esta Encuesta. |

### Operaciones

El catálogo deberá permitir:
- Registrar
- Consultar
- Editar (incluyendo agregar, quitar y reordenar preguntas de su composición)
- Cancelar (inactivar) / Reactivar
- Marcar como Vigente

---

## US-2.1 — Administración del catálogo de encuestas

Como administrador del sistema, quiero administrar el catálogo de Encuestas y definir cuál de ellas está vigente, para poder cambiar dinámicamente el contenido completo de la encuesta mostrada a los usuarios sin requerir cambios de desarrollo.

### Reglas de negocio

**RN-2.1** El nombre de la Encuesta deberá ser único dentro del catálogo.

**RN-2.2** No podrán existir dos Encuestas con la misma clave.

**RN-2.3** Solo puede existir una Encuesta con Vigente = Sí en todo el catálogo; al marcar una Encuesta como vigente, el sistema quita automáticamente la vigencia de la Encuesta que estuviera vigente previamente, en la misma operación.

**RN-2.4** Una Encuesta solo podrá marcarse como Vigente si su composición incluye al menos una pregunta activa (Estado del Registro = Activo en el catálogo de RF-01).

**RN-2.5** En la composición de una Encuesta solo podrán incluirse preguntas con Estado del Registro = Activo del catálogo de RF-01.

**RN-2.6** Una Encuesta con Estado del Registro = Inactivo no podrá marcarse como Vigente.

**RN-2.7** El orden de aparición de las preguntas en el bloque de encuesta corresponde al campo Orden configurado para cada pregunta dentro de la Encuesta vigente, no al orden de ninguna otra Encuesta del catálogo.

**RN-2.8** El sistema no permitirá eliminar físicamente una Encuesta que ya tenga respuestas registradas a través de ella; en ese caso, el administrador solo podrá inactivarla. Una Encuesta sin respuestas registradas sí podrá eliminarse físicamente.

**RN-2.9** Si no existe ninguna Encuesta con Vigente = Sí, el sistema no muestra bloque de encuesta alguno a los usuarios, aun cuando un Ticket o Solicitud de Servicio alcance su estatus terminal de cierre exitoso.

**RN-2.10** Todo cambio realizado en el catálogo, incluyendo el cambio de cuál Encuesta está vigente, deberá registrarse en la bitácora de auditoría.

### Criterios de Aceptación

**CA-2.1.1 — Alta de encuesta**
Dado que el administrador captura la información obligatoria y selecciona una o varias preguntas activas del catálogo de RF-01, definiendo su orden
Cuando selecciona Registrar
Entonces el sistema crea la Encuesta con Vigente = No por defecto.

**CA-2.1.2 — Edición de composición**
Dado una Encuesta existente
Cuando el administrador agrega, quita o reordena preguntas de su composición
Entonces el sistema actualiza la composición sin afectar las respuestas ya registradas a través de esa Encuesta.

**CA-2.1.3 — Marcar como vigente**
Dado una Encuesta activa cuya composición incluye al menos una pregunta activa
Cuando el administrador la marca como Vigente
Entonces el sistema la establece como la única Encuesta vigente, quitando en la misma operación la vigencia de la Encuesta que lo era previamente.

**CA-2.1.4 — Bloqueo de vigencia sin preguntas activas**
Dado una Encuesta cuya composición no tiene ninguna pregunta activa
Cuando el administrador intenta marcarla como Vigente
Entonces el sistema impide la acción.

**CA-2.1.5 — Bloqueo de vigencia por inactividad**
Dado una Encuesta con Estado del Registro = Inactivo
Cuando el administrador intenta marcarla como Vigente
Entonces el sistema impide la acción.

**CA-2.1.6 — Restricción de eliminación con respuestas registradas**
Dado una Encuesta que ya tiene respuestas registradas
Cuando el administrador intenta eliminarla
Entonces el sistema impide la eliminación física y sugiere inactivarla.

**CA-2.1.7 — Sin Encuesta vigente**
Dado que ninguna Encuesta del catálogo tiene Vigente = Sí
Cuando un Ticket o Solicitud de Servicio alcanza su estatus terminal de cierre exitoso
Entonces el sistema no muestra ningún bloque de encuesta en la Trayectoria.

**CA-2.1.8 — Consulta**
Dado que existen Encuestas registradas
Cuando el administrador consulta el catálogo
Entonces visualiza cada Encuesta con su nombre, descripción, Estado del Registro, si es la vigente, y la composición de preguntas con su orden.

---

**Regla transversal:**
El catálogo de Encuestas es prerrequisito de RF-03: el bloque de encuesta mostrado a los usuarios corresponde siempre a la única Encuesta con Vigente = Sí, compuesta por preguntas activas del catálogo de RF-01, en el orden ahí configurado para esa Encuesta.

---
---

# RF-03 — Encuesta de Satisfacción al Cierre de Ticket

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Media        |
| Estado         | Definición   |
| Dependencias   | RF-02        |

## Objetivo

Mostrar automáticamente, dentro del timeline de Trayectoria, la Encuesta vigente (RF-02) cuando el Ticket o la Solicitud de Servicio alcanza su estatus terminal de cierre exitoso, y capturar las respuestas del usuario.

## Descripción

El bloque de encuesta se despliega en la parte superior del timeline de Trayectoria, inmediatamente al alcanzar el estatus terminal correspondiente:

| Entidad | Estatus que activa la encuesta |
|---|---|
| Ticket | Atendido |
| Solicitud de Servicio — Proyecto | Entregado |
| Solicitud de Servicio — Equipo de Cómputo | Entregado |

El bloque muestra siempre las preguntas de la única Encuesta vigente en ese momento (RF-02), en el orden ahí configurado. El envío de la encuesta es una interacción exclusiva del usuario dentro del timeline: **no genera** ninguna entrada en el Centro de Notificaciones ni en los canales de Push/Correo del sistema.

Cada respuesta capturada se almacena relacionada con el folio del Ticket o Solicitud de Servicio al que pertenece y con la Encuesta que estaba vigente al momento de la captura, quedando disponible para su visualización conforme a RF-04.

---

## US-3.1 — Aparición automática de la encuesta vigente

Como usuario que reportó una petición, quiero que al cerrarse mi Ticket o Solicitud de Servicio se muestre automáticamente la encuesta de satisfacción vigente en la Trayectoria, para dar mi opinión sin salir de "Mis Tickets".

### Reglas de negocio

**RN-3.1** El bloque de encuesta se muestra únicamente cuando el estatus vigente de la entidad corresponde a su estatus terminal de cierre exitoso: Atendido (Ticket) o Entregado (Solicitud de Servicio, tanto variante Proyecto como Equipo de Cómputo), y existe una Encuesta con Vigente = Sí en el catálogo de RF-02.

**RN-3.2** El bloque de encuesta se muestra en la parte superior del timeline, antes del nodo del estatus terminal.

**RN-3.3** Las preguntas mostradas y su orden corresponden a la composición de la Encuesta vigente (RF-02), incluyendo únicamente las preguntas con Estado del Registro = Activo en el catálogo de RF-01.

**RN-3.4** Una pregunta marcada como Obligatoria debe responderse para poder enviar la encuesta; las preguntas no obligatorias pueden omitirse.

**RN-3.5** El envío de la encuesta no genera ninguna entrada en el Centro de Notificaciones ni dispara correo o Push.

**RN-3.6** Una vez que el usuario envía sus respuestas, el bloque de encuesta se reemplaza por un mensaje de agradecimiento y no vuelve a solicitar captura para ese mismo folio, aun si la Encuesta vigente cambia posteriormente.

**RN-3.7** Si el usuario no responde la encuesta, el bloque permanece disponible en el timeline sin limitar el acceso al resto de la información de la Trayectoria.

### Criterios de Aceptación

**CA-3.1.1 — Aparición automática en Ticket**
Dado que un Ticket cambia a estatus Atendido y existe una Encuesta vigente
Cuando el usuario que lo reportó consulta la Trayectoria
Entonces el sistema muestra el bloque de encuesta con las preguntas de la Encuesta vigente en la parte superior del timeline.

**CA-3.1.2 — Aparición automática en Solicitud de Servicio — Proyecto**
Dado que una Solicitud de Servicio de tipo Proyecto cambia a estatus Entregado y existe una Encuesta vigente
Cuando el usuario que la reportó consulta la Trayectoria
Entonces el sistema muestra el bloque de encuesta con las preguntas de la Encuesta vigente en la parte superior del timeline.

**CA-3.1.3 — Aparición automática en Solicitud de Servicio — Equipo de Cómputo**
Dado que una Solicitud de Servicio de tipo Equipo de Cómputo cambia a estatus Entregado y existe una Encuesta vigente
Cuando el usuario que la reportó consulta la Trayectoria
Entonces el sistema muestra el bloque de encuesta con las preguntas de la Encuesta vigente en la parte superior del timeline.

**CA-3.1.4 — Envío de respuestas**
Dado que el usuario captura sus respuestas, incluyendo todas las preguntas obligatorias, y selecciona "Enviar opinión"
Cuando el sistema procesa el envío
Entonces guarda cada respuesta relacionada al folio, a la pregunta correspondiente y a la Encuesta vigente que la originó, y reemplaza el bloque de encuesta por un mensaje de agradecimiento.

**CA-3.1.5 — Validación de preguntas obligatorias**
Dado que el usuario intenta enviar la encuesta sin responder una pregunta marcada como Obligatoria
Cuando confirma el envío
Entonces el sistema no permite continuar y señala la pregunta pendiente.

**CA-3.1.6 — Sin notificación asociada**
Dado que el usuario envía la encuesta de satisfacción
Cuando el sistema procesa el envío
Entonces no se genera ninguna entrada en el Centro de Notificaciones ni se dispara correo o Push.

**CA-3.1.7 — Sin Encuesta vigente**
Dado que ninguna Encuesta del catálogo de RF-02 se encuentra vigente
Cuando un Ticket o Solicitud de Servicio alcanza su estatus terminal de cierre exitoso
Entonces el sistema no muestra ningún bloque de encuesta en la Trayectoria.

---

**Regla transversal:**
Este RF reutiliza el timeline de Trayectoria como punto de despliegue de la encuesta y los estatus terminales de cierre exitoso ya existentes en el Ticket y la Solicitud de Servicio como disparadores de aparición; no crea nuevos estados ni grupos de estados en los catálogos de administración de estados del sistema, y el envío de la encuesta no genera eventos en el Centro de Notificaciones ni en los canales de correo/Push. El contenido mostrado depende en todo momento de la Encuesta vigente definida en RF-02, y toda respuesta capturada queda disponible para su visualización conforme a RF-04.

---
---

# RF-04 — Consulta de Respuestas de la Encuesta de Satisfacción

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Media        |
| Estado         | Definición   |
| Dependencias   | RF-03        |

## Objetivo

Permitir visualizar las respuestas capturadas por los usuarios en la Encuesta de Satisfacción (RF-03), tanto el detalle de un folio específico como mediante un listado general de todas las respuestas registradas en el sistema.

## Descripción

El sistema debe permitir visualizar las respuestas ya enviadas por los usuarios, relacionándolas siempre con el folio del Ticket o Solicitud de Servicio al que pertenecen y con la Encuesta que estaba vigente al momento de la captura. La visualización está disponible en dos modalidades:
- **Detalle por folio**: al consultar un Ticket o Solicitud de Servicio específico, se muestran las respuestas capturadas para ese folio.
- **Listado general**: un módulo de consulta que muestra todas las respuestas registradas en el sistema.

### Información mostrada por respuesta

| Campo | Descripción |
|---|---|
| Folio | Ticket o Solicitud de Servicio al que pertenece la respuesta. |
| Encuesta | Encuesta (RF-02) que estaba vigente al momento de la captura. |
| Pregunta | Texto de la pregunta respondida. |
| Respuesta capturada | Valor capturado por el usuario. |
| Fecha/hora de envío | Momento en que el usuario envió la encuesta. |

---

## US-4.1 — Consulta de respuestas

Como responsable de calidad del servicio, quiero visualizar las respuestas de la encuesta de satisfacción relacionadas a cada Ticket o Solicitud de Servicio, para dar seguimiento a la percepción del usuario sobre el servicio recibido.

### Reglas de negocio

**RN-4.1** La visualización, tanto por folio como en el listado general, solo muestra respuestas ya enviadas por el usuario; no expone bloques de encuesta pendientes de respuesta.

**RN-4.2** Cada respuesta visualizada se muestra relacionada con su folio, la pregunta respondida, el valor capturado, la fecha/hora de envío y la Encuesta que estaba vigente al momento de la captura.

### Criterios de Aceptación

**CA-4.1.1 — Consulta por folio**
Dado que un Ticket o Solicitud de Servicio tiene respuestas de encuesta registradas
Cuando el responsable consulta el detalle de ese folio
Entonces visualiza cada pregunta junto con la respuesta capturada por el usuario, la fecha/hora de envío y la Encuesta a la que perteneció.

**CA-4.1.2 — Folio sin respuesta registrada**
Dado que un Ticket o Solicitud de Servicio no tiene respuestas de encuesta registradas
Cuando el responsable consulta el detalle de ese folio
Entonces el sistema indica que no hay respuesta de encuesta registrada para ese folio.

**CA-4.1.3 — Consulta general**
Dado que existen respuestas de encuesta registradas en el sistema
Cuando el responsable consulta el módulo de respuestas
Entonces puede visualizar el listado de respuestas, relacionando cada una con su folio de origen y la Encuesta correspondiente.

---

**Regla transversal:**
Este RF es de solo visualización: no modifica el estatus del Ticket ni de la Solicitud de Servicio, ni la Encuesta vigente, ni el catálogo de Preguntas; consume únicamente las respuestas ya almacenadas conforme a RF-03.

---
