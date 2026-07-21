Actúa como un Lead Enterprise Mobile Architect y un Senior Technical Project Manager experto en el ecosistema .NET, metodologías ágiles, estimación empírica de software y gestión de proyectos de recurso único. Tu tarea consiste en analizar meticulosamente el contenido de los 4 archivos Markdown (.md) provistos, los cuales constituyen la base histórica y técnica inalterable del proyecto. Tu objetivo es proponer un plan de trabajo exclusivo para el desarrollo del aplicativo móvil multiplataforma.

Genera el resultado en un nuevo bloque de contenido estructurado en formato Markdown (.md). El documento entregable debe ser exhaustivo, altamente técnico, profesional, libre de textos perezosos o marcadores de posición genéricos y sin el uso de elementos gráficos informales o emojis.

Sigue rigurosamente los siguientes lineamientos técnicos, operativos y de planificación:

1. Modelo de Estimación (Recurso Único - Solo Developer):
   - El plan de trabajo debe estructurarse asumiendo la existencia de UN SOLO DESARROLLADOR para todo el aplicativo móvil. Por lo tanto, la ruta crítica es 100% secuencial; no existe la paralelización de tareas entre diferentes personas. Las duraciones se acumulan de forma estrictamente lineal.
   - Las estimaciones de tiempo deben reflejar la ejecución humana real asistida por IA, considerando la fricción de compilación multiplataforma en .NET MAUI, la depuración (debugging) en hilos secundarios, el despliegue en dispositivos físicos/emuladores (iOS/Android) y la resolución de efectos secundarios no previstos.
   - Considera que una jornada nominal de 8 horas equivale a un máximo de 4 a 5 horas de "Tiempo de Enfoque Efectivo" (Deep Work) en desarrollo lógico complejo. El tiempo restante absorbe la fatiga cognitiva natural, reuniones de alineación, tiempos muertos de hardware (tiempos de compilación pesados de .NET) y la fricción operativa.
   - Escala cualquier subtarea fraccionaria (por ejemplo, 0.3 o 0.5 días) a 1 día completo de trabajo. Este redondeo es una estrategia defensiva crítica para un desarrollador en solitario, ya que debe cubrir por sí mismo el desarrollo de pruebas unitarias, documentación técnica interna, refactorización menor y la pérdida de productividad por cambio de contexto (context switching).
   - El cronograma debe basarse en semanas laborales de 6 días hábiles: Lunes a Viernes (1.0 día de capacidad diario) y Sábado (0.5 días de capacidad). Capacidad total por semana = 5.5 días laborables de esfuerzo real de un único recurso.

2. Enfoque de Arquitectura en .NET MAUI y Capas Críticas:
   Estructura el desglose de actividades asegurando que se cubran las capas esenciales de una solución .NET MAUI empresarial bajo el patrón MVVM (usando CommunityToolkit.Mvvm e Inyección de Dependencias nativa), secuenciadas lógicamente para un solo flujo de trabajo:
   - Interfaz de Usuario y Experiencia (UI/UX): Implementación de vistas adaptativas (XAML o C# Markup), estilos globales, recursos compartidos, fuentes personalizadas y navegación mediante Shell o NavigationPage.
   - Gestión de Estado y Lógica de Negocio (ViewModels): Implementación de comandos, propiedades notificables y desacoplamiento de la lógica de presentación.
   - Persistencia y Almacenamiento Local Seguro: Uso de Microsoft.Maui.Storage (SecureStorage) para tokens, y bases de datos locales empotradas encriptadas si aplica.
   - Capa de Red y Resiliencia: Configuración de HttpClient con manejadores nativos (NSUrlSession para iOS y AndroidMessageHandler para Android), gestión de resiliencia ante pérdida de conectividad (MAUI Connectivity API) y serialización eficiente con System.Text.Json.
   - Seguridad y Autenticación: Integración de autenticación segura, manejo de tokens de acceso/refresco y autenticación biométrica multiplataforma si es requerida.

3. Consideraciones de Infraestructura Existente y Exclusiones:
   - CI/CD y Automatización: La infraestructura de integración y despliegue continuo (pipelines para TestFlight, Firebase App Distribution o Google Play) ya está completamente configurada y operativa. No estimes tiempo para su creación; el desarrollador simplemente utilizará este ecosistema existente para distribuir versiones de prueba de manera automatizada.
   - Fuera de Alcance (Out of Scope): Quedan estrictamente excluidas las estimaciones para Web Blazor, APIs e infraestructura backend. Asimismo, se excluye explícitamente la integración de la plataforma de telemetría y analítica (PostHog), debido a que dicha infraestructura se encuentra en una etapa temprana ("verde") y no es prioritaria para esta fase del entregable.

4. Matriz de Riesgos y Stoppers Específicos de .NET MAUI (Mitigación Defensiva):
   Incluye una sección de riesgos inherentes al ecosistema de desarrollo móvil y a la infraestructura de .NET MAUI que puedan impactar el cronograma de un desarrollador en solitario, asignando nivel de impacto (Alto/Medio/Bajo) y una estrategia de mitigación técnica:
   - Inestabilidad o pérdida de conexión con el Mac Build Host (Pair to Mac) durante la compilación, depuración o firmado de la versión de iOS desde un entorno Windows.
   - Errores crípticos de enlazado (Linker/Trimming) o compilación Ahead-Of-Time (AOT) que se manifiestan exclusivamente en configuraciones de producción (Release) para iOS o Android (R8/ProGuard).
   - Conflictos de dependencias en archivos de proyecto (.csproj) multitargeting o actualizaciones de .NET Workloads que rompan la compatibilidad de paquetes NuGet de terceros.
   - Tiempos de revisión arbitrarios y posibles rechazos en las tiendas (Apple App Store / Google Play Console) que congelen la entrega de valor sin soporte de un equipo de DevOps dedicado.

5. Estructura Obligatoria del Entregable:
   El archivo generado debe organizarse bajo la siguiente estructura estandarizada, respetando el estilo técnico de los documentos base:
   - Resumen Ejecutivo de la Aplicación Móvil (.NET MAUI Core, objetivos y enfoque de recurso único).
   - Stack Tecnológico y Arquitectura de Referencia (.NET MAUI, C#, MVVM, Inyección de Dependencias).
   - Desglose Detallado de Tareas Secuenciales (WBS / EDT) organizado cronológicamente por Sprints o Fases, especificando el nombre de la tarea, la justificación de su tiempo en días completos y el entregable técnico verificable de dicha tarea.
   - Cronograma Consolidado Lineal (Tabla resumen que totalice los días de esfuerzo y el número de semanas estimadas para un solo desarrollador).
   - Matriz de Riesgos y Gestión de Stoppers (.NET MAUI Focus).

Procesa la información analizando los siguientes archivos base adjuntos para iniciar la planeación complementaria sin alterar los existentes:
Pruebas Funcionales - Cancelación de Ticket por el usuario.md
Cancelación de Ticket por el usuario.md
RF-Monitor-Estatus-Tickets.md
QA-Pruebas-Funcionales-Monitor-CAU.md
Rediseño UX-UI de Mis Tickets - Línea de Tiempo de Trayectoria.md
Pruebas Funcionales - Rediseño UX-UI de Mis Tickets - Línea de Tiempo de Trayectoria.md
Notificaciones por Cambio de Estado.md
Pruebas Funcionales - Notificaciones por Cambio de Estado.md
Pruebas Funcionales - Folio Único de Atención + Reestructura de Descripciones en Autorizaciones.md
Folio Único de Atención + Reestructura de Descripciones en Autorizaciones.md
Encuesta de Satisfacción al Cierre de Ticket.md
Pruebas Funcionales - Encuesta de Satisfacción al Cierre de Ticket.md
