# Backlog de WBSO — fotografía de Jira del 6 de diciembre de 2026

**Consulta directa a Jira:** 6 de diciembre de 2026 (America/Argentina/Buenos_Aires). Esta fotografía precede las asignaciones y cambios de estado posteriores, y la consolidación de duplicados del 7 de diciembre; no es el estado actual del tablero.
**Proyecto:** WBSO. **Tablero:** [WBSO board](https://martinporto.atlassian.net/jira/software/projects/WBSO/boards/35/backlog).
**Cobertura:** 224 issues, obtenidos en tres páginas de la consulta `project = WBSO ORDER BY key ASC`.

| Indicador | Cantidad |
|---|---:|
| Total | 224 |
| Listo | 172 |
| Por hacer | 52 |
| Sin responsable | 39 |

Los estados y responsables reproducen Jira. «Listo» expresa el estado registrado; esta consulta no verifica la ejecución de pruebas ni la implementación. Las variantes Backend y Frontend se conservan como tickets separados. Los números visibles de Jira son los vigentes y pueden diferir del WBS original histórico.

La exportación anterior queda conservada en [backlog-exportacion-historica.md](docs/Entrega/backlog-exportacion-historica.md). El [WBS original](wbs-original.md) conserva su valor histórico y no se reescribe para ajustarlo a esta fotografía.

## Sprints registrados en el tablero

| Sprint | ID | Estado en Jira | Inicio previsto (Buenos Aires) | Fin previsto (Buenos Aires) |
|---|---:|---|---|---|
| Sprint 1 | 39 | future | 2026-09-24 09:00 | 2026-10-08 18:00 |
| Sprint 2 | 40 | future | 2026-10-08 09:00 | 2026-10-22 18:00 |
| Sprint 3 | 41 | future | 2026-10-22 09:00 | 2026-11-05 18:00 |
| Sprint 4 | 42 | future | 2026-11-05 09:00 | 2026-11-19 18:00 |

Los cuatro sprints siguen en `future`, aunque sus fechas previstas ya pasaron. No se iniciaron ni cerraron durante esta sincronización. Esta fotografía no vuelve a consultar la pertenencia de cada issue a un sprint; los repartos de la exportación histórica no se presentan como actuales.

## Jerarquía vigente

### WBSO-1 — [1] Producto y diseño

| Issue | Resumen | Tipo | Estado | Responsable | Padre |
|---|---|---|---|---|---|
| [WBSO-1](https://martinporto.atlassian.net/browse/WBSO-1) | [1] Producto y diseño | Epic | Por hacer | Sin asignar | — |
| [WBSO-5](https://martinporto.atlassian.net/browse/WBSO-5) | [1.1] Planificación y definición del MVP | Tarea | Listo | martin porto | WBSO-1 |
| [WBSO-20](https://martinporto.atlassian.net/browse/WBSO-20) | [1.1.1] Redacción de la especificación del MVP | Subtask | Listo | martin porto | WBSO-5 |
| [WBSO-21](https://martinporto.atlassian.net/browse/WBSO-21) | [1.1.2] Elaboración de la WBS | Subtask | Listo | martin porto | WBSO-5 |
| [WBSO-22](https://martinporto.atlassian.net/browse/WBSO-22) | [1.1.3] Elaboración del User Story Map | Subtask | Listo | martin porto | WBSO-5 |
| [WBSO-23](https://martinporto.atlassian.net/browse/WBSO-23) | [1.1.4] Elaboración del backlog | Subtask | Listo | martin porto | WBSO-5 |
| [WBSO-24](https://martinporto.atlassian.net/browse/WBSO-24) | [1.1.5] Creación, configuración y carga de épicas, historias y tareas en el tablero de Jira | Subtask | Listo | martin porto | WBSO-5 |
| [WBSO-25](https://martinporto.atlassian.net/browse/WBSO-25) | [1.1.6] Política de contenidos permitidos | Subtask | Listo | martin porto | WBSO-5 |
| [WBSO-26](https://martinporto.atlassian.net/browse/WBSO-26) | [1.1.7] Casos de uso | Subtask | Listo | martin porto | WBSO-5 |
| [WBSO-6](https://martinporto.atlassian.net/browse/WBSO-6) | [1.2] Gestión, despliegue e integración de la plataforma | Tarea | Listo | martin porto | WBSO-1 |
| [WBSO-27](https://martinporto.atlassian.net/browse/WBSO-27) | [1.2.1] Asunción de la responsabilidad y liderazgo del proyecto | Subtask | Listo | martin porto | WBSO-6 |
| [WBSO-28](https://martinporto.atlassian.net/browse/WBSO-28) | [1.2.2] Investigación, selección y configuración del hosting público gratuito y despliegue del frontend | Subtask | Listo | martin porto | WBSO-6 |
| [WBSO-29](https://martinporto.atlassian.net/browse/WBSO-29) | [1.2.3] Investigación, selección y configuración del hosting público gratuito y despliegue del backend | Subtask | Listo | martin porto | WBSO-6 |
| [WBSO-30](https://martinporto.atlassian.net/browse/WBSO-30) | [1.2.4] Integración de los despliegues con el código fuente | Subtask | Listo | martin porto | WBSO-6 |

### WBSO-2 — [2] Funcionalidad de la plataforma

| Issue | Resumen | Tipo | Estado | Responsable | Padre |
|---|---|---|---|---|---|
| [WBSO-2](https://martinporto.atlassian.net/browse/WBSO-2) | [2] Funcionalidad de la plataforma | Epic | Por hacer | Sin asignar | — |
| [WBSO-7](https://martinporto.atlassian.net/browse/WBSO-7) | [2.1] Sistema de usuarios | Historia | Listo | Sin asignar | WBSO-2 |
| [WBSO-33](https://martinporto.atlassian.net/browse/WBSO-33) | [2.1.1] [Backend] Módulo de registro | Subtask | Listo | Nicolas allende | WBSO-7 |
| [WBSO-34](https://martinporto.atlassian.net/browse/WBSO-34) | [2.1.2] [Backend] Módulo de inicio y cierre de sesión | Subtask | Listo | Nicolas allende | WBSO-7 |
| [WBSO-35](https://martinporto.atlassian.net/browse/WBSO-35) | [2.1.3] [Backend] Recuperación de contraseña | Subtask | Listo | Nicolas allende | WBSO-7 |
| [WBSO-36](https://martinporto.atlassian.net/browse/WBSO-36) | [2.1.4] [Backend] Perfil de usuario | Subtask | Listo | Nicolas allende | WBSO-7 |
| [WBSO-37](https://martinporto.atlassian.net/browse/WBSO-37) | [2.1.9] [Backend] Configuración de disponibilidad horaria | Subtask | Listo | Nicolas allende | WBSO-7 |
| [WBSO-38](https://martinporto.atlassian.net/browse/WBSO-38) | [2.1.5] [Backend] Registro de conocimientos que puede enseñar | Subtask | Listo | Nicolas allende | WBSO-7 |
| [WBSO-39](https://martinporto.atlassian.net/browse/WBSO-39) | [2.1.6] [Backend] Registro de conocimientos que desea aprender | Subtask | Listo | Nicolas allende | WBSO-7 |
| [WBSO-40](https://martinporto.atlassian.net/browse/WBSO-40) | [2.1.10] [Backend] Visualización del saldo de créditos | Subtask | Listo | Nicolas allende | WBSO-7 |
| [WBSO-41](https://martinporto.atlassian.net/browse/WBSO-41) | [2.1.8] [Backend] Configuración de modalidad | Subtask | Listo | Nicolas allende | WBSO-7 |
| [WBSO-42](https://martinporto.atlassian.net/browse/WBSO-42) | [2.1.7] [Backend] Configuración de nivel | Subtask | Listo | Nicolas allende | WBSO-7 |
| [WBSO-131](https://martinporto.atlassian.net/browse/WBSO-131) | [2.1.1] [Frontend] Módulo de registro | Subtask | Listo | dpareja | WBSO-7 |
| [WBSO-132](https://martinporto.atlassian.net/browse/WBSO-132) | [2.1.2] [Frontend] Módulo de inicio y cierre de sesión | Subtask | Listo | dpareja | WBSO-7 |
| [WBSO-133](https://martinporto.atlassian.net/browse/WBSO-133) | [2.1.3] [Frontend] Recuperación de contraseña | Subtask | Listo | dpareja | WBSO-7 |
| [WBSO-134](https://martinporto.atlassian.net/browse/WBSO-134) | [2.1.4] [Frontend] Perfil de usuario | Subtask | Listo | dpareja | WBSO-7 |
| [WBSO-135](https://martinporto.atlassian.net/browse/WBSO-135) | [2.1.5] [Frontend] Registro de conocimientos que puede enseñar | Subtask | Listo | dpareja | WBSO-7 |
| [WBSO-136](https://martinporto.atlassian.net/browse/WBSO-136) | [2.1.6] [Frontend] Registro de conocimientos que desea aprender | Subtask | Listo | dpareja | WBSO-7 |
| [WBSO-137](https://martinporto.atlassian.net/browse/WBSO-137) | [2.1.7] [Frontend] Configuración de nivel | Subtask | Listo | dpareja | WBSO-7 |
| [WBSO-138](https://martinporto.atlassian.net/browse/WBSO-138) | [2.1.8] [Frontend] Configuración de modalidad | Subtask | Listo | dpareja | WBSO-7 |
| [WBSO-139](https://martinporto.atlassian.net/browse/WBSO-139) | [2.1.9] [Frontend] Configuración de disponibilidad horaria | Subtask | Listo | dpareja | WBSO-7 |
| [WBSO-140](https://martinporto.atlassian.net/browse/WBSO-140) | [2.1.10] [Frontend] Visualización del saldo de créditos | Subtask | Listo | dpareja | WBSO-7 |
| [WBSO-8](https://martinporto.atlassian.net/browse/WBSO-8) | [2.2] Sistema de publicaciones | Historia | Listo | Sin asignar | WBSO-2 |
| [WBSO-43](https://martinporto.atlassian.net/browse/WBSO-43) | [2.2.1] [Backend] Formulario de publicación | Subtask | Listo | Nicolas allende | WBSO-8 |
| [WBSO-44](https://martinporto.atlassian.net/browse/WBSO-44) | [2.2.2] [Backend] Catálogo de categorías | Subtask | Listo | Nicolas allende | WBSO-8 |
| [WBSO-45](https://martinporto.atlassian.net/browse/WBSO-45) | [2.2.3] [Backend] Descripción del aprendizaje ofrecido | Subtask | Listo | Nicolas allende | WBSO-8 |
| [WBSO-46](https://martinporto.atlassian.net/browse/WBSO-46) | [2.2.4] [Backend] Selección del nivel | Subtask | Listo | Nicolas allende | WBSO-8 |
| [WBSO-47](https://martinporto.atlassian.net/browse/WBSO-47) | [2.2.5] [Backend] Selección de modalidad | Subtask | Listo | Nicolas allende | WBSO-8 |
| [WBSO-48](https://martinporto.atlassian.net/browse/WBSO-48) | [2.2.9] [Backend] Validación de contenido | Subtask | Listo | Nicolas allende | WBSO-8 |
| [WBSO-49](https://martinporto.atlassian.net/browse/WBSO-49) | [2.2.6] [Backend] Duración estimada | Subtask | Listo | Nicolas allende | WBSO-8 |
| [WBSO-50](https://martinporto.atlassian.net/browse/WBSO-50) | [2.2.7] [Backend] Valor en créditos | Subtask | Listo | Nicolas allende | WBSO-8 |
| [WBSO-52](https://martinporto.atlassian.net/browse/WBSO-52) | [2.2.8] [Backend] Gestión de publicaciones | Subtask | Listo | Nicolas allende | WBSO-8 |
| [WBSO-141](https://martinporto.atlassian.net/browse/WBSO-141) | [2.2.1] [Frontend] Formulario de publicación | Subtask | Listo | dpareja | WBSO-8 |
| [WBSO-142](https://martinporto.atlassian.net/browse/WBSO-142) | [2.2.2] [Frontend] Catálogo de categorías | Subtask | Listo | dpareja | WBSO-8 |
| [WBSO-143](https://martinporto.atlassian.net/browse/WBSO-143) | [2.2.3] [Frontend] Descripción del aprendizaje ofrecido | Subtask | Listo | dpareja | WBSO-8 |
| [WBSO-144](https://martinporto.atlassian.net/browse/WBSO-144) | [2.2.4] [Frontend] Selección del nivel | Subtask | Listo | dpareja | WBSO-8 |
| [WBSO-145](https://martinporto.atlassian.net/browse/WBSO-145) | [2.2.5] [Frontend] Selección de modalidad | Subtask | Listo | dpareja | WBSO-8 |
| [WBSO-146](https://martinporto.atlassian.net/browse/WBSO-146) | [2.2.6] [Frontend] Duración estimada | Subtask | Listo | dpareja | WBSO-8 |
| [WBSO-147](https://martinporto.atlassian.net/browse/WBSO-147) | [2.2.7] [Frontend] Valor en créditos | Subtask | Listo | dpareja | WBSO-8 |
| [WBSO-148](https://martinporto.atlassian.net/browse/WBSO-148) | [2.2.8] [Frontend] Gestión de publicaciones | Subtask | Listo | dpareja | WBSO-8 |
| [WBSO-149](https://martinporto.atlassian.net/browse/WBSO-149) | [2.2.9] [Frontend] Validación de contenido | Subtask | Listo | dpareja | WBSO-8 |
| [WBSO-9](https://martinporto.atlassian.net/browse/WBSO-9) | [2.3] Sistema de búsqueda y compatibilidad | Historia | Listo | Sin asignar | WBSO-2 |
| [WBSO-51](https://martinporto.atlassian.net/browse/WBSO-51) | [2.3.1] [Backend] Buscador de aprendizajes | Subtask | Listo | Nicolas allende | WBSO-9 |
| [WBSO-53](https://martinporto.atlassian.net/browse/WBSO-53) | [2.3.2] [Backend] Filtros de búsqueda | Subtask | Listo | Nicolas allende | WBSO-9 |
| [WBSO-54](https://martinporto.atlassian.net/browse/WBSO-54) | [2.3.3] [Backend] Resultados de búsqueda | Subtask | Listo | Nicolas allende | WBSO-9 |
| [WBSO-55](https://martinporto.atlassian.net/browse/WBSO-55) | [2.3.4] [Backend] Vista de perfiles compatibles | Subtask | Listo | Nicolas allende | WBSO-9 |
| [WBSO-56](https://martinporto.atlassian.net/browse/WBSO-56) | [2.3.5] [Backend] Motor de compatibilidad basado en reglas | Subtask | Listo | Nicolas allende | WBSO-9 |
| [WBSO-57](https://martinporto.atlassian.net/browse/WBSO-57) | [2.3.6] [Backend] Detección de coincidencias horarias | Subtask | Listo | Nicolas allende | WBSO-9 |
| [WBSO-58](https://martinporto.atlassian.net/browse/WBSO-58) | [2.3.7] [Backend] Detección de intercambios recíprocos | Subtask | Listo | Nicolas allende | WBSO-9 |
| [WBSO-157](https://martinporto.atlassian.net/browse/WBSO-157) | [2.3.1] [Frontend] Buscador de aprendizajes | Subtask | Listo | dpareja | WBSO-9 |
| [WBSO-158](https://martinporto.atlassian.net/browse/WBSO-158) | [2.3.2] [Frontend] Filtros de búsqueda | Subtask | Listo | dpareja | WBSO-9 |
| [WBSO-159](https://martinporto.atlassian.net/browse/WBSO-159) | [2.3.3] [Frontend] Resultados de búsqueda | Subtask | Listo | dpareja | WBSO-9 |
| [WBSO-160](https://martinporto.atlassian.net/browse/WBSO-160) | [2.3.4] [Frontend] Vista de perfiles compatibles | Subtask | Listo | dpareja | WBSO-9 |
| [WBSO-161](https://martinporto.atlassian.net/browse/WBSO-161) | [2.3.5] [Frontend] Motor de compatibilidad basado en reglas | Subtask | Listo | dpareja | WBSO-9 |
| [WBSO-162](https://martinporto.atlassian.net/browse/WBSO-162) | [2.3.6] [Frontend] Detección de coincidencias horarias | Subtask | Listo | dpareja | WBSO-9 |
| [WBSO-163](https://martinporto.atlassian.net/browse/WBSO-163) | [2.3.7] [Frontend] Detección de intercambios recíprocos | Subtask | Listo | dpareja | WBSO-9 |
| [WBSO-10](https://martinporto.atlassian.net/browse/WBSO-10) | [2.4] Sistema de solicitudes y sesiones | Historia | Por hacer | Sin asignar | WBSO-2 |
| [WBSO-59](https://martinporto.atlassian.net/browse/WBSO-59) | [2.4.1] [Backend] Formulario de solicitud | Subtask | Listo | Nicolas allende | WBSO-10 |
| [WBSO-60](https://martinporto.atlassian.net/browse/WBSO-60) | [2.4.2] [Backend] Gestión de solicitudes recibidas | Subtask | Listo | Nicolas allende | WBSO-10 |
| [WBSO-61](https://martinporto.atlassian.net/browse/WBSO-61) | [2.4.3] [Backend] Gestión de solicitudes enviadas | Subtask | Listo | Nicolas allende | WBSO-10 |
| [WBSO-62](https://martinporto.atlassian.net/browse/WBSO-62) | [2.4.4] [Backend] Estados de las solicitudes | Subtask | Listo | Nicolas allende | WBSO-10 |
| [WBSO-63](https://martinporto.atlassian.net/browse/WBSO-63) | [2.4.5] [Backend] Agenda de sesiones | Subtask | Listo | Nicolas allende | WBSO-10 |
| [WBSO-64](https://martinporto.atlassian.net/browse/WBSO-64) | [2.4.6] [Backend] Gestión de fechas y horarios | Subtask | Listo | Nicolas allende | WBSO-10 |
| [WBSO-65](https://martinporto.atlassian.net/browse/WBSO-65) | [2.4.7] [Backend] Registro de modalidad | Subtask | Listo | Nicolas allende | WBSO-10 |
| [WBSO-66](https://martinporto.atlassian.net/browse/WBSO-66) | [2.4.8] [Backend] Confirmación de sesión completada | Subtask | Listo | Nicolas allende | WBSO-10 |
| [WBSO-67](https://martinporto.atlassian.net/browse/WBSO-67) | [2.4.9] [Backend] Control de superposición de horarios | Subtask | Listo | Nicolas allende | WBSO-10 |
| [WBSO-164](https://martinporto.atlassian.net/browse/WBSO-164) | [2.4.1] [Frontend] Formulario de solicitud | Subtask | Listo | dpareja | WBSO-10 |
| [WBSO-165](https://martinporto.atlassian.net/browse/WBSO-165) | [2.4.2] [Frontend] Gestión de solicitudes recibidas | Subtask | Listo | dpareja | WBSO-10 |
| [WBSO-166](https://martinporto.atlassian.net/browse/WBSO-166) | [2.4.3] [Frontend] Gestión de solicitudes enviadas | Subtask | Listo | dpareja | WBSO-10 |
| [WBSO-167](https://martinporto.atlassian.net/browse/WBSO-167) | [2.4.4] [Frontend] Estados de las solicitudes | Subtask | Listo | dpareja | WBSO-10 |
| [WBSO-168](https://martinporto.atlassian.net/browse/WBSO-168) | [2.4.5] [Frontend] Agenda de sesiones | Subtask | Listo | dpareja | WBSO-10 |
| [WBSO-169](https://martinporto.atlassian.net/browse/WBSO-169) | [2.4.6] [Frontend] Gestión de fechas y horarios | Subtask | Listo | dpareja | WBSO-10 |
| [WBSO-170](https://martinporto.atlassian.net/browse/WBSO-170) | [2.4.7] [Frontend] Registro de modalidad | Subtask | Listo | dpareja | WBSO-10 |
| [WBSO-171](https://martinporto.atlassian.net/browse/WBSO-171) | [2.4.8] [Frontend] Confirmación de sesión completada | Subtask | Listo | dpareja | WBSO-10 |
| [WBSO-172](https://martinporto.atlassian.net/browse/WBSO-172) | [2.4.9] [Frontend] Control de superposición de horarios | Subtask | Listo | dpareja | WBSO-10 |
| [WBSO-216](https://martinporto.atlassian.net/browse/WBSO-216) | [2.4.10] Analizar los casos de clase cancelada o con fecha vencida | Subtask | Por hacer | Sin asignar | WBSO-10 |
| [WBSO-219](https://martinporto.atlassian.net/browse/WBSO-219) | [2.4.11] Analizar los estados de sesión y la cancelación por ambas partes | Subtask | Por hacer | Sin asignar | WBSO-10 |
| [WBSO-11](https://martinporto.atlassian.net/browse/WBSO-11) | [2.5] Sistema de créditos virtuales | Historia | Por hacer | Sin asignar | WBSO-2 |
| [WBSO-68](https://martinporto.atlassian.net/browse/WBSO-68) | [2.5.1] [Backend] Saldo de créditos | Subtask | Listo | Nicolas allende | WBSO-11 |
| [WBSO-69](https://martinporto.atlassian.net/browse/WBSO-69) | [2.5.2] [Backend] Asignación inicial de créditos | Subtask | Listo | Nicolas allende | WBSO-11 |
| [WBSO-70](https://martinporto.atlassian.net/browse/WBSO-70) | [2.5.3] [Backend] Reserva de créditos | Subtask | Listo | Nicolas allende | WBSO-11 |
| [WBSO-71](https://martinporto.atlassian.net/browse/WBSO-71) | [2.5.4] [Backend] Transferencia de créditos | Subtask | Listo | Nicolas allende | WBSO-11 |
| [WBSO-72](https://martinporto.atlassian.net/browse/WBSO-72) | [2.5.5] [Backend] Cancelación de movimientos | Subtask | Listo | Nicolas allende | WBSO-11 |
| [WBSO-73](https://martinporto.atlassian.net/browse/WBSO-73) | [2.5.6] [Backend] Historial de créditos | Subtask | Listo | Nicolas allende | WBSO-11 |
| [WBSO-74](https://martinporto.atlassian.net/browse/WBSO-74) | [2.5.7] [Backend] Registro de intercambios recíprocos | Subtask | Listo | Nicolas allende | WBSO-11 |
| [WBSO-75](https://martinporto.atlassian.net/browse/WBSO-75) | [2.5.8] [Backend] Restricción de conversión a dinero | Subtask | Listo | Nicolas allende | WBSO-11 |
| [WBSO-173](https://martinporto.atlassian.net/browse/WBSO-173) | [2.5.1] [Frontend] Saldo de créditos | Subtask | Listo | dpareja | WBSO-11 |
| [WBSO-174](https://martinporto.atlassian.net/browse/WBSO-174) | [2.5.2] [Frontend] Asignación inicial de créditos | Subtask | Listo | dpareja | WBSO-11 |
| [WBSO-175](https://martinporto.atlassian.net/browse/WBSO-175) | [2.5.3] [Frontend] Reserva de créditos | Subtask | Listo | dpareja | WBSO-11 |
| [WBSO-176](https://martinporto.atlassian.net/browse/WBSO-176) | [2.5.4] [Frontend] Transferencia de créditos | Subtask | Listo | dpareja | WBSO-11 |
| [WBSO-177](https://martinporto.atlassian.net/browse/WBSO-177) | [2.5.5] [Frontend] Cancelación de movimientos | Subtask | Listo | dpareja | WBSO-11 |
| [WBSO-178](https://martinporto.atlassian.net/browse/WBSO-178) | [2.5.6] [Frontend] Historial de créditos | Subtask | Listo | dpareja | WBSO-11 |
| [WBSO-179](https://martinporto.atlassian.net/browse/WBSO-179) | [2.5.7] [Frontend] Registro de intercambios recíprocos | Subtask | Listo | dpareja | WBSO-11 |
| [WBSO-180](https://martinporto.atlassian.net/browse/WBSO-180) | [2.5.8] [Frontend] Restricción de conversión a dinero | Subtask | Listo | dpareja | WBSO-11 |
| [WBSO-220](https://martinporto.atlassian.net/browse/WBSO-220) | [2.5.9] Definir la custodia y devolución de créditos al cancelar una clase | Subtask | Por hacer | Sin asignar | WBSO-11 |
| [WBSO-12](https://martinporto.atlassian.net/browse/WBSO-12) | [2.6] Sistema de historial | Historia | Por hacer | Sin asignar | WBSO-2 |
| [WBSO-76](https://martinporto.atlassian.net/browse/WBSO-76) | [2.6.1] [Backend] Historial de solicitudes | Subtask | Listo | Nicolas allende | WBSO-12 |
| [WBSO-77](https://martinporto.atlassian.net/browse/WBSO-77) | [2.6.2] [Backend] Historial de sesiones | Subtask | Listo | Nicolas allende | WBSO-12 |
| [WBSO-78](https://martinporto.atlassian.net/browse/WBSO-78) | [2.6.3] [Backend] Historial de conocimientos enseñados | Subtask | Listo | Nicolas allende | WBSO-12 |
| [WBSO-79](https://martinporto.atlassian.net/browse/WBSO-79) | [2.6.4] [Backend] Historial de conocimientos aprendidos | Subtask | Listo | Nicolas allende | WBSO-12 |
| [WBSO-80](https://martinporto.atlassian.net/browse/WBSO-80) | [2.6.5] [Backend] Historial de movimientos de créditos | Subtask | Listo | Nicolas allende | WBSO-12 |
| [WBSO-81](https://martinporto.atlassian.net/browse/WBSO-81) | [2.6.6] [Backend] Historial de calificaciones | Subtask | Listo | Nicolas allende | WBSO-12 |
| [WBSO-181](https://martinporto.atlassian.net/browse/WBSO-181) | [2.6.1] [Frontend] Historial de solicitudes | Subtask | Listo | dpareja | WBSO-12 |
| [WBSO-182](https://martinporto.atlassian.net/browse/WBSO-182) | [2.6.2] [Frontend] Historial de sesiones | Subtask | Listo | dpareja | WBSO-12 |
| [WBSO-183](https://martinporto.atlassian.net/browse/WBSO-183) | [2.6.3] [Frontend] Historial de conocimientos enseñados | Subtask | Listo | dpareja | WBSO-12 |
| [WBSO-184](https://martinporto.atlassian.net/browse/WBSO-184) | [2.6.4] [Frontend] Historial de conocimientos aprendidos | Subtask | Listo | dpareja | WBSO-12 |
| [WBSO-185](https://martinporto.atlassian.net/browse/WBSO-185) | [2.6.5] [Frontend] Historial de movimientos de créditos | Subtask | Listo | dpareja | WBSO-12 |
| [WBSO-186](https://martinporto.atlassian.net/browse/WBSO-186) | [2.6.6] [Frontend] Historial de calificaciones | Subtask | Listo | dpareja | WBSO-12 |
| [WBSO-217](https://martinporto.atlassian.net/browse/WBSO-217) | [2.6.7] Agregar un filtro para clases cobradas o completadas | Subtask | Por hacer | Sin asignar | WBSO-12 |
| [WBSO-13](https://martinporto.atlassian.net/browse/WBSO-13) | [2.7] Sistema de calificaciones y reputación | Historia | Por hacer | Sin asignar | WBSO-2 |
| [WBSO-82](https://martinporto.atlassian.net/browse/WBSO-82) | [2.7.1] [Backend] Formulario de calificación | Subtask | Listo | Nicolas allende | WBSO-13 |
| [WBSO-83](https://martinporto.atlassian.net/browse/WBSO-83) | [2.7.2] [Backend] Puntuación de 1 a 5 | Subtask | Listo | Nicolas allende | WBSO-13 |
| [WBSO-84](https://martinporto.atlassian.net/browse/WBSO-84) | [2.7.3] [Backend] Comentarios sobre las sesiones | Subtask | Listo | Nicolas allende | WBSO-13 |
| [WBSO-85](https://martinporto.atlassian.net/browse/WBSO-85) | [2.7.4] [Backend] Calificación promedio | Subtask | Listo | Nicolas allende | WBSO-13 |
| [WBSO-86](https://martinporto.atlassian.net/browse/WBSO-86) | [2.7.5] [Backend] Reputación visible en el perfil | Subtask | Listo | Nicolas allende | WBSO-13 |
| [WBSO-87](https://martinporto.atlassian.net/browse/WBSO-87) | [2.7.6] [Backend] Control de calificaciones duplicadas | Subtask | Listo | Nicolas allende | WBSO-13 |
| [WBSO-88](https://martinporto.atlassian.net/browse/WBSO-88) | [2.7.7] [Backend] Validación de sesión completada | Subtask | Listo | Nicolas allende | WBSO-13 |
| [WBSO-187](https://martinporto.atlassian.net/browse/WBSO-187) | [2.7.1] [Frontend] Formulario de calificación | Subtask | Listo | dpareja | WBSO-13 |
| [WBSO-188](https://martinporto.atlassian.net/browse/WBSO-188) | [2.7.2] [Frontend] Puntuación de 1 a 5 | Subtask | Listo | dpareja | WBSO-13 |
| [WBSO-189](https://martinporto.atlassian.net/browse/WBSO-189) | [2.7.3] [Frontend] Comentarios sobre las sesiones | Subtask | Listo | dpareja | WBSO-13 |
| [WBSO-190](https://martinporto.atlassian.net/browse/WBSO-190) | [2.7.4] [Frontend] Calificación promedio | Subtask | Listo | dpareja | WBSO-13 |
| [WBSO-191](https://martinporto.atlassian.net/browse/WBSO-191) | [2.7.5] [Frontend] Reputación visible en el perfil | Subtask | Listo | dpareja | WBSO-13 |
| [WBSO-192](https://martinporto.atlassian.net/browse/WBSO-192) | [2.7.6] [Frontend] Control de calificaciones duplicadas | Subtask | Listo | dpareja | WBSO-13 |
| [WBSO-193](https://martinporto.atlassian.net/browse/WBSO-193) | [2.7.7] [Frontend] Validación de sesión completada | Subtask | Listo | dpareja | WBSO-13 |
| [WBSO-14](https://martinporto.atlassian.net/browse/WBSO-14) | [2.8] Sistema de notificaciones | Historia | Por hacer | Sin asignar | WBSO-2 |
| [WBSO-89](https://martinporto.atlassian.net/browse/WBSO-89) | [2.8.1] [Backend] Notificación de nueva solicitud | Subtask | Listo | Nicolas allende | WBSO-14 |
| [WBSO-90](https://martinporto.atlassian.net/browse/WBSO-90) | [2.8.2] [Backend] Notificación de aceptación o rechazo | Subtask | Listo | Nicolas allende | WBSO-14 |
| [WBSO-91](https://martinporto.atlassian.net/browse/WBSO-91) | [2.8.3] [Backend] Notificación de cancelación | Subtask | Listo | Nicolas allende | WBSO-14 |
| [WBSO-92](https://martinporto.atlassian.net/browse/WBSO-92) | [2.8.4] [Backend] Notificación de modificación de horario | Subtask | Listo | Nicolas allende | WBSO-14 |
| [WBSO-93](https://martinporto.atlassian.net/browse/WBSO-93) | [2.8.5] [Backend] Recordatorio de sesión | Subtask | Listo | Nicolas allende | WBSO-14 |
| [WBSO-94](https://martinporto.atlassian.net/browse/WBSO-94) | [2.8.6] [Backend] Notificación de transferencia de créditos | Subtask | Listo | Nicolas allende | WBSO-14 |
| [WBSO-95](https://martinporto.atlassian.net/browse/WBSO-95) | [2.8.7] [Backend] Notificación de nueva calificación | Subtask | Listo | Nicolas allende | WBSO-14 |
| [WBSO-194](https://martinporto.atlassian.net/browse/WBSO-194) | [2.8.1] [Frontend] Notificación de nueva solicitud | Subtask | Listo | dpareja | WBSO-14 |
| [WBSO-195](https://martinporto.atlassian.net/browse/WBSO-195) | [2.8.2] [Frontend] Notificación de aceptación o rechazo | Subtask | Listo | dpareja | WBSO-14 |
| [WBSO-196](https://martinporto.atlassian.net/browse/WBSO-196) | [2.8.3] [Frontend] Notificación de cancelación | Subtask | Listo | dpareja | WBSO-14 |
| [WBSO-197](https://martinporto.atlassian.net/browse/WBSO-197) | [2.8.4] [Frontend] Notificación de modificación de horario | Subtask | Listo | dpareja | WBSO-14 |
| [WBSO-198](https://martinporto.atlassian.net/browse/WBSO-198) | [2.8.5] [Frontend] Recordatorio de sesión | Subtask | Listo | dpareja | WBSO-14 |
| [WBSO-199](https://martinporto.atlassian.net/browse/WBSO-199) | [2.8.6] [Frontend] Notificación de transferencia de créditos | Subtask | Listo | dpareja | WBSO-14 |
| [WBSO-200](https://martinporto.atlassian.net/browse/WBSO-200) | [2.8.7] [Frontend] Notificación de nueva calificación | Subtask | Listo | dpareja | WBSO-14 |
| [WBSO-218](https://martinporto.atlassian.net/browse/WBSO-218) | [2.9] Mostrar las unidades de medida en la plataforma | Historia | Por hacer | Sin asignar | WBSO-2 |
| [WBSO-240](https://martinporto.atlassian.net/browse/WBSO-240) | [2.10] Preparar datos creíbles para la demo | Tarea | Por hacer | Sin asignar | WBSO-2 |

### WBSO-3 — [3] Seguridad y administración

| Issue | Resumen | Tipo | Estado | Responsable | Padre |
|---|---|---|---|---|---|
| [WBSO-3](https://martinporto.atlassian.net/browse/WBSO-3) | [3] Seguridad y administración | Epic | Por hacer | Sin asignar | — |
| [WBSO-15](https://martinporto.atlassian.net/browse/WBSO-15) | [3.2] Panel de administración | Historia | Por hacer | Sin asignar | WBSO-3 |
| [WBSO-104](https://martinporto.atlassian.net/browse/WBSO-104) | [3.2.1] [Backend] Gestión de usuarios | Subtask | Listo | Nicolas allende | WBSO-15 |
| [WBSO-105](https://martinporto.atlassian.net/browse/WBSO-105) | [3.2.3] [Backend] Gestión de denuncias | Subtask | Listo | Nicolas allende | WBSO-15 |
| [WBSO-106](https://martinporto.atlassian.net/browse/WBSO-106) | [3.2.2] [Backend] Gestión de publicaciones | Subtask | Listo | Nicolas allende | WBSO-15 |
| [WBSO-107](https://martinporto.atlassian.net/browse/WBSO-107) | [3.2.4] [Backend] Gestión de cuentas suspendidas | Subtask | Listo | Nicolas allende | WBSO-15 |
| [WBSO-108](https://martinporto.atlassian.net/browse/WBSO-108) | [3.2.5] [Backend] Gestión de categorías | Subtask | Listo | Nicolas allende | WBSO-15 |
| [WBSO-109](https://martinporto.atlassian.net/browse/WBSO-109) | [3.2.6] [Backend] Gestión de palabras prohibidas | Subtask | Listo | Nicolas allende | WBSO-15 |
| [WBSO-110](https://martinporto.atlassian.net/browse/WBSO-110) | [3.2.7] [Backend] Registro de decisiones administrativas | Subtask | Listo | Nicolas allende | WBSO-15 |
| [WBSO-209](https://martinporto.atlassian.net/browse/WBSO-209) | [3.2.1] [Frontend] Gestión de usuarios | Subtask | Listo | dpareja | WBSO-15 |
| [WBSO-210](https://martinporto.atlassian.net/browse/WBSO-210) | [3.2.2] [Frontend] Gestión de publicaciones | Subtask | Listo | dpareja | WBSO-15 |
| [WBSO-211](https://martinporto.atlassian.net/browse/WBSO-211) | [3.2.3] [Frontend] Gestión de denuncias | Subtask | Listo | dpareja | WBSO-15 |
| [WBSO-212](https://martinporto.atlassian.net/browse/WBSO-212) | [3.2.4] [Frontend] Gestión de cuentas suspendidas | Subtask | Listo | dpareja | WBSO-15 |
| [WBSO-213](https://martinporto.atlassian.net/browse/WBSO-213) | [3.2.5] [Frontend] Gestión de categorías | Subtask | Listo | dpareja | WBSO-15 |
| [WBSO-214](https://martinporto.atlassian.net/browse/WBSO-214) | [3.2.6] [Frontend] Gestión de palabras prohibidas | Subtask | Listo | dpareja | WBSO-15 |
| [WBSO-215](https://martinporto.atlassian.net/browse/WBSO-215) | [3.2.7] [Frontend] Registro de decisiones administrativas | Subtask | Listo | dpareja | WBSO-15 |
| [WBSO-17](https://martinporto.atlassian.net/browse/WBSO-17) | [3.1] Sistema de seguridad y moderación | Historia | Por hacer | Sin asignar | WBSO-3 |
| [WBSO-96](https://martinporto.atlassian.net/browse/WBSO-96) | [3.1.1] [Backend] Categorías de aprendizaje permitidas | Subtask | Listo | Nicolas allende | WBSO-17 |
| [WBSO-97](https://martinporto.atlassian.net/browse/WBSO-97) | [3.1.2] [Backend] Lista de palabras y expresiones prohibidas | Subtask | Listo | Nicolas allende | WBSO-17 |
| [WBSO-98](https://martinporto.atlassian.net/browse/WBSO-98) | [3.1.3] [Backend] Filtro de publicaciones | Subtask | Listo | Nicolas allende | WBSO-17 |
| [WBSO-99](https://martinporto.atlassian.net/browse/WBSO-99) | [3.1.4] [Backend] Sistema de denuncias | Subtask | Listo | Nicolas allende | WBSO-17 |
| [WBSO-100](https://martinporto.atlassian.net/browse/WBSO-100) | [3.1.5] [Backend] Registro de denuncias | Subtask | Listo | Nicolas allende | WBSO-17 |
| [WBSO-101](https://martinporto.atlassian.net/browse/WBSO-101) | [3.1.6] [Backend] Protección de datos personales | Subtask | Listo | Nicolas allende | WBSO-17 |
| [WBSO-102](https://martinporto.atlassian.net/browse/WBSO-102) | [3.1.7] [Backend] Control de acceso y permisos | Subtask | Listo | Nicolas allende | WBSO-17 |
| [WBSO-103](https://martinporto.atlassian.net/browse/WBSO-103) | [3.1.8] [Backend] Términos y condiciones | Subtask | Listo | Nicolas allende | WBSO-17 |
| [WBSO-201](https://martinporto.atlassian.net/browse/WBSO-201) | [3.1.1] [Frontend] Categorías de aprendizaje permitidas | Subtask | Listo | dpareja | WBSO-17 |
| [WBSO-202](https://martinporto.atlassian.net/browse/WBSO-202) | [3.1.2] [Frontend] Lista de palabras y expresiones prohibidas | Subtask | Listo | dpareja | WBSO-17 |
| [WBSO-203](https://martinporto.atlassian.net/browse/WBSO-203) | [3.1.3] [Frontend] Filtro de publicaciones | Subtask | Listo | dpareja | WBSO-17 |
| [WBSO-204](https://martinporto.atlassian.net/browse/WBSO-204) | [3.1.4] [Frontend] Sistema de denuncias | Subtask | Listo | dpareja | WBSO-17 |
| [WBSO-205](https://martinporto.atlassian.net/browse/WBSO-205) | [3.1.5] [Frontend] Registro de denuncias | Subtask | Listo | dpareja | WBSO-17 |
| [WBSO-206](https://martinporto.atlassian.net/browse/WBSO-206) | [3.1.6] [Frontend] Protección de datos personales | Subtask | Listo | dpareja | WBSO-17 |
| [WBSO-207](https://martinporto.atlassian.net/browse/WBSO-207) | [3.1.7] [Frontend] Control de acceso y permisos | Subtask | Listo | dpareja | WBSO-17 |
| [WBSO-208](https://martinporto.atlassian.net/browse/WBSO-208) | [3.1.8] [Frontend] Términos y condiciones | Subtask | Listo | dpareja | WBSO-17 |

### WBSO-4 — [4] Entrega

| Issue | Resumen | Tipo | Estado | Responsable | Padre |
|---|---|---|---|---|---|
| [WBSO-4](https://martinporto.atlassian.net/browse/WBSO-4) | [4] Entrega | Epic | Por hacer | Sin asignar | — |
| [WBSO-18](https://martinporto.atlassian.net/browse/WBSO-18) | [4.1] Paquete de pruebas | Tarea | Por hacer | Sin asignar | WBSO-4 |
| [WBSO-117](https://martinporto.atlassian.net/browse/WBSO-117) | [4.1.1] Pruebas funcionales | Subtask | Por hacer | Sin asignar | WBSO-18 |
| [WBSO-118](https://martinporto.atlassian.net/browse/WBSO-118) | [4.1.2] Pruebas de integración | Subtask | Por hacer | Sin asignar | WBSO-18 |
| [WBSO-119](https://martinporto.atlassian.net/browse/WBSO-119) | [4.1.3] Pruebas de seguridad | Subtask | Por hacer | Sin asignar | WBSO-18 |
| [WBSO-120](https://martinporto.atlassian.net/browse/WBSO-120) | [4.1.4] Pruebas de compatibilidad | Subtask | Por hacer | Sin asignar | WBSO-18 |
| [WBSO-121](https://martinporto.atlassian.net/browse/WBSO-121) | [4.1.5] Pruebas de usabilidad | Subtask | Por hacer | Sin asignar | WBSO-18 |
| [WBSO-122](https://martinporto.atlassian.net/browse/WBSO-122) | [4.1.6] Pruebas de aceptación | Subtask | Por hacer | Sin asignar | WBSO-18 |
| [WBSO-123](https://martinporto.atlassian.net/browse/WBSO-123) | [4.1.7] Registro de errores corregidos | Subtask | Por hacer | Sin asignar | WBSO-18 |
| [WBSO-19](https://martinporto.atlassian.net/browse/WBSO-19) | [4.2] Demo | Tarea | Por hacer | Sin asignar | WBSO-4 |
| [WBSO-130](https://martinporto.atlassian.net/browse/WBSO-130) | [4.2.7] Presentación y demostración del MVP | Subtask | Por hacer | Sin asignar | WBSO-19 |
| [WBSO-237](https://martinporto.atlassian.net/browse/WBSO-237) | [4.2.8] Acondicionar el repositorio y preparar los reportes de Git | Subtask | Por hacer | Sin asignar | WBSO-19 |
| [WBSO-238](https://martinporto.atlassian.net/browse/WBSO-238) | [4.2.9] Preparar dos computadoras para la demo en vivo | Subtask | Por hacer | Sin asignar | WBSO-19 |
| [WBSO-239](https://martinporto.atlassian.net/browse/WBSO-239) | [4.2.10] Preparar el replay de una reserva anticipada y su cancelación | Subtask | Por hacer | Sin asignar | WBSO-19 |
| [WBSO-151](https://martinporto.atlassian.net/browse/WBSO-151) | [4.3] Documentacion | Tarea | Por hacer | Sin asignar | WBSO-4 |
| [WBSO-221](https://martinporto.atlassian.net/browse/WBSO-221) | [4.3.1] Confeccionar la narrativa de la iniciativa | Subtask | Por hacer | martin porto | WBSO-151 |
| [WBSO-222](https://martinporto.atlassian.net/browse/WBSO-222) | [4.3.2] Confeccionar el diagrama de causa y efecto del problema | Subtask | Por hacer | martin porto | WBSO-151 |
| [WBSO-223](https://martinporto.atlassian.net/browse/WBSO-223) | [4.3.3] Confeccionar el Storytelling de la iniciativa | Subtask | Por hacer | martin porto | WBSO-151 |
| [WBSO-224](https://martinporto.atlassian.net/browse/WBSO-224) | [4.3.4] Confeccionar el Scope Canvas de la iniciativa | Subtask | Por hacer | martin porto | WBSO-151 |
| [WBSO-225](https://martinporto.atlassian.net/browse/WBSO-225) | [4.3.5] Confeccionar la documentación de User Research | Subtask | Por hacer | martin porto | WBSO-151 |
| [WBSO-226](https://martinporto.atlassian.net/browse/WBSO-226) | [4.3.6] Confeccionar el Benchmarking | Subtask | Por hacer | martin porto | WBSO-151 |
| [WBSO-227](https://martinporto.atlassian.net/browse/WBSO-227) | [4.3.7] Confeccionar el diseño UX y los wireframes | Subtask | Por hacer | martin porto | WBSO-151 |
| [WBSO-228](https://martinporto.atlassian.net/browse/WBSO-228) | [4.3.8] Confeccionar los workflows de la aplicación | Subtask | Por hacer | martin porto | WBSO-151 |
| [WBSO-229](https://martinporto.atlassian.net/browse/WBSO-229) | [4.3.9] Confeccionar la WBS | Subtask | Por hacer | martin porto | WBSO-151 |
| [WBSO-230](https://martinporto.atlassian.net/browse/WBSO-230) | [4.3.10] Confeccionar el User Story Map | Subtask | Por hacer | martin porto | WBSO-151 |
| [WBSO-231](https://martinporto.atlassian.net/browse/WBSO-231) | [4.3.11] Confeccionar el Product Backlog | Subtask | Por hacer | martin porto | WBSO-151 |
| [WBSO-232](https://martinporto.atlassian.net/browse/WBSO-232) | [4.3.12] Confeccionar el detalle de las historias de usuario | Subtask | Por hacer | martin porto | WBSO-151 |
| [WBSO-233](https://martinporto.atlassian.net/browse/WBSO-233) | [4.3.13] Confeccionar el detalle de los sprints y el Release Planning | Subtask | Por hacer | martin porto | WBSO-151 |
| [WBSO-234](https://martinporto.atlassian.net/browse/WBSO-234) | [4.3.14] Confeccionar el reporte de estimaciones | Subtask | Por hacer | martin porto | WBSO-151 |
| [WBSO-235](https://martinporto.atlassian.net/browse/WBSO-235) | [4.3.15] Confeccionar la matriz de riesgos | Subtask | Por hacer | martin porto | WBSO-151 |
| [WBSO-236](https://martinporto.atlassian.net/browse/WBSO-236) | [4.3.16] Confeccionar el diagrama de arquitectura | Subtask | Por hacer | martin porto | WBSO-151 |
| [WBSO-243](https://martinporto.atlassian.net/browse/WBSO-243) | [4.3.17] Código fuente | Subtask | Por hacer | Sin asignar | WBSO-151 |
| [WBSO-241](https://martinporto.atlassian.net/browse/WBSO-241) | [4.4] Retrospectiva del equipo | Tarea | Por hacer | Sin asignar | WBSO-4 |
| [WBSO-242](https://martinporto.atlassian.net/browse/WBSO-242) | [4.5] Manuales | Tarea | Por hacer | Sin asignar | WBSO-4 |
| [WBSO-244](https://martinporto.atlassian.net/browse/WBSO-244) | [4.5.1] Manual del usuario | Subtask | Por hacer | Sin asignar | WBSO-242 |
| [WBSO-245](https://martinporto.atlassian.net/browse/WBSO-245) | [4.5.2] Manual del administrador | Subtask | Por hacer | Sin asignar | WBSO-242 |

## Incorporaciones al Sprint 4

Se registraron WBSO-242 (4.5 Manuales), WBSO-243 (4.3.17 Código fuente), WBSO-244 (4.5.1 Manual del usuario) y WBSO-245 (4.5.2 Manual del administrador). Se verificó Sprint 4 (ID 42) para los agrupadores WBSO-151 y WBSO-242 y la pertenencia de las tres subtareas a esos padres dentro del sprint. En Jira las subtareas se planifican con su padre, por lo que no aparecen como filas independientes en la consulta JQL de sprint. Todos los registros nuevos están en Por hacer y sin responsable.

## Pendientes de conciliación

Ver la [auditoría de sincronización](docs/Entrega/auditoria-sincronizacion.md) para responsables faltantes, cierres por validar, documentos y funcionalidades sin trazabilidad explícita.
