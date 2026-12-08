# Propuesta de carga en Jira — jerarquía de trabajo

Este archivo es el documento central de preparación para el tablero nuevo de Jira. Aquí se consolidan y revisan las épicas, historias, descripciones, criterios de aceptación, tareas, errores y relaciones que se acuerden. Primero se actualiza este documento; después se realiza la carga en Jira con el contenido revisado. No se considera enviado ningún elemento por el solo hecho de estar registrado aquí.

Estado: propuesta para revisión conjunta. Preparada el 8 de diciembre de 2026. No se ha enviado a Jira.

Fuente: [lista nueva recibida](wbs-fuente-original.txt). Relación con la [WBS jerarquizada](wbs-jerarquizada.md).

## Organización propuesta

- Cada sistema o componente se representa como una épica.
- Las necesidades de usuarios y administración se representan como historias, con título y descripción.
- Los comportamientos redactados como «Como sistema…» se proponen provisionalmente como tareas funcionales. No son nuevas reglas: se conserva el texto recibido. Antes de la carga se revisará si conviene integrarlos como criterios de aceptación de otras historias.
- Las cuatro tareas técnicas de la fuente se representan como tareas de Aplicación web integrada, numeradas del 10.4 al 10.7.
- En los bloques de la nueva fuente, las historias y tareas dependen directamente de su épica. En Entrega, cada uno de los seis tipos de pruebas es una tarea directa de la épica y sus casos son subtareas. Demo, Documentación y Manuales conservan su desglose; Retrospectiva permanece como tarea. No se agrega un nivel Feature.
- Numeración propia de esta jerarquía: épicas del 1 al 11; historias y tareas como N.1, N.2; subtareas como N.1.1, N.1.2. Cada nivel comienza en 1 dentro de su padre. Estos números no son claves de Jira. La fuente original y la WBS conservan por ahora su numeración anterior.
- Los sprints se conservan como propuesta de planificación de la fuente, pendiente de revisar dependencias.
- No se crean errores preventivos: ese tipo se usará para fallas detectadas.

Inventario propuesto: 11 épicas, 55 historias, 20 tareas y 47 subtareas. Cada frase de la nueva fuente está representada individualmente en el árbol de esta primera versión; las posibles fusiones quedan pendientes. Del tablero anterior se incorpora únicamente Entrega, que ahora es la épica 11.

Entrega (épica 11; antigua sección 4): contenido recuperado del tablero anterior y consolidado aquí. El árbol ya no utiliza sus claves ni depende de sus responsables o estados. Los códigos del árbol son identificadores locales de la nueva jerarquía. «Paquete de pruebas» queda como agrupación de la WBS, sin ticket adicional en esta propuesta. Se mantienen fuera el elemento de prueba «test» y la entrada histórica «Registro de errores corregidos», no incorporados al alcance acordado.

Para las pruebas: los 23 casos se muestran con su comprobación esperada debajo. Registrar al ejecutarlos el resultado y la evidencia, junto con la persona, fecha, versión y entorno utilizados; esta preparación no acredita ejecución. Si una regla está pendiente, no asumir el resultado: dejar el caso bloqueado. En seguridad se debe comprobar el rechazo de la acción restringida, no solo que el botón esté oculto; en compatibilidad registrar navegadores y dispositivos; en usabilidad registrar la ayuda y dificultades observadas; en aceptación registrar la decisión del responsable. Estos criterios comunes se aplican a todos los casos correspondientes.

## Jerarquía propuesta para Jira

```text
ÉPICA [1]: Sistema de usuarios y perfiles
├── HISTORIA [1.1]: Registrarme en la plataforma ingresando mis datos personales
│   └── "Como usuario, quiero registrarme en la plataforma ingresando mis datos personales para crear una cuenta y comenzar a utilizar Lerna."
├── HISTORIA [1.2]: Iniciar sesión con mi correo electrónico y contraseña
│   └── "Como usuario registrado, quiero iniciar sesión con mi correo electrónico y contraseña para acceder a mi cuenta."
├── HISTORIA [1.3]: Cerrar sesión
│   └── "Como usuario autenticado, quiero cerrar sesión para finalizar mi acceso a la plataforma y proteger mi cuenta."
├── HISTORIA [1.4]: Solicitar la recuperación de mi contraseña mediante mi correo electrónico
│   └── "Como usuario, quiero solicitar la recuperación de mi contraseña mediante mi correo electrónico para recuperar el acceso a mi cuenta si la olvidé."
├── HISTORIA [1.5]: Establecer una nueva contraseña mediante el enlace de recuperación recibido
│   └── "Como usuario, quiero establecer una nueva contraseña mediante el enlace de recuperación recibido para volver a acceder a mi cuenta."
├── HISTORIA [1.6]: Visualizar mi perfil
│   └── "Como usuario, quiero visualizar mi perfil para consultar mi información personal y los conocimientos asociados a mi cuenta."
├── HISTORIA [1.7]: Modificar mi información personal y mi imagen de perfil
│   └── "Como usuario, quiero modificar mi información personal y mi imagen de perfil para mantener mis datos actualizados."
├── HISTORIA [1.8]: Seleccionar y modificar los conocimientos que puedo enseñar, indicando mi nivel de conocimiento,
│   └── "Como usuario, quiero seleccionar y modificar los conocimientos que puedo enseñar, indicando mi nivel de conocimiento, para que otros usuarios puedan conocer qué puedo enseñar."
├── HISTORIA [1.9]: Seleccionar y modificar los conocimientos que deseo aprender, indicando mi nivel de conocimiento actual y el nivel que deseo alcanzar,
│   └── "Como usuario, quiero seleccionar y modificar los conocimientos que deseo aprender, indicando mi nivel de conocimiento actual y el nivel que deseo alcanzar, para encontrar usuarios que puedan enseñármelos."
└── HISTORIA [1.10]: Indicar mis días y horarios disponibles
    └── "Como usuario, quiero indicar mis días y horarios disponibles para que el sistema pueda encontrar coincidencias con publicaciones de clases de otros usuarios."

ÉPICA [2]: Sistema de publicaciones
├── HISTORIA [2.1]: Crear una publicación
│   └── "Como usuario, quiero crear una publicación para ofrecer un conocimiento que puedo enseñar a otros usuarios."
├── HISTORIA [2.2]: Definir la descripción, categoría, nivel, modalidad, duración y valor en créditos de mi publicación
│   └── "Como usuario, quiero definir la descripción, categoría, nivel, modalidad, duración y valor en créditos de mi publicación para informar las características de la clase que ofrezco."
├── HISTORIA [2.3]: Visualizar mis publicaciones
│   └── "Como usuario, quiero visualizar mis publicaciones para consultar las clases que estoy ofreciendo en la plataforma."
├── HISTORIA [2.4]: Modificar la información de mis publicaciones
│   └── "Como usuario, quiero modificar la información de mis publicaciones para mantener actualizadas las características de las clases que ofrezco."
├── HISTORIA [2.5]: Eliminar mis publicaciones
│   └── "Como usuario, quiero eliminar mis publicaciones para dejar de ofrecer una clase en la plataforma."
└── TAREA [2.6]: Validar el contenido de las publicaciones
    └── "Como sistema, quiero validar el contenido de las publicaciones para detectar contenido que incumpla las normas de la plataforma y evitar su publicación."

ÉPICA [3]: Sistema de búsqueda y descubrimiento de clases
├── HISTORIA [3.1]: Buscar publicaciones por nombre o término
│   └── "Como usuario, quiero buscar publicaciones por nombre o término para encontrar clases relacionadas con los conocimientos que deseo aprender."
├── HISTORIA [3.2]: Filtrar las publicaciones por categoría y subcategoría
│   └── "Como usuario, quiero filtrar las publicaciones por categoría y subcategoría para encontrar clases de áreas específicas."
├── HISTORIA [3.3]: Filtrar las publicaciones por nivel
│   └── "Como usuario, quiero filtrar las publicaciones por nivel para encontrar clases que correspondan al nivel que busco."
├── HISTORIA [3.4]: Filtrar las publicaciones por modalidad
│   └── "Como usuario, quiero filtrar las publicaciones por modalidad para encontrar clases que se adapten a la modalidad que prefiero."
├── HISTORIA [3.5]: Filtrar las publicaciones por días y rango horario
│   └── "Como usuario, quiero filtrar las publicaciones por días y rango horario para encontrar clases que coincidan con los momentos en los que puedo asistir."
├── HISTORIA [3.6]: Filtrar las publicaciones según su compatibilidad horaria
│   └── "Como usuario, quiero filtrar las publicaciones según su compatibilidad horaria para encontrar clases cuyos horarios coincidan con mi disponibilidad."
├── HISTORIA [3.7]: Visualizar las publicaciones que coinciden con mi búsqueda y filtros
│   └── "Como usuario, quiero visualizar las publicaciones que coinciden con mi búsqueda y filtros para conocer las clases disponibles."
├── HISTORIA [3.8]: Consultar la información detallada de una publicación
│   └── "Como usuario, quiero consultar la información detallada de una publicación para conocer las características de la clase antes de solicitarla."
├── HISTORIA [3.9]: Navegar por los resultados de búsqueda mediante páginas
│   └── "Como usuario, quiero navegar por los resultados de búsqueda mediante páginas para consultar las publicaciones disponibles."
└── HISTORIA [3.10]: Visualizar publicaciones de clases recomendadas según mis conocimientos e intereses
    └── "Como usuario, quiero visualizar publicaciones de clases recomendadas según mis conocimientos e intereses para descubrir oportunidades de aprendizaje."

ÉPICA [4]: Sistema de solicitudes y sesiones
├── HISTORIA [4.1]: Enviar una solicitud
│   └── "Como usuario, quiero enviar una solicitud para recibir una clase de otro usuario y coordinar un intercambio."
├── HISTORIA [4.2]: Seleccionar uno de los horarios disponibles de la publicación al solicitar una clase
│   └── "Como usuario, quiero seleccionar uno de los horarios disponibles de la publicación al solicitar una clase para elegir cuándo realizar la sesión."
├── HISTORIA [4.3]: Consultar las solicitudes pendientes que recibí
│   └── "Como usuario, quiero consultar las solicitudes pendientes que recibí para conocer quiénes quieren tomar mis clases."
├── HISTORIA [4.4]: Aceptar una solicitud recibida
│   └── "Como usuario, quiero aceptar una solicitud recibida para confirmar la realización de una sesión."
├── HISTORIA [4.5]: Rechazar una solicitud recibida
│   └── "Como usuario, quiero rechazar una solicitud recibida para no realizar el intercambio propuesto."
├── HISTORIA [4.6]: Consultar las solicitudes que envié y que todavía están pendientes
│   └── "Como usuario, quiero consultar las solicitudes que envié y que todavía están pendientes para conocer cuáles esperan una respuesta."
├── HISTORIA [4.7]: Cancelar una solicitud enviada que todavía está pendiente
│   └── "Como usuario, quiero cancelar una solicitud enviada que todavía está pendiente para dejar sin efecto el intercambio solicitado."
├── HISTORIA [4.8]: Consultar las sesiones aceptadas en mi agenda
│   └── "Como usuario, quiero consultar las sesiones aceptadas en mi agenda para organizar los intercambios que tengo programados."
├── HISTORIA [4.9]: Consultar los detalles de una sesión de mi agenda
│   └── "Como usuario, quiero consultar los detalles de una sesión de mi agenda para conocer la información del intercambio acordado."
├── HISTORIA [4.10]: Cancelar una sesión aceptada respetando las condiciones y plazos establecidos
│   └── "Como usuario, quiero cancelar una sesión aceptada respetando las condiciones y plazos establecidos para dejar sin efecto el intercambio."
└── HISTORIA [4.11]: Intercambiar mensajes con el otro participante de una sesión
    └── "Como usuario, quiero intercambiar mensajes con el otro participante de una sesión para coordinar los detalles del encuentro."

ÉPICA [5]: Sistema de créditos virtuales
├── HISTORIA [5.1]: Consultar mi saldo de créditos disponibles, reservados y totales
│   └── "Como usuario, quiero consultar mi saldo de créditos disponibles, reservados y totales para conocer los recursos que tengo en la plataforma."
├── TAREA [5.2]: Asignar créditos iniciales a los usuarios registrados
│   └── "Como sistema, quiero asignar créditos iniciales a los usuarios registrados para permitirles comenzar a utilizar la plataforma."
├── TAREA [5.3]: Reservar los créditos correspondientes al confirmar una solicitud de intercambio
│   └── "Como sistema, quiero reservar los créditos correspondientes al confirmar una solicitud de intercambio para garantizar su disponibilidad para la sesión."
├── TAREA [5.4]: Liberar los créditos reservados cuando una operación se cancela
│   └── "Como sistema, quiero liberar los créditos reservados cuando una operación se cancela para devolverlos al saldo disponible del usuario."
├── TAREA [5.5]: Transferir los créditos correspondientes al completar una sesión
│   └── "Como sistema, quiero transferir los créditos correspondientes al completar una sesión para acreditar el pago al usuario que brindó la clase."
├── TAREA [5.6]: Registrar los movimientos de créditos
│   └── "Como sistema, quiero registrar los movimientos de créditos para mantener actualizado el historial de operaciones de cada usuario."
└── HISTORIA [5.7]: Consultar el historial de movimientos de créditos
    └── "Como usuario, quiero consultar el historial de movimientos de créditos para conocer las operaciones realizadas sobre mi saldo."

ÉPICA [6]: Sistema de historial
├── HISTORIA [6.1]: Consultar el historial de las sesiones en las que participé
│   └── "Como usuario, quiero consultar el historial de las sesiones en las que participé para revisar mis intercambios anteriores."
├── HISTORIA [6.2]: Distinguir las sesiones en las que participé como profesor de aquellas en las que participé como alumno
│   └── "Como usuario, quiero distinguir las sesiones en las que participé como profesor de aquellas en las que participé como alumno para conocer mi actividad de enseñanza y aprendizaje."
└── HISTORIA [6.3]: Consultar los detalles de una sesión finalizada
    └── "Como usuario, quiero consultar los detalles de una sesión finalizada para recordar la información del intercambio realizado."

ÉPICA [7]: Sistema de calificaciones y reputación
├── HISTORIA [7.1]: Calificar una sesión realizada
│   └── "Como usuario, quiero calificar una sesión realizada para valorar mi experiencia en el intercambio."
├── HISTORIA [7.2]: Asignar una puntuación mediante estrellas
│   └── "Como usuario, quiero asignar una puntuación mediante estrellas para expresar mi valoración de la sesión."
├── HISTORIA [7.3]: Agregar un comentario a mi calificación
│   └── "Como usuario, quiero agregar un comentario a mi calificación para compartir mi experiencia con el otro usuario."
├── HISTORIA [7.4]: Visualizar el promedio de calificaciones de otros usuarios
│   └── "Como usuario, quiero visualizar el promedio de calificaciones de otros usuarios para conocer su reputación antes de realizar un intercambio."
└── HISTORIA [7.5]: Visualizar mi promedio de calificaciones en mi perfil
    └── "Como usuario, quiero visualizar mi promedio de calificaciones en mi perfil para que otros usuarios puedan conocer mi reputación."

ÉPICA [8]: Sistema de notificaciones
├── HISTORIA [8.1]: Recibir notificaciones sobre las novedades relacionadas con mis solicitudes y sesiones
│   └── "Como usuario, quiero recibir notificaciones sobre las novedades relacionadas con mis solicitudes y sesiones para mantenerme informado sobre mi actividad en la plataforma."
├── HISTORIA [8.2]: Consultar mis notificaciones
│   └── "Como usuario, quiero consultar mis notificaciones para conocer las novedades recibidas."
├── HISTORIA [8.3]: Marcar una notificación como leída
│   └── "Como usuario, quiero marcar una notificación como leída para indicar que ya consulté su contenido."
└── HISTORIA [8.4]: Recibir un correo electrónico cuando recibo una solicitud de clase, cuando una solicitud que envié es aceptada o rechazada, o cuando recibo un nuevo mensaje,
    └── "Como usuario, quiero recibir un correo electrónico cuando recibo una solicitud de clase, cuando una solicitud que envié es aceptada o rechazada, o cuando recibo un nuevo mensaje, para estar informado de las novedades aunque no esté utilizando la plataforma."

ÉPICA [9]: Panel de administración
├── HISTORIA [9.1]: Consultar las denuncias recibidas
│   └── "Como administrador, quiero consultar las denuncias recibidas para revisar los casos reportados por los usuarios."
└── HISTORIA [9.2]: Resolver las denuncias recibidas
    └── "Como administrador, quiero resolver las denuncias recibidas para registrar la decisión tomada sobre cada caso."

ÉPICA [10]: Aplicación web integrada
├── HISTORIA [10.1]: Acceder a Lerna mediante una aplicación web
│   └── "Como usuario, quiero acceder a Lerna mediante una aplicación web para utilizar las funcionalidades de la plataforma."
├── HISTORIA [10.2]: Navegar entre las distintas secciones de Lerna
│   └── "Como usuario, quiero navegar entre las distintas secciones de Lerna para acceder fácilmente a sus funcionalidades."
├── HISTORIA [10.3]: Utilizar Lerna desde distintos dispositivos y tamaños de pantalla
│   └── "Como usuario, quiero utilizar Lerna desde distintos dispositivos y tamaños de pantalla para acceder a la plataforma desde mi computadora, tablet o celular."
├── TAREA [10.4]: FRONTEND: Implementar la estructura general de navegación e integración de las distintas secciones de Lerna
├── TAREA [10.5]: BACKEND: Configurar e implementar el servidor de la aplicación para procesar las solicitudes
├── TAREA [10.6]: BACKEND: Configurar la base de datos y los mecanismos de persistencia de la información de la plataforma
└── TAREA [10.7]: FRONTEND: Adaptar los componentes y las vistas de Lerna para su correcta visualización en computadoras, tablets y celulares

ÉPICA [11]: Entrega
├── TAREA [11.1] Pruebas funcionales
│   ├── SUBTAREA [11.1.1] Registro
│   │   └── "Crear una cuenta con datos válidos y poder ingresar a la plataforma."
│   ├── SUBTAREA [11.1.2] Publicación
│   │   └── "Publicar una propuesta y encontrarla en el catálogo según su estado y visibilidad previstos."
│   ├── SUBTAREA [11.1.3] Búsqueda
│   │   └── "Buscar y filtrar; obtener resultados acordes con los criterios seleccionados."
│   ├── SUBTAREA [11.1.4] Solicitud
│   │   └── "Pedir una clase y comprobar que la solicitud se vea correctamente desde ambas cuentas."
│   ├── SUBTAREA [11.1.5] Aceptación
│   │   └── "Aceptar la solicitud desde la cuenta correspondiente y comprobar su nuevo estado."
│   ├── SUBTAREA [11.1.6] Cancelación
│   │   └── "Cancelar una solicitud o sesión y comprobar su estado y el tratamiento de créditos según las reglas acordadas para ese caso."
│   ├── SUBTAREA [11.1.7] Finalización
│   │   └── "Completar una sesión y comprobar el estado final y la transferencia de créditos prevista."
│   └── SUBTAREA [11.1.8] Calificación
│       └── "Calificar una sesión completada y comprobar que se registre y se visualice la valoración correspondiente."
├── TAREA [11.2] Pruebas de integración
│   ├── SUBTAREA [11.2.1] Publicación y persistencia
│   │   └── "Crear una publicación desde la interfaz, recargar y comprobar que se recupera correctamente del servidor."
│   ├── SUBTAREA [11.2.2] Solicitud entre cuentas
│   │   └── "Enviar una solicitud y comprobar que el destinatario la recibe en su cuenta."
│   └── SUBTAREA [11.2.3] Sincronización de estado
│       └── "Cambiar el estado de una sesión y comprobar que ambas cuentas muestran el mismo estado después de actualizar."
├── TAREA [11.3] Pruebas de seguridad
│   ├── SUBTAREA [11.3.1] Acceso sin sesión
│   │   └── "Sin iniciar sesión, comprobar que no se puede acceder a información privada."
│   ├── SUBTAREA [11.3.2] Publicaciones ajenas
│   │   └── "Con una cuenta, intentar modificar una publicación de otra persona y comprobar que el sistema lo impide."
│   └── SUBTAREA [11.3.3] Permisos administrativos
│       └── "Comprobar que una cuenta sin permisos de administración no pueda ejecutar acciones administrativas."
├── TAREA [11.4] Pruebas de compatibilidad
│   ├── SUBTAREA [11.4.1] Navegadores
│   │   └── "Ejecutar el recorrido principal en dos navegadores disponibles del equipo."
│   ├── SUBTAREA [11.4.2] Uso desde celular
│   │   └── "Comprobar en un celular que los controles principales sean visibles y utilizables."
│   └── SUBTAREA [11.4.3] Pantalla pequeña
│       └── "Revisar formularios y navegación en pantalla pequeña: campos, botones y mensajes."
├── TAREA [11.5] Pruebas de usabilidad
│   ├── SUBTAREA [11.5.1] Encontrar y comprender una clase
│   │   └── "Encontrar una clase y comprender su costo, modalidad y horario."
│   ├── SUBTAREA [11.5.2] Solicitar e interpretar el estado
│   │   └── "Solicitar la clase e identificar si quedó pendiente o aceptada."
│   └── SUBTAREA [11.5.3] Consultar actividad y saldo
│       └── "Encontrar sus próximas sesiones y su saldo de créditos."
├── TAREA [11.6] Pruebas de aceptación
│   ├── SUBTAREA [11.6.1] Ciclo completo de aprendizaje
│   │   └── "Validar un escenario completo: una persona encuentra una clase, la solicita, la recibe y puede calificarla."
│   ├── SUBTAREA [11.6.2] Créditos de quien enseña
│   │   └── "Validar que quien enseña recibe los créditos correspondientes al completar la sesión."
│   └── SUBTAREA [11.6.3] Cancelación acordada
│       └── "Validar una cancelación y comprobar que su resultado respeta la regla de negocio acordada."
├── TAREA [11.7] Demo
│   ├── SUBTAREA [11.7.1] Presentación y demostración del MVP
│   ├── SUBTAREA [11.7.2] Acondicionar el repositorio y preparar los reportes de Git
│   ├── SUBTAREA [11.7.3] Preparar dos computadoras para la demo en vivo
│   ├── SUBTAREA [11.7.4] Preparar el replay de una reserva anticipada y su cancelación
│   └── SUBTAREA [11.7.5] Entregar y verificar el acceso a la aplicación funcionando para su evaluación
│       └── "Proporcionar el enlace de acceso y las instrucciones o cuentas de prueba necesarias; verificar que el profesor pueda ingresar y evaluar el producto."
├── TAREA [11.8] Documentación
│   ├── SUBTAREA [11.8.1] Narrativa de la iniciativa
│   ├── SUBTAREA [11.8.2] Diagrama de causa y efecto del problema
│   ├── SUBTAREA [11.8.3] Storytelling de la iniciativa
│   ├── SUBTAREA [11.8.4] Scope Canvas de la iniciativa
│   ├── SUBTAREA [11.8.5] Documentación de User Research: entrevistas, perfiles persona y mapas de empatía
│   ├── SUBTAREA [11.8.6] Benchmarking
│   ├── SUBTAREA [11.8.7] Diseño UX y los wireframes
│   ├── SUBTAREA [11.8.8] Workflows de la aplicación
│   ├── SUBTAREA [11.8.9] WBS
│   ├── SUBTAREA [11.8.10] User Story Map
│   ├── SUBTAREA [11.8.11] Product Backlog
│   ├── SUBTAREA [11.8.12] Detalle de las historias de usuario
│   ├── SUBTAREA [11.8.13] Detalle de los sprints y el Release Planning
│   ├── SUBTAREA [11.8.14] Reporte de estimaciones
│   ├── SUBTAREA [11.8.15] Matriz de riesgos
│   ├── SUBTAREA [11.8.16] Diagrama de arquitectura
│   └── SUBTAREA [11.8.17] Compartir los enlaces y accesos a los repositorios de GitHub
├── TAREA [11.9] Idear y realizar la retrospectiva del equipo y documentar sus resultados
│   └── "Registrar la dinámica ideada por el grupo, las conclusiones, los aprendizajes y las acciones de mejora; incorporar el resultado al informe final."
└── TAREA [11.10] Manuales
    ├── SUBTAREA [11.10.1] Manual del usuario
    └── SUBTAREA [11.10.2] Manual del administrador

```
