# Pruebas Funcionales — Rediseño UX/UI de "Mis Tickets": Línea de Tiempo de Trayectoria

| Campo               | Valor                                                            |
|---------------------|-------------------------------------------------------------------|
| Versión             | 1.0                                                                |
| Fecha               | 2026-07-08                                                         |
| Estado              | Definición                                                         |
| Documento base      | [Rediseño UX-UI de Mis Tickets - Línea de Tiempo de Trayectoria.md](./Rediseño%20UX-UI%20de%20Mis%20Tickets%20-%20Línea%20de%20Tiempo%20de%20Trayectoria.md) (v1.0) |
| Autor               | QA                                                                  |
| Rol de referencia   | Analista de Pruebas Funcionales (caja negra, basado en CA/RN)      |

---

## 1. Objetivo

Definir los casos de prueba funcionales necesarios para validar RF-01 (Rediseño UX/UI de "Mis Tickets": Línea de Tiempo de Trayectoria) a partir de las Reglas de Negocio (RN) y Criterios de Aceptación (CA) descritos en el documento base, y estimar el esfuerzo de ejecución para un único colaborador de QA, considerando su validación en Business Suite y en InnovApp (iOS y Android).

## 2. Alcance de las pruebas

**Incluye:**
- Validación funcional de los cinco componentes del timeline de Trayectoria: nodo de evento, bloque de Autorizaciones Digitales, bloque de Notificación, bloque de Documentos/Evidencias y panel "Información del ticket".
- Validación de las reglas de negocio y criterios de aceptación de las User Stories US-1.1 a US-1.6 del documento base.
- Validación del bloque de Validación de Usuario en el nodo "En Validación" del Ticket (US-1.6), incluyendo el cierre automático por expiración de plazo.
- Ejecución del set completo de casos en las **tres plataformas** donde aplica el RF: **Business Suite** (web), **InnovApp iOS** e **InnovApp Android**, conforme a lo definido con el negocio, ya que el timeline es un componente visual/interactivo que puede diferir en su renderización e interacciones táctiles entre plataformas aunque comparta el mismo backend.

**No incluye:**
- El comportamiento de la acción "Cancelar Ticket" (visibilidad, validaciones, catálogo de causas): aunque su botón se renderiza dentro del mismo panel de Trayectoria, está fuera del alcance del documento base y cuenta con su propio documento de pruebas: [Pruebas Funcionales - Cancelación de Ticket por el usuario.md](./Pruebas%20Funcionales%20-%20Cancelación%20de%20Ticket%20por%20el%20usuario.md).
- El bloque de Encuesta de Satisfacción al cierre del Ticket: es una sección distinta dentro de la Trayectoria, fuera del alcance del documento base y con su propio documento de pruebas: [Pruebas Funcionales - Encuesta de Satisfacción al Cierre de Ticket.md](./Pruebas%20Funcionales%20-%20Encuesta%20de%20Satisfacción%20al%20Cierre%20de%20Ticket.md).
- El envío/recepción de notificaciones Push, correo electrónico o las entradas del Centro de Notificaciones: ya validados en [Pruebas Funcionales - Notificaciones por Cambio de Estado.md](./Pruebas%20Funcionales%20-%20Notificaciones%20por%20Cambio%20de%20Estado.md); en este documento solo se valida el **Bloque de Notificación dentro del timeline** (contenido y condición de aparición), no el canal de envío.
- El diseño visual/maquetas gráficas (colores exactos, tipografía, iconografía gráfica, espaciados); únicamente el comportamiento funcional de los componentes.
- El flujo completo de estados de la petición, el Ticket y la Solicitud de Servicio; solo se usa como mecanismo para llevar cada entidad a los estatus necesarios para poblar el timeline.
- El catálogo administrable de estados (nombre, color, ícono); solo se valida que el timeline consuma dicha configuración, no la administración del catálogo en sí.
- El mecanismo de autorización digital y el mecanismo de rechazo automático por expiración de plazo en sí mismos (ya existentes); solo se valida que el timeline los represente correctamente.
- Pruebas de carga, rendimiento o seguridad (penetration testing).
- Un segundo ciclo de retest de defectos ni regresión formal; el estimado cubre únicamente el diseño de este documento y **una primera pasada de ejecución** en las tres plataformas.
- El despliegue en sí de los cambios de RF-01 en el ambiente de QA/Staging (responsabilidad de desarrollo/infraestructura); se asume completado antes de iniciar la preparación de datos (ver Supuesto 1).

## 3. Supuestos y prerrequisitos

1. El ambiente de pruebas (QA/Staging) tiene desplegado el rediseño del panel de Trayectoria (RF-01) en Business Suite y en InnovApp, y la build de InnovApp que lo incluye está disponible tanto para iOS como para Android. **Nota:** a la fecha de este documento, dicho panel no existe en el código fuente (desarrollo 100% nuevo, mismo hallazgo señalado en el documento de pruebas de Notificaciones); debe estar disponible en las tres plataformas antes de ejecutar (ver Riesgos, Sección 9).
2. Se cuenta con un dispositivo/emulador **iOS** y un dispositivo/emulador **Android** con InnovApp instalado, y con acceso a Business Suite (web), todos con las mismas credenciales del usuario de prueba ("Usuario A").
3. El parámetro configurable "Plazo máximo para autorizar" (RN-1.4) y el parámetro "Plazo máximo de validación" por tipo de servicio (RN-1.14) pueden **ajustarse temporalmente a un valor corto (minutos)** en el ambiente de QA, conforme a lo acordado con el negocio, para validar el conteo regresivo y el cierre automático por expiración sin esperar el plazo real de producción. Dicho ajuste debe revertirse al finalizar la ejecución.
4. El estatus "Autorización Financiera" del Ticket no existe todavía en el catálogo de estatus del sistema (mismo hallazgo documentado en Pruebas Funcionales - Notificaciones por Cambio de Estado); las pruebas del bloque de Autorizaciones Digitales de este documento usan en su lugar otro estatus disponible del grupo "En Autorización" (por ejemplo "En Autorización" o "Autorización Interna INN"), ya que el componente a validar es genérico para todo el grupo.
5. Es posible llevar (o el equipo de datos/QA prepara de antemano) al menos una petición del Usuario A con varias transiciones de estatus ya registradas en bitácora, incluyendo: un estatus del grupo "En Autorización" vigente con 2 o más autorizadores (al menos uno en un grupo secuencial, para observar el estatus "En espera"), un estatus de autorización ya resuelto (histórico, para el bloque colapsado), un Ticket en "Cancelado" y otro en "Aut. Rechazada" (ambos con motivo capturado), y un Ticket en "En Validación" vigente.
6. Existe al menos una petición con documentos/evidencias adjuntos de al menos dos tipos de archivo distintos (por ejemplo imagen y PDF) en un evento, y al menos un evento sin adjuntos.
7. Existe al menos 1 usuario con rol de agente de Ticket con acceso a registrar una actividad marcada "Notificación a usuario", y 1 usuario con rol de responsable de Seguimiento Ejecutivo con acceso a marcar un registro como "Notificar a Usuario" (mismo campo ya existente; puede reutilizarse la preparación hecha para el documento de pruebas de Notificaciones si es el mismo ambiente).
8. Existen al menos dos peticiones con tipos de servicio distintos que tengan configurado un "Plazo máximo de validación" diferente entre sí, para validar RN-1.14.
9. La acción "Cancelar Ticket" y el bloque de Encuesta de Satisfacción pueden o no estar desplegados en el ambiente; su presencia o ausencia no bloquea la ejecución de este documento, ya que están fuera de su alcance (ver Sección 2).

Si alguno de estos supuestos no se cumple al iniciar la ejecución, el tiempo estimado en la Sección 8 deberá ajustarse.

## 4. Preparación de ambiente y datos de prueba

| Actividad | Detalle | Estimado |
|---|---|---|
| Confirmar despliegue del panel de Trayectoria en las 3 plataformas | Verificar con desarrollo que Business Suite, InnovApp iOS e InnovApp Android tengan el rediseño desplegado antes de iniciar | 0.02 día |
| Preparar dispositivos/emuladores | Confirmar/instalar InnovApp en el dispositivo/emulador iOS y en el Android, con las credenciales del Usuario A | 0.06 día |
| Preparar entidad con historial de múltiples transiciones | Llevar un Ticket (o SS) del Usuario A a través de al menos 4 estatus distintos, para poblar el timeline con varios nodos | 0.08 día |
| Preparar entidad en autorización vigente con grupo secuencial | Llevar una entidad a un estatus del grupo "En Autorización" (vigente) con 2+ autorizadores, al menos uno en grupo secuencial (para el estatus "En espera") | 0.10 día |
| Preparar entidad con autorización ya resuelta | Llevar otra entidad a un estatus de autorización ya superado por una transición posterior, para el bloque colapsado/histórico | 0.06 día |
| Ajustar parámetros de plazo a valor corto en QA | Configurar temporalmente "Plazo máximo para autorizar" y "Plazo máximo de validación" (para al menos 2 tipos de servicio distintos) a un valor corto | 0.04 día |
| Preparar Ticket en "En Validación" vigente | Llevar un Ticket del Usuario A al estatus "En Validación" | 0.03 día |
| Preparar entidades con motivo capturado | Llevar un Ticket a "Cancelado" y otro a "Aut. Rechazada" (manual), ambos con motivo | 0.05 día |
| Preparar documentos/evidencias | Adjuntar al menos 2 tipos de archivo (imagen, PDF) en un evento; dejar otro evento sin adjuntos | 0.05 día |
| Preparar actividad de Ticket y registro de Seguimiento Ejecutivo con notificación marcada | Registrar una actividad de Ticket con "Notificación a usuario" y un registro de Seguimiento Ejecutivo con "Notificar a Usuario" | 0.04 día |
| **Subtotal preparación de ambiente y datos** |  | **≈ 0.53 día** |

## 5. Estrategia

- Pruebas funcionales de caja negra: un caso de prueba por cada Criterio de Aceptación del documento base, más casos adicionales para Reglas de Negocio no cubiertas explícitamente por un CA (p. ej. RN-1.5, RN-1.6, RN-1.14, y el detalle de "Motivo en el nodo").
- **Pase primario en Business Suite:** el set completo de casos (Sección 6) se ejecuta primero en Business Suite, con la preparación de datos de la Sección 4.
- **Pase de verificación multiplataforma en InnovApp (iOS y Android):** conforme a lo acordado con el negocio, el mismo set de casos se reejecuta en ambos sistemas operativos, reutilizando las mismas entidades y datos ya preparados (no se requiere recrear transiciones de estatus, ya que el backend es compartido). Este pase valida que el mismo contenido y comportamiento del timeline se presenten correctamente en la interfaz móvil (incluyendo interacción táctil para desplegar/colapsar bloques, descarga de documentos vía el mecanismo nativo de cada sistema operativo, y presentación del panel "Información del ticket" y del bloque de Validación de Usuario). Al no requerir nueva preparación de datos ni validar de nuevo la lógica de negocio (ya cubierta en el pase de Business Suite), se estima con un factor reducido (~55%) respecto al tiempo de ejecución del pase primario (ver Sección 7).
- Ejecución manual, un solo colaborador, con evidencia (capturas de pantalla) por caso y por plataforma.
- Prioridad **Alta** para la construcción del timeline, las insignias de estatus, el bloque de Autorizaciones Digitales y el bloque de Validación de Usuario; **Media** para el bloque de Notificación, el bloque de Documentos/Evidencias y el panel "Información del ticket"; **Baja** para verificaciones puramente visuales ya cubiertas indirectamente por otro caso.

*Nota: los estimados se expresan en días considerando una jornada laboral de 8 horas (480 minutos = 1 día).*

## 6. Casos de prueba — Pase primario (Business Suite)

### US-1.1 — Nodo de evento y construcción del timeline

| ID | Caso de prueba | Pasos resumidos | Resultado esperado | CA / RN | Prioridad | Estimado |
|----|-----------------|------------------|---------------------|---------|-----------|----------|
| TC-01.01 | Construcción del timeline con múltiples transiciones | Abrir la Trayectoria de una entidad con 4+ transiciones en bitácora | Se muestra un nodo por cada transición, ordenados del más reciente al más antiguo | CA-1.1.1 | Alta | 0.03 día |
| TC-01.02 | Marca única de estatus vigente | Consultar el timeline de la entidad anterior | Únicamente el nodo del estatus actual muestra la insignia "En curso" | CA-1.1.2 | Alta | 0.02 día |
| TC-01.03 | Origen de la configuración visual del nodo | Comparar color, ícono y mensaje descriptivo de un nodo contra la configuración vigente de ese estado en el catálogo de estados | El color, ícono y mensaje coinciden con el catálogo | CA-1.1.3 | Alta | 0.03 día |
| TC-01.04 | Insignia "Finalizada" en estatus terminal | Consultar el nodo de una entidad en Atendido/Entregado/Cancelado/Aut. Rechazada | El nodo muestra la insignia "Finalizada" | CA-1.1.4 | Alta | 0.02 día |
| TC-01.05 | Nodo intermedio sin insignia | Consultar un nodo ya superado por una transición posterior y que no es estatus terminal | El nodo no muestra ninguna insignia (ni "En curso" ni "Finalizada") | CA-1.1.5 / RN-1.11 | Alta | 0.02 día |
| TC-01.06 | Campos obligatorios del nodo | Revisar un nodo cualquiera del timeline | Se muestran nombre del estatus, actualizado por (usuario o grupo), fecha/hora y mensaje descriptivo en lenguaje de negocio | RN-1.1 / RN-1.3 | Media | 0.03 día |
| TC-01.07 | Motivo visible en nodo "Cancelado" | Consultar el nodo Cancelado de la entidad preparada con motivo | El nodo muestra la causa de cancelación y el texto adicional capturados | RN de contenido del nodo (Sección "Motivo en el nodo") | Alta | 0.03 día |
| TC-01.08 | Motivo visible en nodo "Aut. Rechazada" (rechazo manual) | Consultar el nodo Aut. Rechazada de la entidad rechazada manualmente | El nodo muestra el motivo del rechazo capturado por el autorizador | RN de contenido del nodo (Sección "Motivo en el nodo") | Alta | 0.03 día |
| TC-01.09 | Motivo visible en nodo "Aut. Rechazada" (por expiración de plazo) | Consultar el nodo Aut. Rechazada de una entidad rechazada automáticamente por expiración del plazo de autorización (mecanismo ya existente, fuera de alcance) | El nodo muestra el motivo correspondiente a rechazo por expiración | RN de contenido del nodo (Sección "Motivo en el nodo") | Media | 0.04 día |

**Subtotal US-1.1:** 9 casos — **0.25 día**

### US-1.2 — Bloque de Autorizaciones Digitales

| ID | Caso de prueba | Pasos resumidos | Resultado esperado | CA / RN | Prioridad | Estimado |
|----|-----------------|------------------|---------------------|---------|-----------|----------|
| TC-01.10 | Despliegue automático del nodo vigente en autorización | Abrir el timeline de la entidad con autorización vigente | El bloque "Autorizadores" se muestra desplegado por defecto, con nombre, puesto y estatus individual de cada autorizador, y el temporizador | CA-1.2.1 | Alta | 0.04 día |
| TC-01.11 | Conteo regresivo del tiempo restante | Con el parámetro de plazo ajustado a valor corto (Supuesto 3), consultar el nodo vigente en autorización | Se muestra el tiempo restante calculado contra el parámetro configurado | CA-1.2.2 / RN-1.4 | Alta | 0.05 día |
| TC-01.12 | Actualización de estatus individual por autorizador | Un autorizador registra su decisión (autoriza o rechaza) | El estatus individual de ese autorizador refleja la decisión y la fecha/hora en que se registró | CA-1.2.3 | Alta | 0.04 día |
| TC-01.13 | Colapso automático al dejar de ser vigente | Consultar el nodo de la entidad cuya autorización ya fue resuelta y superada por una transición posterior | El bloque se muestra colapsado (solo encabezado con contador) y ya no se muestra el temporizador | CA-1.2.4 | Alta | 0.04 día |
| TC-01.14 | Consulta histórica manual | Desplegar manualmente el bloque colapsado del nodo anterior | Se muestra el detalle histórico de cada autorizador (nombre, puesto, estatus, fecha/hora) sin temporizador | CA-1.2.5 | Media | 0.03 día |
| TC-01.15 | Estatus "En espera" en grupo secuencial | Consultar el nodo vigente en autorización cuyo grupo es secuencial, sobre un autorizador al que aún no le corresponde turno | El autorizador muestra estatus "En espera" | RN-1.6 | Media | 0.03 día |
| TC-01.16 | Contador de autorizadores visible en ambos estados | Consultar el contador de autorizadores tanto en el nodo desplegado (vigente) como en el colapsado (histórico) | El contador total de autorizadores se muestra en ambos casos | RN-1.5 | Baja | 0.02 día |

**Subtotal US-1.2:** 7 casos — **0.25 día**

### US-1.3 — Bloque de Notificación

| ID | Caso de prueba | Pasos resumidos | Resultado esperado | CA / RN | Prioridad | Estimado |
|----|-----------------|------------------|---------------------|---------|-----------|----------|
| TC-01.17 | Bloque de notificación en Ticket | El agente registra una actividad marcada "Notificación a usuario" sobre un Ticket del Usuario A | El nodo correspondiente muestra un bloque resaltado, distinto del mensaje descriptivo estándar, con el texto de la actividad | CA-1.3.1 / RN-1.8 | Media | 0.03 día |
| TC-01.18 | Bloque de notificación en Solicitud de Servicio | El responsable captura un registro de Seguimiento Ejecutivo con "Notificar a Usuario" marcado | El nodo correspondiente muestra un bloque resaltado con el texto de ese registro | CA-1.3.2 / RN-1.9 | Media | 0.03 día |
| TC-01.19 | Ausencia de bloque de notificación | Consultar un nodo sin actividad marcada (Ticket) ni registro de Seguimiento Ejecutivo marcado (SS) | No se muestra el bloque de notificación resaltado | CA-1.3.3 | Media | 0.02 día |

**Subtotal US-1.3:** 3 casos — **0.08 día**

### US-1.4 — Bloque de Documentos/Evidencias

| ID | Caso de prueba | Pasos resumidos | Resultado esperado | CA / RN | Prioridad | Estimado |
|----|-----------------|------------------|---------------------|---------|-----------|----------|
| TC-01.20 | Visualización de documentos adjuntos | Consultar un nodo con documentos adjuntos de al menos 2 tipos de archivo | Se muestra la lista con nombre, tamaño e ícono correspondiente al tipo de cada archivo | CA-1.4.1 | Media | 0.03 día |
| TC-01.21 | Descarga de documento | Seleccionar la acción de descarga sobre un documento adjunto | El archivo se descarga correctamente | CA-1.4.2 / RN-1.10 | Media | 0.03 día |
| TC-01.22 | Evento sin adjuntos | Consultar un nodo sin documentos adjuntos | No se muestra el bloque de Documentos/Evidencias para ese evento | CA-1.4.3 | Baja | 0.02 día |

**Subtotal US-1.4:** 3 casos — **0.08 día**

### US-1.5 — Panel "Información del ticket"

| ID | Caso de prueba | Pasos resumidos | Resultado esperado | CA / RN | Prioridad | Estimado |
|----|-----------------|------------------|---------------------|---------|-----------|----------|
| TC-01.23 | Apertura y contenido del panel | Desde la Trayectoria, seleccionar "Información del ticket" | Se muestra folio, tipo de servicio, estatus vigente, fecha de registro, descripción completa, datos de quien reporta (nombre, puesto, correo, teléfono) y ubicación (empresa, sitio/corporativo, ciudad) | CA-1.5.1 | Media | 0.03 día |
| TC-01.24 | Consistencia de estatus con el timeline | Cambiar el estatus vigente de la petición y volver a abrir el panel | El estatus mostrado en el panel corresponde al mismo estatus del nodo "En curso" del timeline | CA-1.5.2 | Media | 0.02 día |

**Subtotal US-1.5:** 2 casos — **0.05 día**

### US-1.6 — Bloque de Validación de Usuario (nodo "En Validación")

| ID | Caso de prueba | Pasos resumidos | Resultado esperado | CA / RN | Prioridad | Estimado |
|----|-----------------|------------------|---------------------|---------|-----------|----------|
| TC-01.25 | Aparición del bloque de Validación | Abrir la Trayectoria de un Ticket en "En Validación" vigente | El nodo muestra las opciones "Sí, quedó resuelta" y "No se resolvió" | CA-1.6.1 / RN-1.12 | Alta | 0.03 día |
| TC-01.26 | Confirmación positiva | Seleccionar "Sí, quedó resuelta" | El bloque de opciones desaparece y el timeline agrega el nodo "Atendido" | CA-1.6.2 | Alta | 0.03 día |
| TC-01.27 | Envío bloqueado sin motivo | Seleccionar "No se resolvió" e intentar enviar sin capturar motivo | El sistema no permite el envío y mantiene visible el campo de motivo | CA-1.6.3 / RN-1.13 | Alta | 0.02 día |
| TC-01.28 | Envío con motivo capturado | Seleccionar "No se resolvió", capturar motivo y enviar | El bloque desaparece, se agrega el nodo "En Proceso" y este muestra el motivo capturado | CA-1.6.4 | Alta | 0.03 día |
| TC-01.29 | Cierre automático por expiración de plazo | Con el "Plazo máximo de validación" ajustado a valor corto (Supuesto 3), dejar el bloque sin respuesta hasta que expire | El bloque desaparece, el timeline agrega el nodo "Atendido" y refleja que el cierre fue automático | CA-1.6.5 / RN-1.15 | Alta | 0.05 día |
| TC-01.30 | Plazo de validación distinto por tipo de servicio | Comparar el plazo aplicado en dos Tickets de tipos de servicio distintos, cada uno con su propio "Plazo máximo de validación" configurado | El plazo aplicado a cada Ticket corresponde al configurado para su tipo de servicio, no a un valor global único | RN-1.14 | Media | 0.04 día |

**Subtotal US-1.6:** 6 casos — **0.20 día**

**Subtotal pase primario (Business Suite):** 30 casos — **0.91 día**

## 7. Pase de verificación multiplataforma (InnovApp iOS y Android)

Conforme a lo acordado con el negocio, los mismos 30 casos de la Sección 6 se reejecutan de forma completa en **InnovApp iOS** e **InnovApp Android**, sobre las mismas entidades y datos ya preparados (sin necesidad de repetir la preparación de datos de la Sección 4). El objetivo de este pase no es volver a validar la lógica de negocio (ya cubierta en Business Suite), sino confirmar que el mismo contenido y comportamiento se presentan correctamente en la interfaz móvil, incluyendo:

- Interacción táctil para desplegar/colapsar el bloque de Autorizadores (TC-01.10, TC-01.13, TC-01.14, TC-01.16).
- Renderización y actualización del temporizador de conteo regresivo en pantallas móviles (TC-01.11, TC-01.29).
- Mecanismo nativo de descarga/compartir de documentos adjuntos de cada sistema operativo (TC-01.21).
- Presentación del panel "Información del ticket" como vista o modal en la interfaz móvil (TC-01.23, TC-01.24).
- Captura del motivo mediante teclado nativo en el bloque de Validación de Usuario (TC-01.27, TC-01.28).

Al no requerir nueva preparación de datos ni revalidar la lógica de negocio, se estima con un factor reducido (~55%) respecto al tiempo del pase primario, por plataforma:

| Plataforma | Casos | Estimado |
|---|---|---|
| InnovApp iOS | 30 (mismos TC-01.01 a TC-01.30) | 0.50 día |
| InnovApp Android | 30 (mismos TC-01.01 a TC-01.30) | 0.50 día |
| **Subtotal pase multiplataforma** |  | **≈ 1.00 día** |

Cualquier diferencia de comportamiento encontrada entre plataformas (por ejemplo, un bloque que no colapsa correctamente en un sistema operativo, o un dato que no se actualiza igual) se reporta como defecto específico de esa plataforma.

## 8. Estimación de esfuerzo (1 colaborador de QA)

| Actividad | Estimado |
|---|---|
| Revisión del documento de requerimientos y de este documento de pruebas | 0.05 día |
| Preparación de ambiente y datos de prueba (Sección 4) | 0.53 día |
| Ejecución pase primario — Business Suite (30 casos, Sección 6) | 0.91 día |
| Ejecución pase multiplataforma — InnovApp iOS y Android (Sección 7) | 1.00 día |
| Registro de resultados y evidencias (capturas por caso y por plataforma, bitácora de ejecución) | 0.25 día |
| Reporte de defectos encontrados (si los hubiera) | 0.12 día |
| **Total estimado — primera pasada de ejecución (30 casos × 3 plataformas)** | **≈ 2.86 días laborales** |

Este estimado **no incluye**:
- El despliegue en sí del rediseño de Trayectoria en el ambiente de QA/Staging, en ninguna de las tres plataformas (ver Supuesto 1).
- Retest de defectos ni regresión formal; deberá estimarse aparte según el número y severidad de los defectos encontrados en la primera pasada.
- Las pruebas de "Cancelar Ticket", de la Encuesta de Satisfacción, ni de los canales de notificación (Push/correo/Centro de Notificaciones), cubiertas en sus propios documentos (ver Sección 2).
- La reversión de los parámetros de plazo ajustados temporalmente para pruebas (Supuesto 3) a su valor de producción; se asume responsabilidad de desarrollo/configuración tras el cierre de la ejecución.

## 9. Riesgos / notas

- **El panel de Trayectoria es desarrollo 100% nuevo:** no existe hoy en el código fuente ningún componente de timeline en "Mis Tickets"; todos los casos de este documento, en las tres plataformas, dependen de que el rediseño quede completamente construido (Business Suite, InnovApp iOS e InnovApp Android) antes de iniciar su ejecución, no solo desplegado de forma parcial.
- **Dependencia con el estatus "Autorización Financiera" (no existe aún):** igual que en el documento de pruebas de Notificaciones, este estatus está definido como nuevo en el documento de flujo de estados vigente, fuera de este RF. Los casos del bloque de Autorizaciones Digitales (TC-01.10 a TC-01.16) se ejecutan sobre otro estatus disponible del grupo "En Autorización"; si en el futuro se agrega un caso específico para "Autorización Financiera", deberá reprogramarse cuando ese estatus exista.
- **Ajuste de parámetros de plazo en el ambiente de QA:** los casos TC-01.11 y TC-01.29 requieren que el negocio autorice reducir temporalmente "Plazo máximo para autorizar" y "Plazo máximo de validación" en QA; si no es posible ajustarlos, estos casos deberán ejecutarse con el valor real configurado, lo que puede implicar dejar el caso "en espera" durante horas o días y afectar significativamente el estimado de la Sección 8.
- **Disponibilidad de dispositivos/emuladores iOS y Android:** el pase de la Sección 7 depende de contar con ambos entornos móviles configurados con InnovApp y las credenciales del Usuario A (Supuesto 2); si alguno no está disponible, el pase multiplataforma se limita a la plataforma disponible y debe dejarse constancia explícita en la bitácora de ejecución.
- **Coexistencia con "Cancelar Ticket" y Encuesta de Satisfacción:** ambos elementos pueden renderizarse visualmente dentro del mismo panel de Trayectoria; si su desarrollo (fuera de alcance de este documento) aún no está integrado o presenta errores, podría interferir visualmente con la ejecución de los casos de este documento aunque su lógica no se esté probando aquí. De observarse interferencia, se reporta como defecto y se remite a los documentos de pruebas correspondientes.
- **Volumen y variedad de datos de prueba:** este RF requiere preparar entidades en al menos 7 combinaciones distintas de estatus/condición (multi-transición, autorización vigente secuencial, autorización histórica, Cancelado con motivo, Aut. Rechazada con motivo, En Validación, dos tipos de servicio con plazos distintos); si llevar una entidad a alguna de estas condiciones requiere pasos previos o depende de otro rol/área, el tiempo real de preparación puede superar el estimado de 0.53 día.
- Los casos están diseñados 1:1 (o agrupados por componente) contra los CA/RN del documento base; cualquier cambio en la versión del documento base (actualmente v1.0) debe reflejarse actualizando esta tabla.
