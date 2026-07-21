# Pruebas Funcionales — Encuesta de Satisfacción al Cierre de Ticket

| Campo               | Valor                                                            |
|---------------------|-------------------------------------------------------------------|
| Versión             | 1.0                                                                |
| Fecha               | 2026-07-08                                                         |
| Estado              | Definición                                                         |
| Documento base      | [Encuesta de Satisfacción al Cierre de Ticket.md](./Encuesta%20de%20Satisfacción%20al%20Cierre%20de%20Ticket.md) (v1.2) |
| Autor               | QA                                                                  |
| Rol de referencia   | Analista de Pruebas Funcionales (caja negra, basado en CA/RN)      |

---

## 1. Objetivo

Definir los casos de prueba funcionales necesarios para validar RF-01 (Administración del Catálogo de Preguntas), RF-02 (Administración del Catálogo de Encuestas), RF-03 (Encuesta de Satisfacción al Cierre de Ticket) y RF-04 (Consulta de Respuestas de la Encuesta de Satisfacción), a partir de las Reglas de Negocio (RN) y Criterios de Aceptación (CA) descritos en el documento base, y estimar el esfuerzo de ejecución para un único colaborador de QA.

## 2. Alcance de las pruebas

**Incluye:**
- Validación funcional de las operaciones del catálogo de Preguntas (alta, consulta, edición, eliminación, inactivación/reactivación) — RF-01.
- Validación funcional de las operaciones del catálogo de Encuestas, incluyendo la composición de preguntas con su orden y el control de cuál Encuesta es Vigente — RF-02.
- Validación funcional de la aparición automática del bloque de encuesta en la Trayectoria al cerrarse exitosamente un Ticket o una Solicitud de Servicio (variantes Proyecto y Equipo de Cómputo), y de la captura/envío de respuestas — RF-03.
- Validación funcional de la consulta de respuestas, tanto por folio como en listado general — RF-04.
- Regresión puntual sobre el timeline de Trayectoria y el cierre de Ticket/Solicitud de Servicio, para confirmar que el nuevo bloque de encuesta no afecta el flujo ya existente.
- Verificación de bitácora de auditoría del catálogo de Preguntas (RN-1.6) y del catálogo de Encuestas (RN-2.10), mediante las pantallas correspondientes en Business Suite.
- Verificación de comportamiento por rol (administrador del sistema, usuario que reporta, responsable de calidad del servicio) y restricción por propiedad del folio.
- Casos negativos y de borde derivados directamente de las Reglas de Negocio (duplicados, campos obligatorios, preguntas/encuestas inactivas, ausencia de Encuesta vigente, doble envío).

**No incluye:**
- Pruebas de diseño visual/UX (paleta de colores, tipografía) del bloque de encuesta dentro de la Trayectoria.
- El flujo completo de estados del Ticket y de la Solicitud de Servicio; solo se validan sus estatus terminales (Atendido / Entregado) como disparador de la encuesta.
- Pruebas de carga, rendimiento o seguridad (penetration testing).
- Un segundo ciclo de retest de defectos ni regresión formal sobre otras pantallas; el estimado cubre únicamente el diseño ya realizado en este documento y **una primera pasada de ejecución**. Si se detectan defectos, el retest correspondiente deberá estimarse por separado una vez conocido el volumen y la severidad de los hallazgos.
- Preparación de ambiente y datos de prueba: se asume que ya están disponibles (ver Supuestos).

## 3. Supuestos y prerrequisitos

1. El ambiente de pruebas (QA/Staging) tiene desplegados los cambios de RF-01 a RF-04 en InnovApp y Business Suite.
2. Existe al menos **1 usuario con rol de administrador del sistema**, para administrar los catálogos de Preguntas (RF-01) y Encuestas (RF-02).
3. Existen al menos **2 usuarios de prueba distintos** ("Usuario A" y "Usuario B"), cada uno con capacidad de reportar peticiones, para validar la restricción por propiedad del folio en RF-03.
4. Existe al menos **1 usuario con rol de responsable de calidad del servicio**, para validar la consulta de respuestas (RF-04).
5. El "Usuario A" cuenta con Tickets y Solicitudes de Servicio (variante Proyecto y variante Equipo de Cómputo) que puedan llevarse a sus estatus terminales (Atendido / Entregado) durante la ejecución; se requerirá más de un folio de cada tipo, ya que varios casos son de un solo uso (una vez respondida o alcanzado el cierre, el folio no vuelve a mostrar el bloque).
6. El catálogo de Preguntas permite, desde el inicio de la prueba, dar de alta preguntas de los tres tipos de respuesta (Escala/Estrellas, Sí/No, Texto libre) sin restricciones previas.
7. Existe una pantalla en Business Suite donde se puede consultar la bitácora de auditoría de ambos catálogos (confirmado con el usuario; no se requiere acceso a base de datos).
8. El mecanismo de notificaciones ya existente (Centro de Notificaciones, correo, Push) está operativo en el ambiente de pruebas, para validar que el envío de la encuesta **no** dispara ninguno de esos eventos (CA-3.1.6).

Si alguno de estos supuestos no se cumple al iniciar la ejecución, el tiempo estimado en la Sección 8 deberá ajustarse.

## 4. Estrategia

- Pruebas funcionales de caja negra, un caso de prueba por cada Criterio de Aceptación del documento base, más casos adicionales para Reglas de Negocio no cubiertas explícitamente por un CA (p. ej. RN-1.5, RN-2.5, RN-2.7, RN-3.2, RN-3.6), más regresión puntual y verificación de roles.
- Ejecución manual, un solo colaborador, con evidencia (capturas de pantalla) por caso.
- Prioridad **Alta** para los casos que bloquean el flujo principal (aparición automática de la encuesta, envío de respuestas, marcar Encuesta vigente, restricción por propiedad); **Media** para validaciones de reglas complementarias y catálogos; **Baja** para verificaciones menores.

*Nota: los estimados se expresan en días considerando una jornada laboral de 8 horas (480 minutos = 1 día).*

## 5. Casos de prueba — RF-01 Administración del Catálogo de Preguntas

| ID | Caso de prueba | Pasos resumidos | Resultado esperado | CA / RN | Prioridad | Estimado |
|----|-----------------|------------------|---------------------|---------|-----------|----------|
| TC-01.01 | Alta de pregunta válida (3 tipos de respuesta) | Registrar una pregunta de tipo Escala/Estrellas, una de Sí/No y una de Texto libre, con clave, texto y obligatoriedad | Las 3 preguntas quedan disponibles en el catálogo, cada una con su propio Tipo de respuesta | CA-1.1.1 / RN-1.4 | Alta | 0.04 día |
| TC-01.02 | Rechazo por clave duplicada | Registrar una pregunta con la misma clave que una existente | El sistema impide el registro e informa que ya existe | RN-1.1 | Alta | 0.02 día |
| TC-01.03 | Campos obligatorios al registrar | Intentar guardar sin texto, sin tipo de respuesta o sin definir obligatoriedad | El sistema no permite guardar y solicita el campo faltante | RN-1.3 | Media | 0.02 día |
| TC-01.04 | Edición de pregunta sin afectar respuestas previas | Modificar texto, tipo de respuesta u obligatoriedad de una pregunta con respuestas ya registradas | Se actualiza la configuración; las respuestas ya capturadas con la configuración anterior no se alteran | CA-1.1.2 | Alta | 0.04 día |
| TC-01.05 | Eliminación física sin respuestas registradas | Sobre una pregunta sin respuestas, ejecutar Eliminar | Se elimina físicamente del catálogo y de la composición de cualquier Encuesta que la incluyera | CA-1.1.3 | Alta | 0.02 día |
| TC-01.06 | Restricción de eliminación con respuestas registradas | Intentar eliminar una pregunta que ya tiene respuestas registradas | El sistema impide la eliminación física y sugiere marcarla como Inactiva | CA-1.1.4 | Alta | 0.03 día |
| TC-01.07 | Inactivación y efecto en la Encuesta vigente | Marcar como Inactiva una pregunta activa incluida en la Encuesta vigente | La pregunta deja de mostrarse en el bloque de encuesta de peticiones aún no respondidas, sin eliminarse de la composición de esa Encuesta | CA-1.1.5 | Alta | 0.04 día |
| TC-01.08 | Pregunta inactiva no disponible para nuevas Encuestas | Con una pregunta Inactiva, intentar agregarla a la composición de una Encuesta (RF-02) | El selector de preguntas no la ofrece / el sistema impide agregarla | RN-1.5 | Media | 0.02 día |
| TC-01.09 | Reactivación de pregunta | Sobre una pregunta Inactiva, ejecutar Reactivar | Estado del Registro cambia a Activo y vuelve a estar disponible para componer Encuestas | RN-1.5 (complemento) | Media | 0.02 día |
| TC-01.10 | Consulta del catálogo | Abrir el listado del catálogo de Preguntas | Se visualiza texto, tipo de respuesta, obligatoriedad y Estado del Registro de cada pregunta | CA-1.1.6 | Media | 0.02 día |
| TC-01.11 | Registro en bitácora de auditoría | Registrar, editar e inactivar una pregunta; consultar la bitácora de auditoría | Cada cambio queda registrado (usuario, fecha, acción) | RN-1.6 | Media | 0.04 día |

**Subtotal RF-01:** 11 casos — **0.31 día**

## 6. Casos de prueba — RF-02 Administración del Catálogo de Encuestas

| ID | Caso de prueba | Pasos resumidos | Resultado esperado | CA / RN | Prioridad | Estimado |
|----|-----------------|------------------|---------------------|---------|-----------|----------|
| TC-02.01 | Alta de Encuesta con composición y orden | Capturar clave/nombre, seleccionar varias preguntas activas del catálogo de RF-01 y definir su orden, guardar | Se crea la Encuesta con Vigente = No por defecto y la composición/orden definidos | CA-2.1.1 | Alta | 0.04 día |
| TC-02.02 | Rechazo por nombre duplicado | Registrar una Encuesta con el mismo nombre que una existente | El sistema impide el registro | RN-2.1 | Alta | 0.02 día |
| TC-02.03 | Rechazo por clave duplicada | Registrar una Encuesta con la misma clave que una existente | El sistema impide el registro | RN-2.2 | Alta | 0.02 día |
| TC-02.04 | Edición de composición (agregar/quitar/reordenar) | Sobre una Encuesta existente con respuestas ya registradas, agregar, quitar y reordenar preguntas | Se actualiza la composición sin afectar las respuestas ya registradas a través de esa Encuesta | CA-2.1.2 | Alta | 0.04 día |
| TC-02.05 | Marcar como vigente quita vigencia previa | Con una Encuesta ya Vigente, marcar otra Encuesta activa (con al menos una pregunta activa) como Vigente | La nueva Encuesta queda como única Vigente; la anterior pierde la vigencia en la misma operación | CA-2.1.3 / RN-2.3 | Alta | 0.04 día |
| TC-02.06 | Bloqueo de vigencia sin preguntas activas | Intentar marcar como Vigente una Encuesta cuya composición no tiene ninguna pregunta activa | El sistema impide la acción | CA-2.1.4 | Alta | 0.03 día |
| TC-02.07 | Bloqueo de vigencia por Encuesta inactiva | Intentar marcar como Vigente una Encuesta con Estado del Registro = Inactivo | El sistema impide la acción | CA-2.1.5 | Alta | 0.03 día |
| TC-02.08 | Solo preguntas activas en la composición | Intentar agregar una pregunta Inactiva a la composición de una Encuesta | El sistema no la ofrece / impide agregarla | RN-2.5 | Media | 0.02 día |
| TC-02.09 | Restricción de eliminación con respuestas registradas | Intentar eliminar físicamente una Encuesta que ya tiene respuestas registradas | El sistema impide la eliminación y sugiere inactivarla | CA-2.1.6 | Alta | 0.03 día |
| TC-02.10 | Eliminación física sin respuestas registradas | Sobre una Encuesta sin respuestas, ejecutar Eliminar | Se elimina físicamente del catálogo | RN-2.8 | Media | 0.02 día |
| TC-02.11 | Sin Encuesta vigente al cierre de Ticket/SS | Sin ninguna Encuesta Vigente = Sí, llevar un Ticket/SS a su estatus terminal | No se muestra ningún bloque de encuesta en la Trayectoria | CA-2.1.7 | Alta | 0.03 día |
| TC-02.12 | Consulta del catálogo | Abrir el listado de Encuestas | Se visualiza nombre, descripción, Estado del Registro, si es la Vigente y la composición con su orden | CA-2.1.8 | Media | 0.02 día |
| TC-02.13 | Orden de preguntas de la Encuesta vigente | Configurar distinto orden de una misma pregunta reutilizada en dos Encuestas; marcar una como Vigente | El bloque mostrado usa el orden definido en la Encuesta Vigente, no el de la otra Encuesta | RN-2.7 | Media | 0.03 día |
| TC-02.14 | Registro en bitácora de auditoría | Registrar, editar composición y cambiar la Encuesta vigente; consultar la bitácora | Cada cambio, incluido el cambio de vigencia, queda registrado | RN-2.10 | Media | 0.04 día |

**Subtotal RF-02:** 14 casos — **0.41 día**

## 7. Casos de prueba — RF-03 Encuesta de Satisfacción al Cierre de Ticket

| ID | Caso de prueba | Pasos resumidos | Resultado esperado | CA / RN | Prioridad | Estimado |
|----|-----------------|------------------|---------------------|---------|-----------|----------|
| TC-03.01 | Aparición automática en Ticket | Llevar un Ticket propio del Usuario A a estatus Atendido, con una Encuesta vigente | El bloque de encuesta con las preguntas de la Encuesta vigente aparece en la Trayectoria | CA-3.1.1 | Alta | 0.03 día |
| TC-03.02 | Aparición automática en SS — Proyecto | Llevar una Solicitud de Servicio tipo Proyecto a estatus Entregado, con una Encuesta vigente | El bloque de encuesta aparece en la Trayectoria | CA-3.1.2 | Alta | 0.03 día |
| TC-03.03 | Aparición automática en SS — Equipo de Cómputo | Llevar una Solicitud de Servicio tipo Equipo de Cómputo a estatus Entregado, con una Encuesta vigente | El bloque de encuesta aparece en la Trayectoria | CA-3.1.3 | Alta | 0.03 día |
| TC-03.04 | Ubicación del bloque en el timeline | Sobre un folio con encuesta pendiente, revisar la posición del bloque respecto al nodo del estatus terminal | El bloque se muestra en la parte superior del timeline, antes del nodo terminal | RN-3.2 | Media | 0.02 día |
| TC-03.05 | Solo preguntas activas y en el orden configurado | Con una pregunta Inactiva dentro de la composición de la Encuesta vigente, revisar el bloque mostrado | Solo se muestran las preguntas activas, en el orden definido en RF-02 | RN-3.3 | Media | 0.02 día |
| TC-03.06 | Envío de respuestas exitoso | Capturar todas las preguntas obligatorias (y opcionalmente las no obligatorias) y enviar | Se guarda cada respuesta relacionada al folio, la pregunta y la Encuesta vigente; se reemplaza el bloque por el mensaje de agradecimiento | CA-3.1.4 | Alta | 0.04 día |
| TC-03.07 | Validación de preguntas obligatorias | Intentar enviar sin responder una pregunta marcada como Obligatoria | El sistema no permite continuar y señala la pregunta pendiente | CA-3.1.5 | Alta | 0.02 día |
| TC-03.08 | Preguntas no obligatorias pueden omitirse | Enviar la encuesta respondiendo solo las obligatorias, omitiendo las no obligatorias | El sistema permite el envío sin exigir las preguntas no obligatorias | RN-3.4 | Media | 0.02 día |
| TC-03.09 | Sin notificación asociada | Enviar la encuesta y revisar Centro de Notificaciones, correo y Push | No se genera ninguna entrada ni se dispara correo/Push | CA-3.1.6 | Media | 0.02 día |
| TC-03.10 | Sin Encuesta vigente al momento del cierre | Sin Encuesta Vigente = Sí, llevar un Ticket o SS a su estatus terminal | No se muestra bloque de encuesta alguno en la Trayectoria | CA-3.1.7 | Alta | 0.02 día |
| TC-03.11 | Agradecimiento y no repetición para el mismo folio | Tras enviar la encuesta de un folio, volver a consultar su Trayectoria | Se muestra el mensaje de agradecimiento; no se vuelve a solicitar captura para ese folio | RN-3.6 | Alta | 0.04 día |
| TC-03.12 | Cambio de Encuesta vigente no reabre folio ya respondido | Tras enviar la encuesta de un folio, cambiar cuál Encuesta es la Vigente y volver a consultar ese folio | El folio sigue mostrando el mensaje de agradecimiento, no un nuevo bloque de encuesta | RN-3.6 (borde) | Media | 0.03 día |
| TC-03.13 | Encuesta sin responder no limita la Trayectoria | Sobre un folio con encuesta pendiente sin responder, navegar el resto de la información de la Trayectoria | El bloque permanece disponible sin bloquear el acceso al resto del contenido | RN-3.7 | Media | 0.02 día |
| TC-03.14 | Restricción por propiedad del folio | Usuario B intenta visualizar/responder el bloque de encuesta de un folio reportado por Usuario A | El sistema no expone ni permite responder la encuesta de un folio ajeno | Transversal (seguridad funcional) | Alta | 0.04 día |

**Subtotal RF-03:** 14 casos — **0.38 día**

## 8. Casos de prueba — RF-04 Consulta de Respuestas de la Encuesta de Satisfacción

| ID | Caso de prueba | Pasos resumidos | Resultado esperado | CA / RN | Prioridad | Estimado |
|----|-----------------|------------------|---------------------|---------|-----------|----------|
| TC-04.01 | Consulta por folio con respuestas | Consultar el detalle de un folio con encuesta ya respondida | Se visualiza cada pregunta con su respuesta, fecha/hora de envío y la Encuesta a la que perteneció | CA-4.1.1 | Alta | 0.03 día |
| TC-04.02 | Folio sin respuesta registrada | Consultar el detalle de un folio sin respuestas de encuesta | El sistema indica que no hay respuesta de encuesta registrada para ese folio | CA-4.1.2 | Media | 0.02 día |
| TC-04.03 | Consulta general (listado) | Abrir el módulo de listado general de respuestas | Se visualiza el listado completo, relacionando cada respuesta con su folio y Encuesta | CA-4.1.3 | Alta | 0.02 día |
| TC-04.04 | No se exponen encuestas pendientes | Revisar el detalle por folio y el listado general sobre un folio con encuesta aún no respondida | No aparece ningún bloque/registro de encuesta pendiente, solo respuestas ya enviadas | RN-4.1 | Media | 0.02 día |
| TC-04.05 | Información completa por respuesta | Revisar los campos mostrados por cada respuesta en el listado y en el detalle | Se muestra folio, Encuesta, pregunta, valor capturado y fecha/hora de envío | RN-4.2 | Media | 0.02 día |
| TC-04.06 | Acceso del rol responsable de calidad | Ingresar al módulo de consulta con el usuario con rol de responsable de calidad del servicio | El usuario puede acceder y visualizar tanto el detalle por folio como el listado general | Transversal (rol) | Media | 0.02 día |

**Subtotal RF-04:** 6 casos — **0.13 día**

## 9. Casos de prueba — Regresión de Trayectoria y cierre de Ticket/SS

| ID | Caso de prueba | Pasos resumidos | Resultado esperado | CA / RN | Prioridad | Estimado |
|----|-----------------|------------------|---------------------|---------|-----------|----------|
| TC-REG.01 | Cierre normal de Ticket a Atendido | Cerrar un Ticket hasta Atendido siguiendo el flujo existente, con el nuevo bloque de encuesta activo | El Ticket transiciona a Atendido con normalidad; el resto del flujo no se ve alterado | Regresión | Media | 0.03 día |
| TC-REG.02 | Cierre normal de SS (Proyecto y Equipo de Cómputo) a Entregado | Cerrar una SS de cada variante hasta Entregado siguiendo el flujo existente | Ambas variantes transicionan a Entregado con normalidad | Regresión | Media | 0.03 día |
| TC-REG.03 | Integridad del resto del timeline de Trayectoria | Con el bloque de encuesta visible, revisar que el resto de nodos/información del timeline se muestren correctamente | El timeline conserva toda su información previa; el bloque de encuesta no la oculta ni desordena | Regresión | Media | 0.02 día |

**Subtotal Regresión:** 3 casos — **0.08 día**

## 10. Casos de prueba — Roles y multiusuario

| ID | Caso de prueba | Pasos resumidos | Resultado esperado | CA / RN | Prioridad | Estimado |
|----|-----------------|------------------|---------------------|---------|-----------|----------|
| TC-ROL.01 | Administración de catálogos restringida por rol | Intentar acceder a los módulos de administración de Preguntas/Encuestas con un usuario sin rol de administrador | El sistema restringe el acceso a la administración de los catálogos | Transversal (rol) | Media | 0.02 día |
| TC-ROL.02 | Cierre concurrente de dos folios de distintos usuarios | Cerrar casi simultáneamente un folio del Usuario A y uno del Usuario B con la misma Encuesta vigente | Cada usuario visualiza y responde únicamente el bloque de su propio folio, sin interferencia entre ambos | Transversal (concurrencia) | Media | 0.04 día |

**Subtotal Roles/multiusuario:** 2 casos — **0.06 día**

## 11. Estimación de esfuerzo (1 colaborador de QA)

| Actividad | Estimado |
|---|---|
| Revisión del documento de requerimientos y de este documento de pruebas | 0.07 día |
| Ejecución de casos RF-01 (11 casos) | 0.31 día |
| Ejecución de casos RF-02 (14 casos) | 0.41 día |
| Ejecución de casos RF-03 (14 casos) | 0.38 día |
| Ejecución de casos RF-04 (6 casos) | 0.13 día |
| Ejecución de casos de Regresión (3 casos) | 0.08 día |
| Ejecución de casos de Roles/multiusuario (2 casos) | 0.06 día |
| Registro de resultados y evidencias (capturas por caso, bitácora de ejecución) | 0.21 día |
| Reporte de defectos encontrados (si los hubiera) | 0.14 día |
| **Total estimado — primera pasada de ejecución (50 casos)** | **≈ 1.79 días laborales** |

Este estimado **no incluye**:
- Preparación de ambiente/datos de prueba (se asume disponible, ver Sección 3).
- Llevar manualmente los Tickets/Solicitudes de Servicio de prueba a través de todo su flujo previo de estados hasta su estatus terminal; se asume que el colaborador dispone de folios ya cercanos a Atendido/Entregado o de un mecanismo ágil para avanzarlos.
- Retest de defectos ni regresión formal adicional; deberá estimarse aparte según el número y severidad de los defectos encontrados en la primera pasada.

## 12. Riesgos / notas

- TC-03.14 y TC-ROL.02 requieren 2 sesiones de usuario distintas (Usuario A y Usuario B); si solo se cuenta con un usuario de prueba disponible al momento de ejecutar, estos casos deberán reprogramarse, afectando el tiempo total.
- Si no existen folios (Ticket/SS) ya cercanos a su estatus terminal al iniciar la ejecución, se deberá invertir tiempo adicional —no contemplado en este estimado— en avanzarlos manualmente por el flujo de estados previo.
- TC-01.06 y TC-02.09 (restricciones de eliminación con respuestas registradas) requieren que existan preguntas/Encuestas con respuestas previas; si el ambiente está "limpio", deberá generarse ese dato antes de ejecutar el caso, con el tiempo correspondiente.
- Los casos están diseñados 1:1 contra los CA/RN del documento base; cualquier cambio en la versión del documento base (actualmente v1.2) debe reflejarse actualizando esta tabla.
