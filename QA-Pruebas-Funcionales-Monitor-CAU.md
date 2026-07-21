# Plan de Pruebas Funcionales — Gestión de Estados (ServicioCliente, Ticket y Solicitud de Servicio) y Monitor CAU

| Campo         | Valor                                    |
|---------------|-------------------------------------------|
| Versión       | 2.1                                        |
| Fecha         | 2026-07-08                                 |
| Estado        | Definición                                 |
| Basado en     | RF-Monitor-Estatus-Tickets.md (v0.6)       |
| Rol           | QA — pruebas funcionales                   |
| Ejecutor      | 1 colaborador (ejecución secuencial)       |

---

## 1. Propósito

Definir los casos de prueba funcionales para verificar el cumplimiento de los 47 RF documentados en `RF-Monitor-Estatus-Tickets.md`, con un estimado de esfuerzo de ejecución asumiendo que **un solo colaborador** ejecuta todas las pruebas de forma secuencial (sin paralelizar con otro tester).

No se incluyen pruebas de rendimiento, seguridad a nivel granular, ni validación de diseño visual/maquetas, conforme al alcance del documento fuente.

## 2. Supuestos y prerrequisitos de ejecución

Estos prerrequisitos se asumen resueltos **antes** de iniciar la ejecución; no están incluidos en el estimado de cada caso, pero sí se contemplan como una partida aparte en el resumen (sección 6):

1. Ambiente de pruebas (QA/Staging) disponible y estable, con acceso a base de datos para consulta y manipulación directa de fechas (RF-04, RF-17, RF-20, RF-21).
2. Usuarios de prueba configurados con las siguientes combinaciones de permisos, para poder probar tanto el camino positivo como el bloqueo por falta de permiso:
   - Usuario administrador de catálogos (Grupos de Estados / Estados / Servicios de Tickets).
   - Usuario con permiso especial de CAU (Monitor CAU, Iniciar Revisión, investigación).
   - Usuario con permiso especial de "Ing. en Traslado" (sin el de "Espera información").
   - Usuario con permiso especial de "Espera información" (sin el de "Ing. en Traslado").
   - Usuario con permiso especial de Autorización Financiera (mismo ya usado en ActivosDiagnosticos).
   - Usuario sin ninguno de los permisos especiales anteriores (para casos negativos).
3. Catálogo de empleados con Activos e Inactivos en departamentos de Soporte/CAU/Soporte de Aplicaciones/TI y en al menos un departamento fuera de ese conjunto (para RF-08).
4. Al menos un Tipo de Servicio Interno (TipoServicioComputo) marcado "Requiere Validación = Sí" con un tiempo de expiración corto y conocido, para pruebas de RF-16/RF-17.
5. Variable de sistema de tolerancia de "En Autorización" (Ticket) y el plazo de 3 días (Solicitud de Servicio) identificados para poder calcular vencimientos en los casos de RF-20/RF-21.
6. Acceso para disparar manualmente los Jobs ("CancelacionTicket", "CancelaSolicitudServicioComputo" y el nuevo Job de validación de RF-17) fuera de su calendarización, o bien permiso para ajustar temporalmente la hora del servidor/Job.
7. Queda fuera de esta ejecución la resolución Válido/No Válido del servicio (RF-16, fuera de alcance del documento fuente) y cualquier mecanismo de cancelación de Solicitudes en "Rechazado"/"Inviable" (no incluido en RF-21).
8. Catálogo de Motivos de Cancelación con al menos un motivo distinto de "Otros" y el motivo "Otros" disponible y seleccionable (RF-22); su administración (alta, edición, cancelación, reactivación) queda fuera de alcance de este plan de pruebas.
9. Usuarios de prueba que pertenezcan (o sean hijos) del departamento de Innovación, y al menos un usuario que no pertenezca a dicho departamento; Servicios registrados en una misma Solicitud de Servicio pertenecientes a distintos departamentos, para probar las reglas de pertenencia departamental de RF-28/RF-29/RF-30.
10. Permiso especial de "Avance de Ejecución" configurado (RF-32/RF-33), adicional al permiso especial de "Autorizador de Proyectos" ya existente y reutilizado por RF-31.
11. Al menos una Solicitud de Servicio (Gestión de Proyectos) marcada como Proyecto Interno, y otra generada automáticamente desde un Servicio Cliente cuyo Servicio elegido es de tipo Innovación y Negocios (Flujo B), para cubrir ambos flujos de RF-23 a RF-34.
12. Al menos una Solicitud de Servicio de Equipo de Cómputo con dos o más registros de detalle `SolicitudServicioEquipoComputo` (dos o más equipos), para poder ejecutar los criterios de agregación "al menos uno" y "todos" de RF-36, RF-38 y RF-39.
13. Acceso para verificar el envío de correo (bandeja de pruebas o registro de `SendMailMessage`) y un mecanismo para verificar o simular el envío de push (`IReymaMessageQueuePublishing`), o al menos consultar su bitácora de resultado, para RF-40 a RF-46.
14. Catálogo de Notificación de Estatus (RF-40) precargado con los 11 Estatus de la Nota de alcance, y las 11 plantillas de correo (`Email`/`EmailModulo`/`VariableSistema`) correspondientes dadas de alta (RF-41), antes de ejecutar RF-43/RF-44/RF-45/RF-46.
15. Datos de prueba en `TipoServicioComputo` (al menos uno Externo y uno Interno) y en `ServicioTI` (al menos uno con `RequiereEquipo` = true y otro = false), para RF-47.

## 3. Convenciones del documento

- Cada caso de prueba (TC) deriva de un Criterio de Aceptación (CA) del documento fuente; se referencia entre paréntesis, por ejemplo `(CA-1.1.1)`.
- Formato de cada caso: **Precondición**, **Dado / Cuando / Entonces** (Gherkin), **Tipo** (Positiva/Negativa) y **Estimado** en días (jornada de 8 horas), considerando ejecución por un único colaborador ya familiarizado con el sistema tras las primeras pruebas del mismo RF.
- Los estimados **no** incluyen la preparación de datos general de la sección 2, solo la ejecución puntual del caso (incluye captura de evidencia).

---

## 4. Casos de prueba por RF

### RF-01 — Administración de Grupos de Estados

**Precondición general:** Usuario administrador de catálogos con acceso al módulo de Grupos de Estados.

**TC-01.01 — Registro exitoso** (Positiva) — Estimado: 0.04 días — `(CA-1.1.1)`
- Dado que se captura una Clave y Nombre no existentes en el catálogo, junto con la Descripción
- Cuando se selecciona Registrar
- Entonces el grupo se crea con Estado del Registro = Activo y queda disponible para consulta.

**TC-01.02 — Clave duplicada (activo o cancelado)** (Negativa) — Estimado: 0.04 días — `(CA-1.1.2)`
- Dado que existe un grupo (activo o cancelado) con la misma Clave
- Cuando se intenta registrar un nuevo grupo con esa Clave
- Entonces el sistema impide el registro e informa que la Clave ya existe.

**TC-01.03 — Nombre duplicado (activo o cancelado, sin distinguir mayúsculas/espacios)** (Negativa) — Estimado: 0.04 días — `(CA-1.1.3)`
- Dado que existe un grupo con el mismo Nombre (variando mayúsculas/minúsculas y espacios)
- Cuando se intenta registrar un nuevo grupo con ese Nombre
- Entonces el sistema impide el registro e informa que el Nombre ya existe.

**TC-01.04 — Campos obligatorios faltantes** (Negativa) — Estimado: 0.04 días — `(CA-1.1.4)`
- Dado que no se captura Clave, Nombre o Descripción
- Cuando se intenta registrar
- Entonces el sistema impide el registro e indica los campos obligatorios faltantes.

**TC-01.05 — Edición exitosa** (Positiva) — Estimado: 0.04 días — `(CA-1.2.1)`
- Dado un grupo activo existente
- Cuando se modifica Nombre y/o Descripción con datos válidos
- Entonces se actualiza el registro conservando su Clave.

**TC-01.06 — Nombre duplicado al editar** (Negativa) — Estimado: 0.04 días — `(CA-1.2.2)`
- Dado un grupo activo existente
- Cuando se intenta editar su Nombre a uno ya utilizado por otro grupo
- Entonces se impide la actualización e informa que el Nombre ya existe.

**TC-01.07 — Edición de grupo cancelado bloqueada** (Negativa) — Estimado: 0.04 días — `(CA-1.2.3)`
- Dado un grupo con Estado del Registro = Cancelado
- Cuando se intenta editarlo
- Entonces se impide la edición e indica que debe reactivarse primero.

**TC-01.08 — Cancelación exitosa** (Positiva) — Estimado: 0.04 días — `(CA-1.3.1)`
- Dado un grupo Activo
- Cuando se selecciona Cancelar
- Entonces cambia a Cancelado conservando la información histórica.

**TC-01.09 — Cancelación de grupo ya cancelado** (Negativa) — Estimado: 0.04 días — `(CA-1.3.2)`
- Dado un grupo Cancelado
- Cuando se intenta cancelarlo nuevamente
- Entonces el sistema no permite la operación e indica que ya está cancelado.

**TC-01.10 — Reactivación exitosa** (Positiva) — Estimado: 0.04 días — `(CA-1.4.1)`
- Dado un grupo Cancelado sin otro grupo activo con el mismo Nombre
- Cuando se selecciona Reactivar
- Entonces cambia a Activo.

**TC-01.11 — Reactivación bloqueada por nombre duplicado** (Negativa) — Estimado: 0.04 días — `(CA-1.4.2)`
- Dado un grupo Cancelado cuyo Nombre coincide con uno Activo
- Cuando se selecciona Reactivar
- Entonces se impide e informa que ya existe un grupo activo con ese Nombre.

**TC-01.12 — Reactivación de grupo ya activo** (Negativa) — Estimado: 0.04 días — `(CA-1.4.3)`
- Dado un grupo Activo
- Cuando se intenta reactivarlo
- Entonces el sistema no permite la operación e indica que ya está activo.

Subtotal RF-01: **0.50 días** (12 casos, equivalente a 4 horas por acuerdo)

---

### RF-02 — Administración de Estados

**Precondición general:** Usuario administrador de catálogos; existe al menos un Grupo de Estados Activo y uno Cancelado disponibles (RF-01).

**TC-02.01 — Registro exitoso** (Positiva) — Estimado: 0.03 días — `(CA-2.1.1)`
- Dado Clave y Nombre no existentes, Descripción, Mensaje corto y un Grupo de Estados Activo
- Cuando se registra
- Entonces se crea el estado Activo y disponible para consulta.

**TC-02.02 — Clave duplicada** (Negativa) — Estimado: 0.03 días — `(CA-2.1.2)`
- Dado un estado existente (activo o cancelado) con la misma Clave
- Cuando se intenta registrar otro con esa Clave
- Entonces se impide e informa que la Clave ya existe.

**TC-02.03 — Nombre duplicado sin importar Grupo de Estados** (Negativa) — Estimado: 0.03 días — `(CA-2.1.3)`
- Dado un estado existente con el mismo Nombre en cualquier Grupo de Estados
- Cuando se intenta registrar otro con ese Nombre
- Entonces se impide e informa que el Nombre ya existe.

**TC-02.04 — Grupo de Estados inválido (cancelado o vacío)** (Negativa) — Estimado: 0.03 días — `(CA-2.1.4)`
- Dado que se selecciona un Grupo de Estados Cancelado, o ninguno
- Cuando se intenta registrar
- Entonces se impide e indica que debe seleccionarse un Grupo Activo.

**TC-02.05 — Campos obligatorios faltantes** (Negativa) — Estimado: 0.03 días — `(CA-2.1.5)`
- Dado que falta Clave, Nombre, Descripción o Mensaje corto
- Cuando se intenta registrar
- Entonces se impide e indica los campos faltantes.

**TC-02.06 — Edición exitosa** (Positiva) — Estimado: 0.03 días — `(CA-2.2.1)`
- Dado un estado activo existente
- Cuando se modifican Nombre, Descripción, Mensaje corto y/o Grupo con datos válidos
- Entonces se actualiza conservando la Clave.

**TC-02.07 — Nombre duplicado al editar** (Negativa) — Estimado: 0.03 días — `(CA-2.2.2)`
- Dado un estado activo
- Cuando se edita su Nombre a uno ya usado por otro estado
- Entonces se impide e informa duplicidad.

**TC-02.08 — Reasignación a grupo cancelado** (Negativa) — Estimado: 0.03 días — `(CA-2.2.3)`
- Dado un estado activo
- Cuando se intenta reasignar a un Grupo Cancelado
- Entonces se impide e indica que el grupo debe estar Activo.

**TC-02.09 — Edición de estado cancelado bloqueada** (Negativa) — Estimado: 0.03 días — `(CA-2.2.4)`
- Dado un estado Cancelado
- Cuando se intenta editar
- Entonces se impide e indica que debe reactivarse primero.

**TC-02.10 — Cancelación exitosa** (Positiva) — Estimado: 0.03 días — `(CA-2.3.1)`
- Dado un estado Activo
- Cuando se cancela
- Entonces cambia a Cancelado conservando el histórico.

**TC-02.11 — Cancelación de estado ya cancelado** (Negativa) — Estimado: 0.03 días — `(CA-2.3.2)`
- Dado un estado Cancelado
- Cuando se intenta cancelar de nuevo
- Entonces no se permite e indica que ya está cancelado.

**TC-02.12 — Reactivación exitosa** (Positiva) — Estimado: 0.03 días — `(CA-2.4.1)`
- Dado un estado Cancelado sin duplicado de Nombre y con Grupo Activo
- Cuando se reactiva
- Entonces cambia a Activo.

**TC-02.13 — Reactivación bloqueada por nombre duplicado** (Negativa) — Estimado: 0.03 días — `(CA-2.4.2)`
- Dado un estado Cancelado cuyo Nombre coincide con uno Activo
- Cuando se reactiva
- Entonces se impide e informa duplicidad.

**TC-02.14 — Reactivación bloqueada por grupo cancelado** (Negativa) — Estimado: 0.03 días — `(CA-2.4.3)`
- Dado un estado Cancelado cuyo Grupo de Estados está Cancelado
- Cuando se reactiva
- Entonces se impide e indica que el Grupo debe estar Activo.

**TC-02.15 — Reactivación de estado ya activo** (Negativa) — Estimado: 0.03 días — `(CA-2.4.4)`
- Dado un estado Activo
- Cuando se intenta reactivar
- Entonces no se permite e indica que ya está activo.

**TC-02.16 — Valor por defecto de Afecta Métricas** (Positiva) — Estimado: 0.03 días — `(CA-2.1.6)`
- Dado que se registra un nuevo estado sin modificar el valor propuesto de "Afecta Métricas"
- Cuando se selecciona Registrar
- Entonces el estado queda creado con "Afecta Métricas" = Verdadero.

**TC-02.17 — Edición de Afecta Métricas sin efecto retroactivo** (Positiva) — Estimado: 0.04 días — `(CA-2.2.5)`
- Dado un estado activo con periodos ya transcurridos y registrados en bitácoras de otros procesos
- Cuando se modifica su valor de "Afecta Métricas"
- Entonces el nuevo valor aplica únicamente a los cálculos de métricas ejecutados después del cambio, sin recalcular los periodos ya transcurridos.

Subtotal RF-02: **0.50 días** (17 casos, equivalente a 4 horas por acuerdo)

---

### RF-03 — Marca de validación y tiempo de expiración en Servicios de Tickets

**Precondición general:** Usuario administrador con acceso al catálogo de Servicios de Tickets (TipoServicioComputo).

**TC-03.01 — Alta con validación requerida** (Positiva) — Estimado: 0.13 días — `(CA-3.1.1)`
- Dado "Requiere Validación" = Sí y un Tiempo de Expiración > 0
- Cuando se registra/edita el tipo de servicio
- Entonces ambos valores se guardan.

**TC-03.02 — Tiempo obligatorio cuando se requiere validación** (Negativa) — Estimado: 0.13 días — `(CA-3.1.2)`
- Dado "Requiere Validación" = Sí
- Cuando se intenta guardar sin Tiempo de Expiración, o con valor ≤ 0
- Entonces se impide e indica que es obligatorio y debe ser mayor a cero.

**TC-03.03 — Sin validación no exige tiempo** (Positiva) — Estimado: 0.13 días — `(CA-3.1.3)`
- Dado "Requiere Validación" = No
- Cuando se guarda sin capturar el Tiempo de Expiración
- Entonces se permite el registro.

**TC-03.04 — Registro en bitácora de auditoría** (Positiva) — Estimado: 0.13 días — `(CA-3.1.4)`
- Dado un tipo de servicio existente
- Cuando se modifica "Requiere Validación" o el Tiempo de Expiración
- Entonces queda un registro en bitácora de auditoría con el valor anterior.

Subtotal RF-03: **0.50 días** (4 casos, equivalente a 4 horas por acuerdo)

---

### RF-04 — Fecha Inicio y Fecha Fin en bitácoras y en historial de asignaciones

**Precondición general:** Acceso a base de datos/consulta para revisar los registros de bitácora de ServicioCliente, Ticket, Solicitud de Servicio e historial de asignaciones del Ticket.

**TC-04.01 — Nuevo registro de bitácora queda vigente (Fecha Fin nula)** (Positiva) — Estimado: 0.05 días — `(CA-4.1.1)`
- Dado que se genera un nuevo registro de bitácora de estatus (ServicioCliente, Ticket o Solicitud de Servicio)
- Cuando se crea
- Entonces queda con Fecha Inicio = fecha del movimiento y Fecha Fin nula.

**TC-04.02 — Cierre del registro anterior al generarse el siguiente** (Positiva) — Estimado: 0.06 días — `(CA-4.1.2)`
- Dado un registro de bitácora vigente (Fecha Fin nula)
- Cuando se genera el siguiente registro de esa misma entidad
- Entonces el anterior se cierra con Fecha Fin = Fecha Inicio del nuevo, y el nuevo queda con Fecha Fin nula.

**TC-04.03 — Duración calculable de un registro cerrado** (Positiva) — Estimado: 0.03 días — `(CA-4.1.3)`
- Dado un registro de bitácora ya cerrado
- Cuando se calcula el tiempo en ese estatus
- Entonces se obtiene de la diferencia entre Fecha Inicio y Fecha Fin, sin consultar el registro siguiente.

**TC-04.04 — Sin recálculo/backfill de registros históricos previos a la entrada en vigor** (Positiva) — Estimado: 0.05 días — `(CA-4.1.4)`
- Dado un par de registros consecutivos generados antes de la entrada en vigor
- Cuando se consulta el más antiguo
- Entonces su Fecha Fin permanece nula, sin backfill aplicado.

**TC-04.05 — Cierre natural del registro vigente previo a la entrada en vigor** (Positiva) — Estimado: 0.06 días — `(CA-4.1.5)`
- Dado un registro vigente (Fecha Fin nula) creado antes de la entrada en vigor
- Cuando se genera el siguiente registro de esa entidad después de la entrada en vigor
- Entonces el registro previo se cierra con Fecha Fin = Fecha Inicio del nuevo.

**TC-04.06 — Nuevo registro de historial de asignaciones queda vigente** (Positiva) — Estimado: 0.05 días — `(CA-4.2.1)`
- Dado que se agrega un registro al historial de asignaciones del Ticket
- Cuando se crea
- Entonces queda con Fecha Inicio = Fecha Última Asignación y Fecha Fin nula.

**TC-04.07 — Cierre del registro de asignación anterior** (Positiva) — Estimado: 0.06 días — `(CA-4.2.2)`
- Dado un registro de asignación vigente (por ejemplo el del CAU)
- Cuando se agrega un nuevo registro (por ejemplo la Persona Asignada del wizard)
- Entonces el anterior se cierra con Fecha Fin = Fecha Inicio del nuevo.

**TC-04.08 — Consistencia mientras el Ticket está en autorización pendiente** (Positiva) — Estimado: 0.06 días — `(CA-4.2.3)`
- Dado un Ticket cuyo historial solo tiene el registro del CAU mientras está "En Autorización"/"Requiere Autorización"
- Cuando se consulta dicho registro
- Entonces su Fecha Fin permanece nula hasta agregarse el registro de la Persona Asignada.

**TC-04.09 — Sin recálculo de asignaciones históricas** (Positiva) — Estimado: 0.05 días — `(CA-4.2.4)`
- Dado un par de registros de asignación consecutivos previos a la entrada en vigor
- Cuando se consulta el más antiguo
- Entonces su Fecha Fin permanece nula.

Subtotal RF-04: **0.47 días** (9 casos)

---

### RF-05 — Transición de la petición del cliente a "Investigación CAU" desde Monitor CAU

**Precondición general:** Estado "Investigación CAU" dado de alta (RF-01/02, ver RF-US-Estados.md RF-01); usuario con y sin permiso especial de CAU.

**TC-05.01 — Transición exitosa** (Positiva) — Estimado: 0.06 días — `(CA-5.1.1)`
- Dado que la petición está en "Registrado", el usuario tiene permiso especial de CAU y está en Monitor CAU
- Cuando selecciona Iniciar Revisión
- Entonces el estatus cambia a "Investigación CAU" (tomando Nombre/Mensaje/color/ícono del catálogo) y se registra en bitácora.

**TC-05.02 — Bloqueo por falta de permiso** (Negativa) — Estimado: 0.03 días — `(CA-5.1.2)`
- Dado un usuario sin el permiso especial de CAU
- Cuando intenta seleccionar Iniciar Revisión
- Entonces el sistema lo impide.

**TC-05.03 — Bloqueo por estatus previo inválido** (Negativa) — Estimado: 0.04 días — `(CA-5.1.3)`
- Dado que la petición no está en "Registrado" (p. ej. Cancelada o En Autorización)
- Cuando se intenta transicionar a "Investigación CAU"
- Entonces se impide la operación.

**TC-05.04 — Bloqueo por Estado cancelado en el catálogo** (Negativa) — Estimado: 0.04 días — `(CA-5.1.4)`
- Dado que el Estado "Investigación CAU" está Cancelado en el catálogo
- Cuando se selecciona Iniciar Revisión
- Entonces se impide la operación.

**TC-05.05 — Sin otro punto de entrada a la transición** (Negativa) — Estimado: 0.05 días — `(CA-5.1.5)`
- Dado que la petición está en "Registrado"
- Cuando se busca ejecutar la transición desde cualquier vista/proceso distinto a Iniciar Revisión de Monitor CAU
- Entonces no existe forma de ejecutarla.

Subtotal RF-05: **0.22 días** (5 casos)

---

### RF-06 — Bitácora de estatus de la petición del cliente (ServicioCliente)

**TC-06.01 — Bitácora en el alta de la petición** (Positiva) — Estimado: 0.04 días — `(CA-6.1.1)`
- Dado que se registra una nueva petición del cliente
- Cuando el sistema establece Estatus = "Registrado"
- Entonces se crea un registro de bitácora con Estatus = "Registrado".

**TC-06.02 — Bitácora en cada transición subsecuente** (Positiva) — Estimado: 0.08 días — `(CA-6.1.2)`
- Dado que la petición cambia de estatus (a "Investigación CAU", "En Autorización", o al generarse el Ticket/Solicitud)
- Cuando ocurre el cambio
- Entonces se crea un nuevo registro con el estatus resultante (verificar en al menos 3 transiciones distintas).

**TC-06.03 — Trazabilidad completa del ciclo de vida sin omisiones** (Positiva) — Estimado: 0.08 días — `(CA-6.1.3)`
- Dado el histórico de una petición que recorrió varios estatus
- Cuando se consulta su bitácora
- Entonces se observa un registro por cada transición ocurrida, sin omisiones.

Subtotal RF-06: **0.20 días** (3 casos)

---

### RF-07 — Rediseño de tarjetas del Monitor CAU

**Precondición general:** Existen peticiones del cliente en distintos Estatus, incluyendo alguno fuera de las 4 tarjetas contempladas.

**TC-07.01 — Solo 4 tarjetas visibles** (Positiva) — Estimado: 0.03 días — `(CA-7.1.1)`
- Dado que se abre Monitor CAU
- Cuando termina de cargar
- Entonces se muestran únicamente "Registrado", "Requiere Autorización", "En Autorización" e "Investigación CAU".

**TC-07.02 — Tarjeta Registrado** (Positiva) — Estimado: 0.03 días — `(CA-7.1.2)`
- Dado una petición con Estatus = "Registrado"
- Cuando se consulta la tarjeta "Registrado"
- Entonces aparece listada.

**TC-07.03 — Tarjeta Requiere Autorización** (Positiva) — Estimado: 0.03 días — `(CA-7.1.3)`
- Dado una petición con Estatus = "Requiere Autorización"
- Cuando se consulta esa tarjeta
- Entonces aparece listada.

**TC-07.04 — Tarjeta En Autorización** (Positiva) — Estimado: 0.03 días — `(CA-7.1.4)`
- Dado una petición con Estatus = "En Autorización"
- Cuando se consulta esa tarjeta
- Entonces aparece listada.

**TC-07.05 — Tarjeta Investigación CAU** (Positiva) — Estimado: 0.03 días — `(CA-7.1.5)`
- Dado una petición con Estatus = "Investigación CAU"
- Cuando se consulta esa tarjeta
- Entonces aparece listada.

**TC-07.06 — Exclusión de peticiones en otro Estatus** (Negativa) — Estimado: 0.04 días — `(CA-7.1.6)`
- Dado una petición con un Estatus distinto a los 4 contemplados
- Cuando se consultan las 4 tarjetas
- Entonces no aparece en ninguna.

**TC-07.07 — Sin derivación desde Tickets o Solicitudes de Servicio** (Negativa) — Estimado: 0.06 días — `(CA-7.1.7)`
- Dado que el Ticket/Solicitud derivado cambia de Estatus sin actualizar el Estatus propio de la petición
- Cuando se consulta la tarjeta del nuevo Estatus del Ticket/Solicitud
- Entonces no muestra esa petición.

**TC-07.08 — Columna Fecha de Registro visible** (Positiva) — Estimado: 0.02 días — `(CA-7.1.8)`
- Dado el listado de cualquiera de las 4 tarjetas
- Cuando se visualiza
- Entonces cada registro muestra su Fecha de Registro.

**TC-07.09 — Orden ascendente por Fecha de Registro** (Positiva) — Estimado: 0.03 días — `(CA-7.1.9)`
- Dado varias peticiones en una misma tarjeta
- Cuando se muestra el listado
- Entonces aparecen ordenadas de más antigua a más reciente.

Subtotal RF-07: **0.30 días** (9 casos)

---

### RF-08 — Adecuación del wizard de registro de Ticket o Solicitud de Servicio

**Precondición general:** Petición del cliente en "Registrado"; catálogo de empleados Activos con departamentos de Soporte/CAU/Soporte de Aplicaciones/TI y al menos uno fuera de ese conjunto.

**TC-08.01 — Listado acotado para tipo de servicio Ticket** (Positiva) — Estimado: 0.05 días — `(CA-8.1.1)`
- Dado que se selecciona tipo de servicio Ticket en el wizard
- Cuando se presenta el listado de empleados para Persona Asignada
- Entonces solo incluye empleados Activos de departamentos que atienden tickets.

**TC-08.02 — Persona Asignada obligatoria para Ticket** (Negativa) — Estimado: 0.04 días — `(CA-8.1.2)`
- Dado tipo de servicio Ticket
- Cuando se intenta completar el wizard sin seleccionar Persona Asignada
- Entonces se impide continuar e indica que es obligatorio.

**TC-08.03 — Registro exitoso con Persona Asignada (Ticket interno y no interno)** (Positiva) — Estimado: 0.06 días — `(CA-8.1.3)`
- Dado tipo de servicio Ticket con Persona Asignada válida seleccionada
- Cuando se completa el wizard
- Entonces el Ticket se registra con esa Persona Asignada (verificar tanto para Ticket interno como no interno).

**TC-08.04 — Listado sin acotar por área para Equipo de Cómputo** (Positiva) — Estimado: 0.05 días — `(CA-8.2.1)`
- Dado que se selecciona tipo de servicio Equipo de Cómputo
- Cuando se presenta el listado de empleados para Persona que Recibirá el Equipo
- Entonces incluye a todos los empleados Activos sin filtrar por área.

**TC-08.05 — Persona que Recibe obligatoria** (Negativa) — Estimado: 0.04 días — `(CA-8.2.2)`
- Dado tipo de servicio Equipo de Cómputo
- Cuando se intenta completar sin seleccionar Persona que Recibirá el Equipo
- Entonces se impide continuar e indica obligatoriedad.

**TC-08.06 — Registro con referencia a empleado (no texto libre)** (Positiva) — Estimado: 0.05 días — `(CA-8.2.3)`
- Dado tipo de servicio Equipo de Cómputo con Persona que Recibirá el Equipo válida seleccionada
- Cuando se completa el wizard
- Entonces la Solicitud de Servicio queda con referencia al empleado y no con texto libre.

Subtotal RF-08: **0.29 días** (6 casos)

---

### RF-09 — Registro automático de autorización digital al generar Ticket o Solicitud de Servicio

**Precondición general:** Poder provocar tanto una autorización digital exitosa como una fallida (falla técnica simulada o autorizador que incumple una condición de negocio), para Ticket "Solicitud de Acceso" y para Solicitud de Servicio.

**TC-09.01 — Autorización automática exitosa en Ticket de Solicitud de Acceso** (Positiva) — Estimado: 0.08 días — `(CA-9.1.1)`
- Dado que el wizard genera un Ticket tipo "Solicitud de Acceso"
- Cuando el sistema registra la autorización digital automáticamente sin errores
- Entonces el Ticket queda en "En Autorización" sin pedir confirmación al analista.

**TC-09.02 — Autorización automática exitosa en Solicitud de Servicio** (Positiva) — Estimado: 0.08 días — `(CA-9.1.2)`
- Dado que el wizard genera una Solicitud de Servicio de cualquier tipo
- Cuando se registra la autorización automáticamente sin errores
- Entonces queda en "En Autorización" sin confirmación manual.

**TC-09.03 — Falla en la autorización automática** (Negativa) — Estimado: 0.10 días — `(CA-9.1.3)`
- Dado que el registro automático de autorización no puede completarse (falla técnica o autorizador que incumple condición)
- Cuando ocurre la falla al generar el documento
- Entonces queda en "Requiere Autorización", disponible para solicitud manual.

**TC-09.04 — Ticket sin condición de Solicitud de Acceso no dispara autorización automática** (Negativa) — Estimado: 0.05 días — `(CA-9.1.4)`
- Dado un Ticket cuyo tipo de servicio no es "Solicitud de Acceso"
- Cuando se completa el registro
- Entonces no se ejecuta el registro automático de autorización digital.

**TC-09.05 — Registro en bitácora propia del documento** (Positiva) — Estimado: 0.05 días — `(CA-9.1.5)`
- Dado que el Ticket/Solicitud transiciona a "En Autorización" o "Requiere Autorización" por este RF
- Cuando ocurre
- Entonces se genera registro en su bitácora propia.

**TC-09.06 — Sincronización a En Autorización en ServicioCliente** (Positiva) — Estimado: 0.06 días — `(CA-9.2.1)`
- Dado que el Ticket/Solicitud transiciona a "En Autorización"
- Cuando ocurre
- Entonces el Estatus de la petición relacionada se actualiza a "En Autorización" y queda en su bitácora.

**TC-09.07 — Sincronización a Requiere Autorización en ServicioCliente** (Positiva) — Estimado: 0.06 días — `(CA-9.2.2)`
- Dado que el Ticket/Solicitud transiciona a "Requiere Autorización"
- Cuando ocurre
- Entonces el Estatus de la petición relacionada se actualiza a "Requiere Autorización" y queda en su bitácora.

**TC-09.08 — Trazabilidad recíproca entre bitácoras** (Positiva) — Estimado: 0.06 días — `(CA-9.2.3)`
- Dado que se agrega un registro en la bitácora de la petición por efecto de este RF
- Cuando se consulta la bitácora del Ticket/Solicitud relacionado
- Entonces también aparece reflejado ahí.

Subtotal RF-09: **0.54 días** (8 casos)

---

### RF-10 — Registro de asignación del Ticket a partir del wizard y de la investigación CAU

**Precondición general:** Un caso de Ticket sin autorización digital requerida y otro que sí la requiera, ambos originados desde el wizard de Monitor CAU.

**TC-10.01 — Ticket sin autorización pasa a Proceso con ambas asignaciones** (Positiva) — Estimado: 0.08 días — `(CA-10.1.1)`
- Dado que el wizard genera un Ticket que no requiere autorización digital
- Cuando concluye el registro
- Entonces el Ticket queda en "Proceso" y su historial incluye el registro del CAU y el de la Persona Asignada del wizard con Estatus Interno "No Recibido".

**TC-10.02 — Ticket con autorización pendiente no registra aún la asignación del wizard** (Positiva) — Estimado: 0.08 días — `(CA-10.1.2)`
- Dado que el wizard genera un Ticket que requiere autorización digital
- Cuando concluye el registro y queda en "En Autorización"/"Requiere Autorización"
- Entonces su historial solo incluye el registro del CAU.

**TC-10.03 — Ticket pasa a Proceso y registra la asignación al concluir la autorización** (Positiva) — Estimado: 0.08 días — `(CA-10.1.3)`
- Dado un Ticket con autorización pendiente (TC-10.02)
- Cuando la autorización concluye exitosamente
- Entonces pasa a "Proceso" y se agrega el registro de la Persona Asignada del wizard con Estatus Interno "No Recibido".

**TC-10.04 — Historial acumulativo sin sobrescritura** (Positiva) — Estimado: 0.06 días — `(CA-10.1.4)`
- Dado un Ticket con registros previos en su historial (p. ej. de una reasignación)
- Cuando se agrega el registro de la Persona Asignada del wizard
- Entonces los registros previos se conservan sin modificarse.

**TC-10.05 — Estatus Interno "No Recibido" en el registro del wizard** (Positiva) — Estimado: 0.04 días — `(CA-10.1.5)`
- Dado el registro de la Persona Asignada del wizard, en ambos casos (con y sin autorización)
- Cuando se consulta
- Entonces su Estatus Interno es "No Recibido".

**TC-10.06 — Registro de la intervención del CAU siempre presente** (Positiva) — Estimado: 0.06 días — `(CA-10.2.1)`
- Dado que se genera un Ticket desde el wizard, requiera o no autorización
- Cuando se registra
- Entonces su historial incluye de inmediato el registro del analista y departamento CAU.

**TC-10.07 — Fecha del registro del CAU tomada de la bitácora de la petición** (Positiva) — Estimado: 0.05 días — `(CA-10.2.2)`
- Dado el registro de intervención del CAU
- Cuando se consulta su fecha
- Entonces coincide exactamente con la registrada en la bitácora de la petición para la transición a "Investigación CAU".

**TC-10.08 — Orden correcto en el historial (CAU antes que wizard)** (Positiva) — Estimado: 0.05 días — `(CA-10.2.3)`
- Dado el historial de un Ticket recién generado, requiera o no autorización
- Cuando se consulta en orden cronológico una vez agregados ambos registros
- Entonces el del CAU aparece antes que el de la Persona Asignada del wizard.

**TC-10.09 — Trazabilidad completa de personas y departamentos** (Positiva) — Estimado: 0.06 días — `(CA-10.2.4)`
- Dado un Ticket cuya petición pasó por "Investigación CAU"
- Cuando se consulta su historial completo
- Entonces se identifican en orden todas las personas/departamentos, sin sobrescrituras.

Subtotal RF-10: **0.56 días** (9 casos)

---

### RF-11 — Alta del Grupo de Estados y del Estado "Ing. en Traslado"

**TC-11.01 — Alta del Grupo de Estados** (Positiva) — Estimado: 0.02 días — `(CA-11.1.1)`
- Dado que no existe un Grupo de Estados que represente el traslado del ingeniero
- Cuando se registra conforme a RF-01
- Entonces queda disponible, Activo, para asociarse al Estado.

**TC-11.02 — Alta del Estado "Ing. en Traslado"** (Positiva) — Estimado: 0.03 días — `(CA-11.1.2)`
- Dado el Grupo de Estados Activo de TC-11.01
- Cuando se registra el Estado "Ing. en Traslado" asociado a ese grupo, con Clave, Descripción y Mensaje corto
- Entonces se crea Activo y disponible para Ticket y ServicioCliente.

Subtotal RF-11: **0.05 días** (2 casos)

---

### RF-12 — Transición del Ticket a "Ing. en Traslado" y su reverso a "En Proceso"

**Precondición general:** Ticket en Estatus "Proceso"; usuarios con y sin el permiso especial dedicado.

**Nota de plataforma:** RF-12 aplica a **Ambos** sistemas (Bsuite e InnovApp) según el índice de `RF-Monitor-Estatus-Tickets.md`. Cada caso siguiente se ejecuta una vez en Bsuite y una vez en InnovApp; el estimado de cada caso ya incluye ambas ejecuciones.

**TC-12.01 — Acción visible y disponible** (Positiva) — Estimado: 0.10 días (Bsuite + InnovApp) — `(CA-12.1.1)`
- Dado un Ticket en "Proceso" y usuario con permiso especial
- Cuando consulta el Ticket
- Entonces la acción "Ing. en Traslado" está visible y disponible.

**TC-12.02 — Acción no visible por estatus inválido** (Negativa) — Estimado: 0.10 días (Bsuite + InnovApp) — `(CA-12.1.2)`
- Dado un Ticket que no está en "Proceso"
- Cuando se consulta
- Entonces la acción no está disponible, sin importar el permiso.

**TC-12.03 — Acción no visible por falta de permiso** (Negativa) — Estimado: 0.07 días (Bsuite + InnovApp) — `(CA-12.1.3)`
- Dado un usuario sin el permiso especial
- Cuando consulta un Ticket en "Proceso"
- Entonces la acción no está disponible.

**TC-12.04 — Transición exitosa y reflejo en ServicioCliente** (Positiva) — Estimado: 0.17 días (Bsuite + InnovApp) — `(CA-12.1.4)`
- Dado un Ticket en "Proceso" y usuario con permiso especial
- Cuando ejecuta "Ing. en Traslado"
- Entonces el Ticket transiciona y queda en bitácora, y la petición relacionada refleja el mismo Estado en su Estatus y bitácora.

**TC-12.05 — Bloqueo de edición en Ing. en Traslado** (Negativa) — Estimado: 0.12 días (Bsuite + InnovApp) — `(CA-12.1.5)`
- Dado un Ticket en "Ing. en Traslado"
- Cuando cualquier usuario intenta editarlo
- Entonces se impide, sin importar el permiso.

**TC-12.06 — Acción "Regresar a Proceso" visible únicamente en Ing. en Traslado** (Positiva) — Estimado: 0.10 días (Bsuite + InnovApp) — `(CA-12.2.1)`
- Dado un Ticket en "Ing. en Traslado" y usuario con permiso especial
- Cuando se consulta
- Entonces la acción "Regresar a Proceso" está visible y disponible.

**TC-12.07 — Acción de reverso no visible en otro estatus** (Negativa) — Estimado: 0.07 días (Bsuite + InnovApp) — `(CA-12.2.2)`
- Dado un Ticket que no está en "Ing. en Traslado"
- Cuando se consulta
- Entonces "Regresar a Proceso" no está disponible.

**TC-12.08 — Reverso exitoso y reflejo en ServicioCliente** (Positiva) — Estimado: 0.17 días (Bsuite + InnovApp) — `(CA-12.2.3)`
- Dado un Ticket en "Ing. en Traslado" y usuario con permiso especial
- Cuando ejecuta "Regresar a Proceso"
- Entonces el Ticket vuelve a "Proceso" y la petición regresa al Estatus previo, ambos con su bitácora actualizada.

**TC-12.09 — Edición restablecida tras el reverso** (Positiva) — Estimado: 0.10 días (Bsuite + InnovApp) — `(CA-12.2.4)`
- Dado un Ticket que acaba de regresar a "Proceso"
- Cuando un usuario intenta editarlo
- Entonces se permite conforme a las reglas existentes.

Subtotal RF-12: **1.00 día** (9 casos, ejecutados en Bsuite e InnovApp)

---

### RF-13 — Alta del Grupo de Estados y del Estado "Espera información"

**TC-13.01 — Alta del Grupo de Estados** (Positiva) — Estimado: 0.02 días — `(CA-13.1.1)`
- Dado que no existe un Grupo de Estados que represente la espera de información
- Cuando se registra conforme a RF-01
- Entonces queda disponible, Activo.

**TC-13.02 — Alta del Estado "Espera información"** (Positiva) — Estimado: 0.03 días — `(CA-13.1.2)`
- Dado el Grupo de Estados de TC-13.01
- Cuando se registra el Estado "Espera información" con Clave, Descripción y Mensaje corto
- Entonces se crea Activo y disponible.

Subtotal RF-13: **0.05 días** (2 casos)

---

### RF-14 — Transición del Ticket a "Espera información" y su reverso a "En Proceso"

**Precondición general:** Ticket en "Proceso"; usuario con permiso de "Espera información" (distinto del de "Ing. en Traslado") y usuario que solo tenga el de "Ing. en Traslado" para probar independencia de permisos.

**Nota de plataforma:** RF-14 aplica a **Ambos** sistemas (Bsuite e InnovApp) según el índice de `RF-Monitor-Estatus-Tickets.md`. Cada caso siguiente se ejecuta una vez en Bsuite y una vez en InnovApp; el estimado de cada caso ya incluye ambas ejecuciones.

**TC-14.01 — Acción visible y disponible** (Positiva) — Estimado: 0.09 días (Bsuite + InnovApp) — `(CA-14.1.1)`
- Dado un Ticket en "Proceso" y usuario con permiso especial de "Espera información"
- Cuando consulta el Ticket
- Entonces la acción está visible y disponible.

**TC-14.02 — Acción no visible por estatus inválido** (Negativa) — Estimado: 0.09 días (Bsuite + InnovApp) — `(CA-14.1.2)`
- Dado un Ticket que no está en "Proceso"
- Cuando se consulta
- Entonces la acción no está disponible.

**TC-14.03 — Acción no visible con solo el permiso de Ing. en Traslado** (Negativa) — Estimado: 0.09 días (Bsuite + InnovApp) — `(CA-14.1.3)`
- Dado un usuario que solo tiene el permiso especial de "Ing. en Traslado"
- Cuando consulta un Ticket en "Proceso"
- Entonces la acción "Espera información" no está disponible.

**TC-14.04 — Transición exitosa y reflejo en ServicioCliente** (Positiva) — Estimado: 0.17 días (Bsuite + InnovApp) — `(CA-14.1.4)`
- Dado un Ticket en "Proceso" y usuario con permiso especial
- Cuando ejecuta "Espera información"
- Entonces el Ticket transiciona y la petición relacionada refleja el mismo Estado, ambos con bitácora.

**TC-14.05 — Bloqueo de edición en Espera información** (Negativa) — Estimado: 0.12 días (Bsuite + InnovApp) — `(CA-14.1.5)`
- Dado un Ticket en "Espera información"
- Cuando cualquier usuario intenta editarlo
- Entonces se impide.

**TC-14.06 — Acción "Regresar a Proceso" visible únicamente en Espera información** (Positiva) — Estimado: 0.09 días (Bsuite + InnovApp) — `(CA-14.2.1)`
- Dado un Ticket en "Espera información" y usuario con permiso especial
- Cuando se consulta
- Entonces "Regresar a Proceso" está visible y disponible.

**TC-14.07 — Acción de reverso no visible en otro estatus** (Negativa) — Estimado: 0.07 días (Bsuite + InnovApp) — `(CA-14.2.2)`
- Dado un Ticket que no está en "Espera información"
- Cuando se consulta
- Entonces la acción no está disponible.

**TC-14.08 — Reverso exitoso y reflejo en ServicioCliente** (Positiva) — Estimado: 0.17 días (Bsuite + InnovApp) — `(CA-14.2.3)`
- Dado un Ticket en "Espera información" y usuario con permiso especial
- Cuando ejecuta "Regresar a Proceso"
- Entonces el Ticket vuelve a "Proceso" y la petición regresa al Estatus previo, con bitácora en ambos.

**TC-14.09 — Edición restablecida tras el reverso** (Positiva) — Estimado: 0.11 días (Bsuite + InnovApp) — `(CA-14.2.4)`
- Dado un Ticket que acaba de regresar a "Proceso"
- Cuando se intenta editar
- Entonces se permite.

Subtotal RF-14: **1.00 día** (9 casos, ejecutados en Bsuite e InnovApp)

---

### RF-15 — Alta del Grupo de Estados y del Estado "En Validación"

**TC-15.01 — Alta del Grupo de Estados** (Positiva) — Estimado: 0.02 días — `(CA-15.1.1)`
- Dado que no existe un Grupo de Estados que represente la validación del servicio
- Cuando se registra conforme a RF-01
- Entonces queda disponible, Activo.

**TC-15.02 — Alta del Estado "En Validación"** (Positiva) — Estimado: 0.03 días — `(CA-15.1.2)`
- Dado el Grupo de Estados de TC-15.01
- Cuando se registra el Estado "En Validación" con Clave, Descripción y Mensaje corto
- Entonces se crea Activo y disponible.

Subtotal RF-15: **0.05 días** (2 casos)

---

### RF-16 — Transición del Ticket a "En Validación" al cerrarse un servicio que la requiere

**Precondición general:** Al menos un Tipo de Servicio Interno con "Requiere Validación" = Sí y otro con = No (RF-03).

**Nota de plataforma:** RF-16 aplica a **Ambos** sistemas (Bsuite e InnovApp) según el índice de `RF-Monitor-Estatus-Tickets.md`. Cada caso siguiente se ejecuta una vez en Bsuite y una vez en InnovApp; el estimado de cada caso ya incluye ambas ejecuciones.

**TC-16.01 — Cierre normal sin validación requerida** (Positiva) — Estimado: 0.10 días (Bsuite + InnovApp) — `(CA-16.1.1)`
- Dado un Tipo de Servicio Interno de cierre con "Requiere Validación" = No
- Cuando se cierra el Ticket
- Entonces se cierra normalmente, sin pasar por "En Validación".

**TC-16.02 — Transición a En Validación** (Positiva) — Estimado: 0.12 días (Bsuite + InnovApp) — `(CA-16.1.2)`
- Dado un Tipo de Servicio Interno de cierre con "Requiere Validación" = Sí
- Cuando se cierra el Ticket
- Entonces no se cierra: transiciona a "En Validación" y queda en bitácora.

**TC-16.03 — Reflejo en ServicioCliente** (Positiva) — Estimado: 0.10 días (Bsuite + InnovApp) — `(CA-16.1.3)`
- Dado un Ticket que transicionó a "En Validación"
- Cuando ocurre
- Entonces el Estatus de la petición relacionada se actualiza igual y queda en su bitácora.

**TC-16.04 — Bloqueo de edición en En Validación** (Negativa) — Estimado: 0.10 días (Bsuite + InnovApp) — `(CA-16.1.4)`
- Dado un Ticket en "En Validación"
- Cuando se intenta editar
- Entonces se impide.

**TC-16.05 — Fecha de Inicio de Validación correcta** (Positiva) — Estimado: 0.08 días (Bsuite + InnovApp) — `(CA-16.1.5)`
- Dado un Ticket que transicionó a "En Validación"
- Cuando se consulta el campo Fecha de Inicio de Validación
- Entonces coincide con la Fecha Inicio del registro de bitácora de esa transición.

Subtotal RF-16: **0.50 días** (5 casos, ejecutados en Bsuite e InnovApp)

---

### RF-17 — Job para finalizar Tickets con plazo de validación vencido

**Precondición general:** Capacidad de disparar el Job manualmente y de manipular en base de datos la Fecha de Inicio de Validación de un Ticket en "En Validación", así como conocer las ventanas de horario laboral (L-V 9:00-18:00, Sáb 9:00-14:00).

**TC-17.01 — Ejecución en horario laboral entre semana** (Positiva) — Estimado: 0.10 días — `(CA-17.1.1)`
- Dado un día de lunes a viernes entre 9:00 y 18:00
- Cuando corresponde la ejecución horaria del Job
- Entonces el Job se ejecuta.

**TC-17.02 — Ejecución en horario laboral de sábado** (Positiva) — Estimado: 0.10 días — `(CA-17.1.2)`
- Dado sábado entre 9:00 y 14:00
- Cuando corresponde la ejecución
- Entonces el Job se ejecuta.

**TC-17.03 — Sin ejecución fuera de horario laboral (incluye domingo)** (Negativa) — Estimado: 0.10 días — `(CA-17.1.3)`
- Dado fuera de las ventanas definidas (antes/después de horario entre semana o sábado, o cualquier hora en domingo)
- Cuando correspondería la ejecución
- Entonces el Job no se ejecuta.

**TC-17.04 — Finalización de Ticket vencido** (Positiva) — Estimado: 0.20 días — `(CA-17.2.1)`
- Dado un Ticket en "En Validación" cuya Fecha de Inicio de Validación se ajusta en BD para que sus horas laborales acumuladas alcancen el Tiempo de Expiración
- Cuando el Job se ejecuta
- Entonces el Ticket transiciona a "Atendido" y queda en bitácora.

**TC-17.05 — Reflejo en ServicioCliente al finalizar** (Positiva) — Estimado: 0.10 días — `(CA-17.2.2)`
- Dado el Ticket finalizado en TC-17.04
- Cuando ocurre
- Entonces el Estatus de la petición relacionada se actualiza y queda en su bitácora.

**TC-17.06 — Ticket sin plazo vencido no se modifica** (Positiva) — Estimado: 0.15 días — `(CA-17.2.3)`
- Dado un Ticket en "En Validación" cuyas horas laborales acumuladas aún no alcanzan el Tiempo de Expiración
- Cuando el Job se ejecuta
- Entonces permanece sin cambios.

**TC-17.07 — Ejecución masiva** (Positiva) — Estimado: 0.20 días — `(CA-17.2.4)`
- Dado varios Tickets en "En Validación" con plazo vencido
- Cuando el Job se ejecuta
- Entonces todos se finalizan en la misma ejecución.

**TC-17.08 — Plazo que abarca un fin de semana (sin vencer aún)** (Positiva) — Estimado: 0.20 días — `(CA-17.2.5)`
- Dado un Ticket con Fecha de Inicio de Validación sábado 13:00 y Tiempo de Expiración de 5 horas
- Cuando el Job se ejecuta entre sábado 14:00 y lunes antes de las 13:00
- Entonces permanece sin cambios (solo 1 hora laboral acumulada).

**TC-17.09 — Cumplimiento del plazo tras el fin de semana** (Positiva) — Estimado: 0.15 días — `(CA-17.2.6)`
- Dado el mismo Ticket de TC-17.08
- Cuando el Job se ejecuta el lunes a las 13:00 o después
- Entonces transiciona a "Atendido".

Subtotal RF-17: **1.30 días** (9 casos)

---

### RF-18 — Alta del Grupo de Estados y del Estado "Autorización Financiera"

**TC-18.01 — Alta del Grupo de Estados** (Positiva) — Estimado: 0.02 días — `(CA-18.1.1)`
- Dado que no existe un Grupo de Estados que represente la espera de una autorización financiera
- Cuando se registra conforme a RF-01
- Entonces queda disponible, Activo.

**TC-18.02 — Alta del Estado "Autorización Financiera"** (Positiva) — Estimado: 0.03 días — `(CA-18.1.2)`
- Dado el Grupo de Estados de TC-18.01
- Cuando se registra el Estado "Autorización Financiera" con Clave, Descripción y Mensaje corto
- Entonces se crea Activo y disponible.

Subtotal RF-18: **0.05 días** (2 casos)

---

### RF-19 — Autorización Financiera del Ticket a partir de compras registradas en sus Diagnósticos

**Precondición general:** Ticket con Diagnósticos, al menos uno con compra registrada; usuario con y sin el permiso especial reutilizado de ActivosDiagnosticos; mecanismo para resolver la autorización genérica como Autorizada o Rechazada.

**TC-19.01 — Acción disponible con al menos una compra** (Positiva) — Estimado: 0.05 días — `(CA-19.1.1)`
- Dado un Ticket en "Proceso" con al menos una compra en algún Diagnóstico activo, y usuario con permiso
- Cuando consulta el Ticket
- Entonces la acción para solicitar Autorización Financiera está disponible.

**TC-19.02 — Acción no disponible sin compras registradas** (Negativa) — Estimado: 0.04 días — `(CA-19.1.2)`
- Dado un Ticket en "Proceso" sin compras registradas
- Cuando se consulta
- Entonces la acción no está disponible.

**TC-19.03 — Acción no disponible fuera de Proceso** (Negativa) — Estimado: 0.04 días — `(CA-19.1.3)`
- Dado un Ticket que no está en "Proceso"
- Cuando se consulta
- Entonces la acción no está disponible, con o sin compras.

**TC-19.04 — Acción no disponible sin permiso** (Negativa) — Estimado: 0.04 días — `(CA-19.1.4)`
- Dado un usuario sin el permiso especial
- Cuando consulta un Ticket en "Proceso" con compras
- Entonces la acción no está disponible.

**TC-19.05 — Transición exitosa y reflejo en ServicioCliente** (Positiva) — Estimado: 0.07 días — `(CA-19.1.5)`
- Dado un Ticket en "Proceso" con compras y usuario con permiso
- Cuando ejecuta la acción
- Entonces el Ticket transiciona a "Autorización Financiera" y la petición relacionada refleja el mismo Estado, ambos con bitácora.

**TC-19.06 — Bloqueo de edición en Autorización Financiera** (Negativa) — Estimado: 0.05 días — `(CA-19.1.6)`
- Dado un Ticket en "Autorización Financiera"
- Cuando se intenta editar
- Entonces se impide.

**TC-19.07 — Autorización aprobada** (Positiva) — Estimado: 0.10 días — `(CA-19.2.1)`
- Dado un Ticket en "Autorización Financiera" resuelto como Autorizado
- Cuando ocurre la resolución
- Entonces el Ticket vuelve a "Proceso" y la petición regresa al Estatus previo, ambos con bitácora.

**TC-19.08 — Autorización rechazada** (Positiva) — Estimado: 0.10 días — `(CA-19.2.2)`
- Dado un Ticket en "Autorización Financiera" resuelto como Rechazado
- Cuando ocurre la resolución
- Entonces el Ticket transiciona a "Autorización Rechazada" y la petición se actualiza igual, ambos con bitácora.

**TC-19.09 — Edición restablecida tras autorización aprobada** (Positiva) — Estimado: 0.04 días — `(CA-19.2.3)`
- Dado un Ticket que acaba de volver a "Proceso" tras aprobación
- Cuando se intenta editar
- Entonces se permite.

**TC-19.10 — Sin acción de regreso tras el rechazo** (Negativa) — Estimado: 0.05 días — `(CA-19.2.4)`
- Dado un Ticket en "Autorización Rechazada" por este RF
- Cuando se consulta
- Entonces no existe ninguna acción para regresarlo a otro Estatus.

Subtotal RF-19: **0.58 días** (10 casos)

---

### RF-20 — Job de rechazo automático de Tickets con Autorización Financiera vencida

**Precondición general:** Ticket en "En Autorización" (RF-19) con Autorización Genérica vinculada; capacidad de manipular en BD la fecha de último cambio de Estatus para simular vencimiento de la tolerancia configurada, y de disparar el Job "CancelacionTicket" manualmente.

**TC-20.01 — Rechazo por vencimiento de tolerancia** (Positiva) — Estimado: 0.18 días — `(CA-20.1.1)`
- Dado un Ticket en "En Autorización" con la tolerancia vencida (ajustada en BD)
- Cuando el Job se ejecuta
- Entonces transiciona a "Autorización Rechazada" y queda en bitácora.

**TC-20.02 — Autorización Genérica cancelada** (Positiva) — Estimado: 0.10 días — `(CA-20.1.2)`
- Dado el Ticket rechazado en TC-20.01 con Autorización Genérica vinculada
- Cuando ocurre el rechazo
- Entonces la Autorización Genérica queda Cancelada.

**TC-20.03 — Reflejo en ServicioCliente** (Positiva) — Estimado: 0.10 días — `(CA-20.1.3)`
- Dado el Ticket rechazado en TC-20.01
- Cuando ocurre
- Entonces la petición relacionada se actualiza a "Autorización Rechazada" y queda en su bitácora.

**TC-20.04 — Ticket sin tolerancia vencida no se modifica** (Positiva) — Estimado: 0.15 días — `(CA-20.1.4)`
- Dado un Ticket en "En Autorización" cuya tolerancia aún no vence
- Cuando el Job se ejecuta
- Entonces permanece sin cambios.

**TC-20.05 — Tickets ya rechazados quedan fuera del alcance del Job** (Negativa) — Estimado: 0.12 días — `(CA-20.1.5)`
- Dado un Ticket en "Autorización Rechazada"
- Cuando el Job se ejecuta
- Entonces no es evaluado ni modificado (incluir verificación de que ya no se cancela como antes del RF).

Subtotal RF-20: **0.65 días** (5 casos)

---

### RF-21 — Job de rechazo automático de Solicitudes de Servicio con Autorización Digital vencida

**Precondición general:** Solicitudes de Servicio en "En Autorización", "Autorización Rechazada", "Rechazado" e "Inviable"; capacidad de manipular en BD la fecha de último cambio de Estatus (plazo de 3 días) y de disparar el Job "CancelaSolicitudServicioComputo" manualmente; acceso a bandeja o registro de correos enviados para validar el ajuste de notificación.

**TC-21.01 — Solo procesa En Autorización** (Positiva) — Estimado: 0.12 días — `(CA-21.1.1)`
- Dado Solicitudes en "En Autorización" con 3+ días de antigüedad en ese Estatus
- Cuando el Job se ejecuta
- Entonces únicamente esas Solicitudes son evaluadas.

**TC-21.02 — Autorización Rechazada fuera de alcance** (Negativa) — Estimado: 0.08 días — `(CA-21.1.2)`
- Dado una Solicitud en "Autorización Rechazada"
- Cuando el Job se ejecuta
- Entonces no es evaluada ni modificada.

**TC-21.03 — Rechazado fuera de alcance** (Negativa) — Estimado: 0.08 días — `(CA-21.1.3)`
- Dado una Solicitud en "Rechazado"
- Cuando el Job se ejecuta
- Entonces no es evaluada ni modificada.

**TC-21.04 — Inviable fuera de alcance** (Negativa) — Estimado: 0.08 días — `(CA-21.1.4)`
- Dado una Solicitud en "Inviable"
- Cuando el Job se ejecuta
- Entonces no es evaluada ni modificada.

**TC-21.05 — Rechazo por vencimiento** (Positiva) — Estimado: 0.18 días — `(CA-21.2.1)`
- Dado una Solicitud en "En Autorización" con el plazo de 3 días vencido (ajustado en BD)
- Cuando el Job se ejecuta
- Entonces transiciona a "Autorización Rechazada" y queda en bitácora.

**TC-21.06 — Autorización Genérica cancelada** (Positiva) — Estimado: 0.10 días — `(CA-21.2.2)`
- Dado la Solicitud rechazada en TC-21.05 con Autorización Genérica vinculada
- Cuando ocurre el rechazo
- Entonces la Autorización Genérica queda Cancelada.

**TC-21.07 — Reflejo en ServicioCliente** (Positiva) — Estimado: 0.10 días — `(CA-21.2.3)`
- Dado la Solicitud rechazada en TC-21.05
- Cuando ocurre
- Entonces la petición relacionada se actualiza a "Autorización Rechazada" y queda en su bitácora.

**TC-21.08 — Solicitud sin plazo vencido no se modifica** (Positiva) — Estimado: 0.12 días — `(CA-21.2.4)`
- Dado una Solicitud en "En Autorización" con menos de 3 días de antigüedad
- Cuando el Job se ejecuta
- Entonces permanece sin cambios.

**TC-21.09 — Correo ajustado al rechazo (no cancelación)** (Positiva) — Estimado: 0.10 días — `(CA-21.2.5)`
- Dado la Solicitud rechazada en TC-21.05
- Cuando se envía el correo de notificación al solicitante y al CAU
- Entonces su asunto/mensaje describen un rechazo por vencimiento, no una cancelación.

Subtotal RF-21: **0.96 días** (9 casos)

---

### RF-22 — Cancelación de la petición del cliente desde Monitor CAU

**Precondición general:** Petición del cliente en "Registrado" o "Investigación CAU"; usuario con y sin el permiso especial de CAU (mismo de RF-05); catálogo de Motivos de Cancelación con al menos un motivo distinto de "Otros" y el motivo "Otros" disponible.

**TC-22.01 — Acción visible en Registrado** (Positiva) — Estimado: 0.05 días — `(CA-22.1.1)`
- Dado que la petición está en Estatus "Registrado" y el usuario cuenta con el permiso especial de CAU
- Cuando consulta la petición en Monitor CAU
- Entonces la acción "Cancelar" está visible y disponible.

**TC-22.02 — Acción visible en Investigación CAU** (Positiva) — Estimado: 0.05 días — `(CA-22.1.2)`
- Dado que la petición está en Estatus "Investigación CAU" y el usuario cuenta con el permiso especial de CAU
- Cuando consulta la petición en Monitor CAU
- Entonces la acción "Cancelar" está visible y disponible.

**TC-22.03 — Acción no visible fuera de Registrado/Investigación CAU** (Negativa) — Estimado: 0.05 días — `(CA-22.1.3)`
- Dado que la petición se encuentra en cualquier otro Estatus (ya cuenta con Ticket/Solicitud derivado, o ya está Cancelada)
- Cuando se consulta en Monitor CAU
- Entonces la acción "Cancelar" no está disponible.

**TC-22.04 — Acción no visible por falta de permiso** (Negativa) — Estimado: 0.04 días — `(CA-22.1.4)`
- Dado un usuario sin el permiso especial de CAU
- Cuando consulta una petición en "Registrado" o "Investigación CAU"
- Entonces la acción "Cancelar" no está disponible.

**TC-22.05 — Motivo de Cancelación obligatorio** (Negativa) — Estimado: 0.04 días — `(CA-22.1.5)`
- Dado que el usuario ejecuta la acción "Cancelar"
- Cuando intenta completarla sin seleccionar un Motivo de Cancelación
- Entonces el sistema impide continuar e indica que el motivo es obligatorio.

**TC-22.06 — Texto libre obligatorio al elegir Otros** (Negativa) — Estimado: 0.04 días — `(CA-22.1.6)`
- Dado que el usuario selecciona el Motivo de Cancelación "Otros"
- Cuando intenta completar la cancelación sin capturar el texto libre del motivo específico
- Entonces el sistema impide continuar e indica que el texto es obligatorio.

**TC-22.07 — Texto libre no exigido para otros motivos** (Positiva) — Estimado: 0.04 días — `(CA-22.1.7)`
- Dado que el usuario selecciona un Motivo de Cancelación distinto de "Otros"
- Cuando completa la cancelación sin capturar ningún texto adicional
- Entonces el sistema permite completar la operación sin exigir dicho texto.

**TC-22.08 — Cancelación exitosa y registro en bitácora** (Positiva) — Estimado: 0.08 días — `(CA-22.1.8)`
- Dado que la petición está en "Registrado" o "Investigación CAU", el usuario cuenta con el permiso especial de CAU, y se selecciona un Motivo de Cancelación válido (con texto libre si es "Otros")
- Cuando se confirma la cancelación
- Entonces la petición transiciona a "Cancelado" y queda registrado en su bitácora el movimiento junto con el Motivo de Cancelación (y el texto libre, cuando aplique).

**TC-22.09 — Estatus terminal sin acción de regreso** (Negativa) — Estimado: 0.05 días — `(CA-22.1.9)`
- Dado una petición en "Cancelado" por efecto de esta acción
- Cuando se consulta la petición
- Entonces no existe ninguna acción disponible para regresarla a "Registrado", "Investigación CAU" o a cualquier otro Estatus.

Subtotal RF-22: **0.44 días** (9 casos)

---

### RF-23 — Alta de los Estatus "Solicitar Análisis Técnico" y "Entregado"

**TC-23.01 — Estatus "Solicitar Análisis Técnico" disponible** (Positiva) — Estimado: 0.03 días — `(CA-23.1.1)`
- Dado que se requiere transicionar una Solicitud de Servicio marcada como Proyecto Interno
- Cuando se consulta el catálogo de Estatus disponibles
- Entonces "Solicitar Análisis Técnico" existe y puede asignarse.

**TC-23.02 — "Solicitar Análisis Técnico" no disponible para Proyecto no interno** (Negativa) — Estimado: 0.03 días — `(CA-23.1.2)`
- Dado una Solicitud de Servicio que no es Proyecto Interno
- Cuando se revisan sus transiciones posibles
- Entonces "Solicitar Análisis Técnico" no aparece como una de ellas.

**TC-23.03 — Estatus "Entregado" disponible** (Positiva) — Estimado: 0.03 días — `(CA-23.2.1)`
- Dado que se requiere cerrar exitosamente una Solicitud de Servicio marcada como Proyecto Interno
- Cuando se consulta el catálogo de Estatus disponibles
- Entonces "Entregado" existe y puede asignarse.

**TC-23.04 — "Entregado" no disponible para Proyecto no interno** (Negativa) — Estimado: 0.03 días — `(CA-23.2.2)`
- Dado una Solicitud de Servicio que no es Proyecto Interno
- Cuando se revisan sus transiciones posibles
- Entonces "Entregado" no aparece como una de ellas, y su cierre exitoso sigue resultando en "Completado".

Subtotal RF-23: **0.12 días** (4 casos)

---

### RF-24 — Registro directo de Solicitud de Servicio como Proyecto Interno con generación automática del Servicio Cliente

**Precondición general:** Registro de una nueva Solicitud de Servicio marcada como Proyecto Interno, sin Servicio Cliente vinculado.

**TC-24.01 — Generación automática exitosa** (Positiva) — Estimado: 0.10 días — `(CA-24.1.1)`
- Dado que se registra una nueva Solicitud de Servicio marcada como Proyecto Interno sin Servicio Cliente vinculado
- Cuando se guarda por primera vez
- Entonces el sistema genera un Servicio Cliente con los datos del solicitante copiados de la Solicitud, en Estatus "Registrado", con su bitácora inicial, y vincula la Solicitud a dicho Servicio Cliente.

**TC-24.02 — Sin captura adicional** (Positiva) — Estimado: 0.06 días — `(CA-24.1.2)`
- Dado el registro descrito en TC-24.01
- Cuando se completa el registro
- Entonces el usuario no debe capturar manualmente ningún dato adicional del Servicio Cliente, más allá de lo ya capturado en la Solicitud de Servicio.

**TC-24.03 — Sin duplicar Servicio Cliente si ya existe uno vinculado** (Negativa) — Estimado: 0.07 días — `(CA-24.1.3)`
- Dado que la Solicitud de Servicio ya cuenta con un Servicio Cliente vinculado al registrarse
- Cuando se guarda
- Entonces no se genera un Servicio Cliente adicional.

Subtotal RF-24: **0.23 días** (3 casos)

---

### RF-25 — Sincronización transversal de Estatus y bitácoras entre la Solicitud de Servicio (Proyecto Interno) y su Servicio Cliente

**Precondición general:** Solicitud de Servicio marcada como Proyecto Interno con su Servicio Cliente generado (RF-24).

**TC-25.01 — Reflejo en cada transición** (Positiva) — Estimado: 0.10 días — `(CA-25.1.1)`
- Dado que una Solicitud de Servicio marcada como Proyecto Interno transiciona a cualquier Estatus del flujo de este documento
- Cuando dicha transición ocurre
- Entonces el Estatus del Servicio Cliente relacionado se actualiza al mismo Estatus y queda registrado en su bitácora.

**TC-25.02 — Trazabilidad completa del ciclo de vida** (Positiva) — Estimado: 0.15 días — `(CA-25.1.2)`
- Dado el histórico completo de una Solicitud de Servicio en Proyecto Interno, desde su registro hasta su cierre (Entregado, Cancelado o Inviable)
- Cuando se consulta la bitácora del Servicio Cliente relacionado
- Entonces se observa un registro por cada transición de Estatus ocurrida en la Solicitud de Servicio, sin omisiones.

**TC-25.03 — Sin efecto en Proyecto no interno** (Negativa) — Estimado: 0.06 días — `(CA-25.1.3)`
- Dado una Solicitud de Servicio que no es Proyecto Interno
- Cuando transiciona de Estatus
- Entonces esta regla no aplica; dicha Solicitud se sincroniza con su Servicio Cliente conforme a RF-26 y RF-27.

Subtotal RF-25: **0.31 días** (3 casos)

---

### RF-26 — Generación automática de la Solicitud de Servicio desde el Servicio Cliente y sincronización durante Registrado e Investigación CAU

**Precondición general:** Servicio Cliente cuyo Servicio elegido es de tipo Innovación y Negocios (RF-47).

**TC-26.01 — Generación automática** (Positiva) — Estimado: 0.08 días — `(CA-26.1.1)`
- Dado un Servicio Cliente cuyo Servicio elegido es de tipo Innovación y Negocios
- Cuando se registra dicho Servicio Cliente
- Entonces el sistema genera automáticamente la Solicitud de Servicio (Gestión de Proyectos) relacionada.

**TC-26.02 — Reflejo durante Registrado e Investigación CAU** (Positiva) — Estimado: 0.08 días — `(CA-26.1.2)`
- Dado el Servicio Cliente y la Solicitud de Servicio de TC-26.01
- Cuando el Servicio Cliente se encuentra en "Registrado" o transiciona a "Investigación CAU" (RF-05)
- Entonces la Solicitud de Servicio refleja el mismo Estatus, quedando registrado en su propia bitácora.

**TC-26.03 — Cancelación heredada** (Positiva) — Estimado: 0.08 días — `(CA-26.1.3)`
- Dado el Servicio Cliente y la Solicitud de Servicio de TC-26.01, con el Servicio Cliente en "Registrado" o "Investigación CAU"
- Cuando el Servicio Cliente se cancela conforme a RF-22
- Entonces la Solicitud de Servicio relacionada transiciona a "Cancelado", quedando registrado en su bitácora.

Subtotal RF-26: **0.24 días** (3 casos)

---

### RF-27 — Registro automático de autorización digital para la Solicitud de Servicio generada desde Servicio Cliente

**Precondición general:** Solicitud de Servicio generada conforme a RF-26; capacidad de provocar tanto una autorización digital exitosa como una fallida.

**TC-27.01 — Autorización automática exitosa** (Positiva) — Estimado: 0.07 días — `(CA-27.1.1)`
- Dado que se genera una Solicitud de Servicio conforme a RF-26
- Cuando el sistema registra su autorización digital automáticamente sin errores
- Entonces la Solicitud queda en Estatus "En Autorización" sin solicitar confirmación manual.

**TC-27.02 — Falla en la autorización automática** (Negativa) — Estimado: 0.09 días — `(CA-27.1.2)`
- Dado que el registro automático de la autorización digital no puede completarse
- Cuando ocurre dicha falla al generarse la Solicitud
- Entonces la Solicitud queda en Estatus "Requiere Autorización", disponible para solicitud manual.

**TC-27.03 — Rechazo digital** (Positiva) — Estimado: 0.07 días — `(CA-27.1.3)`
- Dado una Solicitud de Servicio en Estatus "En Autorización"
- Cuando el autorizador digital la rechaza
- Entonces la Solicitud transiciona a "Autorización Rechazada".

**TC-27.04 — Reflejo en Servicio Cliente** (Positiva) — Estimado: 0.06 días — `(CA-27.1.4)`
- Dado cualquiera de las transiciones anteriores
- Cuando ocurre
- Entonces queda registrada en la bitácora de la Solicitud y reflejada en el Estatus y la bitácora del Servicio Cliente relacionado.

Subtotal RF-27: **0.29 días** (4 casos)

---

### RF-28 — Acción "Solicitar Análisis Técnico"

**Precondición general:** Solicitud de Servicio en "Registrado" (Proyecto Interno) o "En Autorización" (Flujo B); usuario perteneciente/hijo de Innovación y usuario que no lo es.

**TC-28.01 — Acción visible y disponible en Proyecto Interno** (Positiva) — Estimado: 0.05 días — `(CA-28.1.1)`
- Dado una Solicitud de Servicio marcada como Proyecto Interno en Estatus "Registrado", consultada por un usuario perteneciente o hijo de Innovación
- Cuando se consulta la Solicitud
- Entonces la acción "Solicitar Análisis Técnico" está visible y disponible.

**TC-28.02 — Acción visible y disponible en el Flujo B** (Positiva) — Estimado: 0.05 días — `(CA-28.1.2)`
- Dado una Solicitud de Servicio que no es Proyecto Interno, en Estatus "En Autorización", consultada por un usuario perteneciente o hijo de Innovación
- Cuando se consulta la Solicitud
- Entonces la acción "Solicitar Análisis Técnico" está visible y disponible.

**TC-28.03 — No disponible por Estatus inválido** (Negativa) — Estimado: 0.04 días — `(CA-28.1.3)`
- Dado una Solicitud de Servicio que no está en el Estatus de origen que corresponde a su flujo
- Cuando se consulta
- Entonces la acción no está disponible.

**TC-28.04 — No disponible por departamento** (Negativa) — Estimado: 0.04 días — `(CA-28.1.4)`
- Dado un usuario que no pertenece ni es hijo del departamento de Innovación
- Cuando consulta una Solicitud de Servicio en su Estatus de origen correspondiente
- Entonces la acción no está disponible.

**TC-28.05 — Transición exitosa y reflejo en Servicio Cliente** (Positiva) — Estimado: 0.08 días — `(CA-28.1.5)`
- Dado que se cumplen las condiciones de disponibilidad
- Cuando el usuario ejecuta la acción
- Entonces la Solicitud transiciona a "Solicitar Análisis Técnico", queda registrado en su bitácora, y el Servicio Cliente relacionado refleja el mismo Estatus en su Estatus y bitácora.

Subtotal RF-28: **0.26 días** (5 casos)

---

### RF-29 — Acción "Iniciar Análisis Técnico"

**Precondición general:** Solicitud de Servicio en "Solicitar Análisis Técnico"; al menos un Servicio registrado en la Solicitud perteneciente al departamento del usuario de prueba, y una Solicitud cuyos Servicios registrados pertenezcan todos a un departamento distinto.

**TC-29.01 — Acción visible y disponible** (Positiva) — Estimado: 0.06 días — `(CA-29.1.1)`
- Dado una Solicitud de Servicio en Estatus "Solicitar Análisis Técnico", con al menos un Servicio registrado del departamento del usuario en sesión, y dicho usuario perteneciente o hijo de Innovación
- Cuando se consulta la Solicitud
- Entonces la acción "Iniciar Análisis Técnico" está visible y disponible.

**TC-29.02 — No disponible por Estatus inválido** (Negativa) — Estimado: 0.04 días — `(CA-29.1.2)`
- Dado una Solicitud de Servicio que no está en "Solicitar Análisis Técnico"
- Cuando se consulta
- Entonces la acción no está disponible.

**TC-29.03 — No disponible por departamento** (Negativa) — Estimado: 0.04 días — `(CA-29.1.3)`
- Dado un usuario que no pertenece ni es hijo del departamento de Innovación
- Cuando consulta una Solicitud en "Solicitar Análisis Técnico"
- Entonces la acción no está disponible.

**TC-29.04 — No disponible si ningún Servicio pertenece al departamento del usuario** (Negativa) — Estimado: 0.08 días — `(CA-29.1.4)`
- Dado un usuario que pertenece o es hijo del departamento de Innovación, consultando una Solicitud en "Solicitar Análisis Técnico" cuyos Servicios registrados pertenecen todos a un departamento distinto al del usuario
- Cuando consulta la Solicitud
- Entonces la acción no está disponible.

**TC-29.05 — Transición exitosa y reflejo en Servicio Cliente** (Positiva) — Estimado: 0.08 días — `(CA-29.1.5)`
- Dado que se cumplen las condiciones de disponibilidad
- Cuando el usuario ejecuta la acción
- Entonces la Solicitud transiciona a "Análisis Técnico", queda registrado en su bitácora, y el Servicio Cliente relacionado refleja el mismo Estatus en su Estatus y bitácora.

Subtotal RF-29: **0.30 días** (5 casos)

---

### RF-30 — Acción "Solicitar Autorización" desde Análisis Técnico

**Precondición general:** Solicitud de Servicio en "Análisis Técnico"; mismas combinaciones de departamento/Servicio de RF-29.

**TC-30.01 — Acción visible y disponible** (Positiva) — Estimado: 0.06 días — `(CA-30.1.1)`
- Dado una Solicitud de Servicio en Estatus "Análisis Técnico", con al menos un Servicio registrado del departamento del usuario en sesión, y dicho usuario perteneciente o hijo de Innovación
- Cuando se consulta la Solicitud
- Entonces la acción "Solicitar Autorización" está visible y disponible.

**TC-30.02 — No disponible por Estatus inválido** (Negativa) — Estimado: 0.04 días — `(CA-30.1.2)`
- Dado una Solicitud de Servicio que no está en "Análisis Técnico"
- Cuando se consulta
- Entonces la acción no está disponible.

**TC-30.03 — No disponible por departamento** (Negativa) — Estimado: 0.06 días — `(CA-30.1.3)`
- Dado un usuario que no pertenece ni es hijo del departamento de Innovación, o para quien ningún Servicio registrado pertenece a su departamento
- Cuando consulta una Solicitud en "Análisis Técnico"
- Entonces la acción no está disponible.

**TC-30.04 — Transición exitosa y reflejo en Servicio Cliente** (Positiva) — Estimado: 0.08 días — `(CA-30.1.4)`
- Dado que se cumplen las condiciones de disponibilidad
- Cuando el usuario ejecuta la acción
- Entonces la Solicitud transiciona a "Solicitud Autorización", queda registrado en su bitácora, y el Servicio Cliente relacionado refleja el mismo Estatus en su Estatus y bitácora.

Subtotal RF-30: **0.24 días** (4 casos)

---

### RF-31 — Autorización Interna INN sobre la Solicitud de Servicio

**Precondición general:** Solicitud de Servicio en "Solicitud Autorización"; usuario con y sin el permiso especial de Autorizador de Proyectos ya existente.

**TC-31.01 — Autorización disponible desde Solicitud Autorización** (Positiva) — Estimado: 0.05 días — `(CA-31.1.1)`
- Dado una Solicitud de Servicio en Estatus "Solicitud Autorización" y un usuario con el permiso especial de Autorizador de Proyectos
- Cuando consulta la Solicitud
- Entonces las acciones de Autorización Interna INN están disponibles.

**TC-31.02 — Autorización exitosa** (Positiva) — Estimado: 0.07 días — `(CA-31.1.2)`
- Dado lo anterior
- Cuando el usuario autoriza la ejecución
- Entonces la Solicitud transiciona a "Autorizado", queda registrado el responsable de Innovación que autoriza, y el Servicio Cliente relacionado refleja el mismo Estatus en su Estatus y bitácora.

**TC-31.03 — Rechazo (Inviable)** (Positiva) — Estimado: 0.07 días — `(CA-31.1.3)`
- Dado lo mismo
- Cuando el usuario invalida/rechaza la ejecución
- Entonces la Solicitud transiciona a "Inviable", quedando registrado en su bitácora, y el Servicio Cliente relacionado refleja el mismo Estatus en su Estatus y bitácora.

**TC-31.04 — No disponible sin permiso** (Negativa) — Estimado: 0.04 días — `(CA-31.1.4)`
- Dado un usuario sin el permiso especial de Autorizador de Proyectos
- Cuando consulta una Solicitud en "Solicitud Autorización"
- Entonces las acciones de Autorización Interna INN no están disponibles.

Subtotal RF-31: **0.23 días** (4 casos)

---

### RF-32 — Acción "Pasar a En Espera"

**Precondición general:** Solicitud de Servicio en "Autorizado"; usuario con y sin el permiso especial nuevo de Avance de Ejecución.

**TC-32.01 — Acción visible y disponible** (Positiva) — Estimado: 0.05 días — `(CA-32.1.1)`
- Dado una Solicitud de Servicio en Estatus "Autorizado", consultada por un usuario con el permiso especial de Avance de Ejecución
- Cuando se consulta la Solicitud
- Entonces la acción "Pasar a En Espera" está visible y disponible.

**TC-32.02 — No disponible por Estatus inválido** (Negativa) — Estimado: 0.04 días — `(CA-32.1.2)`
- Dado una Solicitud que no está en "Autorizado"
- Cuando se consulta
- Entonces la acción no está disponible.

**TC-32.03 — No disponible sin permiso** (Negativa) — Estimado: 0.04 días — `(CA-32.1.3)`
- Dado un usuario sin el permiso especial de Avance de Ejecución
- Cuando consulta una Solicitud en "Autorizado"
- Entonces la acción no está disponible.

**TC-32.04 — Transición exitosa y reflejo en Servicio Cliente** (Positiva) — Estimado: 0.07 días — `(CA-32.1.4)`
- Dado que se cumplen las condiciones de disponibilidad
- Cuando el usuario ejecuta la acción
- Entonces la Solicitud transiciona a "En Espera", queda registrado en su bitácora, y el Servicio Cliente relacionado refleja el mismo Estatus en su Estatus y bitácora.

Subtotal RF-32: **0.20 días** (4 casos)

---

### RF-33 — Acción "Pasar a En Proceso"

**Precondición general:** Solicitud de Servicio en "En Espera"; mismo permiso especial de Avance de Ejecución de RF-32.

**TC-33.01 — Acción visible y disponible** (Positiva) — Estimado: 0.05 días — `(CA-33.1.1)`
- Dado una Solicitud de Servicio en Estatus "En Espera", consultada por un usuario con el permiso especial de Avance de Ejecución
- Cuando se consulta la Solicitud
- Entonces la acción "Pasar a En Proceso" está visible y disponible.

**TC-33.02 — No disponible por Estatus inválido** (Negativa) — Estimado: 0.04 días — `(CA-33.1.2)`
- Dado una Solicitud que no está en "En Espera"
- Cuando se consulta
- Entonces la acción no está disponible.

**TC-33.03 — No disponible sin permiso** (Negativa) — Estimado: 0.04 días — `(CA-33.1.3)`
- Dado un usuario sin el permiso especial de Avance de Ejecución
- Cuando consulta una Solicitud en "En Espera"
- Entonces la acción no está disponible.

**TC-33.04 — Transición exitosa y reflejo en Servicio Cliente** (Positiva) — Estimado: 0.07 días — `(CA-33.1.4)`
- Dado que se cumplen las condiciones de disponibilidad
- Cuando el usuario ejecuta la acción
- Entonces la Solicitud transiciona a "En Proceso", queda registrado en su bitácora, y el Servicio Cliente relacionado refleja el mismo Estatus en su Estatus y bitácora.

Subtotal RF-33: **0.20 días** (4 casos)

---

### RF-34 — Aplicabilidad de cierre, Stop Estratégico y cancelación ya existentes

**Precondición general:** Solicitud de Servicio en "En Proceso" (para cierre y Stop Estratégico) y en "Registrado" (para cancelación); usuario con el permiso especial de Stop Estratégico ya existente.

**TC-34.01 — Cierre reflejado en Servicio Cliente** (Positiva) — Estimado: 0.07 días — `(CA-34.1.1)`
- Dado una Solicitud de Servicio en "En Proceso"
- Cuando se ejecuta la acción "Completar Proyecto"
- Entonces la Solicitud transiciona a "Entregado" (no a "Completado") y el Servicio Cliente relacionado refleja el mismo Estatus en su Estatus y bitácora.

**TC-34.02 — Stop Estratégico reflejado en Servicio Cliente** (Positiva) — Estimado: 0.06 días — `(CA-34.1.2)`
- Dado una Solicitud de Servicio en "En Proceso" y un usuario con el permiso especial de Stop Estratégico
- Cuando se ejecuta la acción "Stop Estratégico"
- Entonces la Solicitud transiciona a "Stop Estratégico" y el Servicio Cliente relacionado refleja el mismo Estatus en su Estatus y bitácora.

**TC-34.03 — Reverso de Stop Estratégico reflejado en Servicio Cliente** (Positiva) — Estimado: 0.06 días — `(CA-34.1.3)`
- Dado una Solicitud de Servicio en "Stop Estratégico"
- Cuando se ejecuta la acción de reverso a "En Proceso"
- Entonces la Solicitud regresa a "En Proceso" y el Servicio Cliente relacionado refleja el mismo Estatus en su Estatus y bitácora.

**TC-34.04 — Cancelación reflejada en Servicio Cliente** (Positiva) — Estimado: 0.06 días — `(CA-34.1.4)`
- Dado una Solicitud de Servicio en "Registrado"
- Cuando se ejecuta la cancelación ya existente
- Entonces la Solicitud transiciona a "Cancelado" y el Servicio Cliente relacionado refleja el mismo Estatus en su Estatus y bitácora.

Subtotal RF-34: **0.25 días** (4 casos)

---

### RF-35 — Sincronización del Estatus de la Solicitud de Servicio de Equipo de Cómputo con el Servicio Cliente durante Registrado e Investigación CAU

**Precondición general:** Servicio Cliente cuyo Servicio elegido requiere equipo (`RequiereEquipo`, RF-47), generando la Solicitud de Servicio de Equipo de Cómputo mediante el wizard (RF-08).

**TC-35.01 — Reflejo durante Registrado e Investigación CAU** (Positiva) — Estimado: 0.08 días — `(CA-35.1.1)`
- Dado un Servicio Cliente que genera, mediante el wizard de RF-08, una Solicitud de Servicio de Equipo de Cómputo
- Cuando el Servicio Cliente se encuentra en "Registrado" o transiciona a "Investigación CAU" (RF-05)
- Entonces la Solicitud de Servicio refleja el mismo Estatus, quedando registrado en su propia bitácora.

**TC-35.02 — Cancelación heredada** (Positiva) — Estimado: 0.08 días — `(CA-35.1.2)`
- Dado lo anterior, con el Servicio Cliente en "Registrado" o "Investigación CAU"
- Cuando el Servicio Cliente se cancela conforme a RF-22
- Entonces la Solicitud de Servicio relacionada transiciona a "Cancelado", quedando registrado en su bitácora.

**TC-35.03 — Sin efecto en el detalle** (Positiva) — Estimado: 0.06 días — `(CA-35.1.3)`
- Dado lo anterior
- Cuando ocurre cualquiera de las transiciones descritas
- Entonces el Estatus de cada registro `SolicitudServicioEquipoComputo` del detalle no se modifica por esta regla.

Subtotal RF-35: **0.22 días** (3 casos)

---

### RF-36 — Sincronización de la Solicitud de Servicio de Equipo de Cómputo con la autorización digital del detalle (Requiere Autorización / En Autorización / Autorización Rechazada)

**Precondición general:** Solicitud de Servicio de Equipo de Cómputo con dos o más registros de detalle `SolicitudServicioEquipoComputo`, para poder evaluar los criterios de agregación "al menos uno" y "todos".

**TC-36.01 — Requiere Autorización (al menos uno)** (Positiva) — Estimado: 0.14 días — `(CA-36.1.1)`
- Dado una Solicitud de Servicio de Equipo de Cómputo con al menos un registro de detalle que alcanza "Requiere Autorización"
- Cuando dicho detalle transiciona
- Entonces la Solicitud de Servicio transiciona a "Requiere Autorización", quedando registrado en su bitácora y reflejado en el Servicio Cliente relacionado.

**TC-36.02 — En Autorización** (Positiva) — Estimado: 0.10 días — `(CA-36.1.2)`
- Dado lo anterior
- Cuando se envía el documento de autorización genérica que agrupa los detalles pendientes
- Entonces la Solicitud de Servicio transiciona a "En Autorización".

**TC-36.03 — Autorización Rechazada por rechazo total (todos)** (Positiva) — Estimado: 0.16 días — `(CA-36.1.3)`
- Dado una Solicitud de Servicio en "En Autorización" cuyos registros de detalle incluidos en la autorización son, en su totalidad, rechazados o invalidados
- Cuando ocurre dicho rechazo
- Entonces la Solicitud de Servicio transiciona a "Autorización Rechazada".

**TC-36.04 — Permanece En Autorización ante rechazo parcial** (Negativa) — Estimado: 0.16 días — `(CA-36.1.4)`
- Dado una Solicitud de Servicio en "En Autorización" con varios registros de detalle incluidos en la autorización
- Cuando solo una parte de ellos es rechazada, permaneciendo otros pendientes o autorizados
- Entonces la Solicitud de Servicio permanece en "En Autorización".

**TC-36.05 — Sin efecto en el Estatus propio del detalle** (Positiva) — Estimado: 0.06 días — `(CA-36.1.5)`
- Dado cualquiera de las transiciones anteriores
- Cuando ocurre
- Entonces el Estatus propio de cada registro `SolicitudServicioEquipoComputo` no se modifica por esta regla, más allá del ya determinado por el mecanismo de autorización existente.

Subtotal RF-36: **0.62 días** (5 casos)

---

### RF-37 — Acción "Iniciar Análisis Técnico" sobre la Solicitud de Servicio de Equipo de Cómputo

**Precondición general:** Solicitud de Servicio de Equipo de Cómputo en "En Autorización" con al menos un registro de detalle en "Autorizado"; usuario con y sin el permiso especial de CAU.

**TC-37.01 — Acción visible y disponible** (Positiva) — Estimado: 0.07 días — `(CA-37.1.1)`
- Dado una Solicitud de Servicio de Equipo de Cómputo en "En Autorización" con al menos un registro de detalle en Estatus "Autorizado", consultada por un usuario con el permiso especial de CAU
- Cuando se consulta la Solicitud
- Entonces la acción "Iniciar Análisis Técnico" está visible y disponible.

**TC-37.02 — No disponible por Estatus inválido** (Negativa) — Estimado: 0.05 días — `(CA-37.1.2)`
- Dado una Solicitud que no está en "En Autorización", o que no tiene ningún registro de detalle en "Autorizado"
- Cuando se consulta
- Entonces la acción no está disponible.

**TC-37.03 — No disponible sin permiso** (Negativa) — Estimado: 0.04 días — `(CA-37.1.3)`
- Dado un usuario sin el permiso especial de CAU
- Cuando consulta una Solicitud en condiciones válidas
- Entonces la acción no está disponible.

**TC-37.04 — Transición exitosa y reflejo en Servicio Cliente** (Positiva) — Estimado: 0.08 días — `(CA-37.1.4)`
- Dado que se cumplen las condiciones de disponibilidad
- Cuando el usuario ejecuta la acción
- Entonces la Solicitud transiciona a "Análisis Técnico", queda registrado en su bitácora, y el Servicio Cliente relacionado refleja el mismo Estatus en su Estatus y bitácora.

Subtotal RF-37: **0.24 días** (4 casos)

---

### RF-38 — Transición automática a "En Proceso" al iniciar la atención operativa del detalle

**Precondición general:** Solicitud de Servicio de Equipo de Cómputo en "Análisis Técnico" con dos o más registros de detalle.

**TC-38.01 — Transición automática exitosa** (Positiva) — Estimado: 0.10 días — `(CA-38.1.1)`
- Dado una Solicitud de Servicio de Equipo de Cómputo en "Análisis Técnico"
- Cuando alguno de sus registros de detalle transiciona por primera vez a "Revisado", "Pendiente Surtir", "Proceso Compra", "Soporte" o "Esperando Usuario"
- Entonces la Solicitud transiciona automáticamente a "En Proceso", quedando registrado en su bitácora y reflejado en el Servicio Cliente relacionado.

**TC-38.02 — Sin efecto en el avance del detalle** (Positiva) — Estimado: 0.06 días — `(CA-38.1.2)`
- Dado lo anterior
- Cuando ocurre la transición del maestro
- Entonces el cálculo de avance del Servicio relacionado y el Estatus propio del registro de detalle no se ven alterados por esta regla.

**TC-38.03 — Sin retroceso** (Negativa) — Estimado: 0.08 días — `(CA-38.1.3)`
- Dado una Solicitud de Servicio ya en "En Proceso"
- Cuando alguno de sus registros de detalle transiciona nuevamente entre los Estatus operativos listados
- Entonces la Solicitud permanece en "En Proceso", sin volver a ejecutar la transición.

Subtotal RF-38: **0.24 días** (3 casos)

---

### RF-39 — Transición a "Entregado" al completarse la totalidad de los Equipos de Cómputo de la Solicitud

**Precondición general:** Solicitud de Servicio de Equipo de Cómputo en "En Proceso" con dos o más registros de detalle activos, incluyendo un escenario con registros en "Cancelado"/"Rechazado".

**TC-39.01 — Cierre automático exitoso (todos)** (Positiva) — Estimado: 0.16 días — `(CA-39.1.1)`
- Dado una Solicitud de Servicio de Equipo de Cómputo en "En Proceso" con dos o más registros de detalle activos
- Cuando el último de ellos transiciona a "Entregado"
- Entonces la Solicitud transiciona automáticamente a "Entregado", quedando registrado en su bitácora y reflejado en el Servicio Cliente relacionado.

**TC-39.02 — No cierra con entregas parciales** (Negativa) — Estimado: 0.14 días — `(CA-39.1.2)`
- Dado una Solicitud de Servicio con varios registros de detalle activos
- Cuando solo una parte de ellos alcanza "Entregado" y los demás permanecen en otro Estatus
- Entonces la Solicitud permanece en "En Proceso".

**TC-39.03 — Registros cancelados o rechazados no bloquean el cierre** (Positiva) — Estimado: 0.16 días — `(CA-39.1.3)`
- Dado una Solicitud de Servicio con algunos registros de detalle en "Cancelado" o "Rechazado" y el resto de los registros activos en "Entregado"
- Cuando se evalúa el cierre
- Entonces la Solicitud transiciona a "Entregado", sin que los registros cancelados o rechazados lo impidan.

**TC-39.04 — Estatus terminal** (Negativa) — Estimado: 0.06 días — `(CA-39.1.4)`
- Dado una Solicitud de Servicio en "Entregado"
- Cuando se revisan las acciones disponibles
- Entonces no existe ninguna acción de reversa hacia un Estatus anterior.

Subtotal RF-39: **0.52 días** (4 casos)

---

### RF-40 — Catálogo de Notificación de Estatus

**Precondición general:** Usuario administrador con acceso al catálogo de Notificación de Estatus.

**TC-40.01 — Alta exitosa** (Positiva) — Estimado: 0.04 días — `(CA-40.1.1)`
- Dado que el administrador captura un Estatus de la lista permitida, sin que exista otro registro Activo para el mismo Estatus, junto con Descripción e Ícono
- Cuando seleccione Registrar
- Entonces el sistema crea el registro con Estado del Registro = Activo.

**TC-40.02 — Estatus duplicado** (Negativa) — Estimado: 0.04 días — `(CA-40.1.2)`
- Dado que ya existe un registro Activo del catálogo para un Estatus
- Cuando el administrador intente registrar otro para el mismo Estatus
- Entonces el sistema impide el registro e informa que ya existe uno Activo para ese Estatus.

**TC-40.03 — Campos obligatorios** (Negativa) — Estimado: 0.04 días — `(CA-40.1.3)`
- Dado que el administrador no captura la Descripción o el Ícono
- Cuando intente registrar el catálogo
- Entonces el sistema impide el registro e indica los campos faltantes.

**TC-40.04 — Ausencia de catálogo activo al notificar** (Negativa) — Estimado: 0.08 días — `(CA-40.1.4)`
- Dado un ServicioCliente que transiciona a un Estatus de esta sección sin que exista un registro Activo del catálogo para dicho Estatus
- Cuando se ejecuta el disparo de RF-46
- Entonces no se envía la notificación in-app ni la push, el correo sigue su propio flujo (RF-44), y la ausencia queda registrada en la bitácora de RF-42.

Subtotal RF-40: **0.20 días** (4 casos)

---

### RF-41 — Alta de plantillas de correo para los once Estatus

**Precondición general:** Catálogo `Email`/`EmailModulo`/`VariableSistema` disponible; las once plantillas de correo dadas de alta conforme a RF-41.

**TC-41.01 — Plantilla disponible para cada Estatus** (Positiva) — Estimado: 0.10 días — `(CA-41.1.1)`
- Dado cualquiera de los once Estatus de esta sección
- Cuando se consulta la `VariableSistema` correspondiente
- Entonces esta resuelve a un `EmailModulo` con un registro `Email` Activo con Asunto y Mensaje capturados (verificar para los 11 Estatus).

**TC-41.02 — Ausencia de plantilla configurada** (Negativa) — Estimado: 0.07 días — `(CA-41.1.2)`
- Dado un Estatus de esta sección sin `VariableSistema` configurada, o cuyo `Email` resuelto no está Activo
- Cuando se dispara el envío de correo de RF-44 para dicho Estatus
- Entonces el correo no se envía, y la ausencia queda registrada en la bitácora de RF-42.

Subtotal RF-41: **0.17 días** (2 casos)

---

### RF-42 — Bitácora de envío (ServicioCliente Notificación)

**Precondición general:** ServicioCliente en condiciones de disparar los tres canales de notificación (RF-46).

**TC-42.01 — Registro por canal** (Positiva) — Estimado: 0.10 días — `(CA-42.1.1)`
- Dado que una transición de ServicioCliente dispara los tres canales de RF-46
- Cuando se ejecuta el disparo
- Entonces se crean tres registros en la bitácora, uno por canal, cada uno con su propio resultado (Enviada o Fallida).

**TC-42.02 — Falla aislada por canal** (Negativa) — Estimado: 0.10 días — `(CA-42.1.2)`
- Dado que el canal de correo falla (por ejemplo, por CA-41.1.2) mientras los canales in-app y push se envían exitosamente
- Cuando se consulta la bitácora
- Entonces el registro del canal Correo queda como Fallida con su motivo, y los registros de los otros dos canales quedan como Enviada.

**TC-42.03 — Bitácora de solo lectura** (Negativa) — Estimado: 0.05 días — `(CA-42.1.3)`
- Dado un registro ya creado en esta bitácora
- Cuando se intenta editarlo o eliminarlo
- Entonces el sistema lo impide.

Subtotal RF-42: **0.25 días** (3 casos)

---

### RF-43 — Notificación dentro del sistema al solicitante

**Precondición general:** ServicioCliente con `PersonalReporta` identificado; catálogo de Notificación de Estatus (RF-40) precargado.

**TC-43.01 — Notificación generada** (Positiva) — Estimado: 0.08 días — `(CA-43.1.1)`
- Dado un ServicioCliente que transiciona a uno de los once Estatus, con un registro Activo del catálogo de RF-40 para dicho Estatus
- Cuando ocurre la transición
- Entonces se genera una notificación visible para el `PersonalReporta`, con la Descripción y el Ícono del catálogo, y queda registrada en la bitácora de RF-42 como Enviada.

**TC-43.02 — Visibilidad acotada al solicitante** (Negativa) — Estimado: 0.06 días — `(CA-43.1.2)`
- Dado lo anterior
- Cuando otro usuario, distinto del `PersonalReporta`, consulta sus propias notificaciones
- Entonces no ve la notificación generada para el ServicioCliente de otro solicitante.

**TC-43.03 — Marcado de lectura** (Positiva) — Estimado: 0.05 días — `(CA-43.1.3)`
- Dado una notificación generada y no leída
- Cuando el `PersonalReporta` la marca como Leída
- Entonces queda marcada como Leída, con su Fecha de Lectura registrada.

**TC-43.04 — Sin catálogo activo** (Negativa) — Estimado: 0.07 días — `(CA-43.1.4)`
- Dado un Estatus de esta sección sin registro Activo del catálogo de RF-40
- Cuando ocurre la transición
- Entonces no se genera la notificación in-app, y la bitácora de RF-42 registra el intento como Fallida por ausencia de catálogo.

Subtotal RF-43: **0.26 días** (4 casos)

---

### RF-44 — Envío de correo electrónico al solicitante

**Precondición general:** Acceso a bandeja de pruebas o registro de `SendMailMessage`; plantillas `Email` de RF-41 dadas de alta.

**TC-44.01 — Envío exitoso** (Positiva) — Estimado: 0.09 días — `(CA-44.1.1)`
- Dado un ServicioCliente que transiciona a uno de los once Estatus, con plantilla `Email` Activa resuelta (RF-41) y `PersonalReporta` con correo electrónico registrado
- Cuando ocurre la transición
- Entonces se envía el correo con el Asunto y Mensaje de la plantilla, y queda registrado en la bitácora de RF-42 como Enviada.

**TC-44.02 — Sin correo del solicitante** (Negativa) — Estimado: 0.06 días — `(CA-44.1.2)`
- Dado un `PersonalReporta` sin correo electrónico registrado
- Cuando ocurre la transición
- Entonces el correo no se envía, y la bitácora de RF-42 registra el intento como Fallida por ausencia de correo del destinatario.

**TC-44.03 — Sin plantilla configurada** (Negativa) — Estimado: 0.06 días — `(CA-44.1.3)`
- Dado lo descrito en TC-41.02
- Cuando ocurre la transición
- Entonces el correo no se envía, y la bitácora de RF-42 registra el intento como Fallida por ausencia de plantilla.

Subtotal RF-44: **0.21 días** (3 casos)

---

### RF-45 — Envío de notificación push al solicitante

**Precondición general:** Mecanismo de push (`IReymaMessageQueuePublishing`) disponible o simulable; catálogo de RF-40 precargado.

**TC-45.01 — Envío exitoso** (Positiva) — Estimado: 0.09 días — `(CA-45.1.1)`
- Dado un ServicioCliente que transiciona a uno de los once Estatus, con catálogo Activo (RF-40) y `PersonalReporta` con `IdentityEmployee` válido
- Cuando ocurre la transición
- Entonces se publica la notificación push con el título y la descripción resueltos, y queda registrada en la bitácora de RF-42 como Enviada.

**TC-45.02 — Sin identidad válida del destinatario** (Negativa) — Estimado: 0.06 días — `(CA-45.1.2)`
- Dado un `PersonalReporta` sin `IdentityEmployee` válido
- Cuando ocurre la transición
- Entonces la push no se envía, y la bitácora de RF-42 registra el intento como Fallida por ausencia de identidad del destinatario.

**TC-45.03 — Sin ícono transmitido** (Positiva) — Estimado: 0.05 días — `(CA-45.1.3)`
- Dado el envío exitoso de una push
- Cuando se recibe en el dispositivo
- Entonces no incluye el Ícono del catálogo de RF-40, conforme a la Nota de alcance de esta sección.

Subtotal RF-45: **0.20 días** (3 casos)

---

### RF-46 — Disparo automático y transversal de los tres canales

**Precondición general:** Posibilidad de originar una transición de ServicioCliente a uno de los once Estatus desde distintos orígenes (registro directo, acción de Monitor CAU, sincronización desde Ticket/Solicitud de Servicio, Job automático).

**TC-46.01 — Disparo ante cualquier origen** (Positiva) — Estimado: 0.12 días — `(CA-46.1.1)`
- Dado un ServicioCliente que transiciona a uno de los once Estatus, sin importar si dicha transición la origina un registro directo, una acción de Monitor CAU, la sincronización desde un Ticket/Solicitud de Servicio, o un job automático
- Cuando ocurre la transición
- Entonces se disparan los tres canales de notificación conforme a RF-43, RF-44 y RF-45.

**TC-46.02 — Sin duplicidad** (Negativa) — Estimado: 0.06 días — `(CA-46.1.2)`
- Dado un ServicioCliente ya en uno de los once Estatus
- Cuando se ejecuta una operación que no cambia su Estatus
- Entonces no se generan notificaciones adicionales.

**TC-46.03 — Independencia entre canales** (Positiva) — Estimado: 0.08 días — `(CA-46.1.3)`
- Dado que uno de los tres canales falla (por ejemplo, por ausencia de plantilla o de catálogo)
- Cuando ocurre la transición
- Entonces los otros dos canales se envían con normalidad, conforme a TC-42.02.

Subtotal RF-46: **0.26 días** (3 casos)

---

### RF-47 — Catálogo de Servicios I&N como origen del Servicio elegido en el Servicio Cliente

**Precondición general:** Datos de prueba en `TipoServicioComputo` (uno Externo, uno Interno) y en `ServicioTI` (uno con `RequiereEquipo` = true, otro = false).

**TC-47.01 — Selección exclusiva desde Servicios I&N** (Positiva) — Estimado: 0.06 días — `(CA-47.1.1)`
- Dado que un usuario registra una petición en Monitor CAU (RF-08)
- Cuando consulta las opciones disponibles del campo "Servicio"
- Entonces solo ve registros del catálogo `ServiciosInnovacionNegocios` en Estatus Activo, cuya fuente (`TipoServicioComputo` Externo o `ServicioTI`) también está Activa.

**TC-47.02 — Determinación de tipo Innovación y Negocios vs. Equipo de Cómputo** (Positiva) — Estimado: 0.06 días — `(CA-47.1.2)`
- Dado un ServicioCliente cuyo `ServicioIN.Tipo` es Solicitud de Servicio
- Cuando el sistema determina si aplica el flujo de RF-26 (Innovación y Negocios) o el de RF-35 (Equipo de Cómputo)
- Entonces la distinción se basa en `ServicioIN.ServicioSolicitud.RequiereEquipo`, sin requerir un campo adicional en `ServiciosInnovacionNegocios`.

**TC-47.03 — Servicios Internos no seleccionables** (Negativa) — Estimado: 0.05 días — `(CA-47.1.3)`
- Dado un `TipoServicioComputo` marcado como Interno (`EsCapturableAsignacion`)
- Cuando se consultan las opciones de "Servicio" en Monitor CAU
- Entonces dicho servicio no aparece, al no replicarse en `ServiciosInnovacionNegocios`.

**TC-47.04 — Reflejo de ediciones del catálogo origen** (Positiva) — Estimado: 0.07 días — `(CA-47.1.4)`
- Dado un `TipoServicioComputo` Externo o un `ServicioTI` ya replicado en `ServiciosInnovacionNegocios`
- Cuando se edita su Nombre, Departamento, Responsable o Estatus
- Entonces el registro relacionado en `ServiciosInnovacionNegocios` se actualiza automáticamente, sin intervención manual adicional.

Subtotal RF-47: **0.24 días** (4 casos)

---

## 5. Casos de prueba de regresión (flujo completo)

Los casos de las secciones anteriores verifican, uno por uno, cada Criterio de Aceptación de forma aislada. Esta sección agrega casos de **regresión de extremo a extremo**: recorren el ciclo de vida completo de un Ticket, una Solicitud de Servicio o un Servicio Cliente real, encadenando varias transiciones sucesivas, para detectar defectos de integración entre RF que las pruebas puntuales no alcanzan a cubrir (por ejemplo, que una sincronización funcione en aislado pero se rompa al encadenarse con la siguiente transición).

**Formato de cada caso:** Precondición, una secuencia numerada de pasos (cada uno Dado/Cuando/Entonces de una transición), y un Resultado esperado integral al final del recorrido. El Estimado ya contempla la preparación específica de cada escenario (más alta que un caso puntual, al encadenar varias transiciones y verificaciones).

### 5.1 — Regresión de Ticket (ciclo completo)

**Precondición general:** Catálogo de Estados completo (RF-01/02/11/13/15/18), Servicios de Tickets con y sin "Requiere Validación" (RF-03), catálogo de Notificación de Estatus y plantillas de correo precargados (RF-40/41), acceso a bandeja de correo y a la bitácora/mecanismo de push.

**TC-REG-TK-01 — Ciclo completo de Ticket estándar, sin autorización digital** (Positiva) — Estimado: 0.40 días
1. Dado un Servicio Cliente nuevo con un Servicio de tipo Ticket que no requiere autorización digital
2. Cuando el analista de CAU ejecuta Iniciar Revisión, completa el wizard y genera el Ticket, y este se atiende y se cierra normalmente sin requerir validación
3. Entonces el Servicio Cliente recorre "Registrado" → "Investigación CAU" → "Proceso" → "Atendido" sin huecos en su bitácora, el historial de asignaciones del Ticket queda completo (CAU + Persona Asignada del wizard), y se reciben las tres notificaciones (in-app, correo, push) en cada Estatus notificable alcanzado.

**TC-REG-TK-02 — Ciclo completo de Ticket "Solicitud de Acceso" con autorización digital automática exitosa** (Positiva) — Estimado: 0.35 días
1. Dado un Servicio Cliente cuyo wizard genera un Ticket "Solicitud de Acceso"
2. Cuando el registro automático de autorización digital se completa exitosamente y el autorizador aprueba
3. Entonces el ciclo recorre "Registrado" → "Investigación CAU" → "En Autorización" → "Proceso" → "Atendido", con sincronización bidireccional de bitácoras en cada paso y sin intervención manual para solicitar la autorización.

**TC-REG-TK-03 — Ciclo completo con falla de autorización automática y solicitud manual** (Negativa/Positiva) — Estimado: 0.30 días
1. Dado un Ticket "Solicitud de Acceso" cuyo registro automático de autorización falla
2. Cuando el Ticket queda en "Requiere Autorización" y el analista solicita la autorización manualmente hasta su aprobación
3. Entonces el ciclo continúa "Requiere Autorización" → "En Autorización" → "Proceso" → "Atendido", sin perder la trazabilidad de que la autorización inicial falló.

**TC-REG-TK-04 — Ciclo completo con paso intermedio por "Ing. en Traslado"** (Positiva) — Estimado: 0.30 días
1. Dado un Ticket en "Proceso"
2. Cuando el ingeniero ejecuta "Ing. en Traslado", permanece así un tiempo, y regresa a "Proceso" para continuar hasta el cierre
3. Entonces el Servicio Cliente refleja ambas transiciones (ida y reverso) con su bitácora completa, el Ticket queda bloqueado para edición mientras dura el traslado, y el ciclo cierra normalmente en "Atendido".

**TC-REG-TK-05 — Ciclo completo con paso intermedio por "Espera información"** (Positiva) — Estimado: 0.30 días
1. Dado un Ticket en "Proceso"
2. Cuando se ejecuta "Espera información", permanece así, y se regresa a "Proceso" para continuar hasta el cierre
3. Entonces el Servicio Cliente refleja ambas transiciones con su bitácora completa, el Ticket queda bloqueado mientras dura la espera, y el ciclo cierra normalmente en "Atendido".

**TC-REG-TK-06 — Ciclo completo con cierre que requiere validación, resuelto por vencimiento del Job** (Positiva) — Estimado: 0.35 días
1. Dado un Ticket en "Proceso" que se cierra con un Tipo de Servicio Interno que "Requiere Validación"
2. Cuando el Ticket transiciona a "En Validación" y su plazo vence sin resolución manual, y el Job de RF-17 se ejecuta en horario laboral
3. Entonces el Ticket finaliza automáticamente en "Atendido", con el Servicio Cliente reflejando cada transición ("Proceso" → "En Validación" → "Atendido") y su bitácora íntegra.

**TC-REG-TK-07 — Ciclo completo con Autorización Financiera aprobada** (Positiva) — Estimado: 0.30 días
1. Dado un Ticket en "Proceso" con al menos una compra registrada en sus Diagnósticos
2. Cuando se solicita la Autorización Financiera, esta se aprueba, y el Ticket continúa hasta su cierre
3. Entonces el ciclo recorre "Proceso" → "Autorización Financiera" → "Proceso" → "Atendido", con el Servicio Cliente sincronizado en cada paso.

**TC-REG-TK-08 — Ciclo completo con Autorización Financiera rechazada (terminal)** (Negativa) — Estimado: 0.25 días
1. Dado un Ticket en "Proceso" con Autorización Financiera solicitada
2. Cuando dicha autorización se rechaza
3. Entonces el Ticket y el Servicio Cliente relacionado terminan en "Autorización Rechazada", sin ninguna acción disponible para reingresarlo a "Proceso".

**TC-REG-TK-09 — Ciclo completo con vencimiento de tolerancia de autorización digital (Job de rechazo automático)** (Positiva) — Estimado: 0.30 días
1. Dado un Ticket "Solicitud de Acceso" en "En Autorización" cuya tolerancia configurada se vence (ajustada en BD)
2. Cuando el Job de cancelación automática se ejecuta
3. Entonces el Ticket y el Servicio Cliente relacionado terminan en "Autorización Rechazada" (no en "Cancelado"), con su Autorización Genérica cancelada.

**TC-REG-TK-10 — Cancelación de la petición antes de generar el Ticket** (Negativa) — Estimado: 0.20 días
1. Dado un Servicio Cliente en "Registrado" o "Investigación CAU"
2. Cuando el analista de CAU lo cancela capturando el Motivo de Cancelación, antes de completar el wizard
3. Entonces el Servicio Cliente termina en "Cancelado" con su Motivo registrado, y **ningún** Ticket llega a generarse.

Subtotal Regresión Ticket: **3.05 días** (10 casos)

---

### 5.2 — Regresión de Solicitud de Servicio (Proyecto Interno)

**Precondición general:** Catálogo de Estados de RF-23 (Solicitar Análisis Técnico, Entregado) precargado; permiso especial de Autorizador de Proyectos y de Avance de Ejecución configurados; usuarios de Innovación de al menos dos departamentos distintos; al menos una Solicitud de Servicio existente en el flujo PMO obsoleto (Revisado/En Especificación) para el caso de convivencia.

**TC-REG-SS-PI-01 — Ciclo completo de Proyecto Interno hasta Entregado** (Positiva) — Estimado: 0.45 días
1. Dado el registro directo de una Solicitud de Servicio como Proyecto Interno (con generación automática de su Servicio Cliente)
2. Cuando se ejecutan en orden Solicitar Análisis Técnico, Iniciar Análisis Técnico, Solicitar Autorización, Autorizar Ejecución del Proyecto, Pasar a En Espera, Pasar a En Proceso y Completar Proyecto
3. Entonces la Solicitud recorre "Registrado" → "Solicitar Análisis Técnico" → "Análisis Técnico" → "Solicitud Autorización" → "Autorizado" → "En Espera" → "En Proceso" → "Entregado", con el Servicio Cliente generado reflejando cada Estatus y sin huecos en ninguna de las dos bitácoras.

**TC-REG-SS-PI-02 — Ciclo completo con Autorización Interna INN rechazada (terminal)** (Negativa) — Estimado: 0.25 días
1. Dado una Solicitud de Servicio de Proyecto Interno en "Solicitud Autorización"
2. Cuando el autorizador ejecuta Invalidar Ejecución del Proyecto
3. Entonces la Solicitud y su Servicio Cliente terminan en "Inviable", sin ninguna acción disponible para continuar el flujo.

**TC-REG-SS-PI-03 — Ciclo completo con Stop Estratégico intermedio** (Positiva) — Estimado: 0.30 días
1. Dado una Solicitud de Servicio de Proyecto Interno en "En Proceso"
2. Cuando se ejecuta Stop Estratégico, permanece así, y se revierte a "En Proceso" para continuar hasta Completar Proyecto
3. Entonces el Servicio Cliente refleja ambas transiciones, y el ciclo cierra correctamente en "Entregado".

**TC-REG-SS-PI-04 — Cancelación desde Registrado (terminal)** (Negativa) — Estimado: 0.15 días
1. Dado una Solicitud de Servicio de Proyecto Interno recién registrada
2. Cuando se cancela
3. Entonces la Solicitud y su Servicio Cliente terminan en "Cancelado".

**TC-REG-SS-PI-05 — Convivencia con el flujo PMO ya obsoleto** (Positiva) — Estimado: 0.30 días
1. Dado una Solicitud de Servicio ya existente en el flujo PMO obsoleto (por ejemplo, en "Revisado" o "En Especificación")
2. Cuando se continúa operando dicha Solicitud exclusivamente con las acciones originales del flujo PMO, hasta su cierre o cancelación
3. Entonces dicha Solicitud completa su ciclo sin que las acciones nuevas de RF-23 a RF-34 interfieran ni aparezcan disponibles para ella (verificación de la decisión de convivencia de `RF-Impacto-Migracion-Estatus.md`, punto I-01).

Subtotal Regresión SS Proyecto Interno: **1.45 días** (5 casos)

---

### 5.3 — Regresión de Solicitud de Servicio (Flujo B — Innovación y Negocios desde Servicio Cliente)

**Precondición general:** Servicio Cliente configurable con Servicio de tipo Innovación y Negocios (`ServicioIN.Tipo` = Solicitud de Servicio, `RequiereEquipo` = false).

**TC-REG-SS-FB-01 — Ciclo completo desde Servicio Cliente hasta Entregado** (Positiva) — Estimado: 0.50 días
1. Dado un Servicio Cliente cuyo Servicio elegido es de tipo Innovación y Negocios
2. Cuando dicho Servicio Cliente recorre "Registrado" e "Investigación CAU", genera automáticamente su Solicitud de Servicio, esta se autoriza digitalmente en automático, y se ejecutan en orden Solicitar/Iniciar Análisis Técnico, Solicitar Autorización, Autorizar Ejecución, Pasar a En Espera, Pasar a En Proceso y Completar Proyecto
3. Entonces tanto la Solicitud como el Servicio Cliente terminan sincronizados en "Entregado", con ambas bitácoras íntegras a lo largo de todo el recorrido.

**TC-REG-SS-FB-02 — Cancelación heredada desde Investigación CAU** (Negativa) — Estimado: 0.20 días
1. Dado el Servicio Cliente y la Solicitud de Servicio de Innovación y Negocios generados automáticamente, con el Servicio Cliente en "Investigación CAU"
2. Cuando el Servicio Cliente se cancela
3. Entonces la Solicitud de Servicio relacionada también termina en "Cancelado".

**TC-REG-SS-FB-03 — Autorización digital rechazada (terminal)** (Negativa) — Estimado: 0.20 días
1. Dado la Solicitud de Servicio de Innovación y Negocios en "En Autorización"
2. Cuando el autorizador digital la rechaza
3. Entonces la Solicitud y el Servicio Cliente relacionado terminan sincronizados en "Autorización Rechazada".

Subtotal Regresión SS Flujo B: **0.90 días** (3 casos)

---

### 5.4 — Regresión de Solicitud de Servicio (Equipo de Cómputo)

**Precondición general:** Servicio Cliente configurable con Servicio que `RequiereEquipo`; capacidad de registrar dos o más equipos en la misma Solicitud.

**TC-REG-SS-EC-01 — Ciclo completo con un solo equipo, hasta Entregado** (Positiva) — Estimado: 0.50 días
1. Dado un Servicio Cliente que genera, vía wizard, una Solicitud de Servicio de Equipo de Cómputo con un único registro de detalle
2. Cuando el detalle recorre su ciclo propio completo (autorización digital, Revisado, Pendiente Surtir, Proceso Compra, Soporte, Esperando Usuario, Entregado)
3. Entonces el macro-Estatus del maestro avanza en paralelo y de forma coherente ("Registrado" → "Investigación CAU" → "Requiere Autorización" → "En Autorización" → "Análisis Técnico" → "En Proceso" → "Entregado"), sin que el ciclo propio del detalle ni su bitácora (`BitacoraComputo`) se vean alterados por el macro-Estatus del maestro.

**TC-REG-SS-EC-02 — Ciclo completo con múltiples equipos y criterios de agregación reales** (Positiva) — Estimado: 0.45 días
1. Dado una Solicitud de Servicio de Equipo de Cómputo con tres registros de detalle
2. Cuando el primero alcanza "Requiere Autorización" antes que los demás, luego uno de los tres se cancela, y los dos restantes se autorizan y se entregan en momentos distintos
3. Entonces el maestro transiciona a "Requiere Autorización" en cuanto el primero lo alcanza (criterio "al menos uno"), y cierra en "Entregado" únicamente cuando ambos equipos activos quedan entregados, sin que el equipo cancelado bloquee el cierre (criterio "todos" sobre los activos).

**TC-REG-SS-EC-03 — Autorización Rechazada por rechazo total** (Negativa) — Estimado: 0.25 días
1. Dado una Solicitud de Servicio de Equipo de Cómputo en "En Autorización" con dos registros de detalle incluidos en la misma autorización
2. Cuando ambos son rechazados
3. Entonces el maestro y el Servicio Cliente relacionado terminan sincronizados en "Autorización Rechazada".

Subtotal Regresión SS Equipo de Cómputo: **1.20 días** (3 casos)

---

### 5.5 — Regresión de Servicio Cliente (transversal a los tres orígenes)

**Precondición general:** Al menos un ciclo completo ya ejecutado de cada uno de los tres orígenes (Ticket, Solicitud de Servicio de Innovación y Negocios, Solicitud de Servicio de Equipo de Cómputo), reutilizables de las secciones 5.1 a 5.4.

**TC-REG-SC-01 — Consistencia del Monitor CAU (4 tarjetas) a lo largo de un ciclo real** (Positiva) — Estimado: 0.30 días
1. Dado un mismo Servicio Cliente observado en Monitor CAU durante todo su recorrido por "Registrado", "Requiere Autorización", "En Autorización" e "Investigación CAU"
2. Cuando se consulta cada una de las 4 tarjetas en cada momento del recorrido
3. Entonces el Servicio Cliente aparece únicamente en la tarjeta correspondiente a su Estatus vigente en cada momento, y desaparece de las demás, sin duplicarse ni quedar huérfano en ninguna.

**TC-REG-SC-02 — Bitácora e integridad de Fecha Inicio/Fecha Fin en un ciclo completo** (Positiva) — Estimado: 0.35 días
1. Dado un ciclo de vida completo de Servicio Cliente para cada uno de los tres orígenes
2. Cuando se consulta su bitácora de estatus al finalizar
3. Entonces existe un registro por cada transición ocurrida, sin omisiones, cada uno con Fecha Inicio y Fecha Fin consistentes entre sí (el Fin de un registro coincide con el Inicio del siguiente), y el último registro del ciclo cerrado también tiene Fecha Fin.

**TC-REG-SC-03 — Notificaciones completas en un ciclo real** (Positiva) — Estimado: 0.35 días
1. Dado un ciclo de vida completo de Servicio Cliente que atraviesa varios de los once Estatus notificables
2. Cuando se revisa la bitácora de envío (`ServicioCliente Notificación`) al finalizar
3. Entonces existen los tres registros (in-app, correo, push) por cada Estatus notificable realmente alcanzado, sin transiciones omitidas, y las notificaciones in-app quedan disponibles para marcarse como leídas por el solicitante.

**TC-REG-SC-04 — Cancelación desde ambos puntos de entrada permitidos** (Negativa) — Estimado: 0.25 días
1. Dado dos Servicios Cliente distintos, uno en "Registrado" y otro en "Investigación CAU"
2. Cuando ambos se cancelan capturando su Motivo de Cancelación
3. Entonces ambos terminan en "Cancelado" con su Motivo y notificación de cancelación registrados, y en ningún caso llegó a generarse un Ticket o una Solicitud de Servicio.

Subtotal Regresión Servicio Cliente: **1.25 días** (4 casos)

---

**Subtotal general de regresión (secciones 5.1 a 5.5): 7.85 días (25 casos)**

---

## 6. Resumen de estimado

| RF | Título | # Casos | Estimado (días) |
|----|--------|--------:|-----------------:|
| RF-01 | Administración de Grupos de Estados | 12 | 0.50 * |
| RF-02 | Administración de Estados | 17 | 0.50 * |
| RF-03 | Marca de validación en Servicios de Tickets | 4 | 0.50 * |
| RF-04 | Fecha Inicio/Fecha Fin en bitácoras y asignaciones | 9 | 0.50 |
| RF-05 | Transición a "Investigación CAU" desde Monitor CAU | 5 | 0.50 |
| RF-06 | Bitácora de estatus de ServicioCliente | 3 | 0.20 |
| RF-07 | Rediseño de tarjetas del Monitor CAU | 9 | 1.00 |
| RF-08 | Adecuación del wizard de registro | 6 | 0.50 |
| RF-09 | Autorización digital automática | 8 | 0.50 |
| RF-10 | Asignación del Ticket (wizard + CAU) | 9 | 0.50 |
| RF-11 | Alta de "Ing. en Traslado" | 2 | 0.05 |
| RF-12 | Transición Ticket "Ing. en Traslado" (Ambos: Bsuite + InnovApp) | 9 | 1.00 ** |
| RF-13 | Alta de "Espera información" | 2 | 0.05 |
| RF-14 | Transición Ticket "Espera información" (Ambos: Bsuite + InnovApp) | 9 | 1.00 ** |
| RF-15 | Alta de "En Validación" | 2 | 0.05 |
| RF-16 | Transición Ticket a "En Validación" al cerrar (Ambos: Bsuite + InnovApp) | 5 | 0.50 ** |
| RF-17 | Job de finalización por validación vencida | 9 | 1.30 |
| RF-18 | Alta de "Autorización Financiera" | 2 | 0.05 |
| RF-19 | Autorización Financiera desde el Ticket | 10 | 0.50 |
| RF-20 | Job de rechazo — Autorización Financiera vencida | 5 | 0.65 |
| RF-21 | Job de rechazo — Solicitud de Servicio vencida | 9 | 0.96 |
| RF-22 | Cancelación de la petición del cliente desde Monitor CAU | 9 | 0.44 |
| RF-23 | Alta de "Solicitar Análisis Técnico" y "Entregado" | 4 | 0.12 |
| RF-24 | Registro directo como Proyecto Interno (genera Servicio Cliente) | 3 | 0.23 |
| RF-25 | Sincronización transversal Solicitud (Proyecto Interno) – Servicio Cliente | 3 | 0.31 |
| RF-26 | Generación automática de la Solicitud desde Servicio Cliente | 3 | 0.24 |
| RF-27 | Autorización digital automática de la Solicitud (Flujo B) | 4 | 0.29 |
| RF-28 | Acción "Solicitar Análisis Técnico" | 5 | 0.26 |
| RF-29 | Acción "Iniciar Análisis Técnico" | 5 | 0.30 |
| RF-30 | Acción "Solicitar Autorización" desde Análisis Técnico | 4 | 0.24 |
| RF-31 | Autorización Interna INN sobre la Solicitud | 4 | 0.23 |
| RF-32 | Acción "Pasar a En Espera" | 4 | 0.20 |
| RF-33 | Acción "Pasar a En Proceso" | 4 | 0.20 |
| RF-34 | Cierre, Stop Estratégico y cancelación reflejados en Servicio Cliente | 4 | 0.25 |
| RF-35 | Sincronización SS Equipo de Cómputo con Servicio Cliente | 3 | 0.22 |
| RF-36 | Sincronización SS Equipo de Cómputo con autorización digital del detalle | 5 | 0.62 *** |
| RF-37 | Acción "Iniciar Análisis Técnico" (Equipo de Cómputo) | 4 | 0.24 |
| RF-38 | Transición automática a "En Proceso" (Equipo de Cómputo) | 3 | 0.24 |
| RF-39 | Transición a "Entregado" al completar todos los equipos | 4 | 0.52 *** |
| RF-40 | Catálogo de Notificación de Estatus | 4 | 0.20 |
| RF-41 | Alta de plantillas de correo para los once Estatus | 2 | 0.17 |
| RF-42 | Bitácora de envío (ServicioCliente Notificación) | 3 | 0.25 |
| RF-43 | Notificación dentro del sistema al solicitante | 4 | 0.26 |
| RF-44 | Envío de correo electrónico al solicitante | 3 | 0.21 |
| RF-45 | Envío de notificación push al solicitante | 3 | 0.20 |
| RF-46 | Disparo automático y transversal de los tres canales | 3 | 0.26 |
| RF-47 | Catálogo Servicios I&N como origen del "Servicio" | 4 | 0.24 |
| | **Subtotal ejecución de casos por RF (247 casos, 3 de ellos ejecutados en 2 plataformas)** | **247** | **~18.25** |
| | **Subtotal de regresión de flujo completo (sección 5)** | **25** | **7.85** |
| | **Total de casos ejecutados** | **272** | **~26.10** |

\* RF-01, RF-02 y RF-03 se fijan en 0.5 día (4 horas) cada uno por acuerdo, en lugar de la suma estricta de sus casos individuales; el tiempo por caso dentro de cada uno se redistribuyó proporcionalmente para cuadrar ese total (ver detalle en la sección 4).

\*\* RF-12, RF-14 y RF-16 tienen Sistema = "Ambos" en el índice de `RF-Monitor-Estatus-Tickets.md` (aplican tanto a Bsuite como a InnovApp); su estimado duplica el tiempo por caso para cubrir la ejecución en ambas plataformas (ver detalle y nota de plataforma en la sección 4). Ninguno de los RF-22 a RF-47 tiene Sistema = "Ambos" (todos son Bsuite), por lo que no llevan esta nota.

\*\*\* RF-36 y RF-39 exigen preparar, para cada caso, una Solicitud de Servicio de Equipo de Cómputo con dos o más registros de detalle `SolicitudServicioEquipoComputo`, para poder ejercer los criterios de agregación "al menos uno" (avance) y "todos" (rechazo total/cierre); su estimado por caso es mayor por el tiempo de preparación de esos registros múltiples (ver detalle en la sección 4).

**Partidas adicionales (no incluidas arriba, un solo colaborador):**

| Concepto | Estimado (días) |
|---|---:|
| Preparación de datos y ambiente de pruebas (sección 2) | 1.6 |
| Documentación de evidencias, bitácora de defectos y reporte final | 1.9 |
| Contingencia por reintentos/defectos encontrados (~15%) | 4.44 |
| **Total estimado** | **~34.1 días hábiles** |

> El estimado asume ejecución secuencial por un único colaborador, sin bloqueos externos (ambiente disponible, datos de prueba listos, acceso a BD para manipular fechas, acceso a InnovApp además de Bsuite, y acceso a bandeja de correo/mecanismo de push para RF-40 a RF-46). Las pruebas de regresión de flujo completo (sección 5) reemplazan y absorben lo que antes eran partidas estimadas a bulto para la regresión del Monitor CAU y del flujo PMO obsoleto: ahora son 25 casos explícitos y trazables, con su propio estimado. Los RF-17, RF-20 y RF-21 concentran el mayor riesgo de desviación del estimado, ya que dependen de preparar y verificar estados intermedios en base de datos; si no se cuenta con acceso a BD o con la posibilidad de disparar los Jobs bajo demanda, su estimado podría multiplicarse varias veces al depender de tiempo real transcurrido. RF-12, RF-14 y RF-16 requieren, adicionalmente, contar con acceso funcional a InnovApp para poder ejecutar ahí la mitad de sus casos. RF-36, RF-38, RF-39 y los casos de regresión de la sección 5.4 concentran un riesgo similar por depender de Solicitudes de Servicio de Equipo de Cómputo con múltiples registros de detalle ya preparados, y RF-40 a RF-46 (además de los casos de regresión 5.1 a 5.3) dependen de contar con un mecanismo verificable (real o simulado) de correo y de push.

---

## 7. Fuera de alcance de este plan de pruebas

Con base en la sección "No incluye" de `RF-Monitor-Estatus-Tickets.md`:
- Resolución Válido/No Válido del servicio y su Estatus resultante (RF-16), documentada en un RF independiente.
- Mecanismo de cancelación/rechazo para Solicitudes de Servicio en "Rechazado"/"Inviable" (excluidas del Job de RF-21).
- Alta de datos del Estado "Investigación CAU" (cubierta en RF-US-Estados.md, RF-01).
- Pruebas de rendimiento, seguridad granular por rol y validación de diseño visual/UX.
- Administración (alta, edición, cancelación, reactivación) del catálogo de Motivos de Cancelación consumido por RF-22.
- Envío de notificaciones (correo u otro medio) derivadas específicamente del Motivo de Cancelación capturado en RF-22, distinto de la notificación genérica de la transición a "Cancelado" ya cubierta por RF-40 a RF-46.
- Remoción técnica del código y las vistas del flujo PMO ya existente (Solicitud de Revisión → Revisado → En Especificación → Solicitud de Autorización), declarado obsoleto por RF-23 a RF-34.
- Creación formal, a nivel de configuración de seguridad, del permiso especial de "Avance de Ejecución" (RF-32/RF-33) y del permiso especial de "Autorizador de Proyectos" ya existente (RF-31).
- Implementación técnica de la persistencia (columnas, migraciones de base de datos, o el mecanismo de alta del nuevo Estatus de RF-23).
- Diseño visual/maquetas gráficas de las vistas involucradas en RF-22 a RF-47.
- Transmisión de un ícono en la notificación push al dispositivo (RF-40 a RF-46): queda como mejora futura del paquete `Reyma.Xaf.PushNotifications`.
- Notificación (RF-40 a RF-46) a cualquier destinatario distinto del Personal que reporta la petición (`PersonalReporta`): no se prueba notificación a analistas CAU, autorizadores ni responsables de departamento.
- Diseño visual de la bandeja/lista de notificaciones dentro del sistema (RF-43): se prueba únicamente el registro persistido y su marcado de lectura.
- Mecanismo de reintento automático ante fallas de envío de notificaciones (RF-40 a RF-46); la falla queda registrada en bitácora (RF-42), pero su reintento no se documenta ni se prueba.
- Decisiones de migración/recálculo de datos ya existentes derivadas de estos cambios de flujo (por ejemplo, Solicitudes de Gestión de Proyectos que ya estaban en el flujo PMO obsoleto), documentadas por separado en `RF-Impacto-Migracion-Estatus.md`.
