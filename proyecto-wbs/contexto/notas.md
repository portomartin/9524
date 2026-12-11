# Notas del proyecto WBS

Este archivo conserva notas crudas y contexto de trabajo del proyecto de entrega WBS.

## 2026-11-09 — Planificación, entrega, demo y reglas de negocio

### Planificación, entrega y demo

- Limpiar branches viejas en Git.
- Preparar una demo en vivo y una retrospectiva de 15 minutos.
- Considerar las fechas de finales de diciembre y febrero.
- Preparar una presentación en PPT con el listado de entregables.
- Ale hará preguntas durante la defensa.
- Listar aprendizajes del equipo.
- Usar los templates de Ale, incluida la dinámica del Barquito/Sailboat.

### Pautas para la demo

- Usar datos creíbles: cursos y nombres reales o plausibles, nunca `asdf`.
- Llevar dos computadoras para mostrar la interacción en vivo entre Docente y Alumno.
- Preparar el replay de una reserva anticipada y su cancelación.
- Mostrar qué sucede si se cancela la clase.
- Mostrar qué sucede si la fecha de la clase ya pasó.
- Mostrar el filtro frontend de clases cobradas y completadas.

### Reglas de negocio, estados y Jira

- Registrar este trabajo en el proyecto Jira WBSO.
- Indicar siempre la unidad correspondiente: créditos, horas u otra.
- Estados mencionados en la reunión: Pendiente, Aceptada, Completada y Cancelada.
- Los créditos quedan congelados/en custodia mientras la sesión está pactada.
- Definir qué recupera el comprador si la clase se cancela.
- Diagramas para la entrega.

## 2026-11-09 — Organización de las épicas en Jira

- El usuario resumió la nueva división de WBSO así: la épica 1 reúne la investigación, las épicas 2 y 3 concentran el desarrollo y la épica 4 agrupa la entrega. La épica 4 incluye el paquete de pruebas.

## 2026-12-11 — Hallazgos de prueba E2E (UX y sincronización)

Durante la prueba completa de punta a punta de la app se relevaron 6 mejoras pendientes (detalladas en [`../docs/mejoras-ux-prueba-e2e.md`](../docs/mejoras-ux-prueba-e2e.md)):

1. Al editar una publicación y cambiar solo la imagen, no detecta cambios y no permite guardar/cerrar.
2. Agregar acción de copiar enlace para compartir una publicación.
3. Unificar el formato de hora a 24 h en toda la app (eliminar inconsistencias con AM/PM).
4. Recuperar actualización en tiempo real (notificaciones, chat y cambios de estado en reservas sin tener que hacer F5).
5. Corregir usuarios sin avatar.
6. Mejorar la visibilidad de reservas/solicitudes enviadas y créditos congelados (en *Agenda → Solicitudes*, las pendientes recibidas vacías tapan arriba las solicitudes enviadas).
