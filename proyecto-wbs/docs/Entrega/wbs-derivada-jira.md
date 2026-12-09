# Estructura de desglose del trabajo (WBS)

> **Fuente de verdad vigente:** [`docs/coloquio/Jira.md`](../coloquio/Jira.md) — Tablero Jira **`LER`** (tablero 68, verificado el 8 de diciembre de 2026). Este documento reemplaza la derivación anterior basada en `WBSO`.

**Entregable WBS:** `11.8.9` WBS (bajo `11.8 Documentación`, Épica `11 Entrega` / `LER-11`)  
**Proyecto:** Lerna — Plataforma de intercambio de aprendizajes  
**Inventario consolidado:** **11 épicas** (`LER-1`–`LER-11`), **75 elementos de segundo nivel** (55 historias + 20 tareas, **245 SP**), **146 subtareas**  
**Marco teórico:** WBS orientada a entregables (*TC017 — Gestión del Desarrollo de Sistemas Informáticos, FIUBA*)

---

## 1. Diagrama Visual de la WBS (Formato Cátedra)

El diagrama sigue la convención visual de la cátedra: **raíz blanca** (`Lerna`), **Nivel 1 amarillo** (11 épicas), **Nivel 2 lila** en producto (`1`–`10`) y **amarillo** en gestión/entrega (`11`), y **Nivel 3 celeste** (subtareas/entregables) con conectores ortogonales.

- **PDF A4 vertical navegable (vectorial, 12 hojas: Mapa General + 1 épica por página con subtareas, sin SP/sprints/contadores, 199 enlaces internos clickeables):** [`wbs-lerna-a4-navegable.pdf`](../coloquio/wbs-lerna-a4-navegable.pdf)
- **Diapositiva interactiva:** [`wbs-slide.html`](wbs-slide.html)

---

## 2. Resumen Ejecutivo por Épica (Jira LER)

| Código | Clave Jira | Épica | Sprint | Ítems Nivel 2 | Subtareas | Story Points | Responsable |
|:---:|:---:|:---|:---:|---:|---:|---:|:---|
| **1** | [LER-1](https://martinporto.atlassian.net/browse/LER-1) | Sistema de usuarios y perfiles | Sprint 1 | 10 | 20 | 32 | `isugai@fi.uba.ar` |
| **2** | [LER-2](https://martinporto.atlassian.net/browse/LER-2) | Sistema de publicaciones | Sprint 1 | 6 | 10 | 16 | `isugai@fi.uba.ar` |
| **3** | [LER-3](https://martinporto.atlassian.net/browse/LER-3) | Sistema de búsqueda y descubrimiento de clases | Sprint 2 | 10 | 19 | 31 | `isugai@fi.uba.ar` |
| **4** | [LER-4](https://martinporto.atlassian.net/browse/LER-4) | Sistema de solicitudes y sesiones | Sprint 3 | 11 | 22 | 49 | `isugai@fi.uba.ar` |
| **5** | [LER-5](https://martinporto.atlassian.net/browse/LER-5) | Sistema de créditos virtuales | Sprint 2 | 7 | 4 | 19 | `isugai@fi.uba.ar` |
| **6** | [LER-6](https://martinporto.atlassian.net/browse/LER-6) | Sistema de historial | Sprint 3 | 3 | 5 | 5 | `isugai@fi.uba.ar` |
| **7** | [LER-7](https://martinporto.atlassian.net/browse/LER-7) | Sistema de calificaciones y reputación | Sprint 4 | 5 | 8 | 9 | `isugai@fi.uba.ar` |
| **8** | [LER-8](https://martinporto.atlassian.net/browse/LER-8) | Sistema de notificaciones | Sprint 4 | 4 | 7 | 12 | `isugai@fi.uba.ar` |
| **9** | [LER-9](https://martinporto.atlassian.net/browse/LER-9) | Panel de administración | Sprint 4 | 2 | 4 | 6 | `isugai@fi.uba.ar` |
| **10** | [LER-10](https://martinporto.atlassian.net/browse/LER-10) | Aplicación web integrada | Sprint 1 | 7 | 0 | 15 | `dpareja@fi.uba.ar` |
| **11** | [LER-11](https://martinporto.atlassian.net/browse/LER-11) | Entrega | Sprint 4 | 10 | 47 | 51 | `martinporto@gmail.com` |
| **Total** | **LER-1 – LER-232** | **11 épicas** | **Sprints 1–4** | **75** (55 HU + 20 tareas) | **146** | **245 SP** | — |

---

## 3. Desglose Jerárquico Completo (Basado en `Jira.md`)

### 1. Sistema de usuarios y perfiles (`LER-1` · Sprint 1 · 32 SP)

- **1.1** Registrarme en la plataforma ingresando mis datos personales (*Historia · Talle M · 5 SP*)
  - **1.1.1** Frontend: Formulario de registro y envío de datos
  - **1.1.2** Backend: Validación y creación de la cuenta de usuario
- **1.2** Iniciar sesión con mi correo electrónico y contraseña (*Historia · Talle S · 3 SP*)
  - **1.2.1** Frontend: Formulario de acceso y gestión de la sesión en la interfaz
  - **1.2.2** Backend: Autenticación con correo y contraseña
- **1.3** Cerrar sesión (*Historia · Talle XS · 1 SP*)
  - **1.3.1** Frontend: Acción de cierre y limpieza de la sesión en la interfaz
  - **1.3.2** Backend: Finalización de la sesión según el mecanismo de autenticación utilizado
- **1.4** Solicitar la recuperación de mi contraseña mediante mi correo electrónico (*Historia · Talle S · 3 SP*)
  - **1.4.1** Frontend: Formulario de solicitud de recuperación y mensajes de respuesta
  - **1.4.2** Backend: Generación del enlace de recuperación y envío por correo
- **1.5** Establecer una nueva contraseña mediante el enlace de recuperación recibido (*Historia · Talle S · 3 SP*)
  - **1.5.1** Frontend: Formulario para establecer la nueva contraseña
  - **1.5.2** Backend: Validación del enlace y actualización de la contraseña
- **1.6** Visualizar mi perfil (*Historia · Talle XS · 1 SP*)
  - **1.6.1** Frontend: Vista del perfil y sus conocimientos asociados
  - **1.6.2** Backend: Consulta de los datos del perfil y sus conocimientos
- **1.7** Modificar mi información personal y mi imagen de perfil (*Historia · Talle M · 5 SP*)
  - **1.7.1** Frontend: Edición de datos personales e imagen de perfil
  - **1.7.2** Backend: Validación y persistencia de los cambios del perfil y su imagen
- **1.8** Seleccionar y modificar los conocimientos que puedo enseñar, indicando mi nivel de conocimiento (*Historia · Talle S · 3 SP · **Pivote***)
  - **1.8.1** Frontend: Selección y edición de conocimientos para enseñar y su nivel
  - **1.8.2** Backend: Consulta y persistencia de conocimientos para enseñar y su nivel
- **1.9** Seleccionar y modificar los conocimientos que deseo aprender, indicando mi nivel de conocimiento actual y el nivel que deseo alcanzar (*Historia · Talle S · 3 SP*)
  - **1.9.1** Frontend: Selección de conocimientos para aprender y niveles actual y deseado
  - **1.9.2** Backend: Consulta y persistencia de conocimientos para aprender y sus niveles
- **1.10** Indicar mis días y horarios disponibles (*Historia · Talle M · 5 SP*)
  - **1.10.1** Frontend: Editor de días y franjas horarias disponibles
  - **1.10.2** Backend: Validación y persistencia de la disponibilidad horaria

### 2. Sistema de publicaciones (`LER-2` · Sprint 1 · 16 SP)

- **2.1** Crear una publicación (*Historia · Talle S · 3 SP*)
  - **2.1.1** Frontend: Flujo de creación y envío de la publicación
  - **2.1.2** Backend: Creación de la publicación asociada a su propietario
- **2.2** Definir la descripción, categoría, nivel, modalidad, duración y valor en créditos de mi publicación (*Historia · Talle S · 3 SP*)
  - **2.2.1** Frontend: Campos de descripción, categoría, nivel, modalidad, duración y créditos
  - **2.2.2** Backend: Validación y persistencia de los campos de la publicación
- **2.3** Visualizar mis publicaciones (*Historia · Talle XS · 1 SP*)
  - **2.3.1** Frontend: Listado de publicaciones propias
  - **2.3.2** Backend: Consulta de publicaciones del usuario autenticado
- **2.4** Modificar la información de mis publicaciones (*Historia · Talle S · 3 SP*)
  - **2.4.1** Frontend: Edición de publicaciones y presentación de resultados
  - **2.4.2** Backend: Actualización de publicaciones con control de propiedad
- **2.5** Eliminar mis publicaciones (*Historia · Talle XS · 1 SP*)
  - **2.5.1** Frontend: Acción de eliminación y actualización del listado
  - **2.5.2** Backend: Eliminación de publicaciones con control de propiedad
- **2.6** Validar el contenido de las publicaciones (*Tarea · Talle M · 5 SP*)

### 3. Sistema de búsqueda y descubrimiento de clases (`LER-3` · Sprint 2 · 31 SP)

- **3.1** Buscar publicaciones por nombre o término (*Historia · Talle S · 3 SP*)
  - **3.1.1** Frontend: Entrada del término de búsqueda y envío de la consulta
  - **3.1.2** Backend: Consulta de publicaciones por nombre o término
- **3.2** Filtrar las publicaciones por categoría y subcategoría (*Historia · Talle S · 3 SP*)
  - **3.2.1** Frontend: Selectores de categoría y subcategoría conectados a la búsqueda
  - **3.2.2** Backend: Filtrado de publicaciones por categoría y subcategoría
- **3.3** Filtrar las publicaciones por nivel (*Historia · Talle XS · 1 SP*)
  - **3.3.1** Frontend: Selector de nivel conectado a la búsqueda
  - **3.3.2** Backend: Filtrado de publicaciones por nivel
- **3.4** Filtrar las publicaciones por modalidad (*Historia · Talle XS · 1 SP*)
  - **3.4.1** Frontend: Selector de modalidad conectado a la búsqueda
  - **3.4.2** Backend: Filtrado de publicaciones por modalidad
- **3.5** Filtrar las publicaciones por días y rango horario (*Historia · Talle M · 5 SP*)
  - **3.5.1** Frontend: Selección de días y rango horario conectada a la búsqueda
  - **3.5.2** Backend: Filtrado de publicaciones por días y rango horario
- **3.6** Filtrar las publicaciones según su compatibilidad horaria (*Historia · Talle M · 5 SP*)
  - **3.6.1** Frontend: Control de compatibilidad horaria conectado a la búsqueda
  - **3.6.2** Backend: Detección y filtrado de coincidencias con la disponibilidad del usuario
- **3.7** Visualizar las publicaciones que coinciden con mi búsqueda y filtros (*Historia · Talle XS · 1 SP*)
  - **3.7.1** Frontend: Listado de resultados y estados de carga, vacío y error
- **3.8** Consultar la información detallada de una publicación (*Historia · Talle XS · 1 SP*)
  - **3.8.1** Frontend: Vista del detalle de una publicación
  - **3.8.2** Backend: Consulta de la información detallada de una publicación
- **3.9** Navegar por los resultados de búsqueda mediante páginas (*Historia · Talle S · 3 SP*)
  - **3.9.1** Frontend: Controles de paginación conservando la búsqueda y los filtros
  - **3.9.2** Backend: Paginación de resultados y datos necesarios para navegar las páginas
- **3.10** Visualizar publicaciones de clases recomendadas según mis conocimientos e intereses (*Historia · Talle L · 8 SP*)
  - **3.10.1** Frontend: Presentación de clases recomendadas
  - **3.10.2** Backend: Selección de recomendaciones según conocimientos e intereses, con criterios por definir

### 4. Sistema de solicitudes y sesiones (`LER-4` · Sprint 3 · 49 SP)

- **4.1** Enviar una solicitud (*Historia · Talle M · 5 SP*)
  - **4.1.1** Frontend: Acción y envío de la solicitud de clase
  - **4.1.2** Backend: Creación de la solicitud y asociación de sus participantes
- **4.2** Seleccionar uno de los horarios disponibles de la publicación al solicitar una clase (*Historia · Talle S · 3 SP*)
  - **4.2.1** Frontend: Selección del horario de la publicación al solicitar la clase
  - **4.2.2** Backend: Consulta de horarios disponibles y validación del horario solicitado
- **4.3** Consultar las solicitudes pendientes que recibí (*Historia · Talle XS · 1 SP*)
  - **4.3.1** Frontend: Listado de solicitudes recibidas pendientes
  - **4.3.2** Backend: Consulta de solicitudes pendientes del destinatario autenticado
- **4.4** Aceptar una solicitud recibida (*Historia · Talle L · 8 SP*)
  - **4.4.1** Frontend: Acción de aceptación y actualización del estado visible
  - **4.4.2** Backend: Validación y aceptación de la solicitud con confirmación de la sesión
- **4.5** Rechazar una solicitud recibida (*Historia · Talle XS · 1 SP*)
  - **4.5.1** Frontend: Acción de rechazo y actualización del estado visible
  - **4.5.2** Backend: Validación y rechazo de la solicitud recibida
- **4.6** Consultar las solicitudes que envié y que todavía están pendientes (*Historia · Talle XS · 1 SP*)
  - **4.6.1** Frontend: Listado de solicitudes enviadas pendientes
  - **4.6.2** Backend: Consulta de solicitudes pendientes del solicitante autenticado
- **4.7** Cancelar una solicitud enviada que todavía está pendiente (*Historia · Talle S · 3 SP*)
  - **4.7.1** Frontend: Acción de cancelación de una solicitud pendiente
  - **4.7.2** Backend: Validación y cancelación de la solicitud por su solicitante
- **4.8** Consultar las sesiones aceptadas en mi agenda (*Historia · Talle M · 5 SP*)
  - **4.8.1** Frontend: Agenda de sesiones aceptadas
  - **4.8.2** Backend: Consulta de sesiones aceptadas del participante autenticado
- **4.9** Consultar los detalles de una sesión de mi agenda (*Historia · Talle XS · 1 SP*)
  - **4.9.1** Frontend: Vista del detalle de una sesión de la agenda
  - **4.9.2** Backend: Consulta del detalle de una sesión con control de acceso del participante
- **4.10** Cancelar una sesión aceptada respetando las condiciones y plazos establecidos (*Historia · Talle L · 8 SP*)
  - **4.10.1** Frontend: Acción de cancelación y presentación de las condiciones aplicables
  - **4.10.2** Backend: Validación de condiciones y plazos acordados y cancelación de la sesión
- **4.11** Intercambiar mensajes con el otro participante de una sesión (*Historia · Talle XL · 13 SP*)
  - **4.11.1** Frontend: Interfaz de consulta y envío de mensajes de la sesión
  - **4.11.2** Backend: Consulta, envío y persistencia de mensajes con control de participantes

### 5. Sistema de créditos virtuales (`LER-5` · Sprint 2 · 19 SP)

- **5.1** Consultar mi saldo de créditos disponibles, reservados y totales (*Historia · Talle XS · 1 SP*)
  - **5.1.1** Frontend: Visualización de créditos disponibles, reservados y totales
  - **5.1.2** Backend: Consulta de los saldos de créditos del usuario
- **5.2** Asignar créditos iniciales a los usuarios registrados (*Tarea · Talle XS · 1 SP*)
- **5.3** Reservar los créditos correspondientes al confirmar una solicitud de intercambio (*Tarea · Talle M · 5 SP*)
- **5.4** Liberar los créditos reservados cuando una operación se cancela (*Tarea · Talle S · 3 SP*)
- **5.5** Transferir los créditos correspondientes al completar una sesión (*Tarea · Talle M · 5 SP*)
- **5.6** Registrar los movimientos de créditos (*Tarea · Talle S · 3 SP*)
- **5.7** Consultar el historial de movimientos de créditos (*Historia · Talle XS · 1 SP*)
  - **5.7.1** Frontend: Listado del historial de movimientos de créditos
  - **5.7.2** Backend: Consulta de movimientos del usuario autenticado

### 6. Sistema de historial (`LER-6` · Sprint 3 · 5 SP)

- **6.1** Consultar el historial de las sesiones en las que participé (*Historia · Talle S · 3 SP*)
  - **6.1.1** Frontend: Listado del historial de sesiones del usuario
  - **6.1.2** Backend: Consulta de sesiones anteriores con identificación de su participación
- **6.2** Distinguir las sesiones en las que participé como profesor de aquellas en las que participé como alumno (*Historia · Talle XS · 1 SP*)
  - **6.2.1** Frontend: Distinción de enseñanza y aprendizaje en el historial de sesiones
- **6.3** Consultar los detalles de una sesión finalizada (*Historia · Talle XS · 1 SP*)
  - **6.3.1** Frontend: Vista del detalle de una sesión finalizada
  - **6.3.2** Backend: Consulta de la sesión finalizada con control de acceso del participante

### 7. Sistema de calificaciones y reputación (`LER-7` · Sprint 4 · 9 SP)

- **7.1** Calificar una sesión realizada (*Historia · Talle S · 3 SP*)
  - **7.1.1** Frontend: Flujo de envío de la calificación de una sesión
  - **7.1.2** Backend: Validación de la sesión realizada y registro de su calificación
- **7.2** Asignar una puntuación mediante estrellas (*Historia · Talle XS · 1 SP*)
  - **7.2.1** Frontend: Selector de estrellas conectado al envío de la calificación
- **7.3** Agregar un comentario a mi calificación (*Historia · Talle XS · 1 SP*)
  - **7.3.1** Frontend: Campo de comentario conectado al envío de la calificación
  - **7.3.2** Backend: Validación y persistencia del comentario asociado a la calificación
- **7.4** Visualizar el promedio de calificaciones de otros usuarios (*Historia · Talle S · 3 SP*)
  - **7.4.1** Frontend: Visualización del promedio de calificaciones de otros usuarios
  - **7.4.2** Backend: Cálculo y consulta del promedio de calificaciones por usuario
- **7.5** Visualizar mi promedio de calificaciones en mi perfil (*Historia · Talle XS · 1 SP*)
  - **7.5.1** Frontend: Visualización del promedio de calificaciones en el perfil propio

### 8. Sistema de notificaciones (`LER-8` · Sprint 4 · 12 SP)

- **8.1** Recibir notificaciones sobre las novedades relacionadas con mis solicitudes y sesiones (*Historia · Talle M · 5 SP*)
  - **8.1.1** Frontend: Presentación de novedades de solicitudes y sesiones en la interfaz
  - **8.1.2** Backend: Generación y persistencia de notificaciones de solicitudes y sesiones
- **8.2** Consultar mis notificaciones (*Historia · Talle XS · 1 SP*)
  - **8.2.1** Frontend: Listado de notificaciones del usuario
  - **8.2.2** Backend: Consulta de notificaciones del usuario autenticado
- **8.3** Marcar una notificación como leída (*Historia · Talle XS · 1 SP*)
  - **8.3.1** Frontend: Acción de marcar como leída y actualización visual
  - **8.3.2** Backend: Actualización del estado de lectura con control de pertenencia
- **8.4** Recibir un correo electrónico cuando recibo una solicitud de clase, cuando una solicitud que envié es aceptada o rechazada, o cuando recibo un nuevo mensaje (*Historia · Talle M · 5 SP*)
  - **8.4.1** Backend: Envío de correos por solicitudes recibidas, aceptadas o rechazadas y nuevos mensajes

### 9. Panel de administración (`LER-9` · Sprint 4 · 6 SP)

- **9.1** Consultar las denuncias recibidas (*Historia · Talle S · 3 SP*)
  - **9.1.1** Frontend: Listado de denuncias recibidas en el panel de administración
  - **9.1.2** Backend: Consulta de denuncias con control de permisos administrativos
- **9.2** Resolver las denuncias recibidas (*Historia · Talle S · 3 SP*)
  - **9.2.1** Frontend: Acción de resolución de denuncias y presentación de la decisión
  - **9.2.2** Backend: Validación y registro de la resolución con control de permisos administrativos

### 10. Aplicación web integrada (`LER-10` · Sprint 1 · 15 SP)

- **10.1** Acceder a Lerna mediante una aplicación web (*Historia · Talle XS · 1 SP*)
- **10.2** Navegar entre las distintas secciones de Lerna (*Historia · Talle XS · 1 SP*)
- **10.3** Utilizar Lerna desde distintos dispositivos y tamaños de pantalla (*Historia · Talle XS · 1 SP*)
- **10.4** FRONTEND: Implementar la estructura general de navegación e integración de las distintas secciones de Lerna (*Tarea · Talle S · 3 SP*)
- **10.5** BACKEND: Configurar e implementar el servidor de la aplicación para procesar las solicitudes (*Tarea · Talle S · 3 SP*)
- **10.6** BACKEND: Configurar la base de datos y los mecanismos de persistencia de la información de la plataforma (*Tarea · Talle S · 3 SP*)
- **10.7** FRONTEND: Adaptar los componentes y las vistas de Lerna para su correcta visualización en computadoras, tablets y celulares (*Tarea · Talle S · 3 SP*)

### 11. Entrega (`LER-11` · Sprint 4 · 51 SP)

- **11.1** Pruebas funcionales (*Tarea · Talle L · 8 SP*)
  - **11.1.1** Registro
  - **11.1.2** Publicación
  - **11.1.3** Búsqueda
  - **11.1.4** Solicitud
  - **11.1.5** Aceptación
  - **11.1.6** Cancelación
  - **11.1.7** Finalización
  - **11.1.8** Calificación
- **11.2** Pruebas de integración (*Tarea · Talle S · 3 SP*)
  - **11.2.1** Publicación y persistencia
  - **11.2.2** Solicitud entre cuentas
  - **11.2.3** Sincronización de estado
- **11.3** Pruebas de seguridad (*Tarea · Talle S · 3 SP*)
  - **11.3.1** Acceso sin sesión
  - **11.3.2** Publicaciones ajenas
  - **11.3.3** Permisos administrativos
- **11.4** Pruebas de compatibilidad (*Tarea · Talle S · 3 SP*)
  - **11.4.1** Navegadores
  - **11.4.2** Uso desde celular
  - **11.4.3** Pantalla pequeña
- **11.5** Pruebas de usabilidad (*Tarea · Talle S · 3 SP*)
  - **11.5.1** Encontrar y comprender una clase
  - **11.5.2** Solicitar e interpretar el estado
  - **11.5.3** Consultar actividad y saldo
- **11.6** Pruebas de aceptación (*Tarea · Talle M · 5 SP*)
  - **11.6.1** Ciclo completo de aprendizaje
  - **11.6.2** Créditos de quien enseña
  - **11.6.3** Cancelación acordada
- **11.7** Demo (*Tarea · Talle M · 5 SP*)
  - **11.7.1** Presentación y demostración del MVP
  - **11.7.2** Acondicionar el repositorio y preparar los reportes de Git
  - **11.7.3** Preparar dos computadoras para la demo en vivo
  - **11.7.4** Preparar el replay de una reserva anticipada y su cancelación
  - **11.7.5** Entregar y verificar el acceso a la aplicación funcionando para su evaluación
- **11.8** Documentación (*Tarea · Talle XL · 13 SP*)
  - **11.8.1** Narrativa de la iniciativa
  - **11.8.2** Diagrama de causa y efecto del problema
  - **11.8.3** Storytelling de la iniciativa
  - **11.8.4** Scope Canvas de la iniciativa
  - **11.8.5** Documentación de User Research: entrevistas, perfiles persona y mapas de empatía
  - **11.8.6** Benchmarking
  - **11.8.7** Diseño UX y los wireframes
  - **11.8.8** Workflows de la aplicación
  - **11.8.9** WBS
  - **11.8.10** User Story Map
  - **11.8.11** Product Backlog
  - **11.8.12** Detalle de las historias de usuario
  - **11.8.13** Detalle de los sprints y el Release Planning
  - **11.8.14** Reporte de estimaciones
  - **11.8.15** Matriz de riesgos
  - **11.8.16** Diagrama de arquitectura
  - **11.8.17** Compartir los enlaces y accesos a los repositorios de GitHub
- **11.9** Idear y realizar la retrospectiva del equipo y documentar sus resultados (*Tarea · Talle S · 3 SP*)
- **11.10** Manuales (*Tarea · Talle M · 5 SP*)
  - **11.10.1** Manual del usuario
  - **11.10.2** Manual del administrador
