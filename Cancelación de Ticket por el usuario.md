# Requerimientos Funcionales — Cancelación de Ticket por el Usuario que Reporta

| Campo       | Valor                                                            |
|-------------|-------------------------------------------------------------------|
| Versión     | 1.1                                                                |
| Fecha       | 2026-07-07                                                         |
| Estado      | Definición                                                         |
| Módulo      | Innovación & Negocios — Cómputo / Gestión de Proyectos             |
| Autor       | Análisis de Negocio                                                |

---

## 1. Propósito del documento

Este documento describe dos requerimientos funcionales relacionados entre sí:

- **RF-01 — Administración del Catálogo de Motivos de Cancelación**, que permite mantener administrable el listado de motivos que el usuario puede seleccionar al cancelar su petición.
- **RF-02 — Cancelación de Ticket por el usuario que reporta**, que permite que el usuario que reportó una petición pueda cancelarla por sí mismo, sin depender de la intervención del CAU (Centro de Atención a Usuarios), mientras la petición se encuentre en su primera etapa de registro.

El objetivo es que cualquier persona del negocio pueda entender, sin necesidad de consultar otro documento, cómo se administra el catálogo de motivos disponibles, cuándo un usuario puede cancelar su propia petición, qué información debe capturar para hacerlo y qué queda registrado como evidencia de la cancelación.

## 2. Alcance del documento

**Incluye:**
- La administración del catálogo de Motivos de Cancelación (alta, consulta, edición, cancelación y reactivación).
- La acción de usuario "Cancelar Ticket", disponible desde la pantalla "Mis Tickets".
- El registro en la bitácora del servicio de quién ejecuta la cancelación, la fecha y el motivo capturado.
- Las reglas de negocio y los Criterios de Aceptación asociados a ambos requerimientos.

**No incluye:**
- El diseño visual completo del panel donde se muestra la Trayectoria de la petición (mockups, paleta de colores, tipografía).
- El flujo completo de estados de la petición del cliente; este documento solo cubre la cancelación ejecutada directamente por el usuario que reportó.
- El mecanismo general de notificaciones del sistema; se referencia únicamente como el canal ya existente para avisar al usuario del resultado de su cancelación.

## 3. Entidad a la que aplica

Para que este documento se entienda sin depender de otros, este requerimiento aplica sobre la **petición del cliente** (mostrada al usuario como "Ticket" en la pantalla "Mis Tickets"): el registro que crea un usuario al solicitar un servicio, antes de que dicha petición sea clasificada y derive en un flujo de atención más amplio.

El **estatus inicial** de toda petición es **Registrado**. El **estatus terminal** al que llega una petición cancelada es **Cancelado**; una vez alcanzado, la petición no puede volver a transicionar por el flujo normal.

## 4. Índice de requerimientos

| RF | Título | Sistema | Aplica a |
|----|--------|---------|----------|
| [RF-01](#rf-01--administración-del-catálogo-de-motivos-de-cancelación) | Administración del Catálogo de Motivos de Cancelación | Business Suite | Transversal |
| [RF-02](#rf-02--cancelación-de-ticket-por-el-usuario-que-reporta) | Cancelación de Ticket por el usuario que reporta | InnovApp, Business Suite | Servicio Cliente |

---
---

# RF-01 — Administración del Catálogo de Motivos de Cancelación

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Alta         |
| Estado         | Definición   |
| Dependencias   | Ninguna      |

## Objetivo

Permitir la administración centralizada del catálogo de Motivos de Cancelación utilizado por la acción "Cancelar Ticket" descrita en RF-02.

## Descripción

El sistema deberá proporcionar un módulo para administrar el catálogo de Motivos de Cancelación, permitiendo registrar, consultar, editar, cancelar (inactivar) y reactivar sus valores sin requerir despliegue de código.

### Información del catálogo

Cada registro deberá contener como mínimo los siguientes atributos:

| Campo | Obligatorio | Descripción |
|---|---|---|
| Clave del Motivo | Sí | Identificador único del motivo. |
| Nombre del Motivo | Sí | Texto mostrado al usuario en la selección (por ejemplo "Error de captura", "Prueba de sistema", "Ya no se requiere", "Otro"). |
| Requiere texto adicional | Sí | Sí / No. Marca si, al seleccionarse, el sistema debe exigir además un texto libre (aplica típicamente a la opción "Otro"). |
| Estado del Registro | Sí | Activo / Inactivo. |

### Operaciones

El catálogo deberá permitir:
- Registrar
- Consultar
- Editar
- Cancelar (inactivar)
- Reactivar

---

## US-1.1 — Administración del catálogo de motivos

Como administrador del sistema, quiero administrar el catálogo de Motivos de Cancelación, para mantener actualizadas las opciones disponibles para el usuario sin requerir cambios de desarrollo.

### Reglas de negocio

**RN-1.1** El nombre del motivo deberá ser único dentro del catálogo.

**RN-1.2** No podrán existir dos motivos con la misma clave.

**RN-1.3** El nombre del motivo será obligatorio.

**RN-1.4** El campo "Requiere texto adicional" será obligatorio (Sí/No).

**RN-1.5** El Estado del Registro podrá ser Activo o Inactivo.

**RN-1.6** Solo los motivos con Estado del Registro = Activo estarán disponibles para su selección en la acción de cancelación de RF-02.

**RN-1.7** Un motivo inactivado no podrá seleccionarse en nuevas cancelaciones, pero no afecta el historial de cancelaciones que ya lo tengan registrado.

**RN-1.8** El sistema no permitirá eliminar físicamente motivos; únicamente podrán inactivarse.

**RN-1.9** Todo cambio realizado en el catálogo deberá registrarse en la bitácora de auditoría.

### Criterios de Aceptación

**CA-1.1.1 — Registrar Motivo**
Dado que el administrador captura la información obligatoria
Cuando seleccione Registrar
Entonces el sistema creará el nuevo motivo y lo dejará disponible para su selección en la acción de cancelación.

**CA-1.1.2 — Validación de duplicados**
Dado que existe un motivo con el mismo nombre o la misma clave
Cuando el administrador intente registrarlo
Entonces el sistema impedirá el registro e informará que el motivo ya existe.

**CA-1.1.3 — Edición**
Dado un motivo existente
Cuando el administrador modifique su información
Entonces el sistema actualizará el registro conservando su identificador.

**CA-1.1.4 — Inactivación**
Dado un motivo activo
Cuando el administrador seleccione Cancelar
Entonces el sistema cambiará su Estado del Registro a Inactivo sin eliminar la información histórica ni afectar las cancelaciones que ya lo tengan registrado.

**CA-1.1.5 — Reactivación**
Dado un motivo inactivo
Cuando el administrador seleccione Reactivar
Entonces el sistema cambiará su Estado del Registro a Activo siempre que no exista otro motivo activo con el mismo nombre.

**CA-1.1.6 — Consulta**
Dado que existen motivos registrados
Cuando el administrador consulte el catálogo
Entonces visualizará la información configurada, incluyendo nombre, clave, "Requiere texto adicional" y Estado del Registro.

**CA-1.1.7 — Uso en la acción de cancelación**
Dado un motivo inactivo
Cuando un usuario abra el selector de motivos en la acción "Cancelar Ticket" de RF-02
Entonces dicho motivo no aparece disponible para su selección.

---

**Regla transversal:**
El catálogo de Motivos de Cancelación es prerrequisito de RF-02: la acción "Cancelar Ticket" solo puede ejecutarse seleccionando un motivo activo definido en este catálogo, y todo motivo nuevo requerido por el negocio debe darse de alta a través de este catálogo administrable, sin requerir una definición fija adicional en código.

---
---

# RF-02 — Cancelación de Ticket por el Usuario que Reporta

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Alta         |
| Estado         | Definición   |
| Dependencias   | RF-01        |

## Descripción

El sistema deberá incorporar una nueva acción de usuario, **"Cancelar Ticket"**, disponible para cualquier usuario del sistema desde la pantalla "Mis Tickets", únicamente sobre sus propias peticiones. Esta acción es adicional a la cancelación que puede ejecutar el analista del CAU durante su investigación inicial, y aplica exclusivamente a la petición del cliente en su estatus inicial **Registrado**, antes de que el CAU inicie dicha investigación.

### Diseño UX/UI

La acción se ubica en la pantalla "Mis Tickets", dentro del panel de Trayectoria del ticket seleccionado, como un botón secundario ("Cancelar ticket") anclado al bloque del estatus vigente. El botón solo se muestra cuando:
- El ticket pertenece al usuario autenticado (es quien lo reportó), y
- El estatus vigente del ticket es **Registrado**.

Al seleccionar "Cancelar ticket", el sistema debe mostrar un diálogo de confirmación que solicite el motivo mediante una **selección única** contra el catálogo de Motivos de Cancelación administrado en RF-01 (por ejemplo: Error de captura, Prueba de sistema, Ya no se requiere, Otro), antes de aplicar el cambio. Si el motivo seleccionado es **"Otro"**, el diálogo debe habilitar un campo de texto libre obligatorio para que el usuario detalle el motivo.

---

## US-2.1 — Cancelación de la propia petición

Como usuario que reportó una petición, quiero poder cancelarla yo mismo mientras siga en estatus Registrado, para corregir un registro hecho por error o que ya no necesito, sin tener que esperar a que el CAU la revise.

### Reglas de negocio

**RN-2.1** La acción "Cancelar Ticket" estará disponible para todos los usuarios del sistema, pero únicamente será visible/ejecutable sobre peticiones cuyo estatus vigente sea Registrado.

**RN-2.2** Solo el usuario que reportó la petición (campo "Reporta") podrá ejecutar la cancelación; ningún otro usuario, incluyendo otros solicitantes, podrá cancelar una petición que no reportó.

**RN-2.3** La cancelación exigirá la selección de un único Motivo de Cancelación del catálogo administrado en RF-01; no se permite dejar el motivo sin seleccionar ni seleccionar más de uno.

**RN-2.4** Si el Motivo de Cancelación seleccionado tiene marcado "Requiere texto adicional" (por ejemplo "Otro"), el sistema exigirá además la captura de un texto libre obligatorio; para el resto de los motivos, el texto adicional es opcional.

**RN-2.5** No se solicitará adjunto para esta acción.

**RN-2.6** Al ejecutarse la acción, el sistema deberá almacenar en la **bitácora del servicio** de la petición: quién registra la acción (el usuario que ejecutó la cancelación), la fecha en que se registró, y el Motivo de Cancelación seleccionado, incluyendo el texto adicional capturado cuando aplique.

**RN-2.7** Una vez cancelada, la petición queda en estatus Cancelado (terminal) y no podrá volver a transicionar por el flujo normal.

**RN-2.8** La acción "Cancelar Ticket" dejará de estar disponible en cuanto la petición avance a Investigación CAU o a cualquier estatus posterior; a partir de ese punto, la cancelación solo podrá ser ejecutada por el analista del CAU, quien continúa solicitando motivo en texto libre.

**RN-2.9** Solo los Motivos de Cancelación con Estado del Registro = Activo estarán disponibles para su selección; un motivo inactivo no podrá seleccionarse en nuevas cancelaciones, pero no afecta el historial de cancelaciones ya registradas con él.

**RN-2.10** Una vez cancelada la petición, la Trayectoria de la petición se actualiza mostrando el nuevo estatus (Cancelado) junto con el Motivo de Cancelación seleccionado y el texto adicional capturado (si aplica), siguiendo el mismo patrón usado para mostrar el motivo en otras transiciones que requieren justificación.

### Criterios de Aceptación

**CA-2.1.1 — Visibilidad de la acción**
Dado que el usuario autenticado consulta "Mis Tickets"
Cuando una de sus peticiones se encuentra en estatus Registrado
Entonces el botón "Cancelar Ticket" se muestra en la Trayectoria de esa petición.

**CA-2.1.2 — Ocultamiento por estatus**
Dado que una petición del usuario ya no se encuentra en estatus Registrado
Cuando el usuario consulta el detalle de esa petición
Entonces el botón "Cancelar Ticket" no se muestra.

**CA-2.1.3 — Restricción por propiedad**
Dado que un usuario intenta cancelar una petición que no fue reportada por él
Cuando el sistema evalúa la acción (por ejemplo, vía acceso directo o llamada al servicio)
Entonces el sistema impide la cancelación, sin importar el estatus de la petición.

**CA-2.1.4 — Motivo de cancelación obligatorio**
Dado que el usuario selecciona "Cancelar Ticket"
Cuando confirma la acción sin seleccionar un Motivo de Cancelación
Entonces el sistema no permite continuar y solicita seleccionar un motivo del catálogo.

**CA-2.1.5 — Texto adicional obligatorio para "Otro"**
Dado que el usuario selecciona un Motivo de Cancelación marcado como "Requiere texto adicional" (por ejemplo "Otro")
Cuando confirma la acción sin capturar el texto adicional
Entonces el sistema no permite continuar y solicita el texto.

**CA-2.1.6 — Texto adicional opcional para el resto de motivos**
Dado que el usuario selecciona un Motivo de Cancelación que no requiere texto adicional
Cuando confirma la acción sin capturar texto adicional
Entonces el sistema permite continuar con la cancelación.

**CA-2.1.7 — Cancelación exitosa y registro en bitácora**
Dado que el usuario que reportó la petición selecciona un Motivo de Cancelación válido (y el texto adicional si aplica) y confirma la cancelación
Cuando el sistema procesa la acción
Entonces el estatus de la petición cambia a Cancelado, se almacena en la bitácora del servicio quién registró la acción, la fecha y el Motivo de Cancelación (con el texto adicional, si aplica), y se notifica al usuario conforme al mecanismo de notificación ya existente para cancelaciones.

**CA-2.1.8 — Confirmación previa**
Dado que el usuario selecciona "Cancelar Ticket"
Cuando el sistema muestra el diálogo de confirmación
Entonces la petición no se cancela hasta que el usuario confirme explícitamente la acción con el motivo (y el texto adicional, si aplica) capturados.

**CA-2.1.9 — Motivo inactivo no disponible**
Dado que un Motivo de Cancelación fue marcado como Inactivo
Cuando el usuario abre el selector de motivos en el diálogo de cancelación
Entonces dicho motivo no aparece disponible para su selección.

**CA-2.1.10 — Visualización del nuevo estatus y el motivo en la Trayectoria**
Dado que el usuario canceló su ticket seleccionando un Motivo de Cancelación (y capturando el texto adicional, si aplica)
Cuando consulta la Trayectoria de esa petición
Entonces el sistema muestra el nuevo estatus (Cancelado) junto con el Motivo de Cancelación seleccionado y el texto adicional capturado, si lo hubo.

---

**Regla transversal:**
Esta acción es una vía adicional para llegar al estatus Cancelado; no crea un nuevo estado ni un nuevo grupo de estados en los catálogos de administración de estados del sistema. La cancelación afecta la Trayectoria de la petición, mostrando el nuevo estatus (Cancelado) junto con el Motivo de Cancelación y el texto adicional capturados por esta acción, quedando siempre visibles para el usuario en el registro "Cancelado" de la Trayectoria de su petición, y quedan almacenados de forma permanente en la bitácora del servicio junto con quién registró la acción y la fecha en que se realizó.
