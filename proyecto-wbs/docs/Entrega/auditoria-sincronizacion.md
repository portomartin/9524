# Auditoría de sincronización de la entrega — WBSO

**Fecha:** 6 de diciembre de 2026, Buenos Aires.
**Estado:** conciliación en curso; no es un certificado de finalización de la entrega.

**Actualización de decisión — 7 de diciembre de 2026:** los posibles duplicados de planificación se resolvieron. El WBS canónico conserva 4.3.9 (WBS), 4.3.10 (User Story Map) y 4.3.11 (Product Backlog), y retira 1.1.2–1.1.4. Los issues completados WBSO-21–WBSO-23 se conservaron en Jira como registros históricos con enlaces de duplicado a WBSO-229–WBSO-231. La consulta de 6 de diciembre que sigue refleja el estado anterior a esta decisión.

**Última sincronización con Jira:** se registraron WBSO-242 (4.5 Manuales), WBSO-243 (4.3.17 Código fuente), WBSO-244 (4.5.1 Manual del usuario) y WBSO-245 (4.5.2 Manual del administrador), planificados en Sprint 4 (ID 42), con las subtareas bajo sus padres. Los 126 ítems de trabajo del WBS tienen correspondencia explícita en Jira. La consulta actual registra 224 issues: 172 en Listo, 52 en Por hacer y 39 sin responsable. Las cifras y pendientes de registro de las etapas anteriores que siguen son históricos. La finalización y los solapamientos no se resolvieron con esta carga.

**Ubicación vigente de los tres entregables restantes:** Código fuente se ubica en 4.3.17, y se crea 4.5 Manuales con 4.5.1 Manual del usuario y 4.5.2 Manual del administrador, según indicación del usuario. El WBS mantiene 126 ítems de trabajo y ya no conserva tareas con numeración anterior. Quedan pendientes de registrar en Jira estas tres tareas y el nuevo agrupador; no se modificó Jira. Las clasificaciones anteriores que siguen son históricas.

**Estado vigente tras el retiro de Documentación técnica:** el usuario indicó retirar también 1.15.6 del WBS. Quedan 126 ítems de trabajo: 123 con correspondencia explícita en Jira y 3 pendientes (código fuente y los dos manuales). Se mantienen los entregables específicos de 4.3 Documentacion. Las cifras de fases anteriores que siguen se conservan como historial; Jira no se modificó.

**Última decisión de alcance:** el usuario indicó retirar las siete entradas antiguas 1.13.1 a 1.13.6 y 1.15.2 del WBS. Se eliminaron esas tareas independientes y el agrupador 1.13, que quedó vacío. El WBS contiene ahora 127 ítems de trabajo: 123 con correspondencia explícita en Jira y 4 pendientes (código fuente, manual del usuario, manual del administrador y documentación técnica). La tabla de equivalencias conserva el registro de lo retirado. Los recuentos y clasificaciones de las fases anteriores que siguen son históricos. No se modificó Jira.

**Última consolidación:** se retiró del WBS únicamente la entrada duplicada 1.15.1 «Aplicación desplegada», cuyo alcance se conserva en 1.2.2/WBSO-28 y 1.2.3/WBSO-29. Quedan 134 ítems de trabajo: 123 con correspondencia explícita en Jira y 11 pendientes de conciliación. Los recuentos anteriores de 12 pendientes y 135 ítems corresponden a las fases históricas que siguen. No se modificó Jira.

**Estado después de incorporar Jira al WBS:** por indicación posterior del usuario, se incorporaron los 28 ítems de trabajo adicionales y el agrupador 4.3 Documentacion al WBS original. Ahora contiene 135 ítems de trabajo, incluidos los 12 todavía pendientes de conciliación. La ausencia de esos 28 ítems en el WBS, mencionada en el análisis inicial, ya fue resuelta. Los tres posibles solapamientos documentales se conservan señalados. Jira no se modificó.

**Actualización posterior a la comparación inicial:** el usuario indicó adoptar en el WBS original la numeración de las 95 tareas coincidentes. Se renumeraron 86 y se conservaron 9, sin alterar sus nombres; las otras 12 tareas mantienen sus identificadores anteriores en un bloque pendiente. El detalle está en la [tabla de equivalencias](../../contexto/equivalencias-numeracion-wbs.md). Las comparaciones con números originales que siguen documentan la situación anterior a esa renumeración. El alcance del original sigue siendo la fuente de verdad; Jira no se modificó.
**Fuentes consultadas:** Jira WBSO (220 issues, todas las páginas), sprints del tablero 35, documentos y contexto locales de `proyecto-wbs/`. No se auditó la implementación de los repositorios del equipo ni se ejecutaron pruebas de aceptación.

## Estado registrado en Jira

| Indicador | Resultado |
|---|---:|
| Issues | 220 |
| Listo | 172 |
| Por hacer | 48 |
| Sin responsable | 35 |
| Sprints | 4, todos en estado future |

El detalle completo de claves, títulos, tipos, padres, responsables y estados está en el [backlog vigente](../../backlog.md). Las fechas previstas de los sprints terminaron entre octubre y noviembre; no se deduce de ello que se hayan ejecutado o cerrado.

## Desajustes comprobados

1. El backlog local describía una exportación de 130 issues pendientes sin asignar. Se conservó esa [exportación histórica](backlog-exportacion-historica.md) y se actualizó el backlog con la consulta directa.
2. La jerarquía histórica usa números y nombres anteriores. Debe distinguirse de la estructura vigente; no se debe reconstruir Jira a partir de ella.
3. Las decisiones locales y la tabla de clasificación siguen indicando pendiente el cambio de tipo de WBSO-19. En la consulta actual ya es **Tarea**, con título **[4.2] Demo**. WBSO-151 ahora es **[4.3] Documentacion**, y la retrospectiva es **WBSO-241 [4.4]**.
4. Siete documentos en `docs/Entrega/` citan como fuente de verdad un archivo del proyecto SDD (`../../../proyecto-sdd/docs/mvp-v3.md`): narrativa, causa y efecto, storytelling, scope canvas, USM, estimaciones y riesgos. La separación de WBSO impide tomar esa cita como autorización para incorporar alcance de SDD. Requieren revisar contenido y procedencia, además del enlace.
5. El USM y los workflows afirman reglas de cancelación, devolución total por inasistencia y cuatro estados acordados, mientras `contexto/decisiones.md` los conserva pendientes. WBSO-216, WBSO-219 y WBSO-220 siguen pendientes. Hace falta confirmar la regla aplicada antes de homogeneizar los documentos.
6. Los workflows muestran **20 créditos** de bienvenida; la estrategia de demo propone **3 créditos** para su modo express y el README del mock menciona **5 créditos**. Pueden corresponder a contextos diferentes; falta explicitar y validar esa distinción.
7. El reporte de estimaciones presenta un reparto de historias US por sprint que no acredita por sí mismo los sprints reales de Jira. No debe presentarse como ejecución histórica verificada.

## Agrupadores candidatos a cierre

Todas sus hijas directas figuran en «Listo». Es una señal de desajuste, pendiente de validar criterios de terminado e integración; no equivale a pruebas satisfactorias.

| Issue | Agrupador | Hijas directas en Listo |
|---|---|---:|
| [WBSO-1](https://martinporto.atlassian.net/browse/WBSO-1) | [1] Producto y diseño | 2 |
| [WBSO-13](https://martinporto.atlassian.net/browse/WBSO-13) | [2.7] Sistema de calificaciones y reputación | 14 |
| [WBSO-14](https://martinporto.atlassian.net/browse/WBSO-14) | [2.8] Sistema de notificaciones | 14 |
| [WBSO-15](https://martinporto.atlassian.net/browse/WBSO-15) | [3.2] Panel de administración | 14 |
| [WBSO-17](https://martinporto.atlassian.net/browse/WBSO-17) | [3.1] Sistema de seguridad y moderación | 16 |

## Responsables faltantes

No se infiere que un coordinador sea el autor del trabajo de sus colaboradores. Los responsables actuales de backend, frontend y documentación son Nicolás Allende, dpareja y Martín Porto, respectivamente. Falta confirmar la coordinación de los agrupadores y la autoría de pruebas, demo y retrospectiva.

| Issue | Trabajo | Estado |
|---|---|---|
| [WBSO-1](https://martinporto.atlassian.net/browse/WBSO-1) | [1] Producto y diseño | Por hacer |
| [WBSO-2](https://martinporto.atlassian.net/browse/WBSO-2) | [2] Funcionalidad de la plataforma | Por hacer |
| [WBSO-3](https://martinporto.atlassian.net/browse/WBSO-3) | [3] Seguridad y administración | Por hacer |
| [WBSO-4](https://martinporto.atlassian.net/browse/WBSO-4) | [4] Entrega | Por hacer |
| [WBSO-7](https://martinporto.atlassian.net/browse/WBSO-7) | [2.1] Sistema de usuarios | Listo |
| [WBSO-8](https://martinporto.atlassian.net/browse/WBSO-8) | [2.2] Sistema de publicaciones | Listo |
| [WBSO-9](https://martinporto.atlassian.net/browse/WBSO-9) | [2.3] Sistema de búsqueda y compatibilidad | Listo |
| [WBSO-10](https://martinporto.atlassian.net/browse/WBSO-10) | [2.4] Sistema de solicitudes y sesiones | Por hacer |
| [WBSO-11](https://martinporto.atlassian.net/browse/WBSO-11) | [2.5] Sistema de créditos virtuales | Por hacer |
| [WBSO-12](https://martinporto.atlassian.net/browse/WBSO-12) | [2.6] Sistema de historial | Por hacer |
| [WBSO-13](https://martinporto.atlassian.net/browse/WBSO-13) | [2.7] Sistema de calificaciones y reputación | Por hacer |
| [WBSO-14](https://martinporto.atlassian.net/browse/WBSO-14) | [2.8] Sistema de notificaciones | Por hacer |
| [WBSO-15](https://martinporto.atlassian.net/browse/WBSO-15) | [3.2] Panel de administración | Por hacer |
| [WBSO-17](https://martinporto.atlassian.net/browse/WBSO-17) | [3.1] Sistema de seguridad y moderación | Por hacer |
| [WBSO-18](https://martinporto.atlassian.net/browse/WBSO-18) | [4.1] Paquete de pruebas | Por hacer |
| [WBSO-19](https://martinporto.atlassian.net/browse/WBSO-19) | [4.2] Demo | Por hacer |
| [WBSO-117](https://martinporto.atlassian.net/browse/WBSO-117) | [4.1.1] Pruebas funcionales | Por hacer |
| [WBSO-118](https://martinporto.atlassian.net/browse/WBSO-118) | [4.1.2] Pruebas de integración | Por hacer |
| [WBSO-119](https://martinporto.atlassian.net/browse/WBSO-119) | [4.1.3] Pruebas de seguridad | Por hacer |
| [WBSO-120](https://martinporto.atlassian.net/browse/WBSO-120) | [4.1.4] Pruebas de compatibilidad | Por hacer |
| [WBSO-121](https://martinporto.atlassian.net/browse/WBSO-121) | [4.1.5] Pruebas de usabilidad | Por hacer |
| [WBSO-122](https://martinporto.atlassian.net/browse/WBSO-122) | [4.1.6] Pruebas de aceptación | Por hacer |
| [WBSO-123](https://martinporto.atlassian.net/browse/WBSO-123) | [4.1.7] Registro de errores corregidos | Por hacer |
| [WBSO-130](https://martinporto.atlassian.net/browse/WBSO-130) | [4.2.7] Presentación y demostración del MVP | Por hacer |
| [WBSO-151](https://martinporto.atlassian.net/browse/WBSO-151) | [4.3] Documentacion | Por hacer |
| [WBSO-216](https://martinporto.atlassian.net/browse/WBSO-216) | [2.4.10] Analizar los casos de clase cancelada o con fecha vencida | Por hacer |
| [WBSO-217](https://martinporto.atlassian.net/browse/WBSO-217) | [2.6.7] Agregar un filtro para clases cobradas o completadas | Por hacer |
| [WBSO-218](https://martinporto.atlassian.net/browse/WBSO-218) | [2.9] Mostrar las unidades de medida en la plataforma | Por hacer |
| [WBSO-219](https://martinporto.atlassian.net/browse/WBSO-219) | [2.4.11] Analizar los estados de sesión y la cancelación por ambas partes | Por hacer |
| [WBSO-220](https://martinporto.atlassian.net/browse/WBSO-220) | [2.5.9] Definir la custodia y devolución de créditos al cancelar una clase | Por hacer |
| [WBSO-237](https://martinporto.atlassian.net/browse/WBSO-237) | [4.2.8] Acondicionar el repositorio y preparar los reportes de Git | Por hacer |
| [WBSO-238](https://martinporto.atlassian.net/browse/WBSO-238) | [4.2.9] Preparar dos computadoras para la demo en vivo | Por hacer |
| [WBSO-239](https://martinporto.atlassian.net/browse/WBSO-239) | [4.2.10] Preparar el replay de una reserva anticipada y su cancelación | Por hacer |
| [WBSO-240](https://martinporto.atlassian.net/browse/WBSO-240) | [2.10] Preparar datos creíbles para la demo | Por hacer |
| [WBSO-241](https://martinporto.atlassian.net/browse/WBSO-241) | [4.4] Retrospectiva del equipo | Por hacer |

## Documentación: registro y evidencia local

Los 16 entregables documentales tienen registro: **WBSO-221 a WBSO-236**, hijos de **WBSO-151**, todos asignados a Martín y en «Por hacer».

| Entregables | Evidencia localizada | Revisión pendiente |
|---|---|---|
| 4.3.1 a 4.3.8 | Archivos numerados en esta carpeta | Fuentes, reglas y correspondencia con lo entregado; un archivo existente no acredita aprobación |
| 4.3.9 — WBSO-229 | [WBS derivada](wbs-derivada-jira.md) | Sus 142 códigos consolidados coinciden con Jira en títulos y padres; falta cerrar trazabilidad con el WBS original |
| 4.3.10 — WBSO-230 | [User Story Map](4.3.10-user-story-map.md) | Aislar SDD, validar reglas y mapear US a claves Jira |
| 4.3.11 — WBSO-231 | [Backlog](../../backlog.md) | Fotografía de 220 issues ya actualizada; cierre del entregable pendiente |
| 4.3.12 — WBSO-232 | [HU históricas](../../historias-de-usuario.md) y USM | HU-01…HU-14 y US-xx son identificaciones diferentes; falta detalle actual con criterios de aceptación y enlaces Jira |
| 4.3.13 — WBSO-233 | Sprints 39–42 en Jira y sección del reporte de estimaciones | No se localizó un archivo dedicado de Release Planning; falta conciliar plan y ejecución |
| 4.3.14 — WBSO-234 | [Estimaciones](4.3.14-reporte-de-estimaciones.md) | Confirmar fuente, valores consensuados y correspondencia Jira |
| 4.3.15 — WBSO-235 | [Riesgos](4.3.15-matriz-de-riesgos.md) | Confirmar fuente y seguimiento |
| 4.3.16 — WBSO-236 | [Arquitectura](4.3.16-diagrama-de-arquitectura.md) | Contrastar con repositorios y despliegue real |

## Funcionalidades y casos que requieren trazabilidad explícita

Se contrastaron resúmenes y descripciones de los 220 issues. No hallar una mención explícita no prueba que la funcionalidad no exista ni que no esté cubierta por un agrupador.

| Elemento mencionado en la propuesta de demo | Registro explícito localizado | Acción necesaria |
|---|---|---|
| Onboarding express por QR, `/demo/join`, alias y selfie | Sin mención explícita localizada | Confirmar si es parte de la entrega y si está implementado; vincular o registrar con responsable y criterios |
| Sugerencia de match automático y turno inmediato para el público | Existen tareas genéricas de compatibilidad | Verificar si cubren también el comportamiento express |
| Estimador de créditos con IA | Sin mención explícita localizada | Confirmar alcance y evidencia; registrar si corresponde |
| Moderación con IA y desglose de costos | Moderación genérica, incluida WBSO-43 | Verificar cobertura de IA y costos sin duplicar moderación existente |
| Avance de tiempo, `/demo/fast-forward-step`, reseñas y notificaciones | Sin mención explícita localizada para la simulación | Confirmar si es propuesta, desarrollo o trabajo descartado |
| Cancelación, fecha vencida y devolución de custodia | WBSO-216, WBSO-219, WBSO-220 y replay WBSO-239 | Ya registrados; faltan responsable, decisión y evidencia de cierre |
| Filtro de clases cobradas/completadas | WBSO-217 | Ya registrado; falta responsable y validación |
| Unidades de medida | WBSO-218 | Ya registrado; falta responsable y validación |
| Datos creíbles para demo | WBSO-240 y estrategia de seeding | Falta responsable y validación del dataset utilizado |

Las ideas de la demo son propuestas hasta contar con confirmación de alcance o evidencia del trabajo realizado. No se crearon tickets de implementación a partir de ellas automáticamente.

## Casos de prueba y cierre

WBSO-117 a WBSO-123 agrupan las pruebas y errores corregidos, pero sus títulos generales no permiten acreditar un catálogo exhaustivo de casos, resultados ni defectos. Hace falta vincular cada caso al requisito o funcionalidad, indicar resultado, evidencia, ejecutor y fecha, y registrar los defectos detectados. La API mock que devuelve respuestas exitosas no demuestra la implementación real.

## Datos necesarios para completar la conciliación

### Comprobación del WBS original y la vista de entrega

El usuario reafirmó que el WBS original es la fuente de verdad y que el WBS de entrega es su representación visual. La igualdad entre una vista derivada y Jira no basta para demostrar cobertura del original. Se conserva el original sin modificaciones y se consideran las decisiones posteriores explícitamente registradas.

- El WBS original contiene 107 tareas de tercer nivel. De ellas, 95 tienen correspondencia por título funcional en Jira, aunque cambie la numeración o se dividan en Backend y Frontend.
- Las otras 12 no tienen correspondencia por título exacto: los seis entregables de 1.13 Aplicación web integrada y los seis primeros de 1.15 Entrega del MVP. Esto identifica una brecha de trazabilidad, no prueba ausencia de implementación.
- El contexto registra que WBSO-16 se eliminó por decisión del usuario y que despliegue y base de datos se consolidaron para evitar duplicados. Por eso no corresponde recrear automáticamente esos tickets.
- Se debe demostrar dónde quedaron cubiertos interfaz, servidor, base de datos, integración, autenticación integrada, adaptación móvil, aplicación desplegada, configuración de base de datos, código fuente, manual del usuario, manual del administrador y documentación técnica. WBSO-28 a WBSO-30 cubren aspectos de despliegue e integración, pero no reemplazan automáticamente toda esa lista.
- El WBS de entrega en Markdown tiene 142 códigos únicos, exactamente los mismos que los 220 tickets consolidados de Jira, con títulos y padres coincidentes. La diferencia de cantidades se explica por las variantes Backend y Frontend.
- Las dos diapositivas HTML del WBS son idénticas entre sí, pero resumen y omiten elementos del desglose completo; también mencionan MVP V3 en 1.1.1. No constituyen una vista exhaustiva del original.

### Comprobación del User Story Map

Las dos diapositivas HTML contienen 25 tarjetas y varias referencias WBS incorrectas. Ejemplos comprobados contra Jira:

| Historia | Referencia actual | Significado actual en Jira | Referencia funcional que corresponde revisar |
|---|---|---|---|
| US-06 Disponibilidad | 2.1.8 | Modalidad | 2.1.9 |
| US-11 Aceptar/rechazar solicitudes | 2.4.3 | Solicitudes enviadas | 2.4.2 y estados 2.4.4 |
| US-13 Cancelar sesión | 2.4.8 | Confirmar sesión completada | 2.4.10 y 2.4.11 |
| US-16 Completar sesión | 2.5.5 | Cancelación de movimientos | 2.4.8 |
| US-17 Transferir créditos | 2.5.6 | Historial de créditos | 2.5.4 |
| US-19 Reputación | 2.7.2 | Puntuación de 1 a 5 | 2.7.4 y 2.7.5 |
| US-20 Evitar duplicados | 2.7.4 | Calificación promedio | 2.7.6 y 2.7.7 |
| US-05 Necesidad de aprendizaje | 2.2.4 | Selección del nivel | 2.1.6; publicar una necesidad independiente requiere verificar alcance |
| US-28 Coincidencia horaria | 2.3.7 | Intercambio recíproco | 2.3.6 |
| US-31 Restitución por inasistencia | 2.5.8 | Prohibición de conversión a dinero | 2.5.9; regla de inasistencia pendiente de confirmar |
| US-22 Denuncias | 3.2.1 | Gestión de usuarios | 3.1.4/3.1.5 para denunciar; 3.2.3 para moderar denuncias |

Además, una copia de US-12 menciona Meet y la otra chat interno. La diapositiva y el Markdown difieren en US-22 (administrar denuncias frente a denunciarlas) y en US-31 (penalización frente a devolución total). Las reglas de 20 créditos, cancelación con más de 24 horas e inasistencia no se consideran aprobadas por aparecer en una tarjeta.

### Información pendiente

- Responsables reales de pruebas, demo, retrospectiva y coordinación de historias/épicas.
- Confirmación de qué pendientes ya terminaron y sus evidencias.
- Repositorios, versión o despliegue efectivamente entregados y catálogo de pruebas utilizado.
- Decisión sobre las propuestas de demo y las reglas aún pendientes en el contexto.

No se realizaron cambios en Jira en esta revisión inicial. No se cerraron sprints ni se modificó el alcance del producto. El próximo cierre debe partir de evidencia y responsables confirmados.
