<p align="center">
  <img src="screenshots/logo-sigeru.svg" alt="SiGeRU" width="260">
</p>

<h3 align="center">Sistema de Gestión de Residuos Urbanos</h3>

<p align="center">
  Proyecto de Pasaje de Grado 2026 · Escuela Superior de Informática (ESI-Buceo, UTU) · Equipo <strong>BCC Code Corp.</strong><br>
  <strong>Calificación: 10/10</strong>
</p>

<p align="center">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white">
  <img alt="CSS3" src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript_(ES_modules)-F7DF1E?logo=javascript&logoColor=black">
  <img alt="Leaflet" src="https://img.shields.io/badge/Leaflet-199900?logo=leaflet&logoColor=white">
  <img alt="PHP 8" src="https://img.shields.io/badge/PHP_8-777BB4?logo=php&logoColor=white">
  <img alt="MySQL / MariaDB" src="https://img.shields.io/badge/MySQL_/_MariaDB-4479A1?logo=mysql&logoColor=white">
  <img alt="Postman" src="https://img.shields.io/badge/Postman-FF6C37?logo=postman&logoColor=white">
</p>

> 🔒 **Código privado, acceso a pedido.** Este repositorio es una vitrina del proyecto: muestra qué hace, cómo está construido y cómo se probó. El código fuente está en un repositorio privado por pedido de la institución. Si querés revisarlo (por ejemplo, en un proceso de selección), escribime y te doy acceso.

---

## English summary

**SiGeRU** is a web system for managing urban waste collection, built as the final degree project of the IT Technology high-school program at ESI-UTU (Uruguay), graded **10/10**. It covers containers, citizen incident reports on a map, collection crews, trucks, routes and schedules, recycling centers and landfills, plus an admin back office with dashboards and reports. Six user roles, three REST APIs (Collection, Management, Users) in **PHP 8 with MVC**, **MySQL/MariaDB via PDO**, and a **vanilla HTML/CSS/JS** front end with **Leaflet** maps. The API is covered by a **Postman collection (27/27 passing)** and an **end-to-end PHP integration script (81/81 HTTP checks passing)**. I was the **team coordinator**. Source code is private and available on request.

---

## Índice

- [Qué problema resuelve](#qué-problema-resuelve)
- [Capturas](#capturas)
- [Funcionalidades por rol](#funcionalidades-por-rol)
- [Arquitectura](#arquitectura)
- [Calidad y pruebas](#calidad-y-pruebas)
- [Seguridad](#seguridad)
- [Datos reales de Montevideo](#datos-reales-de-montevideo)
- [Mi rol en el equipo](#mi-rol-en-el-equipo)
- [Equipo](#equipo)
- [Acceso al código](#acceso-al-código)

---

## Qué problema resuelve

Contenedores desbordados sin aviso, cuadrillas sin rutas definidas, reclamos de vecinos que se pierden y datos que nunca llegan a un informe. **SiGeRU centraliza todo eso en un solo sistema**:

- los **vecinos** reportan incidencias de contenedores marcando el punto exacto en un mapa;
- la **administración** asigna cada incidencia a la cuadrilla y ruta que corresponde y sigue su estado;
- las **cuadrillas** (choferes y recolectores) ven lo que tienen asignado y registran lo que resuelven en el terreno;
- los **operarios** de centros de acopio y vertederos registran recepciones de residuos y la capacidad ocupada;
- todo termina en **reportes por período**, un **panel de control** y **notificaciones** automáticas.

## Capturas

> Las capturas son de una instalación local con los **datos de demostración** del proyecto (usuarios y estados simulados).

### Sitio público
![Portada del sitio público](screenshots/01-landing.png)

### Backoffice de administración

| Panel de control | Informe de incidencias |
|---|---|
| ![Panel de control del backoffice](screenshots/02-backoffice-dashboard.png) | ![Informe de incidencias filtrable por estado](screenshots/04-informe-incidencias.png) |
| **Rutas y calendario** | **Cuadrillas** (integrantes y camión) |
| ![Gestión de rutas y calendario](screenshots/05-rutas-calendario.png) | ![Armado de cuadrillas](screenshots/06-cuadrillas.png) |
| **Reportes por período** | |
| ![Reportes estadísticos por período](screenshots/07-reportes.png) | |

<!--
  CAPTURAS DEL MAPA (agregar cuando las tomes y borrar este comentario):

| Mapa general | Reportar incidencia en el mapa |
|---|---|
| ![Mapa con contenedores e incidencias](screenshots/03-mapa-contenedores.png) | ![Vecino eligiendo un contenedor en el mapa](screenshots/10-reportar-incidencia-mapa.png) |
-->

### Paneles por rol

| Vecino | Cuadrilla |
|---|---|
| ![Panel del vecino](screenshots/09-panel-vecino.png) | ![Panel de la cuadrilla](screenshots/11-panel-cuadrilla.png) |
| **Incidencias asignadas a la cuadrilla** | **Operario: recepción de residuos** |
| ![Incidencias asignadas a la cuadrilla](screenshots/12-incidencias-asignadas.png) | ![Recepción de residuos en un centro de acopio](screenshots/13-operario-capacidad.png) |

## Funcionalidades por rol

El sistema tiene **seis roles**: vecino, chofer, recolector, operario, administrador y la agrupación operativa de **cuadrilla**, que reúne choferes y recolectores.

| Rol | Qué puede hacer |
|---|---|
| **Vecino** | Registrarse (la cuenta queda pendiente de aprobación), reportar incidencias de contenedores eligiendo el punto en el mapa, seguir el estado de sus reportes, hacer reclamos sobre una incidencia propia y recibir avisos cuando se asigna o se resuelve. |
| **Chofer / Recolector (cuadrilla)** | Ver las incidencias y rutas asignadas a su cuadrilla, cambiar el estado de la cuadrilla (trabajando, inactiva, yendo a descarga), consultar su camión y marcar un reporte como falso, lo que penaliza al vecino que lo hizo. |
| **Operario** | Gestionar su centro de acopio o vertedero: capacidad ocupada, recepciones de residuos, maquinaria y reportes de su área. |
| **Administrador** | Backoffice completo: usuarios de todos los roles y solicitudes de registro, incidencias (asignar, resolver, revisar reportadas), rutas y calendario, contenedores, cuadrillas, camiones, centros de acopio y vertederos, usuarios penalizados, informes y estadísticas. |

Funciones transversales:

- **Mapa** (Leaflet + OpenStreetMap) con contenedores, incidencias y centros; búsqueda de direcciones con Nominatim y pin arrastrable para ajustar la ubicación.
- **Asignación automática** de cada incidencia nueva según la ruta a la que pertenece su contenedor.
- **Panel de control** con totales del sistema, estado de cada cuadrilla en tiempo real y el **top 5 de contenedores más desbordados del mes**.
- **Notificaciones**: alerta a los administradores por cada incidencia nueva, aviso al vecino al asignarse o resolverse, distinción leído/no leído.
- **Penalizaciones** por reportes falsos, escalonadas: 24 h, 72 h y luego permanente.
- **Bajas lógicas** que conservan el historial: usuarios, camiones, contenedores, centros y maquinaria no se borran, se desactivan con motivo.

## Arquitectura

```
 Interfaz          Interfaz          Interfaz
Recolectores       Vertederos         Usuarios
     │                  │                 │
     │ JSON             │ JSON            │ JSON
     ▼                  ▼                 ▼
 API Recolección    API Gestión      API Usuarios
     │                  │                 │
     └──────────────────┼─────────────────┘
                        ▼
                  Base de datos
                (MySQL / MariaDB)

  Backoffice de administración → consume las 3 APIs
```

| API | Recursos |
|---|---|
| **Recolección** | camiones, cuadrillas, rutas, calendario de asignaciones (cuadrilla + camión + ruta + fecha), recolecciones, mantenimientos, reparaciones, incidencias y reclamos |
| **Gestión** | contenedores, centros de acopio y vertederos, capacidad, maquinaria, tipos de residuo, recepciones, relaciones operativas y reportes por período |
| **Usuarios** | login, registro, logout, sesión, CRUD de usuarios de todos los roles, penalizados y notificaciones |

**Capas (MVC):** `Frontend (fetch)` → `endpoint REST` → `Controlador` (reglas de negocio y validaciones) → `Modelo` (todo el SQL) → `MySQL`.

Decisiones de diseño:

- **Sin frameworks** en el frontend: HTML, CSS y JavaScript con módulos ES.
- Los recursos operativos más simples comparten **un controlador y un modelo genéricos**, configurados con una lista de campos permitidos por recurso, para no repetir el mismo CRUD en ocho archivos sin perder la validación propia de cada uno.
- Respuestas JSON estandarizadas con **códigos HTTP correctos**: 200, 201, 400, 401, 403, 404, 405, 409, 415, 429 y 500.
- Base de datos de **más de 30 tablas** (entidades del DER, tablas de relación, auditoría, historial de capacidad y de incidencias, intentos de login) con datos de prueba coherentes para todas las entidades.

## Calidad y pruebas

Probamos la API de dos formas complementarias. Resultados de la última corrida (9/12/2026) sobre una instalación limpia con los datos de demostración:

| Prueba | Qué cubre | Resultado |
|---|---|---|
| **Colección Postman** (ejecutada con Collection Runner / Newman) | Una consulta por recurso más un CRUD de camiones que fuerza cada código de respuesta: alta correcta, alta duplicada, datos inválidos, recurso inexistente, método no soportado, baja, cierre de sesión y sesión invalidada. Cada request valida el código HTTP esperado. | ✅ **27 / 27** aserciones |
| **Script de integración end-to-end** (PHP CLI) | Flujo real completo: alta de usuarios de cada rol, login, CRUD de centros, maquinaria, contenedores y camiones, bajas y cierre de sesión, verificando en cada paso el código HTTP exacto. | ✅ **81 / 81** comprobaciones |

Además, **todas las validaciones se hacen dos veces**:

- **Frontend:** campos obligatorios, largos, formato de email, **cédula uruguaya con dígito verificador**, fuerza de contraseña, números positivos y consistencia de fechas, con mensajes en el propio formulario.
- **Backend:** repite las mismas reglas (nunca confía en el frontend) y agrega las que solo el servidor puede resolver: unicidad de email, cédula y matrícula; existencia y estado de los recursos relacionados; reglas de negocio como "no se puede reasignar una cuadrilla con una incidencia en curso".

## Seguridad

- **Inyección SQL:** PDO con *prepared statements* reales en todos los modelos; los nombres de recurso dinámicos se validan contra una lista blanca.
- **Contraseñas** con `password_hash()` (bcrypt).
- **Fuerza bruta:** bloqueo de 15 minutos tras 5 intentos fallidos de login.
- **CSRF:** toda operación que modifica datos exige un token entregado al iniciar sesión.
- **Sesión:** cookies `HttpOnly` + `SameSite=Strict`, vencimiento por inactividad (30 min) e invalidación cuando cambian el rol o la contraseña.
- **Autorización por rol** en cada endpoint y listados filtrados por alcance (un operario ve solo su centro, una cuadrilla solo sus rutas, un vecino solo lo suyo).
- **XSS:** escape de todo dato que viene de la base antes de mostrarlo.
- **Auditoría** de cada operación que modifica datos y **errores genéricos** al cliente, sin exponer detalles del servidor.

## Datos reales de Montevideo

Para probar el mapa y los reportes con algo realista, la base de demostración incluye **50 ubicaciones oficiales de contenedores domiciliarios de la Intendencia de Montevideo**, tomadas de su [catálogo de datos abiertos](https://ckan.montevideo.gub.uy/dataset/contenedores-de-residuos-domiciliarios-ubicacion-circuitos-y-frecuencia-de-recoleccion). Las coordenadas se transformaron de SIRGAS 2000 / UTM 21S (EPSG:31981) a WGS84 (EPSG:4326). Los estados de los contenedores y las incidencias son **simulados** y están marcados como datos de prueba.

## Mi rol en el equipo

**Francisco Barreto — Coordinador del equipo**

- Coordiné a un equipo de tres integrantes: planificación, reparto de tareas y seguimiento de las entregas del proyecto.
<!--
  COMPLETAR ANTES DE PUBLICAR (este comentario no se ve en GitHub):
  Agregá 2 a 4 líneas concretas con lo que hiciste vos, por ejemplo:
  - Diseñé el modelo de datos (DER) y el script de la base.
  - Desarrollé la API de Usuarios (login, sesión, CSRF, penalizaciones).
  - Armé la colección de Postman y el script de integración.
  - Hice el backoffice / el mapa con Leaflet.
  Dejá solo lo que sea cierto y borrá este comentario.
-->

## Equipo

**BCC Code Corp.**

- **Francisco Barreto** — Coordinador
- **Mateo Cortizo** — Subcoordinador
- **Giuliano Crotti** — Integrante

## Acceso al código

El código fuente de SiGeRU está en un **repositorio privado**, por pedido de la institución. Si sos parte de un proceso de selección y querés revisarlo, escribime a **contactofranbarreto@gmail.com** (o por LinkedIn) y te doy acceso de lectura.

---

<sub>Proyecto académico desarrollado para la Escuela Superior de Informática (UTU), Uruguay, 2026. Todos los derechos reservados.</sub>
