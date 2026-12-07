# Equivalencias de numeración del WBS

**Fecha de consolidación:** 7 de diciembre de 2026. **Consulta base de equivalencias:** 6 de diciembre de 2026.

**Estado actual:** los 123 ítems de trabajo vigentes del WBS tienen correspondencia explícita en Jira. Se registraron WBSO-243 (4.3.17), WBSO-244 (4.5.1) y WBSO-245 (4.5.2), junto con WBSO-242 (4.5 Manuales), en Sprint 4 (ID 42). Los tickets completados WBSO-21, WBSO-22 y WBSO-23 quedan como registros históricos consolidados en WBSO-229, WBSO-230 y WBSO-231, respectivamente.
**Alcance:** renumeración y consolidación de duplicados del [WBS original](../wbs-original.md), sin alterar los nombres de los entregables vigentes.
**Verificación:** consulta directa de los 220 issues de WBSO, con comprobación de número destino, nombre funcional y padre. Los prefijos Backend y Frontend se omiten solo para identificar el nombre funcional.

El original tiene 107 tareas. Se verificaron 95 correspondencias funcionales (173 tickets, por el desglose Backend/Frontend): 86 tareas cambian de número y 9 lo conservan. Las 12 restantes conservan su referencia anterior y siguen pendientes. No se adoptan automáticamente los agregados de Jira ni se certifican descripciones, criterios de aceptación o estados.

## Tareas verificadas

| Número anterior | Número actual | Nombre conservado | Tickets Jira | Padre Jira |
|---|---|---|---|---|
| 1.1.1 | 1.1.1 | Redacción de la especificación del MVP. | [WBSO-20](https://martinporto.atlassian.net/browse/WBSO-20) | [WBSO-5](https://martinporto.atlassian.net/browse/WBSO-5) |
| 1.1.5 | 1.1.5 | Creación, configuración y carga de épicas, historias y tareas en el tablero de Jira. | [WBSO-24](https://martinporto.atlassian.net/browse/WBSO-24) | [WBSO-5](https://martinporto.atlassian.net/browse/WBSO-5) |
| 1.2.1 | 1.2.1 | Asunción de la responsabilidad y liderazgo del proyecto. | [WBSO-27](https://martinporto.atlassian.net/browse/WBSO-27) | [WBSO-6](https://martinporto.atlassian.net/browse/WBSO-6) |
| 1.2.2 | 1.2.2 | Investigación, selección y configuración del hosting público gratuito y despliegue del frontend. | [WBSO-28](https://martinporto.atlassian.net/browse/WBSO-28) | [WBSO-6](https://martinporto.atlassian.net/browse/WBSO-6) |
| 1.2.3 | 1.2.3 | Investigación, selección y configuración del hosting público gratuito y despliegue del backend. | [WBSO-29](https://martinporto.atlassian.net/browse/WBSO-29) | [WBSO-6](https://martinporto.atlassian.net/browse/WBSO-6) |
| 1.2.4 | 1.2.4 | Integración de los despliegues con el código fuente. | [WBSO-30](https://martinporto.atlassian.net/browse/WBSO-30) | [WBSO-6](https://martinporto.atlassian.net/browse/WBSO-6) |
| 1.3.1 | 2.1.1 | Módulo de registro. | [WBSO-33](https://martinporto.atlassian.net/browse/WBSO-33), [WBSO-131](https://martinporto.atlassian.net/browse/WBSO-131) | [WBSO-7](https://martinporto.atlassian.net/browse/WBSO-7) |
| 1.3.2 | 2.1.2 | Módulo de inicio y cierre de sesión. | [WBSO-34](https://martinporto.atlassian.net/browse/WBSO-34), [WBSO-132](https://martinporto.atlassian.net/browse/WBSO-132) | [WBSO-7](https://martinporto.atlassian.net/browse/WBSO-7) |
| 1.3.3 | 2.1.3 | Recuperación de contraseña. | [WBSO-35](https://martinporto.atlassian.net/browse/WBSO-35), [WBSO-133](https://martinporto.atlassian.net/browse/WBSO-133) | [WBSO-7](https://martinporto.atlassian.net/browse/WBSO-7) |
| 1.3.4 | 2.1.4 | Perfil de usuario. | [WBSO-36](https://martinporto.atlassian.net/browse/WBSO-36), [WBSO-134](https://martinporto.atlassian.net/browse/WBSO-134) | [WBSO-7](https://martinporto.atlassian.net/browse/WBSO-7) |
| 1.3.5 | 2.1.5 | Registro de conocimientos que puede enseñar. | [WBSO-38](https://martinporto.atlassian.net/browse/WBSO-38), [WBSO-135](https://martinporto.atlassian.net/browse/WBSO-135) | [WBSO-7](https://martinporto.atlassian.net/browse/WBSO-7) |
| 1.3.6 | 2.1.6 | Registro de conocimientos que desea aprender. | [WBSO-39](https://martinporto.atlassian.net/browse/WBSO-39), [WBSO-136](https://martinporto.atlassian.net/browse/WBSO-136) | [WBSO-7](https://martinporto.atlassian.net/browse/WBSO-7) |
| 1.3.7 | 2.1.7 | Configuración de nivel. | [WBSO-42](https://martinporto.atlassian.net/browse/WBSO-42), [WBSO-137](https://martinporto.atlassian.net/browse/WBSO-137) | [WBSO-7](https://martinporto.atlassian.net/browse/WBSO-7) |
| 1.3.8 | 2.1.8 | Configuración de modalidad. | [WBSO-41](https://martinporto.atlassian.net/browse/WBSO-41), [WBSO-138](https://martinporto.atlassian.net/browse/WBSO-138) | [WBSO-7](https://martinporto.atlassian.net/browse/WBSO-7) |
| 1.3.9 | 2.1.9 | Configuración de disponibilidad horaria. | [WBSO-37](https://martinporto.atlassian.net/browse/WBSO-37), [WBSO-139](https://martinporto.atlassian.net/browse/WBSO-139) | [WBSO-7](https://martinporto.atlassian.net/browse/WBSO-7) |
| 1.3.10 | 2.1.10 | Visualización del saldo de créditos. | [WBSO-40](https://martinporto.atlassian.net/browse/WBSO-40), [WBSO-140](https://martinporto.atlassian.net/browse/WBSO-140) | [WBSO-7](https://martinporto.atlassian.net/browse/WBSO-7) |
| 1.4.1 | 2.2.1 | Formulario de publicación. | [WBSO-43](https://martinporto.atlassian.net/browse/WBSO-43), [WBSO-141](https://martinporto.atlassian.net/browse/WBSO-141) | [WBSO-8](https://martinporto.atlassian.net/browse/WBSO-8) |
| 1.4.2 | 2.2.2 | Catálogo de categorías. | [WBSO-44](https://martinporto.atlassian.net/browse/WBSO-44), [WBSO-142](https://martinporto.atlassian.net/browse/WBSO-142) | [WBSO-8](https://martinporto.atlassian.net/browse/WBSO-8) |
| 1.4.3 | 2.2.3 | Descripción del aprendizaje ofrecido. | [WBSO-45](https://martinporto.atlassian.net/browse/WBSO-45), [WBSO-143](https://martinporto.atlassian.net/browse/WBSO-143) | [WBSO-8](https://martinporto.atlassian.net/browse/WBSO-8) |
| 1.4.4 | 2.2.4 | Selección del nivel. | [WBSO-46](https://martinporto.atlassian.net/browse/WBSO-46), [WBSO-144](https://martinporto.atlassian.net/browse/WBSO-144) | [WBSO-8](https://martinporto.atlassian.net/browse/WBSO-8) |
| 1.4.5 | 2.2.5 | Selección de modalidad. | [WBSO-47](https://martinporto.atlassian.net/browse/WBSO-47), [WBSO-145](https://martinporto.atlassian.net/browse/WBSO-145) | [WBSO-8](https://martinporto.atlassian.net/browse/WBSO-8) |
| 1.4.6 | 2.2.6 | Duración estimada. | [WBSO-49](https://martinporto.atlassian.net/browse/WBSO-49), [WBSO-146](https://martinporto.atlassian.net/browse/WBSO-146) | [WBSO-8](https://martinporto.atlassian.net/browse/WBSO-8) |
| 1.4.7 | 2.2.7 | Valor en créditos. | [WBSO-50](https://martinporto.atlassian.net/browse/WBSO-50), [WBSO-147](https://martinporto.atlassian.net/browse/WBSO-147) | [WBSO-8](https://martinporto.atlassian.net/browse/WBSO-8) |
| 1.4.8 | 2.2.8 | Gestión de publicaciones. | [WBSO-52](https://martinporto.atlassian.net/browse/WBSO-52), [WBSO-148](https://martinporto.atlassian.net/browse/WBSO-148) | [WBSO-8](https://martinporto.atlassian.net/browse/WBSO-8) |
| 1.4.9 | 2.2.9 | Validación de contenido. | [WBSO-48](https://martinporto.atlassian.net/browse/WBSO-48), [WBSO-149](https://martinporto.atlassian.net/browse/WBSO-149) | [WBSO-8](https://martinporto.atlassian.net/browse/WBSO-8) |
| 1.5.1 | 2.3.1 | Buscador de aprendizajes. | [WBSO-51](https://martinporto.atlassian.net/browse/WBSO-51), [WBSO-157](https://martinporto.atlassian.net/browse/WBSO-157) | [WBSO-9](https://martinporto.atlassian.net/browse/WBSO-9) |
| 1.5.2 | 2.3.2 | Filtros de búsqueda. | [WBSO-53](https://martinporto.atlassian.net/browse/WBSO-53), [WBSO-158](https://martinporto.atlassian.net/browse/WBSO-158) | [WBSO-9](https://martinporto.atlassian.net/browse/WBSO-9) |
| 1.5.3 | 2.3.3 | Resultados de búsqueda. | [WBSO-54](https://martinporto.atlassian.net/browse/WBSO-54), [WBSO-159](https://martinporto.atlassian.net/browse/WBSO-159) | [WBSO-9](https://martinporto.atlassian.net/browse/WBSO-9) |
| 1.5.4 | 2.3.4 | Vista de perfiles compatibles. | [WBSO-55](https://martinporto.atlassian.net/browse/WBSO-55), [WBSO-160](https://martinporto.atlassian.net/browse/WBSO-160) | [WBSO-9](https://martinporto.atlassian.net/browse/WBSO-9) |
| 1.5.5 | 2.3.5 | Motor de compatibilidad basado en reglas. | [WBSO-56](https://martinporto.atlassian.net/browse/WBSO-56), [WBSO-161](https://martinporto.atlassian.net/browse/WBSO-161) | [WBSO-9](https://martinporto.atlassian.net/browse/WBSO-9) |
| 1.5.6 | 2.3.6 | Detección de coincidencias horarias. | [WBSO-57](https://martinporto.atlassian.net/browse/WBSO-57), [WBSO-162](https://martinporto.atlassian.net/browse/WBSO-162) | [WBSO-9](https://martinporto.atlassian.net/browse/WBSO-9) |
| 1.5.7 | 2.3.7 | Detección de intercambios recíprocos. | [WBSO-58](https://martinporto.atlassian.net/browse/WBSO-58), [WBSO-163](https://martinporto.atlassian.net/browse/WBSO-163) | [WBSO-9](https://martinporto.atlassian.net/browse/WBSO-9) |
| 1.6.1 | 2.4.1 | Formulario de solicitud. | [WBSO-59](https://martinporto.atlassian.net/browse/WBSO-59), [WBSO-164](https://martinporto.atlassian.net/browse/WBSO-164) | [WBSO-10](https://martinporto.atlassian.net/browse/WBSO-10) |
| 1.6.2 | 2.4.2 | Gestión de solicitudes recibidas. | [WBSO-60](https://martinporto.atlassian.net/browse/WBSO-60), [WBSO-165](https://martinporto.atlassian.net/browse/WBSO-165) | [WBSO-10](https://martinporto.atlassian.net/browse/WBSO-10) |
| 1.6.3 | 2.4.3 | Gestión de solicitudes enviadas. | [WBSO-61](https://martinporto.atlassian.net/browse/WBSO-61), [WBSO-166](https://martinporto.atlassian.net/browse/WBSO-166) | [WBSO-10](https://martinporto.atlassian.net/browse/WBSO-10) |
| 1.6.4 | 2.4.4 | Estados de las solicitudes. | [WBSO-62](https://martinporto.atlassian.net/browse/WBSO-62), [WBSO-167](https://martinporto.atlassian.net/browse/WBSO-167) | [WBSO-10](https://martinporto.atlassian.net/browse/WBSO-10) |
| 1.6.5 | 2.4.5 | Agenda de sesiones. | [WBSO-63](https://martinporto.atlassian.net/browse/WBSO-63), [WBSO-168](https://martinporto.atlassian.net/browse/WBSO-168) | [WBSO-10](https://martinporto.atlassian.net/browse/WBSO-10) |
| 1.6.6 | 2.4.6 | Gestión de fechas y horarios. | [WBSO-64](https://martinporto.atlassian.net/browse/WBSO-64), [WBSO-169](https://martinporto.atlassian.net/browse/WBSO-169) | [WBSO-10](https://martinporto.atlassian.net/browse/WBSO-10) |
| 1.6.7 | 2.4.7 | Registro de modalidad. | [WBSO-65](https://martinporto.atlassian.net/browse/WBSO-65), [WBSO-170](https://martinporto.atlassian.net/browse/WBSO-170) | [WBSO-10](https://martinporto.atlassian.net/browse/WBSO-10) |
| 1.6.8 | 2.4.8 | Confirmación de sesión completada. | [WBSO-66](https://martinporto.atlassian.net/browse/WBSO-66), [WBSO-171](https://martinporto.atlassian.net/browse/WBSO-171) | [WBSO-10](https://martinporto.atlassian.net/browse/WBSO-10) |
| 1.6.9 | 2.4.9 | Control de superposición de horarios. | [WBSO-67](https://martinporto.atlassian.net/browse/WBSO-67), [WBSO-172](https://martinporto.atlassian.net/browse/WBSO-172) | [WBSO-10](https://martinporto.atlassian.net/browse/WBSO-10) |
| 1.7.1 | 2.5.1 | Saldo de créditos. | [WBSO-68](https://martinporto.atlassian.net/browse/WBSO-68), [WBSO-173](https://martinporto.atlassian.net/browse/WBSO-173) | [WBSO-11](https://martinporto.atlassian.net/browse/WBSO-11) |
| 1.7.2 | 2.5.2 | Asignación inicial de créditos. | [WBSO-69](https://martinporto.atlassian.net/browse/WBSO-69), [WBSO-174](https://martinporto.atlassian.net/browse/WBSO-174) | [WBSO-11](https://martinporto.atlassian.net/browse/WBSO-11) |
| 1.7.3 | 2.5.3 | Reserva de créditos. | [WBSO-70](https://martinporto.atlassian.net/browse/WBSO-70), [WBSO-175](https://martinporto.atlassian.net/browse/WBSO-175) | [WBSO-11](https://martinporto.atlassian.net/browse/WBSO-11) |
| 1.7.4 | 2.5.4 | Transferencia de créditos. | [WBSO-71](https://martinporto.atlassian.net/browse/WBSO-71), [WBSO-176](https://martinporto.atlassian.net/browse/WBSO-176) | [WBSO-11](https://martinporto.atlassian.net/browse/WBSO-11) |
| 1.7.5 | 2.5.5 | Cancelación de movimientos. | [WBSO-72](https://martinporto.atlassian.net/browse/WBSO-72), [WBSO-177](https://martinporto.atlassian.net/browse/WBSO-177) | [WBSO-11](https://martinporto.atlassian.net/browse/WBSO-11) |
| 1.7.6 | 2.5.6 | Historial de créditos. | [WBSO-73](https://martinporto.atlassian.net/browse/WBSO-73), [WBSO-178](https://martinporto.atlassian.net/browse/WBSO-178) | [WBSO-11](https://martinporto.atlassian.net/browse/WBSO-11) |
| 1.7.7 | 2.5.7 | Registro de intercambios recíprocos. | [WBSO-74](https://martinporto.atlassian.net/browse/WBSO-74), [WBSO-179](https://martinporto.atlassian.net/browse/WBSO-179) | [WBSO-11](https://martinporto.atlassian.net/browse/WBSO-11) |
| 1.7.8 | 2.5.8 | Restricción de conversión a dinero. | [WBSO-75](https://martinporto.atlassian.net/browse/WBSO-75), [WBSO-180](https://martinporto.atlassian.net/browse/WBSO-180) | [WBSO-11](https://martinporto.atlassian.net/browse/WBSO-11) |
| 1.8.1 | 2.6.1 | Historial de solicitudes. | [WBSO-76](https://martinporto.atlassian.net/browse/WBSO-76), [WBSO-181](https://martinporto.atlassian.net/browse/WBSO-181) | [WBSO-12](https://martinporto.atlassian.net/browse/WBSO-12) |
| 1.8.2 | 2.6.2 | Historial de sesiones. | [WBSO-77](https://martinporto.atlassian.net/browse/WBSO-77), [WBSO-182](https://martinporto.atlassian.net/browse/WBSO-182) | [WBSO-12](https://martinporto.atlassian.net/browse/WBSO-12) |
| 1.8.3 | 2.6.3 | Historial de conocimientos enseñados. | [WBSO-78](https://martinporto.atlassian.net/browse/WBSO-78), [WBSO-183](https://martinporto.atlassian.net/browse/WBSO-183) | [WBSO-12](https://martinporto.atlassian.net/browse/WBSO-12) |
| 1.8.4 | 2.6.4 | Historial de conocimientos aprendidos. | [WBSO-79](https://martinporto.atlassian.net/browse/WBSO-79), [WBSO-184](https://martinporto.atlassian.net/browse/WBSO-184) | [WBSO-12](https://martinporto.atlassian.net/browse/WBSO-12) |
| 1.8.5 | 2.6.5 | Historial de movimientos de créditos. | [WBSO-80](https://martinporto.atlassian.net/browse/WBSO-80), [WBSO-185](https://martinporto.atlassian.net/browse/WBSO-185) | [WBSO-12](https://martinporto.atlassian.net/browse/WBSO-12) |
| 1.8.6 | 2.6.6 | Historial de calificaciones. | [WBSO-81](https://martinporto.atlassian.net/browse/WBSO-81), [WBSO-186](https://martinporto.atlassian.net/browse/WBSO-186) | [WBSO-12](https://martinporto.atlassian.net/browse/WBSO-12) |
| 1.9.1 | 2.7.1 | Formulario de calificación. | [WBSO-82](https://martinporto.atlassian.net/browse/WBSO-82), [WBSO-187](https://martinporto.atlassian.net/browse/WBSO-187) | [WBSO-13](https://martinporto.atlassian.net/browse/WBSO-13) |
| 1.9.2 | 2.7.2 | Puntuación de 1 a 5. | [WBSO-83](https://martinporto.atlassian.net/browse/WBSO-83), [WBSO-188](https://martinporto.atlassian.net/browse/WBSO-188) | [WBSO-13](https://martinporto.atlassian.net/browse/WBSO-13) |
| 1.9.3 | 2.7.3 | Comentarios sobre las sesiones. | [WBSO-84](https://martinporto.atlassian.net/browse/WBSO-84), [WBSO-189](https://martinporto.atlassian.net/browse/WBSO-189) | [WBSO-13](https://martinporto.atlassian.net/browse/WBSO-13) |
| 1.9.4 | 2.7.4 | Calificación promedio. | [WBSO-85](https://martinporto.atlassian.net/browse/WBSO-85), [WBSO-190](https://martinporto.atlassian.net/browse/WBSO-190) | [WBSO-13](https://martinporto.atlassian.net/browse/WBSO-13) |
| 1.9.5 | 2.7.5 | Reputación visible en el perfil. | [WBSO-86](https://martinporto.atlassian.net/browse/WBSO-86), [WBSO-191](https://martinporto.atlassian.net/browse/WBSO-191) | [WBSO-13](https://martinporto.atlassian.net/browse/WBSO-13) |
| 1.9.6 | 2.7.6 | Control de calificaciones duplicadas. | [WBSO-87](https://martinporto.atlassian.net/browse/WBSO-87), [WBSO-192](https://martinporto.atlassian.net/browse/WBSO-192) | [WBSO-13](https://martinporto.atlassian.net/browse/WBSO-13) |
| 1.9.7 | 2.7.7 | Validación de sesión completada. | [WBSO-88](https://martinporto.atlassian.net/browse/WBSO-88), [WBSO-193](https://martinporto.atlassian.net/browse/WBSO-193) | [WBSO-13](https://martinporto.atlassian.net/browse/WBSO-13) |
| 1.10.1 | 2.8.1 | Notificación de nueva solicitud. | [WBSO-89](https://martinporto.atlassian.net/browse/WBSO-89), [WBSO-194](https://martinporto.atlassian.net/browse/WBSO-194) | [WBSO-14](https://martinporto.atlassian.net/browse/WBSO-14) |
| 1.10.2 | 2.8.2 | Notificación de aceptación o rechazo. | [WBSO-90](https://martinporto.atlassian.net/browse/WBSO-90), [WBSO-195](https://martinporto.atlassian.net/browse/WBSO-195) | [WBSO-14](https://martinporto.atlassian.net/browse/WBSO-14) |
| 1.10.3 | 2.8.3 | Notificación de cancelación. | [WBSO-91](https://martinporto.atlassian.net/browse/WBSO-91), [WBSO-196](https://martinporto.atlassian.net/browse/WBSO-196) | [WBSO-14](https://martinporto.atlassian.net/browse/WBSO-14) |
| 1.10.4 | 2.8.4 | Notificación de modificación de horario. | [WBSO-92](https://martinporto.atlassian.net/browse/WBSO-92), [WBSO-197](https://martinporto.atlassian.net/browse/WBSO-197) | [WBSO-14](https://martinporto.atlassian.net/browse/WBSO-14) |
| 1.10.5 | 2.8.5 | Recordatorio de sesión. | [WBSO-93](https://martinporto.atlassian.net/browse/WBSO-93), [WBSO-198](https://martinporto.atlassian.net/browse/WBSO-198) | [WBSO-14](https://martinporto.atlassian.net/browse/WBSO-14) |
| 1.10.6 | 2.8.6 | Notificación de transferencia de créditos. | [WBSO-94](https://martinporto.atlassian.net/browse/WBSO-94), [WBSO-199](https://martinporto.atlassian.net/browse/WBSO-199) | [WBSO-14](https://martinporto.atlassian.net/browse/WBSO-14) |
| 1.10.7 | 2.8.7 | Notificación de nueva calificación. | [WBSO-95](https://martinporto.atlassian.net/browse/WBSO-95), [WBSO-200](https://martinporto.atlassian.net/browse/WBSO-200) | [WBSO-14](https://martinporto.atlassian.net/browse/WBSO-14) |
| 1.11.1 | 3.1.1 | Categorías de aprendizaje permitidas. | [WBSO-96](https://martinporto.atlassian.net/browse/WBSO-96), [WBSO-201](https://martinporto.atlassian.net/browse/WBSO-201) | [WBSO-17](https://martinporto.atlassian.net/browse/WBSO-17) |
| 1.11.2 | 3.1.2 | Lista de palabras y expresiones prohibidas. | [WBSO-97](https://martinporto.atlassian.net/browse/WBSO-97), [WBSO-202](https://martinporto.atlassian.net/browse/WBSO-202) | [WBSO-17](https://martinporto.atlassian.net/browse/WBSO-17) |
| 1.11.3 | 3.1.3 | Filtro de publicaciones. | [WBSO-98](https://martinporto.atlassian.net/browse/WBSO-98), [WBSO-203](https://martinporto.atlassian.net/browse/WBSO-203) | [WBSO-17](https://martinporto.atlassian.net/browse/WBSO-17) |
| 1.11.4 | 3.1.4 | Sistema de denuncias. | [WBSO-99](https://martinporto.atlassian.net/browse/WBSO-99), [WBSO-204](https://martinporto.atlassian.net/browse/WBSO-204) | [WBSO-17](https://martinporto.atlassian.net/browse/WBSO-17) |
| 1.11.5 | 3.1.5 | Registro de denuncias. | [WBSO-100](https://martinporto.atlassian.net/browse/WBSO-100), [WBSO-205](https://martinporto.atlassian.net/browse/WBSO-205) | [WBSO-17](https://martinporto.atlassian.net/browse/WBSO-17) |
| 1.11.6 | 3.1.6 | Protección de datos personales. | [WBSO-101](https://martinporto.atlassian.net/browse/WBSO-101), [WBSO-206](https://martinporto.atlassian.net/browse/WBSO-206) | [WBSO-17](https://martinporto.atlassian.net/browse/WBSO-17) |
| 1.11.7 | 3.1.7 | Control de acceso y permisos. | [WBSO-102](https://martinporto.atlassian.net/browse/WBSO-102), [WBSO-207](https://martinporto.atlassian.net/browse/WBSO-207) | [WBSO-17](https://martinporto.atlassian.net/browse/WBSO-17) |
| 1.11.8 | 3.1.8 | Términos y condiciones. | [WBSO-103](https://martinporto.atlassian.net/browse/WBSO-103), [WBSO-208](https://martinporto.atlassian.net/browse/WBSO-208) | [WBSO-17](https://martinporto.atlassian.net/browse/WBSO-17) |
| 1.12.1 | 3.2.1 | Gestión de usuarios. | [WBSO-104](https://martinporto.atlassian.net/browse/WBSO-104), [WBSO-209](https://martinporto.atlassian.net/browse/WBSO-209) | [WBSO-15](https://martinporto.atlassian.net/browse/WBSO-15) |
| 1.12.2 | 3.2.2 | Gestión de publicaciones. | [WBSO-106](https://martinporto.atlassian.net/browse/WBSO-106), [WBSO-210](https://martinporto.atlassian.net/browse/WBSO-210) | [WBSO-15](https://martinporto.atlassian.net/browse/WBSO-15) |
| 1.12.3 | 3.2.3 | Gestión de denuncias. | [WBSO-105](https://martinporto.atlassian.net/browse/WBSO-105), [WBSO-211](https://martinporto.atlassian.net/browse/WBSO-211) | [WBSO-15](https://martinporto.atlassian.net/browse/WBSO-15) |
| 1.12.4 | 3.2.4 | Gestión de cuentas suspendidas. | [WBSO-107](https://martinporto.atlassian.net/browse/WBSO-107), [WBSO-212](https://martinporto.atlassian.net/browse/WBSO-212) | [WBSO-15](https://martinporto.atlassian.net/browse/WBSO-15) |
| 1.12.5 | 3.2.5 | Gestión de categorías. | [WBSO-108](https://martinporto.atlassian.net/browse/WBSO-108), [WBSO-213](https://martinporto.atlassian.net/browse/WBSO-213) | [WBSO-15](https://martinporto.atlassian.net/browse/WBSO-15) |
| 1.12.6 | 3.2.6 | Gestión de palabras prohibidas. | [WBSO-109](https://martinporto.atlassian.net/browse/WBSO-109), [WBSO-214](https://martinporto.atlassian.net/browse/WBSO-214) | [WBSO-15](https://martinporto.atlassian.net/browse/WBSO-15) |
| 1.12.7 | 3.2.7 | Registro de decisiones administrativas. | [WBSO-110](https://martinporto.atlassian.net/browse/WBSO-110), [WBSO-215](https://martinporto.atlassian.net/browse/WBSO-215) | [WBSO-15](https://martinporto.atlassian.net/browse/WBSO-15) |
| 1.14.1 | 4.1.1 | Pruebas funcionales. | [WBSO-117](https://martinporto.atlassian.net/browse/WBSO-117) | [WBSO-18](https://martinporto.atlassian.net/browse/WBSO-18) |
| 1.14.2 | 4.1.2 | Pruebas de integración. | [WBSO-118](https://martinporto.atlassian.net/browse/WBSO-118) | [WBSO-18](https://martinporto.atlassian.net/browse/WBSO-18) |
| 1.14.3 | 4.1.3 | Pruebas de seguridad. | [WBSO-119](https://martinporto.atlassian.net/browse/WBSO-119) | [WBSO-18](https://martinporto.atlassian.net/browse/WBSO-18) |
| 1.14.4 | 4.1.4 | Pruebas de compatibilidad. | [WBSO-120](https://martinporto.atlassian.net/browse/WBSO-120) | [WBSO-18](https://martinporto.atlassian.net/browse/WBSO-18) |
| 1.14.5 | 4.1.5 | Pruebas de usabilidad. | [WBSO-121](https://martinporto.atlassian.net/browse/WBSO-121) | [WBSO-18](https://martinporto.atlassian.net/browse/WBSO-18) |
| 1.14.6 | 4.1.6 | Pruebas de aceptación. | [WBSO-122](https://martinporto.atlassian.net/browse/WBSO-122) | [WBSO-18](https://martinporto.atlassian.net/browse/WBSO-18) |
| 1.14.7 | 4.1.7 | Registro de errores corregidos. | [WBSO-123](https://martinporto.atlassian.net/browse/WBSO-123) | [WBSO-18](https://martinporto.atlassian.net/browse/WBSO-18) |
| 1.15.7 | 4.2.7 | Presentación y demostración del MVP. | [WBSO-130](https://martinporto.atlassian.net/browse/WBSO-130) | [WBSO-19](https://martinporto.atlassian.net/browse/WBSO-19) |

## Ítems retirados por duplicación

| Número retirado | Tarea histórica completada | Issue histórico | Entregable vigente conservado | Issue vigente |
|---|---|---|---|---|
| 1.1.2 | Elaboración de la WBS | [WBSO-21](https://martinporto.atlassian.net/browse/WBSO-21) | 4.3.9 Confeccionar la WBS | [WBSO-229](https://martinporto.atlassian.net/browse/WBSO-229) |
| 1.1.3 | Elaboración del User Story Map | [WBSO-22](https://martinporto.atlassian.net/browse/WBSO-22) | 4.3.10 Confeccionar el User Story Map | [WBSO-230](https://martinporto.atlassian.net/browse/WBSO-230) |
| 1.1.4 | Elaboración del backlog | [WBSO-23](https://martinporto.atlassian.net/browse/WBSO-23) | 4.3.11 Confeccionar el Product Backlog | [WBSO-231](https://martinporto.atlassian.net/browse/WBSO-231) |

## Tareas reubicadas y registradas en Jira

| Identificador anterior | Número vigente en WBS | Nombre | Situación |
|---|---|---|---|
| 1.15.3 | 4.3.17 | Código fuente | [WBSO-243](https://martinporto.atlassian.net/browse/WBSO-243), bajo WBSO-151; Sprint 4 |
| 1.15.4 | 4.5.1 | Manual del usuario | [WBSO-244](https://martinporto.atlassian.net/browse/WBSO-244), bajo WBSO-242; Sprint 4 |
| 1.15.5 | 4.5.2 | Manual del administrador | [WBSO-245](https://martinporto.atlassian.net/browse/WBSO-245), bajo WBSO-242; Sprint 4 |

## Criterio para continuar

### Ubicación de código fuente y manuales — 2026-12-06

El usuario indicó colocar Código fuente dentro de 4.3 Documentacion y reunir los dos manuales en una nueva sección Manuales. Se asignaron los próximos números disponibles: 4.3.17 Código fuente y 4.5 Manuales, con 4.5.1 Manual del usuario y 4.5.2 Manual del administrador. Se retiró el bloque de numeración anterior del WBS, conservando las equivalencias en esta tabla. El total continúa en 126 ítems de trabajo. Jira no se modificó en esta reubicación.

### Retiro de Documentación técnica — 2026-12-06

El usuario indicó borrar también 1.15.6 «Documentación técnica» del WBS. Se retiró esa entrada independiente y se conservó su registro aquí. Quedan pendientes 1.15.3 Código fuente, 1.15.4 Manual del usuario y 1.15.5 Manual del administrador. Los entregables de 4.3 Documentacion se conservan; no se modificó Jira.

### Tareas retiradas por indicación expresa del usuario — 2026-12-06

| Identificador anterior | Tarea retirada del WBS |
|---|---|
| 1.13.1 | Interfaz web |
| 1.13.2 | Servidor de la aplicación |
| 1.13.3 | Base de datos |
| 1.13.4 | Integración entre frontend y backend |
| 1.13.5 | Sistema de autenticación integrado |
| 1.13.6 | Aplicación adaptable a dispositivos móviles |
| 1.15.2 | Base de datos configurada |

El usuario indicó que estas siete tareas ya no van y deben borrarse del WBS. Se retiraron sus entradas y el agrupador 1.13, que quedó vacío. Este registro conserva su trazabilidad histórica; no se las presenta como equivalencias comprobadas ni como pendientes. No se alteraron otras tareas funcionales ni tickets de Jira. Permanecen pendientes 1.15.3 a 1.15.6.

### Consolidación confirmada de Aplicación desplegada — 2026-12-06

| Identificador anterior | Tarea consolidada | Ubicación vigente | Tickets Jira |
|---|---|---|---|
| 1.15.1 | Aplicación desplegada | 1.2.2 Despliegue del frontend y 1.2.3 Despliegue del backend | [WBSO-28](https://martinporto.atlassian.net/browse/WBSO-28), [WBSO-29](https://martinporto.atlassian.net/browse/WBSO-29) |

El usuario aceptó consolidar la equivalencia clara y conservar las demás tareas hasta comprobar su cobertura. Se retiró únicamente la entrada independiente 1.15.1 del WBS; su alcance permanece en los dos despliegues. La base de datos configurada, la integración, la autenticación integrada y la documentación técnica conservan su condición pendiente porque las correspondencias encontradas son parciales o probables. No se modificó Jira.

El alcance del WBS original sigue siendo la fuente de verdad. La numeración adoptada para este subconjunto resuelve la identificación de tareas coincidentes; no autoriza a quitar las 12 tareas pendientes ni a agregar al WBS funcionalidades existentes solo en Jira. La vista de entrega, el USM y los demás documentos derivados se revisarán por separado.

## Incorporación de ítems adicionales desde Jira — 2026-12-06

Después de la renumeración, el usuario indicó incorporar al WBS original todos los ítems de Jira sin correspondencia explícita previa y revisar después la dirección inversa. Esta incorporación suma 28 ítems de trabajo y el agrupador 4.3 Documentacion. El WBS pasa de 107 a 135 ítems de trabajo; mantiene intactas las 12 tareas pendientes. El alcance consolidado del WBS vuelve a ser la fuente para la conciliación posterior.

| Número incorporado | Nombre en Jira | Ticket | Padre Jira |
|---|---|---|---|
| 1.1.6 | Política de contenidos permitidos | [WBSO-25](https://martinporto.atlassian.net/browse/WBSO-25) | [WBSO-5](https://martinporto.atlassian.net/browse/WBSO-5) |
| 1.1.7 | Casos de uso | [WBSO-26](https://martinporto.atlassian.net/browse/WBSO-26) | [WBSO-5](https://martinporto.atlassian.net/browse/WBSO-5) |
| 4.3 | Documentacion | [WBSO-151](https://martinporto.atlassian.net/browse/WBSO-151) | [WBSO-4](https://martinporto.atlassian.net/browse/WBSO-4) |
| 2.4.10 | Analizar los casos de clase cancelada o con fecha vencida | [WBSO-216](https://martinporto.atlassian.net/browse/WBSO-216) | [WBSO-10](https://martinporto.atlassian.net/browse/WBSO-10) |
| 2.6.7 | Agregar un filtro para clases cobradas o completadas | [WBSO-217](https://martinporto.atlassian.net/browse/WBSO-217) | [WBSO-12](https://martinporto.atlassian.net/browse/WBSO-12) |
| 2.9 | Mostrar las unidades de medida en la plataforma | [WBSO-218](https://martinporto.atlassian.net/browse/WBSO-218) | [WBSO-2](https://martinporto.atlassian.net/browse/WBSO-2) |
| 2.4.11 | Analizar los estados de sesión y la cancelación por ambas partes | [WBSO-219](https://martinporto.atlassian.net/browse/WBSO-219) | [WBSO-10](https://martinporto.atlassian.net/browse/WBSO-10) |
| 2.5.9 | Definir la custodia y devolución de créditos al cancelar una clase | [WBSO-220](https://martinporto.atlassian.net/browse/WBSO-220) | [WBSO-11](https://martinporto.atlassian.net/browse/WBSO-11) |
| 4.3.1 | Confeccionar la narrativa de la iniciativa | [WBSO-221](https://martinporto.atlassian.net/browse/WBSO-221) | [WBSO-151](https://martinporto.atlassian.net/browse/WBSO-151) |
| 4.3.2 | Confeccionar el diagrama de causa y efecto del problema | [WBSO-222](https://martinporto.atlassian.net/browse/WBSO-222) | [WBSO-151](https://martinporto.atlassian.net/browse/WBSO-151) |
| 4.3.3 | Confeccionar el Storytelling de la iniciativa | [WBSO-223](https://martinporto.atlassian.net/browse/WBSO-223) | [WBSO-151](https://martinporto.atlassian.net/browse/WBSO-151) |
| 4.3.4 | Confeccionar el Scope Canvas de la iniciativa | [WBSO-224](https://martinporto.atlassian.net/browse/WBSO-224) | [WBSO-151](https://martinporto.atlassian.net/browse/WBSO-151) |
| 4.3.5 | Confeccionar la documentación de User Research | [WBSO-225](https://martinporto.atlassian.net/browse/WBSO-225) | [WBSO-151](https://martinporto.atlassian.net/browse/WBSO-151) |
| 4.3.6 | Confeccionar el Benchmarking | [WBSO-226](https://martinporto.atlassian.net/browse/WBSO-226) | [WBSO-151](https://martinporto.atlassian.net/browse/WBSO-151) |
| 4.3.7 | Confeccionar el diseño UX y los wireframes | [WBSO-227](https://martinporto.atlassian.net/browse/WBSO-227) | [WBSO-151](https://martinporto.atlassian.net/browse/WBSO-151) |
| 4.3.8 | Confeccionar los workflows de la aplicación | [WBSO-228](https://martinporto.atlassian.net/browse/WBSO-228) | [WBSO-151](https://martinporto.atlassian.net/browse/WBSO-151) |
| 4.3.9 | Confeccionar la WBS | [WBSO-229](https://martinporto.atlassian.net/browse/WBSO-229) | [WBSO-151](https://martinporto.atlassian.net/browse/WBSO-151) |
| 4.3.10 | Confeccionar el User Story Map | [WBSO-230](https://martinporto.atlassian.net/browse/WBSO-230) | [WBSO-151](https://martinporto.atlassian.net/browse/WBSO-151) |
| 4.3.11 | Confeccionar el Product Backlog | [WBSO-231](https://martinporto.atlassian.net/browse/WBSO-231) | [WBSO-151](https://martinporto.atlassian.net/browse/WBSO-151) |
| 4.3.12 | Confeccionar el detalle de las historias de usuario | [WBSO-232](https://martinporto.atlassian.net/browse/WBSO-232) | [WBSO-151](https://martinporto.atlassian.net/browse/WBSO-151) |
| 4.3.13 | Confeccionar el detalle de los sprints y el Release Planning | [WBSO-233](https://martinporto.atlassian.net/browse/WBSO-233) | [WBSO-151](https://martinporto.atlassian.net/browse/WBSO-151) |
| 4.3.14 | Confeccionar el reporte de estimaciones | [WBSO-234](https://martinporto.atlassian.net/browse/WBSO-234) | [WBSO-151](https://martinporto.atlassian.net/browse/WBSO-151) |
| 4.3.15 | Confeccionar la matriz de riesgos | [WBSO-235](https://martinporto.atlassian.net/browse/WBSO-235) | [WBSO-151](https://martinporto.atlassian.net/browse/WBSO-151) |
| 4.3.16 | Confeccionar el diagrama de arquitectura | [WBSO-236](https://martinporto.atlassian.net/browse/WBSO-236) | [WBSO-151](https://martinporto.atlassian.net/browse/WBSO-151) |
| 4.2.8 | Acondicionar el repositorio y preparar los reportes de Git | [WBSO-237](https://martinporto.atlassian.net/browse/WBSO-237) | [WBSO-19](https://martinporto.atlassian.net/browse/WBSO-19) |
| 4.2.9 | Preparar dos computadoras para la demo en vivo | [WBSO-238](https://martinporto.atlassian.net/browse/WBSO-238) | [WBSO-19](https://martinporto.atlassian.net/browse/WBSO-19) |
| 4.2.10 | Preparar el replay de una reserva anticipada y su cancelación | [WBSO-239](https://martinporto.atlassian.net/browse/WBSO-239) | [WBSO-19](https://martinporto.atlassian.net/browse/WBSO-19) |
| 2.10 | Preparar datos creíbles para la demo | [WBSO-240](https://martinporto.atlassian.net/browse/WBSO-240) | [WBSO-2](https://martinporto.atlassian.net/browse/WBSO-2) |
| 4.4 | Retrospectiva del equipo | [WBSO-241](https://martinporto.atlassian.net/browse/WBSO-241) | [WBSO-4](https://martinporto.atlassian.net/browse/WBSO-4) |

4.3 es un agrupador, no un ítem de trabajo adicional a sus hijos. 2.9, 2.10 y 4.4 son ítems de trabajo de segundo nivel, sin hijos en la consulta.

Los textos de las secciones anteriores documentan la fase de renumeración anterior a esta incorporación. No se modificaron tickets en Jira ni se eliminaron posibles duplicados. Los solapamientos de 4.3.9, 4.3.10 y 4.3.11 con 1.1.2, 1.1.3 y 1.1.4 permanecen señalados para revisión.
