# Requerimientos Funcionales — Folio Único de Atención + Reestructura de Descripciones en Autorizaciones

| Campo       | Valor                                                            |
|-------------|-------------------------------------------------------------------|
| Versión     | 1.0                                                                |
| Fecha       | 2026-07-07                                                         |
| Estado      | Definición                                                         |
| Módulo      | Innovación & Negocios — Cómputo / Gestión de Proyectos             |
| Autor       | Análisis de Negocio                                                |

---

## 1. Propósito del documento

Este documento describe un único requerimiento funcional:

- **RF-01 — Folio Único de Atención + Reestructura de Descripciones en Autorizaciones**, que garantiza que el folio de la petición del cliente (Folio Único de Atención) sea visible durante todo el ciclo de vida del Ticket o la Solicitud de Servicio derivada, y que sustituye en pantalla el folio interno mostrado hoy en las Autorizaciones Digitales (InnovApp) y en la Autorización Genérica (Business Suite) por ese mismo Folio Único de Atención.

El objetivo es que cualquier persona del negocio pueda entender, sin necesidad de consultar otro documento, qué es el Folio Único de Atención, en qué pantallas y listados debe mostrarse, y cómo cambia la forma en que se muestra el folio dentro de las autorizaciones.

## 2. Alcance del documento

**Incluye:**
- La definición del Folio Único de Atención y su relación con el folio propio del Ticket y de la Solicitud de Servicio.
- Las pantallas y listados donde debe mostrarse el Folio Único de Atención (Monitor CAU, listado de Tickets, listado de Solicitudes de Servicio, Atención de Tickets en InnovApp).
- La sustitución en pantalla del folio interno de las Autorizaciones Digitales (InnovApp) y de la Autorización Genérica (Business Suite) por el Folio Único de Atención, y el listado de tipos de autorización alcanzados por esta sustitución.
- La adecuación de los reportes y formatos de Solicitud de Servicio, Diagnóstico y Solicitud de Acceso para incorporar el Folio Único de Atención.
- Las reglas de negocio y los Criterios de Aceptación asociados a este requerimiento.

**No incluye:**
- El flujo completo de estados de la petición del cliente, el Ticket y la Solicitud de Servicio (variantes Proyecto y Equipo de Cómputo); este documento únicamente referencia dicho flujo como el mecanismo ya existente que clasifica la petición.
- El diseño visual exacto (mockups, paleta de colores, tipografía) de las pantallas donde se muestra el Folio Único de Atención.
- La generación de folios (numeradores) de la petición del cliente, el Ticket, la Solicitud de Servicio y la Autorización Genérica; este documento no modifica cómo se generan, únicamente qué folio se muestra al usuario en cada pantalla.
- El mecanismo general de notificaciones del sistema; no se referencia en este requerimiento.

## 3. Entidades y conceptos a los que aplica

Para que este documento se entienda sin depender de otros, se definen los siguientes conceptos:

- **Petición del cliente**: registro que crea el usuario al solicitar un servicio (ServicioCliente); según su clasificación deriva en un Ticket o en una Solicitud de Servicio.
- **Folio Único de Atención**: folio generado al registrar la petición del cliente (ServicioCliente); es el mismo folio que el usuario que reporta ya visualiza hoy en "Mis Tickets" al registrar su ticket de servicio, y se mantiene sin cambios durante todo el ciclo de vida de la petición, incluyendo su clasificación como Ticket o Solicitud de Servicio y cualquier autorización digital generada a lo largo de dicho flujo.
- **Ticket** y **Solicitud de Servicio** (variantes Proyecto y Equipo de Cómputo): entidades derivadas de la petición del cliente; cada una conserva su propio folio (por ejemplo, formato serie + número), independiente del Folio Único de Atención.
- **Autorizaciones Digitales** (InnovApp) y **Autorización Genérica** (Business Suite): pantallas donde se autorizan los trámites derivados de un Ticket o Solicitud de Servicio; generan y muestran hoy su propio folio interno, independiente del folio del documento que originó la autorización.

Este documento no requiere conocer el detalle completo del flujo de estados de cada entidad; únicamente que la petición del cliente deriva en un Ticket o Solicitud de Servicio, y que este proceso puede generar autorizaciones digitales.

## 4. Índice de requerimientos

| RF | Título | Sistema | Aplica a |
|----|--------|---------|----------|
| [RF-01](#rf-01--folio-único-de-atención--reestructura-de-descripciones-en-autorizaciones) | Folio Único de Atención + Reestructura de Descripciones en Autorizaciones | InnovApp, Business Suite | Transversal |

---
---

# RF-01 — Folio Único de Atención + Reestructura de Descripciones en Autorizaciones

| Campo          | Valor              |
|----------------|---------------------|
| Prioridad      | Alta                 |
| Estado         | Definición           |
| Dependencias   | Ninguna               |

## Objetivo

Garantizar que el folio de la petición del cliente (ServicioCliente) — el Folio Único de Atención, el mismo folio que el usuario ya ve hoy en "Mis Tickets" al registrar su ticket de servicio — sea visible para todos los usuarios durante todo el ciclo de vida del Ticket o la Solicitud de Servicio derivada, y sustituir en pantalla el folio propio que hoy se muestra en las autorizaciones (Autorizaciones Digitales en InnovApp y Autorización Genérica en Business Suite) por dicho Folio Único de Atención.

## Descripción

Actualmente, el Ticket y la Solicitud de Servicio ya conservan su propio folio (por ejemplo, formato serie + número) y ya registran la relación con el Folio Único de Atención de la petición del cliente que los originó (ServicioCliente); este RF no cambia esa relación de datos, ya existente, sino que asegura que ambos folios se muestren de forma visible en las pantallas y listados indicados en este RF.

Por otro lado, la Autorización Genérica (Business Suite) y las Autorizaciones Digitales (InnovApp) generan y muestran hoy su propio folio interno, independiente del folio del documento (Ticket, Solicitud de Servicio o petición) que originó la autorización. Este RF sustituye, únicamente en pantalla, ese folio interno por el Folio Único de Atención, para los tipos de autorización listados más abajo.

El Folio Único de Atención es, específicamente, el folio que el usuario que reporta ya visualiza hoy en "Mis Tickets" al registrar su ticket de servicio — no un folio nuevo ni adicional. Este mismo valor debe mantenerse sin cambios durante todo el flujo posterior de la petición: su clasificación como Ticket o Solicitud de Servicio, y cualquier autorización digital que se genere a lo largo de dicho flujo (US-1.2).

### Alcance de pantallas

**InnovApp**
- **Autorizaciones Digitales:** el detalle de una autorización debe mostrar el Folio Único de Atención una sola vez, en la parte superior de la pantalla; debe eliminarse de las descripciones donde se muestra actualmente embebido en el texto.
- **Atención de Tickets:** debe mostrar el Folio Único de Atención de forma visible.

**Business Suite**
- **Monitor CAU** (`CAUListComponent.razor`): el listado debe incluir una columna "Folio" con el Folio Único de Atención de cada petición.
- **Tickets** (`TicketComputo`): el listado principal debe mostrar tanto el folio propio del Ticket como el Folio Único de Atención de la petición que lo originó.
- **Solicitudes de Servicio** (`SolicitudServicio`): el listado principal debe mostrar tanto el folio propio de la Solicitud como el Folio Único de Atención de la petición que la originó.
- **Autorización Genérica** (`AutorizacionGenerica`): el campo "Folio" debe mostrar el Folio Único de Atención del documento que originó la autorización, en lugar del folio interno de la autorización. El folio interno se conserva a nivel de dato (no se elimina de la base de datos ni de integraciones existentes), pero deja de mostrarse al usuario.

### Tipos de autorización alcanzados por la sustitución de folio

- Autorización de compra
- Entrega de Almacén - Proyecto
- Solicitud Nuevo Proyecto
- Solicitud Equipo de Cómputo
- Solicitud de Acceso - Permisos
- Responsiva de Resguardo en Sitio
- Solicitud de Préstamo de Equipo
- Sustitución de Infraestructura
- Múltiple Asignación de PC/Laptop

### Reportes y formatos alcanzados

Adicionalmente, deben adecuarse para incorporar el Folio Único de Atención, sin eliminar su folio propio:
- Solicitud de Servicio
- Diagnóstico
- Solicitud de Acceso

---

## US-1.1

Como usuario del sistema, quiero identificar el Folio Único de Atención de una petición sin importar si fue clasificada como Ticket o Solicitud de Servicio, para dar seguimiento a un mismo caso sin confundirlo con el folio interno de cada proceso.

### Reglas de negocio

**RN-1.1** El Folio Único de Atención corresponde al folio generado al registrar la petición del cliente (ServicioCliente) y no cambia durante todo su ciclo de vida, incluyendo su conversión a Ticket o Solicitud de Servicio.

**RN-1.2** El Ticket y la Solicitud de Servicio conservan su propio folio; este RF no lo elimina ni lo reemplaza, únicamente exige que se complemente con la visibilidad obligatoria del Folio Único de Atención de la petición que lo originó, en las pantallas y listados señalados en este RF.

**RN-1.3** El Folio Único de Atención mostrado en cualquier pantalla o listado de este RF es el mismo folio que el usuario que reporta ya visualiza en "Mis Tickets" al registrar su ticket de servicio; no se genera ni se muestra un folio distinto para ese mismo propósito en ninguna otra pantalla.

**RN-1.4** El Folio Único de Atención debe mantenerse sin cambios durante todo el flujo posterior de la petición — su clasificación como Ticket o Solicitud de Servicio — y durante cualquier autorización digital generada a lo largo de dicho flujo (US-1.2).

**RN-1.5** Los reportes y formatos de Solicitud de Servicio, Diagnóstico y Solicitud de Acceso deben incorporar el Folio Único de Atención de la petición relacionada, adicional al folio propio que ya muestran.

### Criterios de Aceptación

**CA-1.1.1 — Visibilidad en el listado de Tickets**
Dado un Ticket generado a partir de una petición del cliente
Cuando el usuario consulta el listado principal de Tickets en Business Suite
Entonces se muestran tanto el folio propio del Ticket como el Folio Único de Atención de la petición que lo originó.

**CA-1.1.2 — Visibilidad en el listado de Solicitudes de Servicio**
Dado una Solicitud de Servicio generada a partir de una petición del cliente
Cuando el usuario consulta el listado principal de Solicitudes de Servicio en Business Suite
Entonces se muestran tanto el folio propio de la Solicitud como el Folio Único de Atención de la petición que la originó.

**CA-1.1.3 — Visibilidad en Monitor CAU**
Dado que existen peticiones registradas
Cuando el usuario consulta el listado del Monitor CAU
Entonces la columna "Folio" muestra el Folio Único de Atención de cada petición.

**CA-1.1.4 — Visibilidad en InnovApp**
Dado un Ticket o Solicitud de Servicio consultado desde InnovApp (Atención de Tickets)
Cuando el usuario visualiza el detalle
Entonces el Folio Único de Atención se muestra de forma visible.

**CA-1.1.5 — Visibilidad en reportes y formatos**
Dado un reporte o formato de Solicitud de Servicio, Diagnóstico o Solicitud de Acceso
Cuando el usuario lo consulta
Entonces se muestra también el Folio Único de Atención de la petición relacionada, adicional al folio propio que ya muestra.

---

## US-1.2

Como autorizador, quiero ver un único folio en la pantalla de autorización — el de la petición que originó el trámite —, para no confundirlo con el folio interno de la autorización ni verlo repetido dentro de la descripción.

### Reglas de negocio

**RN-1.5** El folio interno de la autorización (Autorizaciones Digitales en InnovApp, Autorización Genérica en Business Suite) deja de mostrarse al usuario; se conserva únicamente a nivel de dato.

**RN-1.6** En InnovApp, el Folio Único de Atención se muestra una sola vez, en la parte superior de la pantalla de detalle de la autorización.

**RN-1.7** En InnovApp, el Folio Único de Atención se elimina de las descripciones de la autorización donde hoy se muestra embebido en el texto.

**RN-1.8** En Business Suite, el campo "Folio" de la Autorización Genérica muestra el Folio Único de Atención del documento origen.

**RN-1.9** Esta sustitución aplica únicamente a las autorizaciones generadas a partir de los tipos de autorización listados en la sección "Tipos de autorización alcanzados por la sustitución de folio".

### Criterios de Aceptación

**CA-1.2.1 — Folio único en encabezado (InnovApp)**
Dado que el usuario abre el detalle de una autorización digital en InnovApp, de un tipo alcanzado por este RF
Cuando visualiza la pantalla
Entonces el Folio Único de Atención se muestra una sola vez, en la parte superior de la pantalla.

**CA-1.2.2 — Eliminación del folio de la descripción (InnovApp)**
Dado el mismo detalle de autorización
Cuando el usuario revisa el texto de la descripción
Entonces el folio ya no aparece repetido dentro de la descripción.

**CA-1.2.3 — Folio único en el campo "Folio" (Business Suite)**
Dado que el usuario consulta una Autorización Genérica en Business Suite, de un tipo alcanzado por este RF
Cuando visualiza el campo "Folio"
Entonces el valor mostrado corresponde al Folio Único de Atención del documento que originó la autorización, no al folio interno de la autorización.

**CA-1.2.4 — Persistencia del folio interno**
Dado que una Autorización Genérica ya tiene folio interno generado
Cuando se aplica este RF
Entonces el folio interno se conserva en el dato, sin eliminarse de la base de datos, aunque deje de mostrarse al usuario.

**CA-1.2.5 — Alcance por tipo de autorización**
Dado un tipo de autorización no incluido en la lista de "Tipos de autorización alcanzados"
Cuando el usuario consulta su detalle
Entonces el comportamiento de folio se mantiene sin cambios respecto al actual (fuera de alcance de este RF).

---

**Regla transversal:**
Este RF no modifica la generación de folios ya vigente (numeradores de la petición del cliente, del Ticket, de la Solicitud de Servicio y de la Autorización Genérica); únicamente redefine qué folio se muestra al usuario en cada pantalla, priorizando siempre el Folio Único de Atención de la petición del cliente sobre el folio interno de trámites derivados.
