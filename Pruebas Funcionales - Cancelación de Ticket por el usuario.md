# Pruebas Funcionales — Cancelación de Ticket por el Usuario que Reporta

| Campo               | Valor                                                            |
|---------------------|-------------------------------------------------------------------|
| Versión             | 1.0                                                                |
| Fecha               | 2026-07-08                                                         |
| Estado              | Definición                                                         |
| Documento base      | [Cancelación de Ticket por el usuario.md](./Cancelación%20de%20Ticket%20por%20el%20usuario.md) (v1.1) |
| Autor               | QA                                                                  |
| Rol de referencia   | Analista de Pruebas Funcionales (caja negra, basado en CA/RN)      |

---

## 1. Objetivo

Definir los casos de prueba funcionales necesarios para validar RF-01 (Administración del Catálogo de Motivos de Cancelación) y RF-02 (Cancelación de Ticket por el usuario que reporta), a partir de las Reglas de Negocio (RN) y Criterios de Aceptación (CA) descritos en el documento base, y estimar el esfuerzo de ejecución para un único colaborador de QA.

## 2. Alcance de las pruebas

**Incluye:**
- Validación funcional de las operaciones del catálogo de Motivos de Cancelación (alta, consulta, edición, inactivación, reactivación).
- Validación funcional de la acción "Cancelar Ticket" en la pantalla "Mis Tickets" (visibilidad, restricción por propiedad, captura de motivo/texto adicional, confirmación, actualización de Trayectoria).
- Verificación de bitácora de auditoría del catálogo (RN-1.9) y de bitácora del servicio de la petición (RN-2.6), mediante las pantallas correspondientes en Business Suite.
- Casos negativos y de borde derivados directamente de las Reglas de Negocio (duplicados, campos obligatorios, motivo inactivo, usuario distinto al que reporta, transición de estatus).

**No incluye:**
- Pruebas de diseño visual/UX (paleta de colores, tipografía) del panel de Trayectoria.
- Pruebas de carga, rendimiento o seguridad (penetration testing).
- Un segundo ciclo de retest de defectos ni regresión formal sobre otras pantallas; el estimado cubre únicamente el diseño ya realizado en este documento y **una primera pasada de ejecución**. Si se detectan defectos, el retest correspondiente deberá estimarse por separado una vez conocido el volumen y la severidad de los hallazgos.
- Preparación de ambiente y datos de prueba: se asume que ya están disponibles (ver Supuestos).

## 3. Supuestos y prerrequisitos

1. El ambiente de pruebas (QA/Staging) tiene desplegados los cambios de RF-01 y RF-02 en InnovApp y Business Suite.
2. Existen al menos **2 usuarios de prueba distintos** ("Usuario A" y "Usuario B"), cada uno con capacidad de reportar peticiones.
3. Existe al menos **1 usuario con rol de analista CAU** para validar la transición a "Investigación CAU" y la cancelación posterior por CAU (RN-2.8).
4. El "Usuario A" cuenta con al menos una petición propia en estatus **Registrado** disponible para cada caso que la requiera (algunos casos son destructivos —cancelan el ticket— por lo que se necesitará más de una petición en Registrado a lo largo de la ejecución).
5. El catálogo de Motivos de Cancelación permite, desde el inicio de la prueba, dar de alta registros libremente (no hay motivos "protegidos" que impidan probar duplicados).
6. Existe una pantalla en Business Suite donde se puede consultar la bitácora de auditoría del catálogo y la bitácora del servicio de la petición (confirmado con el usuario; no se requiere acceso a base de datos).
7. El mecanismo de notificaciones ya existente está operativo en el ambiente de pruebas, para validar el envío de la notificación de cancelación (CA-2.1.7).

Si alguno de estos supuestos no se cumple al iniciar la ejecución, el tiempo estimado en la Sección 6 deberá ajustarse.

## 4. Estrategia

- Pruebas funcionales de caja negra, un caso de prueba por cada Criterio de Aceptación del documento base, más casos adicionales para Reglas de Negocio no cubiertas explícitamente por un CA (p. ej. RN-1.8, RN-2.5, RN-2.7, RN-2.8).
- Ejecución manual, un solo colaborador, con evidencia (capturas de pantalla) por caso.
- Prioridad **Alta** para los casos que bloquean el flujo principal (alta de motivo, cancelación exitosa, restricción por propiedad); **Media** para validaciones de reglas complementarias y catálogo.

*Nota: los estimados se expresan en días considerando una jornada laboral de 8 horas (480 minutos = 1 día).*

## 5. Casos de prueba — RF-01 Administración del Catálogo de Motivos de Cancelación

| ID | Caso de prueba | Pasos resumidos | Resultado esperado | CA / RN | Prioridad | Estimado |
|----|-----------------|------------------|---------------------|---------|-----------|----------|
| TC-01.01 | Registrar motivo válido | Capturar clave, nombre, "Requiere texto adicional" y guardar | Se crea el motivo, Estado = Activo, disponible en el selector de cancelación | CA-1.1.1 | Alta | 0.03 día |
| TC-01.02 | Rechazo por nombre duplicado | Registrar un motivo con el mismo nombre que uno existente | El sistema impide el registro e informa que ya existe | CA-1.1.2 | Alta | 0.02 día |
| TC-01.03 | Rechazo por clave duplicada | Registrar un motivo con la misma clave que uno existente (nombre distinto) | El sistema impide el registro e informa que ya existe | CA-1.1.2 / RN-1.2 | Alta | 0.02 día |
| TC-01.04 | Nombre del motivo obligatorio | Intentar guardar sin capturar nombre | El sistema no permite guardar y solicita el campo | RN-1.3 | Media | 0.02 día |
| TC-01.05 | "Requiere texto adicional" obligatorio | Intentar guardar sin definir Sí/No | El sistema no permite guardar y solicita el campo | RN-1.4 | Media | 0.02 día |
| TC-01.06 | Edición de motivo existente | Modificar nombre o "Requiere texto adicional" de un motivo y guardar | Se actualiza el registro conservando su identificador (clave) | CA-1.1.3 | Alta | 0.03 día |
| TC-01.07 | Inactivación de motivo | Sobre un motivo Activo, ejecutar "Cancelar" | Estado del Registro cambia a Inactivo; no se elimina información | CA-1.1.4 | Alta | 0.02 día |
| TC-01.08 | Reactivación de motivo | Sobre un motivo Inactivo (sin duplicado activo), ejecutar "Reactivar" | Estado del Registro cambia a Activo | CA-1.1.5 | Alta | 0.02 día |
| TC-01.09 | Reactivación bloqueada por duplicado | Reactivar un motivo Inactivo cuyo nombre coincide con uno ya Activo | El sistema impide la reactivación | CA-1.1.5 (borde) | Media | 0.03 día |
| TC-01.10 | Consulta del catálogo | Abrir el listado del catálogo | Se visualizan clave, nombre, "Requiere texto adicional" y Estado del Registro | CA-1.1.6 | Media | 0.02 día |
| TC-01.11 | Motivo inactivo no disponible en selector | Con un motivo Inactivo, abrir el selector de motivos en "Cancelar Ticket" | El motivo inactivo no aparece en la lista | CA-1.1.7 | Alta | 0.02 día |
| TC-01.12 | No existe eliminación física | Buscar opción de "Eliminar" sobre un motivo | No existe dicha opción; solo "Cancelar"/"Reactivar" | RN-1.8 | Media | 0.01 día |
| TC-01.13 | Registro en bitácora de auditoría | Registrar, editar e inactivar un motivo; consultar bitácora de auditoría | Cada cambio queda registrado (usuario, fecha, acción) | RN-1.9 | Media | 0.03 día |
| TC-01.14 | Historial no afectado por inactivación | Cancelar un ticket usando un motivo; luego inactivar ese motivo y revisar el ticket ya cancelado | El motivo sigue visible en el historial/Trayectoria de la cancelación previa | RN-1.7 | Media | 0.03 día |

**Subtotal RF-01:** 14 casos — **0.33 día**

## 6. Casos de prueba — RF-02 Cancelación de Ticket por el Usuario que Reporta

| ID | Caso de prueba | Pasos resumidos | Resultado esperado | CA / RN | Prioridad | Estimado |
|----|-----------------|------------------|---------------------|---------|-----------|----------|
| TC-02.01 | Visibilidad del botón en estatus Registrado | Usuario A consulta "Mis Tickets" sobre una petición propia en Registrado | Botón "Cancelar Ticket" visible en la Trayectoria | CA-2.1.1 | Alta | 0.02 día |
| TC-02.02 | Ocultamiento del botón fuera de Registrado | Consultar una petición propia que ya no está en Registrado | El botón "Cancelar Ticket" no se muestra | CA-2.1.2 | Alta | 0.02 día |
| TC-02.03 | Restricción por propiedad | Usuario B intenta cancelar una petición reportada por Usuario A (UI y, si aplica, acceso directo/llamada al servicio) | El sistema impide la cancelación sin importar el estatus | CA-2.1.3 | Alta | 0.04 día |
| TC-02.04 | Motivo obligatorio | Confirmar la cancelación sin seleccionar motivo | El sistema no permite continuar y solicita seleccionar un motivo | CA-2.1.4 | Alta | 0.02 día |
| TC-02.05 | Texto adicional obligatorio para "Otro" | Seleccionar el motivo "Otro" (Requiere texto adicional = Sí) y confirmar sin texto | El sistema no permite continuar y solicita el texto | CA-2.1.5 | Alta | 0.02 día |
| TC-02.06 | Texto adicional opcional para otros motivos | Seleccionar un motivo con "Requiere texto adicional" = No y confirmar sin texto | El sistema permite continuar sin exigir texto | CA-2.1.6 | Media | 0.02 día |
| TC-02.07 | Cancelación exitosa, bitácora y notificación | Usuario A selecciona motivo válido (y texto si aplica) y confirma | Estatus pasa a Cancelado; bitácora del servicio registra usuario/fecha/motivo/texto; se envía notificación | CA-2.1.7 | Alta | 0.04 día |
| TC-02.08 | Confirmación previa (no cancela sin confirmar) | Abrir el diálogo, capturar motivo y cerrar/cancelar el diálogo sin confirmar | La petición permanece en Registrado, sin cambios | CA-2.1.8 | Alta | 0.02 día |
| TC-02.09 | Motivo inactivo no disponible en el diálogo | Con un motivo marcado Inactivo, abrir el selector en el diálogo de cancelación | El motivo inactivo no aparece disponible | CA-2.1.9 | Media | 0.02 día |
| TC-02.10 | Visualización en Trayectoria tras cancelar | Tras una cancelación exitosa, consultar la Trayectoria de esa petición | Se muestra estatus Cancelado junto con motivo y texto adicional (si aplica) | CA-2.1.10 | Alta | 0.02 día |
| TC-02.11 | Botón no disponible tras avanzar a Investigación CAU | Avanzar una petición a "Investigación CAU" y consultar "Mis Tickets" como el usuario que reportó | El botón "Cancelar Ticket" ya no se muestra | RN-2.8 | Alta | 0.03 día |
| TC-02.12 | Cancelación por CAU tras Investigación CAU (regresión puntual) | Con la petición en Investigación CAU, el analista CAU ejecuta su cancelación con motivo en texto libre | La cancelación por CAU sigue funcionando como hoy (motivo en texto libre) | RN-2.8 | Media | 0.03 día |
| TC-02.13 | No se solicita adjunto | Durante el flujo de cancelación, verificar que no se exige archivo adjunto | El diálogo no presenta ni exige campo de adjunto | RN-2.5 | Baja | 0.01 día |
| TC-02.14 | Estatus terminal Cancelado | Sobre una petición ya Cancelada, verificar que no existan acciones para reanudar el flujo normal | La petición no transiciona; no hay acciones de flujo disponibles | RN-2.7 | Media | 0.02 día |

**Subtotal RF-02:** 14 casos — **0.32 día**

## 7. Estimación de esfuerzo (1 colaborador de QA)

| Actividad | Estimado |
|---|---|
| Revisión del documento de requerimientos y de este documento de pruebas | 0.06 día |
| Ejecución de casos RF-01 (14 casos) | 0.33 día |
| Ejecución de casos RF-02 (14 casos) | 0.32 día |
| Registro de resultados y evidencias (capturas por caso, bitácora de ejecución) | 0.13 día |
| Reporte de defectos encontrados (si los hubiera) | 0.06 día |
| **Total estimado — primera pasada de ejecución** | **≈ 0.91 día laboral** |

Este estimado **no incluye**:
- Preparación de ambiente/datos de prueba (se asume disponible, ver Sección 3).
- Retest de defectos ni regresión formal; deberá estimarse aparte según el número y severidad de los defectos encontrados en la primera pasada.

## 8. Riesgos / notas

- Si el rol de analista CAU no está disponible para el mismo colaborador de QA, TC-02.11 y TC-02.12 pueden requerir coordinación con otra persona, lo que añadiría tiempo de espera no contemplado en el estimado.
- TC-02.03 (restricción por propiedad vía acceso directo/llamada al servicio) puede requerir apoyo de un desarrollador si no existe una forma sencilla desde UI de forzar el intento (por ejemplo, manipular URL/ID de la petición); si se requiere apoyo técnico, sumar ~0.03-0.04 día adicionales.
- Los casos están diseñados 1:1 contra los CA/RN del documento base; cualquier cambio en la versión del documento base (actualmente v1.1) debe reflejarse actualizando esta tabla.
