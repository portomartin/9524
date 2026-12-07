# Decisiones del proyecto WBS

## Confirmadas

### Destino del trabajo

- Las notas de entrega, demo, defensa, retrospectiva, planificación y reglas asociadas se gestionan en el proyecto Jira `WBSO`.
- `BH95` queda fuera de este flujo: corresponde al proyecto técnico SDD.
- El contexto de este proyecto se conserva también en archivos Markdown versionados dentro de `proyecto-wbs/contexto/`.

### Organización de las épicas en Jira — 2026-11-09

| Épica | Título en Jira | Alcance acordado |
| --- | --- | --- |
| [WBSO-1](https://martinporto.atlassian.net/browse/WBSO-1) | Producto y diseño | Investigación, planificación y definición del MVP. Incluye la gestión del hosting, el despliegue del frontend y del backend y su integración con el código fuente. |
| [WBSO-2](https://martinporto.atlassian.net/browse/WBSO-2) | Funcionalidad de la plataforma | Desarrollo de las funcionalidades de la plataforma. |
| [WBSO-3](https://martinporto.atlassian.net/browse/WBSO-3) | Seguridad y administración | Desarrollo de seguridad y administración. |
| [WBSO-4](https://martinporto.atlassian.net/browse/WBSO-4) | Pruebas y entrega | Paquete de pruebas ([WBSO-18](https://martinporto.atlassian.net/browse/WBSO-18)) y entrega del MVP ([WBSO-19](https://martinporto.atlassian.net/browse/WBSO-19)), que incluye código fuente, manuales, documentación técnica y demo. |

- Se eliminaron las subtareas duplicadas `WBSO-124` (Aplicación desplegada) y `WBSO-126` (Base de datos configurada). Se verificó que `WBSO-28`, `WBSO-29` y `WBSO-30` siguen bajo `WBSO-6`, dentro de la épica 1.
- El usuario eliminó `WBSO-16` (Aplicación web integrada). Se verificó que la épica 4 agrupa a `WBSO-18` y `WBSO-19` y se actualizó su título a «Pruebas y entrega».
- WBSO-19 agrupa trabajo técnico y académico para presentar al profesor. Corresponde tratarlo como una tarea de entrega dentro de la épica WBSO-4. La consulta del 6 de diciembre de 2026 confirma que ya es de tipo Tarea y su título vigente es «[4.2] Demo»; la reclasificación dejó de estar pendiente.
- Los 16 ítems del bloque 4.1 de la tabla de clasificación tienen como padre a [WBSO-151 — [4.3] Documentacion](https://martinporto.atlassian.net/browse/WBSO-151), una tarea de la épica WBSO-4. La consulta del 6 de diciembre de 2026 confirma las claves WBSO-221 a WBSO-236. Las referencias a issues existentes sirven para rastrear el trabajo previo.

### Conciliación de la entrega — 2026-12-06

- El usuario confirmó WBSO como proyecto de la entrega y solicitó sincronizar documentos, asignaciones, registros y cierres.
- Se consultaron los 220 issues del proyecto: 172 en Listo, 48 en Por hacer y 35 sin responsable. Los cuatro sprints del tablero 35 siguen en estado future.
- Se actualizó el backlog local conservando la exportación anterior como fotografía histórica. La [auditoría de sincronización](../docs/Entrega/auditoria-sincronizacion.md) registra las diferencias y los datos necesarios para continuar.
- WBSO-241 es actualmente «[4.4] Retrospectiva del equipo», de tipo Tarea y bajo WBSO-4. La propuesta histórica de ubicarla como subtarea de WBSO-19 ya no refleja Jira.
- Estas verificaciones actualizan el estado documental; no certifican implementación, pruebas ni aceptación, y no resuelven las reglas de negocio pendientes.

### Renumeración parcial del WBS original — 2026-12-06

- El usuario indicó adoptar la numeración vigente de Jira para las 95 tareas coincidentes y continuar después la conciliación desde el WBS hacia Jira.
- Se verificaron número destino, nombre funcional y padre contra WBSO. De esas 95 tareas, 86 cambiaron de número y 9 conservaron el existente; se mantuvieron sus nombres.
- El WBS conserva sus 107 tareas. Las otras 12 permanecen con identificadores anteriores en un bloque explícito pendiente de conciliación. No se trasladaron automáticamente los agregados de Jira al original ni se modificó Jira.
- La [tabla de equivalencias](equivalencias-numeracion-wbs.md) conserva los 95 mapeos y las 12 referencias pendientes. El WBS original sigue siendo la fuente de alcance y Jira debe obedecerlo a partir de esta base.

### Incorporación de Jira al WBS original — 2026-12-06

- El usuario indicó incorporar al WBS original todos los ítems adicionales de Jira y revisar después la dirección inversa.
- Se incorporaron los 28 ítems de trabajo identificados y el agrupador 4.3 Documentacion, conservando sus números y nombres funcionales de Jira.
- Se mantienen las 107 tareas anteriores: el WBS reúne ahora 135 ítems de trabajo, 123 con correspondencia explícita en Jira y 12 pendientes de conciliación con sus identificadores anteriores.
- Se mantienen separados los posibles solapamientos: 4.3.9 con 1.1.2 (WBS), 4.3.10 con 1.1.3 (User Story Map) y 4.3.11 con 1.1.4 (backlog), para revisarlos después.
- La tabla de equivalencias registra las 29 incorporaciones, incluyendo el agrupador. Jira no se modificó. A partir de esta incorporación, el WBS consolidado sigue siendo la fuente de verdad del alcance.

### Consolidación de Aplicación desplegada — 2026-12-06

- El usuario aceptó consolidar la equivalencia clara y conservar las tareas cuya cobertura todavía no se comprobó completamente.
- Se retiró únicamente la entrada independiente 1.15.1 «Aplicación desplegada» del WBS. Su alcance queda representado por 1.2.2, despliegue frontend (WBSO-28), y 1.2.3, despliegue backend (WBSO-29), según la equivalencia revisada y las decisiones previas de eliminar el ticket duplicado.
- El WBS queda con 134 ítems de trabajo: 123 con correspondencia explícita en Jira y 11 pendientes de conciliación. Las otras 11 entradas no se modificaron y no se alteró Jira.

### Retiro de siete tareas originales — 2026-12-06

- El usuario ordenó borrar del WBS las antiguas 1.13.1 Interfaz web, 1.13.2 Servidor de la aplicación, 1.13.3 Base de datos, 1.13.4 Integración entre frontend y backend, 1.13.5 Sistema de autenticación integrado, 1.13.6 Aplicación adaptable a dispositivos móviles y 1.15.2 Base de datos configurada, porque ya no corresponden como tareas independientes.
- Se retiraron exactamente esas siete entradas y el agrupador 1.13, que quedó vacío. Se conserva su registro histórico en la tabla de equivalencias, sin afirmar que se haya comprobado una equivalencia completa en Jira.
- El WBS queda con 127 ítems de trabajo: 123 con correspondencia explícita en Jira y 4 pendientes (1.15.3 Código fuente, 1.15.4 Manual del usuario, 1.15.5 Manual del administrador y 1.15.6 Documentación técnica). Jira y las restantes tareas funcionales no se modificaron.

### Retiro de Documentación técnica — 2026-12-06

- Por indicación expresa del usuario, se retiró también la entrada independiente 1.15.6 «Documentación técnica» del WBS.
- Quedan 126 ítems de trabajo: 123 con correspondencia explícita en Jira y 3 pendientes (1.15.3 Código fuente, 1.15.4 Manual del usuario y 1.15.5 Manual del administrador).
- Se conserva la trazabilidad histórica del retiro. Los entregables específicos de 4.3 Documentacion y Jira no se modificaron.

### Ubicación de Código fuente y Manuales — 2026-12-06

- El usuario indicó colocar Código fuente dentro de 4.3 Documentacion y crear una sección Manuales con los dos manuales.
- Se asignaron 4.3.17 Código fuente, 4.5 Manuales, 4.5.1 Manual del usuario y 4.5.2 Manual del administrador, respetando la numeración existente.
- Se retiraron del WBS los identificadores anteriores 1.15.3, 1.15.4 y 1.15.5, conservando su equivalencia en el registro. El WBS mantiene 126 ítems de trabajo y ya no tiene tareas con numeración anterior.
- Quedan pendientes de registrar en Jira esas tres tareas y el agrupador 4.5 Manuales. Esta reubicación modificó únicamente documentación local.

### Registro de Código fuente y Manuales en Jira — 2026-12-06

- El usuario autorizó registrar los tres entregables y su agrupador en el último sprint del tablero WBSO. Se verificó que corresponde a Sprint 4, ID 42.
- Se creó WBSO-242 «[4.5] Manuales», de tipo Tarea, bajo WBSO-4.
- Se creó WBSO-243 «[4.3.17] Código fuente», de tipo Subtask, bajo WBSO-151.
- Se crearon WBSO-244 «[4.5.1] Manual del usuario» y WBSO-245 «[4.5.2] Manual del administrador», de tipo Subtask, bajo WBSO-242.
- Se confirmó en los datos del tablero que WBSO-151 y WBSO-242 pertenecen a Sprint 4 y contienen esas tres subtareas. Las subtareas siguen el sprint de sus padres y no aparecen como filas independientes en JQL por sprint.
- Los cuatro registros nuevos están en Por hacer y sin asignar; no se certificó su finalización. El proyecto queda con 224 issues: 172 en Listo, 52 en Por hacer y 39 sin responsable. Los 126 ítems de trabajo del WBS tienen ahora correspondencia explícita en Jira; permanecen por revisar los solapamientos y el resto de la documentación derivada.

### Consolidación de artefactos de planificación en Documentación — 2026-12-07

- El usuario decidió que WBS, User Story Map y Product Backlog queden únicamente bajo el capítulo 4.3 Documentación, en los ítems 4.3.9, 4.3.10 y 4.3.11.
- Se retiraron del WBS canónico los duplicados 1.1.2, 1.1.3 y 1.1.4. El WBS vigente pasa de 126 a 123 ítems de trabajo; no se modificó el alcance de los demás ítems.
- WBSO-21, WBSO-22 y WBSO-23 ya estaban Listo. Se conservaron como registros históricos vinculados y señalados como duplicados de WBSO-229, WBSO-230 y WBSO-231, respectivamente, para preservar su historial.
- Los entregables vigentes 4.3.9–4.3.11 conservan sus títulos, jerarquía y estados actuales.

## Pendientes de definir y sincronizar

- Si los estados de sesión se mantienen exactamente como Pendiente, Aceptada, Completada y Cancelada.
- Qué ocurre con los créditos ante cancelación, cancelación tardía o inasistencia.
- Qué issues concretos se crearán a partir de cada nota.
