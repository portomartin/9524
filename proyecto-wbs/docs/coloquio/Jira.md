# Propuesta de carga en Jira — jerarquía de trabajo

Este archivo es el documento central de preparación para el tablero nuevo de Jira. Aquí se consolidan y revisan las épicas, historias, descripciones, criterios de aceptación, tareas, errores y relaciones que se acuerden. Primero se actualiza este documento; después se realiza la carga en Jira con el contenido revisado. No se considera enviado ningún elemento por el solo hecho de estar registrado aquí.

Estado: carga completa en Jira LER. El 8 de diciembre de 2026 se crearon y verificaron las 11 épicas, los cuatro sprints, los 75 elementos de segundo nivel y las 146 subtareas de la jerarquía. Se comprobaron las relaciones padre, responsables, estimaciones y sprints donde corresponden.

Fuente: [lista nueva recibida](wbs-fuente-original.txt). Relación con la [WBS jerarquizada](wbs-jerarquizada.md).

## Registro de carga en Jira

Destino: [proyecto LER — tablero 68](https://martinporto.atlassian.net/jira/software/projects/LER/boards/68/backlog).

Carga completada: 11 épicas, cuatro sprints, 75 historias y tareas de segundo nivel y 146 subtareas. Los títulos, descripciones disponibles, responsables, estimaciones y sprints se cargaron conforme a la jerarquía. Títulos de épicas con número y nombre; responsables asignados en el campo correspondiente. Los sprints se crearon en el tablero 68 con fechas de inicio y fin. Jira representa fechas y estado del sprint; los puntos de velocidad permanecen como referencia local y no se cargan como propiedad del sprint. Las claves de las épicas permiten continuar sin duplicarlas.

| Número local | Épica | Clave en Jira | Responsable |
| --- | --- | --- | --- |
| 1 | Sistema de usuarios y perfiles | [LER-1](https://martinporto.atlassian.net/browse/LER-1) | isugai@fi.uba.ar |
| 2 | Sistema de publicaciones | [LER-2](https://martinporto.atlassian.net/browse/LER-2) | isugai@fi.uba.ar |
| 3 | Sistema de búsqueda y descubrimiento de clases | [LER-3](https://martinporto.atlassian.net/browse/LER-3) | isugai@fi.uba.ar |
| 4 | Sistema de solicitudes y sesiones | [LER-4](https://martinporto.atlassian.net/browse/LER-4) | isugai@fi.uba.ar |
| 5 | Sistema de créditos virtuales | [LER-5](https://martinporto.atlassian.net/browse/LER-5) | isugai@fi.uba.ar |
| 6 | Sistema de historial | [LER-6](https://martinporto.atlassian.net/browse/LER-6) | isugai@fi.uba.ar |
| 7 | Sistema de calificaciones y reputación | [LER-7](https://martinporto.atlassian.net/browse/LER-7) | isugai@fi.uba.ar |
| 8 | Sistema de notificaciones | [LER-8](https://martinporto.atlassian.net/browse/LER-8) | isugai@fi.uba.ar |
| 9 | Panel de administración | [LER-9](https://martinporto.atlassian.net/browse/LER-9) | isugai@fi.uba.ar |
| 10 | Aplicación web integrada | [LER-10](https://martinporto.atlassian.net/browse/LER-10) | dpareja@fi.uba.ar |
| 11 | Entrega | [LER-11](https://martinporto.atlassian.net/browse/LER-11) | martinporto@gmail.com |


Historias cargadas bajo la épica 1. La relación padre se verificó consultando `parent = LER-1`; las diez aparecen como historias hijas. Todas tienen asignado Ignacio Agustín Sugai, Sprint 1 y los puntos indicados en la fuente.

| Número local | Historia en Jira | SP |
| --- | --- | ---: |
| 1.1 | [LER-12](https://martinporto.atlassian.net/browse/LER-12) | 5 |
| 1.2 | [LER-13](https://martinporto.atlassian.net/browse/LER-13) | 3 |
| 1.3 | [LER-14](https://martinporto.atlassian.net/browse/LER-14) | 1 |
| 1.4 | [LER-15](https://martinporto.atlassian.net/browse/LER-15) | 3 |
| 1.5 | [LER-16](https://martinporto.atlassian.net/browse/LER-16) | 3 |
| 1.6 | [LER-17](https://martinporto.atlassian.net/browse/LER-17) | 1 |
| 1.7 | [LER-18](https://martinporto.atlassian.net/browse/LER-18) | 5 |
| 1.8 | [LER-19](https://martinporto.atlassian.net/browse/LER-19) | 3 |
| 1.9 | [LER-20](https://martinporto.atlassian.net/browse/LER-20) | 3 |
| 1.10 | [LER-21](https://martinporto.atlassian.net/browse/LER-21) | 5 |
Subtareas de la épica 1. Las relaciones padre se verificaron con `parent in (LER-12, ..., LER-21)`. No llevan puntos propios; heredan la planificación de sprint de la historia.

| Número local | Subtarea en Jira | Responsable |
| --- | --- | --- |
| 1.1.1 | [LER-22](https://martinporto.atlassian.net/browse/LER-22) | dpareja |
| 1.1.2 | [LER-23](https://martinporto.atlassian.net/browse/LER-23) | isugai |
| 1.2.1 | [LER-24](https://martinporto.atlassian.net/browse/LER-24) | dpareja |
| 1.2.2 | [LER-25](https://martinporto.atlassian.net/browse/LER-25) | isugai |
| 1.3.1 | [LER-26](https://martinporto.atlassian.net/browse/LER-26) | dpareja |
| 1.3.2 | [LER-27](https://martinporto.atlassian.net/browse/LER-27) | isugai |
| 1.4.1 | [LER-28](https://martinporto.atlassian.net/browse/LER-28) | dpareja |
| 1.4.2 | [LER-29](https://martinporto.atlassian.net/browse/LER-29) | isugai |
| 1.5.1 | [LER-30](https://martinporto.atlassian.net/browse/LER-30) | dpareja |
| 1.5.2 | [LER-31](https://martinporto.atlassian.net/browse/LER-31) | isugai |
| 1.6.1 | [LER-32](https://martinporto.atlassian.net/browse/LER-32) | dpareja |
| 1.6.2 | [LER-33](https://martinporto.atlassian.net/browse/LER-33) | isugai |
| 1.7.1 | [LER-34](https://martinporto.atlassian.net/browse/LER-34) | dpareja |
| 1.7.2 | [LER-35](https://martinporto.atlassian.net/browse/LER-35) | isugai |
| 1.8.1 | [LER-36](https://martinporto.atlassian.net/browse/LER-36) | dpareja |
| 1.8.2 | [LER-37](https://martinporto.atlassian.net/browse/LER-37) | isugai |
| 1.9.1 | [LER-38](https://martinporto.atlassian.net/browse/LER-38) | dpareja |
| 1.9.2 | [LER-39](https://martinporto.atlassian.net/browse/LER-39) | isugai |
| 1.10.1 | [LER-40](https://martinporto.atlassian.net/browse/LER-40) | dpareja |
| 1.10.2 | [LER-41](https://martinporto.atlassian.net/browse/LER-41) | isugai |
Registro compacto de Jira para las épicas 2 a 5. Las claves dentro de cada rango siguen el orden de numeración local en esta jerarquía; las relaciones padre se verificaron en Jira.

| Épica | Elementos de segundo nivel | Subtareas |
| --- | --- | --- |
| 2. Publicaciones | 2.1–2.6 → LER-42–LER-47 | 2.1.1–2.5.2 → LER-76–LER-85 |
| 3. Búsqueda y descubrimiento | 3.1–3.10 → LER-48–LER-57 | 3.1.1–3.10.2 → LER-86–LER-104 |
| 4. Solicitudes y sesiones | 4.1–4.11 → LER-58–LER-68 | 4.1.1–4.11.2 → LER-105–LER-126 |
| 5. Créditos virtuales | 5.1–5.7 → LER-69–LER-75 | 5.1.1–5.1.2 y 5.7.1–5.7.2 → LER-127–LER-130 |

Verificación: Jira devuelve 34 elementos con padre LER-2 a LER-5 y 55 subtareas con padre dentro de LER-42 a LER-75. Los responsables y las estimaciones se guardaron en los campos correspondientes; las subtareas no tienen puntos propios.
| Épica | Elementos de segundo nivel | Subtareas |
| --- | --- | --- |
| 6. Historial | 6.1–6.3 → LER-131–LER-133 | 6.1.1–6.3.2 → LER-143–LER-147 |
| 7. Calificaciones y reputación | 7.1–7.5 → LER-134–LER-138 | 7.1.1–7.5.1 → LER-148–LER-155 |
| 8. Notificaciones | 8.1–8.4 → LER-139–LER-142 | 8.1.1–8.4.1 → LER-156–LER-162 |

Verificación: Jira devuelve 12 elementos con padre LER-6 a LER-8 y 20 subtareas con padre dentro de LER-131 a LER-142. Responsables, puntos y sprints coinciden con la jerarquía local; las subtareas no tienen puntos propios.
| Épica | Elementos de segundo nivel | Subtareas |
| --- | --- | --- |
| 9. Panel de administración | 9.1–9.2 → LER-163–LER-164 | 9.1.1–9.2.2 → LER-182–LER-185 |
| 10. Aplicación web integrada | 10.1–10.7 → LER-165–LER-171 | — |
| 11. Entrega | 11.1–11.10 → LER-172–LER-181 | 11.1.1–11.8.17 y 11.10.1–11.10.2 → LER-186–LER-232 |

Verificación: Jira devuelve 19 elementos con padre LER-9 a LER-11 y 51 subtareas con padre dentro de LER-163 a LER-181. Las 47 subtareas de pruebas, demo, documentación y manuales tienen las asignaciones acordadas; las cuatro subtareas de administración también están asignadas a Frontend y Backend. Las descripciones de los casos de prueba quedaron cargadas en cada subtarea. La retrospectiva es una tarea de dos niveles, según el árbol acordado.




| Tipo | Nombre | ID Jira | Fechas registradas |
| --- | --- | ---: | --- |
| — | Sprint 1 | 72 | 24/09/2026 09:00 a 08/10/2026 09:00 (Buenos Aires) |
| — | Sprint 2 | 73 | 08/10/2026 09:00 a 22/10/2026 09:00 (Buenos Aires) |
| — | Sprint 3 | 74 | 22/10/2026 09:00 a 05/11/2026 09:00 (Buenos Aires) |
| — | Sprint 4 | 75 | 05/11/2026 09:00 a 27/11/2026 09:00 (Buenos Aires) |

## Organización propuesta

- Cada sistema o componente se representa como una épica.
- Las necesidades de usuarios y administración se representan como historias, con título y descripción.
- Los comportamientos redactados como «Como sistema…» se proponen provisionalmente como tareas funcionales. No son nuevas reglas: se conserva el texto recibido. Antes de la carga se revisará si conviene integrarlos como criterios de aceptación de otras historias.
- Las cuatro tareas técnicas de la fuente se representan como tareas de Aplicación web integrada, numeradas del 10.4 al 10.7.
- En los bloques de la nueva fuente, las historias y tareas dependen directamente de su épica. En Entrega, cada uno de los seis tipos de pruebas es una tarea directa de la épica y sus casos son subtareas. Demo, Documentación y Manuales conservan su desglose; Retrospectiva permanece como tarea. No se agrega un nivel Feature.
- Numeración propia de esta jerarquía: épicas del 1 al 11; historias y tareas como N.1, N.2; subtareas como N.1.1, N.1.2. Cada nivel comienza en 1 dentro de su padre. Estos números no son claves de Jira. La fuente original y la WBS conservan por ahora su numeración anterior.
- El sprint se anota al final de cada elemento como metadato local entre llaves, separado del título. Al cargar en Jira, se utilizará para organizar y asignar el sprint donde corresponda; no se incluirá en títulos ni descripciones. En épicas expresa planificación; las subtareas siguen el sprint de su historia o tarea padre.
- Asignaciones confirmadas por el usuario, incluyendo todos los descendientes: Sprint 1 para las épicas 1 (Usuarios y perfiles), 2 (Publicaciones) y 10 (Aplicación web integrada); Sprint 2 para las épicas 3 (Búsqueda y descubrimiento de clases) y 5 (Créditos virtuales); Sprint 3 para las épicas 4 (Solicitudes y sesiones) y 6 (Historial); Sprint 4 para las épicas 7 (Calificaciones y reputación), 8 (Notificaciones), 9 (Panel de administración) y 11 (Entrega). Todas las épicas y sus descendientes tienen sprint confirmado por el usuario.
- No se crean errores preventivos: ese tipo se usará para fallas detectadas.
- Asignaciones locales tentativas indicadas por el usuario: todas las subtareas de Frontend tienen como responsable a **dpareja@fi.uba.ar** (usuario indicado: `dpareja`) y todas las subtareas de Backend, a **isugai@fi.uba.ar** (nombre indicado previamente: `IGNACIO AGUSTIN SUGAI`). Los nombres se conservan exactamente como fueron indicados; se resolverán sus cuentas al preparar la carga. Las 23 subtareas de pruebas de Entrega (11.1 a 11.6) tienen como responsable a **fbogovic@fi.uba.ar**; sus seis tareas padre tienen el mismo responsable. Las 17 subtareas del bloque Documentación (11.8) tienen como responsable a **martinporto@gmail.com**; su tarea padre tiene el mismo responsable. En Aplicación web integrada, los ítems 10.1, 10.2 y 10.7 se asignan a **dpareja@fi.uba.ar**; 10.5 y 10.6, a **isugai@fi.uba.ar**. Las cinco subtareas de Demo (11.7) se asignan a **isugai@fi.uba.ar**; su tarea padre tiene el mismo responsable. Los ítems 10.3 y 10.4 se asignan a **dpareja@fi.uba.ar**; 2.6 y 5.2–5.6, a **isugai@fi.uba.ar**; los manuales 11.10.1 y 11.10.2, a **martinporto@gmail.com**. La tarea 11.9 (Retrospectiva) se asigna a **nallende@fi.uba.ar**. Todos los ítems atómicos tienen responsable local tentativo. Las 52 historias padre de las épicas 1 a 9 se asignan a **isugai@fi.uba.ar**, conservando los responsables de sus subtareas. Las épicas 1 a 9 se asignan a **isugai@fi.uba.ar**; la épica 10, a **dpareja@fi.uba.ar**; la épica 11, a **martinporto@gmail.com**. Todos los elementos de la jerarquía tienen responsable local tentativo. Tras crear el tablero, los cambios de responsable realizados por el equipo en Jira se podrán sincronizar de vuelta a este documento.
- Las 52 historias de las épicas 1 a 9 se desglosan en subtareas Frontend y/o Backend según corresponda. La épica 10 y Entrega conservan su desglose. La historia se completa cuando sus partes funcionan integradas y cumplen los criterios de aceptación acordados.
- Trabajo compartido: 3.7 consume la búsqueda y filtros de 3.1–3.6; 6.2 utiliza la identificación de participación de 6.1; 7.2 envía las estrellas mediante el registro de 7.1; 7.5 reutiliza la consulta de promedio de 7.4. No se duplican esas implementaciones de backend. La historia 8.4 solo requiere backend.
- Integraciones: 2.1 y 2.2 comparten el formulario y la creación de publicaciones; 4.1 integra la selección de horario de 4.2; la aceptación y cancelación de sesiones se coordinan con las tareas 5.3 y 5.4 de créditos. El envío de calificaciones reúne 7.1, 7.2 y 7.3. Cada subtarea cubre su parte del flujo compartido, sin crear endpoints o componentes duplicados por historia.
- Definiciones pendientes: acordar los criterios de recomendaciones de 3.10 y las condiciones y plazos de cancelación de 4.10 antes de implementar esas reglas; los títulos de las subtareas no establecen reglas nuevas. Las tareas funcionales existentes de publicaciones y créditos mantienen su alcance y no reciben un desglose adicional en esta revisión.

Inventario propuesto: 11 épicas, 55 historias, 20 tareas y 146 subtareas. Cada frase de la nueva fuente está representada individualmente en el árbol de esta primera versión; las posibles fusiones quedan pendientes. Del tablero anterior se incorpora únicamente Entrega, que ahora es la épica 11.

Entrega (épica 11; antigua sección 4): contenido recuperado del tablero anterior y consolidado aquí. El árbol ya no utiliza sus claves ni depende de sus responsables o estados. Los códigos del árbol son identificadores locales de la nueva jerarquía. «Paquete de pruebas» queda como agrupación de la WBS, sin ticket adicional en esta propuesta. Se mantienen fuera el elemento de prueba «test» y la entrada histórica «Registro de errores corregidos», no incorporados al alcance acordado.

Para las pruebas: los 23 casos se muestran con su comprobación esperada debajo. Registrar al ejecutarlos el resultado y la evidencia, junto con la persona, fecha, versión y entorno utilizados; esta preparación no acredita ejecución. Si una regla está pendiente, no asumir el resultado: dejar el caso bloqueado. En seguridad se debe comprobar el rechazo de la acción restringida, no solo que el botón esté oculto; en compatibilidad registrar navegadores y dispositivos; en usabilidad registrar la ayuda y dificultades observadas; en aceptación registrar la decisión del responsable. Estos criterios comunes se aplican a todos los casos correspondientes.

## Capacidad planificada del equipo

Supuestos de planificación indicados por el usuario:

- Equipo previsto: **6 personas programando**.
- Dedicación prevista: **4 horas por persona y por día hábil**.
- Sprint estándar: **10 días hábiles**.
- Capacidad nominal de un sprint estándar: **6 × 10 × 4 = 240 horas-persona**.

Esta capacidad expresa disponibilidad prevista, no horas ejecutadas ni una velocidad histórica. No se aplica un descuento por reuniones, ausencias o imprevistos porque todavía no se acordó uno. El Sprint 4 tiene un calendario más extenso y su capacidad en horas se revisará según los días de disponibilidad efectiva; no se limita automáticamente a los 10 días del sprint estándar.

Las horas no se convierten directamente a story points. Una hipótesis de 60 SP por sprint estándar equivaldría, en promedio agregado, a 240 / 60 = 4 horas-persona nominales por punto; es una comparación de planificación, no una equivalencia fija para estimar historias ni una velocidad demostrada. Se adopta como hipótesis de planificación una velocidad inicial estimada de 60 SP por sprint estándar; se conserva la estimación independiente de cada historia y tarea.

## Calendario de sprints

Calendario acordado con el usuario a partir de las fechas del tablero anterior. Se toma 2026 como año por el contexto de la entrega. Los períodos incluyen tanto el día de inicio como el último día indicado, sin superposición: el día en que comienza un nuevo sprint pertenece a ese sprint.

| Sprint | Fecha de inicio | Último día incluido | Velocidad inicial estimada (SP por sprint) |
| --- | --- | --- | ---: |
| Sprint 1 | 24 de septiembre de 2026 | 7 de octubre de 2026 | 60 |
| Sprint 2 | 8 de octubre de 2026 | 21 de octubre de 2026 | 60 |
| Sprint 3 | 22 de octubre de 2026 | 4 de noviembre de 2026 | 60 |
| Sprint 4 | 5 de noviembre de 2026 | 26 de noviembre de 2026 | 90 |

Se adopta una referencia de **60 SP por sprint estándar de dos semanas**. Para el Sprint 4 se propone **90 SP**, tomando aproximadamente tres semanas de trabajo como referencia (60 × 1.5); no es un cómputo exacto de días disponibles del calendario ni contempla feriados o ausencias. Su disponibilidad efectiva debe comprobarse al planificar la ejecución.

Total de referencia: **270 SP**. Son valores iniciales de planificación pendientes de validación, separados de la carga estimada de **245 SP**. La velocidad observada se determina con los puntos efectivamente completados. Estas referencias sustituyen las anteriores de 20/20/20/30 y las referencias intermedias de 65/50/55 SP, sin cambiar fechas, asignaciones ni estimaciones individuales.

## Estimación con camisetas — sprints 1 a 4

**Historia pivote: [1.8], gestionar los conocimientos que puedo enseñar indicando su nivel, de talle S = 3 SP.** Incluye selección y edición en frontend, consulta, validación y persistencia en backend e integración. Las demás historias y tareas se comparan contra este alcance completo.

| Talle | Story points | Relación orientativa con el pivote |
| --- | ---: | --- |
| XS | 1 | Consulta simple, ajuste pequeño o extensión de trabajo compartido. |
| S | 3 | Alcance similar al pivote: flujo acotado con interfaz y persistencia. |
| M | 5 | Mayor validación, integración o complejidad que el pivote. |
| L | 8 | Varias condiciones o mayor incertidumbre; requiere revisar reglas. |
| XL | 13 | Flujo considerablemente mayor que el pivote; revisar su desglose antes de ejecutar. |
| XXL | 20 | Alcance demasiado amplio para estimarlo con confianza sin revisión adicional. |

Los metadatos `{Talle: S}` y `{SP: 3}` se anotan únicamente en historias y tareas de segundo nivel; `{Pivote}` identifica la historia de referencia. Las subtareas y las épicas no reciben puntos propios: los puntos del padre incluyen todo su trabajo, sin sumarlo nuevamente. Los metadatos no forman parte de los títulos ni las descripciones; los puntos se trasladarán al campo de estimación de Jira donde corresponda.

La escala reemplaza la estimación anterior de 0.5, 1, 2, 3 y 5 SP. Se reestimó por comparación con el pivote, considerando complejidad relativa, reutilización e incertidumbre; no mediante una conversión uniforme ni forzando sumas cercanas a 20. Las valoraciones son preliminares y no equivalen a horas ni acreditan ejecución.

| Sprint | Ítems estimados | Total estimado (SP) | Velocidad inicial estimada (SP) | Carga menos referencia (SP) |
| --- | ---: | ---: | ---: | ---: |
| Sprint 1 | 23 | 63 | 60 | +3 |
| Sprint 2 | 17 | 50 | 60 | -10 |
| Sprint 3 | 14 | 54 | 60 | -6 |
| Sprint 4 | 21 | 78 | 90 | -12 |

Total de los cuatro sprints: **245 SP**, distribuidos entre **75 historias y tareas**, frente a una referencia planificada de **270 SP**. La diferencia agregada es de **25 SP por debajo** de la referencia. El Sprint 1 queda 3 SP por encima de su referencia; los demás quedan por debajo. Esta comparación no certifica capacidad ni garantiza ejecución. El margen anterior de ±20 % sobre 20 SP deja de aplicarse al cambiar de escala.

Distribución de talles de los ítems estimados (incluye historias y tareas):

| Talle | SP unitarios | Cantidad de ítems | Total SP |
| --- | ---: | ---: | ---: |
| XS | 1 | 25 | 25 |
| S | 3 | 29 | 87 |
| M | 5 | 15 | 75 |
| L | 8 | 4 | 32 |
| XL | 13 | 2 | 26 |
| XXL | 20 | 0 | 0 |
| **Total** | — | **75** | **245** |

Criterios y dependencias a revisar:

- Sprint 4: Calificaciones suma 9 SP; Notificaciones, 12 SP; Administración, 6 SP; Entrega, 51 SP. Los puntos de Entrega incluyen todas sus subtareas, sin puntuarlas por separado.
- Calificación: 7.1 puntúa el flujo de registro; 7.2 y 7.3 son extensiones pequeñas del mismo flujo. La historia 7.5 reutiliza la consulta de reputación de 7.4. No se cuenta otra vez la implementación compartida.
- Notificaciones: 8.1 cubre generación y presentación; 8.2 cubre su consulta y 8.3 la lectura. El correo 8.4 se estima reutilizando la infraestructura de envío de recuperación de contraseña, con sus propios eventos y contenido, sin suponer un canal en tiempo real.
- Entrega: las pruebas funcionales se estiman L = 8 SP por sus ocho casos; integración, seguridad, compatibilidad y usabilidad, S = 3 SP cada una por su alcance manual acotado; aceptación, M = 5 SP por los escenarios completos y la decisión de aceptación. Se incluye ejecución y evidencia; corregir defectos de alcance desconocido no se considera cubierto automáticamente.
- Documentación se estima XL = 13 SP por sus 17 entregables y su revisión conjunta; el acceso a GitHub es una parte pequeña incluida. Se toma como preparación y actualización de los artefactos del proyecto, no como investigación íntegra desde cero. Revisar el punto de partida real antes de cerrar esta valoración. Demo y Manuales se estiman M = 5 SP cada uno; Retrospectiva, S = 3 SP. Las estimaciones no acreditan que esos trabajos estén hechos.

- La historia 3.7 puntúa la presentación de resultados; las consultas y filtros se estiman en 3.1–3.6. Se reutilizan las consultas de 6.1 para 6.2 y las piezas compartidas ya identificadas en el desglose.
- En la épica 10, acceso, navegación y uso en dispositivos tienen una valoración pequeña por su solapamiento con 10.4–10.7. Esas tareas puntúan la implementación transversal una sola vez; las historias puntúan la comprobación integrada de su necesidad. Revisar esta división antes de cerrar las estimaciones para evitar contar dos veces el mismo trabajo.
- Las tareas de créditos puntúan el comportamiento del saldo y sus movimientos. Aceptación y cancelación de solicitudes/sesiones puntúan sus estados, permisos y coordinación; no vuelven a estimar el desarrollo interno de créditos.
- La reserva y transferencia de créditos del Sprint 2 dependen de eventos del ciclo de sesiones, previsto en Sprint 3. Su estimación contempla preparar y verificar esas operaciones; la integración completa requiere revisar la secuencia entre ambos sprints.
- La comunicación entre participantes (4.11) se estima XL = 13 SP por integrar mensajes, persistencia, permisos y dos cuentas; conserva su alcance sin agregar comunicación en tiempo real.
- La validación de contenido (2.6), las recomendaciones (3.10) y las condiciones de cancelación (4.10) conservan definiciones pendientes. Sus puntos son provisionales hasta acordar las reglas; no se presupone un mecanismo de moderación ni un algoritmo específico.

## Priorización MoSCoW — Product Backlog (Épicas 1 a 10)

Clasificación acordada con el usuario para el Product Backlog de producto (**65 ítems** de las épicas `1` a `10`, equivalentes a **194 SP**). La épica `11` (*Entrega*, 10 tareas, 51 SP) se gestiona como cierre académico/proyecto y queda fuera del Product Backlog de producto. Los metadatos `{MoSCoW: Must}`, `{MoSCoW: Should}` y `{MoSCoW: Could}` se registran en los elementos de segundo nivel de las épicas 1 a 10.

| Prioridad MoSCoW | Cantidad de ítems | Total SP | % sobre Product Backlog | Criterio de clasificación |
| --- | ---: | ---: | ---: | --- |
| **Must-Have** | 40 | 109 | 56 % | Indispensable para el funcionamiento del MVP (acceso web, cuentas, perfiles, publicaciones con validación, búsqueda y filtros base, flujo core de solicitudes/agenda y motor de créditos). |
| **Should-Have** | 19 | 56 | 29 % | Importante para completar la experiencia (recuperación de clave, filtros por horarios/compatibilidad, paginación, cancelación de sesión, historial, calificaciones y reputación, notificaciones in-app, denuncias y responsive). |
| **Could-Have** | 6 | 29 | 15 % | Deseable de valor agregado sin bloquear la viabilidad del MVP (recomendaciones `3.10`, mensajería `4.11`, distinción profesor/alumno `6.2`, comentario en calificación `7.3`, marcar leída `8.3` y avisos por correo `8.4`). |
| **Total Product Backlog** | **65** | **194** | **100 %** | Épicas 1 a 10 (55 historias + 10 tareas técnicas/funcionales). |

## Jerarquía propuesta para Jira

```text
ÉPICA [1]: Sistema de usuarios y perfiles {Sprint 1} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [1.1]: Registrarme en la plataforma ingresando mis datos personales {Sprint 1} {Talle: M} {SP: 5} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero registrarme en la plataforma ingresando mis datos personales para crear una cuenta y comenzar a utilizar Lerna."
│   ├── SUBTAREA [1.1.1]: Frontend: Formulario de registro y envío de datos {Sprint 1} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [1.1.2]: Backend: Validación y creación de la cuenta de usuario {Sprint 1} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [1.2]: Iniciar sesión con mi correo electrónico y contraseña {Sprint 1} {Talle: S} {SP: 3} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario registrado, quiero iniciar sesión con mi correo electrónico y contraseña para acceder a mi cuenta."
│   ├── SUBTAREA [1.2.1]: Frontend: Formulario de acceso y gestión de la sesión en la interfaz {Sprint 1} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [1.2.2]: Backend: Autenticación con correo y contraseña {Sprint 1} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [1.3]: Cerrar sesión {Sprint 1} {Talle: XS} {SP: 1} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario autenticado, quiero cerrar sesión para finalizar mi acceso a la plataforma y proteger mi cuenta."
│   ├── SUBTAREA [1.3.1]: Frontend: Acción de cierre y limpieza de la sesión en la interfaz {Sprint 1} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [1.3.2]: Backend: Finalización de la sesión según el mecanismo de autenticación utilizado {Sprint 1} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [1.4]: Solicitar la recuperación de mi contraseña mediante mi correo electrónico {Sprint 1} {Talle: S} {SP: 3} {MoSCoW: Should} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero solicitar la recuperación de mi contraseña mediante mi correo electrónico para recuperar el acceso a mi cuenta si la olvidé."
│   ├── SUBTAREA [1.4.1]: Frontend: Formulario de solicitud de recuperación y mensajes de respuesta {Sprint 1} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [1.4.2]: Backend: Generación del enlace de recuperación y envío por correo {Sprint 1} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [1.5]: Establecer una nueva contraseña mediante el enlace de recuperación recibido {Sprint 1} {Talle: S} {SP: 3} {MoSCoW: Should} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero establecer una nueva contraseña mediante el enlace de recuperación recibido para volver a acceder a mi cuenta."
│   ├── SUBTAREA [1.5.1]: Frontend: Formulario para establecer la nueva contraseña {Sprint 1} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [1.5.2]: Backend: Validación del enlace y actualización de la contraseña {Sprint 1} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [1.6]: Visualizar mi perfil {Sprint 1} {Talle: XS} {SP: 1} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero visualizar mi perfil para consultar mi información personal y los conocimientos asociados a mi cuenta."
│   ├── SUBTAREA [1.6.1]: Frontend: Vista del perfil y sus conocimientos asociados {Sprint 1} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [1.6.2]: Backend: Consulta de los datos del perfil y sus conocimientos {Sprint 1} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [1.7]: Modificar mi información personal y mi imagen de perfil {Sprint 1} {Talle: M} {SP: 5} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero modificar mi información personal y mi imagen de perfil para mantener mis datos actualizados."
│   ├── SUBTAREA [1.7.1]: Frontend: Edición de datos personales e imagen de perfil {Sprint 1} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [1.7.2]: Backend: Validación y persistencia de los cambios del perfil y su imagen {Sprint 1} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [1.8]: Seleccionar y modificar los conocimientos que puedo enseñar, indicando mi nivel de conocimiento, {Sprint 1} {Talle: S} {SP: 3} {Pivote} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero seleccionar y modificar los conocimientos que puedo enseñar, indicando mi nivel de conocimiento, para que otros usuarios puedan conocer qué puedo enseñar."
│   ├── SUBTAREA [1.8.1]: Frontend: Selección y edición de conocimientos para enseñar y su nivel {Sprint 1} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [1.8.2]: Backend: Consulta y persistencia de conocimientos para enseñar y su nivel {Sprint 1} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [1.9]: Seleccionar y modificar los conocimientos que deseo aprender, indicando mi nivel de conocimiento actual y el nivel que deseo alcanzar, {Sprint 1} {Talle: S} {SP: 3} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero seleccionar y modificar los conocimientos que deseo aprender, indicando mi nivel de conocimiento actual y el nivel que deseo alcanzar, para encontrar usuarios que puedan enseñármelos."
│   ├── SUBTAREA [1.9.1]: Frontend: Selección de conocimientos para aprender y niveles actual y deseado {Sprint 1} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [1.9.2]: Backend: Consulta y persistencia de conocimientos para aprender y sus niveles {Sprint 1} {Responsable: isugai@fi.uba.ar}
└── HISTORIA [1.10]: Indicar mis días y horarios disponibles {Sprint 1} {Talle: M} {SP: 5} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
    ├── "Como usuario, quiero indicar mis días y horarios disponibles para que el sistema pueda encontrar coincidencias con publicaciones de clases de otros usuarios."
    ├── SUBTAREA [1.10.1]: Frontend: Editor de días y franjas horarias disponibles {Sprint 1} {Responsable: dpareja@fi.uba.ar}
    └── SUBTAREA [1.10.2]: Backend: Validación y persistencia de la disponibilidad horaria {Sprint 1} {Responsable: isugai@fi.uba.ar}

ÉPICA [2]: Sistema de publicaciones {Sprint 1} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [2.1]: Crear una publicación {Sprint 1} {Talle: S} {SP: 3} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero crear una publicación para ofrecer un conocimiento que puedo enseñar a otros usuarios."
│   ├── SUBTAREA [2.1.1]: Frontend: Flujo de creación y envío de la publicación {Sprint 1} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [2.1.2]: Backend: Creación de la publicación asociada a su propietario {Sprint 1} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [2.2]: Definir la descripción, categoría, nivel, modalidad, duración y valor en créditos de mi publicación {Sprint 1} {Talle: S} {SP: 3} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero definir la descripción, categoría, nivel, modalidad, duración y valor en créditos de mi publicación para informar las características de la clase que ofrezco."
│   ├── SUBTAREA [2.2.1]: Frontend: Campos de descripción, categoría, nivel, modalidad, duración y créditos {Sprint 1} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [2.2.2]: Backend: Validación y persistencia de los campos de la publicación {Sprint 1} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [2.3]: Visualizar mis publicaciones {Sprint 1} {Talle: XS} {SP: 1} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero visualizar mis publicaciones para consultar las clases que estoy ofreciendo en la plataforma."
│   ├── SUBTAREA [2.3.1]: Frontend: Listado de publicaciones propias {Sprint 1} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [2.3.2]: Backend: Consulta de publicaciones del usuario autenticado {Sprint 1} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [2.4]: Modificar la información de mis publicaciones {Sprint 1} {Talle: S} {SP: 3} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero modificar la información de mis publicaciones para mantener actualizadas las características de las clases que ofrezco."
│   ├── SUBTAREA [2.4.1]: Frontend: Edición de publicaciones y presentación de resultados {Sprint 1} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [2.4.2]: Backend: Actualización de publicaciones con control de propiedad {Sprint 1} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [2.5]: Eliminar mis publicaciones {Sprint 1} {Talle: XS} {SP: 1} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero eliminar mis publicaciones para dejar de ofrecer una clase en la plataforma."
│   ├── SUBTAREA [2.5.1]: Frontend: Acción de eliminación y actualización del listado {Sprint 1} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [2.5.2]: Backend: Eliminación de publicaciones con control de propiedad {Sprint 1} {Responsable: isugai@fi.uba.ar}
└── TAREA [2.6]: Validar el contenido de las publicaciones {Sprint 1} {Talle: M} {SP: 5} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
    └── "Como sistema, quiero validar el contenido de las publicaciones para detectar contenido que incumpla las normas de la plataforma y evitar su publicación."

ÉPICA [3]: Sistema de búsqueda y descubrimiento de clases {Sprint 2} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [3.1]: Buscar publicaciones por nombre o término {Sprint 2} {Talle: S} {SP: 3} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero buscar publicaciones por nombre o término para encontrar clases relacionadas con los conocimientos que deseo aprender."
│   ├── SUBTAREA [3.1.1]: Frontend: Entrada del término de búsqueda y envío de la consulta {Sprint 2} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [3.1.2]: Backend: Consulta de publicaciones por nombre o término {Sprint 2} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [3.2]: Filtrar las publicaciones por categoría y subcategoría {Sprint 2} {Talle: S} {SP: 3} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero filtrar las publicaciones por categoría y subcategoría para encontrar clases de áreas específicas."
│   ├── SUBTAREA [3.2.1]: Frontend: Selectores de categoría y subcategoría conectados a la búsqueda {Sprint 2} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [3.2.2]: Backend: Filtrado de publicaciones por categoría y subcategoría {Sprint 2} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [3.3]: Filtrar las publicaciones por nivel {Sprint 2} {Talle: XS} {SP: 1} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero filtrar las publicaciones por nivel para encontrar clases que correspondan al nivel que busco."
│   ├── SUBTAREA [3.3.1]: Frontend: Selector de nivel conectado a la búsqueda {Sprint 2} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [3.3.2]: Backend: Filtrado de publicaciones por nivel {Sprint 2} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [3.4]: Filtrar las publicaciones por modalidad {Sprint 2} {Talle: XS} {SP: 1} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero filtrar las publicaciones por modalidad para encontrar clases que se adapten a la modalidad que prefiero."
│   ├── SUBTAREA [3.4.1]: Frontend: Selector de modalidad conectado a la búsqueda {Sprint 2} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [3.4.2]: Backend: Filtrado de publicaciones por modalidad {Sprint 2} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [3.5]: Filtrar las publicaciones por días y rango horario {Sprint 2} {Talle: M} {SP: 5} {MoSCoW: Should} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero filtrar las publicaciones por días y rango horario para encontrar clases que coincidan con los momentos en los que puedo asistir."
│   ├── SUBTAREA [3.5.1]: Frontend: Selección de días y rango horario conectada a la búsqueda {Sprint 2} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [3.5.2]: Backend: Filtrado de publicaciones por días y rango horario {Sprint 2} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [3.6]: Filtrar las publicaciones según su compatibilidad horaria {Sprint 2} {Talle: M} {SP: 5} {MoSCoW: Should} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero filtrar las publicaciones según su compatibilidad horaria para encontrar clases cuyos horarios coincidan con mi disponibilidad."
│   ├── SUBTAREA [3.6.1]: Frontend: Control de compatibilidad horaria conectado a la búsqueda {Sprint 2} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [3.6.2]: Backend: Detección y filtrado de coincidencias con la disponibilidad del usuario {Sprint 2} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [3.7]: Visualizar las publicaciones que coinciden con mi búsqueda y filtros {Sprint 2} {Talle: XS} {SP: 1} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero visualizar las publicaciones que coinciden con mi búsqueda y filtros para conocer las clases disponibles."
│   └── SUBTAREA [3.7.1]: Frontend: Listado de resultados y estados de carga, vacío y error {Sprint 2} {Responsable: dpareja@fi.uba.ar}
├── HISTORIA [3.8]: Consultar la información detallada de una publicación {Sprint 2} {Talle: XS} {SP: 1} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero consultar la información detallada de una publicación para conocer las características de la clase antes de solicitarla."
│   ├── SUBTAREA [3.8.1]: Frontend: Vista del detalle de una publicación {Sprint 2} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [3.8.2]: Backend: Consulta de la información detallada de una publicación {Sprint 2} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [3.9]: Navegar por los resultados de búsqueda mediante páginas {Sprint 2} {Talle: S} {SP: 3} {MoSCoW: Should} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero navegar por los resultados de búsqueda mediante páginas para consultar las publicaciones disponibles."
│   ├── SUBTAREA [3.9.1]: Frontend: Controles de paginación conservando la búsqueda y los filtros {Sprint 2} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [3.9.2]: Backend: Paginación de resultados y datos necesarios para navegar las páginas {Sprint 2} {Responsable: isugai@fi.uba.ar}
└── HISTORIA [3.10]: Visualizar publicaciones de clases recomendadas según mis conocimientos e intereses {Sprint 2} {Talle: L} {SP: 8} {MoSCoW: Could} {Responsable: isugai@fi.uba.ar}
    ├── "Como usuario, quiero visualizar publicaciones de clases recomendadas según mis conocimientos e intereses para descubrir oportunidades de aprendizaje."
    ├── SUBTAREA [3.10.1]: Frontend: Presentación de clases recomendadas {Sprint 2} {Responsable: dpareja@fi.uba.ar}
    └── SUBTAREA [3.10.2]: Backend: Selección de recomendaciones según conocimientos e intereses, con criterios por definir {Sprint 2} {Responsable: isugai@fi.uba.ar}

ÉPICA [4]: Sistema de solicitudes y sesiones {Sprint 3} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [4.1]: Enviar una solicitud {Sprint 3} {Talle: M} {SP: 5} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero enviar una solicitud para recibir una clase de otro usuario y coordinar un intercambio."
│   ├── SUBTAREA [4.1.1]: Frontend: Acción y envío de la solicitud de clase {Sprint 3} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [4.1.2]: Backend: Creación de la solicitud y asociación de sus participantes {Sprint 3} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [4.2]: Seleccionar uno de los horarios disponibles de la publicación al solicitar una clase {Sprint 3} {Talle: S} {SP: 3} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero seleccionar uno de los horarios disponibles de la publicación al solicitar una clase para elegir cuándo realizar la sesión."
│   ├── SUBTAREA [4.2.1]: Frontend: Selección del horario de la publicación al solicitar la clase {Sprint 3} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [4.2.2]: Backend: Consulta de horarios disponibles y validación del horario solicitado {Sprint 3} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [4.3]: Consultar las solicitudes pendientes que recibí {Sprint 3} {Talle: XS} {SP: 1} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero consultar las solicitudes pendientes que recibí para conocer quiénes quieren tomar mis clases."
│   ├── SUBTAREA [4.3.1]: Frontend: Listado de solicitudes recibidas pendientes {Sprint 3} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [4.3.2]: Backend: Consulta de solicitudes pendientes del destinatario autenticado {Sprint 3} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [4.4]: Aceptar una solicitud recibida {Sprint 3} {Talle: L} {SP: 8} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero aceptar una solicitud recibida para confirmar la realización de una sesión."
│   ├── SUBTAREA [4.4.1]: Frontend: Acción de aceptación y actualización del estado visible {Sprint 3} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [4.4.2]: Backend: Validación y aceptación de la solicitud con confirmación de la sesión {Sprint 3} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [4.5]: Rechazar una solicitud recibida {Sprint 3} {Talle: XS} {SP: 1} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero rechazar una solicitud recibida para no realizar el intercambio propuesto."
│   ├── SUBTAREA [4.5.1]: Frontend: Acción de rechazo y actualización del estado visible {Sprint 3} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [4.5.2]: Backend: Validación y rechazo de la solicitud recibida {Sprint 3} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [4.6]: Consultar las solicitudes que envié y que todavía están pendientes {Sprint 3} {Talle: XS} {SP: 1} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero consultar las solicitudes que envié y que todavía están pendientes para conocer cuáles esperan una respuesta."
│   ├── SUBTAREA [4.6.1]: Frontend: Listado de solicitudes enviadas pendientes {Sprint 3} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [4.6.2]: Backend: Consulta de solicitudes pendientes del solicitante autenticado {Sprint 3} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [4.7]: Cancelar una solicitud enviada que todavía está pendiente {Sprint 3} {Talle: S} {SP: 3} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero cancelar una solicitud enviada que todavía está pendiente para dejar sin efecto el intercambio solicitado."
│   ├── SUBTAREA [4.7.1]: Frontend: Acción de cancelación de una solicitud pendiente {Sprint 3} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [4.7.2]: Backend: Validación y cancelación de la solicitud por su solicitante {Sprint 3} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [4.8]: Consultar las sesiones aceptadas en mi agenda {Sprint 3} {Talle: M} {SP: 5} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero consultar las sesiones aceptadas en mi agenda para organizar los intercambios que tengo programados."
│   ├── SUBTAREA [4.8.1]: Frontend: Agenda de sesiones aceptadas {Sprint 3} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [4.8.2]: Backend: Consulta de sesiones aceptadas del participante autenticado {Sprint 3} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [4.9]: Consultar los detalles de una sesión de mi agenda {Sprint 3} {Talle: XS} {SP: 1} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero consultar los detalles de una sesión de mi agenda para conocer la información del intercambio acordado."
│   ├── SUBTAREA [4.9.1]: Frontend: Vista del detalle de una sesión de la agenda {Sprint 3} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [4.9.2]: Backend: Consulta del detalle de una sesión con control de acceso del participante {Sprint 3} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [4.10]: Cancelar una sesión aceptada respetando las condiciones y plazos establecidos {Sprint 3} {Talle: L} {SP: 8} {MoSCoW: Should} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero cancelar una sesión aceptada respetando las condiciones y plazos establecidos para dejar sin efecto el intercambio."
│   ├── SUBTAREA [4.10.1]: Frontend: Acción de cancelación y presentación de las condiciones aplicables {Sprint 3} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [4.10.2]: Backend: Validación de condiciones y plazos acordados y cancelación de la sesión {Sprint 3} {Responsable: isugai@fi.uba.ar}
└── HISTORIA [4.11]: Intercambiar mensajes con el otro participante de una sesión {Sprint 3} {Talle: XL} {SP: 13} {MoSCoW: Could} {Responsable: isugai@fi.uba.ar}
    ├── "Como usuario, quiero intercambiar mensajes con el otro participante de una sesión para coordinar los detalles del encuentro."
    ├── SUBTAREA [4.11.1]: Frontend: Interfaz de consulta y envío de mensajes de la sesión {Sprint 3} {Responsable: dpareja@fi.uba.ar}
    └── SUBTAREA [4.11.2]: Backend: Consulta, envío y persistencia de mensajes con control de participantes {Sprint 3} {Responsable: isugai@fi.uba.ar}

ÉPICA [5]: Sistema de créditos virtuales {Sprint 2} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [5.1]: Consultar mi saldo de créditos disponibles, reservados y totales {Sprint 2} {Talle: XS} {SP: 1} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero consultar mi saldo de créditos disponibles, reservados y totales para conocer los recursos que tengo en la plataforma."
│   ├── SUBTAREA [5.1.1]: Frontend: Visualización de créditos disponibles, reservados y totales {Sprint 2} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [5.1.2]: Backend: Consulta de los saldos de créditos del usuario {Sprint 2} {Responsable: isugai@fi.uba.ar}
├── TAREA [5.2]: Asignar créditos iniciales a los usuarios registrados {Sprint 2} {Talle: XS} {SP: 1} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   └── "Como sistema, quiero asignar créditos iniciales a los usuarios registrados para permitirles comenzar a utilizar la plataforma."
├── TAREA [5.3]: Reservar los créditos correspondientes al confirmar una solicitud de intercambio {Sprint 2} {Talle: M} {SP: 5} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   └── "Como sistema, quiero reservar los créditos correspondientes al confirmar una solicitud de intercambio para garantizar su disponibilidad para la sesión."
├── TAREA [5.4]: Liberar los créditos reservados cuando una operación se cancela {Sprint 2} {Talle: S} {SP: 3} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   └── "Como sistema, quiero liberar los créditos reservados cuando una operación se cancela para devolverlos al saldo disponible del usuario."
├── TAREA [5.5]: Transferir los créditos correspondientes al completar una sesión {Sprint 2} {Talle: M} {SP: 5} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   └── "Como sistema, quiero transferir los créditos correspondientes al completar una sesión para acreditar el pago al usuario que brindó la clase."
├── TAREA [5.6]: Registrar los movimientos de créditos {Sprint 2} {Talle: S} {SP: 3} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
│   └── "Como sistema, quiero registrar los movimientos de créditos para mantener actualizado el historial de operaciones de cada usuario."
└── HISTORIA [5.7]: Consultar el historial de movimientos de créditos {Sprint 2} {Talle: XS} {SP: 1} {MoSCoW: Should} {Responsable: isugai@fi.uba.ar}
    ├── "Como usuario, quiero consultar el historial de movimientos de créditos para conocer las operaciones realizadas sobre mi saldo."
    ├── SUBTAREA [5.7.1]: Frontend: Listado del historial de movimientos de créditos {Sprint 2} {Responsable: dpareja@fi.uba.ar}
    └── SUBTAREA [5.7.2]: Backend: Consulta de movimientos del usuario autenticado {Sprint 2} {Responsable: isugai@fi.uba.ar}

ÉPICA [6]: Sistema de historial {Sprint 3} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [6.1]: Consultar el historial de las sesiones en las que participé {Sprint 3} {Talle: S} {SP: 3} {MoSCoW: Should} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero consultar el historial de las sesiones en las que participé para revisar mis intercambios anteriores."
│   ├── SUBTAREA [6.1.1]: Frontend: Listado del historial de sesiones del usuario {Sprint 3} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [6.1.2]: Backend: Consulta de sesiones anteriores con identificación de su participación {Sprint 3} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [6.2]: Distinguir las sesiones en las que participé como profesor de aquellas en las que participé como alumno {Sprint 3} {Talle: XS} {SP: 1} {MoSCoW: Could} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero distinguir las sesiones en las que participé como profesor de aquellas en las que participé como alumno para conocer mi actividad de enseñanza y aprendizaje."
│   └── SUBTAREA [6.2.1]: Frontend: Distinción de enseñanza y aprendizaje en el historial de sesiones {Sprint 3} {Responsable: dpareja@fi.uba.ar}
└── HISTORIA [6.3]: Consultar los detalles de una sesión finalizada {Sprint 3} {Talle: XS} {SP: 1} {MoSCoW: Should} {Responsable: isugai@fi.uba.ar}
    ├── "Como usuario, quiero consultar los detalles de una sesión finalizada para recordar la información del intercambio realizado."
    ├── SUBTAREA [6.3.1]: Frontend: Vista del detalle de una sesión finalizada {Sprint 3} {Responsable: dpareja@fi.uba.ar}
    └── SUBTAREA [6.3.2]: Backend: Consulta de la sesión finalizada con control de acceso del participante {Sprint 3} {Responsable: isugai@fi.uba.ar}

ÉPICA [7]: Sistema de calificaciones y reputación {Sprint 4} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [7.1]: Calificar una sesión realizada {Sprint 4} {Talle: S} {SP: 3} {MoSCoW: Should} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero calificar una sesión realizada para valorar mi experiencia en el intercambio."
│   ├── SUBTAREA [7.1.1]: Frontend: Flujo de envío de la calificación de una sesión {Sprint 4} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [7.1.2]: Backend: Validación de la sesión realizada y registro de su calificación {Sprint 4} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [7.2]: Asignar una puntuación mediante estrellas {Sprint 4} {Talle: XS} {SP: 1} {MoSCoW: Should} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero asignar una puntuación mediante estrellas para expresar mi valoración de la sesión."
│   └── SUBTAREA [7.2.1]: Frontend: Selector de estrellas conectado al envío de la calificación {Sprint 4} {Responsable: dpareja@fi.uba.ar}
├── HISTORIA [7.3]: Agregar un comentario a mi calificación {Sprint 4} {Talle: XS} {SP: 1} {MoSCoW: Could} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero agregar un comentario a mi calificación para compartir mi experiencia con el otro usuario."
│   ├── SUBTAREA [7.3.1]: Frontend: Campo de comentario conectado al envío de la calificación {Sprint 4} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [7.3.2]: Backend: Validación y persistencia del comentario asociado a la calificación {Sprint 4} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [7.4]: Visualizar el promedio de calificaciones de otros usuarios {Sprint 4} {Talle: S} {SP: 3} {MoSCoW: Should} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero visualizar el promedio de calificaciones de otros usuarios para conocer su reputación antes de realizar un intercambio."
│   ├── SUBTAREA [7.4.1]: Frontend: Visualización del promedio de calificaciones de otros usuarios {Sprint 4} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [7.4.2]: Backend: Cálculo y consulta del promedio de calificaciones por usuario {Sprint 4} {Responsable: isugai@fi.uba.ar}
└── HISTORIA [7.5]: Visualizar mi promedio de calificaciones en mi perfil {Sprint 4} {Talle: XS} {SP: 1} {MoSCoW: Should} {Responsable: isugai@fi.uba.ar}
    ├── "Como usuario, quiero visualizar mi promedio de calificaciones en mi perfil para que otros usuarios puedan conocer mi reputación."
    └── SUBTAREA [7.5.1]: Frontend: Visualización del promedio de calificaciones en el perfil propio {Sprint 4} {Responsable: dpareja@fi.uba.ar}

ÉPICA [8]: Sistema de notificaciones {Sprint 4} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [8.1]: Recibir notificaciones sobre las novedades relacionadas con mis solicitudes y sesiones {Sprint 4} {Talle: M} {SP: 5} {MoSCoW: Should} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero recibir notificaciones sobre las novedades relacionadas con mis solicitudes y sesiones para mantenerme informado sobre mi actividad en la plataforma."
│   ├── SUBTAREA [8.1.1]: Frontend: Presentación de novedades de solicitudes y sesiones en la interfaz {Sprint 4} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [8.1.2]: Backend: Generación y persistencia de notificaciones de solicitudes y sesiones {Sprint 4} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [8.2]: Consultar mis notificaciones {Sprint 4} {Talle: XS} {SP: 1} {MoSCoW: Should} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero consultar mis notificaciones para conocer las novedades recibidas."
│   ├── SUBTAREA [8.2.1]: Frontend: Listado de notificaciones del usuario {Sprint 4} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [8.2.2]: Backend: Consulta de notificaciones del usuario autenticado {Sprint 4} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [8.3]: Marcar una notificación como leída {Sprint 4} {Talle: XS} {SP: 1} {MoSCoW: Could} {Responsable: isugai@fi.uba.ar}
│   ├── "Como usuario, quiero marcar una notificación como leída para indicar que ya consulté su contenido."
│   ├── SUBTAREA [8.3.1]: Frontend: Acción de marcar como leída y actualización visual {Sprint 4} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [8.3.2]: Backend: Actualización del estado de lectura con control de pertenencia {Sprint 4} {Responsable: isugai@fi.uba.ar}
└── HISTORIA [8.4]: Recibir un correo electrónico cuando recibo una solicitud de clase, cuando una solicitud que envié es aceptada o rechazada, o cuando recibo un nuevo mensaje, {Sprint 4} {Talle: M} {SP: 5} {MoSCoW: Could} {Responsable: isugai@fi.uba.ar}
    ├── "Como usuario, quiero recibir un correo electrónico cuando recibo una solicitud de clase, cuando una solicitud que envié es aceptada o rechazada, o cuando recibo un nuevo mensaje, para estar informado de las novedades aunque no esté utilizando la plataforma."
    └── SUBTAREA [8.4.1]: Backend: Envío de correos por solicitudes recibidas, aceptadas o rechazadas y nuevos mensajes {Sprint 4} {Responsable: isugai@fi.uba.ar}

ÉPICA [9]: Panel de administración {Sprint 4} {Responsable: isugai@fi.uba.ar}
├── HISTORIA [9.1]: Consultar las denuncias recibidas {Sprint 4} {Talle: S} {SP: 3} {MoSCoW: Should} {Responsable: isugai@fi.uba.ar}
│   ├── "Como administrador, quiero consultar las denuncias recibidas para revisar los casos reportados por los usuarios."
│   ├── SUBTAREA [9.1.1]: Frontend: Listado de denuncias recibidas en el panel de administración {Sprint 4} {Responsable: dpareja@fi.uba.ar}
│   └── SUBTAREA [9.1.2]: Backend: Consulta de denuncias con control de permisos administrativos {Sprint 4} {Responsable: isugai@fi.uba.ar}
└── HISTORIA [9.2]: Resolver las denuncias recibidas {Sprint 4} {Talle: S} {SP: 3} {MoSCoW: Should} {Responsable: isugai@fi.uba.ar}
    ├── "Como administrador, quiero resolver las denuncias recibidas para registrar la decisión tomada sobre cada caso."
    ├── SUBTAREA [9.2.1]: Frontend: Acción de resolución de denuncias y presentación de la decisión {Sprint 4} {Responsable: dpareja@fi.uba.ar}
    └── SUBTAREA [9.2.2]: Backend: Validación y registro de la resolución con control de permisos administrativos {Sprint 4} {Responsable: isugai@fi.uba.ar}

ÉPICA [10]: Aplicación web integrada {Sprint 1} {Responsable: dpareja@fi.uba.ar}
├── HISTORIA [10.1]: Acceder a Lerna mediante una aplicación web {Sprint 1} {Talle: XS} {SP: 1} {MoSCoW: Must} {Responsable: dpareja@fi.uba.ar}
│   └── "Como usuario, quiero acceder a Lerna mediante una aplicación web para utilizar las funcionalidades de la plataforma."
├── HISTORIA [10.2]: Navegar entre las distintas secciones de Lerna {Sprint 1} {Talle: XS} {SP: 1} {MoSCoW: Must} {Responsable: dpareja@fi.uba.ar}
│   └── "Como usuario, quiero navegar entre las distintas secciones de Lerna para acceder fácilmente a sus funcionalidades."
├── HISTORIA [10.3]: Utilizar Lerna desde distintos dispositivos y tamaños de pantalla {Sprint 1} {Talle: XS} {SP: 1} {MoSCoW: Should} {Responsable: dpareja@fi.uba.ar}
│   └── "Como usuario, quiero utilizar Lerna desde distintos dispositivos y tamaños de pantalla para acceder a la plataforma desde mi computadora, tablet o celular."
├── TAREA [10.4]: FRONTEND: Implementar la estructura general de navegación e integración de las distintas secciones de Lerna {Sprint 1} {Talle: S} {SP: 3} {MoSCoW: Must} {Responsable: dpareja@fi.uba.ar}
├── TAREA [10.5]: BACKEND: Configurar e implementar el servidor de la aplicación para procesar las solicitudes {Sprint 1} {Talle: S} {SP: 3} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
├── TAREA [10.6]: BACKEND: Configurar la base de datos y los mecanismos de persistencia de la información de la plataforma {Sprint 1} {Talle: S} {SP: 3} {MoSCoW: Must} {Responsable: isugai@fi.uba.ar}
└── TAREA [10.7]: FRONTEND: Adaptar los componentes y las vistas de Lerna para su correcta visualización en computadoras, tablets y celulares {Sprint 1} {Talle: S} {SP: 3} {MoSCoW: Should} {Responsable: dpareja@fi.uba.ar}

ÉPICA [11]: Entrega {Sprint 4} {Responsable: martinporto@gmail.com}
├── TAREA [11.1] Pruebas funcionales {Sprint 4} {Talle: L} {SP: 8} {Responsable: fbogovic@fi.uba.ar}
│   ├── SUBTAREA [11.1.1] Registro {Sprint 4} {Responsable: fbogovic@fi.uba.ar}
│   │   └── "Crear una cuenta con datos válidos y poder ingresar a la plataforma."
│   ├── SUBTAREA [11.1.2] Publicación {Sprint 4} {Responsable: fbogovic@fi.uba.ar}
│   │   └── "Publicar una propuesta y encontrarla en el catálogo según su estado y visibilidad previstos."
│   ├── SUBTAREA [11.1.3] Búsqueda {Sprint 4} {Responsable: fbogovic@fi.uba.ar}
│   │   └── "Buscar y filtrar; obtener resultados acordes con los criterios seleccionados."
│   ├── SUBTAREA [11.1.4] Solicitud {Sprint 4} {Responsable: fbogovic@fi.uba.ar}
│   │   └── "Pedir una clase y comprobar que la solicitud se vea correctamente desde ambas cuentas."
│   ├── SUBTAREA [11.1.5] Aceptación {Sprint 4} {Responsable: fbogovic@fi.uba.ar}
│   │   └── "Aceptar la solicitud desde la cuenta correspondiente y comprobar su nuevo estado."
│   ├── SUBTAREA [11.1.6] Cancelación {Sprint 4} {Responsable: fbogovic@fi.uba.ar}
│   │   └── "Cancelar una solicitud o sesión y comprobar su estado y el tratamiento de créditos según las reglas acordadas para ese caso."
│   ├── SUBTAREA [11.1.7] Finalización {Sprint 4} {Responsable: fbogovic@fi.uba.ar}
│   │   └── "Completar una sesión y comprobar el estado final y la transferencia de créditos prevista."
│   └── SUBTAREA [11.1.8] Calificación {Sprint 4} {Responsable: fbogovic@fi.uba.ar}
│       └── "Calificar una sesión completada y comprobar que se registre y se visualice la valoración correspondiente."
├── TAREA [11.2] Pruebas de integración {Sprint 4} {Talle: S} {SP: 3} {Responsable: fbogovic@fi.uba.ar}
│   ├── SUBTAREA [11.2.1] Publicación y persistencia {Sprint 4} {Responsable: fbogovic@fi.uba.ar}
│   │   └── "Crear una publicación desde la interfaz, recargar y comprobar que se recupera correctamente del servidor."
│   ├── SUBTAREA [11.2.2] Solicitud entre cuentas {Sprint 4} {Responsable: fbogovic@fi.uba.ar}
│   │   └── "Enviar una solicitud y comprobar que el destinatario la recibe en su cuenta."
│   └── SUBTAREA [11.2.3] Sincronización de estado {Sprint 4} {Responsable: fbogovic@fi.uba.ar}
│       └── "Cambiar el estado de una sesión y comprobar que ambas cuentas muestran el mismo estado después de actualizar."
├── TAREA [11.3] Pruebas de seguridad {Sprint 4} {Talle: S} {SP: 3} {Responsable: fbogovic@fi.uba.ar}
│   ├── SUBTAREA [11.3.1] Acceso sin sesión {Sprint 4} {Responsable: fbogovic@fi.uba.ar}
│   │   └── "Sin iniciar sesión, comprobar que no se puede acceder a información privada."
│   ├── SUBTAREA [11.3.2] Publicaciones ajenas {Sprint 4} {Responsable: fbogovic@fi.uba.ar}
│   │   └── "Con una cuenta, intentar modificar una publicación de otra persona y comprobar que el sistema lo impide."
│   └── SUBTAREA [11.3.3] Permisos administrativos {Sprint 4} {Responsable: fbogovic@fi.uba.ar}
│       └── "Comprobar que una cuenta sin permisos de administración no pueda ejecutar acciones administrativas."
├── TAREA [11.4] Pruebas de compatibilidad {Sprint 4} {Talle: S} {SP: 3} {Responsable: fbogovic@fi.uba.ar}
│   ├── SUBTAREA [11.4.1] Navegadores {Sprint 4} {Responsable: fbogovic@fi.uba.ar}
│   │   └── "Ejecutar el recorrido principal en dos navegadores disponibles del equipo."
│   ├── SUBTAREA [11.4.2] Uso desde celular {Sprint 4} {Responsable: fbogovic@fi.uba.ar}
│   │   └── "Comprobar en un celular que los controles principales sean visibles y utilizables."
│   └── SUBTAREA [11.4.3] Pantalla pequeña {Sprint 4} {Responsable: fbogovic@fi.uba.ar}
│       └── "Revisar formularios y navegación en pantalla pequeña: campos, botones y mensajes."
├── TAREA [11.5] Pruebas de usabilidad {Sprint 4} {Talle: S} {SP: 3} {Responsable: fbogovic@fi.uba.ar}
│   ├── SUBTAREA [11.5.1] Encontrar y comprender una clase {Sprint 4} {Responsable: fbogovic@fi.uba.ar}
│   │   └── "Encontrar una clase y comprender su costo, modalidad y horario."
│   ├── SUBTAREA [11.5.2] Solicitar e interpretar el estado {Sprint 4} {Responsable: fbogovic@fi.uba.ar}
│   │   └── "Solicitar la clase e identificar si quedó pendiente o aceptada."
│   └── SUBTAREA [11.5.3] Consultar actividad y saldo {Sprint 4} {Responsable: fbogovic@fi.uba.ar}
│       └── "Encontrar sus próximas sesiones y su saldo de créditos."
├── TAREA [11.6] Pruebas de aceptación {Sprint 4} {Talle: M} {SP: 5} {Responsable: fbogovic@fi.uba.ar}
│   ├── SUBTAREA [11.6.1] Ciclo completo de aprendizaje {Sprint 4} {Responsable: fbogovic@fi.uba.ar}
│   │   └── "Validar un escenario completo: una persona encuentra una clase, la solicita, la recibe y puede calificarla."
│   ├── SUBTAREA [11.6.2] Créditos de quien enseña {Sprint 4} {Responsable: fbogovic@fi.uba.ar}
│   │   └── "Validar que quien enseña recibe los créditos correspondientes al completar la sesión."
│   └── SUBTAREA [11.6.3] Cancelación acordada {Sprint 4} {Responsable: fbogovic@fi.uba.ar}
│       └── "Validar una cancelación y comprobar que su resultado respeta la regla de negocio acordada."
├── TAREA [11.7] Demo {Sprint 4} {Talle: M} {SP: 5} {Responsable: isugai@fi.uba.ar}
│   ├── SUBTAREA [11.7.1] Presentación y demostración del MVP {Sprint 4} {Responsable: isugai@fi.uba.ar}
│   ├── SUBTAREA [11.7.2] Acondicionar el repositorio y preparar los reportes de Git {Sprint 4} {Responsable: isugai@fi.uba.ar}
│   ├── SUBTAREA [11.7.3] Preparar dos computadoras para la demo en vivo {Sprint 4} {Responsable: isugai@fi.uba.ar}
│   ├── SUBTAREA [11.7.4] Preparar el replay de una reserva anticipada y su cancelación {Sprint 4} {Responsable: isugai@fi.uba.ar}
│   └── SUBTAREA [11.7.5] Entregar y verificar el acceso a la aplicación funcionando para su evaluación {Sprint 4} {Responsable: isugai@fi.uba.ar}
│       └── "Proporcionar el enlace de acceso y las instrucciones o cuentas de prueba necesarias; verificar que el profesor pueda ingresar y evaluar el producto."
├── TAREA [11.8] Documentación {Sprint 4} {Talle: XL} {SP: 13} {Responsable: martinporto@gmail.com}
│   ├── SUBTAREA [11.8.1] Narrativa de la iniciativa {Sprint 4} {Responsable: martinporto@gmail.com}
│   ├── SUBTAREA [11.8.2] Diagrama de causa y efecto del problema {Sprint 4} {Responsable: martinporto@gmail.com}
│   ├── SUBTAREA [11.8.3] Storytelling de la iniciativa {Sprint 4} {Responsable: martinporto@gmail.com}
│   ├── SUBTAREA [11.8.4] Scope Canvas de la iniciativa {Sprint 4} {Responsable: martinporto@gmail.com}
│   ├── SUBTAREA [11.8.5] Documentación de User Research: entrevistas, perfiles persona y mapas de empatía {Sprint 4} {Responsable: martinporto@gmail.com}
│   ├── SUBTAREA [11.8.6] Benchmarking {Sprint 4} {Responsable: martinporto@gmail.com}
│   ├── SUBTAREA [11.8.7] Diseño UX y los wireframes {Sprint 4} {Responsable: martinporto@gmail.com}
│   ├── SUBTAREA [11.8.8] Workflows de la aplicación {Sprint 4} {Responsable: martinporto@gmail.com}
│   ├── SUBTAREA [11.8.9] WBS {Sprint 4} {Responsable: martinporto@gmail.com}
│   ├── SUBTAREA [11.8.10] User Story Map {Sprint 4} {Responsable: martinporto@gmail.com}
│   ├── SUBTAREA [11.8.11] Product Backlog {Sprint 4} {Responsable: martinporto@gmail.com}
│   ├── SUBTAREA [11.8.12] Detalle de las historias de usuario {Sprint 4} {Responsable: martinporto@gmail.com}
│   ├── SUBTAREA [11.8.13] Detalle de los sprints y el Release Planning {Sprint 4} {Responsable: martinporto@gmail.com}
│   ├── SUBTAREA [11.8.14] Reporte de estimaciones {Sprint 4} {Responsable: martinporto@gmail.com}
│   ├── SUBTAREA [11.8.15] Matriz de riesgos {Sprint 4} {Responsable: martinporto@gmail.com}
│   ├── SUBTAREA [11.8.16] Diagrama de arquitectura {Sprint 4} {Responsable: martinporto@gmail.com}
│   └── SUBTAREA [11.8.17] Compartir los enlaces y accesos a los repositorios de GitHub {Sprint 4} {Responsable: martinporto@gmail.com}
├── TAREA [11.9] Idear y realizar la retrospectiva del equipo y documentar sus resultados {Sprint 4} {Talle: S} {SP: 3} {Responsable: nallende@fi.uba.ar}
│   └── "Registrar la dinámica ideada por el grupo, las conclusiones, los aprendizajes y las acciones de mejora; incorporar el resultado al informe final."
└── TAREA [11.10] Manuales {Sprint 4} {Talle: M} {SP: 5} {Responsable: martinporto@gmail.com}
    ├── SUBTAREA [11.10.1] Manual del usuario {Sprint 4} {Responsable: martinporto@gmail.com}
    └── SUBTAREA [11.10.2] Manual del administrador {Sprint 4} {Responsable: martinporto@gmail.com}

```
