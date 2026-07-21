────── # Plan de Trabajo — Desarrollo de Aplicativo Móvil Multiplataforma InnovApp ## (.NET MAUI — Recurso Único — Solo Developer)

    | Campo             | Valor                                              |
    |-------------------|----------------------------------------------------|
    | Versión           | 1.0                                                |
    | Fecha de emisión  | 2026-07-08                                         |
    | Estado            | Propuesta formal                                   |
    | Módulo            | Innovación & Negocios — Cómputo / Gestión de Proyectos |
    | Autor             | Lead Enterprise Mobile Architect / Sr. TPM         |
    | Plataforma        | .NET MAUI — iOS / Android                          |
    | Modelo de recurso | Un solo desarrollador (ruta crítica 100% secuencial)|

    ---

    ## 1. Resumen Ejecutivo

    ### 1.1 Contexto del Proyecto

    InnovApp es el aplicativo móvil multiplataforma de la organización que permite al usuario que reporta una petición de servicio dar seguimiento en tiempo real al ciclo de vida de sus Tickets y

Solicitudes de Servicio. El presente plan de trabajo cubre exclusivamente el desarrollo del aplicativo móvil bajo la plataforma **.NET MAUI**, a partir del análisis de doce documentos base de
requerimientos funcionales y pruebas funcionales que definen el alcance de esta fase de entrega.

    Los seis módulos funcionales que constituyen el alcance móvil de esta fase son:

    | ID Módulo | Nombre del Módulo                                          | Prioridad RF Base |
    |-----------|------------------------------------------------------------|-------------------|
    | MOD-01    | Folio Único de Atención en InnovApp                       | Alta              |
    | MOD-02    | Rediseño UX/UI de "Mis Tickets" — Línea de Tiempo de Trayectoria | Alta    |
    | MOD-03    | Cancelación de Ticket por el Usuario que Reporta          | Alta              |
    | MOD-04    | Notificaciones por Cambio de Estado + Centro de Notificaciones | Alta        |
    | MOD-05    | Encuesta de Satisfacción al Cierre de Ticket              | Media             |
    | MOD-06    | Nuevos Nodos de Estatus en el Timeline (Ing. en Traslado, Espera Información, En Validación, Autorización Financiera) | Alta |

    ### 1.2 Principios de Planificación Adoptados

    - **Recurso único y ruta crítica 100% secuencial**: No existe ninguna forma de paralelización de tareas entre diferentes personas. El cronograma es estrictamente lineal y acumulativo.
    - **Jornada nominal vs. tiempo de enfoque efectivo**: Una jornada de 8 horas equivale a 4-5 horas de Deep Work en desarrollo lógico complejo. El tiempo restante absorbe tiempos de compilación de .NET

MAUI (que pueden superar los 5 minutos en builds limpias multiplataforma), depuración en hilos secundarios, despliegue en emuladores y dispositivos físicos, documentación interna y cambio de contexto. - **Redondeo defensivo obligatorio**: Toda subtarea fraccionaria se eleva al día completo inmediato superior. Este margen cubre las pruebas unitarias que el desarrollador debe escribir de forma autónoma,
la documentación técnica interna, la refactorización menor inevitable y la resolución de efectos secundarios no previstos en integraciones. - **Semana laboral de 6 días hábiles**: Lunes a Viernes = 1.0 día de capacidad diario; Sábado = 0.5 días de capacidad. Capacidad semanal efectiva = **5.5 días de esfuerzo real**.

    ### 1.3 Exclusiones Formales del Alcance

    Los siguientes elementos quedan **estrictamente fuera del alcance** de este plan de trabajo:

    - Desarrollo de componentes Web (Blazor) en Business Suite.
    - Diseño, desarrollo o modificación de APIs de backend e infraestructura de servidor.
    - Creación o configuración de pipelines de CI/CD (ya operativos y disponibles para TestFlight, Firebase App Distribution y Google Play).
    - Integración de la plataforma de telemetría y analítica PostHog (infraestructura en etapa inicial; no prioritaria en esta fase).
    - Administración de catálogos (Motivos de Cancelación, Preguntas, Encuestas, Grupos de Estados, Estados) — son funcionalidades exclusivas de Business Suite.
    - Pantallas del Monitor CAU — son exclusivas de Business Suite.
    - Reportes y formatos de Solicitud de Servicio, Diagnóstico y Solicitud de Acceso — son documentos generados por Business Suite.

    ---

    ## 2. Stack Tecnológico y Arquitectura de Referencia

    ### 2.1 Stack Base

    | Capa                        | Tecnología / Paquete                                        | Versión objetivo |
    |-----------------------------|-------------------------------------------------------------|------------------|
    | Framework de aplicación     | .NET MAUI                                                   | .NET 9           |
    | Lenguaje                    | C# 13                                                       |                  |
    | UI Markup                   | XAML con C# Markup para controles dinámicos                 |                  |
    | Patrón de presentación      | MVVM                                                        |                  |
    | Toolkit MVVM                | CommunityToolkit.Mvvm                                       | 8.x              |
    | Inyección de dependencias   | Microsoft.Extensions.DependencyInjection (nativo MAUI)      |                  |
    | Serialización JSON          | System.Text.Json                                            |                  |
    | Cliente HTTP                | HttpClientFactory + NSUrlSessionHandler (iOS) + AndroidMessageHandler (Android) | |
    | Resiliencia de red          | Microsoft.Extensions.Http.Polly (retry, circuit breaker)    |                  |
    | Conectividad                | Microsoft.Maui.Networking (IConnectivity)                   |                  |
    | Almacenamiento seguro       | Microsoft.Maui.Storage (SecureStorage)                      |                  |
    | Notificaciones Push         | Plugin.Firebase.CloudMessaging (FCM, Android) + Apple APNs (iOS entitlements) | |
    | Navegación                  | Shell Navigation con query parameters                       |                  |

    ### 2.2 Arquitectura de Referencia (Capas)

InnovApp.Mobile (.NET MAUI)
├── Presentation Layer
│ ├── Views/ (XAML Pages, ContentViews, DataTemplates)
│ ├── ViewModels/ (ObservableObject : CommunityToolkit.Mvvm)
│ └── Converters/ (IValueConverter, IMultiValueConverter)
├── Application Layer
│ ├── Services/ (Interfaces IXxxService + implementaciones)
│ ├── Models/ (DTOs de dominio tipados)
│ └── Commands/ (AsyncRelayCommand, RelayCommand)
├── Infrastructure Layer
│ ├── Http/ (HttpClientFactory config, DelegatingHandlers)
│ ├── Push/ (IPushNotificationService, plataforma-específico)
│ └── Storage/ (ITokenService → SecureStorage)
└── Platform/
├── iOS/ (AppDelegate, handlers platform-specific)
└── Android/ (MainActivity, handlers platform-specific)

    ### 2.3 Patrones Clave Adoptados

    - **BaseViewModel**: Clase base `ObservableObject` con propiedades reactivas `IsBusy`, `ErrorMessage`, `CancellationTokenSource`; manejador global de excepciones de hilos secundarios registrado en el

startup. - **AsyncRelayCommand**: Todos los comandos que invocan operaciones de red utilizan `AsyncRelayCommand` de CommunityToolkit.Mvvm para garantizar el manejo correcto de concurrencia y cancelación. - **DelegatingHandler de autenticación**: Handler encadenado en HttpClientFactory que inyecta el Bearer token automáticamente y gestiona el refresh transparente ante respuestas 401. - **DataTemplateSelector en CollectionView**: El timeline de Trayectoria utiliza un `DataTemplateSelector` para renderizar distintos tipos de bloque (nodo de evento, bloque de autorizadores, bloque de
encuesta, etc.) dentro de una única `CollectionView` virtualizada. - **IDispatcherTimer**: Contadores regresivos (plazo de autorización, plazo de validación) implementados con `IDispatcherTimer` para actualizaciones thread-safe en el UI thread, con disposición
explícita al abandonar la pantalla.

    ---

    ## 3. Desglose Detallado de Tareas Secuenciales (WBS / EDT)

    ### FASE 0 — Fundación y Arquitectura Base
    **Objetivo de fase**: Establecer la infraestructura técnica completa sobre la cual se construirán todos los módulos funcionales. Ningún módulo posterior puede iniciarse sin que esta fase esté completa y

verificada en ambas plataformas.

    ---

    **T0.1 — Scaffold de Solución .NET MAUI y Estructura de Proyectos**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Creación de la solución con proyectos `InnovApp.Core` (lógica compartida) e `InnovApp.Mobile` (.NET MAUI multitarget `net9.0-ios;net9.0-android`). Instalación y verificación

de .NET workloads (`maui`, `maui-ios`, `maui-android`). Configuración de `Directory.Build.props` y `Directory.Packages.props` para gestión centralizada de versiones NuGet. Primera compilación limpia en
ambos targets para detectar conflictos de workload tempranos. Este paso tiene fricción real: los workloads de .NET MAUI requieren alineación exacta de versión entre el SDK instalado, los paquetes NuGet y
los targets de plataforma; una desalineación genera errores crípticos que pueden consumir medio día de diagnóstico. - **Entregable verificable**: Solución que compila sin errores ni advertencias críticas en modo Debug para iOS Simulator (x86_64/arm64) y Android Emulator (x86_64); estructura de proyectos commiteada
con `.gitignore` correctamente configurado para artefactos de build MAUI.

    ---

    **T0.2 — Shell Navigation y Servicio de Navegación**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Definición de la jerarquía de `Shell` con rutas registradas mediante `Routing.RegisterRoute`. Implementación de la interfaz `INavigationService` con métodos

`NavigateToAsync(route, parameters)`, `GoBackAsync()` y soporte para query parameters (requerido para deep linking desde notificaciones push hacia nodos específicos del timeline). Registro en el
contenedor DI. Prueba de round-trip navigation entre pantallas sin fugas de memoria (verificación con heap profiler del emulador). La integración del contexto de `Shell` con el contenedor DI tiene
particularidades en .NET MAUI que difieren del modelo de NavigationPage de Xamarin.Forms. - **Entregable verificable**: Navegación funcional entre al menos tres pantallas principales; `INavigationService` resuelto desde el contenedor DI; prueba de deep link con query parameter (simulación
del tap en notificación push).

    ---

    **T0.3 — HttpClient Factory con Handlers Nativos y Resiliencia de Red**
    - **Duración estimada**: 2 días completos
    - **Justificación técnica**: Día 1 — Configuración de `HttpClientFactory` con handlers nativos: `NSUrlSessionHandler` para iOS (requerido para cumplir con App Transport Security y soporte correcto de

TLS 1.3) y `AndroidMessageHandler` para Android. Configuración de `BaseAddress` por entorno mediante `IConfiguration` (Dev/QA/Prod). Configuración de `JsonSerializerOptions` con
`PropertyNameCaseInsensitive` y `DefaultIgnoreCondition`. Día 2 — Implementación de políticas Polly: `RetryPolicy` (3 intentos con backoff exponencial para errores transitorios 5xx/timeout),
`CircuitBreakerPolicy` (apertura tras 5 fallas consecutivas). Integración con `IConnectivity` (MAUI Connectivity API) para verificar estado de red antes de ejecutar llamadas y propagar `OfflineException`
personalizada al BaseViewModel. Manejo de `OperationCanceledException` en todos los comandos asincrónicos. - **Entregable verificable**: `HttpClient` inyectado via DI con handlers correctos; prueba funcional contra endpoint de QA con respuesta deserializada; comportamiento offline graceful documentado
(mensaje de usuario sin crash).

    ---

    **T0.4 — SecureStorage y Gestión de Tokens de Autenticación**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Implementación de `ITokenService` sobre `Microsoft.Maui.Storage.SecureStorage` para persistir y recuperar el access token y refresh token de forma cifrada (Keychain en iOS,

Android Keystore en Android). Implementación de `AuthDelegatingHandler` (DelegatingHandler encadenado en HttpClientFactory) que: (a) inyecta el Bearer token en cada request, (b) intercepta respuestas 401,
(c) solicita el nuevo token vía refresh endpoint, (d) reintenta el request original con el nuevo token, y (e) redirige a la pantalla de login si el refresh falla. Manejo de la condición de carrera de
múltiples requests concurrentes intentando hacer refresh simultáneamente (semáforo `SemaphoreSlim`). - **Entregable verificable**: `TokenService` con prueba de persistencia de token entre reinicios de app; `AuthDelegatingHandler` funcionando correctamente en escenario de token expirado con refresh
exitoso y con refresh fallido.

    ---

    **T0.5 — Sistema de Estilos Globales y Recursos Compartidos**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Definición de la paleta de colores semántica en `Colors.xaml` (colores de marca, colores de estado por tipo de estatus). Registro de fuentes personalizadas via

`EmbeddedFont` en `MauiProgram.cs`. Estilos base de controles reutilizables (`ButtonStyle`, `LabelStyle`, `FrameStyle`, `EntryStyle`) en `Styles.xaml` como `ResourceDictionary` con `MergedDictionaries`.
Definición de `DataTriggers` base para estados de error, deshabilitado y cargando. La resolución de recursos dinámicos con `DynamicResource` en MAUI tiene comportamientos diferentes a Xamarin.Forms que
requieren validación en ambas plataformas (especialmente en iOS donde el Hot Reload puede no reflejar cambios de estilo correctamente). - **Entregable verificable**: Fuentes personalizadas visibles en pantalla de prueba en iOS Simulator y Android Emulator; estilos base aplicados consistentemente en los controles de muestra.

    ---

    **T0.6 — Servicio de Conectividad y Manejo de Estado Offline**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Implementación de `IConnectivityService` que suscribe al evento `Connectivity.ConnectivityChanged` para reaccionar en tiempo real al cambio de estado de red. Propiedad

reactiva `IsOffline` en el `BaseViewModel` que deshabilita automáticamente los comandos de red cuando no hay conectividad. Implementación de banner/snackbar informativo que se muestra al usuario cuando la
conectividad se pierde mientras usa la app activamente. Manejo del ciclo de vida del suscriptor (unsubscribe en `Dispose` para evitar memory leaks). - **Entregable verificable**: Banner de modo offline visible en pantalla al desconectar la red del emulador mientras la app está en foreground; comandos de red deshabilitados automáticamente; no hay
crashes ni excepciones no manejadas al intentar operaciones de red sin conectividad.

    ---

    **T0.7 — BaseViewModel, Manejador Global de Errores y Logging**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Implementación de `BaseViewModel : ObservableObject` con propiedades reactivas `[ObservableProperty] bool _isBusy`, `[ObservableProperty] string _errorMessage`,

`CancellationTokenSource _cts`. Método protegido `ExecuteWithBusyIndicatorAsync(Func<CancellationToken, Task> action)` que envuelve la ejecución, gestiona `IsBusy`, captura excepciones y mapea los tipos
de error (OfflineException, HttpRequestException, UnauthorizedException) a mensajes de usuario localizados. Registro de `TaskScheduler.UnobservedTaskException` y `AppDomain.CurrentDomain.
  UnhandledException` en `MauiProgram.cs` para capturar excepciones de hilos secundarios que de otro modo causarían un crash silencioso. - **Entregable verificable**: `BaseViewModel` heredada por un ViewModel de prueba; simulación de error de red produce mensaje amigable sin crash; excepción en Task secundario registrada en log sin
terminar el proceso.

    **Subtotal Fase 0: 8 días**

    ---

    ### FASE 1 — Folio Único de Atención en InnovApp
    **Objetivo de fase**: Garantizar que el Folio Único de Atención (folio del `ServicioCliente`) sea visible y prominente en todas las pantallas relevantes de InnovApp, sustituyendo el folio interno de las

Autorizaciones Digitales y eliminándolo de los textos de descripción embebidos, conforme a RF-01 del documento "Folio Único de Atención + Reestructura de Descripciones en Autorizaciones".

    ---

    **T1.1 — Extensión de DTOs para FolioUnicoAtencion**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Adición del campo `FolioUnicoAtencion` (string, nullable para compatibilidad retroactiva) a los DTOs de `TicketDetailDto`, `SolicitudServicioDetailDto` y

`AutorizacionDigitalDetailDto`. Anotación con `[JsonPropertyName("folioUnicoAtencion")]` para garantizar la deserialización correcta con `System.Text.Json`. Verificación con el equipo de backend de que el
campo ya está disponible en los contratos de los endpoints existentes (sin requerir cambio de API). Creación de prueba de deserialización con payload JSON de ejemplo que incluya el campo. Actualización
del `IAutoMapper` o mapeadores manuales que proyectan los DTOs a los modelos de presentación. - **Entregable verificable**: DTOs actualizados; prueba de deserialización verde con payload de QA que contenga el campo `folioUnicoAtencion`; campo propagado al modelo de presentación correspondiente.

    ---

    **T1.2 — Visibilidad del Folio Único en "Atención de Tickets" (InnovApp)**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Actualización de la vista `AtenciónDeTicketsPage` y su `ViewModel` para mostrar el `FolioUnicoAtencion` de forma prominente en la cabecera del detalle del Ticket (label con

estilo visual diferenciado, claramente distinguible del folio propio del Ticket y de la Solicitud de Servicio). Definición de la jerarquía visual correcta (Folio Único en posición primaria, folio interno
en posición secundaria o eliminado de la vista principal). Validación del layout en dispositivos con pantallas pequeñas (< 5 pulgadas) para evitar truncamiento del folio. Prueba en iOS Simulator y Android
Emulator. - **Entregable verificable**: Pantalla "Atención de Tickets" con Folio Único visible y diferenciado; folio no truncado en pantalla de 5 pulgadas; capturas de evidencia en iOS y Android.

    ---

    **T1.3 — Sustitución de Folio en Autorizaciones Digitales (InnovApp)**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Actualización de la vista de detalle de Autorizaciones Digitales para: (a) mostrar `FolioUnicoAtencion` una sola vez en el encabezado de la pantalla (posición superior,

estilo prominente, conforme a RN-1.6 del RF), y (b) eliminar de los textos de descripción/body el folio embebido actualmente (el folio aparece embebido en el texto de la descripción; se requiere parsing
del string para remover el segmento que contiene el folio, utilizando un patrón regex o una convención de formato acordada con backend). Esta sustitución aplica a los nueve tipos de autorización definidos
en el RF: Autorización de compra, Entrega de Almacén - Proyecto, Solicitud Nuevo Proyecto, Solicitud Equipo de Cómputo, Solicitud de Acceso - Permisos, Responsiva de Resguardo en Sitio, Solicitud de
Préstamo de Equipo, Sustitución de Infraestructura y Múltiple Asignación de PC/Laptop. El folio interno de la autorización se conserva como dato (no se elimina del modelo), solo deja de mostrarse en UI
(RN-1.5 del RF). - **Entregable verificable**: Detalle de autorización con Folio Único en encabezado; descripción sin folio repetido; validación sobre los nueve tipos de autorización en el ambiente de QA; folio interno
conservado en el modelo pero no visible en UI.

    **Subtotal Fase 1: 3 días**

    ---

    ### FASE 2 — Rediseño UX/UI del Timeline de Trayectoria "Mis Tickets"
    **Objetivo de fase**: Implementar el componente central de la experiencia de usuario en InnovApp: la pantalla "Mis Tickets" rediseñada como una línea de tiempo (timeline) que integra en un mismo

componente interactivo el historial de estatus, los detalles de autorizaciones digitales, las notificaciones dirigidas al usuario, los documentos adjuntos, el panel de información general del ticket y el
bloque de validación de usuario para el estatus "En Validación". Esta fase es la de mayor complejidad y duración del plan.

    ---

    **T2.1 — Modelos de Dominio y Servicio de API para el Timeline**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Definición de los modelos tipados del timeline: `TrajectoryEvent` (id, statusName, statusIcon, statusColor, badgeType: EnCurso/Finalizada/None, executedBy, dateTime,

descriptiveMessage, cancellationReason, authorizationBlock, notificationBlock, documentBlock), `AuthorizerEntry` (name, role, status: Autorizo/Rechazo/Pendiente/EnEspera, actionDateTime),
`NotificationBlock` (text, source: TicketActivity/SeguimientoEjecutivo), `DocumentEntry` (fileName, fileSizeBytes, fileType), `TicketInfo` (folio, serviceType, currentStatus, registrationDate, description,
reportedByName, reportedByEmail, location). Implementación de `ITrajectoryService` con método `GetTrajectoryAsync(string folioId, CancellationToken ct)`. Configuración del `DataTemplateSelector` base para
el CollectionView del timeline. - **Entregable verificable**: Modelos tipados compilando sin errores; `TrajectoryService` que deserializa correctamente un payload JSON de ejemplo del endpoint de QA; `DataTemplateSelector` base
registrado en la vista.

    ---

    **T2.2 — TrajectoryViewModel — Estado Central y Ciclo de Vida**
    - **Duración estimada**: 2 días completos
    - **Justificación técnica**: Día 1 — ViewModel principal del timeline con: carga inicial asíncrona con `IsBusy` y spinner, `ObservableCollection<TrajectoryEventViewModel>` (colección observable de sub-

ViewModels por nodo), manejo de pull-to-refresh (`RefreshCommand`), manejo de `CancellationTokenSource` para cancelar requests en vuelo al navegar fuera de la pantalla (evitar race conditions). Día 2 —
Suscripción a `IConnectivityService.IsOffline` para deshabilitar acciones interactivas (botón "Cancelar Ticket", bloque de Validación) sin conexión. Propiedad `ScrollToEventId` para el scroll programático
al nodo objetivo (requerido por el deep link desde notificaciones). Estado de error con comando de retry. Integración del `TicketInfo` como propiedad separada del VM (no dentro del listado de nodos). - **Entregable verificable**: `TrajectoryViewModel` completamente funcional con todas las propiedades reactivas definidas; flujo completo (carga → error → retry → refresh → scroll to event) verificable
en emulador contra mock de datos; sin fugas de memoria al navegar hacia y desde la pantalla (verificado con profiler).

    ---

    **T2.3 — Componente Nodo de Evento del Timeline**
    - **Duración estimada**: 3 días completos
    - **Justificación técnica**: Día 1 — Implementación del `ContentView` `TimelineNodeView`: conector visual vertical entre nodos (línea de progreso), ícono dinámico del catálogo de estados (cargado via

URL o como identificador de recurso local mapeado), color de nodo dinámico (binding a `StatusColor` desde el catálogo), nombre del estatus, datos del ejecutor, fecha/hora formateada con `IValueConverter`.
Día 2 — Lógica condicional de insignias ("En curso" / "Finalizada" / sin insignia) implementada con `DataTrigger` y `IValueConverter`: la insignia "En curso" aplica solo al nodo del estatus vigente (RN-1.
2); la insignia "Finalizada" aplica solo a nodos cuyo estatus sea uno de los terminales: Atendido, Entregado, Cancelado, Aut. Rechazada (RN-1.2); un nodo intermedio ya superado no muestra ninguna insignia
(RN-1.11). Día 3 — Display del motivo en nodos terminales con motivo: el nodo "Cancelado" muestra la causa de cancelación y el texto adicional capturados; el nodo "Aut. Rechazada" muestra el motivo del
rechazo (manual o por expiración). Layout responsivo que se adapta correctamente a distintas longitudes de texto sin desbordamiento. Validación visual en iOS y Android con los distintos estados de nodo. - **Entregable verificable**: `TimelineNodeView` renderizando correctamente los seis estados posibles de nodo (vigente sin motivo, vigente con motivo, terminal sin motivo, terminal con motivo,
intermedio resuelto, intermedio resuelto con motivo); validado en iOS Simulator y Android Emulator con datos reales o de staging.

    ---

    **T2.4 — Bloque de Autorizaciones Digitales (Colapsible + Contador Regresivo)**
    - **Duración estimada**: 3 días completos
    - **Justificación técnica**: Día 1 — Sub-componente `AuthorizerBlockView` dentro del nodo de evento: lista de autorizadores con nombre, rol/puesto, estatus individual (Autorizó / Rechazó / Pendiente /

En espera) con color diferenciado por estado, fecha y hora de acción (visible solo para los que ya resolvieron, RN-1.6). Contador de autorizadores siempre visible (texto tipo "Autorizadores 3"). Día 2 —
Estado inicial del bloque según el estado del nodo: si el nodo es el vigente ("En curso"), el bloque se muestra desplegado por defecto; si el nodo ya dejó de ser el vigente, se muestra colapsado (solo
encabezado con contador). Animación de colapso/despliegue con `CommunityToolkit.Maui` `AnimationBehavior` o animaciones nativas de MAUI. El usuario puede desplegar manualmente un bloque colapsado para
consultar el historial sin temporizador (CA-1.2.5). Día 3 — Implementación del contador regresivo (`IDispatcherTimer`): actualiza la propiedad `TimeRemaining` en el UI thread cada segundo mientras el nodo
de autorización es el estatus vigente. Al navegar fuera de la pantalla (`OnDisappearing`), el timer se dispone (`IDispatcherTimer.Stop()` + `Dispose()`). Al regresar a la pantalla, el timer se reinicia
con el tiempo restante recalculado. El temporizador no se muestra cuando el nodo ya dejó de ser vigente, incluso si se despliega manualmente (RN-1.7). La implementación del timer en .NET MAUI con correcta
disposición al navegar es un punto de complejidad técnica conocido que puede generar exceptions de acceso a UI thread si no se gestiona correctamente. - **Entregable verificable**: Bloque de autorizadores funcional con colapso/despliegue animado; timer regresivo visible y actualizado en tiempo real en iOS y Android; timer detenido y dispuesto al salir
de la pantalla (sin excepciones de thread en log); bloque colapsado por defecto en nodos históricos; expansión manual funcional.

    ---

    **T2.5 — Bloque de Notificación (Resaltado en el Nodo)**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Sub-componente `NotificationBlockView` dentro del nodo de evento: muestra el texto de la notificación de forma visualmente resaltada (borde de acento, fondo diferenciado,

ícono de aviso) para distinguirlo del mensaje descriptivo estándar del nodo. El bloque es condicional: solo aparece en nodos que tengan una actividad de Ticket marcada como "Notificación a usuario" (para
Tickets) o un registro de Seguimiento Ejecutivo con "Notificar a Usuario" marcado (para Solicitudes de Servicio), conforme a RN-1.8 y RN-1.9. Implementación del `BoolToVisibilityConverter` correspondiente.
Verificación de que el bloque no aparece en nodos sin notificación (CA-1.3.3). - **Entregable verificable**: Bloque de notificación visible e identificable en nodos con notificación; completamente ausente en nodos sin notificación; estilos visualmente diferenciados del mensaje
descriptivo estándar.

    ---

    **T2.6 — Bloque de Documentos/Evidencias (Lista de Archivos + Descarga)**
    - **Duración estimada**: 2 días completos
    - **Justificación técnica**: Día 1 — Sub-componente `DocumentBlockView`: lista de archivos adjuntos al nodo del evento con ícono por tipo de extensión (imagen, PDF, documento Word/Excel, genérico),

nombre del archivo, tamaño formateado (KB/MB). Mapeador de extensión a ícono local. No se contempla previsualización en línea (RN-1.10); únicamente descarga. Día 2 — Implementación de la descarga:
invocación del endpoint de descarga via `HttpClient`, escritura del stream en el directorio de caché de la app (`FileSystem.CacheDirectory`). Apertura del archivo con el launcher nativo del sistema
operativo: `Launcher.OpenAsync(new OpenFileRequest(...))` en Android; en iOS, el sistema requiere compartir el archivo vía `UIActivityViewController` (presentación de la hoja de compartición nativa), lo
que necesita implementación de `[PlatformCode]` específico para iOS. Manejo de error si el servidor retorna 404 o el archivo no se puede abrir. - **Entregable verificable**: Lista de archivos visible en nodos con adjuntos; descarga funcional en iOS (abre hoja de compartición nativa) y Android (abre con aplicación nativa correspondiente); bloque
ausente en nodos sin adjuntos (CA-1.4.3); error de descarga manejado con mensaje al usuario.

    ---

    **T2.7 — Panel "Información del Ticket" (Hoja Inferior / Modal)**
    - **Duración estimada**: 2 días completos
    - **Justificación técnica**: Día 1 — Panel complementario accesible desde un botón anclado en la parte superior del timeline (sticky positioning). El botón debe permanecer visible durante el scroll

vertical del timeline; se implementa con una estructura de layout que coloca el botón fuera del `ScrollView`/`CollectionView` pero dentro del grid contenedor. Contenido del panel: folio, tipo de servicio,
estatus vigente, fecha de registro, descripción completa (sin truncamiento), datos del reportante (nombre, puesto, correo, teléfono), ubicación (empresa, sitio/corporativo, ciudad). Día 2 — Implementación
del panel como bottom sheet: dado que .NET MAUI no tiene control nativo de bottom sheet, se implementa con un overlay de `Grid` animado con `TranslateTo` o usando `The49.Maui.BottomSheet` si la
compatibilidad con .NET 9 MAUI es verificable. Manejo del gesto de cierre (swipe hacia abajo o tap en overlay). Consistencia del estatus vigente con el nodo "En curso" del timeline (CA-1.5.2). - **Entregable verificable**: Botón sticky visible durante scroll; panel de información desplegable con todos los campos del RF; cierre por swipe y por tap en overlay funcional en iOS y Android; estatus
en panel coincide con estatus en nodo "En curso".

    ---

    **T2.8 — Bloque de Validación de Usuario (Nodo "En Validación")**
    - **Duración estimada**: 2 días completos
    - **Justificación técnica**: Día 1 — Bloque exclusivo del nodo "En Validación" del Ticket mientras es el estatus vigente: dos opciones de respuesta ("Sí, quedó resuelta" / "No se resolvió") presentadas

como botones primario y secundario. Al seleccionar "No se resolvió", el bloque despliega un campo `Editor` de texto libre obligatorio; el botón de envío permanece deshabilitado (`CanExecute = false`)
hasta que se capture al menos un carácter (RN-1.13). Bloque completamente distinto del bloque de Autorizadores (US-1.2) y del bloque de Encuesta de Satisfacción. Contador regresivo del plazo máximo de
validación (usando `IDispatcherTimer`, mismo patrón que T2.4), con la particularidad de que el plazo es configurable por tipo de servicio del Ticket (RN-1.14) —no un valor único global— por lo que el VM
debe obtener el plazo específico del tipo de servicio del endpoint antes de iniciar el timer. Día 2 — Llamada al endpoint de registro de respuesta con el resultado seleccionado y, si aplica, el motivo.
Manejo de la respuesta del servidor: si es "Sí, quedó resuelta", el timeline agrega el nodo "Atendido" y el bloque desaparece; si es "No se resolvió" con motivo, el timeline agrega el nodo "En Proceso"
con el motivo visible (CA-1.6.4). Cierre automático por expiración: el VM detecta la expiración del plazo (timer llega a cero) o recibe el estado ya expirado del servidor en el próximo refresh,
actualizando el timeline con el nodo "Atendido" y reflexionando que el cierre fue automático (CA-1.6.5). - **Entregable verificable**: Bloque de validación interactivo con ambas opciones; campo de motivo obligatorio funcional y botón deshabilitado hasta captura; submit registra en servidor y actualiza el
timeline correctamente; timer por tipo de servicio funcional con valor corto en QA; cierre por expiración funcional.

    ---

    **T2.9 — Integración End-to-End del Timeline y Pulido de Rendimiento**
    - **Duración estimada**: 3 días completos
    - **Justificación técnica**: Día 1 — Integración completa de todos los sub-componentes (T2.3 a T2.8) en la pantalla `MisTicketsTrayectoriaPage`: prueba con datos reales de peticiones que tengan

múltiples transiciones de estatus, autorizaciones (vigentes e históricas), notificaciones, documentos adjuntos y el bloque de validación simultáneamente. Resolución de conflictos de layout entre
componentes coexistentes en un mismo nodo. Día 2 — Optimización de rendimiento del `CollectionView` con ítems de altura variable: implementación de `CollectionView.ItemSizingStrategy = MeasureFirstItem`
donde aplique, evaluación del impacto de sub-componentes complejos en el recycling de celdas, lazy loading de autorizadores (no cargar la lista completa de autorizadores hasta que el bloque se expanda).
Objetivo de latencia de carga inicial: menos de 2 segundos para un timeline de 10 nodos en red 4G simulada. Día 3 — Corrección de glitches de layout observados en dispositivos físicos (comportamientos de
ScrollView en iOS Safe Area, teclado virtual que empuja el contenido en el bloque de validación, densidad de píxeles en Android), pulido de animaciones de transición entre estados de los bloques. - **Entregable verificable**: Timeline completo y performante con todos los sub-componentes funcionando simultáneamente; latencia de carga medida < 2 segundos en condición de red simulada; sin crashes
en 30 minutos de uso continuo en iOS y Android.

    **Subtotal Fase 2: 19 días**

    ---

    ### FASE 3 — Cancelación de Ticket por el Usuario que Reporta
    **Objetivo de fase**: Implementar la acción "Cancelar Ticket" en la pantalla de Trayectoria de InnovApp, con su diálogo de confirmación, selector de motivos del catálogo administrado en Business Suite,

campo de texto adicional condicional y la actualización del timeline post-cancelación, conforme a RF-02 del documento "Cancelación de Ticket por el usuario".

    ---

    **T3.1 — CancellationReasonService e Integración con API del Catálogo**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Definición del modelo `CancellationReasonDto` (id, name, requiresAdditionalText: bool, isActive: bool). Implementación de `ICancellationReasonService` con método

`GetActiveReasonsAsync(CancellationToken ct)` que consulta el endpoint de motivos activos y los deserializa con `System.Text.Json`. Configuración de un caché en memoria de corta duración (30 segundos)
para evitar múltiples llamadas al catálogo en sesiones cortas. El catálogo solo devuelve motivos con `Estado del Registro = Activo` conforme a RN-1.6; la validación se hace también en cliente (filtrar
cualquier motivo inactivo que llegue en la respuesta por error de backend). - **Entregable verificable**: `CancellationReasonService` funcional; catálogo de motivos activos obtenido y deserializado desde el endpoint de QA; caché operativo (segunda llamada en < 1 segundo no
genera request de red).

    ---

    **T3.2 — Lógica de Visibilidad del Botón "Cancelar Ticket" en el Timeline**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Implementación en `TrajectoryViewModel` de la propiedad calculada `CanShowCancelButton`: evaluación compuesta de dos condiciones (RN-2.1, RN-2.2): (1) el estatus vigente del

nodo actual es exactamente "Registrado", y (2) el `userId` del usuario autenticado (obtenido del JWT almacenado en `SecureStorage` y decodificado con `System.IdentityModel.Tokens.Jwt` o extracción manual
del payload) coincide con el identificador del campo "Reporta" de la petición. El botón "Cancelar Ticket" se renderiza dentro del nodo de estatus vigente del timeline como un control secundario, bajo el
mensaje descriptivo del nodo. La condición debe reevaluarse cuando el timeline se refresca (para reflejar el avance de estatus a "Investigación CAU" que oculta el botón, conforme a RN-2.8). - **Entregable verificable**: Botón "Cancelar Ticket" visible únicamente cuando estatus = "Registrado" Y el usuario autenticado es el reportante; botón ausente para peticiones de otros usuarios; botón
desaparece al refrescar el timeline si el estatus avanzó a "Investigación CAU".

    ---

    **T3.3 — Diálogo de Confirmación de Cancelación (View + ViewModel)**
    - **Duración estimada**: 2 días completos
    - **Justificación técnica**: Día 1 — Implementación del `CancellationDialogViewModel`: propiedades reactivas `SelectedReason`, `AdditionalText`, `IsAdditionalTextRequired` (computed del motivo

seleccionado), `CanConfirm` (true solo cuando hay un motivo seleccionado Y, si `IsAdditionalTextRequired`, el texto adicional no está vacío). Comandos `ConfirmCancellationCommand` (con `CanExecute` basado
en `CanConfirm`) y `CancelCommand`. Carga del catálogo de motivos al abrir el diálogo. Spinner durante el submit. Día 2 — Implementación de la vista del diálogo. Dado que .NET MAUI no ofrece un diálogo
modal personalizado con binding completo out-of-the-box, se implementa como una `ContentPage` modal presentada con `Shell.Current.Navigation.PushModalAsync()` o como un popup con `CommunityToolkit.Maui.
  Views.Popup`. Picker de motivos integrado (ver T3.4). Campo de texto adicional con visibilidad condicional (`IsVisible` bound a `IsAdditionalTextRequired`). Botón "Confirmar" deshabilitado visualmente
cuando `CanConfirm = false`. Botón "Cancelar" cierra el modal sin ejecutar ninguna acción. - **Entregable verificable**: Diálogo modal funcional en iOS y Android; validaciones de negocio aplicadas en tiempo real (botón Confirmar deshabilitado hasta cumplir condiciones); spinner visible
durante API call; modal cerrado correctamente sin efectos secundarios al pulsar Cancelar.

    ---

    **T3.4 — Selector de Motivos de Cancelación (Active Catalog Picker)**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Implementación del control de selección dentro del diálogo de cancelación. El control nativo `Picker` de .NET MAUI se configura con `ItemsSource` bound al listado de motivos

activos obtenido de `ICancellationReasonService`. Estado inicial: sin selección (placeholder "Selecciona un motivo"). Al seleccionar un motivo, el ViewModel actualiza `SelectedReason` y recalcula
`IsAdditionalTextRequired` y `CanConfirm` de forma reactiva. Motivos inactivos nunca aparecen en el listado (filtrado en el servicio y en el ViewModel). Si el catálogo está vacío (sin motivos activos
disponibles), el diálogo muestra un mensaje de error informativo y deshabilita el botón de confirmación. - **Entregable verificable**: Picker de motivos mostrando únicamente los activos del catálogo; `IsAdditionalTextRequired` actualizado reactivamente al cambiar la selección; estado de validación
reflejado en `CanConfirm` correctamente.

    ---

    **T3.5 — Submit de Cancelación y Actualización del Timeline**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Implementación del llamado al endpoint POST de cancelación con el payload: `{folioId, cancellationReasonId, additionalText?}`. Estrategia de actualización: pessimistic

(espera la respuesta exitosa del servidor antes de actualizar la UI). En caso de respuesta exitosa: (1) cerrar el modal, (2) refrescar el timeline completo (`TrajectoryViewModel.RefreshCommand.Execute()`),
(3) el timeline mostrará el nuevo nodo "Cancelado" con el motivo y el texto adicional visibles (CA-2.1.10). El botón "Cancelar Ticket" desaparece al refrescar porque el estatus ya no es "Registrado". En
caso de error: mostrar mensaje al usuario dentro del diálogo sin cerrar el modal (para que el usuario pueda reintentar). - **Entregable verificable**: Cancelación exitosa registrada en servidor; timeline actualizado con nodo "Cancelado" con motivo visible; botón "Cancelar Ticket" ausente tras el refresh; error de servidor
muestra mensaje sin cerrar el modal ni perder la selección del motivo.

    ---

    **T3.6 — Recepción de Notificación Post-Cancelación**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Tras la cancelación exitosa, el servidor dispara la notificación al usuario que reportó (CA-2.1.7, conforme al mecanismo ya existente). En el cliente móvil: si la app está

en foreground cuando llega la push de cancelación, el badge del Centro de Notificaciones debe incrementarse y, opcionalmente, mostrar un in-app alert. Si la app está en background o killed, el sistema
operativo muestra la notificación nativa. Prueba del ciclo completo: (1) usuario cancela su ticket, (2) notificación push recibida en dispositivo, (3) badge del Centro de Notificaciones actualizado, (4)
al abrir el Centro de Notificaciones, la nueva entrada de cancelación está visible. Este task asume que la infraestructura de push ya está operativa desde T4.1; sin embargo, se incluye aquí como
validación de integración del flujo de cancelación end-to-end. - **Entregable verificable**: Notificación push de cancelación recibida en dispositivo iOS físico y Android (foreground y background); badge actualizado; entrada visible en el Centro de Notificaciones.

    **Subtotal Fase 3: 7 días**

    ---

    ### FASE 4 — Centro de Notificaciones y Notificaciones Push
    **Objetivo de fase**: Implementar la infraestructura completa de notificaciones push (FCM + APNs) y el componente de Centro de Notificaciones en InnovApp, conforme a RF-01 (Notificaciones por Cambio de

Estado) y RF-02 (Centro de Notificaciones) del documento "Notificaciones por Cambio de Estado". Esta fase es la de mayor complejidad de integración con plataformas externas del plan.

    ---

    **T4.1 — Infraestructura de Notificaciones Push (FCM + APNs)**
    - **Duración estimada**: 2 días completos
    - **Justificación técnica**: Día 1 — Android (FCM): configuración de `google-services.json` en el proyecto Android, integración de `Plugin.Firebase.CloudMessaging` o el SDK nativo via `AndroidX.

Firebase.Messaging`, implementación del `FirebaseMessagingService`para recibir el device token y los mensajes en background. Registro del device token en el endpoint del backend. Declaración del permiso
 `POST_NOTIFICATIONS`(requerido para Android API 33+) y flujo de solicitud de permiso al usuario en runtime. Día 2 — iOS (APNs): configuración de las entitlements`aps-environment`  (development/production), implementación del registro en`AppDelegate.RegisteredForRemoteNotifications`y`FailedToRegisterForRemoteNotifications`. Solicitud del permiso de notificaciones al usuario
  mediante `UNUserNotificationCenter.RequestAuthorization`. Envío del device token al backend. La conexión con el Mac Build Host (Pair to Mac) es crítica para firmar y ejecutar el entitlement de push en iOS;
cualquier interrupción de la conexión bloquea esta tarea (ver Matriz de Riesgos). - **Entregable verificable**: Device tokens registrados exitosamente en backend para ambas plataformas; push de prueba enviada desde el dashboard del backend y recibida en dispositivo Android y en
dispositivo iOS físico (el simulador iOS no soporta push real).

    ---

    **T4.2 — Manejo de Notificaciones en Foreground y Background**
    - **Duración estimada**: 2 días completos
    - **Justificación técnica**: Día 1 — Implementación de `IPushNotificationHandler` con dos comportamientos: (a) Foreground: la notificación llega mientras la app está activa; se muestra un in-app alert

(snackbar o banner propio sin depender de la notificación nativa del OS), se incrementa el badge del ícono de campana y se añade la entrada a la colección del `NotificationsViewModel` si está cargado en
memoria. (b) Background/Killed: el OS muestra la notificación nativa; al hacer tap, la app debe navegar a la Trayectoria del folio indicado en el payload `{folioId, eventId}`. Día 2 — Routing desde tap en
notificación: el punto de entrada de la app (`AppDelegate.DidReceiveRemoteNotification` en iOS, `FirebaseMessagingService.HandleIntent` en Android) no tiene acceso al `Shell` hasta que el MAUI runtime
inicializa el UI. La solución estándar es encolar la ruta de destino en un `PendingNavigationService` (singleton) y despacharla en el evento `Shell.Navigated` o `Page.Appearing` de la primera página
cargada. Implementación y prueba de este flujo en ambas plataformas, especialmente en el escenario de app killed (cold start desde notificación). - **Entregable verificable**: In-app alert visible al recibir push en foreground; badge incrementado; tap en notificación de background navega a la Trayectoria correcta con el folio y el evento objetivo;
funcional en iOS y Android, incluyendo escenario de cold start.

    ---

    **T4.3 — Notification DTOs y NotificationService API**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Definición del modelo `NotificationEntryDto`: `{id, title, message, relatedFolio, dateTime, isRead, source (StatusChange/TicketActivity/SeguimientoEjecutivo), statusIconKey,

statusColorHex}`. Implementación de `INotificationService`: `GetNotificationsAsync()`, `MarkAsReadAsync(string id)`, `MarkAllAsReadAsync()`, `DeleteNotificationAsync(string id)`, `ClearAllReadAsync()`.
  Manejo de paginación del listado si el endpoint la soporta (`?page=0&size=50`). Prueba de serialización/deserialización con payload de ejemplo que incluya los tres tipos de fuente (cambio de estatus,
  actividad de Ticket, Seguimiento Ejecutivo).
    - **Entregable verificable**: `NotificationService` compilando con todos los métodos implementados; prueba de deserialización verde con payload de los tres tipos de fuente; paginación manejada
correctamente.

    ---

    **T4.4 — NotificationsViewModel (Badge, Lista y Acciones)**
    - **Duración estimada**: 2 días completos
    - **Justificación técnica**: Día 1 — `NotificationsViewModel`: dos `ObservableCollection<NotificationEntryViewModel>`: `UnreadNotifications` y `ReadNotifications`. Propiedad reactiva `UnreadCount`

(computed del count de `UnreadNotifications`) que alimenta el badge del ícono de campana. Carga inicial con `GetNotificationsAsync()`. Sección de encabezado de cada grupo con contador del total de
notificaciones en ese grupo. Día 2 — Comandos: `MarkAsReadCommand(string id)` (mueve el ítem de Unread a Read, llama a la API en background), `MarkAllAsReadCommand` (vacía `UnreadNotifications` y añade
todos a `ReadNotifications`, llama a `MarkAllAsReadAsync()`), `DeleteCommand(string id)` (solo disponible para ítems en `ReadNotifications`), `ClearAllReadCommand` (vacía `ReadNotifications`, llama a
`ClearAllReadAsync()`). Actualización de `UnreadCount` en tiempo real al recibir una push en foreground (inyección desde `IPushNotificationHandler` al `NotificationsViewModel` via `IMessenger` de
CommunityToolkit). - **Entregable verificable**: `NotificationsViewModel` con todas las propiedades y comandos funcionales; `UnreadCount` se actualiza en tiempo real al recibir push; `MarkAllAsReadCommand` vacía la
sección de no leídas correctamente; `ClearAllReadCommand` no afecta las no leídas (RN-2.11).

    ---

    **T4.5 — Ícono de Campana y Badge en la Barra del Shell**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: El ícono de campana con badge superpuesto no es un control nativo de `ToolbarItem` en .NET MAUI. Se implementa como un `TitleView` personalizado en la `ContentPage`

principal, o como un `ToolbarItem` cuyo `IconImageSource` es un `FontImageSource` con ícono de campana, con la superposición del contador implementada via un handler platform-specific personalizado que
agrega una vista nativa sobre el botón de navegación (`UIButton` con `badgeValue` en iOS; `BadgeDrawable` en Android Material). El contador se oculta cuando `UnreadCount == 0` (RN-2.4 equivalente en la
capa de UI: `IsVisible` bound a `UnreadCount > 0`). - **Entregable verificable**: Badge visible sobre el ícono de campana en iOS y Android con el número correcto de no leídas; desaparece cuando `UnreadCount = 0`; al pulsar el ícono se navega a la
pantalla del Centro de Notificaciones.

    ---

    **T4.6 — Vista de Lista de Notificaciones**
    - **Duración estimada**: 2 días completos
    - **Justificación técnica**: Día 1 — Página `NotificationCenterPage` con `CollectionView` que agrupa los ítems en las secciones "No Leídas" y "Leídas" usando `IsGrouped = true`. Encabezado de sección

estático con contador del total del grupo (ej. "No Leídas (3)"). Ítems dentro de cada sección ordenados del más reciente al más antiguo (RN-2.4). El header de la página incluye el botón "Marcar leídas"
(visible solo cuando `UnreadCount > 0`). El pie de la pantalla incluye el botón "Limpiar todas" (visible solo cuando hay ítems en la sección "Leídas"). Pull-to-refresh implementado. Día 2 — Gestos de
acción sobre ítems: (a) Tap sobre cualquier ítem: navega al timeline del folio relacionado con scroll al nodo correspondiente + marca como leído si era no leído. (b) Gesto de swipe sobre un ítem de la
sección "Leídas": revela botón de eliminar individual. Las notificaciones "No Leídas" no ofrecen la opción de eliminar (RN-2.9). Animación de remoción del ítem al eliminarlo. Estado de carga inicial con
`ActivityIndicator`. - **Entregable verificable**: Lista de notificaciones con secciones funcionales; ordenamiento correcto por fecha descendente; tap navega a Trayectoria y marca como leído; swipe elimina solo ítems leídos;
"No Leídas" no muestran la opción de eliminar; rendimiento aceptable con 50+ notificaciones sin lag perceptible.

    ---

    **T4.7 — Componente de Ítem de Notificación**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: `DataTemplate` reutilizable `NotificationItemView`: ícono/color del estatus (binding a `StatusIconKey` → imagen local mapeada, con fallback a ícono genérico de aviso para

ítems de tipo `TicketActivity` o `SeguimientoEjecutivo`), título (bold, truncado en 1 línea con ellipsis si excede el ancho), mensaje (truncado en 2 líneas), folio relacionado en fuente secundaria,
fecha/hora formateada de forma relativa ("hace 5 min", "ayer", etc.) con un `IValueConverter`. Indicador visual de estado No Leído: punto/círculo de color de acento a la izquierda del ícono, visible solo
en la sección "No Leídas". - **Entregable verificable**: `NotificationItemView` con todos los campos correctamente vinculados; diferenciación visual clara entre ítems leídos y no leídos; truncamiento correcto sin desbordamiento
de layout en textos largos.

    ---

    **T4.8 — Gestión de Leído / No Leído (Automática y Manual)**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Al navegar desde un ítem de notificación a su Trayectoria (CA-2.2.2): el ítem se mueve de `UnreadNotifications` a `ReadNotifications` en el ViewModel de forma inmediata

(actualización optimista en UI), y se llama a `MarkAsReadAsync(id)` en background sin bloquear la navegación. Si la llamada falla, el ítem se revierte a "No Leído" con mensaje de error. Marcado manual sin
abrir el detalle (CA-2.2.3): implementado como una segunda acción en el swipe del ítem, o como un botón de checkmark en el `ItemView`. Actualización del `UnreadCount` y del badge del ícono de campana en
tiempo real tras cada marcado. Consistencia multiplataforma: si el usuario lee en Business Suite (web) y luego abre InnovApp, el refresh del Centro de Notificaciones reflejará el estado actualizado del
servidor (RN-2.8). - **Entregable verificable**: Marcado automático al navegar funcional con actualización optimista de UI; marcado manual disponible; badge actualizado inmediatamente; rollback a no-leído si la API call
falla.

    ---

    **T4.9 — Acciones Masivas ("Marcar Leídas" y "Limpiar Todas")**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: `MarkAllAsReadCommand`: mueve todos los ítems de `UnreadNotifications` a `ReadNotifications` en el VM, actualiza `UnreadCount` a 0, llama a `MarkAllAsReadAsync()` en

background (RN-2.10). La operación en el VM es atómica: se ejecuta en un solo ciclo de actualización para evitar flashes de la lista. `ClearAllReadCommand`: solicita confirmación al usuario (`Application.
  Current.MainPage.DisplayAlert`), y en caso afirmativo: vacía `ReadNotifications` en el VM, llama a `ClearAllReadAsync()`. Las notificaciones en `UnreadNotifications` no se tocan (RN-2.11). Si tras la
limpieza `UnreadNotifications` también está vacío, el estado vacío se activa (transición al componente de T4.10). Animación de remoción de los ítems eliminados con `CollectionView` item animation. - **Entregable verificable**: `MarkAllAsReadCommand` vacía la sección No Leídas; `ClearAllReadCommand` vacía la sección Leídas respetando las No Leídas; confirmación antes de "Limpiar todas"; transición
al estado vacío si ambas secciones quedan vacías.

    ---

    **T4.10 — Vista de Estado Vacío del Centro de Notificaciones**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Cuando el usuario no tiene notificaciones (ni en No Leídas ni en Leídas), se muestra un estado vacío diseñado en lugar del `CollectionView` con secciones vacías (RN-2.13).

La condición de activación: `UnreadCount == 0 && ReadNotifications.Count == 0`. Implementación: `CollectionView.EmptyView` con un `ContentView` personalizado que incluye ilustración/ícono representativo y
texto informativo. La vista de estado vacío aplica tanto si el usuario nunca tuvo notificaciones como si las tuvo y las eliminó todas (individualmente o con "Limpiar todas"). Transición suave entre el
estado con ítems y el estado vacío (fade o animated binding de `IsVisible`). - **Entregable verificable**: Estado vacío visible cuando ambas secciones están vacías; transición animada al eliminar el último ítem; no se muestran encabezados de sección vacíos ni listas sin
contenido.

    ---

    **T4.11 — Navegación desde Notificación hacia Trayectoria con Scroll a Nodo**
    - **Duración estimada**: 2 días completos
    - **Justificación técnica**: Día 1 — Al hacer tap en una notificación del Centro de Notificaciones (o al abrir la app desde una push), el sistema navega a `MisTicketsTrayectoriaPage` pasando `{folioId,

targetEventId}`como query parameters. El`TrajectoryViewModel`recibe estos parámetros mediante`[QueryProperty]`, y una vez que los datos del timeline están cargados, ejecuta el scroll al nodo objetivo.
  Día 2 — El scroll programático a un ítem específico en un `CollectionView`con ítems de altura variable es un patrón no trivial en .NET MAUI que puede requerir cálculo manual del índice o uso de
 `CollectionView.ScrollTo(item, position: Start)`. La complejidad aumenta porque el ítem objetivo puede estar en cualquier posición de la lista y el `CollectionView` necesita haber medido los ítems
  anteriores antes de poder calcular la posición exacta. Se implementa con un breve delay post-carga (`await Task.Delay(300)`) para garantizar que el layout esté completo antes del scroll, y con un retry si
el primer scroll falla. - **Entregable verificable**: Navegación desde tap en notificación del Centro de Notificaciones lleva a la Trayectoria con el nodo correcto visible en pantalla; funcional tanto desde foreground como
desde tap en push de background/killed; el nodo aparece en la parte superior de la pantalla (o centrado) sin requerir scroll manual del usuario.

    ---

    **T4.12 — Sincronización Cross-Platform del Estado de Lectura y Eliminación**
    - **Duración estimada**: 2 días completos
    - **Justificación técnica**: El estado Leído/No Leído y la eliminación de notificaciones son compartidos entre InnovApp y Business Suite (RN-2.8, RN-2.12). Día 1 — Implementación de la estrategia de

sincronización: al volver la app a foreground (`IAppLifecycle.OnResume`), se invalida el caché local de notificaciones y se ejecuta un refresh de la lista desde el servidor. Esto garantiza que cualquier
acción realizada en Business Suite (marcar como leído, eliminar) se refleje en InnovApp sin requerir reinicio. Implementación del listener de ciclo de vida de la app en MAUI. Día 2 — Evaluación de
actualización en tiempo real: si el backend expone WebSockets o SignalR, suscribirse al hub de notificaciones para recibir actualizaciones pushed en tiempo real mientras la app está en foreground. Si no
está disponible, implementar polling en foreground cada 60 segundos como fallback. Prueba del escenario de consistencia: marcar una notificación como leída en Business Suite → abrir InnovApp → verificar
que la notificación aparece como leída. - **Entregable verificable**: Notificación leída en Business Suite aparece como leída en InnovApp al volver a foreground; notificación eliminada en Business Suite desaparece de InnovApp al refrescar;
escenario inverso (acción en InnovApp reflejada en web) también verificado.

    **Subtotal Fase 4: 18 días**

    ---

    ### FASE 5 — Encuesta de Satisfacción al Cierre de Ticket
    **Objetivo de fase**: Implementar el bloque de encuesta de satisfacción dentro del timeline de Trayectoria, que aparece automáticamente cuando el Ticket alcanza el estatus "Atendido" o la Solicitud de

Servicio alcanza "Entregado" y existe una encuesta vigente, con los tres tipos de pregunta (Escala/Estrellas, Sí/No, Texto libre), validación de obligatorias y envío de respuestas. Conforme a RF-03 del
documento "Encuesta de Satisfacción al Cierre de Ticket".

    ---

    **T5.1 — Survey DTOs y SatisfactionSurveyService API**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Definición de los modelos: `SurveyQuestion` (id, text, responseType: Stars/YesNo/FreeText, isRequired: bool, displayOrder: int), `SurveyBlock` (surveyId, questions[],

alreadySubmitted: bool), `SurveyResponse` (questionId, responseValue: string). Implementación de `ISatisfactionSurveyService`: `GetSurveyForFolioAsync(string folioId)` — devuelve el `SurveyBlock` si el
folio está en estatus terminal y existe encuesta vigente, o `null` si no aplica; `SubmitSurveyAsync(string folioId, List<SurveyResponse> responses)`. Prueba de deserialización con los tres tipos de
pregunta y con el estado `alreadySubmitted = true`. - **Entregable verificable**: `SatisfactionSurveyService` funcional; deserialización correcta de los tres tipos de pregunta; estado `alreadySubmitted` manejado en el modelo.

    ---

    **T5.2 — SurveyViewModel (Máquina de Estados)**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Enum `SurveyState { NoSurvey, PendingResponse, Submitted }`. `SurveyViewModel` con: `SurveyState CurrentState` (reactivo), `ObservableCollection<SurveyQuestionViewModel>`

(sub-ViewModels por pregunta, cada uno con `responseValue`, `isRequired`, `hasValidationError`), propiedad computed `CanSubmit` (true cuando todas las preguntas con `isRequired = true` tienen
`responseValue` no nulo/vacío). `SubmitSurveyCommand` (solo ejecutable cuando `CanSubmit = true`): valida, llama a la API, transiciona `CurrentState` a `Submitted` en respuesta exitosa. Integración con
`TrajectoryViewModel`: el `SurveyViewModel` se instancia como una propiedad del `TrajectoryViewModel` y su `CurrentState` controla la visibilidad del bloque de encuesta en el `DataTemplateSelector`. - **Entregable verificable**: `CanSubmit` false con preguntas obligatorias sin respuesta; `CanSubmit` true al responder todas las obligatorias (dejando las opcionales sin responder); transición de
estado al hacer submit exitoso.

    ---

    **T5.3 — Integración del Bloque de Encuesta en el Timeline**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: El bloque de encuesta se inserta en la parte superior del `CollectionView` del timeline (antes del nodo del estatus terminal), conforme a RN-3.2. El `DataTemplateSelector`

del CollectionView distingue tres tipos de ítem: `TrajectoryEvent` (nodo estándar), `SurveyBlockItem` (el bloque de encuesta) y otros tipos futuros. La condición de aparición del bloque: el
`TrajectoryViewModel` inserta un `SurveyBlockItem` al inicio de la colección cuando `SurveyViewModel.CurrentState == PendingResponse`. Cuando `CurrentState == Submitted`, el `SurveyBlockItem` es
reemplazado por un `ThankYouBlockItem` (mensaje de agradecimiento). Cuando `CurrentState == NoSurvey` o `CurrentState == Submitted` tras haber mostrado el agradecimiento y el usuario recarga, no se
inserta ningún bloque de encuesta (RN-3.6). - **Entregable verificable**: Bloque de encuesta aparece en la posición correcta (superior al nodo terminal) cuando aplica; ausente si no hay encuesta vigente o el folio ya fue respondido; reemplazado
por mensaje de agradecimiento tras el submit exitoso.

    ---

    **T5.4 — Componente de Pregunta Tipo Escala / Estrellas**
    - **Duración estimada**: 2 días completos
    - **Justificación técnica**: Día 1 — .NET MAUI no tiene un control nativo de rating/estrellas. Se implementa con un `HorizontalStackLayout` de cinco `ImageButton` (o `Image` con `TapGestureRecognizer`),

cada uno representando una estrella vacía o llena según el valor seleccionado. Al seleccionar la estrella N, las estrellas 1 a N se rellenan y N+1 a 5 se vacían. La propiedad `responseValue` del
`SurveyQuestionViewModel` almacena el valor numérico (1-5) como string. Día 2 — Animación de selección: leve efecto de escala (scale animation 1.0 → 1.2 → 1.0) al seleccionar una estrella para feedback
táctil. Prueba del control en iOS (donde el touch target puede ser más pequeño que en Android) para garantizar que las estrellas son fácilmente presionables. Validación: si `isRequired` y `responseValue`
es null, el `hasValidationError = true` al intentar hacer submit. - **Entregable verificable**: Control de estrellas funcional en iOS y Android; selección visual clara; animación de selección visible; valor correctamente vinculado al ViewModel; validación de
obligatorio aplicada.

    ---

    **T5.5 — Componente de Pregunta Tipo Sí / No**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Implementación como dos `RadioButton` agrupados (`GroupName` compartido en el `ContentView`). .NET MAUI tiene `RadioButton` nativo pero requiere configuración explícita del

`ControlTemplate` para respetar los estilos de la app (sin el template por defecto que difiere entre plataformas). Al seleccionar una opción, `responseValue` se actualiza con "Si" o "No". Si `isRequired`
y no se ha seleccionado ninguna opción, `hasValidationError = true` al intentar hacer submit. El estado de `HasValidationError` debe ser reactivo para que el indicador de error aparezca al intentar el
submit sin responder (CA-3.1.5 del RF de encuesta). - **Entregable verificable**: RadioButton Sí/No funcional en iOS y Android; valor vinculado al ViewModel; indicador de error visible al intentar submit sin selección cuando es obligatoria.

    ---

    **T5.6 — Componente de Pregunta Tipo Texto Libre**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: `Editor` multi-línea con `Placeholder` localizado, binding bidireccional a `responseValue`, teclado de retorno configurado como `Return.Default`. Manejo del teclado virtual

en iOS: cuando el `Editor` recibe el foco, el sistema iOS puede desplazar el contenido hacia arriba; se implementa `KeyboardAutoScroll` o ajuste de `ScrollView.Padding` vía
`UIKeyboardWillShowNotification` handler platform-specific para que el campo activo permanezca visible. Si `isRequired` y `responseValue` es null o vacío, `hasValidationError = true` al intentar submit.
No se requiere límite de caracteres a nivel de validación (el RF no lo especifica), pero se puede implementar un contador informativo opcional. - **Entregable verificable**: Editor funcional en iOS y Android; campo no oculto por el teclado virtual en iOS; valor vinculado; validación de obligatorio aplicada.

    ---

    **T5.7 — Validación de Respuestas y Submit**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Al ejecutar `SubmitSurveyCommand`: iteración sobre todos los `SurveyQuestionViewModel` en la colección; para cada pregunta con `isRequired = true`, verificar que

`responseValue` no sea null/empty/whitespace; si alguna falla, establecer `hasValidationError = true` en ese ítem y abortar el submit (CA-3.1.5). Si todas las validaciones pasan, construir la lista de
`SurveyResponse` (incluyendo preguntas opcionales respondidas; excluyendo las no respondidas opcionales), llamar a `SubmitSurveyAsync`, mostrar `IsBusy = true`. En respuesta exitosa: `CurrentState =
  Submitted`. Sin errores de notificación (RN-3.5): el submit no llama a ningún endpoint de notificación y no dispara ninguna push. Manejo de error de red: mensaje al usuario sin resetear las respuestas. - **Entregable verificable**: Validación muestra errores en preguntas obligatorias sin responder; preguntas opcionales no bloquean el submit; submit exitoso transiciona al estado de agradecimiento; sin
push ni entrada en Centro de Notificaciones generada por el submit.

    ---

    **T5.8 — Estado de Encuesta Ya Respondida y Persistencia**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Al abrir la Trayectoria de una petición cuya encuesta ya fue enviada, el endpoint `GetSurveyForFolioAsync` retorna `alreadySubmitted = true`. En este caso, el

`SurveyViewModel` inicia directamente en `CurrentState = Submitted` sin mostrar el bloque de captura (el mensaje de agradecimiento tampoco se muestra de forma permanente; el bloque simplemente no aparece,
conforme a RN-3.6: "el bloque de encuesta se reemplaza por un mensaje de agradecimiento y no vuelve a solicitar captura"). Si la encuesta vigente cambia posteriormente a la que se usó cuando el usuario
respondió, el folio ya respondido sigue sin mostrar el bloque de encuesta (el servidor identifica el folio como ya respondido independientemente de cuál encuesta esté vigente). Prueba con dos folios: uno
respondido (sin bloque) y uno no respondido (con bloque) en el mismo ambiente de QA. - **Entregable verificable**: Folio con encuesta ya respondida no muestra el bloque de captura ni el de agradecimiento; folio no respondido muestra el bloque correctamente; comportamiento consistente
tras cambio de encuesta vigente en el servidor.

    **Subtotal Fase 5: 9 días**

    ---

    ### FASE 6 — Ciclo de QA Mobile, Validación Funcional y Corrección de Defectos
    **Objetivo de fase**: Ejecutar la validación funcional completa de los cinco módulos implementados en dispositivos/emuladores iOS y Android, basándose en los casos de prueba definidos en los documentos

de Pruebas Funcionales provistos, documentar los resultados, clasificar y corregir los defectos detectados, y preparar el reporte de calidad previo a la distribución.

    ---

    **T6.1 — Preparación del Ambiente de Pruebas Mobile**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Verificación de que la build de InnovApp con todos los módulos implementados está disponible en TestFlight (iOS) y Firebase App Distribution / Play Internal Track (Android)

vía el pipeline de CI/CD existente. Configuración y verificación de usuarios de prueba: usuario que reporta (al menos 2 perfiles distintos, "Usuario A" y "Usuario B"), analista CAU, autorizador digital.
Preparación de datos base en el ambiente de QA: tickets en distintos estatus (Registrado, Investigación CAU, En Autorización, Atendido, Cancelado), solicitudes de servicio de tipo Proyecto y Equipo de
Cómputo en sus estatus terminales, catálogo de motivos de cancelación con activos e inactivos, encuesta vigente con al menos una pregunta de cada tipo (Escala, Sí/No, Texto libre). Verificación de
dispositivos/emuladores: iOS Simulator (o dispositivo físico para push real), Android Emulator. - **Entregable verificable**: Ambiente de QA listo con la build instalada en ambas plataformas; usuarios y datos de prueba confirmados y documentados; lista de checklist de prerrequisitos completada.

    ---

    **T6.2 — Ejecución de Casos de Prueba: Timeline de Trayectoria (iOS + Android)**
    - **Duración estimada**: 4 días completos
    - **Justificación técnica**: Ejecución del set completo de casos de prueba del documento "Pruebas Funcionales - Rediseño UX-UI de Mis Tickets - Línea de Tiempo de Trayectoria" en la plataforma móvil

(las pruebas cubren US-1.1 a US-1.6 del RF): construcción del timeline con bitácora de estatus real, insignias de estatus vigente/finalizado/intermedio, bloque de autorizadores (desplegado en vigente,
colapsado en histórico, conteo regresivo con valor corto configurado en QA para el parámetro de plazo), bloque de notificación (actividades de Ticket marcadas y de Seguimiento Ejecutivo marcadas), bloque
de documentos (lista + descarga nativa en iOS y Android), panel "Información del ticket", bloque de validación de usuario "En Validación" (ambas respuestas y cierre por expiración). Pase primario en iOS
Simulator. Pase de verificación en Android Emulator con factor reducido (~55% del tiempo) ya que la lógica de negocio fue validada en el pase primario. Corrección in-situ de defectos menores de layout o
presentación que no requieran cambios de arquitectura. Registro de evidencias (capturas de pantalla) por caso. - **Entregable verificable**: Reporte de ejecución con resultado (PASS/FAIL) por caso en cada plataforma; defectos menores corregidos in-situ; defectos mayores documentados con severidad y pasos de
reproducción.

    ---

    **T6.3 — Ejecución de Casos de Prueba: Notificaciones y Centro de Notificaciones (iOS + Android)**
    - **Duración estimada**: 3 días completos
    - **Justificación técnica**: Ejecución del set de casos del documento "Pruebas Funcionales - Notificaciones por Cambio de Estado" en el contexto móvil: verificación de la recepción de push para cada uno

de los estatus disparadores de RF-01 en las tres entidades (Ticket: Registrado, Autorización Financiera, Autorización Rechazada, En Espera, En Validación, Atendido; SS-Proyecto: Registrado, Autorización
Rechazada, Cancelado, Análisis Técnico, Stop Estratégico, Entregado; SS-EC: Registrado, Autorización Rechazada, Cancelado, Pendiente de Surtir, Entregado). Verificación de que estatus no disparadores no
generan push. Centro de Notificaciones RF-02: todas las funcionalidades (listado, marcado, eliminación individual, "Marcar leídas", "Limpiar todas", estado vacío, consistencia cross-platform). Requiere
dispositivo físico iOS para push real. Preparación de datos: llevar entidades a los estatus disparadores correspondientes en el ambiente de QA. - **Entregable verificable**: Push recibida en dispositivo físico iOS y Android Emulator para cada estatus disparador confirmado; no push para estatus no disparadores; Centro de Notificaciones funcional
en ambas plataformas; consistencia de lectura entre InnovApp y Business Suite verificada.

    ---

    **T6.4 — Ejecución de Casos de Prueba: Cancelación de Ticket (iOS + Android)**
    - **Duración estimada**: 2 días completos
    - **Justificación técnica**: Ejecución del set completo de casos de los documentos "Pruebas Funcionales - Cancelación de Ticket por el usuario": RF-01 (Administración del Catálogo, consumido desde móvil

— visibilidad de motivos activos/inactivos en el picker) y RF-02 (Cancelación propiamente dicha): visibilidad del botón (CA-2.1.1, CA-2.1.2), restricción por propiedad (CA-2.1.3 — Usuario B no puede
cancelar petición de Usuario A), motivo obligatorio (CA-2.1.4), texto adicional obligatorio para "Otro" (CA-2.1.5), texto opcional para otros motivos (CA-2.1.6), cancelación exitosa con verificación de
bitácora del servicio (CA-2.1.7), confirmación previa (CA-2.1.8), motivo inactivo no disponible (CA-2.1.9), visualización del motivo en Trayectoria post-cancelación (CA-2.1.10), botón ausente tras avanzar
a Investigación CAU (CA-2.1.11). Registro de evidencias. - **Entregable verificable**: Reporte de ejecución de los 28 casos combinados (RF-01 + RF-02) con resultado por plataforma; cancelación end-to-end verificada con bitácora registrada en servidor.

    ---

    **T6.5 — Ejecución de Casos de Prueba: Encuesta de Satisfacción (iOS + Android)**
    - **Duración estimada**: 2 días completos
    - **Justificación técnica**: Ejecución del set de casos del documento "Pruebas Funcionales - Encuesta de Satisfacción al Cierre de Ticket" en el contexto de InnovApp (RF-03 y RF-04 en su dimensión

móvil): aparición automática del bloque en los tres tipos de entidad en estatus terminal (CA-3.1.1, CA-3.1.2, CA-3.1.3), envío de respuestas con validación de obligatorias (CA-3.1.4, CA-3.1.5),
verificación de que el submit no genera notificación (CA-3.1.6), ausencia de bloque sin encuesta vigente (CA-3.1.7). Los tres tipos de pregunta: Escala/Estrellas (selección y valor), Sí/No (selección),
Texto libre (captura). Estado de encuesta ya respondida (folio no muestra bloque de captura). Registro de evidencias. - **Entregable verificable**: Reporte de ejecución con resultado por plataforma; encuesta end-to-end verificada (aparición, respuesta, submit, agradecimiento); sin push generada por submit (verificado
en Centro de Notificaciones).

    ---

    **T6.6 — Ejecución de Casos de Prueba: Folio Único en InnovApp (iOS + Android)**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Verificación de los criterios de aceptación de RF-01 del documento "Folio Único de Atención" en el alcance de InnovApp: CA-1.1.4 (Folio Único visible en Atención de Tickets),

CA-1.2.1 (Folio Único en encabezado de Autorizaciones Digitales, una sola vez), CA-1.2.2 (Folio eliminado de la descripción embebida). Validación sobre los nueve tipos de autorización que aplican.
Verificación de que el folio interno no desaparece del modelo de datos (CA-1.2.4 — verificado consultando el dato en el ambiente de QA). - **Entregable verificable**: Folio Único correcto y visible en "Atención de Tickets"; encabezado de Autorizaciones Digitales con Folio Único una sola vez; descripción sin folio repetido para los nueve
tipos de autorización; evidencias en iOS y Android.

    ---

    **T6.7 — Triage de Defectos, Corrección y Retest**
    - **Duración estimada**: 2 días completos
    - **Justificación técnica**: Buffer defensivo para la clasificación y corrección de defectos de Prioridad Alta y Media detectados durante los ciclos T6.2-T6.6 que no pudieron corregirse in-situ por

requerir cambios de lógica, nuevas llamadas a API o refactorización de componentes compartidos. Un desarrollador en solitario realizando QA sobre sus propias implementaciones tiene una probabilidad
estadísticamente significativa de encontrar defectos de integración entre módulos (el timeline mostrando la encuesta y el botón de cancelación simultáneamente, el badge de notificaciones no actualizándose
tras una cancelación, etc.) que son invisibles durante el desarrollo unitario de cada componente. Este buffer también cubre el retest formal de los casos que fallaron en la primera pasada. - **Entregable verificable**: Defectos de Prioridad Alta resueltos en su totalidad; defectos de Prioridad Media resueltos en su mayoría; retest documentado con resultado PASS; build actualizada
distribuida vía CI/CD.

    **Subtotal Fase 6: 15 días**

    ---

    ### FASE 7 — Preparación de Release y Distribución en Tiendas
    **Objetivo de fase**: Preparar, firmar y distribuir la build de producción de InnovApp aprovechando la infraestructura de CI/CD existente, verificando la configuración de Release que puede revelar

errores de Linker/Trimming no detectados en Debug.

    ---

    **T7.1 — Configuración de Build Release y Code Signing**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Verificación de la configuración de firma de código: certificados de distribución de iOS (`Distribution Certificate` + `Provisioning Profile` de App Store Connect o Ad Hoc)

en el Mac Build Host, y `keystore` de Android configurado en el pipeline. Primera compilación en modo `Release` con `PublishTrimmed = true` y `TrimmerRootDescriptor` configurado: esta compilación casi
siempre revela `TypeLoadException` o `MethodMissingException` en runtime causados por tipos eliminados por el Linker que no son detectados en el modo Debug. Diagnóstico y corrección de los errores de
Linker con directivas `[Preserve]`, `TrimmerRootDescriptor.xml` o configuración de `TrimmerRootAssembly` en el `.csproj`. Especial atención a paquetes NuGet de terceros (Plugin.Firebase, CommunityToolkit)
que pueden requerir configuraciones adicionales de preserve. Test de la build Release en emulador antes de delegar al pipeline. - **Entregable verificable**: Build Release compilada localmente sin errores de Linker; IPA firmada y válida para iOS; AAB/APK firmado para Android; sin excepciones de tipo en runtime de la build
Release.

    ---

    **T7.2 — Distribución a TestFlight y Firebase App Distribution / Play Internal Track**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Disparo del pipeline de CI/CD existente para generar la build de distribución (Release) y subirla automáticamente a TestFlight (iOS) y Firebase App Distribution o Google

Play Internal Track (Android). Verificación de que la build enviada al pipeline es la configuración Release (no Debug) con los entitlements de push production correctos (el entitlement `aps-environment:
  production` es diferente al de development y es requerido para que las push funcionen desde TestFlight/App Store). Confirmación de que los testers internos reciben la invitación de TestFlight. Instalación
y prueba básica (smoke test) de la build distribuida en un dispositivo físico: las builds Ad Hoc y de TestFlight pueden tener comportamientos de inicio diferentes a las builds de Xcode directo,
especialmente en lo referente a la inicialización de push y SecureStorage. - **Entregable verificable**: Build disponible en TestFlight para revisión interna de iOS; build disponible en Firebase App Distribution / Play Internal Track para Android; smoke test de inicio de app y
recepción de push en dispositivo físico con build de TestFlight.

    ---

    **T7.3 — Checklist de Envío a App Store Connect y Google Play Console**
    - **Duración estimada**: 1 día completo
    - **Justificación técnica**: Preparación del checklist de envío a las tiendas públicas. App Store Connect: actualización de capturas de pantalla de la nueva UI del timeline si la revisión de Apple lo

requiere, actualización del `PrivacyManifest` (requerido por Apple desde 2024 para cualquier app que use APIs que acceden a datos sensibles — SecureStorage, identificadores de dispositivo para push),
actualización de App Privacy Labels (recopilación de datos: push tokens, identificadores de uso), notas de versión en español/inglés, declaración de compliance de cifrado. Google Play Console:
actualización de notas de versión, verificación de declaraciones de permisos (`POST_NOTIFICATIONS`), verificación de la puntuación de contenido. Revisión del tiempo estimado de revisión de tiendas y su
impacto potencial en la fecha de entrega (ver Sección 5, Riesgo R-04). - **Entregable verificable**: Checklist de envío completado y documentado; `PrivacyManifest` actualizado con todas las APIs declaradas; release notes redactadas en español e inglés; metadatos de App
Store Connect y Google Play Console actualizados y listos para el envío final.

    **Subtotal Fase 7: 3 días**

    ---

    ## 4. Cronograma Consolidado Lineal

    ### 4.1 Resumen de Esfuerzo por Fase

    | Fase | Descripción                                              | Días de Esfuerzo |
    |------|----------------------------------------------------------|-----------------|
    | 0    | Fundación y Arquitectura Base                            | 8               |
    | 1    | Folio Único de Atención en InnovApp                     | 3               |
    | 2    | Rediseño Timeline de Trayectoria "Mis Tickets"          | 19              |
    | 3    | Cancelación de Ticket por el Usuario que Reporta        | 7               |
    | 4    | Centro de Notificaciones + Notificaciones Push          | 18              |
    | 5    | Encuesta de Satisfacción al Cierre de Ticket            | 9               |
    | 6    | QA Mobile, Validación Funcional y Corrección            | 15              |
    | 7    | Preparación de Release y Distribución                   | 3               |
    | **TOTAL** | **Esfuerzo total de recurso único**                | **82 días**     |

    **Semanas de esfuerzo real** = 82 días ÷ 5.5 días/semana = **≈ 15 semanas**

    ---

    ### 4.2 Cronograma Detallado por Sprint

    La semana laboral base se compone de Lunes a Viernes (5.0 días) + Sábado (0.5 días) = **5.5 días de capacidad por semana**. Un sprint de 2 semanas = **11 días de capacidad**.

    Fecha de inicio del plan: **2026-07-08 (Miércoles)**

    | Sprint | Período Aproximado                  | Capacidad | Tareas Incluidas                                                | Días Consumidos | Fase Completada |
    |--------|-------------------------------------|-----------|------------------------------------------------------------------|-----------------|-----------------|
    | S-01   | 2026-07-08 → 2026-07-22            | 11 días   | T0.1, T0.2, T0.3, T0.4, T0.5, T0.6, T0.7 (8d) + T1.1, T1.2, T1.3 (3d) | 11 | Fase 0, Fase 1 |
    | S-02   | 2026-07-23 → 2026-08-05            | 11 días   | T2.1, T2.2, T2.3, T2.4, T2.5 (10d) + T2.6 inicio (1d)         | 11              | —               |
    | S-03   | 2026-08-06 → 2026-08-19            | 11 días   | T2.6 fin (1d) + T2.7, T2.8, T2.9 (7d) + T3.1, T3.2, T3.3 inicio (3d) | 11 | Fase 2        |
    | S-04   | 2026-08-20 → 2026-09-02            | 11 días   | T3.3 fin (1d) + T3.4, T3.5, T3.6 (3d) + T4.1, T4.2, T4.3, T4.4 (7d) | 11 | Fase 3       |
    | S-05   | 2026-09-03 → 2026-09-16            | 11 días   | T4.5, T4.6, T4.7, T4.8, T4.9, T4.10, T4.11 (11d)              | 11              | —               |
    | S-06   | 2026-09-17 → 2026-09-30            | 11 días   | T4.12 (2d) + T5.1, T5.2, T5.3, T5.4, T5.5, T5.6, T5.7, T5.8 (9d) | 11 | Fase 4, Fase 5 |
    | S-07   | 2026-10-01 → 2026-10-14            | 11 días   | T6.1, T6.2, T6.3, T6.4, T6.5 (12d) → ajustado en días hábiles  | 11              | —               |
    | S-08   | 2026-10-15 → 2026-10-23            | ~6 días   | T6.6, T6.7 (3d) + T7.1, T7.2, T7.3 (3d)                       | 6               | Fase 6, Fase 7  |

    **Fecha de cierre estimada del plan: ~2026-10-23** (sujeto a disponibilidad de la conexión Mac Build Host y tiempos de revisión de tiendas).

    ---

    ### 4.3 Distribución de Esfuerzo por Categoría

    | Categoría                             | Días | Porcentaje |
    |---------------------------------------|------|------------|
    | Arquitectura y fundación              | 8    | 9.8%       |
    | Funcionalidades de presentación (UI)  | 30   | 36.6%      |
    | Integraciones de plataforma (Push, descarga, SecureStorage) | 12 | 14.6% |
    | Lógica de negocio y ViewModels        | 17   | 20.7%      |
    | QA mobile y corrección de defectos    | 15   | 18.3%      |

    ---

    ## 5. Matriz de Riesgos y Gestión de Stoppers (.NET MAUI Focus)

    ### R-01 — Inestabilidad o Pérdida de Conexión con el Mac Build Host (Pair to Mac)

    | Atributo               | Detalle                                                                   |
    |------------------------|---------------------------------------------------------------------------|
    | **Impacto**            | **ALTO**                                                                  |
    | **Probabilidad**       | Media-Alta (frecuente en entornos Windows-Mac heterogéneos)               |
    | **Fases afectadas**    | T4.1 (APNs), T7.1 (firma de Release iOS), T7.2 (TestFlight), toda prueba en iOS Simulator |
    | **Síntomas**           | Visual Studio pierde la conexión SSH con el Mac; el proceso `mlaunch` se interrumpe; error `Could not find a valid Xcode installation`; el build agent queda en estado colgado

sin retornar error. |
| **Impacto en cronograma** | Cada evento de desconexión puede consumir entre 1 y 4 horas de diagnóstico y reconexión. Una sesión de firma de código interrumpida a mitad puede requerir revocar y
regenerar el certificado en Apple Developer Portal. |
| **Estrategia de mitigación** | (1) Mantener el Mac Build Host en una dirección IP estática o nombre DNS resolvible y no compartido. (2) Verificar la versión de Xcode instalada en el Mac es compatible
con la versión de .NET MAUI workload antes de cada tarea de iOS. (3) Mantener un `Makefile` o script de reconexión documentado. (4) Para builds de CI/CD, usar un agente macOS en la nube (GitHub Actions
`macos-latest` o Azure DevOps macOS pool) como contingencia cuando el Mac Build Host local no responde. (5) Reservar toda tarea que requiera iOS para el inicio de la jornada (menor probabilidad de
acumulación de problemas de sesión SSH). |
| **Plan de contingencia** | Si la pérdida de conexión supera las 4 horas de diagnóstico sin resolución: posponer la tarea iOS afectada al día siguiente y avanzar en tareas puramente Android o de lógica
compartida. Documentar el bloqueo como impedimento formal en el backlog. |

    ---

    ### R-02 — Errores de Linker / Trimming o AOT en Build Release

    | Atributo               | Detalle                                                                   |
    |------------------------|---------------------------------------------------------------------------|
    | **Impacto**            | **ALTO**                                                                  |
    | **Probabilidad**       | Alta (casi inevitable en proyectos .NET MAUI con paquetes NuGet de terceros y Reflection intensiva) |
    | **Fases afectadas**    | T7.1 (primer build Release), potencialmente T6.1 si el QA se hace con build Release |
    | **Síntomas en iOS**    | `MissingMethodException`, `TypeLoadException` o crashes silenciosos en runtime de la IPA firmada; el Linker elimina tipos o métodos accedidos únicamente por Reflection

(System.Text.Json source generators, CommunityToolkit.Mvvm source generators, Firebase SDKs). |
| **Síntomas en Android**| R8/ProGuard elimina clases referenciadas solo por reflection; `ClassNotFoundException` en runtime; notificaciones push silenciosas porque la clase handler fue eliminada. |
| **Impacto en cronograma** | Un error de Linker complejo puede requerir entre medio día y 2 días de diagnóstico, especialmente cuando el stack trace no identifica claramente el tipo eliminado. |
| **Estrategia de mitigación** | (1) Ejecutar el primer build Release en T7.1 con `--verbosity diagnostic` para obtener el log completo del Linker. (2) Activar `System.Text.Json` source generators desde
el inicio del proyecto (Fase 0) para evitar dependencia de Reflection en deserialización. (3) Mantener un `TrimmerRootDescriptor.xml` documentado que preserve los tipos críticos. (4) Para Firebase en
Android, incluir el archivo `proguard-rules.pro` recomendado por Google en la documentación del SDK. (5) Ejecutar una build Release de smoke en cada tarea de integración de paquete NuGet nuevo (no esperar
hasta T7.1 para el primer Release build). |
| **Plan de contingencia** | Si un error de Linker no puede resolverse en 4 horas: deshabilitar el trimming del paquete afectado con `<TrimmerRootAssembly Include="NombrePaquete" />` como solución
temporal mientras se investiga la causa raíz. Documentar el impacto en el tamaño del binario (el binario sin trimming puede ser entre 15-30 MB más grande). |

    ---

    ### R-03 — Conflictos de Dependencias NuGet en .csproj Multitargeting

    | Atributo               | Detalle                                                                   |
    |------------------------|---------------------------------------------------------------------------|
    | **Impacto**            | **MEDIO**                                                                 |
    | **Probabilidad**       | Media                                                                     |
    | **Fases afectadas**    | T0.1 (setup inicial), cualquier tarea que añada un paquete NuGet nuevo    |
    | **Síntomas**           | Errores `NU1608` (versión de paquete fuera del rango requerido por dependencia transitiva), `NU1202` (paquete no compatible con el target framework `net9.0-ios`/`net9.0-

android`), actualizaciones de .NET Workloads que cambian las versiones de `Microsoft.Maui._`y rompen la compatibilidad con`CommunityToolkit.Maui`o`Plugin.Firebase`. |
    | **Impacto en cronograma** | Un conflicto de versiones puede tomar entre 30 minutos y 1 día en diagnosticar y resolver, dependiendo de la profundidad del gráfico de dependencias transitivas. |
    | **Estrategia de mitigación** | (1) Fijar las versiones exactas de todos los paquetes NuGet en `Directory.Packages.props` (Central Package Management) y no usar rangos de versión (`_`o`[x,y)`  flotantes). (2) Ejecutar`dotnet workload update`solo deliberadamente y nunca en medio de un sprint activo, sino al inicio de un sprint nuevo con tiempo reservado para validar la compatibilidad. (3)
  Mantener un`global.json`con la versión del SDK de .NET fijada para evitar actualizaciones automáticas del SDK que cambien la versión del workload. (4) Antes de agregar cualquier paquete nuevo, verificar
  su compatibilidad con`net9.0-ios`y`net9.0-android`en NuGet.org (pestaña "Frameworks"). |
    | **Plan de contingencia** | Si una actualización de workload rompe la compatibilidad: revertir con`dotnet workload restore`a la versión anterior documentada en el`Directory.Packages.props`. Si no es
posible revertir: evaluar la posibilidad de reemplazar el paquete conflictivo por una implementación custom o un paquete alternativo compatible. |

    ---

    ### R-04 — Tiempos de Revisión y Posibles Rechazos en App Store / Google Play

    | Atributo               | Detalle                                                                   |
    |------------------------|---------------------------------------------------------------------------|
    | **Impacto**            | **ALTO**                                                                  |
    | **Probabilidad**       | Media (especialmente para actualizaciones que añaden uso de APIs de permisos sensibles) |
    | **Fases afectadas**    | T7.2, T7.3 (fase final de distribución)                                   |
    | **Síntomas**           | Apple App Store: tiempo de revisión típico de 24-48 horas, pero puede extenderse a 1-2 semanas si el equipo de revisión solicita aclaraciones adicionales sobre el uso de

permisos (notificaciones push, acceso a SecureStorage, exportación de archivos). Google Play: tiempos de revisión entre 1-7 días para nuevas funcionalidades. Rechazo por falta de `PrivacyManifest` en iOS
o por declaraciones de permisos insuficientes en Google Play. |
| **Impacto en cronograma** | Un rechazo de App Store puede agregar entre 3 y 10 días adicionales al cronograma (tiempo de corrección + nuevo ciclo de revisión). Sin DevOps dedicado, la comunicación con
el equipo de revisión de Apple recae completamente en el desarrollador en solitario. |
| **Estrategia de mitigación** | (1) Completar el `PrivacyManifest.xcprivacy` desde la Fase 0 con todas las APIs de sistema utilizadas (notificaciones push, acceso a archivos, identificadores de red),
no en T7.3. (2) Revisar las Apple App Store Review Guidelines actualizadas al momento de T7.3, prestando especial atención a las secciones de notificaciones y privacidad. (3) Utilizar TestFlight como
canal de distribución interna durante el QA (T6.1-T6.7) para ganar tiempo de revisión de Apple en paralelo con el desarrollo. (4) Enviar la versión a revisión de Apple con al menos 10 días hábiles de
margen respecto a la fecha de entrega comprometida. (5) Para Google Play, enviar primero a Internal Track (revisión inmediata), luego a Closed Testing y finalmente a producción, en lugar de enviarlo
directamente a producción. |
| **Plan de contingencia** | En caso de rechazo por un problema identificable y correctable en menos de 1 día de trabajo (ej. falta de declaración de privacidad): corregir y re-enviar inmediatamente. En
caso de rechazo por un problema que requiere cambios de funcionalidad: escalar a Product Owner para definir si se simplifica la funcionalidad o se acepta el retraso en el cronograma. |

    ---

    ### Resumen Ejecutivo de la Matriz de Riesgos

    | ID   | Riesgo                                        | Impacto | Probabilidad | Tiempo en riesgo estimado |
    |------|-----------------------------------------------|---------|--------------|--------------------------|
    | R-01 | Pérdida de conexión Mac Build Host            | Alto    | Media-Alta   | 0.5 – 4 días acumulados  |
    | R-02 | Errores de Linker/Trimming en Release         | Alto    | Alta         | 0.5 – 2 días             |
    | R-03 | Conflictos de dependencias NuGet              | Medio   | Media        | 0.5 – 1 día por evento   |
    | R-04 | Rechazos de tiendas (App Store / Google Play) | Alto    | Media        | 3 – 10 días adicionales  |

    > El cronograma de 82 días presentado en la Sección 4 incorpora el redondeo defensivo de tareas fraccionarias como amortiguador para los riesgos R-01, R-02 y R-03. El riesgo R-04 (rechazos de tiendas)

es el único que puede superar el margen defensivo integrado y debe ser gestionado de forma proactiva con los plazos de envío anticipados descritos en su estrategia de mitigación.

    ---

    ## 6. Glosario Técnico de Referencia

    | Término                         | Definición en el contexto de este plan                                       |
    |---------------------------------|------------------------------------------------------------------------------|
    | AOT (Ahead-of-Time Compilation) | Compilación anticipada del código IL a código nativo antes de la ejecución, requerida para iOS. Elimina la compilación JIT en tiempo de ejecución. |
    | APNs (Apple Push Notification service) | Servicio de Apple para el envío de notificaciones push a dispositivos iOS/macOS/watchOS. Requiere certificados específicos de desarrollo y producción. |
    | AsyncRelayCommand               | Implementación de `ICommand` de CommunityToolkit.Mvvm que envuelve métodos asincrónicos con soporte de cancelación y gestión de concurrencia. |
    | CommunityToolkit.Mvvm           | Biblioteca de código abierto de Microsoft que provee los building blocks del patrón MVVM para .NET: `ObservableObject`, `RelayCommand`, `AsyncRelayCommand`,

`ObservableProperty`, `IMessenger`. |
| Deep Work | Tiempo de concentración cognitiva intensa sin interrupciones, durante el cual se produce el trabajo de desarrollo lógico complejo. Limitado a 4-5 horas efectivas por
jornada de 8 horas. |
| FCM (Firebase Cloud Messaging) | Servicio de Google para el envío de notificaciones push a dispositivos Android y cross-platform. |
| HttpClientFactory | Patrón de .NET para la creación y gestión del ciclo de vida de instancias `HttpClient`, evitando el agotamiento de sockets (socket exhaustion). |
| IDispatcherTimer | Interfaz de .NET MAUI para timers que se ejecutan en el UI thread, requeridos para actualizar propiedades observables desde un contexto de timer sin causar cross-
thread exceptions. |
| Linker / Trimmer | Herramienta de .NET que analiza el gráfico de dependencias en tiempo de compilación y elimina el código IL no referenciado, reduciendo el tamaño del binario. Puede
eliminar código accedido solo por Reflection si no está explícitamente preservado. |
| NSUrlSessionHandler | Handler nativo de iOS para `HttpClient` que delega las operaciones de red a la capa NSURLSession del sistema operativo de Apple, garantizando el cumplimiento de App
Transport Security (ATS) y el soporte de HTTP/2. |
| Pair to Mac | Función de Visual Studio para Windows que establece una conexión SSH con un equipo macOS para compilar, desplegar y depurar proyectos iOS desde un entorno Windows. |
| PrivacyManifest | Archivo `PrivacyManifest.xcprivacy` requerido por Apple desde 2024 en todas las apps de iOS que declaren el uso de APIs que acceden a datos sensibles o información
del sistema. |
| Polly | Biblioteca de resiliencia para .NET que implementa patrones como Retry, Circuit Breaker, Timeout y Fallback para operaciones de red. |
| SecureStorage | API de .NET MAUI que provee almacenamiento cifrado de pares clave-valor: Keychain en iOS, Android Keystore en Android. |
| Shell Navigation | Mecanismo de navegación jerárquica de .NET MAUI que provee enrutamiento basado en URI, tabs, flyout y routing registrado con `Routing.RegisterRoute`. |
| Tiempo de Enfoque Efectivo | Ver "Deep Work". Sinónimo utilizado en el contexto de la planificación de capacidad de este documento. |
| TrimmerRootDescriptor | Archivo XML que instruye al Linker de .NET a preservar tipos, métodos o ensamblados específicos del proceso de trimming. |

    ---

    *Fin del documento — Plan de Trabajo InnovApp (.NET MAUI) — Recurso Único*
    *Versión 1.0 — 2026-07-08*
    ──────
