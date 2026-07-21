# Pruebas Funcionales — Folio Único de Atención + Reestructura de Descripciones en Autorizaciones

| Campo               | Valor                                                            |
|---------------------|-------------------------------------------------------------------|
| Versión             | 1.0                                                                |
| Fecha               | 2026-07-08                                                         |
| Estado              | Definición                                                         |
| Documento base      | [Folio Único de Atención + Reestructura de Descripciones en Autorizaciones.md](./Folio%20Único%20de%20Atención%20+%20Reestructura%20de%20Descripciones%20en%20Autorizaciones.md) (v1.0) |
| Autor               | QA                                                                  |
| Rol de referencia   | Analista de Pruebas Funcionales (caja negra, basado en CA/RN)      |

---

## 1. Objetivo

Definir los casos de prueba funcionales necesarios para validar RF-01 (Folio Único de Atención + Reestructura de Descripciones en Autorizaciones), a partir de las Reglas de Negocio (RN) y Criterios de Aceptación (CA) descritos en el documento base, y estimar el esfuerzo de ejecución para un único colaborador de QA.

## 2. Alcance de las pruebas

**Incluye:**
- Validación funcional de la visibilidad del Folio Único de Atención en el listado de Tickets, el listado de Solicitudes de Servicio, el Monitor CAU y la pantalla de Atención de Tickets en InnovApp (US-1.1).
- Validación de que el Folio Único de Atención mostrado en cada pantalla corresponde exactamente al mismo valor que el usuario ya visualiza en "Mis Tickets", y que se mantiene sin cambios tras la clasificación de la petición como Ticket o Solicitud de Servicio (US-1.1).
- Validación de que el folio propio del Ticket y de la Solicitud de Servicio se sigue mostrando junto con el Folio Único de Atención, sin ser eliminado ni reemplazado (US-1.1).
- Validación funcional de la sustitución del folio interno por el Folio Único de Atención en el encabezado de las Autorizaciones Digitales (InnovApp) y en el campo "Folio" de la Autorización Genérica (Business Suite), y de la eliminación del folio embebido en las descripciones de InnovApp (US-1.2).
- Validación de que el folio interno de la autorización se conserva a nivel de dato (no se muestra, pero no se elimina) y de que la sustitución solo aplica a los tipos de autorización listados en el documento base (US-1.2).
- Validación de la incorporación del Folio Único de Atención en los reportes/formatos de Solicitud de Servicio, Diagnóstico y Solicitud de Acceso, sin eliminar el folio propio que ya muestran.
- Con base en la decisión de alcance acordada con el solicitante, la cobertura de los 9 tipos de autorización listados en el documento base se realiza mediante **muestra representativa**: prueba completa (encabezado + descripción en InnovApp y campo "Folio" en Business Suite, sobre el mismo documento) sobre 2 tipos representativos, y una verificación puntual (solo folio mostrado) sobre cada uno de los tipos restantes.
- Regresión puntual para confirmar que este RF no altera la generación de folios ya vigente (numeradores de la petición, Ticket, Solicitud de Servicio y Autorización Genérica).
- Preparación del ambiente y de los datos de prueba necesarios para ejecutar los casos (usuarios, peticiones, Tickets/SS, autorizaciones de los tipos requeridos, reportes), detallada y estimada en la Sección 4.

**No incluye:**
- Pruebas de diseño visual/UX (paleta de colores, tipografía, distribución exacta) de las pantallas donde se muestra el Folio Único de Atención.
- El flujo completo de estados de la petición, el Ticket y la Solicitud de Servicio; solo se usan como mecanismo ya existente para llegar a los estatus/pantallas necesarios para validar este RF.
- Pruebas de carga, rendimiento o seguridad (penetration testing).
- Prueba exhaustiva 1:1 de los 9 tipos de autorización (ver nota de alcance por muestra representativa arriba); si se requiere cobertura completa de los 9 tipos, deberá reestimarse (ver Sección 9, Riesgos).
- Un segundo ciclo de retest de defectos ni regresión formal sobre otras pantallas; el estimado cubre únicamente el diseño ya realizado en este documento y **una primera pasada de ejecución**. Si se detectan defectos, el retest correspondiente deberá estimarse por separado una vez conocido el volumen y la severidad de los hallazgos.
- El despliegue en sí de los cambios de código de RF-01 en el ambiente de QA/Staging (responsabilidad de desarrollo/infraestructura); se asume completado antes de iniciar la preparación de datos (ver Supuesto 1).

## 3. Supuestos y prerrequisitos

1. El ambiente de pruebas (QA/Staging) tiene desplegados los cambios de RF-01 en InnovApp y Business Suite.
2. Existe al menos **1 usuario que reporta**, con al menos una petición propia visible en "Mis Tickets", para comparar el Folio Único de Atención contra el mostrado en las demás pantallas.
3. Existen peticiones de prueba ya clasificadas como Ticket y como Solicitud de Servicio (variantes Proyecto y Equipo de Cómputo), disponibles en el Monitor CAU, en el listado de Tickets y en el listado de Solicitudes de Servicio de Business Suite.
4. Existe al menos **1 usuario con rol de autorizador**, con acceso a autorizaciones pendientes o históricas de al menos 2 de los 9 tipos listados en el documento base (elegidos como representativos, visibles tanto en InnovApp como en Business Suite), y de al menos un tipo de autorización **no** incluido en la lista (para el caso negativo CA-1.2.5).
5. Existen ejemplares generados (o generables durante la ejecución) de los reportes/formatos de Solicitud de Servicio, Diagnóstico y Solicitud de Acceso.
6. Se cuenta con acceso de solo lectura al dato del folio interno de al menos una Autorización Genérica (por ejemplo, vía una pantalla de detalle/consulta o exportación existente), para validar que dicho folio se conserva aunque ya no se muestre en pantalla (CA-1.2.4), sin requerir acceso a base de datos.
7. Se define con el equipo, antes de iniciar la ejecución, cuáles 2 tipos de autorización de la lista de 9 serán los "representativos" con prueba completa, y cuáles se validarán solo con verificación puntual del encabezado. Se recomienda **no** elegir "Autorización de compra" como representativo hasta confirmar con el equipo de desarrollo si actualmente genera Autorización Genérica (ver Riesgos, Sección 9).

Si alguno de estos supuestos no se cumple al iniciar la ejecución, el tiempo estimado en la Sección 9 deberá ajustarse.

## 4. Preparación de ambiente y datos de prueba

A diferencia de otros documentos de pruebas del proyecto, aquí se incorpora explícitamente el tiempo de preparación de datos, ya que varios de los casos (US-1.2 en particular) requieren contar con autorizaciones de varios tipos específicos, no solo con datos genéricos. Se asume que el despliegue del código de RF-01 en el ambiente ya fue realizado por desarrollo/infraestructura (Supuesto 1); lo que se estima aquí es la preparación de usuarios y datos funcionales dentro de ese ambiente.

| Actividad | Detalle | Estimado |
|---|---|---|
| Confirmar despliegue de RF-01 en el ambiente | Verificar con desarrollo que los cambios estén desplegados tanto en InnovApp como en Business Suite antes de iniciar | 0.02 día |
| Preparar usuarios de prueba | Confirmar o crear el usuario que reporta, el usuario autorizador y, si aplica, un usuario/rol adicional para el tipo de autorización fuera de lista (CA-1.2.5) | 0.03 día |
| Preparar peticiones, Tickets y Solicitudes de Servicio | Registrar y dar seguimiento a al menos una petición hasta quedar clasificada como Ticket, y a otra(s) hasta quedar clasificada(s) como Solicitud de Servicio (variantes Proyecto y Equipo de Cómputo), visibles en Monitor CAU, listados de Business Suite e InnovApp | 0.08 día |
| Preparar autorizaciones de los tipos representativos | Generar o localizar una autorización pendiente/histórica de cada uno de los 2 tipos representativos definidos (Supuesto 7) | 0.05 día |
| Preparar autorizaciones para verificación puntual y caso negativo | Generar o localizar una autorización de cada uno de los tipos restantes alcanzados por el RF (hasta 7 tipos) y de al menos un tipo **no** alcanzado (caso negativo CA-1.2.5) | 0.12 día |
| Preparar reportes/formatos de prueba | Generar o localizar un ejemplar de los reportes/formatos de Solicitud de Servicio, Diagnóstico y Solicitud de Acceso | 0.04 día |
| **Subtotal preparación de ambiente y datos** |  | **≈ 0.34 día** |

Nota: si al confirmar con desarrollo "Autorización de compra" no aplica actualmente para este RF (ver Riesgos, Sección 9), ese tipo se excluye de la preparación de datos y el tiempo de esta sección se reduce proporcionalmente (~0.01-0.02 día menos).

## 5. Estrategia

- Pruebas funcionales de caja negra, un caso de prueba por cada Criterio de Aceptación del documento base, más casos adicionales para Reglas de Negocio no cubiertas explícitamente por un CA (p. ej. RN-1.1, RN-1.4, Regla transversal), más una verificación puntual (no exhaustiva) de los tipos de autorización no elegidos como representativos.
- Ejecución manual, un solo colaborador, con evidencia (capturas de pantalla) por caso.
- Prioridad **Alta** para los casos que validan la visibilidad del Folio Único de Atención en las pantallas principales y la sustitución del folio en autorizaciones; **Media** para reportes, consistencia y verificaciones puntuales; **Baja** para casos de solo confirmación de no-regresión.

*Nota: los estimados se expresan en días considerando una jornada laboral de 8 horas (480 minutos = 1 día).*

## 6. Casos de prueba — US-1.1 Visibilidad del Folio Único de Atención

| ID | Caso de prueba | Pasos resumidos | Resultado esperado | CA / RN | Prioridad | Estimado |
|----|-----------------|------------------|---------------------|---------|-----------|----------|
| TC-01.01 | Visibilidad en listado de Tickets | Consultar el listado principal de Tickets en Business Suite sobre un Ticket derivado de una petición conocida | Se muestran tanto el folio propio del Ticket como el Folio Único de Atención de la petición que lo originó | CA-1.1.1 / RN-1.2 | Alta | 0.03 día |
| TC-01.02 | Visibilidad en listado de Solicitudes de Servicio (Proyecto y Equipo de Cómputo) | Consultar el listado principal de Solicitudes de Servicio sobre una SS variante Proyecto y una variante Equipo de Cómputo | En ambas variantes se muestran el folio propio de la Solicitud y el Folio Único de Atención de la petición que la originó | CA-1.1.2 / RN-1.2 | Alta | 0.04 día |
| TC-01.03 | Visibilidad en Monitor CAU | Consultar el listado del Monitor CAU (`CAUListComponent.razor`) con peticiones registradas | La columna "Folio" muestra el Folio Único de Atención de cada petición | CA-1.1.3 | Alta | 0.02 día |
| TC-01.04 | Visibilidad en InnovApp — Atención de Tickets | Consultar el detalle de un Ticket o Solicitud de Servicio desde "Atención de Tickets" en InnovApp | El Folio Único de Atención se muestra de forma visible | CA-1.1.4 | Alta | 0.02 día |
| TC-01.05 | Consistencia del folio contra "Mis Tickets" | Sobre una misma petición, comparar el valor mostrado en "Mis Tickets" (usuario que reporta) contra el mostrado en Monitor CAU, listado de Tickets/SS e InnovApp | El valor del Folio Único de Atención es idéntico en las 4 pantallas; no aparece un folio distinto para el mismo propósito | RN-1.3 | Alta | 0.04 día |
| TC-01.06 | Persistencia del folio al clasificar como Ticket | Tomar una petición recién registrada (folio visible en "Mis Tickets") y darle seguimiento hasta quedar clasificada como Ticket | El Folio Único de Atención no cambia entre el registro de la petición y su clasificación como Ticket | RN-1.1 / RN-1.4 | Alta | 0.03 día |
| TC-01.07 | Persistencia del folio al clasificar como Solicitud de Servicio | Tomar una petición recién registrada y darle seguimiento hasta quedar clasificada como Solicitud de Servicio | El Folio Único de Atención no cambia entre el registro de la petición y su clasificación como Solicitud de Servicio | RN-1.1 / RN-1.4 | Alta | 0.03 día |
| TC-01.08 | Visibilidad en reporte de Solicitud de Servicio | Generar/consultar el reporte de una Solicitud de Servicio | El reporte muestra el Folio Único de Atención de la petición relacionada, adicional al folio propio de la Solicitud | CA-1.1.5 | Media | 0.03 día |
| TC-01.09 | Visibilidad en reporte/formato de Diagnóstico | Generar/consultar el formato de Diagnóstico asociado a una Solicitud de Servicio (Equipo de Cómputo) | El formato muestra el Folio Único de Atención, adicional al folio propio | CA-1.1.5 | Media | 0.03 día |
| TC-01.10 | Visibilidad en reporte/formato de Solicitud de Acceso | Generar/consultar el formato de Solicitud de Acceso | El formato muestra el Folio Único de Atención, adicional al folio propio | CA-1.1.5 | Media | 0.03 día |
| TC-01.11 | No regresión en la generación de folios propios | Registrar una nueva petición y darle seguimiento hasta Ticket/SS; revisar que el folio propio (serie + número) del Ticket, la Solicitud y, si aplica, la Autorización Genérica se siga generando igual que antes del RF | El formato y la secuencia de los folios propios no cambian; el RF solo afecta qué se muestra en pantalla | Regla transversal | Media | 0.03 día |

**Subtotal US-1.1:** 11 casos — **0.33 día**

## 7. Casos de prueba — US-1.2 Sustitución de folio en Autorizaciones

> Nota técnica: los 9 tipos de autorización listados en el documento base se resuelven, a nivel de backend, sobre el mismo mecanismo de Autorización Genérica; por eso cada tipo representativo elegido se prueba tanto en InnovApp (encabezado + descripción) como en Business Suite (campo "Folio") sobre el **mismo documento/folio**, en lugar de elegir un tipo distinto por sistema.

| ID | Caso de prueba | Pasos resumidos | Resultado esperado | CA / RN | Prioridad | Estimado |
|----|-----------------|------------------|---------------------|---------|-----------|----------|
| TC-02.01 | Folio único en encabezado (InnovApp) — tipo representativo 1 | Abrir en InnovApp el detalle de una Autorización Digital del tipo representativo 1 (a definir, ver Supuesto 7) | El Folio Único de Atención se muestra una sola vez, en la parte superior de la pantalla | CA-1.2.1 / RN-1.6 | Alta | 0.03 día |
| TC-02.02 | Eliminación del folio embebido en la descripción — tipo representativo 1 | Sobre el mismo detalle de TC-02.01, revisar el texto completo de la descripción | El folio ya no aparece repetido dentro del texto de la descripción | CA-1.2.2 / RN-1.7 | Alta | 0.03 día |
| TC-02.03 | Folio único en el campo "Folio" (Business Suite) — mismo documento del tipo representativo 1 | Consultar en Business Suite la Autorización Genérica correspondiente al mismo documento de TC-02.01/02.02 | El campo "Folio" muestra el mismo Folio Único de Atención visto en InnovApp, no el folio interno | CA-1.2.3 / RN-1.8 | Alta | 0.02 día |
| TC-02.04 | Folio único en encabezado (InnovApp) — tipo representativo 2 | Repetir TC-02.01 sobre un segundo tipo de autorización representativo (distinto proceso de negocio al tipo 1) | El Folio Único de Atención se muestra una sola vez, en la parte superior de la pantalla | CA-1.2.1 / RN-1.6 | Alta | 0.03 día |
| TC-02.05 | Eliminación del folio embebido en la descripción — tipo representativo 2 | Sobre el mismo detalle de TC-02.04, revisar el texto completo de la descripción | El folio ya no aparece repetido dentro del texto de la descripción | CA-1.2.2 / RN-1.7 | Alta | 0.03 día |
| TC-02.06 | Folio único en el campo "Folio" (Business Suite) — mismo documento del tipo representativo 2 | Consultar en Business Suite la Autorización Genérica correspondiente al mismo documento de TC-02.04/02.05 | El campo "Folio" muestra el mismo Folio Único de Atención visto en InnovApp, no el folio interno | CA-1.2.3 / RN-1.8 | Alta | 0.02 día |
| TC-02.07 | Persistencia del folio interno a nivel de dato | Sobre una de las Autorizaciones Genéricas ya revisadas, consultar el folio interno por la vía definida en el Supuesto 6 (pantalla/consulta existente) | El folio interno sigue existiendo como dato, sin eliminarse de la base de datos ni de integraciones, aunque ya no se muestre al usuario | CA-1.2.4 | Alta | 0.03 día |
| TC-02.08 | Verificación puntual — tipos restantes alcanzados por el RF | Para cada uno de los tipos de autorización alcanzados que no fueron elegidos como representativos (hasta 7 tipos, según Supuesto 7 y el riesgo sobre "Autorización de compra"), abrir un detalle en InnovApp o Business Suite y confirmar únicamente que el folio mostrado es el Folio Único de Atención | En todos los tipos revisados, el folio mostrado es el Folio Único de Atención, sin verificar el detalle completo de la descripción | RN-1.9 | Media | 0.14 día (0.02 día × hasta 7 tipos) |
| TC-02.09 | Alcance por tipo de autorización — caso negativo | Consultar el detalle de una autorización de un tipo **no** incluido en la lista de "Tipos de autorización alcanzados" | El comportamiento de folio se mantiene sin cambios respecto al actual (sigue mostrando su folio interno, fuera de alcance del RF) | CA-1.2.5 | Alta | 0.03 día |
| TC-02.10 | Consistencia del Folio Único mostrado en la autorización contra el documento origen | Comparar el Folio Único de Atención mostrado en la autorización (InnovApp y Business Suite) contra el mostrado en el Ticket/SS/petición que la originó (listados de US-1.1) | El valor es idéntico en las 3 pantallas | RN-1.4 (complemento) | Media | 0.03 día |

**Subtotal US-1.2:** 10 casos — **0.39 día**

## 8. Estimación de esfuerzo (1 colaborador de QA)

| Actividad | Estimado |
|---|---|
| Revisión del documento de requerimientos y de este documento de pruebas | 0.05 día |
| Definición conjunta con el equipo de los tipos de autorización representativos (Supuesto 7) | 0.02 día |
| Preparación de ambiente y datos de prueba (Sección 4) | 0.34 día |
| Ejecución de casos US-1.1 (11 casos) | 0.33 día |
| Ejecución de casos US-1.2 (10 casos, incluye verificación puntual de hasta 7 tipos) | 0.39 día |
| Registro de resultados y evidencias (capturas por caso, bitácora de ejecución) | 0.15 día |
| Reporte de defectos encontrados (si los hubiera) | 0.07 día |
| **Total estimado — primera pasada de ejecución (21 casos)** | **≈ 1.35 días laborales** |

Este estimado **no incluye**:
- El despliegue en sí del código de RF-01 en el ambiente de QA/Staging (responsabilidad de desarrollo/infraestructura, ver Supuesto 1); solo se estima la preparación de datos funcionales sobre un ambiente ya desplegado.
- Cobertura completa (prueba de encabezado + descripción) de los 9 tipos de autorización; se usa muestra representativa (ver Sección 2 y Riesgos). Si el negocio requiere cobertura completa de los 9 tipos, sumar aproximadamente 0.02-0.03 día por cada tipo adicional que se quiera probar a fondo (en lugar de solo verificación puntual), más el dato correspondiente en la Sección 4.
- Retest de defectos ni regresión formal; deberá estimarse aparte según el número y severidad de los defectos encontrados en la primera pasada.

## 9. Riesgos / notas

- **Estimado de preparación de ambiente basado en supuestos (Sección 4):** el tiempo de 0.34 día asume que basta con datos generados/gestionados directamente en pantalla (sin flujos previos largos ni intervención de otras áreas). Si generar una autorización de un tipo específico requiere pasar por varios estatus previos del Ticket/SS, o depender de otro rol/área para autorizarla o para que llegue a la pantalla necesaria, el tiempo real de preparación puede ser mayor al estimado.
- **"Autorización de compra" pendiente de confirmar:** al revisar el código fuente actual, no se encontró evidencia de que este tipo esté generando actualmente una Autorización Genérica de forma activa (a diferencia de los otros 8 tipos, donde sí se identificó la relación). Antes de ejecutar cualquier caso sobre este tipo (representativo o de verificación puntual), se recomienda confirmar con el equipo de desarrollo si el tipo "Autorización de compra" efectivamente aplica hoy para este RF; si no aplica o está en un estado distinto a los demás tipos, el caso correspondiente deberá replantearse y podría no ser parte de esta primera pasada.
- **Cobertura por muestra representativa (TC-02.08):** al no probarse a fondo los 9 tipos de autorización, existe el riesgo de que un tipo no representativo tenga un comportamiento distinto (por ejemplo, una descripción con el folio embebido en un formato distinto al de los tipos representativos) y no se detecte en esta primera pasada. Si aparece un defecto en la verificación puntual de un tipo, se recomienda escalar ese tipo a prueba completa, con el tiempo adicional correspondiente (no contemplado en el estimado).
- Si no se cuenta con un usuario con rol de autorizador con acceso a los tipos de autorización necesarios (incluyendo al menos uno fuera de la lista, para TC-02.09), estos casos deberán reprogramarse o requerirán coordinación adicional no contemplada en el estimado.
- La validación de persistencia del folio interno (TC-02.07) depende de que exista una vía de consulta ya disponible en Business Suite (Supuesto 6); si no existe y se requiere acceso a base de datos o apoyo de un desarrollador, sumar tiempo de coordinación adicional.
- Los casos están diseñados 1:1 contra los CA/RN del documento base; cualquier cambio en la versión del documento base (actualmente v1.0) debe reflejarse actualizando esta tabla.
