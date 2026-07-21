# Resumen Ejecutivo Global de Actividades y Tiempos

    ## InnovApp — Aplicativo Móvil Multiplataforma .NET MAUI
    ## Modelo de Recurso Único (Solo Developer) — Ruta Crítica 100% Secuencial

    | Campo              | Valor                                              |
    |--------------------|----------------------------------------------------|
    | Total de esfuerzo  | 82 días laborables                                 |
    | Duración estimada  | 15 semanas                                         |
    | Capacidad semanal  | 5.5 días (Lun–Vie: 1.0 d/día + Sáb: 0.5 d)       |

    ---

    ## 1. Tabla de Resumen de Esfuerzo por Fase

    | Fase | Descripción de la Fase                                          | Días de Esfuerzo | Semanas Equivalentes |
    |------|-----------------------------------------------------------------|-----------------|----------------------|
    | 0    | Fundación y Arquitectura Base                                   | 8               | 1.5                  |
    | 1    | Folio Único de Atención en InnovApp                            | 3               | 0.5                  |
    | 2    | Rediseño Timeline de Trayectoria "Mis Tickets"                 | 19              | 3.5                  |
    | 3    | Cancelación de Ticket por el Usuario que Reporta               | 7               | 1.3                  |
    | 4    | Centro de Notificaciones y Notificaciones Push                 | 18              | 3.3                  |
    | 5    | Encuesta de Satisfacción al Cierre de Ticket                   | 9               | 1.6                  |
    | 6    | QA Mobile, Validación Funcional y Corrección de Defectos       | 15              | 2.7                  |
    | 7    | Preparación de Release y Distribución en Tiendas               | 3               | 0.5                  |
    | —    | **TOTAL**                                                       | **82**          | **≈ 15.0**           |

    ---

    ## 2. Desglose Lineal de Actividades por Fase

    ### Fase 0 — Fundación y Arquitectura Base
    **Subtotal: 8 días**

    | ID Tarea | Nombre Corto de la Actividad                                 | Duración (Días) |
    |----------|--------------------------------------------------------------|-----------------|
    | T0.1     | Scaffold de solución .NET MAUI y estructura de proyectos     | 1               |
    | T0.2     | Shell Navigation y servicio de navegación (INavigationService) | 1             |
    | T0.3     | HttpClientFactory con handlers nativos iOS/Android y Polly   | 2               |
    | T0.4     | SecureStorage y gestión de tokens de autenticación           | 1               |
    | T0.5     | Sistema de estilos globales y recursos compartidos           | 1               |
    | T0.6     | Servicio de conectividad y manejo de estado offline          | 1               |
    | T0.7     | BaseViewModel, manejador global de errores y logging         | 1               |
    |          | **Subtotal Fase 0**                                          | **8**           |

    ---

    ### Fase 1 — Folio Único de Atención en InnovApp
    **Subtotal: 3 días**

    | ID Tarea | Nombre Corto de la Actividad                                       | Duración (Días) |
    |----------|--------------------------------------------------------------------|-----------------|
    | T1.1     | Extensión de DTOs para campo FolioUnicoAtencion                    | 1               |
    | T1.2     | Visibilidad del Folio Único en pantalla "Atención de Tickets"      | 1               |
    | T1.3     | Sustitución de folio en Autorizaciones Digitales (9 tipos)         | 1               |
    |          | **Subtotal Fase 1**                                                | **3**           |

    ---

    ### Fase 2 — Rediseño Timeline de Trayectoria "Mis Tickets"
    **Subtotal: 19 días**

    | ID Tarea | Nombre Corto de la Actividad                                           | Duración (Días) |
    |----------|------------------------------------------------------------------------|-----------------|
    | T2.1     | Modelos de dominio y servicio de API del timeline                      | 1               |
    | T2.2     | TrajectoryViewModel — estado central y ciclo de vida                   | 2               |
    | T2.3     | Componente nodo de evento (insignias, íconos, colores, motivos)        | 3               |
    | T2.4     | Bloque de Autorizaciones Digitales (colapsible + contador regresivo)   | 3               |
    | T2.5     | Bloque de Notificación resaltado en el nodo                            | 1               |
    | T2.6     | Bloque de Documentos/Evidencias (lista de archivos + descarga nativa)  | 2               |
    | T2.7     | Panel "Información del Ticket" (hoja inferior sticky)                  | 2               |
    | T2.8     | Bloque de Validación de Usuario (nodo "En Validación")                 | 2               |
    | T2.9     | Integración end-to-end del timeline y optimización de rendimiento      | 3               |
    |          | **Subtotal Fase 2**                                                    | **19**          |

    ---

    ### Fase 3 — Cancelación de Ticket por el Usuario que Reporta
    **Subtotal: 7 días**

    | ID Tarea | Nombre Corto de la Actividad                                           | Duración (Días) |
    |----------|------------------------------------------------------------------------|-----------------|
    | T3.1     | CancellationReasonService e integración con API del catálogo           | 1               |
    | T3.2     | Lógica de visibilidad del botón "Cancelar Ticket" en el timeline       | 1               |
    | T3.3     | Diálogo de confirmación de cancelación (View + ViewModel)              | 2               |
    | T3.4     | Selector de motivos de cancelación (picker con catálogo activo)        | 1               |
    | T3.5     | Submit de cancelación y actualización del timeline                     | 1               |
    | T3.6     | Recepción de notificación push post-cancelación                        | 1               |
    |          | **Subtotal Fase 3**                                                    | **7**           |

    ---

    ### Fase 4 — Centro de Notificaciones y Notificaciones Push
    **Subtotal: 18 días**

    | ID Tarea | Nombre Corto de la Actividad                                              | Duración (Días) |
    |----------|---------------------------------------------------------------------------|-----------------|
    | T4.1     | Infraestructura push notifications (FCM Android + APNs iOS)               | 2               |
    | T4.2     | Manejo de notificaciones en foreground, background y cold start           | 2               |
    | T4.3     | Notification DTOs y NotificationService API                               | 1               |
    | T4.4     | NotificationsViewModel (badge, lista, comandos de acciones)               | 2               |
    | T4.5     | Ícono de campana y badge superpuesto en barra del Shell                   | 1               |
    | T4.6     | Vista de lista de notificaciones (secciones No Leídas / Leídas)           | 2               |
    | T4.7     | Componente de ítem de notificación (campos, ícono, indicador de lectura)  | 1               |
    | T4.8     | Gestión Leído / No Leído (automática al navegar y manual)                 | 1               |
    | T4.9     | Acciones masivas ("Marcar leídas" y "Limpiar todas")                      | 1               |
    | T4.10    | Vista de estado vacío del Centro de Notificaciones                        | 1               |
    | T4.11    | Navegación desde notificación hacia Trayectoria con scroll a nodo         | 2               |
    | T4.12    | Sincronización cross-platform del estado de lectura y eliminación         | 2               |
    |          | **Subtotal Fase 4**                                                       | **18**          |

    ---

    ### Fase 5 — Encuesta de Satisfacción al Cierre de Ticket
    **Subtotal: 9 días**

    | ID Tarea | Nombre Corto de la Actividad                                              | Duración (Días) |
    |----------|---------------------------------------------------------------------------|-----------------|
    | T5.1     | Survey DTOs y SatisfactionSurveyService API                               | 1               |
    | T5.2     | SurveyViewModel — máquina de estados (NoSurvey / Pending / Submitted)    | 1               |
    | T5.3     | Integración del bloque de encuesta en el DataTemplateSelector del timeline | 1              |
    | T5.4     | Componente de pregunta tipo Escala / Estrellas                            | 2               |
    | T5.5     | Componente de pregunta tipo Sí / No                                       | 1               |
    | T5.6     | Componente de pregunta tipo Texto Libre                                   | 1               |
    | T5.7     | Validación de obligatorias y submit de respuestas                         | 1               |
    | T5.8     | Estado de encuesta ya respondida y persistencia                           | 1               |
    |          | **Subtotal Fase 5**                                                       | **9**           |

    ---

    ### Fase 6 — QA Mobile, Validación Funcional y Corrección de Defectos
    **Subtotal: 15 días**

    | ID Tarea | Nombre Corto de la Actividad                                              | Duración (Días) |
    |----------|---------------------------------------------------------------------------|-----------------|
    | T6.1     | Preparación del ambiente de pruebas mobile (build, usuarios, datos)       | 1               |
    | T6.2     | Ejecución de casos de prueba — Timeline de Trayectoria (iOS + Android)    | 4               |
    | T6.3     | Ejecución de casos de prueba — Notificaciones y Centro de Notificaciones  | 3               |
    | T6.4     | Ejecución de casos de prueba — Cancelación de Ticket (iOS + Android)      | 2               |
    | T6.5     | Ejecución de casos de prueba — Encuesta de Satisfacción (iOS + Android)   | 2               |
    | T6.6     | Ejecución de casos de prueba — Folio Único en InnovApp (iOS + Android)    | 1               |
    | T6.7     | Triage de defectos, corrección y retest                                   | 2               |
    |          | **Subtotal Fase 6**                                                       | **15**          |

    ---

    ### Fase 7 — Preparación de Release y Distribución en Tiendas
    **Subtotal: 3 días**

    | ID Tarea | Nombre Corto de la Actividad                                              | Duración (Días) |
    |----------|---------------------------------------------------------------------------|-----------------|
    | T7.1     | Configuración de build Release, Linker/Trimming y code signing            | 1               |
    | T7.2     | Distribución a TestFlight y Firebase App Distribution / Play Internal Track | 1             |
    | T7.3     | Checklist de metadatos y envío a App Store Connect y Google Play Console  | 1               |
    |          | **Subtotal Fase 7**                                                       | **3**           |

    ---

    ## 3. Verificación del Total

    | Fase | Días |
    |------|------|
    | 0    | 8    |
    | 1    | 3    |
    | 2    | 19   |
    | 3    | 7    |
    | 4    | 18   |
    | 5    | 9    |
    | 6    | 15   |
    | 7    | 3    |
    | **TOTAL** | **82 días — 15 semanas — Recurso único** |
