# Requerimientos Funcionales — Gestión de Estados (ServicioCliente, Ticket y Solicitud de Servicio) y Monitor CAU

| Campo       | Valor                      |
|-------------|----------------------------|
| Versión     | 0.6                        |
| Fecha       | 2026-07-08                 |
| Estado      | Definición                 |
| Módulo      | Transversal / Cómputo / CAU / Gestión de Proyectos |
| Autor       | Análisis de Negocio        |

---

## 1. Propósito del documento

Registrar los requerimientos funcionales (RF) necesarios para:
- La administración transversal de los catálogos de **Grupos de Estados** y de **Estados**, utilizados para homologar los estatus de los distintos procesos del sistema.
- El ciclo de vida de Estatus de la petición del cliente (**ServicioCliente**), del **Ticket** y de la **Solicitud de Servicio**, incluyendo su bitácora de estatus con Fecha Inicio y Fecha Fin, y el historial de asignaciones del Ticket.
- Las adecuaciones funcionales a la vista **Monitor CAU**, utilizada por el analista del CAU para dar seguimiento a las peticiones del cliente.

Este documento absorbe la administración de los catálogos de Grupos de Estados y de Estados, documentada anteriormente en "RF-US-Estados.md"; dicho documento conserva únicamente el RF de alta de datos específico del estado "Investigación CAU", que depende de los catálogos aquí definidos.

Cada RF incluye descripción, User Stories (US) y Criterios de Aceptación (CA) en formato Dado/Cuando/Entonces.

---

## 2. Alcance del documento

**Incluye:**
- Administración del catálogo de Grupos de Estados: alta, consulta, edición, cancelación y reactivación.
- Administración del catálogo de Estados: alta, consulta, edición, cancelación y reactivación, su relación con el catálogo de Grupos de Estados, y el indicador booleano "Afecta Métricas" que señala si el Estado debe contemplarse en el cálculo de métricas de negocio de los procesos que lo consumen.
- Validación de unicidad de la Clave y del Nombre, tanto en el catálogo de Grupos de Estados como en el catálogo de Estados.
- Diagrama entidad-relación de las entidades Grupo de Estados y Estado.
- Incorporación, en el catálogo de Servicios de Tickets (TipoServicioComputo), de una marca que indica si el tipo de servicio requiere validación y de su tiempo de expiración en horas; el comportamiento de dicha validación queda fuera de alcance de este RF.
- Incorporación de Fecha Inicio y Fecha Fin, aplicada únicamente hacia adelante, a la bitácora de estatus de la petición del cliente, del Ticket y de la Solicitud de Servicio, y al historial de asignaciones del Ticket: regla transversal que los demás requerimientos de este documento deben cumplir al generar dichos registros.
- Transición de la petición del cliente de "Registrado" a "Investigación CAU" al iniciar la revisión desde Monitor CAU.
- Bitácora de estatus de la petición del cliente (ServicioCliente): regla transversal que exige registrar toda transición de Estatus, sin importar el proceso u origen que la ejecute.
- Adecuaciones funcionales sobre la vista Monitor CAU relacionadas con el ciclo de vida de la petición del cliente (ServicioCliente).
- Rediseño de las tarjetas del Monitor CAU: la vista queda acotada a 4 tarjetas de Estatus (Registrado, Requiere Autorización, En Autorización, Investigación CAU), cada una filtrando directamente por el Estatus propio de la petición del cliente.
- Adecuación del wizard de registro que se presenta en Monitor CAU para las peticiones en Estatus "Registrado", para exigir la selección de una persona responsable, tomada de un listado de empleados, según el tipo de servicio elegido (Ticket o Equipo de Cómputo).
- Registro automático de la autorización digital del Ticket (cuando su servicio es "Solicitud de Acceso") o de la Solicitud de Servicio generados desde el wizard, la sincronización del Estatus de la petición del cliente con el resultado de dicha autorización, y la trazabilidad recíproca entre la bitácora de la petición del cliente y la bitácora del Ticket/Solicitud de Servicio para esos movimientos.
- Registro, en el historial de asignaciones del Ticket, de la intervención del analista y departamento del CAU durante el paso obligatorio de la petición por "Investigación CAU", y de la Persona Asignada capturada a continuación en el wizard.
- Alta del Grupo de Estados y del Estado "Ing. en Traslado", utilizable tanto por el Ticket como por la petición del cliente (ServicioCliente).
- Acción "Ing. en Traslado" sobre el Ticket, protegida por permiso especial y disponible únicamente en Estatus "Proceso", que transiciona el Ticket y refleja el mismo movimiento en el Estatus y la bitácora de la petición del cliente relacionada, bloqueando la edición del Ticket mientras permanezca en dicho Estatus; y su acción de reverso a "En Proceso", con el mismo alcance de trazabilidad.
- Alta del Grupo de Estados y del Estado "Espera información", utilizable tanto por el Ticket como por la petición del cliente (ServicioCliente).
- Acción "Espera información" sobre el Ticket, protegida por un permiso especial distinto al de "Ing. en Traslado" y disponible únicamente en Estatus "Proceso", con el mismo alcance de transición, trazabilidad y bloqueo de edición que "Ing. en Traslado"; y su acción de reverso a "En Proceso".
- Alta del Grupo de Estados y del Estado "En Validación", utilizable tanto por el Ticket como por la petición del cliente (ServicioCliente).
- Transición automática del Ticket a "En Validación" al ejecutarse la acción de cierre, cuando el Tipo de Servicio Interno definido en el cierre requiera validación conforme a la marca de RF-03, reflejando el mismo movimiento en el Estatus y la bitácora de la petición del cliente relacionada, y bloqueando la edición del Ticket mientras permanezca en dicho Estatus.
- Job (Tarea Programada) que se ejecuta cada hora, únicamente en horario laboral, para finalizar automáticamente los Tickets en Estatus "En Validación" cuyo plazo de validación (RF-03) ya venció, reflejando dicha finalización en el Ticket, su bitácora, el Estatus de la petición del cliente relacionada y su bitácora.
- Alta del Grupo de Estados y del Estado "Autorización Financiera", utilizable tanto por el Ticket como por la petición del cliente (ServicioCliente).
- Solicitud, desde el Ticket, de la autorización genérica de compras ("Autorización Financiera") ya existente hoy únicamente desde ActivosDiagnosticos, exigiendo al menos una compra registrada en alguno de los Diagnósticos del Ticket; la transición del Ticket a Estatus "Autorización Financiera" con bloqueo de edición; y el reflejo automático de su resolución (Autorizado → "En Proceso"; Rechazado → "Autorización Rechazada"), afectando en todos los casos el Estatus y la bitácora del Ticket y de la petición del cliente relacionada.
- Adecuación del Job existente de cancelación automática de Tickets, para que un Ticket en Estatus "En Autorización" con la tolerancia configurada vencida transicione a "Autorización Rechazada" en lugar de cancelarse, afectando el Estatus y la bitácora del Ticket y de la petición del cliente relacionada, y dejando fuera del alcance del Job a los Tickets ya en "Autorización Rechazada".
- Adecuación del Job existente de cancelación automática de Solicitudes de Servicio, para que acote su alcance exclusivamente a las que están en Estatus "En Autorización" y, al vencer su plazo de 3 días sin resolverse, transicionen a "Autorización Rechazada" en lugar de cancelarse, afectando el Estatus y la bitácora de la Solicitud de Servicio y de la petición del cliente relacionada, ajustando el correo de notificación existente, y dejando fuera del alcance del Job a las Solicitudes ya en "Autorización Rechazada", "Rechazado" o "Inviable".
- Acción "Cancelar" sobre la petición del cliente (ServicioCliente) desde Monitor CAU, disponible bajo demanda cuando la petición se encuentra en Estatus "Registrado" o "Investigación CAU" (es decir, antes de que exista un Ticket o Solicitud de Servicio derivado), protegida por el mismo permiso especial de CAU ya utilizado para Iniciar Revisión, que exige capturar un Motivo de Cancelación (incluyendo la opción "Otros" con texto libre obligatorio) y transiciona la petición a Estatus "Cancelado" (terminal), dejando el movimiento y el motivo registrados en su bitácora.
- Reemplazo completo, para la Solicitud de Servicio del módulo de Gestión de Proyectos (Innovación & Negocios), del ciclo de Estatus PMO ya existente (Solicitud de Revisión → Revisado → En Especificación → Solicitud de Autorización), que queda obsoleto, por dos flujos nuevos y mutuamente excluyentes según el indicador "Proyecto Interno": (a) registro directo como Proyecto Interno con generación automática del Servicio Cliente relacionado; (b) generación automática de la Solicitud desde un Servicio Cliente de tipo Innovación y Negocios, reflejando su Estatus durante "Registrado" e "Investigación CAU", y registrando su autorización digital automática ("Requiere Autorización"/"En Autorización", reutilizando el Estatus compartido "Autorización Rechazada" ante un rechazo digital). Ambos flujos convergen, desde "Análisis Técnico", en las mismas acciones: alta de los Estatus "Solicitar Análisis Técnico" y "Entregado"; sincronización transversal de Estatus y bitácoras con el Servicio Cliente; acciones "Solicitar Análisis Técnico", "Iniciar Análisis Técnico" y "Solicitar Autorización" (esta última hacia el Estatus ya existente "Solicitud Autorización"); aplicabilidad, sin cambios, de la Autorización Interna INN ya existente a partir de dicho Estatus (con "Inviable" como resultado del rechazo interno); nuevas acciones "Pasar a En Espera" y "Pasar a En Proceso" protegidas por un permiso especial propio; y aplicabilidad de las acciones ya existentes de cierre, Stop Estratégico y cancelación, ajustando el cierre para que resulte en "Entregado" en lugar de "Completado".
- Extensión del mismo flujo de Estatus por catálogo (Registrado → Investigación CAU → Requiere Autorización → En Autorización → Análisis Técnico → En Proceso → Entregado, con "Cancelado" y "Autorización Rechazada" como terminales alternos) al maestro de la Solicitud de Servicio cuando esta es de tipo Equipo de Cómputo (identificada por contar con al menos un registro `SolicitudServicioEquipoComputo`), sin alta de Estados nuevos y sin modificar el ciclo de vida propio, la bitácora ni el cálculo de avance de cada registro de detalle, que continúan operando sin cambios.
- Notificación al solicitante (`PersonalReporta`), por tres canales (dentro del sistema, correo electrónico y push), cada vez que su ServicioCliente transiciona a alguno de once Estatus (Registrado, Cancelado, Solicitar Análisis Técnico, Autorización Rechazada, Autorización Financiera, Stop Estratégico, En Proceso, Espera información, En Validación, Atendido, Entregado), incluyendo el alta del catálogo de Notificación de Estatus (Descripción e Ícono por Estatus), el alta de las plantillas de correo correspondientes en el catálogo ya existente `Email`, y la bitácora de envío por canal.
- Documentación del catálogo ya existente Servicios I&N (`ServiciosInnovacionNegocios`) como origen real del "Servicio" seleccionado en el Servicio Cliente, poblado por replicación automática desde los Servicios de Tickets (Externos) y los Servicios de Solicitud, del cual dependen las distinciones de tipo de servicio ya utilizadas en RF-05, RF-08, RF-26 y RF-35.
- Reglas de negocio y criterios de aceptación asociados a los cuarenta y siete requerimientos anteriores.

**No incluye:**
- Un mecanismo equivalente de cancelación o rechazo automático para las Solicitudes de Servicio en Estatus "Rechazado" o "Inviable", que quedan fuera del alcance del Job ajustado en RF-21 sin un reemplazo definido en este documento.
- La acción mediante la cual el usuario que reporta determina si el servicio fue Válido o No Válido, ni el Estatus resultante de dicha resolución (por ejemplo, el reingreso del Ticket a "En Proceso" ante un resultado No Válido): se documentará en un requerimiento independiente, fuera de este documento.
- El alta de datos del Estado "Investigación CAU" en el catálogo de Grupos de Estados y en el catálogo de Estados (ver "RF-US-Estados.md", RF-01).
- El detalle de cómo cada Ticket o Solicitud de Servicio deriva su propio Estatus fuera del flujo de autorización digital descrito en RF-09; este documento solo exige que dicho ciclo se refleje en el Estatus propio de la petición del cliente (ServicioCliente) para que las tarjetas de RF-07 puedan filtrarlo directamente.
- La administración (alta, edición, cancelación, reactivación) del catálogo de Motivos de Cancelación consumido por RF-22: se documentará en un requerimiento independiente, fuera de este documento; RF-22 solo exige que dicho catálogo exista, sea seleccionable y contenga el motivo "Otros".
- El envío de notificaciones (correo u otro medio) derivadas de la cancelación de RF-22: se documentará en un requerimiento independiente, fuera de este documento.
- La remoción técnica del código y las vistas del flujo PMO ya existente (Solicitud de Revisión → Revisado → En Especificación → Solicitud de Autorización) para la Solicitud de Servicio de Gestión de Proyectos, declarado obsoleto por RF-23 a RF-34: este documento solo exige que deje de utilizarse, dejando su remoción a criterio del equipo de desarrollo.
- La creación formal del permiso especial de Avance de Ejecución (RF-32/RF-33) y del permiso especial de Autorizador de Proyectos ya existente (RF-31) a nivel de configuración de seguridad, lo cual queda a cargo del equipo de desarrollo.
- Implementación técnica de la persistencia (nombres de columnas, migraciones de base de datos, o si el nuevo Estatus de RF-23 se agrega como valor de enumerador o mediante otro mecanismo).
- Diseño visual/maquetas gráficas de la vista Monitor CAU ni de las demás vistas de este documento.
- Seguridad y permisos por rol a nivel granular, más allá del permiso especial de CAU ya existente en el sistema.
- La transmisión de un ícono a la notificación push en sí (al dispositivo móvil) de RF-40 a RF-46: el mecanismo de push ya existente (`Reyma.Xaf.PushNotifications`) no recibe hoy un parámetro de ícono; extenderlo para aceptarlo y transmitirlo queda fuera de alcance, como mejora futura de dicho paquete.
- La notificación (RF-40 a RF-46) a cualquier destinatario distinto del Personal que reporta la petición (`PersonalReporta`): no se notifica a analistas CAU, autorizadores, responsables de departamento ni a ningún otro rol.
- El diseño de una bandeja/lista visual de notificaciones dentro del sistema (RF-43): este documento cubre únicamente el registro persistido y su marcado de lectura; su presentación visual queda a criterio del equipo de desarrollo.
- Un mecanismo de reintento automático ante fallas de envío de RF-40 a RF-46: una falla queda registrada en bitácora (RF-42), pero su reintento (manual o automático) no se documenta en este RF.

**Dependencias con otros documentos:**
- "RF-US-Estados.md" RF-01 (Registro del estado "Investigación CAU" en ambos catálogos): alta de datos específica de "Investigación CAU" sobre los catálogos de Grupos de Estados (RF-01) y de Estados (RF-02) de este documento.
- Requerimiento independiente, aún no documentado, para la administración del catálogo de Motivos de Cancelación consumido por RF-22.
- Requerimiento independiente, aún no documentado, para el envío de notificaciones del Motivo de Cancelación capturado en RF-22: RF-40 a RF-46 cubren la notificación genérica de la transición a "Cancelado" (folio y Estatus), no el contenido del motivo capturado.

---

## 3. Índice de requerimientos

| RF | Título | Aplica a | Sistema |
|----|--------|----------|---------|
| [RF-01](#rf-01--administración-de-grupos-de-estados) | Administración de Grupos de Estados | Transversal | Bsuite |
| [RF-02](#rf-02--administración-de-estados) | Administración de Estados | Transversal | Bsuite |
| [RF-03](#rf-03--marca-de-validación-y-tiempo-de-expiración-en-el-catálogo-de-servicios-de-tickets) | Marca de validación y tiempo de expiración en el catálogo de Servicios de Tickets | Ticket | Bsuite |
| [RF-04](#rf-04--fecha-inicio-y-fecha-fin-en-bitácoras-de-estatus-y-en-el-historial-de-asignaciones-del-ticket) | Fecha Inicio y Fecha Fin en bitácoras de estatus y en el historial de asignaciones del Ticket | ServicioCliente / Ticket / Solicitud de Servicio | Bsuite |
| [RF-05](#rf-05--transición-de-la-petición-del-cliente-a-investigación-cau-desde-monitor-cau) | Transición de la petición del cliente a "Investigación CAU" desde Monitor CAU | ServicioCliente / Monitor CAU | Bsuite |
| [RF-06](#rf-06--bitácora-de-estatus-de-la-petición-del-cliente-serviciocliente) | Bitácora de estatus de la petición del cliente (ServicioCliente) | ServicioCliente | Bsuite |
| [RF-07](#rf-07--rediseño-de-tarjetas-del-monitor-cau) | Rediseño de tarjetas del Monitor CAU | Monitor CAU | Bsuite |
| [RF-08](#rf-08--adecuación-del-wizard-de-registro-de-ticket-o-solicitud-de-servicio) | Adecuación del wizard de registro de Ticket o Solicitud de Servicio | ServicioCliente / Monitor CAU | Bsuite |
| [RF-09](#rf-09--registro-automático-de-autorización-digital-al-generar-ticket-o-solicitud-de-servicio) | Registro automático de autorización digital al generar Ticket o Solicitud de Servicio | ServicioCliente / Ticket / Solicitud de Servicio | Bsuite  |
| [RF-10](#rf-10--registro-de-asignación-del-ticket-a-partir-del-wizard-y-de-la-investigación-cau) | Registro de asignación del Ticket a partir del wizard y de la investigación CAU | Ticket | Bsuite |
| [RF-11](#rf-11--alta-del-grupo-de-estados-y-del-estado-ing-en-traslado) | Alta del Grupo de Estados y del Estado "Ing. en Traslado" | Ticket / ServicioCliente | Bsuite |
| [RF-12](#rf-12--transición-del-ticket-a-ing-en-traslado-y-su-reverso-a-en-proceso) | Transición del Ticket a "Ing. en Traslado" y su reverso a "En Proceso" | Ticket / ServicioCliente | Ambos |
| [RF-13](#rf-13--alta-del-grupo-de-estados-y-del-estado-espera-información) | Alta del Grupo de Estados y del Estado "Espera información" | Ticket / ServicioCliente | Bsuite |
| [RF-14](#rf-14--transición-del-ticket-a-espera-información-y-su-reverso-a-en-proceso) | Transición del Ticket a "Espera información" y su reverso a "En Proceso" | Ticket / ServicioCliente | Ambos |
| [RF-15](#rf-15--alta-del-grupo-de-estados-y-del-estado-en-validación) | Alta del Grupo de Estados y del Estado "En Validación" | Ticket / ServicioCliente | Bsuite |
| [RF-16](#rf-16--transición-del-ticket-a-en-validación-al-cerrarse-un-servicio-que-la-requiere) | Transición del Ticket a "En Validación" al cerrarse un servicio que la requiere | Ticket / ServicioCliente | Ambos |
| [RF-17](#rf-17--job-para-finalizar-tickets-con-plazo-de-validación-vencido) | Job para finalizar Tickets con plazo de validación vencido | Ticket / ServicioCliente | Bsuite |
| [RF-18](#rf-18--alta-del-grupo-de-estados-y-del-estado-autorización-financiera) | Alta del Grupo de Estados y del Estado "Autorización Financiera" | Ticket / ServicioCliente | Bsuite |
| [RF-19](#rf-19--autorización-financiera-del-ticket-a-partir-de-compras-registradas-en-sus-diagnósticos) | Autorización Financiera del Ticket a partir de compras registradas en sus Diagnósticos | Ticket / ServicioCliente | Bsuite |
| [RF-20](#rf-20--job-de-rechazo-automático-de-tickets-con-autorización-financiera-vencida) | Job de rechazo automático de Tickets con Autorización Financiera vencida | Ticket / ServicioCliente | Bsuite |
| [RF-21](#rf-21--job-de-rechazo-automático-de-solicitudes-de-servicio-con-autorización-digital-vencida) | Job de rechazo automático de Solicitudes de Servicio con Autorización Digital vencida | ServicioCliente / Solicitud de Servicio | Bsuite |
| [RF-22](#rf-22--cancelación-de-la-petición-del-cliente-desde-monitor-cau) | Cancelación de la petición del cliente desde Monitor CAU | ServicioCliente / Monitor CAU | Bsuite |
| [RF-23](#rf-23--alta-de-los-estatus-solicitar-análisis-técnico-y-entregado) | Alta de los Estatus "Solicitar Análisis Técnico" y "Entregado" | Solicitud de Servicio (Proyectos) | Bsuite |
| [RF-24](#rf-24--registro-directo-de-solicitud-de-servicio-como-proyecto-interno-con-generación-automática-del-servicio-cliente) | Registro directo de Solicitud de Servicio como Proyecto Interno con generación automática del Servicio Cliente | ServicioCliente / Solicitud de Servicio (Proyectos) | Bsuite |
| [RF-25](#rf-25--sincronización-transversal-de-estatus-y-bitácoras-entre-la-solicitud-de-servicio-proyecto-interno-y-su-servicio-cliente) | Sincronización transversal de Estatus y bitácoras entre la Solicitud de Servicio (Proyecto Interno) y su Servicio Cliente | ServicioCliente / Solicitud de Servicio (Proyectos) | Bsuite |
| [RF-26](#rf-26--generación-automática-de-la-solicitud-de-servicio-desde-el-servicio-cliente-y-sincronización-durante-registrado-e-investigación-cau) | Generación automática de la Solicitud de Servicio desde el Servicio Cliente y sincronización durante Registrado e Investigación CAU | ServicioCliente / Solicitud de Servicio (Proyectos) | Bsuite |
| [RF-27](#rf-27--registro-automático-de-autorización-digital-para-la-solicitud-de-servicio-generada-desde-servicio-cliente) | Registro automático de autorización digital para la Solicitud de Servicio generada desde Servicio Cliente | ServicioCliente / Solicitud de Servicio (Proyectos) | Bsuite |
| [RF-28](#rf-28--acción-solicitar-análisis-técnico) | Acción "Solicitar Análisis Técnico" | Solicitud de Servicio (Proyectos) | Bsuite |
| [RF-29](#rf-29--acción-iniciar-análisis-técnico) | Acción "Iniciar Análisis Técnico" | Solicitud de Servicio (Proyectos) | Bsuite |
| [RF-30](#rf-30--acción-solicitar-autorización-desde-análisis-técnico) | Acción "Solicitar Autorización" desde Análisis Técnico | Solicitud de Servicio (Proyectos) | Bsuite |
| [RF-31](#rf-31--autorización-interna-inn-sobre-la-solicitud-de-servicio) | Autorización Interna INN sobre la Solicitud de Servicio | Solicitud de Servicio (Proyectos) | Bsuite |
| [RF-32](#rf-32--acción-pasar-a-en-espera) | Acción "Pasar a En Espera" | Solicitud de Servicio (Proyectos) | Bsuite |
| [RF-33](#rf-33--acción-pasar-a-en-proceso) | Acción "Pasar a En Proceso" | Solicitud de Servicio (Proyectos) | Bsuite |
| [RF-34](#rf-34--aplicabilidad-de-cierre-stop-estratégico-y-cancelación-ya-existentes) | Aplicabilidad de cierre, Stop Estratégico y cancelación ya existentes | ServicioCliente / Solicitud de Servicio (Proyectos) | Bsuite |
| [RF-35](#rf-35--sincronización-del-estatus-de-la-solicitud-de-servicio-de-equipo-de-cómputo-con-el-servicio-cliente-durante-registrado-e-investigación-cau) | Sincronización del Estatus de la Solicitud de Servicio de Equipo de Cómputo con el Servicio Cliente durante Registrado e Investigación CAU | ServicioCliente / Solicitud de Servicio (Equipo Cómputo) | Bsuite |
| [RF-36](#rf-36--sincronización-de-la-solicitud-de-servicio-de-equipo-de-cómputo-con-la-autorización-digital-del-detalle-requiere-autorización--en-autorización--autorización-rechazada) | Sincronización de la Solicitud de Servicio de Equipo de Cómputo con la autorización digital del detalle (Requiere Autorización / En Autorización / Autorización Rechazada) | ServicioCliente / Solicitud de Servicio (Equipo Cómputo) | Bsuite |
| [RF-37](#rf-37--acción-iniciar-análisis-técnico-sobre-la-solicitud-de-servicio-de-equipo-de-cómputo) | Acción "Iniciar Análisis Técnico" sobre la Solicitud de Servicio de Equipo de Cómputo | Solicitud de Servicio (Equipo Cómputo) | Bsuite |
| [RF-38](#rf-38--transición-automática-a-en-proceso-al-iniciar-la-atención-operativa-del-detalle) | Transición automática a "En Proceso" al iniciar la atención operativa del detalle | Solicitud de Servicio (Equipo Cómputo) | Bsuite |
| [RF-39](#rf-39--transición-a-entregado-al-completarse-la-totalidad-de-los-equipos-de-cómputo-de-la-solicitud) | Transición a "Entregado" al completarse la totalidad de los Equipos de Cómputo de la Solicitud | Solicitud de Servicio (Equipo Cómputo) | Bsuite |
| [RF-40](#rf-40--catálogo-de-notificación-de-estatus) | Catálogo de Notificación de Estatus | Transversal | Bsuite |
| [RF-41](#rf-41--alta-de-plantillas-de-correo-para-los-once-estatus) | Alta de plantillas de correo para los once Estatus | ServicioCliente | Bsuite |
| [RF-42](#rf-42--bitácora-de-envío-serviciocliente-notificación) | Bitácora de envío (ServicioCliente Notificación) | ServicioCliente | Ambos |
| [RF-43](#rf-43--notificación-dentro-del-sistema-al-solicitante) | Notificación dentro del sistema al solicitante | ServicioCliente | Bsuite |
| [RF-44](#rf-44--envío-de-correo-electrónico-al-solicitante) | Envío de correo electrónico al solicitante | ServicioCliente | Ambos |
| [RF-45](#rf-45--envío-de-notificación-push-al-solicitante) | Envío de notificación push al solicitante | ServicioCliente | Ambos |
| [RF-46](#rf-46--disparo-automático-y-transversal-de-los-tres-canales) | Disparo automático y transversal de los tres canales | ServicioCliente | Ambos |
| [RF-47](#rf-47--catálogo-de-servicios-in-como-origen-del-servicio-elegido-en-el-servicio-cliente) | Catálogo de Servicios I&N como origen del Servicio elegido en el Servicio Cliente | ServicioCliente | Bsuite |

---

# RF-01 — Administración de Grupos de Estados

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Alta         |
| Estado         | Definición   |
| Dependencias   | Ninguna      |

## Objetivo

Permitir la administración centralizada del catálogo de Grupos de Estados, que agrupan por significado de negocio a los estados administrados por los distintos procesos del sistema.

## Descripción

El sistema deberá proporcionar un módulo para administrar el catálogo de Grupos de Estados, permitiendo registrar, consultar, editar, cancelar y reactivar los grupos.

Un Grupo de Estados representa un hecho de negocio (por ejemplo, "Registrado", "Cancelado", "En Proceso") del cual se derivan uno o varios estados específicos de los distintos catálogos de estados del sistema. Esto permite que procesos diversos reutilicen el mismo grupo sin duplicar el significado de un mismo estatus.

---

## US-1.1 — Registro de Grupos de Estados

Como administrador del sistema, quiero registrar nuevos Grupos de Estados capturando Clave, Nombre y Descripción, para dar de alta el catálogo con el que se homologarán los estados de los distintos procesos.

### Reglas de negocio

**RN-1.1** La Clave será obligatoria y no podrá duplicarse contra ningún otro grupo del catálogo (incluyendo grupos cancelados).

**RN-1.2** El Nombre será obligatorio y no podrá duplicarse contra ningún otro grupo del catálogo, sin distinguir entre mayúsculas y minúsculas ni espacios al inicio/final (por ejemplo, "En Proceso", "EN PROCESO" y " en proceso " se consideran el mismo nombre).

**RN-1.3** La Descripción será obligatoria.

**RN-1.4** Todo grupo se crea con Estado del Registro = Activo.

**RN-1.5** Todo alta, edición, cancelación o reactivación realizada en el catálogo deberá registrarse en la bitácora de auditoría.

### Criterios de Aceptación

**CA-1.1.1 — Registro exitoso**
Dado que el administrador captura una Clave y un Nombre que no existen en el catálogo, junto con la Descripción
Cuando seleccione Registrar
Entonces el sistema creará el nuevo grupo con Estado del Registro = Activo y lo dejará disponible para su consulta.

**CA-1.1.2 — Clave duplicada**
Dado que existe un grupo (activo o cancelado) con la misma Clave
Cuando el administrador intente registrar un nuevo grupo con esa Clave
Entonces el sistema impedirá el registro e informará que la Clave ya existe.

**CA-1.1.3 — Nombre duplicado**
Dado que existe un grupo (activo o cancelado) con el mismo Nombre, sin distinguir mayúsculas/minúsculas ni espacios
Cuando el administrador intente registrar un nuevo grupo con ese Nombre
Entonces el sistema impedirá el registro e informará que el Nombre ya existe.

**CA-1.1.4 — Campos obligatorios**
Dado que el administrador no captura la Clave, el Nombre o la Descripción
Cuando intente registrar el grupo
Entonces el sistema impedirá el registro e indicará los campos obligatorios faltantes.

---

## US-1.2 — Edición de Grupos de Estados

Como administrador del sistema, quiero editar la información de un Grupo de Estados existente, para corregir o actualizar su Nombre o Descripción sin perder su identificador ni su historial.

### Reglas de negocio

**RN-1.6** La Clave no podrá modificarse una vez creado el grupo.

**RN-1.7** El Nombre podrá editarse siempre que el nuevo valor no coincida (sin distinguir mayúsculas/minúsculas ni espacios) con el de otro grupo del catálogo.

**RN-1.8** Un grupo con Estado del Registro = Cancelado no podrá editarse; primero deberá reactivarse.

**RN-1.9** La Descripción no podrá quedar vacía al editarla, dado que es obligatoria.

### Criterios de Aceptación

**CA-1.2.1 — Edición exitosa**
Dado un grupo activo existente
Cuando el administrador modifique su Nombre y/o Descripción con datos válidos
Entonces el sistema actualizará el registro conservando su Clave.

**CA-1.2.2 — Nombre duplicado al editar**
Dado un grupo activo existente
Cuando el administrador intente editar su Nombre a uno ya utilizado por otro grupo
Entonces el sistema impedirá la actualización e informará que el Nombre ya existe.

**CA-1.2.3 — Edición de grupo cancelado**
Dado un grupo con Estado del Registro = Cancelado
Cuando el administrador intente editarlo
Entonces el sistema impedirá la edición e indicará que el grupo debe reactivarse primero.

---

## US-1.3 — Cancelación de Grupos de Estados

Como administrador del sistema, quiero cancelar un Grupo de Estados que ya no debe utilizarse, para evitar que se asigne a nuevos estados sin eliminar la información histórica.

### Reglas de negocio

**RN-1.10** La cancelación es lógica: el sistema no permitirá eliminar físicamente un grupo, únicamente cambiar su Estado del Registro a Cancelado.

**RN-1.11** La cancelación de un grupo no modifica ni elimina los registros o estados que ya lo tengan asignado.

**RN-1.12** Un grupo cancelado no podrá asignarse a nuevos estados de ningún catálogo que lo consuma.

### Criterios de Aceptación

**CA-1.3.1 — Cancelación exitosa**
Dado un grupo con Estado del Registro = Activo
Cuando el administrador seleccione Cancelar
Entonces el sistema cambiará su Estado del Registro a Cancelado, conservando la información histórica.

**CA-1.3.2 — Cancelación de grupo ya cancelado**
Dado un grupo con Estado del Registro = Cancelado
Cuando el administrador intente cancelarlo nuevamente
Entonces el sistema no permitirá la operación e indicará que el grupo ya se encuentra cancelado.

---

## US-1.4 — Reactivación de Grupos de Estados

Como administrador del sistema, quiero reactivar un Grupo de Estados previamente cancelado, para volver a utilizarlo cuando el hecho de negocio que representa vuelva a ser vigente.

### Reglas de negocio

**RN-1.13** Un grupo solo podrá reactivarse si su Estado del Registro actual es Cancelado.

**RN-1.14** Un grupo podrá reactivarse únicamente si no existe otro grupo Activo con el mismo Nombre (sin distinguir mayúsculas/minúsculas ni espacios).

### Criterios de Aceptación

**CA-1.4.1 — Reactivación exitosa**
Dado un grupo con Estado del Registro = Cancelado y sin que exista otro grupo activo con el mismo Nombre
Cuando el administrador seleccione Reactivar
Entonces el sistema cambiará su Estado del Registro a Activo.

**CA-1.4.2 — Reactivación bloqueada por nombre duplicado**
Dado un grupo con Estado del Registro = Cancelado cuyo Nombre coincide con el de un grupo actualmente Activo
Cuando el administrador seleccione Reactivar
Entonces el sistema impedirá la reactivación e informará que ya existe un grupo activo con ese Nombre.

**CA-1.4.3 — Reactivación de grupo activo**
Dado un grupo con Estado del Registro = Activo
Cuando el administrador intente reactivarlo
Entonces el sistema no permitirá la operación e indicará que el grupo ya se encuentra activo.

---

**Regla transversal:**
El catálogo de Grupos de Estados es prerrequisito de cualquier catálogo de estados que lo consuma: todo estado dado de alta en dichos catálogos debe asociarse a un Grupo de Estados Activo, evitando que el mismo hecho de negocio se represente con nombres distintos entre procesos. La Clave y el Nombre son únicos en todo el catálogo, considerando tanto los grupos Activos como los Cancelados.

---

# RF-02 — Administración de Estados

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Alta         |
| Estado         | Definición   |
| Dependencias   | RF-01        |

## Objetivo

Permitir la administración centralizada del catálogo de Estados utilizado por los distintos procesos del sistema, garantizando que cada Estado quede homologado dentro de un Grupo de Estados.

## Descripción

El sistema deberá proporcionar un módulo para administrar el catálogo de Estados, permitiendo registrar, consultar, editar, cancelar y reactivar los estados. Todo Estado debe asociarse a un Grupo de Estados (RF-01) Activo, para que distintos procesos reutilicen el mismo significado de negocio sin duplicar estatus equivalentes. Adicionalmente, cada Estado debe capturar un Mensaje corto (texto breve requerido, utilizado para representar el estatus en la trayectoria/timeline de los procesos que lo consumen) y un indicador booleano "Afecta Métricas", que señala si el tiempo/permanencia de un proceso en dicho Estado debe contemplarse en el cálculo de métricas de negocio (por ejemplo, tiempos de atención, cumplimiento de SLA o indicadores de avance) de los procesos que lo consumen. El consumo específico de "Afecta Métricas" por parte de cada proceso (Ticket, ServicioCliente, Solicitud de Servicio) queda fuera de alcance de este RF, que únicamente cubre su alta de datos en el catálogo.

---

## US-2.1 — Registro de Estados

Como administrador del sistema, quiero registrar nuevos Estados asociados a un Grupo de Estados, para dar de alta el catálogo de estatus que utilizarán los distintos procesos del sistema.

### Reglas de negocio

**RN-2.1** La Clave será obligatoria y no podrá duplicarse contra ningún otro estado del catálogo (incluyendo estados cancelados).

**RN-2.2** El Nombre será obligatorio y no podrá duplicarse contra ningún otro estado del catálogo, sin importar el Grupo de Estados al que pertenezca, sin distinguir mayúsculas/minúsculas ni espacios al inicio/final.

**RN-2.3** El Grupo de Estados será obligatorio y deberá corresponder a un grupo con Estado del Registro = Activo (RF-01).

**RN-2.4** La Descripción será obligatoria.

**RN-2.5** Todo estado se crea con Estado del Registro = Activo.

**RN-2.6** Todo alta, edición, cancelación o reactivación realizada en el catálogo de Estados deberá registrarse en la bitácora de auditoría.

**RN-2.7** El Mensaje corto será obligatorio.

**RN-2.20** El campo booleano "Afecta Métricas" será obligatorio y su valor por defecto al crear un nuevo estado es Verdadero (Sí afecta métricas).

### Criterios de Aceptación

**CA-2.1.1 — Registro exitoso**
Dado que el administrador captura una Clave y un Nombre que no existen en el catálogo, junto con la Descripción, el Mensaje corto y el valor de "Afecta Métricas", asociados a un Grupo de Estados Activo
Cuando seleccione Registrar
Entonces el sistema creará el nuevo estado con Estado del Registro = Activo y lo dejará disponible para su consulta.

**CA-2.1.6 — Valor por defecto de Afecta Métricas**
Dado que el administrador registra un nuevo estado sin modificar el valor propuesto de "Afecta Métricas"
Cuando seleccione Registrar
Entonces el estado queda creado con "Afecta Métricas" = Verdadero.

**CA-2.1.2 — Clave duplicada**
Dado que existe un estado (activo o cancelado) con la misma Clave
Cuando el administrador intente registrar un nuevo estado con esa Clave
Entonces el sistema impedirá el registro e informará que la Clave ya existe.

**CA-2.1.3 — Nombre duplicado**
Dado que existe un estado (activo o cancelado) con el mismo Nombre, sin distinguir mayúsculas/minúsculas ni espacios, sin importar su Grupo de Estados
Cuando el administrador intente registrar un nuevo estado con ese Nombre
Entonces el sistema impedirá el registro e informará que el Nombre ya existe.

**CA-2.1.4 — Grupo de Estados inválido**
Dado que el administrador selecciona un Grupo de Estados con Estado del Registro = Cancelado, o no selecciona ninguno
Cuando intente registrar el estado
Entonces el sistema impedirá el registro e indicará que debe seleccionar un Grupo de Estados Activo.

**CA-2.1.5 — Campos obligatorios**
Dado que el administrador no captura la Clave, el Nombre, la Descripción o el Mensaje corto
Cuando intente registrar el estado
Entonces el sistema impedirá el registro e indicará los campos obligatorios faltantes.

---

## US-2.2 — Edición de Estados

Como administrador del sistema, quiero editar la información de un Estado existente, para corregir o actualizar su Nombre, Descripción, Mensaje corto o Grupo de Estados sin perder su identificador ni su historial.

### Reglas de negocio

**RN-2.8** La Clave no podrá modificarse una vez creado el estado.

**RN-2.9** El Nombre podrá editarse siempre que el nuevo valor no coincida (sin distinguir mayúsculas/minúsculas ni espacios) con el de otro estado del catálogo.

**RN-2.10** El Grupo de Estados podrá reasignarse siempre que el nuevo grupo tenga Estado del Registro = Activo.

**RN-2.11** Un estado con Estado del Registro = Cancelado no podrá editarse; primero deberá reactivarse.

**RN-2.12** El Mensaje corto no podrá quedar vacío al editarlo, dado que es obligatorio.

**RN-2.13** La Descripción no podrá quedar vacía al editarla, dado que es obligatoria.

**RN-2.21** El campo "Afecta Métricas" podrá editarse en cualquier momento sobre un estado Activo; el cambio no se aplica retroactivamente a los periodos ya transcurridos en dicho estado antes de la edición, únicamente a los cálculos de métricas que se ejecuten después del cambio.

### Criterios de Aceptación

**CA-2.2.1 — Edición exitosa**
Dado un estado activo existente
Cuando el administrador modifique su Nombre, Descripción, Mensaje corto, "Afecta Métricas" y/o Grupo de Estados con datos válidos
Entonces el sistema actualizará el registro conservando su Clave.

**CA-2.2.5 — Edición de Afecta Métricas sin efecto retroactivo**
Dado un estado activo con periodos ya transcurridos y registrados en bitácoras de otros procesos
Cuando el administrador modifica su valor de "Afecta Métricas"
Entonces el nuevo valor aplica únicamente a los cálculos de métricas ejecutados después del cambio, sin recalcular los periodos ya transcurridos.

**CA-2.2.2 — Nombre duplicado al editar**
Dado un estado activo existente
Cuando el administrador intente editar su Nombre a uno ya utilizado por otro estado
Entonces el sistema impedirá la actualización e informará que el Nombre ya existe.

**CA-2.2.3 — Reasignación a grupo cancelado**
Dado un estado activo existente
Cuando el administrador intente reasignarlo a un Grupo de Estados Cancelado
Entonces el sistema impedirá la actualización e indicará que el grupo debe estar Activo.

**CA-2.2.4 — Edición de estado cancelado**
Dado un estado con Estado del Registro = Cancelado
Cuando el administrador intente editarlo
Entonces el sistema impedirá la edición e indicará que el estado debe reactivarse primero.

---

## US-2.3 — Cancelación de Estados

Como administrador del sistema, quiero cancelar un Estado que ya no debe utilizarse, para evitar que se asigne a nuevos registros sin eliminar la información histórica.

### Reglas de negocio

**RN-2.14** La cancelación es lógica: el sistema no permitirá eliminar físicamente un estado, únicamente cambiar su Estado del Registro a Cancelado.

**RN-2.15** La cancelación de un estado no modifica ni elimina los registros que ya lo tengan asignado.

**RN-2.16** Un estado cancelado no podrá asignarse a nuevos registros de ningún proceso.

### Criterios de Aceptación

**CA-2.3.1 — Cancelación exitosa**
Dado un estado con Estado del Registro = Activo
Cuando el administrador seleccione Cancelar
Entonces el sistema cambiará su Estado del Registro a Cancelado, conservando la información histórica.

**CA-2.3.2 — Cancelación de estado ya cancelado**
Dado un estado con Estado del Registro = Cancelado
Cuando el administrador intente cancelarlo nuevamente
Entonces el sistema no permitirá la operación e indicará que el estado ya se encuentra cancelado.

---

## US-2.4 — Reactivación de Estados

Como administrador del sistema, quiero reactivar un Estado previamente cancelado, para volver a utilizarlo cuando el estatus que representa vuelva a ser vigente.

### Reglas de negocio

**RN-2.17** Un estado solo podrá reactivarse si su Estado del Registro actual es Cancelado.

**RN-2.18** Un estado podrá reactivarse únicamente si no existe otro estado Activo con el mismo Nombre (sin distinguir mayúsculas/minúsculas ni espacios).

**RN-2.19** Un estado podrá reactivarse únicamente si su Grupo de Estados asociado tiene Estado del Registro = Activo.

### Criterios de Aceptación

**CA-2.4.1 — Reactivación exitosa**
Dado un estado con Estado del Registro = Cancelado, sin que exista otro estado activo con el mismo Nombre y cuyo Grupo de Estados esté Activo
Cuando el administrador seleccione Reactivar
Entonces el sistema cambiará su Estado del Registro a Activo.

**CA-2.4.2 — Reactivación bloqueada por nombre duplicado**
Dado un estado con Estado del Registro = Cancelado cuyo Nombre coincide con el de un estado actualmente Activo
Cuando el administrador seleccione Reactivar
Entonces el sistema impedirá la reactivación e informará que ya existe un estado activo con ese Nombre.

**CA-2.4.3 — Reactivación bloqueada por grupo cancelado**
Dado un estado con Estado del Registro = Cancelado cuyo Grupo de Estados asociado se encuentra Cancelado
Cuando el administrador seleccione Reactivar
Entonces el sistema impedirá la reactivación e indicará que el Grupo de Estados debe estar Activo.

**CA-2.4.4 — Reactivación de estado activo**
Dado un estado con Estado del Registro = Activo
Cuando el administrador intente reactivarlo
Entonces el sistema no permitirá la operación e indicará que el estado ya se encuentra activo.

---

**Regla transversal:**
Todo Estado debe pertenecer a un Grupo de Estados Activo (RF-01). La Clave y el Nombre del Estado son únicos en todo el catálogo, considerando tanto los estados Activos como los Cancelados, independientemente del Grupo de Estados al que pertenezcan. El campo "Afecta Métricas" (RN-2.20/RN-2.21) es un dato adicional del catálogo, disponible para que los procesos que lo consuman (fuera de alcance de este RF) decidan si el tiempo de permanencia en dicho Estado se contempla en sus propios cálculos de métricas.

---

# RF-03 — Marca de validación y tiempo de expiración en el catálogo de Servicios de Tickets

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Media        |
| Estado         | Definición   |
| Dependencias   | Ninguna adicional a este documento |

## Objetivo

Incorporar al catálogo de Servicios de Tickets (**TipoServicioComputo**) una marca que indique si el tipo de servicio requiere una validación, junto con el tiempo de expiración de dicha validación en horas, como datos base para procesos futuros que consuman esta información.

## Descripción

Hoy el catálogo de Servicios de Tickets (TipoServicioComputo) no cuenta con ningún campo que indique si el tipo de servicio requiere una validación adicional, ni con un tiempo asociado a dicha validación.

Este RF cubre **exclusivamente el alta de datos** de dos campos nuevos en este catálogo: una marca booleana que indica si el servicio requiere validación, y el tiempo de expiración de dicha validación, expresado en horas.

---

## US-3.1 — Captura de la marca de validación y su tiempo de expiración

Como administrador del catálogo de Servicios de Tickets, quiero marcar si un tipo de servicio requiere validación y capturar su tiempo de expiración en horas, para contar con esta información base en el catálogo.

### Reglas de negocio

**RN-3.1** El catálogo de Servicios de Tickets (TipoServicioComputo) incorpora un campo booleano "Requiere Validación" que indica si el tipo de servicio necesita una validación adicional. Su valor por defecto al crear un nuevo tipo de servicio es No.

**RN-3.2** El catálogo incorpora un campo numérico "Tiempo de Expiración de Validación (Horas)" que determina cuántas horas de vigencia tiene dicha validación.

**RN-3.3** El campo "Tiempo de Expiración de Validación (Horas)" será obligatorio y deberá ser mayor a cero únicamente cuando "Requiere Validación" esté marcado como Sí.

**RN-3.4** Cuando "Requiere Validación" esté marcado como No, el campo "Tiempo de Expiración de Validación (Horas)" no será exigido; si el tipo de servicio ya tenía un valor capturado y "Requiere Validación" se cambia a No, dicho valor se conserva sin exigirse ni validarse.

**RN-3.5** Toda alta o edición de "Requiere Validación" o de "Tiempo de Expiración de Validación (Horas)" debe registrarse en la bitácora de auditoría del catálogo, conforme al mecanismo ya utilizado por los demás campos de TipoServicioComputo.

### Criterios de Aceptación

**CA-3.1.1 — Alta con validación requerida**
Dado que el administrador marca "Requiere Validación" = Sí y captura un "Tiempo de Expiración de Validación (Horas)" mayor a cero
Cuando registra o edita el tipo de servicio
Entonces el sistema guarda ambos valores en el catálogo.

**CA-3.1.2 — Tiempo obligatorio cuando se requiere validación**
Dado que "Requiere Validación" = Sí
Cuando el administrador intenta guardar el tipo de servicio sin capturar el "Tiempo de Expiración de Validación (Horas)", o con un valor menor o igual a cero
Entonces el sistema impide el registro e indica que el campo es obligatorio y debe ser mayor a cero.

**CA-3.1.3 — Sin validación no exige tiempo**
Dado que "Requiere Validación" = No
Cuando el administrador guarda el tipo de servicio sin capturar el "Tiempo de Expiración de Validación (Horas)"
Entonces el sistema permite el registro sin exigir dicho campo.

**CA-3.1.4 — Registro en bitácora**
Dado un tipo de servicio existente
Cuando se modifica el valor de "Requiere Validación" o de "Tiempo de Expiración de Validación (Horas)"
Entonces queda un registro en la bitácora de auditoría del catálogo con el valor anterior del campo modificado.

---

**Regla transversal:**
Este RF cubre únicamente el alta de datos de "Requiere Validación" y "Tiempo de Expiración de Validación (Horas)" en el catálogo de Servicios de Tickets (TipoServicioComputo); no define su consumo por parte del Ticket, del wizard de Monitor CAU (RF-08), ni de ningún otro proceso. Dicho consumo se documenta en RF-16 (transición del Ticket a "En Validación" al cerrarse) y en RF-17 (Job que finaliza automáticamente los Tickets con plazo de validación vencido).

---

# RF-04 — Fecha Inicio y Fecha Fin en bitácoras de estatus y en el historial de asignaciones del Ticket

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Media        |
| Estado         | Definición   |
| Dependencias   | RF-06, RF-10 de este documento |

## Objetivo

Incorporar un campo Fecha Fin a la bitácora de estatus de la petición del cliente (ServicioCliente), a la bitácora de estatus del Ticket, a la bitácora de estatus de la Solicitud de Servicio, y al historial de asignaciones del Ticket, de modo que cada registro refleje el periodo durante el cual ese estatus o esa asignación estuvo vigente, y se pueda calcular su duración sin depender de inferirla comparando manualmente contra el registro siguiente.

## Descripción

Hoy, cada registro de las bitácoras de estatus (ServicioCliente, Ticket, Solicitud de Servicio) y del historial de asignaciones del Ticket captura únicamente la fecha en que dicho estatus o asignación inició (el campo Fecha de la bitácora, o Fecha Última Asignación del historial), sin un campo que indique cuándo terminó. La duración de cada estatus o asignación solo puede inferirse, hoy, comparando su fecha contra la fecha del registro inmediato siguiente, lo cual no es explícito ni queda almacenado.

Este RF agrega un campo Fecha Fin a cada uno de esos cuatro registros. El campo de fecha ya existente en cada uno (Fecha de la bitácora de estatus, o Fecha Última Asignación del historial de asignaciones) se conserva sin cambios y se interpreta, en adelante, como la Fecha Inicio del periodo que dicho registro representa. Un registro con Fecha Fin nula indica que su estatus o asignación se encuentra vigente; al generarse el siguiente registro de esa misma bitácora o historial, el registro anterior vigente se cierra estableciendo su Fecha Fin igual a la Fecha Inicio del nuevo registro.

Este cambio se aplica **únicamente hacia adelante**: no se ejecutará ningún proceso de recálculo o backfill que revise pares de registros ya sucedidos entre sí antes de la entrada en vigor de este RF para completarles la Fecha Fin. El único cierre que puede alcanzar a un registro creado antes de la entrada en vigor es el que ocurre de forma natural cuando, después de la entrada en vigor, se genera el siguiente registro de esa misma bitácora o historial; si esa entidad ya no vuelve a transicionar (por ejemplo, un Ticket ya cerrado o cancelado), su último registro previo a este RF conserva la Fecha Fin nula de manera permanente.

---

## US-4.1 — Fecha Inicio y Fecha Fin en las bitácoras de estatus

Como analista de negocio, quiero que cada registro de la bitácora de estatus de la petición del cliente, del Ticket y de la Solicitud de Servicio cuente con Fecha Inicio y Fecha Fin, para poder calcular cuánto tiempo permaneció cada entidad en cada estatus de su ciclo de vida.

### Reglas de negocio

**RN-4.1** Se agrega el campo Fecha Fin a la bitácora de estatus de ServicioCliente, de Ticket y de Solicitud de Servicio; el campo Fecha ya existente en cada una se conserva y pasa a interpretarse como la Fecha Inicio del estatus registrado.

**RN-4.2** Todo nuevo registro de bitácora de estatus, al crearse (conforme a la regla transversal de RF-06 para ServicioCliente, y al mecanismo equivalente ya existente para Ticket y Solicitud de Servicio), queda con Fecha Fin nula, indicando que el estatus se encuentra vigente.

**RN-4.3** Al crearse un nuevo registro en la bitácora de estatus de una entidad (ServicioCliente, Ticket o Solicitud de Servicio), el registro inmediatamente anterior de esa misma entidad que se encuentre vigente (Fecha Fin nula) deberá actualizarse con Fecha Fin igual a la Fecha Inicio del nuevo registro.

**RN-4.4** Esta regla aplica únicamente hacia adelante: no se ejecutará ningún proceso de recálculo o backfill de Fecha Fin sobre registros de bitácora ya sucedidos entre sí antes de la entrada en vigor de este RF.

**RN-4.5** El registro vigente de una bitácora de estatus al momento de entrar en vigor este RF (si existe) se cerrará de forma natural con Fecha Fin cuando se genere el siguiente registro de esa bitácora después de la entrada en vigor; si dicha entidad no vuelve a transicionar, su Fecha Fin permanece nula de forma permanente.

**RN-4.6** La Fecha Fin de un registro de bitácora de estatus no se captura manualmente; es determinada exclusivamente por el sistema al generarse el registro siguiente que lo sucede.

### Criterios de Aceptación

**CA-4.1.1 — Nuevo registro queda vigente**
Dado que se genera un nuevo registro en la bitácora de estatus de un ServicioCliente, Ticket o Solicitud de Servicio
Cuando dicho registro se crea
Entonces queda con Fecha Inicio igual a la fecha del movimiento y Fecha Fin nula.

**CA-4.1.2 — Cierre del registro anterior**
Dado que una entidad cuenta con un registro de bitácora de estatus vigente (Fecha Fin nula)
Cuando se genera un nuevo registro de bitácora para esa misma entidad
Entonces el registro anterior se actualiza con Fecha Fin igual a la Fecha Inicio del nuevo registro, y el nuevo registro queda con Fecha Fin nula.

**CA-4.1.3 — Duración calculable**
Dado un registro de bitácora de estatus ya cerrado (con Fecha Fin distinta de nula)
Cuando se calcula el tiempo que la entidad permaneció en dicho estatus
Entonces el resultado se obtiene directamente de la diferencia entre su Fecha Inicio y su Fecha Fin, sin requerir consultar el registro siguiente.

**CA-4.1.4 — Sin recálculo de registros históricos**
Dado un par de registros consecutivos de bitácora de estatus, ambos generados antes de la entrada en vigor de este RF
Cuando se consulta el registro más antiguo de ese par
Entonces su Fecha Fin permanece nula, sin que se le haya aplicado ningún backfill.

**CA-4.1.5 — Cierre natural del registro vigente previo a la entrada en vigor**
Dado que una entidad tiene, al momento de la entrada en vigor de este RF, un registro de bitácora vigente (Fecha Fin nula) creado antes de dicha entrada en vigor
Cuando, después de la entrada en vigor, se genera el siguiente registro de bitácora para esa misma entidad
Entonces ese registro previo se cierra con Fecha Fin igual a la Fecha Inicio del nuevo registro, como parte del funcionamiento normal hacia adelante.

---

## US-4.2 — Fecha Inicio y Fecha Fin en el historial de asignaciones del Ticket

Como analista de negocio, quiero que cada registro del historial de asignaciones del Ticket cuente con Fecha Inicio y Fecha Fin, para poder calcular cuánto tiempo permaneció el Ticket asignado a cada persona y departamento a lo largo de su ciclo de vida.

### Reglas de negocio

**RN-4.7** Se agrega el campo Fecha Fin al historial de asignaciones del Ticket; el campo Fecha Última Asignación ya existente se conserva y pasa a interpretarse como la Fecha Inicio de dicha asignación.

**RN-4.8** Todo nuevo registro agregado al historial de asignaciones del Ticket (por ejemplo, conforme a RF-10, o por cualquier reasignación o envío a otro departamento) queda con Fecha Fin nula, indicando que la asignación se encuentra vigente.

**RN-4.9** Al agregarse un nuevo registro al historial de asignaciones de un Ticket, el registro inmediatamente anterior de ese mismo Ticket que se encuentre vigente (Fecha Fin nula) deberá actualizarse con Fecha Fin igual a la Fecha Inicio del nuevo registro.

**RN-4.10** Esta regla aplica únicamente hacia adelante, en los mismos términos de RN-4.4 y RN-4.5, aplicados al historial de asignaciones del Ticket: no se recalculan pares de registros ya sucedidos entre sí antes de la entrada en vigor, y el único cierre que puede alcanzar a un registro previo es el que ocurra de forma natural al agregarse el siguiente registro después de la entrada en vigor.

### Criterios de Aceptación

**CA-4.2.1 — Nuevo registro de asignación queda vigente**
Dado que se agrega un nuevo registro al historial de asignaciones de un Ticket
Cuando dicho registro se crea
Entonces queda con Fecha Inicio igual a su Fecha Última Asignación y Fecha Fin nula.

**CA-4.2.2 — Cierre del registro de asignación anterior**
Dado que un Ticket cuenta con un registro de asignación vigente (Fecha Fin nula), por ejemplo el de la intervención del CAU de RF-10
Cuando se agrega un nuevo registro de asignación para ese mismo Ticket, por ejemplo el de la Persona Asignada del wizard de RF-10
Entonces el registro anterior se actualiza con Fecha Fin igual a la Fecha Inicio del nuevo registro.

**CA-4.2.3 — Consistencia con el caso de autorización pendiente de RF-10**
Dado un Ticket cuyo historial de asignaciones solo contiene el registro del CAU mientras el Ticket permanece en "En Autorización" o "Requiere Autorización" (RF-10)
Cuando se consulta dicho registro
Entonces su Fecha Fin permanece nula hasta que, al concluir exitosamente la autorización, se agregue el registro de la Persona Asignada del wizard.

**CA-4.2.4 — Sin recálculo de asignaciones históricas**
Dado un par de registros consecutivos del historial de asignaciones de un Ticket, ambos generados antes de la entrada en vigor de este RF
Cuando se consulta el registro más antiguo de ese par
Entonces su Fecha Fin permanece nula, sin que se le haya aplicado ningún backfill.

---

**Regla transversal:**
Este RF depende de RF-06 (bitácora de estatus de la petición del cliente) y de RF-10 (historial de asignaciones del Ticket) de este documento, y se limita a agregar el campo Fecha Fin y la regla de cierre hacia adelante; no modifica los campos ni las condiciones bajo las cuales se genera cada registro de bitácora o de asignación, las cuales siguen determinadas por RF-05 a RF-10 y por los mecanismos ya existentes de bitácora de Ticket y Solicitud de Servicio. Queda fuera de alcance de este RF cualquier migración, recálculo o reporte que reconstruya la Fecha Fin de registros ya sucedidos entre sí antes de su entrada en vigor.

---

# RF-05 — Transición de la petición del cliente a "Investigación CAU" desde Monitor CAU

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Alta         |
| Estado         | Definición   |
| Dependencias   | RF-01, RF-02, RF-06 de este documento; "RF-US-Estados.md" RF-01 |

## Objetivo

Habilitar que la petición del cliente (**ServicioCliente**) transicione realmente de "Registrado" a "Investigación CAU" cuando el analista del CAU inicia su revisión desde la vista Monitor CAU, tomando la configuración del Estado (nombre, mensaje corto, color, ícono) del catálogo administrado en lugar de un valor fijo en código.

## Descripción

Hoy la petición del cliente (ServicioCliente) nunca transiciona a "Investigación CAU": al registrarse, la petición se establece en estatus "Registrado" y permanece así hasta generar el Ticket o la Solicitud de Servicio derivada. No existe hoy ninguna operación que mueva la petición del cliente a "Investigación CAU", ni una acción en Monitor CAU que dispare este cambio.

Este RF cubre el **uso real por parte del analista del CAU**: agregar a la vista Monitor CAU la acción Iniciar Revisión, que transiciona la petición del cliente a "Investigación CAU" tomando la configuración del Estado ya dado de alta en el catálogo administrado (RF-02 de este documento, con los datos de "Investigación CAU" registrados conforme a "RF-US-Estados.md" RF-01), y que dicho movimiento quede registrado en la bitácora de estatus conforme a la regla transversal de RF-06 de este mismo documento.

Iniciar Revisión es el único punto de entrada al flujo de registro: toda petición del cliente pasa obligatoriamente por esta transición antes de continuar con el wizard de registro del Ticket o la Solicitud de Servicio (RF-08, RF-09, RF-10); no existe una ruta para generar el Ticket o la Solicitud de Servicio sin que la petición haya pasado antes por "Investigación CAU".

---

## US-5.1 — Transición de la petición del cliente (ServicioCliente) a "Investigación CAU"

Como analista del CAU, quiero que la petición del cliente cambie a "Investigación CAU" al seleccionar Iniciar Revisión en la vista Monitor CAU, para que el estado que se refleje provenga del catálogo administrado y no de una definición interna fija del sistema.

### Reglas de negocio

**RN-5.1** La petición del cliente solo puede transicionar a "Investigación CAU" cuando su estatus vigente es "Registrado".

**RN-5.2** Solo un usuario con el permiso especial de CAU (el mismo permiso que hoy habilita la edición del campo de investigación de la petición) puede ejecutar la transición.

**RN-5.3** Al ejecutar la transición, el sistema debe tomar el Nombre, Mensaje corto, color e ícono del Estado "Investigación CAU" configurado en el catálogo de Estados, y no una definición fija interna.

**RN-5.4** Un Estado "Investigación CAU" con Estado del Registro = Cancelado en el catálogo de Estados no puede ser utilizado por ninguna transición.

**RN-5.5** Toda transición de la petición del cliente a "Investigación CAU" debe registrarse en su bitácora de auditoría de estatus, conforme a la regla transversal de RF-06 de este documento.

**RN-5.6** La transición a "Investigación CAU" solo puede dispararse mediante la acción Iniciar Revisión disponible en la vista Monitor CAU sobre la petición del cliente seleccionada; no existirá ningún otro punto de entrada (vista, proceso o acción) que ejecute esta transición.

### Criterios de Aceptación

**CA-5.1.1 — Transición exitosa**
Dado que la petición del cliente está en estatus "Registrado", el usuario cuenta con el permiso especial de CAU y se encuentra en la vista Monitor CAU
Cuando el analista del CAU selecciona Iniciar Revisión sobre esa petición
Entonces el estatus de la petición cambia a "Investigación CAU", tomando Nombre, Mensaje corto, color e ícono del catálogo de Estados, y se registra el movimiento en su bitácora de auditoría.

**CA-5.1.2 — Bloqueo por falta de permiso**
Dado que el usuario no cuenta con el permiso especial de CAU
Cuando intenta seleccionar Iniciar Revisión en Monitor CAU sobre una petición
Entonces el sistema la impide.

**CA-5.1.3 — Bloqueo por estatus previo inválido**
Dado que la petición del cliente no se encuentra en estatus "Registrado" (por ejemplo, ya está Cancelada o En Autorización)
Cuando se intenta transicionar a "Investigación CAU" desde Monitor CAU
Entonces el sistema impide la operación.

**CA-5.1.4 — Bloqueo por Estado cancelado en el catálogo**
Dado que el Estado "Investigación CAU" del catálogo de Estados se encuentra Cancelado
Cuando el analista del CAU selecciona Iniciar Revisión en Monitor CAU
Entonces el sistema impide la operación.

**CA-5.1.5 — Sin otro punto de entrada**
Dado que la petición del cliente está en estatus "Registrado"
Cuando se intenta ejecutar la transición a "Investigación CAU" desde cualquier vista o proceso distinto a la acción Iniciar Revisión de Monitor CAU
Entonces el sistema no ofrece ni permite dicha transición.

---

**Regla transversal:**
Este RF no modifica el alcance de RF-05 del documento "Requerimientos Funcionales y User Stories — Estados Ticket y Solicitud de Servicio.md" (flujo de estados de la petición del cliente en fase de intake); lo complementa al indicar que el estado "Investigación CAU" que dicho flujo consume debe provenir de los catálogos de RF-01/RF-02 de este documento, dados de alta conforme a "RF-US-Estados.md" RF-01, y que su uso desde Monitor CAU debe cumplir la regla de bitácora de RF-06 de este documento.

---

# RF-06 — Bitácora de estatus de la petición del cliente (ServicioCliente)

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Alta         |
| Estado         | Definición   |
| Dependencias   | RF-04, RF-05 de este documento |

## Objetivo

Garantizar que toda transición de Estatus de la petición del cliente (ServicioCliente) quede registrada en su bitácora de auditoría de estatus, con su Fecha Inicio y Fecha Fin conforme a RF-04, para contar con trazabilidad completa de su ciclo de vida.

## Descripción

La petición del cliente cuenta con una bitácora de estatus prevista para dejar constancia de cada cambio de Estatus. Sin embargo, hoy ese registro no se genera en ninguno de los puntos donde el Estatus de la petición del cliente cambia (alta inicial, transición a "Investigación CAU" desde Monitor CAU de RF-05, generación de Ticket o Solicitud de Servicio derivada, cancelaciones, etc.), por lo que actualmente ninguna transición queda registrada.

Este RF establece que **toda** transición de Estatus de la petición del cliente, sin importar el proceso, vista o acción que la origine, debe generar un registro en su bitácora.

---

## US-6.1 — Registro automático de bitácora en cada transición de estatus

Como analista de negocio, quiero que cada cambio de Estatus de la petición del cliente genere un registro en su bitácora, para contar con el histórico completo de su ciclo de vida sin depender de que cada proceso lo invoque manualmente y de forma inconsistente.

### Reglas de negocio

**RN-6.1** Toda transición del Estatus de la petición del cliente, sin importar el proceso, vista o acción que la ejecute, debe generar un registro en su bitácora de estatus.

**RN-6.2** El registro de bitácora debe capturar, como mínimo, el nuevo Estatus resultante de la transición, la Fecha del movimiento (Fecha Inicio, conforme a RF-04) y el Empleado que lo generó.

**RN-6.3** Esta regla aplica, sin limitarse, a: el registro inicial de la petición en Estatus "Registrado", la transición a "Investigación CAU" (RF-05 de este documento), la generación de Ticket o Solicitud de Servicio derivada, y cualquier cancelación de la petición.

**RN-6.4** Ninguna transición de Estatus de la petición del cliente puede omitir su registro en bitácora; la ausencia de dicho registro para una transición efectivamente ejecutada se considera un defecto.

### Criterios de Aceptación

**CA-6.1.1 — Bitácora en el alta de la petición**
Dado que se registra una nueva petición del cliente
Cuando el sistema establece su Estatus inicial en "Registrado"
Entonces se crea un registro en su bitácora de estatus con Estatus = "Registrado".

**CA-6.1.2 — Bitácora en cada transición subsecuente**
Dado que la petición del cliente cambia de Estatus (por ejemplo a "Investigación CAU", a "En Autorización", o al generarse el Ticket o la Solicitud de Servicio derivada)
Cuando el cambio de Estatus se ejecuta
Entonces se crea un nuevo registro en su bitácora con el Estatus resultante de dicha transición.

**CA-6.1.3 — Trazabilidad completa del ciclo de vida**
Dado el histórico de una petición del cliente
Cuando se consulta su bitácora de estatus
Entonces se observa un registro por cada transición de Estatus ocurrida durante su ciclo de vida, sin omisiones.

---

**Regla transversal:**
Esta regla es transversal a cualquier RF que module el Estatus de la petición del cliente (ServicioCliente), incluyendo RF-05 de este documento y RF-01 de "RF-US-Estados.md"; todo RF o cambio futuro que agregue una nueva transición de Estatus debe garantizar su registro en bitácora conforme a RN-6.1, incluyendo su Fecha Inicio y Fecha Fin conforme a la regla transversal de RF-04.

---

# RF-07 — Rediseño de tarjetas del Monitor CAU

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Alta         |
| Estado         | Definición   |
| Dependencias   | RF-05, RF-06 de este documento |

## Objetivo

Que la vista Monitor CAU muestre únicamente 4 tarjetas de Estatus —Registrado, Requiere Autorización, En Autorización e Investigación CAU—, cada una filtrando directamente por el Estatus propio de la petición del cliente (ServicioCliente), para enfocar el trabajo del analista del CAU en las peticiones que realmente requieren su atención.

## Descripción

Hoy Monitor CAU muestra 8 tarjetas (Registrados, Requiere Autorización, En Autorización, Activos, Mesa de Ayuda, Solicitud de Revisión, Tickets Innovación, Servicios Innovación). La mayoría de ellas no filtra por el Estatus propio de la petición del cliente, sino que se arma revisando el Estatus del Ticket o de la Solicitud de Servicio derivada de esa petición (por ejemplo, "Requiere Autorización" y "En Autorización" hoy dependen del Estatus del Ticket/Solicitud hijo, no del campo Estatus del propio ServicioCliente).

Este RF reduce el Monitor CAU a 4 tarjetas y establece que cada una debe filtrar el listado exclusivamente por el Estatus propio de la petición del cliente. Esto implica que la petición del cliente (ServicioCliente) deberá reflejar en su propio Estatus las etapas de "Requiere Autorización" y "En Autorización" conforme avance el ciclo de su Ticket o Solicitud de Servicio derivada, en lugar de que Monitor CAU infiera esa pertenencia consultando dichos procesos hijos.

---

## US-7.1 — Visualización acotada a 4 tarjetas en Monitor CAU

Como analista del CAU, quiero que Monitor CAU muestre únicamente las tarjetas Registrado, Requiere Autorización, En Autorización e Investigación CAU, cada una con las peticiones cuyo propio Estatus corresponda a esa tarjeta, para enfocar mi trabajo sin distraerme con vistas derivadas de otros procesos.

### Reglas de negocio

**RN-7.1** El Monitor CAU mostrará exactamente 4 tarjetas: "Registrado", "Requiere Autorización", "En Autorización" e "Investigación CAU"; ninguna otra tarjeta o pestaña de estatus (por ejemplo, las actuales "Activos", "Mesa de Ayuda", "Solicitud de Revisión", "Tickets Innovación" o "Servicios Innovación") se mostrará en esta vista.

**RN-7.2** Cada tarjeta listará únicamente los registros de la petición del cliente (ServicioCliente) cuyo propio campo Estatus corresponda exactamente al nombre de la tarjeta; la pertenencia a una tarjeta no podrá derivarse del Estatus de Tickets o Solicitudes de Servicio relacionados.

**RN-7.3** La tarjeta "Investigación CAU" mostrará las peticiones del cliente con Estatus = "Investigación CAU", conforme a la transición descrita en RF-05 de este documento.

**RN-7.4** La petición del cliente deberá reflejar en su propio campo Estatus las etapas de "Requiere Autorización" y "En Autorización" conforme a su ciclo de vida real (por ejemplo, al derivarse o avanzar su Ticket o Solicitud de Servicio), de modo que las tarjetas correspondientes de Monitor CAU puedan filtrar directamente sobre ese campo conforme a RN-7.2.

**RN-7.5** Toda transición del Estatus de la petición del cliente hacia "Requiere Autorización" o "En Autorización" debe registrarse en su bitácora de estatus, conforme a la regla transversal de RF-06 de este documento.

**RN-7.6** El listado de cada una de las 4 tarjetas deberá mostrar la Fecha de Registro de la petición del cliente como columna visible.

**RN-7.7** El listado de cada tarjeta se ordenará por Fecha de Registro de forma ascendente (las peticiones más antiguas primero), para que el analista del CAU priorice la atención de las peticiones con mayor tiempo de espera dentro de cada tarjeta.

### Criterios de Aceptación

**CA-7.1.1 — Solo 4 tarjetas visibles**
Dado que el analista del CAU abre la vista Monitor CAU
Cuando la vista termina de cargar
Entonces se muestran únicamente las tarjetas "Registrado", "Requiere Autorización", "En Autorización" e "Investigación CAU".

**CA-7.1.2 — Tarjeta Registrado**
Dado que una petición del cliente tiene Estatus = "Registrado"
Cuando se consulta la tarjeta "Registrado"
Entonces la petición aparece listada en dicha tarjeta.

**CA-7.1.3 — Tarjeta Requiere Autorización**
Dado que una petición del cliente tiene Estatus = "Requiere Autorización"
Cuando se consulta la tarjeta "Requiere Autorización"
Entonces la petición aparece listada en dicha tarjeta.

**CA-7.1.4 — Tarjeta En Autorización**
Dado que una petición del cliente tiene Estatus = "En Autorización"
Cuando se consulta la tarjeta "En Autorización"
Entonces la petición aparece listada en dicha tarjeta.

**CA-7.1.5 — Tarjeta Investigación CAU**
Dado que una petición del cliente tiene Estatus = "Investigación CAU"
Cuando se consulta la tarjeta "Investigación CAU"
Entonces la petición aparece listada en dicha tarjeta.

**CA-7.1.6 — Exclusión de peticiones en otro Estatus**
Dado que una petición del cliente tiene un Estatus distinto a los cuatro contemplados por este RF
Cuando se consulta cualquiera de las 4 tarjetas del Monitor CAU
Entonces la petición no aparece listada en ninguna de ellas.

**CA-7.1.7 — Sin derivación desde Tickets o Solicitudes de Servicio**
Dado que el Ticket o la Solicitud de Servicio derivada de una petición del cliente cambia de Estatus
Cuando dicho cambio no actualiza el Estatus propio de la petición del cliente
Entonces la tarjeta correspondiente al nuevo Estatus del Ticket/Solicitud no muestra esa petición, ya que la tarjeta filtra únicamente por el Estatus propio de ServicioCliente.

**CA-7.1.8 — Columna Fecha de Registro**
Dado que el analista del CAU consulta el listado de cualquiera de las 4 tarjetas
Cuando visualiza los registros listados
Entonces cada registro muestra su Fecha de Registro.

**CA-7.1.9 — Orden por antigüedad**
Dado un listado con varias peticiones del cliente dentro de una misma tarjeta
Cuando se muestra el listado
Entonces las peticiones aparecen ordenadas por Fecha de Registro ascendente, mostrando primero las más antiguas.

---

**Regla transversal:**
Este RF depende de que la petición del cliente (ServicioCliente) sincronice su propio Estatus con las etapas de "Requiere Autorización" y "En Autorización" de su ciclo de vida (RN-7.4); dicha sincronización, si no existe hoy en el sistema, es un prerrequisito de este RF y debe registrarse en bitácora conforme a RF-06 de este documento.

---

# RF-08 — Adecuación del wizard de registro de Ticket o Solicitud de Servicio

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Alta         |
| Estado         | Definición   |
| Dependencias   | Ninguna adicional a este documento; el campo "Servicio" del wizard es `ServicioCliente.ServicioIN`, documentado en RF-47 |

## Objetivo

Que el wizard de registro que se presenta en Monitor CAU para las peticiones del cliente en Estatus "Registrado" exija, según el tipo de servicio seleccionado, la elección de una persona responsable a partir de un listado de empleados: la Persona Asignada del Ticket cuando el servicio es de tipo Ticket, y la Persona que Recibirá el Equipo de Cómputo cuando el servicio es de tipo Equipo de Cómputo.

## Descripción

Al seleccionar, desde Monitor CAU, una petición del cliente en Estatus "Registrado", el sistema presenta un wizard donde el analista elige el tipo de servicio (Ticket o Equipo de Cómputo) y captura la información adicional necesaria para generar el Ticket o la Solicitud de Servicio derivada.

Hoy, cuando el tipo de servicio es Ticket, ya existe un campo de Persona Asignada (vinculado a un registro de empleado), pero solo es obligatorio cuando el Ticket resultante es de tipo interno. Este RF exige que dicho campo sea siempre obligatorio cuando el tipo de servicio sea Ticket, y que el listado desde el que se elige se limite a empleados de las áreas que atienden tickets.

Cuando el tipo de servicio es Equipo de Cómputo, la persona que recibirá el equipo se captura hoy como texto libre (nombre y apellidos), sin vínculo a un registro de empleado. Este RF requiere sustituir esa captura de texto libre por una selección desde el listado de empleados, de modo que quede vinculada a un registro real.

---

## US-8.1 — Selección de la Persona Asignada al registrar un Ticket

Como analista del CAU, quiero que el wizard me exija seleccionar la Persona Asignada del Ticket desde un listado acotado de empleados que atienden tickets, cuando el tipo de servicio elegido sea Ticket, para asegurar que todo Ticket quede, desde su registro, con un responsable válido de atenderlo.

### Reglas de negocio

**RN-8.1** Cuando el tipo de servicio seleccionado en el wizard sea Ticket, el wizard deberá mostrar un listado de empleados y requerir la selección de uno de ellos como Persona Asignada del Ticket.

**RN-8.2** El listado de empleados para este caso se limitará a empleados Activos cuyo departamento sea de aquellos que atienden tickets (por ejemplo: Soporte, Centro de Atención a Usuarios/CAU, Soporte de Aplicaciones o Tecnologías de la Información/TI); si el catálogo de departamentos que atienden tickets cambia, el listado deberá reflejar dicho catálogo sin requerir modificar esta regla.

**RN-8.3** La Persona Asignada del Ticket será obligatoria para completar el registro cuando el tipo de servicio sea Ticket, independientemente de si el Ticket resultante es interno o no.

**RN-8.4** El campo Persona Asignada capturado en el wizard es el mismo campo ya existente en el Ticket; este RF amplía su obligatoriedad, no crea un campo nuevo.

### Criterios de Aceptación

**CA-8.1.1 — Listado acotado para Ticket**
Dado que el analista del CAU selecciona el tipo de servicio Ticket en el wizard
Cuando el wizard presenta el listado de empleados para elegir la Persona Asignada
Entonces el listado solo incluye empleados Activos cuyo departamento sea uno de los que atienden tickets.

**CA-8.1.2 — Persona Asignada obligatoria**
Dado que el tipo de servicio seleccionado es Ticket
Cuando el analista del CAU intenta completar el wizard sin seleccionar una Persona Asignada
Entonces el sistema impide continuar e indica que el campo es obligatorio.

**CA-8.1.3 — Registro exitoso con Persona Asignada**
Dado que el tipo de servicio seleccionado es Ticket y se selecciona una Persona Asignada válida del listado
Cuando el analista del CAU completa el wizard
Entonces el Ticket se registra con esa Persona Asignada.

---

## US-8.2 — Selección de la Persona que Recibirá el Equipo de Cómputo

Como analista del CAU, quiero que el wizard me exija seleccionar, desde un listado de empleados, a la Persona que Recibirá el Equipo de Cómputo cuando el tipo de servicio elegido sea Equipo de Cómputo, para que dicha información quede vinculada a un registro real de empleado y no a texto libre capturado manualmente.

### Reglas de negocio

**RN-8.5** Cuando el tipo de servicio seleccionado en el wizard sea Equipo de Cómputo, el wizard deberá mostrar un listado de empleados y requerir la selección de uno de ellos como Persona que Recibirá el Equipo de Cómputo.

**RN-8.6** El listado de empleados para este caso incluirá a todos los empleados Activos, sin acotarse por área.

**RN-8.7** La captura de la Persona que Recibirá el Equipo de Cómputo, hoy registrada como texto libre (nombre y apellidos) en la Solicitud de Servicio de Equipo de Cómputo, deberá sustituirse por una referencia al registro de empleado seleccionado en el wizard.

**RN-8.8** La Persona que Recibirá el Equipo de Cómputo será obligatoria para completar el registro cuando el tipo de servicio sea Equipo de Cómputo.

### Criterios de Aceptación

**CA-8.2.1 — Listado sin acotar por área**
Dado que el analista del CAU selecciona el tipo de servicio Equipo de Cómputo en el wizard
Cuando el wizard presenta el listado de empleados para elegir la Persona que Recibirá el Equipo
Entonces el listado incluye a todos los empleados Activos, sin filtrarse por área.

**CA-8.2.2 — Persona que Recibe obligatoria**
Dado que el tipo de servicio seleccionado es Equipo de Cómputo
Cuando el analista del CAU intenta completar el wizard sin seleccionar una Persona que Recibirá el Equipo
Entonces el sistema impide continuar e indica que el campo es obligatorio.

**CA-8.2.3 — Registro con referencia a empleado**
Dado que el tipo de servicio seleccionado es Equipo de Cómputo y se selecciona una Persona que Recibirá el Equipo válida del listado
Cuando el analista del CAU completa el wizard
Entonces la Solicitud de Servicio de Equipo de Cómputo queda registrada con una referencia al empleado seleccionado, en lugar de un nombre capturado como texto libre.

---

**Regla transversal:**
Este RF requiere que la Solicitud de Servicio de Equipo de Cómputo sustituya su captura actual de la persona que recibe el equipo (texto libre) por una referencia a un registro de empleado; este cambio de modelo de datos es prerrequisito para cumplir RN-8.7 y debe coordinarse con cualquier proceso o reporte que hoy consuma el nombre capturado como texto libre.

---

# RF-09 — Registro automático de autorización digital al generar Ticket o Solicitud de Servicio

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Alta         |
| Estado         | Definición   |
| Dependencias   | RF-04, RF-06, RF-07 de este documento |

## Objetivo

Que, al generarse el Ticket o la Solicitud de Servicio desde el wizard de Monitor CAU, el sistema registre automáticamente su autorización digital sin requerir confirmación manual del analista del CAU, actualizando en consecuencia el Estatus del Ticket/Solicitud de Servicio y el de la petición del cliente relacionada, y dejando dichas transiciones registradas en ambas bitácoras de estatus.

## Descripción

Hoy, al generar un Ticket o una Solicitud de Servicio que requiere autorización digital, el sistema pregunta al analista del CAU si desea enviar la solicitud de autorización digital; solo al confirmar dicha pregunta se registra la autorización (resolviendo automáticamente a los autorizadores correspondientes a partir de los catálogos ya existentes) y el documento pasa a Estatus "En Autorización". Si la autorización no llega a registrarse en ese momento, existe hoy una acción para solicitarla manualmente más adelante.

Este RF elimina la confirmación manual únicamente para el flujo derivado del wizard de Monitor CAU: la autorización digital deberá intentarse de forma automática al generarse el documento, sin que el analista deba confirmar su envío. Aplica a:
- Todo Ticket generado cuyo tipo de servicio sea "Solicitud de Acceso" (única condición bajo la cual un Ticket queda sujeto a esta autorización digital automática).
- Toda Solicitud de Servicio generada, sin importar su tipo.

Adicionalmente, este RF exige sincronizar el Estatus de la petición del cliente con el resultado de la autorización, y garantizar la trazabilidad recíproca entre la bitácora de la petición del cliente y la bitácora del Ticket o de la Solicitud de Servicio relacionado.

---

## US-9.1 — Registro automático de la autorización digital al generar el documento

Como analista del CAU, quiero que al generarse el Ticket (Solicitud de Acceso) o la Solicitud de Servicio desde el wizard, el sistema intente registrar su autorización digital de forma automática, para no depender de una confirmación manual adicional en el flujo de registro.

### Reglas de negocio

**RN-9.1** Al generarse un Ticket cuyo tipo de servicio sea "Solicitud de Acceso", el sistema deberá intentar registrar su autorización digital de forma automática, sin solicitar confirmación al analista del CAU.

**RN-9.2** Al generarse cualquier Solicitud de Servicio, el sistema deberá intentar registrar su autorización digital de forma automática, sin solicitar confirmación al analista del CAU.

**RN-9.3** Un Ticket cuyo tipo de servicio no sea "Solicitud de Acceso" no queda sujeto al registro automático de autorización digital de este RF.

**RN-9.4** Si el registro automático de la autorización digital se completa exitosamente, el Ticket o la Solicitud de Servicio deberá quedar en Estatus "En Autorización".

**RN-9.5** Si el registro automático de la autorización digital no puede ejecutarse (por ejemplo, por una falla técnica del servicio de autorización, o porque el autorizador correspondiente no cumple una condición de negocio requerida para autorizar), el Ticket o la Solicitud de Servicio deberá quedar en Estatus "Requiere Autorización", habilitando que el analista del CAU la registre manualmente bajo demanda mediante la acción ya existente para solicitar autorización.

**RN-9.6** Toda transición del Ticket o la Solicitud de Servicio derivada de este RF (a "En Autorización" o a "Requiere Autorización") debe quedar registrada en su propia bitácora de estatus.

### Criterios de Aceptación

**CA-9.1.1 — Autorización automática exitosa en Ticket de Solicitud de Acceso**
Dado que el wizard genera un Ticket cuyo tipo de servicio es "Solicitud de Acceso"
Cuando el sistema registra su autorización digital automáticamente sin errores
Entonces el Ticket queda en Estatus "En Autorización" sin haberse solicitado confirmación al analista del CAU.

**CA-9.1.2 — Autorización automática exitosa en Solicitud de Servicio**
Dado que el wizard genera una Solicitud de Servicio de cualquier tipo
Cuando el sistema registra su autorización digital automáticamente sin errores
Entonces la Solicitud de Servicio queda en Estatus "En Autorización" sin haberse solicitado confirmación al analista del CAU.

**CA-9.1.3 — Falla en la autorización automática**
Dado que el registro automático de la autorización digital no puede completarse (falla técnica del servicio de autorización, o incumplimiento de una condición de negocio del autorizador)
Cuando ocurre dicha falla al generar el Ticket o la Solicitud de Servicio
Entonces el documento queda en Estatus "Requiere Autorización" y disponible para que el analista del CAU la registre manualmente bajo demanda.

**CA-9.1.4 — Ticket sin condición de Solicitud de Acceso**
Dado que el wizard genera un Ticket cuyo tipo de servicio no es "Solicitud de Acceso"
Cuando se completa el registro del Ticket
Entonces no se ejecuta el registro automático de autorización digital de este RF.

**CA-9.1.5 — Registro en la bitácora propia del documento**
Dado que el Ticket o la Solicitud de Servicio transiciona a "En Autorización" o a "Requiere Autorización" como resultado de este RF
Cuando dicha transición ocurre
Entonces se genera un registro en la bitácora de estatus propia del Ticket o de la Solicitud de Servicio.

---

## US-9.2 — Sincronización del Estatus y bitácora de la petición del cliente

Como analista de negocio, quiero que el Estatus de la petición del cliente refleje el resultado de la autorización digital de su Ticket o Solicitud de Servicio, y que dicho movimiento quede registrado tanto en la bitácora de la petición del cliente como en la del documento relacionado, para mantener trazabilidad completa entre ambos registros.

### Reglas de negocio

**RN-9.7** Cuando el Ticket o la Solicitud de Servicio relacionados a una petición del cliente transicionen a "En Autorización" conforme a RN-9.4, el Estatus de la petición del cliente relacionada deberá actualizarse a "En Autorización".

**RN-9.8** Cuando el Ticket o la Solicitud de Servicio relacionados a una petición del cliente transicionen a "Requiere Autorización" conforme a RN-9.5, el Estatus de la petición del cliente relacionada deberá actualizarse a "Requiere Autorización".

**RN-9.9** Toda actualización del Estatus de la petición del cliente derivada de RN-9.7 o RN-9.8 debe registrarse en su bitácora de estatus, conforme a la regla transversal de RF-06 de este documento.

**RN-9.10** Todo registro agregado a la bitácora de la petición del cliente como resultado de RN-9.9 deberá reflejarse también en la bitácora de estatus del Ticket o de la Solicitud de Servicio relacionado, para mantener la trazabilidad entre ambos registros.

### Criterios de Aceptación

**CA-9.2.1 — Sincronización a En Autorización**
Dado que el Ticket o la Solicitud de Servicio de una petición del cliente transiciona a "En Autorización"
Cuando dicha transición ocurre
Entonces el Estatus de la petición del cliente relacionada se actualiza a "En Autorización" y queda registrado en su bitácora.

**CA-9.2.2 — Sincronización a Requiere Autorización**
Dado que el Ticket o la Solicitud de Servicio de una petición del cliente transiciona a "Requiere Autorización"
Cuando dicha transición ocurre
Entonces el Estatus de la petición del cliente relacionada se actualiza a "Requiere Autorización" y queda registrado en su bitácora.

**CA-9.2.3 — Trazabilidad recíproca**
Dado que se agrega un registro en la bitácora de la petición del cliente por efecto de RN-9.9
Cuando se consulta la bitácora de estatus del Ticket o de la Solicitud de Servicio relacionado
Entonces dicho registro también aparece reflejado ahí.

---

**Regla transversal:**
Este RF depende de RF-07 de este documento (las tarjetas "Requiere Autorización" y "En Autorización" filtran por el Estatus propio de la petición del cliente) y de RF-06 de este documento (bitácora de estatus de la petición del cliente). Toda transición registrada en bitácora como resultado de este RF (RN-9.6, RN-9.9) debe incluir su Fecha Inicio y Fecha Fin conforme a la regla transversal de RF-04. La trazabilidad recíproca de RN-9.10 aplica únicamente a los movimientos originados por este RF y no se generaliza a otras transiciones de la bitácora de la petición del cliente.

---

# RF-10 — Registro de asignación del Ticket a partir del wizard y de la investigación CAU

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Alta         |
| Estado         | Definición   |
| Dependencias   | RF-04, RF-05, RF-06, RF-08, RF-09 de este documento |

## Objetivo

Que, al concluir el flujo del wizard, el Ticket quede en el Estatus correcto según requiera o no autorización digital, y que su historial de asignaciones incorpore, en orden y sin perder los registros existentes, tanto al analista y departamento del CAU que atendieron la petición durante su paso obligatorio por "Investigación CAU" como a la Persona Asignada seleccionada a continuación en el wizard, quedando esta última con Estatus Interno "No Recibido" a la espera de que dicha persona la reciba y continúe el flujo, preservando así el rastro completo de por cuántas personas y departamentos pasó el Ticket.

## Descripción

El Ticket ya cuenta con un historial de asignaciones (departamento, persona asignada y fecha) que hoy se utiliza para determinar por cuántas personas y departamentos pasó el Ticket a lo largo de su ciclo de vida, por lo que ningún registro existente debe sobrescribirse o eliminarse al agregar uno nuevo. La Fecha de última asignación de un registro corresponde a la fecha en que dicha asignación se ejecutó (por ejemplo, la fecha en que la Persona Asignada del wizard quedó asignada, no la fecha de la asignación previa del CAU).

Toda petición del cliente pasa obligatoriamente por "Iniciar Revisión" (RF-05): ahí se actualiza a Estatus "Investigación CAU" y, en la misma secuencia, se continúa de inmediato con el wizard donde se registra el Ticket o la Solicitud de Servicio (RF-08) y sus asignaciones. No son dos situaciones independientes ni alternativas, sino una única secuencia: ninguna petición llega al wizard sin haber pasado antes por "Investigación CAU".

Por lo anterior, este RF conecta ese historial con dos elementos que se agregan como registros nuevos del historial de asignaciones del Ticket generado, en el orden en que ocurren:

1. El analista del CAU y su departamento (Centro de Atención a Usuarios) que ejecutaron "Iniciar Revisión" y llevaron a la petición a "Investigación CAU" (RF-05), tomando la fecha ya registrada en la bitácora de la petición del cliente (RF-06) para esa transición. Este registro se agrega siempre, al generarse el Ticket, sin importar si este requiere o no autorización digital. Ejemplo del registro resultante en el historial:

   | Departamento | Personal Asignado | Fecha Última Asignación | Tipo Servicio Interno |
   |---|---|---|---|
   | CAU | SANDRA BERENICE ROBLEDO | 07/07/2026 11:45 | MESA DE AYUDA |

2. La Persona Asignada capturada a continuación en el wizard (RF-08), agregada con Estatus Interno "No Recibido" para que el Ticket espere a que dicha persona la reciba y continúe el flujo. El momento en que se agrega este segundo registro depende de si el Ticket requiere autorización digital (RF-09):
   - Si **no** la requiere, ambos registros (CAU y Persona Asignada del wizard) quedan agregados de inmediato al concluir el wizard, y el Ticket queda directamente en Estatus "Proceso". Ejemplo del historial resultante, con ambos registros:

     | Departamento | Personal Asignado | Fecha Última Asignación | Tipo Servicio Interno |
     |---|---|---|---|
     | DESARROLLO | JOSE ANTONIO SOLIS TAVARES | 07/07/2026 12:21 | TRANSITORIO |
     | CAU | SANDRA BERENICE ROBLEDO | 07/07/2026 11:45 | MESA DE AYUDA |

   - Si **sí** la requiere, al concluir el wizard únicamente se agrega el registro del CAU; el registro de la Persona Asignada del wizard **no** se agrega todavía, y el Ticket permanece en el flujo de "En Autorización" / "Requiere Autorización" de RF-09. El registro de la Persona Asignada del wizard se agrega hasta que la autorización concluye de forma exitosa, momento en el cual el Ticket pasa a Estatus "Proceso" con dicho registro en Estatus Interno "No Recibido".

---

## US-10.1 — Asignación del Ticket a la Persona Asignada del wizard

Como analista del CAU, quiero que al registrarse un Ticket, el sistema registre en su historial de asignaciones a la Persona Asignada seleccionada en el wizard con Estatus Interno "No Recibido", y que el Ticket quede en el Estatus correcto según requiera o no autorización digital, para que el Ticket cuente con un responsable formalmente asignado que deba recibirlo antes de continuar el flujo.

### Reglas de negocio

**RN-10.1** Si el Ticket generado no requiere autorización digital (no aplica el flujo de RF-09), al concluir el flujo del wizard se deberá registrar en el historial de asignaciones del Ticket, junto con el registro del CAU (RN-10.4), un registro con la Persona Asignada seleccionada en el wizard (RF-08) y el departamento al que pertenece.

**RN-10.2** El Ticket del caso de RN-10.1 deberá quedar en Estatus "Proceso" al concluir el flujo del wizard.

**RN-10.3** Si el Ticket generado sí requiere autorización digital, el registro de la asignación de la Persona Asignada del wizard **no** se agrega al concluir el wizard; en ese momento el historial de asignaciones solo incorpora el registro del CAU (RN-10.4), y el Ticket sigue el flujo definido en RF-09 ("En Autorización" o "Requiere Autorización"). Únicamente cuando la autorización concluye exitosamente se agrega el registro de la Persona Asignada del wizard y su departamento, y el Ticket pasa a Estatus "Proceso" en ese mismo momento.

**RN-10.7** El registro de la asignación del wizard se agrega como un nuevo registro del historial de asignaciones del Ticket, sin sobrescribir ni eliminar los registros ya existentes en dicho historial, de modo que este conserve el rastro completo de por cuántas personas y departamentos pasó el Ticket.

**RN-10.9** Todo registro agregado al historial de asignaciones del Ticket con la Persona Asignada del wizard, tanto en el caso de RN-10.1 como en el de RN-10.3, debe quedar con Estatus Interno "No Recibido", indicando que dicha persona aún no ha recibido el Ticket para continuar el flujo.

**RN-10.10** La Fecha Última Asignación del registro de la Persona Asignada del wizard corresponde a la fecha en que dicho registro se agrega (al concluir el wizard en el caso de RN-10.1, o al concluir exitosamente la autorización en el caso de RN-10.3), y no a la fecha del registro de la intervención del CAU.

### Criterios de Aceptación

**CA-10.1.1 — Ticket sin autorización pasa a Proceso con ambas asignaciones**
Dado que el wizard genera un Ticket que no requiere autorización digital
Cuando concluye el registro del Ticket
Entonces el Ticket queda en Estatus "Proceso" y su historial de asignaciones incluye, además del registro del CAU, un registro con la Persona Asignada seleccionada en el wizard, su departamento y Estatus Interno "No Recibido".

**CA-10.1.2 — Ticket con autorización pendiente no registra aún la asignación del wizard**
Dado que el wizard genera un Ticket que sí requiere autorización digital
Cuando concluye el registro del Ticket y este queda en "En Autorización" o "Requiere Autorización" conforme a RF-09
Entonces su historial de asignaciones incluye únicamente el registro del CAU, y el Ticket permanece en autorización sin que se haya agregado todavía el registro de la Persona Asignada del wizard.

**CA-10.1.3 — Ticket pasa a Proceso y registra la asignación al concluir la autorización**
Dado un Ticket con autorización digital pendiente conforme a CA-10.1.2
Cuando dicha autorización concluye exitosamente conforme a RF-09
Entonces el Ticket pasa a Estatus "Proceso" y su historial de asignaciones incorpora en ese momento un nuevo registro con la Persona Asignada seleccionada en el wizard, su departamento y Estatus Interno "No Recibido".

**CA-10.1.4 — Historial acumulativo, sin sobrescritura**
Dado que el Ticket ya cuenta con registros previos en su historial de asignaciones (por ejemplo, de un envío o reasignación a otro departamento)
Cuando se agrega el registro de la Persona Asignada del wizard conforme a RN-10.1 o RN-10.3
Entonces los registros previos del historial se conservan sin modificarse ni eliminarse, y el nuevo registro queda agregado a continuación.

**CA-10.1.5 — Estatus Interno "No Recibido" a la espera de recepción**
Dado el registro de la Persona Asignada del wizard agregado al historial de asignaciones del Ticket, en cualquiera de los dos casos anteriores
Cuando se consulta dicho registro
Entonces su Estatus Interno es "No Recibido", a la espera de que la Persona Asignada lo reciba y continúe el flujo.

---

## US-10.2 — Registro de la intervención del CAU en el historial de asignaciones del Ticket

Como analista de negocio, quiero que la intervención del CAU en "Investigación CAU" quede siempre registrada en el historial de asignaciones del Ticket, con el analista y el departamento del CAU, para mantener trazabilidad de quién investigó la petición antes de que se generara el Ticket.

### Reglas de negocio

**RN-10.4** Dado que toda petición del cliente pasa obligatoriamente por "Iniciar Revisión" y por Estatus "Investigación CAU" (RF-05) antes de llegar al wizard, al generarse el Ticket se deberá agregar siempre un registro en su historial de asignaciones con el analista del CAU que ejecutó dicha transición y su departamento (Centro de Atención a Usuarios); este registro no es condicional ni opcional.

**RN-10.5** La fecha de dicho registro deberá tomarse de la fecha ya registrada en la bitácora de la petición del cliente (RF-06) correspondiente a la transición a "Investigación CAU", sin capturarse manualmente.

**RN-10.6** Este registro precede, en el historial de asignaciones del Ticket, al registro de la Persona Asignada capturada en el wizard (RN-10.1 o RN-10.3, según el Ticket requiera o no autorización digital), reflejando el orden real en que ocurrieron ambos eventos: primero la intervención del CAU y después la asignación del wizard, sin importar si esta última se agrega de inmediato o hasta concluir la autorización.

**RN-10.8** El registro de la intervención del CAU se agrega como un registro más del historial de asignaciones del Ticket, junto con el de la Persona Asignada del wizard (RN-10.1 o RN-10.3) y cualquier otro registro previo, sin sobrescribir ni eliminar ninguno de ellos, de modo que el historial permita reconstruir, en orden, por cuántas personas y departamentos pasó el Ticket.

### Criterios de Aceptación

**CA-10.2.1 — Registro de la intervención del CAU**
Dado que se genera un Ticket a partir del wizard, requiera o no autorización digital
Cuando el Ticket se registra
Entonces su historial de asignaciones incluye de inmediato un registro con el analista del CAU y el departamento CAU correspondientes a la transición a "Investigación CAU" de la petición relacionada.

**CA-10.2.2 — Fecha tomada de la bitácora de la petición del cliente**
Dado el registro descrito en CA-10.2.1
Cuando se consulta su fecha
Entonces corresponde exactamente a la fecha registrada en la bitácora de la petición del cliente para la transición a "Investigación CAU".

**CA-10.2.3 — Orden correcto en el historial**
Dado el historial de asignaciones de un Ticket recién generado, requiera o no autorización digital
Cuando se consulta en orden cronológico una vez agregado el registro de la Persona Asignada del wizard (de inmediato conforme a RN-10.1, o al concluir la autorización conforme a RN-10.3)
Entonces el registro de la intervención del CAU aparece antes que el registro de la Persona Asignada del wizard.

**CA-10.2.4 — Trazabilidad completa de personas y departamentos**
Dado un Ticket cuya petición del cliente pasó por "Investigación CAU" antes de generarse
Cuando se consulta el historial completo de asignaciones del Ticket una vez que ambos registros existen
Entonces se pueden identificar, en orden, todas las personas y departamentos por los que pasó el Ticket, incluyendo al analista y departamento del CAU y a la Persona Asignada del wizard con su Estatus Interno "No Recibido", sin que ninguno de los registros haya sido sobrescrito.

---

**Regla transversal:**
Este RF depende de RF-05 (transición a Investigación CAU), RF-06 (bitácora de la petición del cliente) y RF-08 (Persona Asignada capturada en el wizard) de este documento, y de RF-09 para determinar el momento en que se agrega el registro de la Persona Asignada del wizard: de inmediato si el Ticket no requiere autorización digital, o hasta que la autorización concluya exitosamente si sí la requiere (en cuyo caso el Ticket permanece en "En Autorización" / "Requiere Autorización" con únicamente el registro del CAU en su historial). El campo Estatus Interno del registro de la Persona Asignada del wizard se asume como un campo ya existente en el historial de asignaciones del Ticket; este RF solo exige el valor "No Recibido" al agregarlo, y su Fecha Inicio/Fecha Fin siguen la regla transversal de RF-04. Aplica únicamente a Tickets; queda fuera de alcance de este RF definir si un historial de asignaciones equivalente debe existir o replicarse también para Solicitudes de Servicio.

---

# RF-11 — Alta del Grupo de Estados y del Estado "Ing. en Traslado"

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Alta         |
| Estado         | Definición   |
| Dependencias   | RF-01, RF-02 de este documento |

## Objetivo

Registrar el estado de negocio "Ing. en Traslado" como dato administrado en el catálogo de Grupos de Estados (RF-01) y en el catálogo de Estados (RF-02), como prerrequisito de la transición del Ticket descrita en RF-12.

## Descripción

"Ing. en Traslado" representa que el ingeniero asignado al Ticket se encuentra en desplazamiento físico para atenderlo, situación en la que el Ticket no debe recibir edición ni transicionar por ninguna otra vía hasta que el ingeniero regrese. Este RF cubre exclusivamente el **alta de datos**: registrar "Ing. en Traslado" como un Grupo de Estados y como un Estado, conforme a las reglas de RF-01 y RF-02, dejando su Nombre disponible para ser reutilizado tanto por el Ticket como por la petición del cliente (ServicioCliente), ya que el catálogo de Estados es transversal.

El **uso real de este Estado** —la transición del Ticket y su reflejo en el Estatus de ServicioCliente— se documenta en RF-12.

---

## US-11.1 — Alta del Grupo de Estados y del Estado "Ing. en Traslado"

Como analista de negocio, quiero que el estado "Ing. en Traslado" quede registrado en el catálogo de Grupos de Estados y en el catálogo de Estados, para que el Ticket y la petición del cliente (ServicioCliente) puedan transicionar a él sin depender de una definición fija en código.

### Reglas de negocio

**RN-11.1** Debe existir un registro Activo en el catálogo de Grupos de Estados (RF-01) que represente el hecho de negocio de traslado del ingeniero asignado, previo al alta del Estado.

**RN-11.2** Debe existir un registro Activo en el catálogo de Estados (RF-02) con Nombre "Ing. en Traslado", asociado al Grupo de Estados de RN-11.1, con su Mensaje corto y Descripción capturados conforme a las reglas de RF-02.

**RN-11.3** No podrá existir más de un Estado Activo con Nombre "Ing. en Traslado" en el catálogo, conforme a la regla de unicidad de RF-02.

**RN-11.4** El mismo Estado "Ing. en Traslado" dado de alta por este RF es el que consumen tanto el Ticket como la petición del cliente (ServicioCliente) en RF-12, sin duplicar el alta por cada proceso.

### Criterios de Aceptación

**CA-11.1.1 — Alta del Grupo de Estados**
Dado que no existe un Grupo de Estados que represente el traslado del ingeniero asignado
Cuando el administrador lo registra conforme a RF-01 (US-1.1)
Entonces el grupo queda disponible, Activo, para asociarse al Estado "Ing. en Traslado".

**CA-11.1.2 — Alta del Estado**
Dado que existe el Grupo de Estados de CA-11.1.1, Activo
Cuando el administrador registra el Estado "Ing. en Traslado" asociándolo a ese grupo, capturando Clave, Descripción y Mensaje corto conforme a RF-02 (US-2.1)
Entonces el sistema crea el Estado como Activo y disponible para su uso por el Ticket y por ServicioCliente.

---

**Regla transversal:**
El Estado "Ing. en Traslado" registrado por este RF es prerrequisito de la transición funcional descrita en RF-12; no modifica el alcance de RF-01 ni de RF-02, a cuyas reglas de alta, unicidad y ciclo de vida (cancelación/reactivación) queda sujeto como cualquier otro registro de dichos catálogos.

---

# RF-12 — Transición del Ticket a "Ing. en Traslado" y su reverso a "En Proceso"

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Alta         |
| Estado         | Definición   |
| Dependencias   | RF-04, RF-06, RF-11 de este documento |

## Objetivo

Incorporar al Ticket la acción "Ing. en Traslado", protegida por un permiso especial y disponible únicamente cuando el Ticket se encuentra en Estatus "Proceso", que transiciona el Ticket y refleja el mismo movimiento en el Estatus y la bitácora de la petición del cliente (ServicioCliente) relacionada, bloqueando la edición del Ticket mientras permanezca en dicho Estatus; y la acción de reverso a "En Proceso", con el mismo alcance de trazabilidad, que libera nuevamente la edición del Ticket.

## Descripción

Hoy el Ticket no cuenta con una forma de indicar que el ingeniero asignado se encuentra en desplazamiento físico para atenderlo. Este RF agrega dos acciones simétricas sobre el Ticket:

1. **Ing. en Traslado**: disponible únicamente cuando el Ticket está en Estatus "Proceso" y el usuario cuenta con un permiso especial dedicado a esta acción. Al ejecutarse, transiciona el Ticket al Estado "Ing. en Traslado" (RF-11), genera el registro correspondiente en la bitácora de estatus del Ticket, y refleja el mismo movimiento en el Estatus de la petición del cliente (ServicioCliente) relacionada y en su propia bitácora de estatus. Mientras el Ticket permanece en este Estatus, queda bloqueado para cualquier edición o modificación.

2. **Regresar a Proceso**: disponible únicamente cuando el Ticket está en Estatus "Ing. en Traslado" y el usuario cuenta con el mismo permiso especial. Al ejecutarse, regresa el Ticket a Estatus "Proceso", genera el registro correspondiente en la bitácora de estatus del Ticket, y refleja el mismo movimiento en el Estatus de la petición del cliente (ServicioCliente) relacionada —regresándolo al Estatus que tenía inmediatamente antes de la transición a "Ing. en Traslado", tomado de su propia bitácora— y en su bitácora de estatus. Al ejecutarse, el Ticket vuelve a quedar disponible para su edición.

Ambas bitácoras (Fecha Inicio/Fecha Fin) siguen la regla transversal de RF-04.

---

## US-12.1 — Transición del Ticket a "Ing. en Traslado"

Como ingeniero asignado a un Ticket, quiero marcarlo como "Ing. en Traslado" mientras me desplazo para atenderlo, para que el Ticket quede protegido de modificaciones y su estatus refleje correctamente mi situación, tanto en el Ticket como en la petición del cliente relacionada.

### Reglas de negocio

**RN-12.1** La acción "Ing. en Traslado" solo estará disponible cuando el Ticket se encuentre en Estatus "Proceso".

**RN-12.2** Solo un usuario con el permiso especial dedicado a esta acción podrá ver y ejecutar "Ing. en Traslado".

**RN-12.3** Al ejecutar la acción, el Ticket transiciona a Estatus "Ing. en Traslado" (RF-11), y dicho movimiento se registra en la bitácora de estatus del Ticket.

**RN-12.4** Al ejecutar la acción, el Estatus de la petición del cliente (ServicioCliente) relacionada se actualiza a "Ing. en Traslado" (el mismo Estado de RF-11), y dicho movimiento se registra en su bitácora de estatus.

**RN-12.5** Mientras el Ticket se encuentre en Estatus "Ing. en Traslado", queda bloqueado para cualquier edición o modificación de sus campos; la única operación disponible sobre el Ticket es la acción de reverso a "En Proceso" (US-12.2).

**RN-12.6** La acción "Ing. en Traslado" no estará disponible si el Ticket no se encuentra en Estatus "Proceso", ni para usuarios sin el permiso especial de RN-12.2.

### Criterios de Aceptación

**CA-12.1.1 — Acción visible y disponible**
Dado que el Ticket está en Estatus "Proceso" y el usuario cuenta con el permiso especial dedicado
Cuando el usuario consulta el Ticket
Entonces la acción "Ing. en Traslado" está visible y disponible para ejecutarse.

**CA-12.1.2 — Acción no visible por estatus inválido**
Dado que el Ticket no se encuentra en Estatus "Proceso"
Cuando el usuario consulta el Ticket
Entonces la acción "Ing. en Traslado" no está disponible, sin importar el permiso del usuario.

**CA-12.1.3 — Acción no visible por falta de permiso**
Dado que el usuario no cuenta con el permiso especial dedicado a esta acción
Cuando consulta un Ticket en Estatus "Proceso"
Entonces la acción "Ing. en Traslado" no está disponible.

**CA-12.1.4 — Transición exitosa y reflejo en ServicioCliente**
Dado que el Ticket está en Estatus "Proceso" y el usuario cuenta con el permiso especial
Cuando ejecuta la acción "Ing. en Traslado"
Entonces el Ticket transiciona a Estatus "Ing. en Traslado", queda registrado en su bitácora de estatus, y el Estatus de la petición del cliente relacionada se actualiza al mismo Estado y queda registrado en su propia bitácora.

**CA-12.1.5 — Bloqueo de edición**
Dado un Ticket en Estatus "Ing. en Traslado"
Cuando cualquier usuario intenta editar o modificar alguno de sus campos
Entonces el sistema impide la operación, sin importar el permiso del usuario.

---

## US-12.2 — Reverso del Ticket a "En Proceso"

Como ingeniero asignado a un Ticket, quiero regresarlo a "En Proceso" al concluir mi traslado, para retomar su edición y continuar atendiéndolo, reflejando correctamente el cambio tanto en el Ticket como en la petición del cliente relacionada.

### Reglas de negocio

**RN-12.7** La acción "Regresar a Proceso" solo estará disponible cuando el Ticket se encuentre en Estatus "Ing. en Traslado".

**RN-12.8** Solo un usuario con el mismo permiso especial de RN-12.2 podrá ver y ejecutar "Regresar a Proceso".

**RN-12.9** Al ejecutar la acción, el Ticket transiciona a Estatus "Proceso", y dicho movimiento se registra en la bitácora de estatus del Ticket.

**RN-12.10** Al ejecutar la acción, el Estatus de la petición del cliente (ServicioCliente) relacionada regresa al Estatus que tenía inmediatamente antes de la transición a "Ing. en Traslado" (RN-12.4), tomado de su propia bitácora de estatus, y dicho movimiento se registra en dicha bitácora.

**RN-12.11** Al ejecutar la acción, el Ticket deja de estar bloqueado y vuelve a quedar disponible para su edición conforme a las reglas ya existentes.

### Criterios de Aceptación

**CA-12.2.1 — Acción visible únicamente en Ing. en Traslado**
Dado que el Ticket está en Estatus "Ing. en Traslado" y el usuario cuenta con el permiso especial dedicado
Cuando el usuario consulta el Ticket
Entonces la acción "Regresar a Proceso" está visible y disponible para ejecutarse.

**CA-12.2.2 — Acción no visible en otro estatus**
Dado que el Ticket no se encuentra en Estatus "Ing. en Traslado"
Cuando el usuario lo consulta
Entonces la acción "Regresar a Proceso" no está disponible.

**CA-12.2.3 — Reverso exitoso y reflejo en ServicioCliente**
Dado un Ticket en Estatus "Ing. en Traslado" y un usuario con el permiso especial
Cuando ejecuta la acción "Regresar a Proceso"
Entonces el Ticket transiciona a Estatus "Proceso" y queda registrado en su bitácora de estatus, y el Estatus de la petición del cliente relacionada regresa al que tenía antes de "Ing. en Traslado", quedando registrado en su propia bitácora.

**CA-12.2.4 — Edición restablecida**
Dado un Ticket que acaba de regresar a Estatus "Proceso" mediante esta acción
Cuando un usuario intenta editarlo
Entonces el sistema permite la edición conforme a las reglas ya existentes para un Ticket en Proceso.

---

**Regla transversal:**
Este RF depende de RF-11 (alta del Estado "Ing. en Traslado"), RF-04 (Fecha Inicio/Fecha Fin de bitácoras) y RF-06 (bitácora de estatus de la petición del cliente) de este documento. El permiso especial de RN-12.2/RN-12.8 es exclusivo de estas dos acciones y no se generaliza a ninguna otra funcionalidad del Ticket. Queda fuera de alcance de este RF definir si un bloqueo de edición y acciones equivalentes deben existir también para la Solicitud de Servicio.

---

# RF-13 — Alta del Grupo de Estados y del Estado "Espera información"

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Alta         |
| Estado         | Definición   |
| Dependencias   | RF-01, RF-02 de este documento |

## Objetivo

Registrar el estado de negocio "Espera información" como dato administrado en el catálogo de Grupos de Estados (RF-01) y en el catálogo de Estados (RF-02), como prerrequisito de la transición del Ticket descrita en RF-14.

## Descripción

"Espera información" representa que el Ticket quedó detenido en espera de información adicional (por ejemplo, del cliente o de un tercero) necesaria para continuar su atención, situación en la que el Ticket no debe recibir edición ni transicionar por ninguna otra vía hasta que dicha información se reciba. Este RF cubre exclusivamente el **alta de datos**: registrar "Espera información" como un Grupo de Estados y como un Estado, conforme a las reglas de RF-01 y RF-02, dejando su Nombre disponible para ser reutilizado tanto por el Ticket como por la petición del cliente (ServicioCliente), ya que el catálogo de Estados es transversal.

El **uso real de este Estado** —la transición del Ticket y su reflejo en el Estatus de ServicioCliente— se documenta en RF-14.

---

## US-13.1 — Alta del Grupo de Estados y del Estado "Espera información"

Como analista de negocio, quiero que el estado "Espera información" quede registrado en el catálogo de Grupos de Estados y en el catálogo de Estados, para que el Ticket y la petición del cliente (ServicioCliente) puedan transicionar a él sin depender de una definición fija en código.

### Reglas de negocio

**RN-13.1** Debe existir un registro Activo en el catálogo de Grupos de Estados (RF-01) que represente el hecho de negocio de espera de información, previo al alta del Estado.

**RN-13.2** Debe existir un registro Activo en el catálogo de Estados (RF-02) con Nombre "Espera información", asociado al Grupo de Estados de RN-13.1, con su Mensaje corto y Descripción capturados conforme a las reglas de RF-02.

**RN-13.3** No podrá existir más de un Estado Activo con Nombre "Espera información" en el catálogo, conforme a la regla de unicidad de RF-02.

**RN-13.4** El mismo Estado "Espera información" dado de alta por este RF es el que consumen tanto el Ticket como la petición del cliente (ServicioCliente) en RF-14, sin duplicar el alta por cada proceso.

### Criterios de Aceptación

**CA-13.1.1 — Alta del Grupo de Estados**
Dado que no existe un Grupo de Estados que represente la espera de información
Cuando el administrador lo registra conforme a RF-01 (US-1.1)
Entonces el grupo queda disponible, Activo, para asociarse al Estado "Espera información".

**CA-13.1.2 — Alta del Estado**
Dado que existe el Grupo de Estados de CA-13.1.1, Activo
Cuando el administrador registra el Estado "Espera información" asociándolo a ese grupo, capturando Clave, Descripción y Mensaje corto conforme a RF-02 (US-2.1)
Entonces el sistema crea el Estado como Activo y disponible para su uso por el Ticket y por ServicioCliente.

---

**Regla transversal:**
El Estado "Espera información" registrado por este RF es prerrequisito de la transición funcional descrita en RF-14; no modifica el alcance de RF-01 ni de RF-02, a cuyas reglas de alta, unicidad y ciclo de vida (cancelación/reactivación) queda sujeto como cualquier otro registro de dichos catálogos. Es independiente del Estado "Ing. en Traslado" (RF-11): ambos son Estados distintos del mismo catálogo transversal.

---

# RF-14 — Transición del Ticket a "Espera información" y su reverso a "En Proceso"

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Alta         |
| Estado         | Definición   |
| Dependencias   | RF-04, RF-06, RF-13 de este documento |

## Objetivo

Incorporar al Ticket la acción "Espera información", protegida por un permiso especial propio y disponible únicamente cuando el Ticket se encuentra en Estatus "Proceso", que transiciona el Ticket y refleja el mismo movimiento en el Estatus y la bitácora de la petición del cliente (ServicioCliente) relacionada, bloqueando la edición del Ticket mientras permanezca en dicho Estatus; y la acción de reverso a "En Proceso", con el mismo alcance de trazabilidad, que libera nuevamente la edición del Ticket.

## Descripción

Hoy el Ticket no cuenta con una forma de indicar que quedó detenido en espera de información adicional necesaria para continuar su atención. Este RF agrega dos acciones simétricas sobre el Ticket, equivalentes en mecánica a las de RF-12 mediante un permiso especial propio y distinto:

1. **Espera información**: disponible únicamente cuando el Ticket está en Estatus "Proceso" y el usuario cuenta con un permiso especial dedicado a esta acción, distinto del permiso especial de "Ing. en Traslado" (RF-12). Al ejecutarse, transiciona el Ticket al Estado "Espera información" (RF-13), genera el registro correspondiente en la bitácora de estatus del Ticket, y refleja el mismo movimiento en el Estatus de la petición del cliente (ServicioCliente) relacionada y en su propia bitácora de estatus. Mientras el Ticket permanece en este Estatus, queda bloqueado para cualquier edición o modificación.

2. **Regresar a Proceso**: disponible únicamente cuando el Ticket está en Estatus "Espera información" y el usuario cuenta con el mismo permiso especial de esta acción. Al ejecutarse, regresa el Ticket a Estatus "Proceso", genera el registro correspondiente en la bitácora de estatus del Ticket, y refleja el mismo movimiento en el Estatus de la petición del cliente (ServicioCliente) relacionada —regresándolo al Estatus que tenía inmediatamente antes de la transición a "Espera información", tomado de su propia bitácora— y en su bitácora de estatus. Al ejecutarse, el Ticket vuelve a quedar disponible para su edición.

Ambas bitácoras (Fecha Inicio/Fecha Fin) siguen la regla transversal de RF-04.

---

## US-14.1 — Transición del Ticket a "Espera información"

Como responsable del Ticket, quiero marcarlo como "Espera información" mientras aguardo datos adicionales necesarios para continuar su atención, para que el Ticket quede protegido de modificaciones y su estatus refleje correctamente dicha espera, tanto en el Ticket como en la petición del cliente relacionada.

### Reglas de negocio

**RN-14.1** La acción "Espera información" solo estará disponible cuando el Ticket se encuentre en Estatus "Proceso".

**RN-14.2** Solo un usuario con el permiso especial dedicado a esta acción podrá ver y ejecutar "Espera información"; este permiso es distinto e independiente del permiso especial de "Ing. en Traslado" (RF-12).

**RN-14.3** Al ejecutar la acción, el Ticket transiciona a Estatus "Espera información" (RF-13), y dicho movimiento se registra en la bitácora de estatus del Ticket.

**RN-14.4** Al ejecutar la acción, el Estatus de la petición del cliente (ServicioCliente) relacionada se actualiza a "Espera información" (el mismo Estado de RF-13), y dicho movimiento se registra en su bitácora de estatus.

**RN-14.5** Mientras el Ticket se encuentre en Estatus "Espera información", queda bloqueado para cualquier edición o modificación de sus campos; la única operación disponible sobre el Ticket es la acción de reverso a "En Proceso" (US-14.2).

**RN-14.6** La acción "Espera información" no estará disponible si el Ticket no se encuentra en Estatus "Proceso", ni para usuarios sin el permiso especial de RN-14.2.

### Criterios de Aceptación

**CA-14.1.1 — Acción visible y disponible**
Dado que el Ticket está en Estatus "Proceso" y el usuario cuenta con el permiso especial dedicado a "Espera información"
Cuando el usuario consulta el Ticket
Entonces la acción "Espera información" está visible y disponible para ejecutarse.

**CA-14.1.2 — Acción no visible por estatus inválido**
Dado que el Ticket no se encuentra en Estatus "Proceso"
Cuando el usuario consulta el Ticket
Entonces la acción "Espera información" no está disponible, sin importar el permiso del usuario.

**CA-14.1.3 — Acción no visible por falta de permiso**
Dado que el usuario no cuenta con el permiso especial dedicado a esta acción
Cuando consulta un Ticket en Estatus "Proceso"
Entonces la acción "Espera información" no está disponible, aun cuando dicho usuario cuente con el permiso especial de "Ing. en Traslado".

**CA-14.1.4 — Transición exitosa y reflejo en ServicioCliente**
Dado que el Ticket está en Estatus "Proceso" y el usuario cuenta con el permiso especial de esta acción
Cuando ejecuta la acción "Espera información"
Entonces el Ticket transiciona a Estatus "Espera información", queda registrado en su bitácora de estatus, y el Estatus de la petición del cliente relacionada se actualiza al mismo Estado y queda registrado en su propia bitácora.

**CA-14.1.5 — Bloqueo de edición**
Dado un Ticket en Estatus "Espera información"
Cuando cualquier usuario intenta editar o modificar alguno de sus campos
Entonces el sistema impide la operación, sin importar el permiso del usuario.

---

## US-14.2 — Reverso del Ticket a "En Proceso"

Como responsable del Ticket, quiero regresarlo a "En Proceso" al recibir la información esperada, para retomar su edición y continuar atendiéndolo, reflejando correctamente el cambio tanto en el Ticket como en la petición del cliente relacionada.

### Reglas de negocio

**RN-14.7** La acción "Regresar a Proceso" solo estará disponible cuando el Ticket se encuentre en Estatus "Espera información".

**RN-14.8** Solo un usuario con el mismo permiso especial de RN-14.2 podrá ver y ejecutar "Regresar a Proceso".

**RN-14.9** Al ejecutar la acción, el Ticket transiciona a Estatus "Proceso", y dicho movimiento se registra en la bitácora de estatus del Ticket.

**RN-14.10** Al ejecutar la acción, el Estatus de la petición del cliente (ServicioCliente) relacionada regresa al Estatus que tenía inmediatamente antes de la transición a "Espera información" (RN-14.4), tomado de su propia bitácora de estatus, y dicho movimiento se registra en dicha bitácora.

**RN-14.11** Al ejecutar la acción, el Ticket deja de estar bloqueado y vuelve a quedar disponible para su edición conforme a las reglas ya existentes.

### Criterios de Aceptación

**CA-14.2.1 — Acción visible únicamente en Espera información**
Dado que el Ticket está en Estatus "Espera información" y el usuario cuenta con el permiso especial de esta acción
Cuando el usuario consulta el Ticket
Entonces la acción "Regresar a Proceso" está visible y disponible para ejecutarse.

**CA-14.2.2 — Acción no visible en otro estatus**
Dado que el Ticket no se encuentra en Estatus "Espera información"
Cuando el usuario lo consulta
Entonces la acción "Regresar a Proceso" no está disponible.

**CA-14.2.3 — Reverso exitoso y reflejo en ServicioCliente**
Dado un Ticket en Estatus "Espera información" y un usuario con el permiso especial de esta acción
Cuando ejecuta la acción "Regresar a Proceso"
Entonces el Ticket transiciona a Estatus "Proceso" y queda registrado en su bitácora de estatus, y el Estatus de la petición del cliente relacionada regresa al que tenía antes de "Espera información", quedando registrado en su propia bitácora.

**CA-14.2.4 — Edición restablecida**
Dado un Ticket que acaba de regresar a Estatus "Proceso" mediante esta acción
Cuando un usuario intenta editarlo
Entonces el sistema permite la edición conforme a las reglas ya existentes para un Ticket en Proceso.

---

**Regla transversal:**
Este RF depende de RF-13 (alta del Estado "Espera información"), RF-04 (Fecha Inicio/Fecha Fin de bitácoras) y RF-06 (bitácora de estatus de la petición del cliente) de este documento. El permiso especial de RN-14.2/RN-14.8 es exclusivo de estas dos acciones, distinto e independiente del permiso especial de "Ing. en Traslado" (RF-12), y no se generaliza a ninguna otra funcionalidad del Ticket. Es mecánicamente equivalente a RF-12, pero ambos Estados y ambos permisos son independientes entre sí. Queda fuera de alcance de este RF definir si un bloqueo de edición y acciones equivalentes deben existir también para la Solicitud de Servicio.

---

# RF-15 — Alta del Grupo de Estados y del Estado "En Validación"

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Alta         |
| Estado         | Definición   |
| Dependencias   | RF-01, RF-02 de este documento |

## Objetivo

Registrar el estado de negocio "En Validación" como dato administrado en el catálogo de Grupos de Estados (RF-01) y en el catálogo de Estados (RF-02), como prerrequisito de la transición del Ticket descrita en RF-16.

## Descripción

"En Validación" representa que el Ticket fue cerrado con un Tipo de Servicio Interno que exige la confirmación del usuario que reporta antes de darlo por concluido de forma definitiva. Este RF cubre exclusivamente el **alta de datos**: registrar "En Validación" como un Grupo de Estados y como un Estado, conforme a las reglas de RF-01 y RF-02, dejando su Nombre disponible para ser reutilizado tanto por el Ticket como por la petición del cliente (ServicioCliente), ya que el catálogo de Estados es transversal.

El **uso real de este Estado** —la transición automática del Ticket al cerrarse y su reflejo en el Estatus de ServicioCliente— se documenta en RF-16.

---

## US-15.1 — Alta del Grupo de Estados y del Estado "En Validación"

Como analista de negocio, quiero que el estado "En Validación" quede registrado en el catálogo de Grupos de Estados y en el catálogo de Estados, para que el Ticket y la petición del cliente (ServicioCliente) puedan transicionar a él sin depender de una definición fija en código.

### Reglas de negocio

**RN-15.1** Debe existir un registro Activo en el catálogo de Grupos de Estados (RF-01) que represente el hecho de negocio de validación del servicio por parte del usuario que reporta, previo al alta del Estado.

**RN-15.2** Debe existir un registro Activo en el catálogo de Estados (RF-02) con Nombre "En Validación", asociado al Grupo de Estados de RN-15.1, con su Mensaje corto y Descripción capturados conforme a las reglas de RF-02.

**RN-15.3** No podrá existir más de un Estado Activo con Nombre "En Validación" en el catálogo, conforme a la regla de unicidad de RF-02.

**RN-15.4** El mismo Estado "En Validación" dado de alta por este RF es el que consumen tanto el Ticket como la petición del cliente (ServicioCliente) en RF-16, sin duplicar el alta por cada proceso.

### Criterios de Aceptación

**CA-15.1.1 — Alta del Grupo de Estados**
Dado que no existe un Grupo de Estados que represente la validación del servicio por parte del usuario que reporta
Cuando el administrador lo registra conforme a RF-01 (US-1.1)
Entonces el grupo queda disponible, Activo, para asociarse al Estado "En Validación".

**CA-15.1.2 — Alta del Estado**
Dado que existe el Grupo de Estados de CA-15.1.1, Activo
Cuando el administrador registra el Estado "En Validación" asociándolo a ese grupo, capturando Clave, Descripción y Mensaje corto conforme a RF-02 (US-2.1)
Entonces el sistema crea el Estado como Activo y disponible para su uso por el Ticket y por ServicioCliente.

---

**Regla transversal:**
El Estado "En Validación" registrado por este RF es prerrequisito de la transición funcional descrita en RF-16; no modifica el alcance de RF-01 ni de RF-02, a cuyas reglas de alta, unicidad y ciclo de vida (cancelación/reactivación) queda sujeto como cualquier otro registro de dichos catálogos. Es independiente de los Estados "Ing. en Traslado" (RF-11) y "Espera información" (RF-13): son tres Estados distintos del mismo catálogo transversal.

---

# RF-16 — Transición del Ticket a "En Validación" al cerrarse un servicio que la requiere

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Alta         |
| Estado         | Definición   |
| Dependencias   | RF-03, RF-04, RF-06, RF-15 de este documento |

## Objetivo

Que, al ejecutarse la acción de cerrar el Ticket, el sistema evalúe si el Tipo de Servicio Interno (TipoServicioComputo) definido en el cierre requiere validación conforme a la marca de RF-03, y en ese caso el Ticket transicione a Estatus "En Validación" (RF-15) en lugar de cerrarse, dejando dicho movimiento registrado en la bitácora del Ticket y reflejado en el Estatus y la bitácora de la petición del cliente (ServicioCliente) relacionada, para que el usuario que reporta pueda determinar si el servicio fue válido o no.

## Descripción

Hoy, al cerrar un Ticket, este pasa directamente a su Estatus de cierre sin considerar si el Tipo de Servicio Interno seleccionado exige una confirmación adicional. Este RF conecta la marca "Requiere Validación" incorporada al catálogo de Servicios de Tickets (RF-03) con la acción de cierre ya existente del Ticket:

- Si el Tipo de Servicio Interno definido en el cierre **no** requiere validación (marca en No), el Ticket se cierra normalmente, sin cambios respecto al comportamiento actual.
- Si el Tipo de Servicio Interno definido en el cierre **sí** requiere validación (marca en Sí, conforme a RF-03), el Ticket **no** se cierra: en su lugar, transiciona a Estatus "En Validación" (RF-15), habilitando que el usuario que reporta determine posteriormente si el servicio fue válido o no.

La acción mediante la cual el usuario que reporta resuelve dicha validación (Válido / No Válido), así como el Estatus resultante de cada resolución, se documentan en un requerimiento independiente fuera de este documento; este RF cubre únicamente la transición de entrada a "En Validación" y su trazabilidad. El comportamiento ante el cumplimiento del "Tiempo de Expiración de Validación (Horas)" de RF-03 sin que el usuario que reporta haya resuelto la validación se documenta en RF-17 (Job que finaliza automáticamente los Tickets con plazo vencido).

Mientras el Ticket permanece en Estatus "En Validación", queda bloqueado para cualquier edición o modificación, conforme al mismo criterio ya aplicado a "Ing. en Traslado" (RF-12) y "Espera información" (RF-14).

---

## US-16.1 — Transición automática del Ticket a "En Validación" al cerrarse

Como analista de negocio, quiero que el Ticket transicione automáticamente a "En Validación" al cerrarse con un Tipo de Servicio Interno que lo requiera, para asegurar que ningún servicio sujeto a validación se dé por concluido sin la confirmación del usuario que reporta.

### Reglas de negocio

**RN-16.1** Al ejecutarse la acción de cerrar el Ticket, el sistema debe evaluar la marca "Requiere Validación" (RF-03) del Tipo de Servicio Interno definido en el cierre.

**RN-16.2** Si el Tipo de Servicio Interno definido en el cierre tiene "Requiere Validación" = No, el Ticket se cierra conforme al comportamiento ya existente, sin transicionar a "En Validación".

**RN-16.3** Si el Tipo de Servicio Interno definido en el cierre tiene "Requiere Validación" = Sí, el Ticket no se cierra: transiciona a Estatus "En Validación" (RF-15) en lugar del Estatus de cierre, y dicho movimiento se registra en la bitácora de estatus del Ticket.

**RN-16.4** Al transicionar el Ticket a "En Validación" conforme a RN-16.3, el Estatus de la petición del cliente (ServicioCliente) relacionada se actualiza a "En Validación" (el mismo Estado de RF-15), y dicho movimiento se registra en su bitácora de estatus.

**RN-16.5** Mientras el Ticket se encuentre en Estatus "En Validación", queda bloqueado para cualquier edición o modificación de sus campos, conforme al mismo criterio de bloqueo aplicado en RF-12 y RF-14.

**RN-16.6** Esta regla no define la acción de resolución de la validación (Válido / No Válido) ni el Estatus resultante de cada caso; dicha resolución se documentará en un requerimiento independiente, fuera de este documento.

**RN-16.7** El Ticket incorpora un campo propio "Fecha de Inicio de Validación", independiente de su bitácora de estatus, que se captura automáticamente al transicionar a "En Validación" conforme a RN-16.3, sin capturarse manualmente. Su valor coincide con la Fecha Inicio del registro de bitácora de estatus generado por dicha transición (regla transversal de Fecha Inicio/Fecha Fin de RF-04), pero se mantiene como un campo propio del Ticket para que el Job de RF-17 pueda consultarlo directamente, sin depender de la bitácora.

### Criterios de Aceptación

**CA-16.1.1 — Cierre normal sin validación requerida**
Dado que el Tipo de Servicio Interno definido en el cierre del Ticket tiene "Requiere Validación" = No
Cuando se ejecuta la acción de cerrar el Ticket
Entonces el Ticket se cierra conforme al comportamiento ya existente, sin transicionar a "En Validación".

**CA-16.1.2 — Transición a En Validación**
Dado que el Tipo de Servicio Interno definido en el cierre del Ticket tiene "Requiere Validación" = Sí
Cuando se ejecuta la acción de cerrar el Ticket
Entonces el Ticket no se cierra y transiciona a Estatus "En Validación", quedando registrado en su bitácora de estatus.

**CA-16.1.3 — Reflejo en ServicioCliente**
Dado que el Ticket transiciona a "En Validación" conforme a CA-16.1.2
Cuando dicha transición ocurre
Entonces el Estatus de la petición del cliente relacionada se actualiza al mismo Estado "En Validación" y queda registrado en su propia bitácora.

**CA-16.1.4 — Bloqueo de edición**
Dado un Ticket en Estatus "En Validación"
Cuando cualquier usuario intenta editar o modificar alguno de sus campos
Entonces el sistema impide la operación.

**CA-16.1.5 — Fecha de Inicio de Validación**
Dado un Ticket que transicionó a "En Validación" conforme a CA-16.1.2
Cuando se consulta el campo Fecha de Inicio de Validación del Ticket
Entonces contiene la fecha y hora de dicha transición, sin haberse capturado manualmente, y coincide con la Fecha Inicio del registro de bitácora de estatus generado por la misma transición.

---

**Regla transversal:**
Este RF depende de RF-15 (alta del Estado "En Validación"), RF-03 (marca "Requiere Validación" en el catálogo de Servicios de Tickets), RF-04 (Fecha Inicio/Fecha Fin de bitácoras) y RF-06 (bitácora de estatus de la petición del cliente) de este documento. Queda fuera de alcance de este RF la acción de resolución de la validación (Válido/No Válido) y su Estatus resultante, documentada en un requerimiento independiente; el comportamiento ante el cumplimiento del tiempo de expiración de RF-03 se documenta en RF-17 (Job que finaliza automáticamente los Tickets con plazo vencido), el cual depende de la Fecha de Inicio de Validación de RN-16.7. Queda igualmente fuera de alcance definir si esta transición y su bloqueo deben existir también para la Solicitud de Servicio.

---

# RF-17 — Job para finalizar Tickets con plazo de validación vencido

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Alta         |
| Estado         | Definición   |
| Dependencias   | RF-03, RF-04, RF-06, RF-15, RF-16 de este documento |

## Objetivo

Ejecutar, mediante una Tarea Programada (Job) que corre cada hora dentro del horario laboral, la finalización automática de los Tickets en Estatus "En Validación" cuyo plazo de validación —contabilizado únicamente en horas dentro del horario laboral— ya venció, tratando la falta de respuesta del usuario que reporta como una validación implícita "Válido", y dejando dicho movimiento reflejado en la bitácora del Ticket, el Estatus de la petición del cliente (ServicioCliente) relacionada y su bitácora.

## Descripción

RF-16 estableció que un Ticket cerrado con un Tipo de Servicio Interno que requiere validación (RF-03) transiciona a Estatus "En Validación" en lugar de cerrarse, registrando su Fecha de Inicio de Validación (RN-16.7). La resolución manual de dicha validación (Válido / No Válido) por parte del usuario que reporta se documenta en un requerimiento independiente, fuera de este documento.

Este RF cubre el caso en que el usuario que reporta no resuelve la validación dentro del plazo definido por el Tipo de Servicio Interno (RF-03): el sistema debe finalizar automáticamente el Ticket, tratando la ausencia de respuesta como una aceptación implícita del servicio (equivalente a un resultado "Válido").

El usuario que reporta solo puede validar el servicio dentro del horario laboral, por lo que el Tiempo de Expiración de Validación en Horas (RF-03) debe contabilizarse **únicamente con horas dentro del horario laboral** (RN-17.1), y no como horas de reloj corridas. Las horas fuera de dicho horario —noches, domingos, y cualquier lapso fuera de las ventanas de lunes a sábado— no cuentan para el cálculo del plazo.

Por ejemplo: un Ticket que entra en validación un sábado a las 13:00 con un Tiempo de Expiración de Validación de 5 horas acumula únicamente 1 hora laboral ese mismo sábado (de 13:00 a 14:00, cierre del horario laboral de sábado); las 4 horas restantes se acumulan hasta el siguiente periodo laboral, el lunes a partir de las 9:00, por lo que su plazo se cumple el lunes a las 13:00, y no el mismo sábado a las 18:00, como ocurriría contando horas de reloj corridas.

Para ello, se ejecuta cada hora una Tarea Programada (Job) que:

1. Solo corre dentro del horario laboral definido: de lunes a viernes de 9:00 a 18:00 horas, y sábados de 9:00 a 14:00 horas. Fuera de dicho horario, incluyendo los domingos, el Job no se ejecuta.
2. En cada ejecución, obtiene los Tickets en Estatus "En Validación" cuyas horas laborales acumuladas desde su Fecha de Inicio de Validación (RN-16.7) —contando exclusivamente horas dentro del horario laboral (RN-17.1)— sean mayores o iguales al Tiempo de Expiración de Validación en Horas (RF-03) del Tipo de Servicio Interno definido en el cierre.
3. Para cada Ticket con el plazo vencido, lo finaliza: lo transiciona a Estatus "Atendido" (el mismo Estatus de cierre que habría recibido de no requerir validación), registra dicho movimiento en su bitácora de estatus, y refleja el mismo movimiento en el Estatus de la petición del cliente (ServicioCliente) relacionada y en su propia bitácora de estatus.

Los Tickets en "En Validación" cuyo plazo, contado en horas laborales, aún no vence al momento de la ejecución permanecen sin cambios hasta la siguiente corrida del Job.

---

## US-17.1 — Ejecución del Job dentro del horario laboral

Como analista de negocio, quiero que el Job de finalización de validaciones se ejecute únicamente dentro del horario laboral definido, para que los Tickets no se finalicen fuera de la operación normal del CAU.

### Reglas de negocio

**RN-17.1** El Job se ejecuta cada hora, únicamente de lunes a viernes entre las 9:00 y las 18:00 horas, y los sábados entre las 9:00 y las 14:00 horas.

**RN-17.2** El Job no se ejecuta los domingos, ni en ningún horario fuera de las ventanas definidas en RN-17.1.

### Criterios de Aceptación

**CA-17.1.1 — Ejecución en horario laboral entre semana**
Dado que es un día de lunes a viernes y la hora actual se encuentra entre las 9:00 y las 18:00
Cuando corresponde la ejecución horaria del Job
Entonces el Job se ejecuta.

**CA-17.1.2 — Ejecución en horario laboral de sábado**
Dado que es sábado y la hora actual se encuentra entre las 9:00 y las 14:00
Cuando corresponde la ejecución horaria del Job
Entonces el Job se ejecuta.

**CA-17.1.3 — Sin ejecución fuera de horario laboral**
Dado que la hora actual se encuentra fuera de las ventanas de RN-17.1 (por ejemplo, antes de las 9:00, después de las 18:00 entre semana, después de las 14:00 en sábado, o cualquier hora en domingo)
Cuando correspondería la ejecución horaria del Job
Entonces el Job no se ejecuta.

---

## US-17.2 — Finalización automática de Tickets con plazo vencido

Como analista de negocio, quiero que el Job finalice automáticamente los Tickets en "En Validación" cuyo plazo de validación venció, para que ningún Ticket quede indefinidamente a la espera de una confirmación que no llegó.

### Reglas de negocio

**RN-17.3** En cada ejecución, el Job obtiene los Tickets en Estatus "En Validación".

**RN-17.4** Para cada Ticket obtenido, el Job calcula las horas laborales acumuladas desde su Fecha de Inicio de Validación (RN-16.7) hasta el momento de la ejecución, contando exclusivamente las horas comprendidas dentro de las ventanas de horario laboral de RN-17.1 (incluyendo fracciones de hora dentro de dichas ventanas) y excluyendo por completo las horas fuera de ellas, sin importar cuántos días naturales, incluidos domingos, transcurran entre ambos momentos.

**RN-17.5** Un Ticket se considera con el plazo vencido cuando las horas laborales acumuladas conforme a RN-17.4 son mayores o iguales al Tiempo de Expiración de Validación en Horas (RF-03) del Tipo de Servicio Interno definido en el cierre.

**RN-17.6** Todo Ticket con el plazo vencido conforme a RN-17.5 transiciona a Estatus "Atendido" (el mismo Estatus de cierre que habría recibido de no requerir validación), tratando la falta de resolución del usuario que reporta dentro del plazo como una validación implícita "Válido".

**RN-17.7** Toda transición ejecutada por el Job conforme a RN-17.6 se registra en la bitácora de estatus del Ticket.

**RN-17.8** Toda transición ejecutada por el Job conforme a RN-17.6 debe reflejarse en el Estatus de la petición del cliente (ServicioCliente) relacionada, mediante el mismo mecanismo que ya sincroniza dicho Estatus cuando el Ticket se cierra normalmente, y dicho movimiento se registra en su bitácora de estatus.

**RN-17.9** Un Ticket en "En Validación" cuyo plazo aún no está vencido conforme a RN-17.5 no es modificado por el Job.

### Criterios de Aceptación

**CA-17.2.1 — Finalización de Ticket vencido**
Dado un Ticket en Estatus "En Validación" cuyas horas laborales acumuladas desde su Fecha de Inicio de Validación (RN-17.4) ya alcanzan el Tiempo de Expiración de Validación en Horas del Tipo de Servicio Interno definido en el cierre
Cuando el Job se ejecuta
Entonces el Ticket transiciona a Estatus "Atendido", quedando registrado en su bitácora de estatus.

**CA-17.2.2 — Reflejo en ServicioCliente**
Dado un Ticket finalizado por el Job conforme a CA-17.2.1
Cuando dicha finalización ocurre
Entonces el Estatus de la petición del cliente relacionada se actualiza conforme al cierre del Ticket y queda registrado en su propia bitácora.

**CA-17.2.3 — Ticket sin plazo vencido no se modifica**
Dado un Ticket en Estatus "En Validación" cuyas horas laborales acumuladas desde su Fecha de Inicio de Validación (RN-17.4) aún no alcanzan el Tiempo de Expiración de Validación en Horas correspondiente
Cuando el Job se ejecuta
Entonces dicho Ticket permanece sin cambios en Estatus "En Validación".

**CA-17.2.4 — Ejecución masiva**
Dado que existen varios Tickets en Estatus "En Validación" con el plazo vencido al momento de ejecutarse el Job
Cuando el Job se ejecuta
Entonces todos ellos son finalizados conforme a CA-17.2.1 y CA-17.2.2 en la misma ejecución.

**CA-17.2.5 — Plazo que abarca un fin de semana**
Dado un Ticket cuya Fecha de Inicio de Validación es un sábado a las 13:00 y cuyo Tipo de Servicio Interno tiene un Tiempo de Expiración de Validación de 5 horas
Cuando el Job se ejecuta en cualquier momento entre el sábado a las 14:00 y el lunes antes de las 13:00
Entonces el Ticket permanece sin cambios en "En Validación", pues solo ha acumulado 1 hora laboral (sábado de 13:00 a 14:00); su plazo se cumple hasta el lunes a las 13:00, al completar las 4 horas laborales restantes a partir de las 9:00 de ese lunes.

**CA-17.2.6 — Cumplimiento del plazo tras el fin de semana**
Dado el mismo Ticket de CA-17.2.5
Cuando el Job se ejecuta el lunes a las 13:00 o después
Entonces el Ticket transiciona a Estatus "Atendido", conforme a CA-17.2.1.

---

**Regla transversal:**
Este RF depende de RF-03 (Tiempo de Expiración de Validación), RF-04 (Fecha Inicio/Fecha Fin de bitácoras), RF-06 (bitácora de estatus de la petición del cliente), RF-15 (alta del Estado "En Validación") y RF-16 (transición a "En Validación" y Fecha de Inicio de Validación, RN-16.7) de este documento. La finalización automática de este Job trata siempre la falta de respuesta como una validación implícita "Válido"; no aplica cuando el usuario que reporta resuelve la validación como "No Válido" antes del vencimiento, caso cubierto por el requerimiento independiente referenciado en RF-16. Queda fuera de alcance de este RF definir un mecanismo equivalente para la Solicitud de Servicio.

---

# RF-18 — Alta del Grupo de Estados y del Estado "Autorización Financiera"

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Alta         |
| Estado         | Definición   |
| Dependencias   | RF-01, RF-02 de este documento |

## Objetivo

Registrar el estado de negocio "Autorización Financiera" como dato administrado en el catálogo de Grupos de Estados (RF-01) y en el catálogo de Estados (RF-02), como prerrequisito de la transición del Ticket descrita en RF-19.

## Descripción

"Autorización Financiera" representa que el Ticket quedó a la espera de la resolución de la autorización genérica de compras registradas en sus Diagnósticos. Este RF cubre exclusivamente el **alta de datos**: registrar "Autorización Financiera" como un Grupo de Estados y como un Estado, conforme a las reglas de RF-01 y RF-02, dejando su Nombre disponible para ser reutilizado tanto por el Ticket como por la petición del cliente (ServicioCliente), ya que el catálogo de Estados es transversal.

El **uso real de este Estado** —la transición del Ticket al solicitar la autorización y su reflejo en el Estatus de ServicioCliente— se documenta en RF-19. El Estatus "Autorización Rechazada", utilizado por RF-19 para el caso de rechazo, ya existe en el sistema y se reutiliza sin necesidad de alta adicional.

---

## US-18.1 — Alta del Grupo de Estados y del Estado "Autorización Financiera"

Como analista de negocio, quiero que el estado "Autorización Financiera" quede registrado en el catálogo de Grupos de Estados y en el catálogo de Estados, para que el Ticket y la petición del cliente (ServicioCliente) puedan transicionar a él sin depender de una definición fija en código.

### Reglas de negocio

**RN-18.1** Debe existir un registro Activo en el catálogo de Grupos de Estados (RF-01) que represente el hecho de negocio de espera de resolución de una autorización financiera, previo al alta del Estado.

**RN-18.2** Debe existir un registro Activo en el catálogo de Estados (RF-02) con Nombre "Autorización Financiera", asociado al Grupo de Estados de RN-18.1, con su Mensaje corto y Descripción capturados conforme a las reglas de RF-02.

**RN-18.3** No podrá existir más de un Estado Activo con Nombre "Autorización Financiera" en el catálogo, conforme a la regla de unicidad de RF-02.

**RN-18.4** El mismo Estado "Autorización Financiera" dado de alta por este RF es el que consumen tanto el Ticket como la petición del cliente (ServicioCliente) en RF-19, sin duplicar el alta por cada proceso.

### Criterios de Aceptación

**CA-18.1.1 — Alta del Grupo de Estados**
Dado que no existe un Grupo de Estados que represente la espera de resolución de una autorización financiera
Cuando el administrador lo registra conforme a RF-01 (US-1.1)
Entonces el grupo queda disponible, Activo, para asociarse al Estado "Autorización Financiera".

**CA-18.1.2 — Alta del Estado**
Dado que existe el Grupo de Estados de CA-18.1.1, Activo
Cuando el administrador registra el Estado "Autorización Financiera" asociándolo a ese grupo, capturando Clave, Descripción y Mensaje corto conforme a RF-02 (US-2.1)
Entonces el sistema crea el Estado como Activo y disponible para su uso por el Ticket y por ServicioCliente.

---

**Regla transversal:**
El Estado "Autorización Financiera" registrado por este RF es prerrequisito de la transición funcional descrita en RF-19; no modifica el alcance de RF-01 ni de RF-02, a cuyas reglas de alta, unicidad y ciclo de vida (cancelación/reactivación) queda sujeto como cualquier otro registro de dichos catálogos. Es independiente de los Estados "Ing. en Traslado" (RF-11), "Espera información" (RF-13) y "En Validación" (RF-15).

---

# RF-19 — Autorización Financiera del Ticket a partir de compras registradas en sus Diagnósticos

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Alta         |
| Estado         | Definición   |
| Dependencias   | RF-01, RF-02, RF-04, RF-06, RF-18 de este documento |

## Objetivo

Habilitar, desde el Ticket, la solicitud de la autorización genérica de compras ("Autorización Financiera") hoy disponible únicamente desde cada Diagnóstico (ActivosDiagnosticos), exigiendo al menos una compra registrada en alguno de los Diagnósticos del Ticket; transicionar el Ticket a Estatus "Autorización Financiera" mientras se resuelve, bloqueando su edición; y reflejar automáticamente el resultado de dicha resolución (Autorizado → "En Proceso"; Rechazado → "Autorización Rechazada") en el Ticket, su bitácora, el Estatus de la petición del cliente (ServicioCliente) relacionada y su bitácora.

## Descripción

Hoy, la autorización genérica de compras registradas durante el diagnóstico del Ticket (conocida internamente como "Autorización Financiera") solo puede solicitarse desde cada Diagnóstico (ActivosDiagnosticos) de forma individual, exigiendo que ese Diagnóstico en particular tenga al menos una compra registrada. Este RF traslada la posibilidad de solicitar esa misma autorización genérica al nivel del Ticket: la acción para solicitarla debe también estar disponible directamente en el Ticket cuando exista al menos una compra registrada en **cualquiera** de sus Diagnósticos, sin importar en cuál de ellos se haya capturado.

Al ejecutarse desde el Ticket, éste transiciona a Estatus "Autorización Financiera" (RF-18), quedando bloqueado para cualquier edición o modificación mientras permanece en dicho Estatus, conforme al mismo criterio ya aplicado a "Ing. en Traslado" (RF-12), "Espera información" (RF-14) y "En Validación" (RF-16).

La resolución de la autorización (Autorizado / Rechazado) la ejecutan los autorizadores configurados mediante el mecanismo de autorización genérica ya existente en el sistema; este RF no modifica dicho mecanismo de resolución, sino que define lo que debe ocurrir en el Ticket como consecuencia de ella:

- **Autorizado**: el Ticket regresa automáticamente a Estatus "En Proceso", liberando su edición.
- **Rechazado**: el Ticket transiciona a Estatus "Autorización Rechazada" (estatus ya existente en el sistema, sin alta adicional); este Estatus es terminal para efectos de este RF, sin una acción de regreso definida.

En ambos casos, el movimiento se refleja en la bitácora del Ticket, en el Estatus de la petición del cliente (ServicioCliente) relacionada y en su propia bitácora de estatus.

El permiso especial que protege esta acción es el mismo ya utilizado hoy para solicitarla desde ActivosDiagnosticos; este RF no crea un permiso nuevo.

---

## US-19.1 — Solicitud de la Autorización Financiera desde el Ticket

Como analista del CAU, quiero poder solicitar la Autorización Financiera directamente desde el Ticket cuando exista al menos una compra registrada en cualquiera de sus Diagnósticos, para no depender de entrar a cada Diagnóstico individual para solicitarla.

### Reglas de negocio

**RN-19.1** La acción para solicitar la Autorización Financiera estará disponible en el Ticket cuando exista al menos una compra registrada en cualquiera de sus Diagnósticos activos (no cancelados), sin importar en cuál de ellos se haya registrado.

**RN-19.2** La acción solo estará disponible cuando el Ticket se encuentre en Estatus "Proceso".

**RN-19.3** Solo un usuario con el mismo permiso especial ya utilizado hoy para solicitar esta autorización desde ActivosDiagnosticos podrá ver y ejecutar la acción desde el Ticket; este RF no crea un permiso nuevo.

**RN-19.4** Al ejecutarse la acción, el Ticket transiciona a Estatus "Autorización Financiera" (RF-18), y dicho movimiento se registra en la bitácora de estatus del Ticket.

**RN-19.5** Al ejecutarse la acción, el Estatus de la petición del cliente (ServicioCliente) relacionada se actualiza a "Autorización Financiera" (el mismo Estado de RF-18), y dicho movimiento se registra en su bitácora de estatus.

**RN-19.6** Mientras el Ticket se encuentre en Estatus "Autorización Financiera", queda bloqueado para cualquier edición o modificación de sus campos.

**RN-19.7** Esta acción reutiliza el mismo mecanismo y el mismo tipo de autorización genérica ("Autorización Financiera") ya utilizado por ActivosDiagnosticos; no crea un tipo de autorización nuevo.

### Criterios de Aceptación

**CA-19.1.1 — Acción disponible con al menos una compra**
Dado un Ticket en Estatus "Proceso" con al menos una compra registrada en alguno de sus Diagnósticos activos, y un usuario con el permiso especial correspondiente
Cuando consulta el Ticket
Entonces la acción para solicitar la Autorización Financiera está visible y disponible.

**CA-19.1.2 — Acción no disponible sin compras registradas**
Dado un Ticket en Estatus "Proceso" sin ninguna compra registrada en sus Diagnósticos
Cuando lo consulta
Entonces la acción no está disponible.

**CA-19.1.3 — Acción no disponible fuera de Proceso**
Dado un Ticket que no se encuentra en Estatus "Proceso"
Cuando lo consulta
Entonces la acción no está disponible, sin importar si tiene compras registradas.

**CA-19.1.4 — Acción no disponible sin permiso**
Dado un usuario sin el permiso especial correspondiente
Cuando consulta un Ticket en Estatus "Proceso" con al menos una compra registrada
Entonces la acción no está disponible.

**CA-19.1.5 — Transición exitosa y reflejo en ServicioCliente**
Dado un Ticket en Estatus "Proceso" con al menos una compra registrada y un usuario con el permiso especial correspondiente
Cuando ejecuta la acción para solicitar la Autorización Financiera
Entonces el Ticket transiciona a Estatus "Autorización Financiera", queda registrado en su bitácora de estatus, y el Estatus de la petición del cliente relacionada se actualiza al mismo Estado y queda registrado en su propia bitácora.

**CA-19.1.6 — Bloqueo de edición**
Dado un Ticket en Estatus "Autorización Financiera"
Cuando cualquier usuario intenta editar o modificar alguno de sus campos
Entonces el sistema impide la operación.

---

## US-19.2 — Reflejo automático de la resolución de la Autorización Financiera en el Ticket

Como analista de negocio, quiero que la resolución de la Autorización Financiera (Autorizado o Rechazado) se refleje automáticamente en el Ticket y en la petición del cliente relacionada, para que ninguno de los dos quede desincronizado respecto al resultado de la autorización.

### Reglas de negocio

**RN-19.8** Cuando la Autorización Financiera vinculada al Ticket se resuelva como Autorizada, mediante el mecanismo de autorización genérica ya existente, el Ticket transiciona automáticamente a Estatus "En Proceso", y dicho movimiento se registra en su bitácora de estatus.

**RN-19.9** Al ejecutarse RN-19.8, el Estatus de la petición del cliente (ServicioCliente) relacionada regresa al Estatus que tenía inmediatamente antes de la transición a "Autorización Financiera" (RN-19.5), tomado de su propia bitácora de estatus, y dicho movimiento se registra en dicha bitácora.

**RN-19.10** Al ejecutarse RN-19.8, el Ticket deja de estar bloqueado y vuelve a quedar disponible para su edición conforme a las reglas ya existentes para un Ticket en Proceso.

**RN-19.11** Cuando la Autorización Financiera vinculada al Ticket se resuelva como Rechazada, mediante el mismo mecanismo, el Ticket transiciona a Estatus "Autorización Rechazada" (estatus ya existente en el sistema), y dicho movimiento se registra en su bitácora de estatus.

**RN-19.12** Al ejecutarse RN-19.11, el Estatus de la petición del cliente relacionada se actualiza a "Autorización Rechazada", y dicho movimiento se registra en su bitácora de estatus.

**RN-19.13** El Estatus "Autorización Rechazada" es terminal para efectos de este RF: no se define ninguna acción de regreso a "En Proceso" ni a ningún otro Estatus; su reapertura, si llegara a requerirse, es un requerimiento independiente fuera de este documento.

### Criterios de Aceptación

**CA-19.2.1 — Autorización aprobada**
Dado un Ticket en Estatus "Autorización Financiera" cuya autorización es resuelta como Autorizada
Cuando dicha resolución ocurre
Entonces el Ticket transiciona a Estatus "En Proceso", queda registrado en su bitácora de estatus, y el Estatus de la petición del cliente relacionada regresa al que tenía antes de "Autorización Financiera", quedando registrado en su propia bitácora.

**CA-19.2.2 — Autorización rechazada**
Dado un Ticket en Estatus "Autorización Financiera" cuya autorización es resuelta como Rechazada
Cuando dicha resolución ocurre
Entonces el Ticket transiciona a Estatus "Autorización Rechazada", queda registrado en su bitácora de estatus, y el Estatus de la petición del cliente relacionada se actualiza al mismo Estatus, quedando registrado en su propia bitácora.

**CA-19.2.3 — Edición restablecida tras autorización**
Dado un Ticket que acaba de regresar a Estatus "Proceso" conforme a CA-19.2.1
Cuando un usuario intenta editarlo
Entonces el sistema permite la edición conforme a las reglas ya existentes para un Ticket en Proceso.

**CA-19.2.4 — Sin acción de regreso tras el rechazo**
Dado un Ticket en Estatus "Autorización Rechazada" conforme a CA-19.2.2
Cuando se consulta el Ticket
Entonces no existe ninguna acción disponible, dentro del alcance de este RF, para regresarlo a "En Proceso" o a cualquier otro Estatus.

---

**Regla transversal:**
Este RF depende de RF-18 (alta del Estado "Autorización Financiera"), RF-04 (Fecha Inicio/Fecha Fin de bitácoras) y RF-06 (bitácora de estatus de la petición del cliente) de este documento. Reutiliza el mismo permiso especial y el mismo mecanismo de autorización genérica (incluyendo el tipo de autorización "Autorización Financiera") ya utilizado hoy por ActivosDiagnosticos; no crea un permiso ni un tipo de autorización nuevos. El Estatus "Autorización Rechazada" ya existe en el sistema y se reutiliza sin alta adicional en el catálogo de Estados. Queda como consideración técnica para el equipo de desarrollo la coexistencia de este flujo de autorización con el que el Ticket ya utiliza para su propia "Solicitud de Acceso" (fuera de este documento), dado que ambos se apoyan en el mismo mecanismo genérico de autorización; este RF no prescribe cómo debe resolverse dicha coexistencia. Queda fuera de alcance de este RF definir un mecanismo equivalente para la Solicitud de Servicio.

---

# RF-20 — Job de rechazo automático de Tickets con Autorización Financiera vencida

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Alta         |
| Estado         | Definición   |
| Dependencias   | RF-04, RF-06, RF-18, RF-19 de este documento |

## Objetivo

Adecuar el Job existente de cancelación automática de Tickets para que, cuando un Ticket en Estatus "En Autorización" (a la espera de la resolución de su Autorización Financiera, RF-19) exceda la tolerancia configurada sin resolverse, en lugar de cancelarlo, transicione a Estatus "Autorización Rechazada" (RF-18), tratando la falta de resolución dentro del plazo como un rechazo implícito, y cumpliendo las mismas reglas de bitácora y sincronización con la petición del cliente (ServicioCliente) ya establecidas en RF-19 para el caso de rechazo.

## Descripción

Hoy existe un Job ("CancelacionTicket") que, en cada ejecución, identifica los Tickets en Estatus "En Autorización" o "Autorización Rechazada" cuya fecha de último cambio de Estatus superó una tolerancia configurable (variable de sistema de horas de tolerancia), calculada considerando días laborales de lunes a sábado. Al vencer dicha tolerancia, el Job cancela el Ticket (Estatus = Cancelado) y, si existe, cancela también la Autorización Genérica vinculada (Estatus = Cancelado).

Este RF ajusta dicho Job de la siguiente manera:

1. El Job deja de procesar los Tickets que ya se encuentran en Estatus "Autorización Rechazada"; en adelante solo evalúa los Tickets en Estatus "En Autorización".
2. Cuando un Ticket en "En Autorización" excede la tolerancia sin haberse resuelto, el Job ya no lo cancela: lo transiciona a Estatus "Autorización Rechazada" (RF-18), tratando la falta de resolución como un rechazo implícito.
3. La Autorización Genérica vinculada al Ticket, si existe, se sigue marcando con Estatus Cancelado, sin cambio respecto al comportamiento actual del Job.
4. Esta transición debe cumplir las mismas reglas ya establecidas en RF-19 (US-19.2) para el caso de rechazo: se registra en la bitácora de estatus del Ticket, el Estatus de la petición del cliente (ServicioCliente) relacionada se actualiza a "Autorización Rechazada", y dicho movimiento se registra en su propia bitácora de estatus.

El cálculo de la tolerancia y de los días laborales considerados por el Job (lunes a sábado) no se modifica y queda fuera de alcance de este RF.

---

## US-20.1 — Rechazo automático de Tickets con Autorización Financiera vencida

Como analista de negocio, quiero que el Job transicione a "Autorización Rechazada" los Tickets cuya Autorización Financiera no se resolvió dentro de la tolerancia configurada, en lugar de cancelarlos, para que el resultado sea consistente con el resto del flujo de Autorización Financiera de RF-19.

### Reglas de negocio

**RN-20.1** El Job evalúa, en cada ejecución, únicamente los Tickets en Estatus "En Autorización"; deja de evaluar los Tickets que ya se encuentran en Estatus "Autorización Rechazada".

**RN-20.2** Un Ticket en "En Autorización" se considera con la tolerancia vencida cuando, a partir de su fecha de último cambio de Estatus y aplicando el cálculo de días laborales ya existente en el Job (lunes a sábado), transcurrieron las horas configuradas en la variable de sistema de tolerancia.

**RN-20.3** Todo Ticket con la tolerancia vencida conforme a RN-20.2 transiciona a Estatus "Autorización Rechazada" (RF-18), en lugar de a Estatus "Cancelado".

**RN-20.4** La Autorización Genérica vinculada al Ticket, si existe, se marca con Estatus Cancelado, conforme al comportamiento ya existente del Job; este RF no modifica dicho comportamiento.

**RN-20.5** Toda transición ejecutada por el Job conforme a RN-20.3 se registra en la bitácora de estatus del Ticket.

**RN-20.6** Toda transición ejecutada por el Job conforme a RN-20.3 actualiza el Estatus de la petición del cliente (ServicioCliente) relacionada a "Autorización Rechazada", y dicho movimiento se registra en su bitácora de estatus, conforme a las mismas reglas de RF-19 (RN-19.11, RN-19.12).

**RN-20.7** El Estatus "Autorización Rechazada" resultante de este Job es terminal, en los mismos términos de RN-19.13: no se define ninguna acción de regreso a "En Proceso" ni a ningún otro Estatus dentro de este RF.

**RN-20.8** Los Tickets que ya se encuentran en Estatus "Autorización Rechazada" quedan fuera del alcance de este Job: ninguna ejecución del Job los cancela ni los modifica.

### Criterios de Aceptación

**CA-20.1.1 — Rechazo por vencimiento de tolerancia**
Dado un Ticket en Estatus "En Autorización" cuya tolerancia (RN-20.2) ya venció al momento de ejecutarse el Job
Cuando el Job se ejecuta
Entonces el Ticket transiciona a Estatus "Autorización Rechazada", quedando registrado en su bitácora de estatus.

**CA-20.1.2 — Autorización Genérica cancelada**
Dado un Ticket rechazado por el Job conforme a CA-20.1.1, con una Autorización Genérica vinculada
Cuando dicho rechazo ocurre
Entonces la Autorización Genérica vinculada queda con Estatus Cancelado.

**CA-20.1.3 — Reflejo en ServicioCliente**
Dado un Ticket rechazado por el Job conforme a CA-20.1.1
Cuando dicho rechazo ocurre
Entonces el Estatus de la petición del cliente relacionada se actualiza a "Autorización Rechazada" y queda registrado en su propia bitácora.

**CA-20.1.4 — Ticket sin tolerancia vencida no se modifica**
Dado un Ticket en Estatus "En Autorización" cuya tolerancia aún no vence al momento de ejecutarse el Job
Cuando el Job se ejecuta
Entonces dicho Ticket permanece sin cambios.

**CA-20.1.5 — Tickets ya rechazados quedan fuera del alcance del Job**
Dado un Ticket en Estatus "Autorización Rechazada"
Cuando el Job se ejecuta
Entonces dicho Ticket no es evaluado ni modificado por el Job.

---

**Regla transversal:**
Este RF depende de RF-18 (alta del Estado "Autorización Financiera") y de RF-19 (Autorización Financiera del Ticket, en particular RN-19.11, RN-19.12 y RN-19.13 sobre el rechazo y su carácter terminal) de este documento, y de RF-04/RF-06 para la Fecha Inicio/Fecha Fin de bitácoras y la bitácora de estatus de la petición del cliente. No modifica el cálculo de tolerancia ni el criterio de días laborales (lunes a sábado) ya existente en el Job, los cuales quedan fuera de alcance de este RF. No modifica el comportamiento del Job respecto a la Autorización Genérica vinculada, que se sigue marcando como Cancelada. Los Tickets ya en Estatus "Autorización Rechazada" simplemente se excluyen del procesamiento del Job; este RF no define ningún otro mecanismo para ellos.

---

# RF-21 — Job de rechazo automático de Solicitudes de Servicio con Autorización Digital vencida

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Alta         |
| Estado         | Definición   |
| Dependencias   | RF-04, RF-06, RF-09 de este documento |

## Objetivo

Adecuar el Job existente de cancelación automática de Solicitudes de Servicio para que acote su alcance exclusivamente a las que se encuentran en Estatus "En Autorización" y, cuando su plazo de 3 días sin resolverse se cumpla, en lugar de cancelarlas, transicionen a Estatus "Autorización Rechazada", reflejando dicho movimiento en el Estatus y la bitácora de la petición del cliente (ServicioCliente) relacionada conforme a la sincronización ya establecida en RF-09, y ajustando el correo de notificación existente para reflejar el rechazo por vencimiento en lugar de una cancelación.

## Descripción

Hoy existe un Job ("CancelaSolicitudServicioComputo") que, en cada ejecución, identifica las Solicitudes de Servicio en Estatus "En Autorización", "Autorización Rechazada", "Rechazado" o "Inviable" cuya fecha de último cambio de Estatus tiene 3 o más días de antigüedad respecto a la fecha del servidor. Al cumplirse dicha condición, el Job cancela la Solicitud de Servicio (Estatus = Cancelado), cancela también la Autorización Genérica vinculada si existe, y envía un correo de notificación al solicitante y al CAU describiendo la cancelación automática.

Este RF ajusta dicho Job de la siguiente manera:

1. Acota el alcance del Job exclusivamente a las Solicitudes de Servicio en Estatus "En Autorización"; deja de tomar en cuenta las que se encuentran en "Autorización Rechazada", "Rechazado" o "Inviable", las cuales quedan fuera del alcance de este Job.
2. Cuando una Solicitud de Servicio en "En Autorización" alcanza los 3 días de antigüedad en dicho Estatus sin resolverse, el Job ya no la cancela: la transiciona a Estatus "Autorización Rechazada", tratando la falta de resolución como un rechazo implícito.
3. La Autorización Genérica vinculada a la Solicitud de Servicio, si existe, se sigue marcando con Estatus Cancelado, sin cambio respecto al comportamiento actual.
4. Esta transición se refleja en el Estatus y la bitácora de la petición del cliente (ServicioCliente) relacionada, conforme a la sincronización ya establecida en RF-09 para las transiciones de autorización digital de la Solicitud de Servicio.
5. El correo de notificación se sigue enviando, ajustando su asunto y mensaje para indicar que la Solicitud de Servicio fue rechazada por vencimiento del plazo de autorización, y no cancelada.

La cancelación automática de Solicitudes de Servicio en "Rechazado" o "Inviable", que hoy ejecuta este mismo Job, queda fuera de su alcance a partir de este RF; si se requiere un mecanismo equivalente para esos casos, deberá documentarse por separado.

---

## US-21.1 — Acotación del alcance del Job a Solicitudes de Servicio "En Autorización"

Como analista de negocio, quiero que el Job de cancelación automática de Solicitudes de Servicio evalúe únicamente las que están en Estatus "En Autorización", para que su comportamiento quede acotado al plazo de resolución de la autorización digital.

### Reglas de negocio

**RN-21.1** El Job evalúa, en cada ejecución, únicamente las Solicitudes de Servicio en Estatus "En Autorización"; deja de evaluar las que se encuentran en Estatus "Autorización Rechazada", "Rechazado" o "Inviable".

**RN-21.2** Las Solicitudes de Servicio en Estatus "Autorización Rechazada", "Rechazado" o "Inviable" quedan fuera del alcance de este Job: ninguna ejecución las cancela ni las modifica.

### Criterios de Aceptación

**CA-21.1.1 — Solo procesa En Autorización**
Dado que existen Solicitudes de Servicio en Estatus "En Autorización" con 3 o más días de antigüedad en dicho Estatus
Cuando el Job se ejecuta
Entonces únicamente dichas Solicitudes son evaluadas para su rechazo automático.

**CA-21.1.2 — Autorización Rechazada fuera de alcance**
Dado una Solicitud de Servicio en Estatus "Autorización Rechazada"
Cuando el Job se ejecuta
Entonces dicha Solicitud no es evaluada ni modificada.

**CA-21.1.3 — Rechazado fuera de alcance**
Dado una Solicitud de Servicio en Estatus "Rechazado"
Cuando el Job se ejecuta
Entonces dicha Solicitud no es evaluada ni modificada.

**CA-21.1.4 — Inviable fuera de alcance**
Dado una Solicitud de Servicio en Estatus "Inviable"
Cuando el Job se ejecuta
Entonces dicha Solicitud no es evaluada ni modificada.

---

## US-21.2 — Rechazo automático por vencimiento y su notificación

Como analista de negocio, quiero que las Solicitudes de Servicio cuya autorización digital no se resolvió dentro del plazo transicionen a "Autorización Rechazada" en lugar de cancelarse, y que la notificación existente refleje dicho rechazo, para mantener consistencia con el resto del flujo de autorización de RF-09.

### Reglas de negocio

**RN-21.3** Una Solicitud de Servicio en "En Autorización" se considera con el plazo vencido cuando su fecha de último cambio de Estatus tiene 3 o más días de antigüedad respecto a la fecha del servidor al momento de ejecutarse el Job.

**RN-21.4** Toda Solicitud de Servicio con el plazo vencido conforme a RN-21.3 transiciona a Estatus "Autorización Rechazada", en lugar de a Estatus "Cancelado".

**RN-21.5** La Autorización Genérica vinculada a la Solicitud de Servicio, si existe, se marca con Estatus Cancelado, conforme al comportamiento ya existente del Job; este RF no modifica dicho comportamiento.

**RN-21.6** Toda transición ejecutada por el Job conforme a RN-21.4 actualiza el Estatus de la petición del cliente (ServicioCliente) relacionada a "Autorización Rechazada", y dicho movimiento se registra en su bitácora de estatus, conforme a la sincronización ya establecida en RF-09.

**RN-21.7** Toda transición ejecutada por el Job conforme a RN-21.4 se registra en la bitácora de estatus de la Solicitud de Servicio.

**RN-21.8** El correo de notificación que el Job envía al solicitante y al CAU se sigue enviando cuando ocurre esta transición, ajustando su asunto y mensaje para indicar que la Solicitud de Servicio fue rechazada por vencimiento del plazo de autorización, en lugar de indicar una cancelación.

**RN-21.9** El Estatus "Autorización Rechazada" resultante de este Job es terminal para efectos de este RF: no se define ninguna acción de regreso a "En Autorización" ni a ningún otro Estatus.

### Criterios de Aceptación

**CA-21.2.1 — Rechazo por vencimiento**
Dado una Solicitud de Servicio en Estatus "En Autorización" cuyo plazo (RN-21.3) ya venció al momento de ejecutarse el Job
Cuando el Job se ejecuta
Entonces dicha Solicitud transiciona a Estatus "Autorización Rechazada", quedando registrado en su bitácora de estatus.

**CA-21.2.2 — Autorización Genérica cancelada**
Dado una Solicitud de Servicio rechazada por el Job conforme a CA-21.2.1, con una Autorización Genérica vinculada
Cuando dicho rechazo ocurre
Entonces la Autorización Genérica vinculada queda con Estatus Cancelado.

**CA-21.2.3 — Reflejo en ServicioCliente**
Dado una Solicitud de Servicio rechazada por el Job conforme a CA-21.2.1
Cuando dicho rechazo ocurre
Entonces el Estatus de la petición del cliente relacionada se actualiza a "Autorización Rechazada" y queda registrado en su propia bitácora.

**CA-21.2.4 — Solicitud sin plazo vencido no se modifica**
Dado una Solicitud de Servicio en Estatus "En Autorización" con menos de 3 días de antigüedad en dicho Estatus
Cuando el Job se ejecuta
Entonces dicha Solicitud permanece sin cambios.

**CA-21.2.5 — Correo ajustado al rechazo**
Dado una Solicitud de Servicio rechazada por el Job conforme a CA-21.2.1
Cuando se envía el correo de notificación al solicitante y al CAU
Entonces su asunto y mensaje describen un rechazo por vencimiento del plazo de autorización, y no una cancelación.

---

**Regla transversal:**
Este RF depende de RF-09 (registro automático de autorización digital y su sincronización con el Estatus de la petición del cliente) de este documento, y de RF-04/RF-06 para la Fecha Inicio/Fecha Fin de bitácoras y la bitácora de estatus de la petición del cliente. No modifica el plazo de 3 días ya existente en el Job, el cual queda fuera de alcance de este RF. No modifica el comportamiento del Job respecto a la Autorización Genérica vinculada, que se sigue marcando como Cancelada. La cancelación automática de Solicitudes de Servicio en "Rechazado" o "Inviable", ejecutada hoy por este mismo Job, queda fuera de su alcance a partir de este RF, sin que este documento defina un mecanismo de reemplazo para esos casos.

---

# RF-22 — Cancelación de la petición del cliente desde Monitor CAU

| Campo          | Valor        |
|----------------|--------------|
| Prioridad      | Alta         |
| Estado         | Definición   |
| Dependencias   | RF-01, RF-02, RF-05, RF-06 de este documento; catálogo de Motivos de Cancelación (requerimiento independiente); notificación de la cancelación (requerimiento independiente) |

## Objetivo

Habilitar, desde Monitor CAU, la cancelación bajo demanda de la petición del cliente (ServicioCliente) cuando se encuentra en Estatus "Registrado" o "Investigación CAU", exigiendo la captura de un Motivo de Cancelación —incluyendo la opción "Otros" con texto libre obligatorio— y dejando dicho movimiento y motivo registrados en su bitácora de estatus.

## Descripción

Hoy Monitor CAU no cuenta con una acción para cancelar la petición del cliente antes de que se genere el Ticket o la Solicitud de Servicio derivada; la única forma de descartarla es dejarla sin atender, sin que quede constancia del motivo. Este RF agrega la acción "Cancelar", disponible en Monitor CAU únicamente mientras la petición no tiene todavía un Ticket o Solicitud de Servicio derivado, es decir, en Estatus "Registrado" (antes de Iniciar Revisión, RF-05) o en "Investigación CAU" (después de Iniciar Revisión, mientras el analista determina el proceder, antes de completar el wizard de RF-08/RF-09/RF-10).

Al ejecutar la acción, el sistema exige seleccionar un Motivo de Cancelación de un catálogo administrable; la administración de dicho catálogo (alta, edición, cancelación, reactivación) se documenta en un requerimiento independiente, fuera de este documento. Este RF únicamente exige que el catálogo exista, sea seleccionable desde esta acción, y que incluya un motivo "Otros": al seleccionarlo, el sistema exige adicionalmente un texto libre donde el analista documente el motivo específico de la cancelación; dicho texto no se solicita para ningún otro motivo del catálogo.

Al completarse la cancelación, la petición transiciona al Estatus "Cancelado" (estatus ya existente en el sistema, sin alta adicional en el catálogo de Estados), quedando dicho movimiento —junto con el Motivo de Cancelación seleccionado y, en su caso, el texto libre capturado— registrado en la bitácora de estatus de la petición del cliente, conforme a la regla transversal de RF-06. Dicho Estatus es terminal para efectos de este RF: no se define ninguna acción de reversa.

El envío de una notificación (correo u otro medio) derivada de esta cancelación, si se requiere, se documentará en un requerimiento independiente, fuera de este documento.

---

## US-22.1 — Cancelación de la petición del cliente desde Monitor CAU

Como analista del CAU, quiero cancelar bajo demanda, desde Monitor CAU, una petición del cliente que aún no tiene Ticket o Solicitud de Servicio derivado, documentando el motivo de la cancelación, para descartar formalmente peticiones que no deben continuar su flujo, dejando constancia de por qué se descartaron.

### Reglas de negocio

**RN-22.1** La acción "Cancelar" estará disponible en Monitor CAU únicamente cuando la petición del cliente se encuentre en Estatus "Registrado" o "Investigación CAU".

**RN-22.2** Solo un usuario con el mismo permiso especial de CAU ya utilizado para ejecutar Iniciar Revisión (RF-05) podrá ver y ejecutar la acción "Cancelar"; este RF no crea un permiso nuevo.

**RN-22.3** Al ejecutar la acción, el sistema exige seleccionar un Motivo de Cancelación de un catálogo administrable, cuya administración se documenta en un requerimiento independiente fuera de este documento; no es posible completar la cancelación sin dicha selección.

**RN-22.4** El catálogo de Motivos de Cancelación debe incluir un motivo "Otros"; este RF no define ni administra dicho catálogo, únicamente exige que ese motivo exista y sea seleccionable desde esta acción.

**RN-22.5** Cuando el Motivo de Cancelación seleccionado sea "Otros", el sistema exige adicionalmente la captura de un texto libre donde se documente el motivo específico; dicho texto es obligatorio únicamente en ese caso y no se solicita para ningún otro motivo del catálogo.

**RN-22.6** Al completarse la cancelación, el Estatus de la petición del cliente cambia a "Cancelado" (estatus ya existente en el sistema, sin alta adicional en el catálogo de Estados de RF-02).

**RN-22.7** Todo movimiento derivado de esta acción debe registrarse en la bitácora de estatus de la petición del cliente, conforme a la regla transversal de RF-06, incluyendo como parte de dicho registro el Motivo de Cancelación seleccionado y, cuando el motivo sea "Otros", el texto libre capturado.

**RN-22.8** El Estatus "Cancelado" resultante de esta acción es terminal para efectos de este RF: no se define ninguna acción de regreso a "Registrado", "Investigación CAU" ni a ningún otro Estatus.

**RN-22.9** La acción "Cancelar" no estará disponible si la petición del cliente no se encuentra en Estatus "Registrado" o "Investigación CAU" (por ejemplo, si ya cuenta con un Ticket o Solicitud de Servicio derivado, o si ya se encuentra cancelada), ni para usuarios sin el permiso especial de RN-22.2.

### Criterios de Aceptación

**CA-22.1.1 — Acción visible en Registrado**
Dado que la petición del cliente está en Estatus "Registrado" y el usuario cuenta con el permiso especial de CAU
Cuando consulta la petición en Monitor CAU
Entonces la acción "Cancelar" está visible y disponible.

**CA-22.1.2 — Acción visible en Investigación CAU**
Dado que la petición del cliente está en Estatus "Investigación CAU" y el usuario cuenta con el permiso especial de CAU
Cuando consulta la petición en Monitor CAU
Entonces la acción "Cancelar" está visible y disponible.

**CA-22.1.3 — Acción no visible fuera de Registrado/Investigación CAU**
Dado que la petición del cliente se encuentra en cualquier otro Estatus (por ejemplo, ya cuenta con un Ticket o Solicitud de Servicio derivado, o ya está Cancelada)
Cuando se consulta en Monitor CAU
Entonces la acción "Cancelar" no está disponible.

**CA-22.1.4 — Acción no visible por falta de permiso**
Dado un usuario sin el permiso especial de CAU
Cuando consulta una petición en Estatus "Registrado" o "Investigación CAU"
Entonces la acción "Cancelar" no está disponible.

**CA-22.1.5 — Motivo de Cancelación obligatorio**
Dado que el usuario ejecuta la acción "Cancelar"
Cuando intenta completarla sin seleccionar un Motivo de Cancelación
Entonces el sistema impide continuar e indica que el motivo es obligatorio.

**CA-22.1.6 — Texto libre obligatorio al elegir Otros**
Dado que el usuario selecciona el Motivo de Cancelación "Otros"
Cuando intenta completar la cancelación sin capturar el texto libre del motivo específico
Entonces el sistema impide continuar e indica que el texto es obligatorio.

**CA-22.1.7 — Texto libre no exigido para otros motivos**
Dado que el usuario selecciona un Motivo de Cancelación distinto de "Otros"
Cuando completa la cancelación sin capturar ningún texto adicional
Entonces el sistema permite completar la operación sin exigir dicho texto.

**CA-22.1.8 — Cancelación exitosa y registro en bitácora**
Dado que la petición del cliente está en Estatus "Registrado" o "Investigación CAU", el usuario cuenta con el permiso especial de CAU, y se selecciona un Motivo de Cancelación válido (capturando el texto libre si el motivo es "Otros")
Cuando se confirma la cancelación
Entonces la petición transiciona a Estatus "Cancelado" y queda registrado en su bitácora de estatus el movimiento junto con el Motivo de Cancelación (y el texto libre, cuando aplique).

**CA-22.1.9 — Estatus terminal sin acción de regreso**
Dado una petición del cliente en Estatus "Cancelado" por efecto de esta acción
Cuando se consulta la petición
Entonces no existe ninguna acción disponible, dentro del alcance de este RF, para regresarla a "Registrado", "Investigación CAU" o a cualquier otro Estatus.

---

**Regla transversal:**
Este RF depende de RF-05 (transición a "Investigación CAU", cuyo permiso especial de CAU reutiliza) y de RF-06 (bitácora de estatus de la petición del cliente) de este documento. Reutiliza el Estatus "Cancelado" ya existente en el sistema, sin alta adicional en el catálogo de Estados (RF-02). La administración del catálogo de Motivos de Cancelación (incluyendo el alta del motivo "Otros") y el envío de notificaciones derivadas de esta cancelación quedan fuera de alcance de este RF y se documentarán en requerimientos independientes; este RF únicamente exige que dicho catálogo exista, sea seleccionable, y que el motivo "Otros" habilite la captura de texto libre. Queda fuera de alcance de este RF definir un mecanismo equivalente de cancelación bajo demanda para el Ticket o la Solicitud de Servicio ya generados.

---

## Nota de alcance — Solicitud de Servicio de Gestión de Proyectos (Innovación & Negocios)

Los RF-23 a RF-34 siguientes se refieren a una Solicitud de Servicio **distinta** de la Solicitud de Servicio de Equipo de Cómputo utilizada en RF-08, RF-09 y RF-21 de este documento: se trata de la Solicitud de Servicio del módulo de Gestión de Proyectos, correspondiente a la vista "Innovación & Negocios". Esta Solicitud tiene **dos** flujos de Estatus posibles, mutuamente excluyentes según el indicador "Proyecto Interno", y **ambos reemplazan por completo** el ciclo de Estatus ya existente hoy en el sistema (Registrada → Solicitud de Revisión → Revisado → En Especificación → Solicitud de Autorización → Autorizado → Espera/Proceso → Completado), el cual queda obsoleto para esta entidad (ver Decisión 11).

**Flujo A — Proyecto Interno** (la Solicitud tiene marcado el indicador "Proyecto Interno" y se registra de forma directa, sin partir de un Servicio Cliente existente, RF-24):

```mermaid
stateDiagram-v2
    direction LR

    [*] --> Registrado

    Registrado --> SolicitarAnalisisTecnico
    SolicitarAnalisisTecnico --> AnalisisTecnico
    Registrado --> Cancelado

    AnalisisTecnico --> SolicitudAutorizacion

    SolicitudAutorizacion --> AutorizadoINN
    SolicitudAutorizacion --> AutorizacionRechazadaINN

    AutorizadoINN --> EnEspera
    EnEspera --> EnProceso

    EnProceso --> Entregado
    EnProceso --> StopEstrategico

    StopEstrategico --> EnProceso

    Cancelado --> [*]
    AutorizacionRechazadaINN --> [*]
    Entregado --> [*]
```

**Flujo B — originada desde Servicio Cliente vía Monitor CAU** (Solicitud que no es Proyecto Interno; el Servicio Cliente ya la genera automáticamente hoy cuando el Servicio elegido es de tipo Innovación y Negocios, RF-26):

```mermaid
stateDiagram-v2
    direction LR

    [*] --> Registrado

    Registrado --> InvestigacionCAU

    InvestigacionCAU --> Cancelado
    InvestigacionCAU --> RequiereAutorizacion

    RequiereAutorizacion --> EnAutorizacion
    EnAutorizacion --> AutorizacionRechazada
    EnAutorizacion --> AnalisisTecnico

    AnalisisTecnico --> SolicitudAutorizacion

    SolicitudAutorizacion --> AutorizadoINN
    SolicitudAutorizacion --> AutorizacionRechazadaINN

    AutorizadoINN --> EnEspera
    EnEspera --> EnProceso

    EnProceso --> Entregado
    EnProceso --> StopEstrategico

    StopEstrategico --> EnProceso

    Cancelado --> [*]
    AutorizacionRechazada --> [*]
    AutorizacionRechazadaINN --> [*]
    Entregado --> [*]
```

A partir de "Análisis Técnico", ambos flujos comparten exactamente los mismos Estatus y las mismas acciones (RF-28 a RF-34); la diferencia entre ambos está únicamente en cómo se llega hasta ahí: de forma directa (RF-24) o a través del Servicio Cliente y su propia Investigación CAU (RF-26/RF-27).

### Decisiones de diseño confirmadas con negocio

1. El Estatus "Solicitar Análisis Técnico" es un Estatus real e intermedio, que debe persistirse y quedar en bitácora, distinto de "Análisis Técnico".
2. La transición de "Solicitar Análisis Técnico" a "Análisis Técnico" la ejecuta manualmente un usuario de Innovación (no es automática), en ambos flujos.
3. Lo que los diagramas de referencia llaman "Autorización Interna INN" corresponde, en el sistema, al Estatus ya existente "Solicitud Autorización": la Solicitud llega a él mediante la acción "Solicitar Autorización" (RF-30), y desde ahí se resuelve reutilizando la acción y el permiso especial **ya existentes** en el sistema (las acciones "Autorizar Ejecución del Proyecto" e "Invalidar Ejecución del Proyecto", protegidas por el permiso especial de Autorizador de Proyectos), sin crear un mecanismo o permiso nuevo para la resolución en sí. Esto aplica por igual a ambos flujos.
4. Los Estatus "Análisis Técnico", "Solicitud Autorización" (equivalente a "Autorización Interna INN" de los diagramas), "Autorizado INN", "Requiere Autorización", "En Autorización" y "Autorización Rechazada" ya existen en el sistema y se reutilizan: "Análisis", "Solicitud Autorización", "Autorizado", "Requiere Autorización", "En Autorización" y "Autorización Rechazada", respectivamente. "Solicitar Análisis Técnico" y "Entregado" (Estatus terminal de cierre exitoso, en lugar de "Completado") requieren darse de alta como Estatus nuevos, al no existir un equivalente hoy.
5. Las transiciones "Autorizado INN → En Espera" y "En Espera → En Proceso" son ambas manuales (no automáticas), en ambos flujos.
6. Cuando la Solicitud de Servicio se registra de manera directa como Proyecto Interno (sin partir de un Servicio Cliente existente), el sistema debe generar automáticamente el Servicio Cliente relacionado, copiando los datos del solicitante ya capturados en la propia Solicitud de Servicio, sin captura adicional (RF-24).
7. Existen **dos** rechazos distintos, cada uno mapeado a un Estatus ya existente y diferente: el rechazo de la autorización digital vía Servicio Cliente (Flujo B, "En Autorización → Autorización Rechazada") reutiliza el Estatus ya existente y compartido "Autorización Rechazada" (el mismo usado hoy para Ticket y Solicitud de Servicio de Equipo de Cómputo); el rechazo de la Autorización Interna INN (ambos flujos, "Solicitud Autorización → Autorización Rechazada INN" en los diagramas) reutiliza el Estatus ya existente "Inviable". Ninguno de los dos requiere un Estatus nuevo.
8. Las acciones "Pasar a En Espera" y "Pasar a En Proceso" quedan protegidas por un permiso especial nuevo (permiso especial de Avance de Ejecución), distinto del permiso de Autorizador de Proyectos, y aplican por igual a ambos flujos.
9. La acción "Solicitar Análisis Técnico" solo exige que el usuario en sesión pertenezca o sea hijo del departamento de Innovación. Las acciones "Iniciar Análisis Técnico" y "Solicitar Autorización" exigen, además de esa misma pertenencia departamental, que al menos uno de los Servicios registrados en la Solicitud de Servicio pertenezca al mismo departamento de dicho usuario. En ningún caso se exige un permiso especial adicional a estas condiciones. Estas reglas aplican por igual a ambos flujos.
10. La acción "Solicitar Autorización" (RF-30) lleva la Solicitud de "Análisis Técnico" a "Solicitud Autorización" en ambos flujos, ya que ninguno de los dos pasa por los pasos de especificación (PMO) que en el flujo ya existente (ahora obsoleto) precedían a dicho Estatus. A partir de ahí, la Autorización Interna INN ya existente (RF-31) opera exactamente igual en ambos casos, sin ningún cambio.
11. El flujo PMO ya existente (Solicitud de Revisión → Revisado → En Especificación → Solicitud de Autorización, con sus acciones y el permiso especial de PMO) queda obsoleto para esta Solicitud de Servicio: ninguna Solicitud nueva, sea o no Proyecto Interno, debe seguir dicho flujo. Su remoción técnica queda a criterio del equipo de desarrollo (fuera de alcance de este documento); este documento únicamente exige que deje de utilizarse.
12. Durante "Registrado" e "Investigación CAU" del Flujo B, la Solicitud de Servicio no ejecuta lógica propia: su Estatus es un reflejo directo del Estatus del Servicio Cliente que la origina (RF-26), incluyendo la cancelación heredada desde "Investigación CAU" (RF-22). La lógica propia de la Solicitud inicia hasta que el Servicio Cliente la genera y se intenta la autorización digital automática (RF-27).
13. Entre "Requiere Autorización" y "En Autorización" (Flujo B), la Solicitud sigue el mismo patrón ya documentado en RF-09 para Ticket y Solicitud de Servicio de Equipo de Cómputo: intento automático de autorización digital al generarse la Solicitud, con reintento manual disponible si falla.

---

# RF-23 — Alta de los Estatus "Solicitar Análisis Técnico" y "Entregado"

| Campo        | Valor      |
|--------------|------------|
| Prioridad    | Alta       |
| Estado       | Definición |
| Dependencias | Ninguna    |

## Objetivo

Incorporar los Estatus "Solicitar Análisis Técnico" y "Entregado", exclusivos del flujo de Proyecto Interno de la Solicitud de Servicio, dado que no existe un Estatus equivalente hoy en el sistema para ninguno de los dos.

## Descripción

Los demás Estatus del diagrama de referencia ("Análisis Técnico", "Solicitud Autorización" —equivalente a "Autorización Interna INN"—, "Autorizado INN", "En Espera", "En Proceso", "Stop Estratégico", "Cancelado") ya existen en el sistema y se reutilizan sin alta adicional (ver Decisiones de diseño confirmadas, punto 4). "Solicitar Análisis Técnico" y "Entregado" requieren darse de alta como Estatus nuevos disponibles para la Solicitud de Servicio: el primero representa el momento en que se solicitó el análisis técnico sin haber iniciado aún; el segundo es el Estatus terminal que reemplaza a "Completado" como cierre exitoso de este flujo, dado que el flujo de Proyecto Interno usa un nombre de cierre propio.

## US-23.1 — Alta del Estatus "Solicitar Análisis Técnico"

Como analista de negocio, quiero que exista el Estatus "Solicitar Análisis Técnico" disponible para la Solicitud de Servicio, para poder representar el momento en que se solicitó el análisis técnico sin haber iniciado aún.

### Reglas de negocio

**RN-23.1** El sistema debe contar con un Estatus "Solicitar Análisis Técnico" disponible para la Solicitud de Servicio, adicional a los ya existentes.

**RN-23.2** Este Estatus es exclusivo del flujo de Proyecto Interno; no debe ofrecerse ni alcanzarse en el flujo de Solicitudes de Servicio que no son Proyecto Interno.

### Criterios de Aceptación

**CA-23.1.1 — Estatus disponible**
Dado que se requiere transicionar una Solicitud de Servicio marcada como Proyecto Interno
Cuando se consulta el catálogo de Estatus disponibles
Entonces "Solicitar Análisis Técnico" existe y puede asignarse.

**CA-23.1.2 — No disponible para Proyecto no interno**
Dado una Solicitud de Servicio que no es Proyecto Interno
Cuando se revisan sus transiciones posibles
Entonces "Solicitar Análisis Técnico" no aparece como una de ellas.

## US-23.2 — Alta del Estatus "Entregado"

Como analista de negocio, quiero que exista el Estatus "Entregado" disponible para la Solicitud de Servicio, para representar el cierre exitoso de un Proyecto Interno con un nombre propio, distinto de "Completado".

### Reglas de negocio

**RN-23.3** El sistema debe contar con un Estatus "Entregado" disponible para la Solicitud de Servicio, adicional a los ya existentes.

**RN-23.4** Este Estatus es exclusivo del flujo de Proyecto Interno y es terminal: no se define ninguna acción de reversa a partir de él.

**RN-23.5** "Entregado" sustituye a "Completado" únicamente como Estatus resultante del cierre exitoso cuando la Solicitud es Proyecto Interno (ver RF-34); no modifica el uso de "Completado" en el flujo de Solicitudes de Servicio que no son Proyecto Interno.

### Criterios de Aceptación

**CA-23.2.1 — Estatus disponible**
Dado que se requiere cerrar exitosamente una Solicitud de Servicio marcada como Proyecto Interno
Cuando se consulta el catálogo de Estatus disponibles
Entonces "Entregado" existe y puede asignarse.

**CA-23.2.2 — No disponible para Proyecto no interno**
Dado una Solicitud de Servicio que no es Proyecto Interno
Cuando se revisan sus transiciones posibles
Entonces "Entregado" no aparece como una de ellas, y su cierre exitoso sigue resultando en "Completado".

---

# RF-24 — Registro directo de Solicitud de Servicio como Proyecto Interno con generación automática del Servicio Cliente

| Campo        | Valor        |
|--------------|--------------|
| Prioridad    | Alta         |
| Estado       | Definición   |
| Dependencias | Ninguna adicional a este documento |

## Objetivo

Permitir que una Solicitud de Servicio se registre de manera directa como Proyecto Interno, sin partir de un Servicio Cliente existente, generando automáticamente dicho Servicio Cliente a partir de los datos ya capturados en la propia Solicitud, junto con su bitácora inicial.

## Descripción

Hoy toda Solicitud de Servicio queda vinculada a un Servicio Cliente que normalmente ya existe al momento del registro. Cuando la Solicitud se marca como Proyecto Interno y se registra sin dicho vínculo previo, el sistema debe generar automáticamente el Servicio Cliente relacionado, copiando los datos del solicitante ya capturados en la Solicitud de Servicio (Personal Solicita, Empresa Solicitante, Departamento Solicitante, Centro de Trabajo Solicitante, Correo y Teléfono del Solicitante, entre los que apliquen), sin solicitar captura adicional al usuario.

## US-24.1 — Generación automática del Servicio Cliente al registrar un Proyecto Interno directo

Como analista de Innovación, quiero que al registrar una Solicitud de Servicio como Proyecto Interno sin un Servicio Cliente previo, el sistema genere automáticamente dicho Servicio Cliente con los datos ya capturados, para no tener que registrar la petición del cliente por separado.

### Reglas de negocio

**RN-24.1** Al guardarse por primera vez una Solicitud de Servicio marcada como Proyecto Interno que no tenga un Servicio Cliente vinculado, el sistema debe generar automáticamente un nuevo registro de Servicio Cliente.

**RN-24.2** El Servicio Cliente generado debe copiar, de la propia Solicitud de Servicio, los datos ya capturados del solicitante (Personal Solicita, Empresa Solicitante, Departamento Solicitante, Centro de Trabajo Solicitante, Correo Solicitante, Teléfono Solicitante), sin exigir captura adicional al usuario.

**RN-24.3** El Servicio Cliente generado debe quedar con Estatus inicial "Registrado", y dicho alta debe quedar registrada en su propia bitácora de estatus.

**RN-24.4** La Solicitud de Servicio debe quedar vinculada al Servicio Cliente recién generado (folio y referencia), de la misma forma en que queda vinculada a uno ya existente.

**RN-24.5** Si la Solicitud de Servicio ya cuenta con un Servicio Cliente vinculado al momento de registrarse (por ejemplo, si en el futuro se habilitara originarla desde uno existente), no se genera un Servicio Cliente adicional.

### Criterios de Aceptación

**CA-24.1.1 — Generación automática exitosa**
Dado que se registra una nueva Solicitud de Servicio marcada como Proyecto Interno sin Servicio Cliente vinculado
Cuando se guarda por primera vez
Entonces el sistema genera un Servicio Cliente con los datos del solicitante copiados de la Solicitud, en Estatus "Registrado", con su bitácora inicial, y vincula la Solicitud a dicho Servicio Cliente.

**CA-24.1.2 — Sin captura adicional**
Dado el registro descrito en CA-24.1.1
Cuando se completa el registro
Entonces el usuario no debe capturar manualmente ningún dato adicional del Servicio Cliente, más allá de lo ya capturado en la Solicitud de Servicio.

**CA-24.1.3 — Sin duplicar Servicio Cliente si ya existe uno vinculado**
Dado que la Solicitud de Servicio ya cuenta con un Servicio Cliente vinculado al registrarse
Cuando se guarda
Entonces no se genera un Servicio Cliente adicional.

---

# RF-25 — Sincronización transversal de Estatus y bitácoras entre la Solicitud de Servicio (Proyecto Interno) y su Servicio Cliente

| Campo        | Valor        |
|--------------|--------------|
| Prioridad    | Alta         |
| Estado       | Definición   |
| Dependencias | RF-23, RF-24 de este documento |

## Objetivo

Garantizar que toda transición de Estatus de una Solicitud de Servicio marcada como Proyecto Interno, dentro del flujo descrito en este documento, quede reflejada tanto en la bitácora propia de la Solicitud como en el Estatus y la bitácora del Servicio Cliente relacionado.

## Descripción

La Solicitud de Servicio ya cuenta con su propia bitácora de estatus, generada automáticamente cada vez que cambia de Estatus. Este RF exige que, adicionalmente, cuando la Solicitud sea Proyecto Interno, cada una de esas transiciones se refleje también en el Estatus propio del Servicio Cliente relacionado y en su bitácora, de forma equivalente a como lo exige RF-06 de este mismo documento para el flujo de Ticket. Esta es una regla transversal que aplica a todos los demás RF de este documento que generen una transición de Estatus.

## US-25.1 — Reflejo de cada transición de la Solicitud de Servicio en el Servicio Cliente

Como analista de negocio, quiero que cada cambio de Estatus de una Solicitud de Servicio en Proyecto Interno se refleje en el Estatus y la bitácora del Servicio Cliente relacionado, para contar con trazabilidad completa de la petición desde el Servicio Cliente.

### Reglas de negocio

**RN-25.1** Toda transición de Estatus de una Solicitud de Servicio marcada como Proyecto Interno, entre los Estatus de este flujo (Registrado, Solicitar Análisis Técnico, Análisis Técnico, Solicitud Autorización, Autorizado, Inviable, En Espera, En Proceso, Entregado, Stop Estratégico, Cancelado), debe actualizar el Estatus del Servicio Cliente relacionado al mismo Estatus.

**RN-25.2** Toda actualización de Estatus derivada de RN-25.1 debe registrarse en la bitácora de estatus del Servicio Cliente, indicando el Estatus resultante y la fecha del movimiento.

**RN-25.3** Esta regla aplica exclusivamente a las Solicitudes marcadas como Proyecto Interno; la sincronización equivalente para las Solicitudes que no lo son (originadas desde un Servicio Cliente) se documenta en RF-26 y RF-27.

**RN-25.4** Ninguna transición de Estatus de este flujo puede omitir su reflejo en el Servicio Cliente; la ausencia de dicho reflejo para una transición efectivamente ejecutada se considera un defecto.

### Criterios de Aceptación

**CA-25.1.1 — Reflejo en cada transición**
Dado que una Solicitud de Servicio marcada como Proyecto Interno transiciona a cualquier Estatus del flujo de este documento
Cuando dicha transición ocurre
Entonces el Estatus del Servicio Cliente relacionado se actualiza al mismo Estatus y queda registrado en su bitácora.

**CA-25.1.2 — Trazabilidad completa del ciclo de vida**
Dado el histórico completo de una Solicitud de Servicio en Proyecto Interno, desde su registro hasta su cierre (Entregado, Cancelado o Inviable)
Cuando se consulta la bitácora del Servicio Cliente relacionado
Entonces se observa un registro por cada transición de Estatus ocurrida en la Solicitud de Servicio, sin omisiones.

**CA-25.1.3 — Sin efecto en Proyecto no interno**
Dado una Solicitud de Servicio que no es Proyecto Interno
Cuando transiciona de Estatus
Entonces esta regla no aplica; dicha Solicitud se sincroniza con su Servicio Cliente conforme a RF-26 y RF-27.

---

# RF-26 — Generación automática de la Solicitud de Servicio desde el Servicio Cliente y sincronización durante Registrado e Investigación CAU

| Campo        | Valor        |
|--------------|--------------|
| Prioridad    | Alta         |
| Estado       | Definición   |
| Dependencias | RF-05, RF-06, RF-22 de este documento; la determinación de "Servicio elegido de tipo Innovación y Negocios" se documenta en RF-47 |

## Objetivo

Formalizar la generación automática, ya existente en el sistema, de la Solicitud de Servicio (Gestión de Proyectos) a partir de un Servicio Cliente cuyo Servicio elegido es de tipo Innovación y Negocios, y establecer que dicha Solicitud refleja el Estatus del Servicio Cliente mientras este se encuentra en "Registrado" o "Investigación CAU", incluyendo su cancelación desde esa fase.

## Descripción

El sistema ya genera automáticamente una Solicitud de Servicio (Gestión de Proyectos) a partir de un Servicio Cliente, cuando el Servicio elegido en este último es de tipo Innovación y Negocios; este mecanismo hoy no está documentado en ningún RF de este documento (RF-08/RF-09 solo cubren Ticket y Solicitud de Servicio de Equipo de Cómputo). Este RF formaliza dicho mecanismo como el punto de entrada del Flujo B (ver Nota de alcance) y establece que, mientras el Servicio Cliente se encuentra en "Registrado" o "Investigación CAU", la Solicitud de Servicio generada no ejecuta lógica propia: su Estatus es un reflejo del Estatus del Servicio Cliente, incluyendo la cancelación heredada desde "Investigación CAU" (RF-22). La lógica propia de la Solicitud de Servicio inicia hasta que se le intenta la autorización digital automática (RF-27).

## US-26.1 — Generación y sincronización de la Solicitud de Servicio con el Servicio Cliente

Como analista de negocio, quiero que la Solicitud de Servicio generada desde un Servicio Cliente de Innovación y Negocios refleje el Estatus de dicho Servicio Cliente mientras este se encuentra en "Registrado" o "Investigación CAU", para contar con trazabilidad completa desde el origen de la petición.

### Reglas de negocio

**RN-26.1** Cuando el Servicio elegido en un Servicio Cliente es de tipo Innovación y Negocios, el sistema genera automáticamente la Solicitud de Servicio (Gestión de Proyectos) relacionada, conforme al mecanismo ya existente.

**RN-26.2** Mientras el Servicio Cliente se encuentra en Estatus "Registrado" o "Investigación CAU", la Solicitud de Servicio relacionada refleja el mismo Estatus, sin ejecutar ninguna acción o lógica propia adicional.

**RN-26.3** Todo reflejo de Estatus conforme a RN-26.2 debe registrarse en la bitácora de estatus de la Solicitud de Servicio.

**RN-26.4** Si el Servicio Cliente se cancela desde "Registrado" o "Investigación CAU" (RF-22), la Solicitud de Servicio relacionada refleja el mismo Estatus "Cancelado", quedando registrado en su bitácora.

### Criterios de Aceptación

**CA-26.1.1 — Generación automática**
Dado un Servicio Cliente cuyo Servicio elegido es de tipo Innovación y Negocios
Cuando se registra dicho Servicio Cliente
Entonces el sistema genera automáticamente la Solicitud de Servicio (Gestión de Proyectos) relacionada.

**CA-26.1.2 — Reflejo durante Registrado e Investigación CAU**
Dado el Servicio Cliente y la Solicitud de Servicio de CA-26.1.1
Cuando el Servicio Cliente se encuentra en "Registrado" o transiciona a "Investigación CAU" (RF-05)
Entonces la Solicitud de Servicio refleja el mismo Estatus, quedando registrado en su propia bitácora.

**CA-26.1.3 — Cancelación heredada**
Dado el Servicio Cliente y la Solicitud de Servicio de CA-26.1.1, con el Servicio Cliente en "Registrado" o "Investigación CAU"
Cuando el Servicio Cliente se cancela conforme a RF-22
Entonces la Solicitud de Servicio relacionada transiciona a "Cancelado", quedando registrado en su bitácora.

---

# RF-27 — Registro automático de autorización digital para la Solicitud de Servicio generada desde Servicio Cliente

| Campo        | Valor        |
|--------------|--------------|
| Prioridad    | Alta         |
| Estado       | Definición   |
| Dependencias | RF-09, RF-26 de este documento |

## Objetivo

Extender a la Solicitud de Servicio (Gestión de Proyectos) el mismo patrón ya documentado en RF-09 para Ticket y Solicitud de Servicio de Equipo de Cómputo: intento automático de autorización digital al generarse la Solicitud, dejándola en "En Autorización" si se registra exitosamente, o en "Requiere Autorización" si falla, con reintento manual disponible en ese último caso.

## Descripción

Una vez generada la Solicitud de Servicio conforme a RF-26, el sistema debe intentar registrar su autorización digital de forma automática, sin requerir confirmación manual, siguiendo el mismo mecanismo genérico ya existente en el sistema (el mismo utilizado por Ticket y Solicitud de Servicio de Equipo de Cómputo en RF-09). Si dicha autorización se resuelve exitosamente, la Solicitud pasa a "En Autorización"; si el autorizador digital la rechaza, transiciona a "Autorización Rechazada" (Estatus ya existente y compartido, el mismo utilizado en RF-19/RF-20/RF-21 de este documento). Si el registro automático no puede ejecutarse, la Solicitud queda en "Requiere Autorización", habilitando su solicitud manual bajo demanda mediante el mecanismo ya existente. Una vez en "En Autorización", la Solicitud puede continuar hacia "Análisis Técnico" (RF-28).

## US-27.1 — Autorización digital automática de la Solicitud de Servicio

Como analista de negocio, quiero que la Solicitud de Servicio generada desde un Servicio Cliente intente su autorización digital automáticamente, para no depender de una confirmación manual adicional.

### Reglas de negocio

**RN-27.1** Al generarse la Solicitud de Servicio conforme a RF-26, el sistema debe intentar registrar su autorización digital de forma automática, sin solicitar confirmación manual, conforme al mecanismo ya existente.

**RN-27.2** Si el registro automático se completa exitosamente, la Solicitud de Servicio queda en Estatus "En Autorización".

**RN-27.3** Si el registro automático no puede ejecutarse, la Solicitud de Servicio queda en Estatus "Requiere Autorización", habilitando su solicitud manual bajo demanda mediante el mecanismo ya existente.

**RN-27.4** Si, estando en "En Autorización", el autorizador digital rechaza la solicitud, la Solicitud de Servicio transiciona al Estatus ya existente y compartido "Autorización Rechazada".

**RN-27.5** Toda transición conforme a RN-27.2, RN-27.3 o RN-27.4 debe registrarse en la bitácora de estatus de la Solicitud de Servicio y reflejarse en el Estatus y la bitácora del Servicio Cliente relacionado, conforme a la sincronización ya establecida en RF-09.

### Criterios de Aceptación

**CA-27.1.1 — Autorización automática exitosa**
Dado que se genera una Solicitud de Servicio conforme a RF-26
Cuando el sistema registra su autorización digital automáticamente sin errores
Entonces la Solicitud queda en Estatus "En Autorización" sin solicitar confirmación manual.

**CA-27.1.2 — Falla en la autorización automática**
Dado que el registro automático de la autorización digital no puede completarse
Cuando ocurre dicha falla al generarse la Solicitud
Entonces la Solicitud queda en Estatus "Requiere Autorización", disponible para solicitud manual.

**CA-27.1.3 — Rechazo digital**
Dado una Solicitud de Servicio en Estatus "En Autorización"
Cuando el autorizador digital la rechaza
Entonces la Solicitud transiciona a "Autorización Rechazada".

**CA-27.1.4 — Reflejo en Servicio Cliente**
Dado cualquiera de las transiciones anteriores
Cuando ocurre
Entonces queda registrada en la bitácora de la Solicitud y reflejada en el Estatus y la bitácora del Servicio Cliente relacionado.

---

# RF-28 — Acción "Solicitar Análisis Técnico"

| Campo        | Valor        |
|--------------|--------------|
| Prioridad    | Alta         |
| Estado       | Definición   |
| Dependencias | RF-23, RF-25, RF-27 de este documento |

## Objetivo

Incorporar la acción "Solicitar Análisis Técnico" sobre la Solicitud de Servicio, disponible cuando el usuario en sesión pertenece o es hijo del departamento de Innovación, y la Solicitud se encuentra en el Estatus desde el cual arranca cada flujo: "Registrado" si es Proyecto Interno (Flujo A), o "En Autorización" si no lo es (Flujo B, originada desde Servicio Cliente).

## Descripción

Esta acción transiciona la Solicitud de Servicio a "Solicitar Análisis Técnico" (RF-23), dejando constancia en su bitácora y reflejando el movimiento en el Servicio Cliente relacionado (conforme a RF-25 si es Proyecto Interno, o al mecanismo equivalente de RF-27 si no lo es). El Estatus de origen depende del flujo: "Registrado" en el Flujo A, o "En Autorización" en el Flujo B (ver Nota de alcance).

## US-28.1 — Solicitud de análisis técnico

Como usuario de Innovación, quiero solicitar el análisis técnico de una Solicitud de Servicio, sea Proyecto Interno o generada desde Servicio Cliente, para iniciar formalmente su evaluación.

### Reglas de negocio

**RN-28.1** La acción "Solicitar Análisis Técnico" estará disponible únicamente cuando la Solicitud se encuentre en Estatus "Registrado" (si es Proyecto Interno) o en Estatus "En Autorización" (si no es Proyecto Interno).

**RN-28.2** Solo un usuario que pertenezca o sea hijo del departamento de Innovación (mismo criterio ya usado hoy en el sistema para identificar a los empleados de Innovación y Negocios) podrá ver y ejecutar esta acción.

**RN-28.3** Al ejecutarse, la Solicitud transiciona a Estatus "Solicitar Análisis Técnico", quedando registrado en su bitácora de estatus y reflejado en el Estatus y la bitácora del Servicio Cliente relacionado.

**RN-28.4** La acción no estará disponible fuera de los Estatus de origen de RN-28.1, ni para usuarios que no pertenezcan/sean hijos de Innovación.

### Criterios de Aceptación

**CA-28.1.1 — Acción visible y disponible en Proyecto Interno**
Dado una Solicitud de Servicio marcada como Proyecto Interno en Estatus "Registrado", consultada por un usuario perteneciente o hijo de Innovación
Cuando se consulta la Solicitud
Entonces la acción "Solicitar Análisis Técnico" está visible y disponible.

**CA-28.1.2 — Acción visible y disponible en el Flujo B**
Dado una Solicitud de Servicio que no es Proyecto Interno, en Estatus "En Autorización", consultada por un usuario perteneciente o hijo de Innovación
Cuando se consulta la Solicitud
Entonces la acción "Solicitar Análisis Técnico" está visible y disponible.

**CA-28.1.3 — No disponible por Estatus inválido**
Dado una Solicitud de Servicio que no está en el Estatus de origen que corresponde a su flujo (Registrado para Proyecto Interno, En Autorización para las demás)
Cuando se consulta
Entonces la acción no está disponible.

**CA-28.1.4 — No disponible por departamento**
Dado un usuario que no pertenece ni es hijo del departamento de Innovación
Cuando consulta una Solicitud de Servicio en su Estatus de origen correspondiente
Entonces la acción no está disponible.

**CA-28.1.5 — Transición exitosa y reflejo en Servicio Cliente**
Dado que se cumplen las condiciones de disponibilidad
Cuando el usuario ejecuta la acción
Entonces la Solicitud transiciona a "Solicitar Análisis Técnico", queda registrado en su bitácora, y el Servicio Cliente relacionado refleja el mismo Estatus en su Estatus y bitácora.

---

# RF-29 — Acción "Iniciar Análisis Técnico"

| Campo        | Valor        |
|--------------|--------------|
| Prioridad    | Alta         |
| Estado       | Definición   |
| Dependencias | RF-23, RF-25, RF-27, RF-28 de este documento |

## Objetivo

Incorporar la acción "Iniciar Análisis Técnico", que transiciona la Solicitud de Servicio de "Solicitar Análisis Técnico" a "Análisis Técnico" (Estatus ya existente), ejecutada manualmente por un usuario de Innovación.

## Descripción

A diferencia de RF-28, esta acción representa el momento en que Innovación toma efectivamente la Solicitud para analizarla, después de haber sido solicitada. Dado que distintos departamentos dentro de Innovación pueden atender distintos Servicios, esta acción exige adicionalmente que al menos uno de los Servicios registrados en la Solicitud pertenezca al mismo departamento del usuario en sesión, de modo que solo pueda tomarla quien realmente atiende ese tipo de Servicio.

## US-29.1 — Inicio del análisis técnico

Como usuario de Innovación responsable de alguno de los Servicios solicitados, quiero iniciar el análisis técnico de una Solicitud de Servicio ya solicitada, para dejar constancia de que su evaluación está en curso.

### Reglas de negocio

**RN-29.1** La acción "Iniciar Análisis Técnico" estará disponible únicamente cuando el Estatus de la Solicitud sea "Solicitar Análisis Técnico", sea o no Proyecto Interno.

**RN-29.2** Solo un usuario que pertenezca o sea hijo del departamento de Innovación (mismo criterio de RN-28.2) podrá ver y ejecutar esta acción.

**RN-29.3** Adicionalmente a RN-29.2, al menos uno de los Servicios registrados en la Solicitud debe pertenecer al mismo departamento del usuario en sesión; si ninguno de los Servicios registrados pertenece a su departamento, la acción no está disponible para dicho usuario, aunque pertenezca o sea hijo de Innovación.

**RN-29.4** Al ejecutarse, la Solicitud transiciona al Estatus "Análisis Técnico" (ya existente), quedando registrado en su bitácora de estatus y reflejado en el Estatus y la bitácora del Servicio Cliente relacionado.

### Criterios de Aceptación

**CA-29.1.1 — Acción visible y disponible**
Dado una Solicitud de Servicio marcada como Proyecto Interno en Estatus "Solicitar Análisis Técnico", con al menos un Servicio registrado del departamento del usuario en sesión, y dicho usuario perteneciente o hijo de Innovación
Cuando se consulta la Solicitud
Entonces la acción "Iniciar Análisis Técnico" está visible y disponible.

**CA-29.1.2 — No disponible por Estatus inválido**
Dado una Solicitud de Servicio que no está en "Solicitar Análisis Técnico"
Cuando se consulta
Entonces la acción no está disponible.

**CA-29.1.3 — No disponible por departamento**
Dado un usuario que no pertenece ni es hijo del departamento de Innovación
Cuando consulta una Solicitud en "Solicitar Análisis Técnico"
Entonces la acción no está disponible.

**CA-29.1.4 — No disponible si ningún Servicio pertenece al departamento del usuario**
Dado un usuario que pertenece o es hijo del departamento de Innovación, consultando una Solicitud en "Solicitar Análisis Técnico" cuyos Servicios registrados pertenecen todos a un departamento distinto al del usuario
Cuando consulta la Solicitud
Entonces la acción no está disponible.

**CA-29.1.5 — Transición exitosa y reflejo en Servicio Cliente**
Dado que se cumplen las condiciones de disponibilidad
Cuando el usuario ejecuta la acción
Entonces la Solicitud transiciona a "Análisis Técnico", queda registrado en su bitácora, y el Servicio Cliente relacionado refleja el mismo Estatus en su Estatus y bitácora.

---

# RF-30 — Acción "Solicitar Autorización" desde Análisis Técnico

| Campo        | Valor        |
|--------------|--------------|
| Prioridad    | Alta         |
| Estado       | Definición   |
| Dependencias | RF-25, RF-29 de este documento |

## Objetivo

Incorporar la acción "Solicitar Autorización" sobre la Solicitud de Servicio, que transiciona la Solicitud de "Análisis Técnico" a "Solicitud Autorización" (Estatus ya existente en el sistema), como paso previo a la Autorización Interna INN (RF-31).

## Descripción

Una vez concluido el Análisis Técnico, la Solicitud debe pasar formalmente a la espera de la decisión del autorizador de Innovación. El Estatus "Solicitud Autorización" ya existe en el sistema (se usaba hasta ahora en el flujo PMO, hoy obsoleto para esta Solicitud); este RF agrega la acción que lo alcanza desde "Análisis Técnico", aplicable por igual sea o no Proyecto Interno, ya que ninguno de los dos flujos vigentes pasa por los pasos de especificación (PMO) que antes precedían a este Estatus. Al llegar a "Solicitud Autorización", las acciones ya existentes "Autorizar Ejecución del Proyecto" e "Invalidar Ejecución del Proyecto" (RF-31) quedan disponibles sin ningún cambio, exactamente como ya operaban en el flujo PMO.

## US-30.1 — Envío de la Solicitud a Autorización

Como usuario de Innovación responsable de alguno de los Servicios solicitados, quiero enviar a autorización una Solicitud de Servicio que ya concluyó su análisis técnico, para que el autorizador de Innovación decida si continúa o no.

### Reglas de negocio

**RN-30.1** La acción "Solicitar Autorización" estará disponible únicamente cuando el Estatus de la Solicitud sea "Análisis Técnico", sea o no Proyecto Interno.

**RN-30.2** Solo un usuario que pertenezca o sea hijo del departamento de Innovación, y para quien al menos uno de los Servicios registrados en la Solicitud pertenezca a su mismo departamento (mismas condiciones de RN-29.2/RN-29.3), podrá ver y ejecutar esta acción.

**RN-30.3** Al ejecutarse, la Solicitud transiciona al Estatus "Solicitud Autorización" (ya existente), quedando registrado en su bitácora de estatus y reflejado en el Estatus y la bitácora del Servicio Cliente relacionado.

### Criterios de Aceptación

**CA-30.1.1 — Acción visible y disponible**
Dado una Solicitud de Servicio en Estatus "Análisis Técnico", con al menos un Servicio registrado del departamento del usuario en sesión, y dicho usuario perteneciente o hijo de Innovación
Cuando se consulta la Solicitud
Entonces la acción "Solicitar Autorización" está visible y disponible.

**CA-30.1.2 — No disponible por Estatus inválido**
Dado una Solicitud de Servicio que no está en "Análisis Técnico"
Cuando se consulta
Entonces la acción no está disponible.

**CA-30.1.3 — No disponible por departamento**
Dado un usuario que no pertenece ni es hijo del departamento de Innovación, o para quien ningún Servicio registrado pertenece a su departamento
Cuando consulta una Solicitud en "Análisis Técnico"
Entonces la acción no está disponible.

**CA-30.1.4 — Transición exitosa y reflejo en Servicio Cliente**
Dado que se cumplen las condiciones de disponibilidad
Cuando el usuario ejecuta la acción
Entonces la Solicitud transiciona a "Solicitud Autorización", queda registrado en su bitácora, y el Servicio Cliente relacionado refleja el mismo Estatus en su Estatus y bitácora.

---

# RF-31 — Autorización Interna INN sobre la Solicitud de Servicio

| Campo        | Valor        |
|--------------|--------------|
| Prioridad    | Alta         |
| Estado       | Definición   |
| Dependencias | RF-30 de este documento |

## Objetivo

Confirmar que las acciones ya existentes "Autorizar Ejecución del Proyecto" e "Invalidar Ejecución del Proyecto" (Autorización Interna INN), que ya operan a partir del Estatus "Solicitud Autorización", aplican sin ningún cambio a ambos flujos vigentes de esta Solicitud (Proyecto Interno y Flujo B), exigiendo únicamente que su resultado se refleje en el Servicio Cliente relacionado.

## Descripción

El sistema ya cuenta con estas dos acciones, protegidas por el permiso especial de Autorizador de Proyectos, que a partir del Estatus "Solicitud Autorización" transicionan la Solicitud a "Autorizado" o a "Inviable", registrando al responsable de Innovación que autoriza (campo "Autoriza I&N"). Este RF no modifica dicho mecanismo en absoluto: al llegar a "Solicitud Autorización" mediante RF-30, la Solicitud queda sujeta exactamente a la misma Autorización Interna INN, sea o no Proyecto Interno. Este RF únicamente exige que su resultado se refleje en el Servicio Cliente relacionado.

Conforme a la decisión de diseño confirmada con negocio (Nota de alcance previa a RF-23, punto 7), el resultado "Inviable" de esta acción es definitivo y cumple el papel del nodo "Autorización Rechazada INN" de los diagramas de referencia; no se crea un Estatus adicional.

## US-31.1 — Resolución de la Autorización Interna INN desde Solicitud Autorización

Como autorizador de Innovación, quiero autorizar o rechazar la ejecución de una Solicitud de Servicio que ya fue enviada a autorización, para decidir si continúa su flujo o se da por no viable.

### Reglas de negocio

**RN-31.1** Las acciones ya existentes de Autorización Interna INN ("Autorizar Ejecución del Proyecto" / "Invalidar Ejecución del Proyecto") aplican sin ningún cambio, sea o no Proyecto Interno la Solicitud; su condición de disponibilidad (Estatus "Solicitud Autorización") y su permiso siguen siendo exactamente los mismos que ya existen hoy.

**RN-31.2** Se reutiliza, sin modificarse, el permiso especial de Autorizador de Proyectos ya exigido hoy por estas acciones.

**RN-31.3** Al autorizarse, la Solicitud transiciona a Estatus "Autorizado" (equivalente a "Autorizado INN" de los diagramas de referencia), registrando al responsable de Innovación que autoriza, conforme al comportamiento ya existente.

**RN-31.4** Al rechazarse (invalidarse), la Solicitud transiciona a Estatus "Inviable", conforme al comportamiento ya existente, interpretado como equivalente a "Autorización Rechazada INN".

**RN-31.5** Ambos resultados deben quedar registrados en la bitácora de estatus de la Solicitud y reflejados en el Estatus y la bitácora del Servicio Cliente relacionado.

### Criterios de Aceptación

**CA-31.1.1 — Autorización disponible desde Solicitud Autorización**
Dado una Solicitud de Servicio en Estatus "Solicitud Autorización" y un usuario con el permiso especial de Autorizador de Proyectos
Cuando consulta la Solicitud
Entonces las acciones de Autorización Interna INN están disponibles.

**CA-31.1.2 — Autorización exitosa**
Dado lo anterior
Cuando el usuario autoriza la ejecución
Entonces la Solicitud transiciona a "Autorizado", queda registrado el responsable de Innovación que autoriza, y el Servicio Cliente relacionado refleja el mismo Estatus en su Estatus y bitácora.

**CA-31.1.3 — Rechazo (Inviable)**
Dado lo mismo
Cuando el usuario invalida/rechaza la ejecución
Entonces la Solicitud transiciona a "Inviable", quedando registrado en su bitácora, y el Servicio Cliente relacionado refleja el mismo Estatus en su Estatus y bitácora.

**CA-31.1.4 — No disponible sin permiso**
Dado un usuario sin el permiso especial de Autorizador de Proyectos
Cuando consulta una Solicitud en "Solicitud Autorización"
Entonces las acciones de Autorización Interna INN no están disponibles.

---

# RF-32 — Acción "Pasar a En Espera"

| Campo        | Valor        |
|--------------|--------------|
| Prioridad    | Media        |
| Estado       | Definición   |
| Dependencias | RF-31 de este documento |

## Objetivo

Incorporar una acción manual, aplicable a ambos flujos (Proyecto Interno y Flujo B) y protegida por un permiso especial propio, que transicione la Solicitud de Servicio de "Autorizado" a "En Espera" (ya existente).

## Descripción

A diferencia del antiguo flujo PMO (hoy obsoleto, donde "Espera" se alcanzaba mediante acciones de PMO condicionadas a Estatus que ya no se utilizan), ambos flujos vigentes de esta Solicitud requieren una acción propia para esta transición, dado que negocio confirmó que no es automática. Esta acción queda protegida por un permiso especial nuevo, el permiso especial de Avance de Ejecución, distinto del permiso de Autorizador de Proyectos ya usado en RF-31.

## US-32.1 — Paso a En Espera tras la autorización interna

Como responsable de dar seguimiento al avance de la ejecución, quiero pasar a "En Espera" una Solicitud de Servicio ya autorizada, para indicar que aguarda su turno antes de iniciar su ejecución.

### Reglas de negocio

**RN-32.1** La acción "Pasar a En Espera" estará disponible únicamente cuando el Estatus de la Solicitud sea "Autorizado", sea o no Proyecto Interno.

**RN-32.2** Solo un usuario con el permiso especial de Avance de Ejecución (permiso nuevo, exclusivo de esta acción y de "Pasar a En Proceso", RF-33) podrá ver y ejecutar esta acción.

**RN-32.3** Al ejecutarse, la Solicitud transiciona a Estatus "En Espera", quedando registrado en su bitácora de estatus y reflejado en el Estatus y la bitácora del Servicio Cliente relacionado.

### Criterios de Aceptación

**CA-32.1.1 — Acción visible y disponible**
Dado una Solicitud de Servicio en Estatus "Autorizado", consultada por un usuario con el permiso especial de Avance de Ejecución
Cuando se consulta la Solicitud
Entonces la acción "Pasar a En Espera" está visible y disponible.

**CA-32.1.2 — No disponible por Estatus inválido**
Dado una Solicitud que no está en "Autorizado"
Cuando se consulta
Entonces la acción no está disponible.

**CA-32.1.3 — No disponible sin permiso**
Dado un usuario sin el permiso especial de Avance de Ejecución
Cuando consulta una Solicitud en "Autorizado"
Entonces la acción no está disponible.

**CA-32.1.4 — Transición exitosa y reflejo en Servicio Cliente**
Dado que se cumplen las condiciones de disponibilidad
Cuando el usuario ejecuta la acción
Entonces la Solicitud transiciona a "En Espera", queda registrado en su bitácora, y el Servicio Cliente relacionado refleja el mismo Estatus en su Estatus y bitácora.

---

# RF-33 — Acción "Pasar a En Proceso"

| Campo        | Valor        |
|--------------|--------------|
| Prioridad    | Media        |
| Estado       | Definición   |
| Dependencias | RF-32 de este documento |

## Objetivo

Incorporar una acción manual, aplicable a ambos flujos y protegida por el mismo permiso especial de RF-32, que transicione la Solicitud de Servicio de "En Espera" a "En Proceso" (ya existente).

## Descripción

Igual que RF-32, negocio confirmó que esta transición es manual y no automática, y queda protegida por el mismo permiso especial de Avance de Ejecución.

## US-33.1 — Inicio del proceso de ejecución

Como responsable de dar seguimiento al avance de la ejecución, quiero pasar a "En Proceso" una Solicitud de Servicio que estaba en espera, para iniciar formalmente su ejecución.

### Reglas de negocio

**RN-33.1** La acción "Pasar a En Proceso" estará disponible únicamente cuando el Estatus de la Solicitud sea "En Espera", sea o no Proyecto Interno.

**RN-33.2** Solo un usuario con el permiso especial de Avance de Ejecución (mismo permiso de RN-32.2) podrá ver y ejecutar esta acción.

**RN-33.3** Al ejecutarse, la Solicitud transiciona a Estatus "En Proceso", quedando registrado en su bitácora de estatus y reflejado en el Estatus y la bitácora del Servicio Cliente relacionado.

### Criterios de Aceptación

**CA-33.1.1 — Acción visible y disponible**
Dado una Solicitud de Servicio en Estatus "En Espera", consultada por un usuario con el permiso especial de Avance de Ejecución
Cuando se consulta la Solicitud
Entonces la acción "Pasar a En Proceso" está visible y disponible.

**CA-33.1.2 — No disponible por Estatus inválido**
Dado una Solicitud que no está en "En Espera"
Cuando se consulta
Entonces la acción no está disponible.

**CA-33.1.3 — No disponible sin permiso**
Dado un usuario sin el permiso especial de Avance de Ejecución
Cuando consulta una Solicitud en "En Espera"
Entonces la acción no está disponible.

**CA-33.1.4 — Transición exitosa y reflejo en Servicio Cliente**
Dado que se cumplen las condiciones de disponibilidad
Cuando el usuario ejecuta la acción
Entonces la Solicitud transiciona a "En Proceso", queda registrado en su bitácora, y el Servicio Cliente relacionado refleja el mismo Estatus en su Estatus y bitácora.

---

# RF-34 — Aplicabilidad de cierre, Stop Estratégico y cancelación ya existentes

| Campo        | Valor        |
|--------------|--------------|
| Prioridad    | Alta         |
| Estado       | Definición   |
| Dependencias | RF-23, RF-33 de este documento |

## Objetivo

Confirmar que las acciones ya existentes de cierre ("Completar Proyecto"), "Stop Estratégico"/su reverso, y cancelación aplican, con un único ajuste en el Estatus resultante del cierre, a ambos flujos vigentes de esta Solicitud de Servicio, exigiendo además que su resultado se refleje en el Servicio Cliente relacionado.

## Descripción

Las acciones "Stop Estratégico" (protegida por su permiso especial ya existente) y su reverso a "Proceso", así como la cancelación ya existente desde "Registrado" (disponible conforme a las reglas de cancelación ya existentes), operan hoy de forma genérica sobre el Estatus actual de la Solicitud, sin distinguir el flujo del que proviene, y este RF no modifica su comportamiento ni sus permisos. La acción "Completar Proyecto" también se reutiliza sin cambios en su permiso ni en su condición de disponibilidad, pero ahora debe transicionar siempre al Estatus "Entregado" (RF-23) en lugar de "Completado", dado que el antiguo flujo PMO que usaba "Completado" queda obsoleto (ver Nota de alcance, Decisión 11) y ambos flujos vigentes usan "Entregado" como cierre exitoso. En los tres casos, el resultado se refleja en el Servicio Cliente relacionado.

## US-34.1 — Reflejo del cierre, Stop Estratégico y cancelación en el Servicio Cliente

Como analista de negocio, quiero que las acciones de cierre, detención estratégica y cancelación ya existentes, al ejecutarse sobre esta Solicitud de Servicio, reflejen su resultado en el Servicio Cliente relacionado, para mantener la trazabilidad completa del ciclo de vida.

### Reglas de negocio

**RN-34.1** La acción "Completar Proyecto" se reutiliza sin cambios en su permiso ni en su condición de disponibilidad; transiciona de "En Proceso" a "Entregado" (RF-23) en lugar de "Completado", y dicho resultado se refleja en el Estatus y la bitácora del Servicio Cliente relacionado.

**RN-34.2** La acción "Stop Estratégico" (Estatus "En Proceso" → "Stop Estratégico") y su reverso a "En Proceso" aplican sin cambios; cada transición se refleja en el Estatus y la bitácora del Servicio Cliente relacionado.

**RN-34.3** La cancelación ya existente desde "Registrado" aplica sin cambios; su resultado se refleja en el Estatus y la bitácora del Servicio Cliente relacionado.

**RN-34.4** Este RF no modifica los permisos, condiciones de disponibilidad, ni el comportamiento propio de estas tres acciones; su alcance se limita a exigir el reflejo en el Servicio Cliente y, para el cierre, el uso de "Entregado" en lugar de "Completado".

### Criterios de Aceptación

**CA-34.1.1 — Cierre reflejado en Servicio Cliente**
Dado una Solicitud de Servicio en "En Proceso"
Cuando se ejecuta la acción "Completar Proyecto"
Entonces la Solicitud transiciona a "Entregado" (no a "Completado") y el Servicio Cliente relacionado refleja el mismo Estatus en su Estatus y bitácora.

**CA-34.1.2 — Stop Estratégico reflejado en Servicio Cliente**
Dado una Solicitud de Servicio en "En Proceso" y un usuario con el permiso especial de Stop Estratégico
Cuando se ejecuta la acción "Stop Estratégico"
Entonces la Solicitud transiciona a "Stop Estratégico" y el Servicio Cliente relacionado refleja el mismo Estatus en su Estatus y bitácora.

**CA-34.1.3 — Reverso de Stop Estratégico reflejado en Servicio Cliente**
Dado una Solicitud de Servicio en "Stop Estratégico"
Cuando se ejecuta la acción de reverso a "En Proceso"
Entonces la Solicitud regresa a "En Proceso" y el Servicio Cliente relacionado refleja el mismo Estatus en su Estatus y bitácora.

**CA-34.1.4 — Cancelación reflejada en Servicio Cliente**
Dado una Solicitud de Servicio en "Registrado"
Cuando se ejecuta la cancelación ya existente
Entonces la Solicitud transiciona a "Cancelado" y el Servicio Cliente relacionado refleja el mismo Estatus en su Estatus y bitácora.

---

**Regla transversal de esta sección (RF-23 a RF-34):**
RF-28 a RF-34 aplican por igual a ambos flujos vigentes de esta Solicitud de Servicio (Proyecto Interno y Flujo B), a partir de "Análisis Técnico". El reflejo de sus transiciones en el Servicio Cliente relacionado se apoya en RF-25 (Proyecto Interno) o en el mecanismo equivalente de RF-26/RF-27 (Flujo B), según corresponda. Ambos flujos reemplazan por completo el ciclo de Estatus ya existente antes de este documento (Decisión 11 de la Nota de alcance), el cual queda obsoleto para esta Solicitud de Servicio.

---

## Nota de alcance — Estatus de la Solicitud de Servicio de Equipo de Cómputo (RF-35 a RF-39)

Los RF-35 a RF-39 extienden el mismo mecanismo de Estatus por catálogo, ya construido en este documento, a la Solicitud de Servicio (Gestión de Proyectos) cuando esta es de tipo Equipo de Cómputo, es decir, cuando cuenta con al menos un registro de detalle **SolicitudServicioEquipoComputo** (identificado hoy en el sistema mediante las propiedades ya existentes `EsSolicitudComputo`/`EsSolicitudConEquipoComputo`). Hoy, para este tipo de Solicitud, el Estatus de la Solicitud de Servicio (el "maestro") se mueve con valores propios del ciclo antiguo (por ejemplo "Solicitud Revisión", "Revisado"), determinados por el propio detalle; este RF sustituye esos valores del maestro por el mismo flujo de Estatus compartido ya utilizado por el Flujo B de RF-26 a RF-34, hasta "Análisis Técnico", seguido de una convergencia directa a "En Proceso" y "Entregado" sin pasar por Autorización Interna INN, Stop Estratégico ni En Espera (pasos exclusivos del flujo de Proyectos, sin equivalente de negocio para Equipo de Cómputo).

```mermaid
stateDiagram-v2
    direction LR

    [*] --> Registrado

    Registrado --> InvestigacionCAU

    InvestigacionCAU --> Cancelado
    InvestigacionCAU --> RequiereAutorizacion

    RequiereAutorizacion --> EnAutorizacion
    EnAutorizacion --> AutorizacionRechazada
    EnAutorizacion --> AnalisisTecnico

    AnalisisTecnico --> EnProceso

    EnProceso --> Entregado

    Cancelado --> [*]
    AutorizacionRechazada --> [*]
    Entregado --> [*]
```

**Regla fundamental de esta sección:** este flujo aplica exclusivamente al Estatus de la Solicitud de Servicio (el maestro); el ciclo de vida propio de cada registro **SolicitudServicioEquipoComputo** (Registrada, Solicitud Revisión, Requiere Autorización, En Autorización, Autorizado, Autorización Inválida, Revisado, Pendiente Surtir, Proceso Compra, Soporte, Esperando Usuario, Entregado, Rechazado, Cancelado), su bitácora propia (`BitacoraComputo`) y el cálculo de avance del Servicio relacionado (`CalculaAvanceServicioRelacionado`) continúan operando exactamente igual que hoy, sin ningún cambio; los RF-35 a RF-39 únicamente agregan, por encima de ese detalle, la sincronización del Estatus del maestro.

### Decisiones de diseño confirmadas con negocio

1. Todos los Estatus de este flujo ("Registrado", "Investigación CAU", "Cancelado", "Requiere Autorización", "En Autorización", "Autorización Rechazada", "Análisis Técnico", "En Proceso", "Entregado") ya existen en el catálogo de Estados (RF-01/RF-02) por haberse dado de alta para ServicioCliente/Ticket (RF-05, RF-09, RF-22) y para la Solicitud de Servicio de Proyectos (RF-23, RF-28, RF-29, RF-33); no se requiere el alta de ningún Estado nuevo para esta sección.
2. "Autorización Rechazada" de este flujo es el Estatus compartido y ya existente (el mismo de RF-09/RF-19/RF-20/RF-21/RF-27), aplicado ahora también al maestro de la Solicitud de Servicio de Equipo de Cómputo; es un Estatus distinto y no relacionado con "Autorización Inválida", propio del detalle `SolicitudServicioEquipoComputo` (`BeforeCancelAuthorization`), el cual conserva su significado actual sin cambios.
3. Dado que una Solicitud de Servicio de Equipo de Cómputo puede tener varios registros de detalle (varios equipos solicitados en la misma Solicitud), el Estatus del maestro se determina por agregación sobre el conjunto de sus registros `SolicitudServicioEquipoComputo` activos (no cancelados ni rechazados), conforme a las reglas de RF-36 y RF-39: se avanza al primer Estatus que alcance cualquiera de los detalles (criterio "al menos uno") y se cierra únicamente cuando la totalidad de ellos lo alcanza (criterio "todos"), replicando el mismo criterio "todos" ya utilizado hoy por el sistema para la cancelación total (`Master.EquipoComputo.All(...)`).
4. No existen "Análisis Técnico → Solicitud Autorización → Autorizado INN → En Espera" ni "Stop Estratégico" para este flujo: al concluir el Análisis Técnico, la Solicitud pasa directamente a "En Proceso" (RF-38); negocio confirmó que no aplican para Equipo de Cómputo por no existir hoy una autorización interna adicional distinta de la autorización digital ya cubierta en "Requiere Autorización"/"En Autorización".

---

# RF-35 — Sincronización del Estatus de la Solicitud de Servicio de Equipo de Cómputo con el Servicio Cliente durante Registrado e Investigación CAU

| Campo        | Valor        |
|--------------|--------------|
| Prioridad    | Alta         |
| Estado       | Definición   |
| Dependencias | RF-05, RF-06, RF-08, RF-09, RF-22 de este documento; la determinación de "tipo de servicio requiere equipo" se documenta en RF-47 |

## Objetivo

Establecer que la Solicitud de Servicio de Equipo de Cómputo, generada desde el wizard de Monitor CAU (RF-08) a partir de un Servicio Cliente, refleja el Estatus de dicho Servicio Cliente mientras este se encuentra en "Registrado" o "Investigación CAU", incluyendo su cancelación desde esa fase, de la misma forma en que RF-26 lo establece para la Solicitud de Servicio de Proyectos.

## Descripción

El wizard de Monitor CAU (RF-08) ya genera, junto con el registro de `SolicitudServicioEquipoComputo`, la Solicitud de Servicio (maestro) que lo contiene, a partir de un Servicio Cliente cuyo tipo de servicio elegido requiere equipo (`RequiereEquipo`). Mientras el Servicio Cliente se encuentre en "Registrado" o "Investigación CAU", la Solicitud de Servicio de Equipo de Cómputo no ejecuta lógica propia: su Estatus es un reflejo directo del Estatus del Servicio Cliente, incluyendo la cancelación heredada desde "Investigación CAU" (RF-22). La lógica propia de la Solicitud inicia hasta que se le intenta la autorización digital automática (RF-36).

## US-35.1 — Reflejo del Estatus del Servicio Cliente en la Solicitud de Servicio de Equipo de Cómputo

Como analista de negocio, quiero que la Solicitud de Servicio de Equipo de Cómputo generada desde un Servicio Cliente refleje su Estatus mientras este se encuentra en "Registrado" o "Investigación CAU", para contar con trazabilidad completa desde el origen de la petición.

### Reglas de negocio

**RN-35.1** Mientras el Servicio Cliente se encuentra en Estatus "Registrado" o "Investigación CAU", la Solicitud de Servicio de Equipo de Cómputo relacionada refleja el mismo Estatus en su propio Estatus de maestro, sin ejecutar ninguna acción o lógica propia adicional.

**RN-35.2** Todo reflejo de Estatus conforme a RN-35.1 debe registrarse en la bitácora de estatus de la Solicitud de Servicio.

**RN-35.3** Si el Servicio Cliente se cancela desde "Registrado" o "Investigación CAU" (RF-22), la Solicitud de Servicio relacionada refleja el mismo Estatus "Cancelado", quedando registrado en su bitácora.

**RN-35.4** Esta regla no modifica el Estatus propio de cada registro `SolicitudServicioEquipoComputo` del detalle, el cual sigue su ciclo actual sin cambios.

### Criterios de Aceptación

**CA-35.1.1 — Reflejo durante Registrado e Investigación CAU**
Dado un Servicio Cliente que genera, mediante el wizard de RF-08, una Solicitud de Servicio de Equipo de Cómputo
Cuando el Servicio Cliente se encuentra en "Registrado" o transiciona a "Investigación CAU" (RF-05)
Entonces la Solicitud de Servicio refleja el mismo Estatus, quedando registrado en su propia bitácora.

**CA-35.1.2 — Cancelación heredada**
Dado lo anterior, con el Servicio Cliente en "Registrado" o "Investigación CAU"
Cuando el Servicio Cliente se cancela conforme a RF-22
Entonces la Solicitud de Servicio relacionada transiciona a "Cancelado", quedando registrado en su bitácora.

**CA-35.1.3 — Sin efecto en el detalle**
Dado lo anterior
Cuando ocurre cualquiera de las transiciones descritas
Entonces el Estatus de cada registro `SolicitudServicioEquipoComputo` del detalle no se modifica por esta regla.

---

# RF-36 — Sincronización de la Solicitud de Servicio de Equipo de Cómputo con la autorización digital del detalle (Requiere Autorización / En Autorización / Autorización Rechazada)

| Campo        | Valor        |
|--------------|--------------|
| Prioridad    | Alta         |
| Estado       | Definición   |
| Dependencias | RF-09, RF-35 de este documento |

## Objetivo

Sincronizar el Estatus de la Solicitud de Servicio de Equipo de Cómputo (maestro) con el resultado de la autorización digital, ya existente, de sus registros de detalle, de modo que el maestro transicione a "Requiere Autorización", "En Autorización" o "Autorización Rechazada" reflejando el estado agregado del conjunto de equipos solicitados.

## Descripción

El sistema ya ejecuta la autorización digital a nivel de detalle: cada `SolicitudServicioEquipoComputo` en Estatus "Requiere Autorización" es enviado, junto con los demás detalles pendientes de la misma Solicitud, en un único documento de autorización genérica (`AutorizacionDetalle`); al enviarse, cada detalle pasa a "En Autorización" (`BeforeCommitAuthorization`), y al rechazarse o invalidarse la autorización, el detalle pasa a "Autorización Inválida" (`BeforeCancelAuthorization`). Este RF exige que dicho ciclo, ya existente a nivel de detalle, se refleje en el Estatus del maestro conforme al criterio de agregación de la Nota de alcance (punto 3): "al menos uno" para avanzar, "todos" para el rechazo total.

## US-36.1 — Reflejo agregado de la autorización digital del detalle en el maestro

Como analista de negocio, quiero que la Solicitud de Servicio de Equipo de Cómputo refleje, en su propio Estatus, el resultado agregado de la autorización digital de sus registros de detalle, para dar seguimiento a la Solicitud completa sin revisar cada equipo por separado.

### Reglas de negocio

**RN-36.1** La Solicitud de Servicio transiciona a "Requiere Autorización" cuando al menos uno de sus registros `SolicitudServicioEquipoComputo` activos (no cancelados ni rechazados) alcanza el Estatus "Requiere Autorización" (conforme al mecanismo ya existente, `RequiereAutorizacionEquipoComputo`).

**RN-36.2** La Solicitud de Servicio transiciona a "En Autorización" cuando se envía el documento de autorización genérica que agrupa a sus registros de detalle pendientes (`BeforeCommitAuthorization`), conforme al mecanismo ya existente.

**RN-36.3** La Solicitud de Servicio transiciona al Estatus ya existente y compartido "Autorización Rechazada" cuando el autorizador digital rechaza o invalida la autorización (`BeforeCancelAuthorization`) para la totalidad de los registros de detalle activos incluidos en dicha autorización; si únicamente una parte de los registros incluidos es rechazada mientras otros permanecen pendientes o autorizados, la Solicitud permanece en "En Autorización" hasta que se resuelvan los restantes.

**RN-36.4** Toda transición conforme a RN-36.1, RN-36.2 o RN-36.3 debe registrarse en la bitácora de estatus de la Solicitud de Servicio y reflejarse en el Estatus y la bitácora del Servicio Cliente relacionado, conforme al mismo mecanismo ya establecido en RF-09 y RF-27.

**RN-36.5** Esta regla no modifica el Estatus propio ("Requiere Autorización", "En Autorización" o "Autorización Inválida") de cada registro `SolicitudServicioEquipoComputo` del detalle, el cual sigue determinado por el mecanismo ya existente.

### Criterios de Aceptación

**CA-36.1.1 — Requiere Autorización**
Dado una Solicitud de Servicio de Equipo de Cómputo con al menos un registro de detalle que alcanza "Requiere Autorización"
Cuando dicho detalle transiciona
Entonces la Solicitud de Servicio transiciona a "Requiere Autorización", quedando registrado en su bitácora y reflejado en el Servicio Cliente relacionado.

**CA-36.1.2 — En Autorización**
Dado lo anterior
Cuando se envía el documento de autorización genérica que agrupa los detalles pendientes
Entonces la Solicitud de Servicio transiciona a "En Autorización".

**CA-36.1.3 — Autorización Rechazada por rechazo total**
Dado una Solicitud de Servicio en "En Autorización" cuyos registros de detalle incluidos en la autorización son, en su totalidad, rechazados o invalidados
Cuando ocurre dicho rechazo
Entonces la Solicitud de Servicio transiciona a "Autorización Rechazada".

**CA-36.1.4 — Permanece En Autorización ante rechazo parcial**
Dado una Solicitud de Servicio en "En Autorización" con varios registros de detalle incluidos en la autorización
Cuando solo una parte de ellos es rechazada, permaneciendo otros pendientes o autorizados
Entonces la Solicitud de Servicio permanece en "En Autorización".

**CA-36.1.5 — Sin efecto en el Estatus propio del detalle**
Dado cualquiera de las transiciones anteriores
Cuando ocurre
Entonces el Estatus propio de cada registro `SolicitudServicioEquipoComputo` no se modifica por esta regla, más allá del ya determinado por el mecanismo de autorización existente.

---

# RF-37 — Acción "Iniciar Análisis Técnico" sobre la Solicitud de Servicio de Equipo de Cómputo

| Campo        | Valor        |
|--------------|--------------|
| Prioridad    | Media        |
| Estado       | Definición   |
| Dependencias | RF-29, RF-36 de este documento |

## Objetivo

Incorporar, sobre la Solicitud de Servicio de Equipo de Cómputo, la acción "Iniciar Análisis Técnico" (Estatus ya existente, reutilizado de RF-29), que transiciona el maestro de "En Autorización" a "Análisis Técnico" una vez resuelta favorablemente la autorización digital de al menos uno de sus registros de detalle.

## Descripción

A diferencia del Flujo B de la Solicitud de Servicio de Proyectos (RF-29), donde la acción exige pertenencia al departamento de Innovación, para Equipo de Cómputo esta acción la ejecuta el personal de Sistemas/CAU responsable de dar seguimiento a la atención del equipo, una vez que al menos un registro de detalle cuenta con autorización digital resuelta favorablemente (Estatus "Autorizado" del detalle).

## US-37.1 — Inicio del análisis técnico del equipo de cómputo

Como analista de Sistemas/CAU, quiero iniciar el análisis técnico de una Solicitud de Servicio de Equipo de Cómputo ya autorizada digitalmente, para dejar constancia de que su atención está en curso.

### Reglas de negocio

**RN-37.1** La acción "Iniciar Análisis Técnico" estará disponible únicamente cuando el Estatus de la Solicitud de Servicio sea "En Autorización" y al menos uno de sus registros de detalle activos haya resuelto favorablemente su autorización digital (Estatus "Autorizado" del detalle).

**RN-37.2** Solo un usuario con el permiso especial de CAU (el mismo ya utilizado en RF-05 y RF-10) podrá ver y ejecutar esta acción.

**RN-37.3** Al ejecutarse, la Solicitud de Servicio transiciona al Estatus "Análisis Técnico" (ya existente, RF-23), quedando registrado en su bitácora de estatus y reflejado en el Estatus y la bitácora del Servicio Cliente relacionado.

### Criterios de Aceptación

**CA-37.1.1 — Acción visible y disponible**
Dado una Solicitud de Servicio de Equipo de Cómputo en "En Autorización" con al menos un registro de detalle en Estatus "Autorizado", consultada por un usuario con el permiso especial de CAU
Cuando se consulta la Solicitud
Entonces la acción "Iniciar Análisis Técnico" está visible y disponible.

**CA-37.1.2 — No disponible por Estatus inválido**
Dado una Solicitud que no está en "En Autorización", o que no tiene ningún registro de detalle en "Autorizado"
Cuando se consulta
Entonces la acción no está disponible.

**CA-37.1.3 — No disponible sin permiso**
Dado un usuario sin el permiso especial de CAU
Cuando consulta una Solicitud en condiciones de RN-37.1
Entonces la acción no está disponible.

**CA-37.1.4 — Transición exitosa y reflejo en Servicio Cliente**
Dado que se cumplen las condiciones de disponibilidad
Cuando el usuario ejecuta la acción
Entonces la Solicitud transiciona a "Análisis Técnico", queda registrado en su bitácora, y el Servicio Cliente relacionado refleja el mismo Estatus en su Estatus y bitácora.

---

# RF-38 — Transición automática a "En Proceso" al iniciar la atención operativa del detalle

| Campo        | Valor        |
|--------------|--------------|
| Prioridad    | Media        |
| Estado       | Definición   |
| Dependencias | RF-37 de este documento |

## Objetivo

Transicionar automáticamente la Solicitud de Servicio de Equipo de Cómputo de "Análisis Técnico" a "En Proceso" (ya existente) cuando al menos uno de sus registros de detalle avanza a alguno de los Estatus operativos ya existentes ("Revisado", "Pendiente Surtir", "Proceso Compra", "Soporte" o "Esperando Usuario"), sin requerir una acción manual adicional.

## Descripción

El detalle `SolicitudServicioEquipoComputo` ya avanza por sus propios Estatus operativos conforme se gestiona cada equipo (compra, soporte, configuración), y dicho avance ya alimenta el cálculo de porcentaje de avance del Servicio relacionado (`CalculaAvanceServicioRelacionado`), sin cambios de este RF. Este RF únicamente exige que, la primera vez que cualquiera de esos Estatus operativos se alcance en algún registro de detalle, el maestro de la Solicitud de Servicio transicione de "Análisis Técnico" a "En Proceso", reflejando que la atención operativa del equipo ya inició.

## US-38.1 — Transición automática del maestro a En Proceso

Como analista de negocio, quiero que la Solicitud de Servicio de Equipo de Cómputo transicione automáticamente a "En Proceso" en cuanto inicia la atención operativa de alguno de sus equipos, para reflejar el avance real sin depender de una acción manual adicional.

### Reglas de negocio

**RN-38.1** Cuando la Solicitud de Servicio se encuentra en Estatus "Análisis Técnico" y alguno de sus registros de detalle activos transiciona, por primera vez, a cualquiera de los Estatus ya existentes "Revisado", "Pendiente Surtir", "Proceso Compra", "Soporte" o "Esperando Usuario", el sistema transiciona automáticamente el maestro a "En Proceso".

**RN-38.2** Esta transición es automática; no requiere ninguna acción manual ni permiso especial adicional.

**RN-38.3** Dicha transición debe registrarse en la bitácora de estatus de la Solicitud de Servicio y reflejarse en el Estatus y la bitácora del Servicio Cliente relacionado.

**RN-38.4** Esta regla no modifica el cálculo de avance del Servicio relacionado (`CalculaAvanceServicioRelacionado`) ni el Estatus propio de cada registro de detalle, los cuales continúan operando sin cambios.

### Criterios de Aceptación

**CA-38.1.1 — Transición automática exitosa**
Dado una Solicitud de Servicio de Equipo de Cómputo en "Análisis Técnico"
Cuando alguno de sus registros de detalle transiciona por primera vez a "Revisado", "Pendiente Surtir", "Proceso Compra", "Soporte" o "Esperando Usuario"
Entonces la Solicitud transiciona automáticamente a "En Proceso", quedando registrado en su bitácora y reflejado en el Servicio Cliente relacionado.

**CA-38.1.2 — Sin efecto en el avance del detalle**
Dado lo anterior
Cuando ocurre la transición del maestro
Entonces el cálculo de avance del Servicio relacionado y el Estatus propio del registro de detalle no se ven alterados por esta regla.

**CA-38.1.3 — Sin retroceso**
Dado una Solicitud de Servicio ya en "En Proceso"
Cuando alguno de sus registros de detalle transiciona nuevamente entre los Estatus operativos listados en RN-38.1
Entonces la Solicitud permanece en "En Proceso", sin volver a ejecutar la transición.

---

# RF-39 — Transición a "Entregado" al completarse la totalidad de los Equipos de Cómputo de la Solicitud

| Campo        | Valor        |
|--------------|--------------|
| Prioridad    | Alta         |
| Estado       | Definición   |
| Dependencias | RF-38 de este documento |

## Objetivo

Transicionar automáticamente la Solicitud de Servicio de Equipo de Cómputo de "En Proceso" a "Entregado" (ya existente, RF-23) cuando la totalidad de sus registros de detalle activos alcanza el Estatus "Entregado", replicando para el cierre exitoso el mismo criterio "todos" que el sistema ya utiliza hoy para la cancelación total del maestro.

## Descripción

El detalle `SolicitudServicioEquipoComputo` ya transiciona a "Entregado" de forma individual por cada equipo, y dicho Estatus ya alimenta el 100% del cálculo de avance del Servicio relacionado (`CalculaAvanceServicioRelacionado`). Este RF exige que, cuando la totalidad de los registros de detalle activos (no cancelados ni rechazados) de la Solicitud alcanza "Entregado", el maestro transicione automáticamente a "Entregado", cerrando el ciclo de vida de la Solicitud de Servicio.

## US-39.1 — Cierre automático de la Solicitud al completarse todos los equipos

Como analista de negocio, quiero que la Solicitud de Servicio de Equipo de Cómputo se cierre automáticamente en "Entregado" cuando todos sus equipos hayan sido entregados, para contar con un cierre consistente sin depender de una acción manual adicional.

### Reglas de negocio

**RN-39.1** Cuando la totalidad de los registros de detalle activos (no cancelados ni rechazados) de una Solicitud de Servicio de Equipo de Cómputo alcanza el Estatus "Entregado", el sistema transiciona automáticamente el maestro a "Entregado".

**RN-39.2** Esta transición es automática; no requiere ninguna acción manual ni permiso especial adicional.

**RN-39.3** Dicha transición debe registrarse en la bitácora de estatus de la Solicitud de Servicio y reflejarse en el Estatus y la bitácora del Servicio Cliente relacionado.

**RN-39.4** "Entregado" es terminal para este flujo: no se define ninguna acción de reversa a partir de él.

**RN-39.5** Si, al momento de completarse la totalidad de los registros activos, la Solicitud cuenta con registros de detalle en "Cancelado" o "Rechazado", estos se excluyen del criterio de RN-39.1 sin impedir el cierre, siempre que exista al menos un registro de detalle activo entregado.

### Criterios de Aceptación

**CA-39.1.1 — Cierre automático exitoso**
Dado una Solicitud de Servicio de Equipo de Cómputo en "En Proceso" con dos o más registros de detalle activos
Cuando el último de ellos transiciona a "Entregado"
Entonces la Solicitud transiciona automáticamente a "Entregado", quedando registrado en su bitácora y reflejado en el Servicio Cliente relacionado.

**CA-39.1.2 — No cierra con entregas parciales**
Dado una Solicitud de Servicio con varios registros de detalle activos
Cuando solo una parte de ellos alcanza "Entregado" y los demás permanecen en otro Estatus
Entonces la Solicitud permanece en "En Proceso".

**CA-39.1.3 — Registros cancelados o rechazados no bloquean el cierre**
Dado una Solicitud de Servicio con algunos registros de detalle en "Cancelado" o "Rechazado" y el resto de los registros activos en "Entregado"
Cuando se evalúa el cierre
Entonces la Solicitud transiciona a "Entregado", sin que los registros cancelados o rechazados lo impidan.

**CA-39.1.4 — Estatus terminal**
Dado una Solicitud de Servicio en "Entregado"
Cuando se revisan las acciones disponibles
Entonces no existe ninguna acción de reversa hacia un Estatus anterior.

---

**Regla transversal de esta sección (RF-35 a RF-39):**
Este flujo aplica exclusivamente al tipo Equipo de Cómputo de la Solicitud de Servicio (`EsSolicitudComputo`/`EsSolicitudConEquipoComputo`); no modifica el flujo de Proyecto Interno ni el Flujo B ya documentados en RF-23 a RF-34, ni el ciclo de vida propio, la bitácora (`BitacoraComputo`) o el cálculo de avance de cada registro `SolicitudServicioEquipoComputo` del detalle, que continúan operando sin cambios. El reflejo de cada transición del maestro en el Servicio Cliente relacionado sigue el mismo mecanismo ya utilizado en RF-06, RF-09 y RF-25 a RF-27 de este documento.

---

## Nota de alcance — Notificaciones por Estatus del Servicio Cliente (RF-40 a RF-46)

Los RF-40 a RF-46 agregan que la petición del cliente (**ServicioCliente**) notifique al solicitante, por tres canales (notificación dentro del sistema, correo electrónico y notificación push), cada vez que transiciona a alguno de los siguientes once Estatus:

1. Registrado
2. Cancelado
3. Solicitar Análisis Técnico
4. Autorización Rechazada
5. Autorización Financiera
6. Stop Estratégico
7. En Proceso
8. Espera información
9. En Validación
10. Atendido
11. Entregado

Todos estos Estatus ya existen y son alcanzables hoy por el Estatus de ServicioCliente, conforme a lo documentado en las secciones anteriores de este mismo documento (catálogo de Estados de RF-01/RF-02, y las reglas de reflejo/sincronización de RF-06, RF-09, RF-16, RF-19, RF-25 a RF-27, RF-34 y RF-38/RF-39). Esta sección **no** crea ni modifica ningún Estatus ni ninguna transición: parte de que ServicioCliente ya alcanza estos once valores por los mecanismos ya documentados, y agrega exclusivamente el envío de notificaciones cuando eso ocurre.

### Decisiones de diseño confirmadas con negocio

1. El único destinatario de los tres canales es el Personal que reporta la petición (`PersonalReporta`); ningún otro rol (analista CAU, autorizador, responsable de departamento) se notifica como parte de esta sección.
2. El mecanismo de push ya existente (`Reyma.Xaf.PushNotifications`, `IReymaMessageQueuePublishing.Publish`) no recibe hoy un parámetro de ícono; su extensión para aceptarlo y transmitirlo queda fuera de alcance, como mejora futura de dicho paquete. El Ícono del catálogo de RF-40 se usa únicamente en la notificación dentro del sistema.
3. El envío es automático e inmediato en cada transición (regla transversal, RF-46), de la misma forma en que RF-06 exige el registro en bitácora para toda transición; no se implementa mediante un job periódico.
4. El diseño visual de la bandeja de notificaciones dentro del sistema (maquetas, layout, filtros) no forma parte de esta sección; se cubre únicamente el registro persistido y su marcado de lectura.

---

# RF-40 — Catálogo de Notificación de Estatus

| Campo        | Valor      |
|--------------|------------|
| Prioridad    | Alta       |
| Estado       | Definición |
| Dependencias | Ninguna    |

## Objetivo

Incorporar un catálogo, **Notificación de Estatus**, que relacione cada uno de los once Estatus de esta sección con la Descripción y el Ícono que deben utilizarse al notificar dicha transición, evitando que ambos datos queden fijos en código.

## Descripción

Hoy no existe en el sistema un catálogo que relacione un Estatus con el texto y el ícono a mostrar al notificarlo. Este RF da de alta dicho catálogo, administrable (alta, consulta, edición, activación/desactivación), y carga en él los once registros correspondientes a los Estatus listados en la Nota de alcance anterior. La Descripción de cada registro es la que utilizan RF-43 (notificación in-app) y RF-45 (push) como cuerpo del mensaje; el correo electrónico usa su propia plantilla, administrada por separado en el catálogo ya existente `Email` (RF-41).

## US-40.1 — Administración del catálogo de Notificación de Estatus

Como administrador del sistema, quiero registrar, consultar, editar y desactivar los registros del catálogo de Notificación de Estatus, para mantener actualizados el texto y el ícono usados al notificar cada Estatus sin depender de un valor fijo en código.

### Reglas de negocio

**RN-40.1** Cada registro del catálogo se identifica por un Estatus (`TipoEstatus`), que solo puede tomar uno de los once valores de esta sección (Registrado, Cancelado, Solicitar Análisis Técnico, Autorización Rechazada, Autorización Financiera, Stop Estratégico, En Proceso, Espera información, En Validación, Atendido, Entregado).

**RN-40.2** No podrá existir más de un registro Activo del catálogo para el mismo Estatus.

**RN-40.3** La Descripción será obligatoria y admite marcadores de reemplazo (por ejemplo, folio o nombre del solicitante), resueltos al momento del envío conforme a RF-43/RF-45.

**RN-40.4** El Ícono será obligatorio y se selecciona de los íconos ya disponibles en el sistema (mismo mecanismo ya utilizado por otros catálogos con `ImageName`).

**RN-40.5** Todo registro se crea con Estado del Registro = Activo, y puede desactivarse (lógicamente) y reactivarse, conforme al mecanismo ya existente en catálogos similares del sistema.

**RN-40.6** Si al momento de disparar una notificación (RF-46) no existe un registro Activo del catálogo para el Estatus alcanzado, no se envía la notificación dentro del sistema ni la push para esa transición (el correo sigue su propia validación conforme a RF-41/RF-44), y dicha ausencia queda registrada en bitácora conforme a RF-42.

### Criterios de Aceptación

**CA-40.1.1 — Alta exitosa**
Dado que el administrador captura un Estatus de la lista permitida, sin que exista otro registro Activo para el mismo Estatus, junto con Descripción e Ícono
Cuando seleccione Registrar
Entonces el sistema crea el registro con Estado del Registro = Activo.

**CA-40.1.2 — Estatus duplicado**
Dado que ya existe un registro Activo del catálogo para un Estatus
Cuando el administrador intente registrar otro para el mismo Estatus
Entonces el sistema impide el registro e informa que ya existe uno Activo para ese Estatus.

**CA-40.1.3 — Campos obligatorios**
Dado que el administrador no captura la Descripción o el Ícono
Cuando intente registrar el catálogo
Entonces el sistema impide el registro e indica los campos faltantes.

**CA-40.1.4 — Ausencia de catálogo activo al notificar**
Dado un ServicioCliente que transiciona a un Estatus de esta sección sin que exista un registro Activo del catálogo para dicho Estatus
Cuando se ejecuta el disparo de RF-46
Entonces no se envía la notificación in-app ni la push, el correo sigue su propio flujo (RF-44), y la ausencia queda registrada en la bitácora de RF-42.

---

# RF-41 — Alta de plantillas de correo para los once Estatus

| Campo        | Valor        |
|--------------|--------------|
| Prioridad    | Alta         |
| Estado       | Definición   |
| Dependencias | Ninguna adicional a esta sección |

## Objetivo

Dar de alta, en el catálogo ya existente de configuración de correos (**Email**), la plantilla correspondiente a cada uno de los once Estatus de esta sección, siguiendo el mismo mecanismo ya utilizado hoy por los módulos de Compras, Gestión de Proyectos y Cómputo (catálogo `Email` + `EmailModulo` + `VariableSistema`).

## Descripción

El sistema ya cuenta con el catálogo `Email` (Nombre, Cuenta, Módulo, Servidor, Asunto, Mensaje, Firma) y con el mecanismo de resolución por `VariableSistema` (una clave de variable de sistema apunta al `EmailModulo`, y este a un único registro `Email` activo). Este RF no modifica dicho mecanismo ni la clase `Email`: únicamente da de alta once nuevos valores de `EmailModulo` (uno por Estatus de esta sección), su correspondiente registro `Email` con Asunto y Mensaje capturados por negocio, y la `VariableSistema` que los relaciona, reutilizando exactamente el patrón ya existente.

## US-41.1 — Alta de las once plantillas de correo

Como administrador del catálogo de correos, quiero contar con una plantilla de correo dada de alta para cada uno de los once Estatus de esta sección, para que el envío de RF-44 tenga una plantilla que resolver en todos los casos.

### Reglas de negocio

**RN-41.1** Se da de alta un `EmailModulo` por cada uno de los once Estatus de esta sección, siguiendo la convención de nomenclatura ya utilizada por los módulos existentes.

**RN-41.2** Por cada `EmailModulo` de RN-41.1 se da de alta un registro `Email` Activo, con Asunto y Mensaje capturados por negocio (el Mensaje admite marcadores de reemplazo, mismo mecanismo ya utilizado por `EmailHelper` de los módulos existentes), y su Firma conforme al estándar ya utilizado en el sistema.

**RN-41.3** Se da de alta la `VariableSistema` que relaciona cada Estatus de esta sección con su `EmailModulo` correspondiente, siguiendo el mecanismo ya existente de resolución (`VariableSistemaKey` → `EmailModulo` → `Email`).

**RN-41.4** Si, al momento de enviar el correo de RF-44, no existe una `VariableSistema` configurada o el `Email` resuelto no está Activo para el Estatus alcanzado, no se envía el correo para esa transición, y dicha ausencia queda registrada en bitácora conforme a RF-42.

### Criterios de Aceptación

**CA-41.1.1 — Plantilla disponible para cada Estatus**
Dado cualquiera de los once Estatus de esta sección
Cuando se consulta la `VariableSistema` correspondiente
Entonces esta resuelve a un `EmailModulo` con un registro `Email` Activo con Asunto y Mensaje capturados.

**CA-41.1.2 — Ausencia de plantilla configurada**
Dado un Estatus de esta sección sin `VariableSistema` configurada, o cuyo `Email` resuelto no está Activo
Cuando se dispara el envío de correo de RF-44 para dicho Estatus
Entonces el correo no se envía, y la ausencia queda registrada en la bitácora de RF-42.

---

# RF-42 — Bitácora de envío (ServicioCliente Notificación)

| Campo        | Valor        |
|--------------|--------------|
| Prioridad    | Alta         |
| Estado       | Definición   |
| Dependencias | RF-40, RF-41 de esta sección |

## Objetivo

Incorporar una nueva entidad de bitácora, **ServicioCliente Notificación**, que registre cada intento de envío (in-app, correo o push) generado por una transición de ServicioCliente a alguno de los once Estatus de esta sección, indicando si fue exitoso o fallido, sin importar el canal.

## Descripción

Siguiendo el mismo patrón ya utilizado por `AutorizacionGenericaNotificacion` (bitácora de notificaciones push de autorizaciones), este RF da de alta una entidad agregada al ServicioCliente que registra, por cada canal y cada transición, el resultado del envío. Esta bitácora es la fuente de consulta para saber si una notificación, un correo o una push fueron enviados, y es la que registra las ausencias de configuración descritas en RN-40.6 y RN-41.4.

## US-42.1 — Registro de cada intento de envío por canal

Como analista de negocio, quiero que cada intento de envío de notificación in-app, correo o push generado por una transición de ServicioCliente quede registrado, para poder auditar qué se notificó, por qué canal, y si tuvo éxito.

### Reglas de negocio

**RN-42.1** Cada registro de esta bitácora identifica: el ServicioCliente relacionado, el Estatus que originó el envío, el Canal (In-App, Correo o Push), la fecha del intento, si fue Enviada exitosamente o Fallida, y el motivo cuando falla (por ejemplo, ausencia de catálogo o de plantilla activa).

**RN-42.2** Se crea un registro independiente por cada canal disparado en una misma transición (hasta tres registros por transición: uno por canal), de forma que la falla de un canal no afecta el registro de los demás.

**RN-42.3** Esta entidad es de solo lectura una vez creada (no editable, no eliminable), conforme al mismo criterio ya utilizado por `AutorizacionGenericaNotificacion`.

**RN-42.4** El registro del canal In-App incluye adicionalmente si la notificación fue Leída y su Fecha de Lectura, conforme a RF-43.

### Criterios de Aceptación

**CA-42.1.1 — Registro por canal**
Dado que una transición de ServicioCliente dispara los tres canales de RF-46
Cuando se ejecuta el disparo
Entonces se crean tres registros en la bitácora, uno por canal, cada uno con su propio resultado (Enviada o Fallida).

**CA-42.1.2 — Falla aislada por canal**
Dado que el canal de correo falla (por ejemplo, por CA-41.1.2) mientras los canales in-app y push se envían exitosamente
Cuando se consulta la bitácora
Entonces el registro del canal Correo queda como Fallida con su motivo, y los registros de los otros dos canales quedan como Enviada.

**CA-42.1.3 — Bitácora de solo lectura**
Dado un registro ya creado en esta bitácora
Cuando se intenta editarlo o eliminarlo
Entonces el sistema lo impide.

---

# RF-43 — Notificación dentro del sistema al solicitante

| Campo        | Valor        |
|--------------|--------------|
| Prioridad    | Alta         |
| Estado       | Definición   |
| Dependencias | RF-40, RF-42 de esta sección |

## Objetivo

Generar, dentro del sistema, una notificación dirigida al Personal que reporta la petición (`PersonalReporta`) cada vez que su ServicioCliente transiciona a alguno de los once Estatus de esta sección, tomando la Descripción y el Ícono del catálogo de RF-40, y permitiendo que el solicitante la marque como leída.

## Descripción

Hoy el sistema no cuenta con una bandeja o entidad genérica de notificaciones dentro de la aplicación. Este RF da de alta dicho mecanismo, acotado al alcance de esta sección: al ejecutarse una transición de ServicioCliente a uno de los once Estatus, se genera una notificación dirigida a `PersonalReporta`, visible para dicho usuario, con la Descripción y el Ícono resueltos del catálogo de RF-40, y un registro correspondiente en la bitácora de RF-42.

## US-43.1 — Generación de la notificación in-app

Como Personal que reporta una petición, quiero recibir una notificación dentro del sistema cuando mi Servicio Cliente cambie a alguno de los Estatus relevantes, para enterarme de su avance sin depender del correo electrónico.

### Reglas de negocio

**RN-43.1** Al ejecutarse una transición de ServicioCliente a alguno de los once Estatus de esta sección, y existiendo un registro Activo del catálogo de RF-40 para dicho Estatus, se genera una notificación dirigida al `PersonalReporta` de ese ServicioCliente.

**RN-43.2** La notificación toma la Descripción y el Ícono del registro Activo del catálogo de RF-40 correspondiente al Estatus alcanzado, resolviendo los marcadores de reemplazo (RN-40.3) con los datos del ServicioCliente (folio, nombre del solicitante, entre los que apliquen).

**RN-43.3** La notificación queda visible únicamente para el `PersonalReporta` del ServicioCliente que la originó.

**RN-43.4** El `PersonalReporta` puede marcar la notificación como Leída; al hacerlo, se registra la Fecha de Lectura conforme a RN-42.4.

**RN-43.5** Toda generación (o ausencia, conforme a RN-40.6) de esta notificación queda registrada en la bitácora de RF-42.

### Criterios de Aceptación

**CA-43.1.1 — Notificación generada**
Dado un ServicioCliente que transiciona a uno de los once Estatus, con un registro Activo del catálogo de RF-40 para dicho Estatus
Cuando ocurre la transición
Entonces se genera una notificación visible para el `PersonalReporta`, con la Descripción y el Ícono del catálogo, y queda registrada en la bitácora de RF-42 como Enviada.

**CA-43.1.2 — Visibilidad acotada al solicitante**
Dado lo anterior
Cuando otro usuario, distinto del `PersonalReporta`, consulta sus propias notificaciones
Entonces no ve la notificación generada para el ServicioCliente de otro solicitante.

**CA-43.1.3 — Marcado de lectura**
Dado una notificación generada y no leída
Cuando el `PersonalReporta` la marca como Leída
Entonces queda marcada como Leída, con su Fecha de Lectura registrada.

**CA-43.1.4 — Sin catálogo activo**
Dado un Estatus de esta sección sin registro Activo del catálogo de RF-40
Cuando ocurre la transición
Entonces no se genera la notificación in-app, y la bitácora de RF-42 registra el intento como Fallida por ausencia de catálogo.

---

# RF-44 — Envío de correo electrónico al solicitante

| Campo        | Valor        |
|--------------|--------------|
| Prioridad    | Alta         |
| Estado       | Definición   |
| Dependencias | RF-41, RF-42 de esta sección |

## Objetivo

Enviar, por correo electrónico, al Personal que reporta la petición (`PersonalReporta`), un correo cada vez que su ServicioCliente transiciona a alguno de los once Estatus de esta sección, tomando la plantilla `Email` correspondiente dada de alta en RF-41.

## Descripción

Este RF reutiliza, sin modificarlo, el mecanismo ya existente de envío de correo (catálogo `Email`, resolución por `VariableSistema`, armado del cuerpo por reemplazo de marcadores, y despacho mediante `Messenger.Default.Send(new SendMailMessage(...))`), aplicado a las once plantillas dadas de alta en RF-41. El destinatario es siempre el correo electrónico del `PersonalReporta` del ServicioCliente.

## US-44.1 — Envío del correo al transicionar de Estatus

Como Personal que reporta una petición, quiero recibir un correo electrónico cuando mi Servicio Cliente cambie a alguno de los Estatus relevantes, para enterarme de su avance por el canal que reviso con más frecuencia.

### Reglas de negocio

**RN-44.1** Al ejecutarse una transición de ServicioCliente a alguno de los once Estatus de esta sección, el sistema resuelve la plantilla `Email` correspondiente (RF-41) y envía el correo al correo electrónico del `PersonalReporta`.

**RN-44.2** El cuerpo del correo se arma reemplazando los marcadores de la plantilla con los datos del ServicioCliente (folio, nombre del solicitante, entre los que apliquen), siguiendo el mismo mecanismo ya utilizado por `EmailHelper` en los módulos existentes.

**RN-44.3** Si el `PersonalReporta` no cuenta con un correo electrónico registrado, el correo no se envía para esa transición, y dicha ausencia queda registrada en bitácora conforme a RF-42.

**RN-44.4** Toda ejecución (exitosa o fallida) de este envío queda registrada en la bitácora de RF-42.

### Criterios de Aceptación

**CA-44.1.1 — Envío exitoso**
Dado un ServicioCliente que transiciona a uno de los once Estatus, con plantilla `Email` Activa resuelta (RF-41) y `PersonalReporta` con correo electrónico registrado
Cuando ocurre la transición
Entonces se envía el correo con el Asunto y Mensaje de la plantilla, y queda registrado en la bitácora de RF-42 como Enviada.

**CA-44.1.2 — Sin correo del solicitante**
Dado un `PersonalReporta` sin correo electrónico registrado
Cuando ocurre la transición
Entonces el correo no se envía, y la bitácora de RF-42 registra el intento como Fallida por ausencia de correo del destinatario.

**CA-44.1.3 — Sin plantilla configurada**
Dado lo descrito en CA-41.1.2
Cuando ocurre la transición
Entonces el correo no se envía, y la bitácora de RF-42 registra el intento como Fallida por ausencia de plantilla.

---

# RF-45 — Envío de notificación push al solicitante

| Campo        | Valor        |
|--------------|--------------|
| Prioridad    | Alta         |
| Estado       | Definición   |
| Dependencias | RF-40, RF-42 de esta sección |

## Objetivo

Enviar una notificación push al Personal que reporta la petición (`PersonalReporta`) cada vez que su ServicioCliente transiciona a alguno de los once Estatus de esta sección, reutilizando el mecanismo de push ya existente en el sistema (`IReymaMessageQueuePublishing.Publish`).

## Descripción

El sistema ya cuenta con un mecanismo de push (paquete `Reyma.Xaf.PushNotifications`), usado hoy únicamente para notificar autorizaciones pendientes, que publica un mensaje identificado por el empleado destinatario, un título y una descripción. Este RF reutiliza ese mismo mecanismo, sin modificarlo, para las once transiciones de esta sección: el título se arma con el folio y el Estatus alcanzado, y la descripción se toma del catálogo de RF-40. Conforme a lo acordado en la Nota de alcance de esta sección, el Ícono del catálogo de RF-40 no se transmite al dispositivo por esta vía, al no existir hoy un parámetro de ícono en el contrato de push.

## US-45.1 — Envío de la notificación push al transicionar de Estatus

Como Personal que reporta una petición, quiero recibir una notificación push cuando mi Servicio Cliente cambie a alguno de los Estatus relevantes, para enterarme de inmediato sin tener que ingresar al sistema.

### Reglas de negocio

**RN-45.1** Al ejecutarse una transición de ServicioCliente a alguno de los once Estatus de esta sección, y existiendo un registro Activo del catálogo de RF-40 para dicho Estatus, el sistema publica una notificación push dirigida al `IdentityEmployee` del `PersonalReporta`, mediante el mecanismo ya existente (`IReymaMessageQueuePublishing.Publish`).

**RN-45.2** El título de la push se arma con el folio del ServicioCliente y el nombre del Estatus alcanzado; la descripción de la push es la Descripción del registro Activo del catálogo de RF-40 (RN-40.3), con sus marcadores resueltos.

**RN-45.3** El Ícono del catálogo de RF-40 no se transmite en esta push, conforme a lo definido en la Nota de alcance de esta sección.

**RN-45.4** Si el `PersonalReporta` no cuenta con un `IdentityEmployee` válido para el envío de push, la notificación no se envía para esa transición, y dicha ausencia queda registrada en bitácora conforme a RF-42.

**RN-45.5** Toda ejecución (exitosa o fallida) de este envío queda registrada en la bitácora de RF-42.

### Criterios de Aceptación

**CA-45.1.1 — Envío exitoso**
Dado un ServicioCliente que transiciona a uno de los once Estatus, con catálogo Activo (RF-40) y `PersonalReporta` con `IdentityEmployee` válido
Cuando ocurre la transición
Entonces se publica la notificación push con el título y la descripción resueltos, y queda registrada en la bitácora de RF-42 como Enviada.

**CA-45.1.2 — Sin identidad válida del destinatario**
Dado un `PersonalReporta` sin `IdentityEmployee` válido
Cuando ocurre la transición
Entonces la push no se envía, y la bitácora de RF-42 registra el intento como Fallida por ausencia de identidad del destinatario.

**CA-45.1.3 — Sin ícono transmitido**
Dado el envío exitoso de una push
Cuando se recibe en el dispositivo
Entonces no incluye el Ícono del catálogo de RF-40, conforme a la Nota de alcance de esta sección.

---

# RF-46 — Disparo automático y transversal de los tres canales

| Campo        | Valor        |
|--------------|--------------|
| Prioridad    | Alta         |
| Estado       | Definición   |
| Dependencias | RF-43, RF-44, RF-45 de esta sección |

## Objetivo

Establecer, como regla transversal, que toda transición de ServicioCliente hacia alguno de los once Estatus de esta sección dispara de forma automática e inmediata los tres canales (RF-43, RF-44, RF-45), sin importar el proceso u origen que ejecute dicha transición, de la misma forma en que RF-06 de este documento ya exige el registro en bitácora de estatus para toda transición.

## Descripción

Las once transiciones cubiertas por esta sección pueden originarse por acciones muy distintas (registro directo, acción de Monitor CAU, sincronización desde Ticket o desde Solicitud de Servicio, jobs automáticos, entre otras), conforme a lo ya documentado en las secciones anteriores de este documento. Este RF exige que, sin importar el origen, el mismo punto único de disparo se ejecute siempre que el Estatus resultante sea uno de los once de esta sección, garantizando que ninguna transición quede sin notificar por depender de qué proceso la ejecutó.

## US-46.1 — Disparo único y transversal de los tres canales

Como analista de negocio, quiero que los tres canales de notificación se disparen automáticamente ante cualquier transición de ServicioCliente hacia uno de los once Estatus de esta sección, sin importar qué proceso la origine, para garantizar que el solicitante siempre sea notificado.

### Reglas de negocio

**RN-46.1** Toda transición de Estatus de ServicioCliente hacia alguno de los once Estatus de esta sección dispara, de forma automática e inmediata, los tres canales: notificación in-app (RF-43), correo electrónico (RF-44) y push (RF-45).

**RN-46.2** El disparo es único por transición: si el Estatus resultante ya era el vigente (sin transición real), no se generan notificaciones duplicadas.

**RN-46.3** La falla de un canal no impide ni retrasa la ejecución de los otros dos, conforme a RN-42.2.

**RN-46.4** Esta regla aplica sin importar el proceso u origen de la transición (registro directo, acción de usuario, sincronización desde Ticket o Solicitud de Servicio, o job automático), conforme a los mecanismos ya documentados en las secciones anteriores de este documento.

### Criterios de Aceptación

**CA-46.1.1 — Disparo ante cualquier origen**
Dado un ServicioCliente que transiciona a uno de los once Estatus, sin importar si dicha transición la origina un registro directo, una acción de Monitor CAU, la sincronización desde un Ticket/Solicitud de Servicio, o un job automático
Cuando ocurre la transición
Entonces se disparan los tres canales de notificación conforme a RF-43, RF-44 y RF-45.

**CA-46.1.2 — Sin duplicidad**
Dado un ServicioCliente ya en uno de los once Estatus
Cuando se ejecuta una operación que no cambia su Estatus
Entonces no se generan notificaciones adicionales.

**CA-46.1.3 — Independencia entre canales**
Dado que uno de los tres canales falla (por ejemplo, por ausencia de plantilla o de catálogo)
Cuando ocurre la transición
Entonces los otros dos canales se envían con normalidad, conforme a CA-42.1.2.

---

**Regla transversal de esta sección (RF-40 a RF-46):**
Los tres canales de esta sección notifican exclusivamente al `PersonalReporta` del ServicioCliente; ningún otro rol (analista CAU, autorizador, responsable de departamento) se notifica como parte de esta sección. La extensión a otros destinatarios, la extensión del contrato de push para transmitir un ícono, y el diseño visual de la bandeja de notificaciones in-app quedan fuera de alcance, conforme a las Decisiones de diseño confirmadas con negocio de esta sección.

---

# RF-47 — Catálogo de Servicios I&N como origen del Servicio elegido en el Servicio Cliente

| Campo        | Valor        |
|--------------|--------------|
| Prioridad    | Alta         |
| Estado       | Definición   |
| Dependencias | RF-05, RF-08, RF-26, RF-35 de este documento |

## Objetivo

Formalizar, como fundamento de RF-05, RF-08, RF-26 y RF-35 de este documento, que el "Servicio" elegido al registrar una petición del cliente (`ServicioCliente.ServicioIN`) no es directamente un `TipoServicioComputo` ni un `ServicioTI`, sino un registro del catálogo ya existente **Servicios I&N** (`ServiciosInnovacionNegocios`), poblado automáticamente por replicación desde ambos catálogos origen, y establecer a partir de qué dato de dicho catálogo se determina cada distinción de tipo de servicio ya utilizada en este documento.

## Descripción

`ServicioCliente.ServicioIN` es de tipo `ServiciosInnovacionNegocios`. Este catálogo ya existe y se puebla automáticamente (mecanismo ya implementado, sin cambios de este RF, mediante `TipoServicioComputo.OnSaving`/`ServicioTI.OnSaving` invocando `ServiciosInnovacionNegocios.AgregarServicio`/`EditarServicio`) a partir de dos fuentes:

- **`TipoServicioComputo`** ("Servicios de Tickets"), únicamente los marcados como "Externo" (`EsCapturableGeneral = true`); los marcados como "Interno" (`EsCapturableAsignacion = true`, usados en el cierre del Ticket conforme a RF-16/RF-17) no se replican y no son seleccionables desde ServicioCliente.
- **`ServicioTI`** ("Servicios de Solicitud"), que incluye tanto los servicios de Innovación y Negocios (RF-26) como los de Equipo de Cómputo (identificados por `RequiereEquipo`, RF-35), sin distinción adicional en el catálogo replicado.

Cada alta o edición en cualquiera de las dos fuentes actualiza automáticamente el registro correspondiente en `ServiciosInnovacionNegocios` (Clave, Nombre, Departamento, Responsable y Estatus). Este RF documenta dicho mecanismo ya existente como fundamento de las reglas ya establecidas en este documento que distinguen el tipo de petición a partir del "Servicio elegido".

## US-47.1 — Reflejo automático de los catálogos origen en Servicios I&N

Como analista de negocio, quiero que quede documentado que el "Servicio" de la petición del cliente proviene del catálogo replicado Servicios I&N, y a partir de qué propiedad se determina cada distinción de tipo ya utilizada en este documento, para que cualquier ajuste futuro a los catálogos origen considere su efecto sobre dicha selección.

### Reglas de negocio

**RN-47.1** `ServicioCliente.ServicioIN` referencia un registro de `ServiciosInnovacionNegocios`; ningún RF de este documento debe interpretarse como una referencia directa a `TipoServicioComputo` o `ServicioTI` al hablar del "Servicio" de la petición.

**RN-47.2** Solo los `TipoServicioComputo` marcados como Externo (`EsCapturableGeneral`) se replican en `ServiciosInnovacionNegocios`; los marcados como Interno (`EsCapturableAsignacion`) quedan fuera de este catálogo y de la selección en ServicioCliente, reservados al cierre del Ticket (RF-16/RF-17).

**RN-47.3** Todo `ServicioTI` se replica en `ServiciosInnovacionNegocios` sin distinción adicional; su subtipo (Innovación y Negocios vs. Equipo de Cómputo) se determina, en tiempo de uso, por la propiedad `RequiereEquipo` del propio `ServicioTI` relacionado (`ServicioIN.ServicioSolicitud.RequiereEquipo`), no por un campo adicional en `ServiciosInnovacionNegocios`.

**RN-47.4** Toda edición de Clave, Nombre, Departamento, Responsable o Estatus en el catálogo origen (`TipoServicioComputo` Externo o `ServicioTI`) se refleja automáticamente en el registro relacionado de `ServiciosInnovacionNegocios`, mediante el mecanismo ya existente; este RF no modifica dicho mecanismo.

**RN-47.5** El mecanismo ya existente no genera de forma retroactiva el registro faltante en `ServiciosInnovacionNegocios` cuando un `TipoServicioComputo` se marca como Externo después de haber sido creado como Interno; esta limitación ya existente queda fuera de alcance de este documento y se documenta aquí únicamente para que sea considerada por los RF que dependen de este catálogo (RF-05, RF-08, RF-26, RF-35).

### Criterios de Aceptación

**CA-47.1.1 — Selección exclusiva desde Servicios I&N**
Dado que un usuario registra una petición en Monitor CAU (RF-08)
Cuando consulta las opciones disponibles del campo "Servicio"
Entonces solo ve registros del catálogo `ServiciosInnovacionNegocios` en Estatus Activo, cuya fuente (`TipoServicioComputo` Externo o `ServicioTI`) también está Activa.

**CA-47.1.2 — Determinación de tipo Innovación y Negocios vs. Equipo de Cómputo**
Dado un ServicioCliente cuyo `ServicioIN.Tipo` es Solicitud de Servicio
Cuando el sistema determina si aplica el flujo de RF-26 (Innovación y Negocios) o el de RF-35 (Equipo de Cómputo)
Entonces la distinción se basa en `ServicioIN.ServicioSolicitud.RequiereEquipo`, sin requerir un campo adicional en `ServiciosInnovacionNegocios`.

**CA-47.1.3 — Servicios Internos no seleccionables**
Dado un `TipoServicioComputo` marcado como Interno (`EsCapturableAsignacion`)
Cuando se consultan las opciones de "Servicio" en Monitor CAU
Entonces dicho servicio no aparece, al no replicarse en `ServiciosInnovacionNegocios`.

**CA-47.1.4 — Reflejo de ediciones del catálogo origen**
Dado un `TipoServicioComputo` Externo o un `ServicioTI` ya replicado en `ServiciosInnovacionNegocios`
Cuando se edita su Nombre, Departamento, Responsable o Estatus
Entonces el registro relacionado en `ServiciosInnovacionNegocios` se actualiza automáticamente, sin intervención manual adicional.

---

**Regla transversal de este RF:**
Este RF no introduce ningún cambio de comportamiento: documenta, como dependencia explícita de RF-05, RF-08, RF-26 y RF-35 de este documento, un mecanismo de replicación ya existente en el sistema, para que cualquier ajuste futuro a `TipoServicioComputo` o `ServicioTI` (incluyendo, entre otros, el de RF-03 de este documento) considere su efecto sobre el catálogo replicado `ServiciosInnovacionNegocios`, del que depende la selección de "Servicio" en ServicioCliente.

---

## 4. Diagrama Entidad-Relación (Grupos de Estados y Estados)

```mermaid
erDiagram
    GRUPO_ESTADO ||--o{ ESTADO : clasifica

    GRUPO_ESTADO {
        char Oid PK
        string Clave
        string Nombre
        string Descripcion
        int Estado
        int Estatus_Nuevo
    }

    ESTADO {
        char Oid PK
        string Clave
        string Nombre
        string Descripcion
        string MensajeCorto
        int Estado
        int Estatus_Nuevo
        char GrupoEstado_Oid FK
    }
```
