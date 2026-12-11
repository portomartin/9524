# Mejoras de UX y sincronización — Prueba E2E (2026-12-11)

Lista viva de hallazgos detectados durante la prueba completa de punta a punta de la aplicación Lerna (`9524-frontend` / `9524-backend`).

---

## Pendientes por abordar

### 1. Editar publicación: cambio solo de imagen no habilita guardar/cerrar
- **Estado:** Pendiente
- **Ámbito:** Frontend (`9524-frontend`)
- **Síntoma:** Al editar una publicación y cambiar o quitar únicamente la imagen de portada, tocar **Guardar cambios** informa que no hay cambios y no cierra ni vuelve al listado.
- **Causa identificada:** En `src/components/publications/MyTeachingOffersCreate.vue`, la portada se sube/borra de forma inmediata por su endpoint propio, pero `useTeachingOfferEdit.ts` calcula `isDirty` únicamente comparando los campos de texto y horarios.
- **Solución propuesta:** Registrar si la portada fue modificada durante la sesión de edición (`editImageChanged`) para que **Guardar cambios** confirme y cierre limpiamente aunque no haya otros campos modificados.

### 2. Compartir / copiar enlace de una publicación
- **Estado:** Pendiente
- **Ámbito:** Frontend (`9524-frontend`)
- **Síntoma:** No hay una acción rápida para copiar la URL de una publicación (`/publications/:id`) y compartirla con otra persona.
- **Dónde incorporarlo:**
  - `src/components/publications/MyTeachingOffersList.vue` (acción rápida en cada tarjeta de *Mis publicaciones*).
  - `src/views/PublicationDetailView.vue` (botón **Copiar enlace** en el detalle).
- **Comportamiento esperado:** Copiar `${origin}/publications/${id}` al portapapeles (con fallback para entornos HTTP locales) y mostrar confirmación vía snackbar.

### 3. Unificar formato de hora a 24 h en toda la aplicación (sin AM/PM)
- **Estado:** Pendiente
- **Ámbito:** Frontend (`9524-frontend`)
- **Síntoma:** Algunas pantallas muestran horas en formato `AM/PM` (según el idioma del navegador) y otras en formato 24 h (`00:00–23:59`).
- **Puntos identificados:**
  - `src/components/profile/tabs/ProfileAvailability.vue` (`<v-text-field type="time">` nativo → migrar a selector 24 h consistente con crear publicación, preservando horarios existentes).
  - `src/components/chat/SessionChatDialog.vue` (`toLocaleTimeString` sin `es-AR` ni `hour12: false`).
  - `src/components/history/reviews/EditReviewDialog.vue` (`toLocaleString` sin `hour12: false`).
  - `src/views/CreditsView.vue` (`toLocaleTimeString` sin `hour12: false`).
  - `src/views/AdminReportsView.vue` (`toLocaleDateString` con hora sin `hour12: false`).

### 4. Actualización en tiempo real (notificaciones, chat, reservas y créditos sin F5)
- **Estado:** Pendiente
- **Ámbito:** Frontend (`9524-frontend`)
- **Síntoma:** Al haberse removido el polling, se perdió la actualización automática de notificaciones, mensajes nuevos de chat y cambios de estado en reservas/solicitudes (aceptación, rechazo, cancelación); obliga a refrescar con **F5** para ver novedades.
- **Enfoque propuesto (liviano, sin saturar la red):**
  - Un único polling moderado a `/me/notifications` + refresco automático al recuperar foco de pestaña (`visibilitychange`).
  - Solo cuando aparece una notificación nueva (sesión o chat), refrescar en segundo plano las sesiones (Agenda/Solicitudes), el saldo de créditos y, si corresponde, la conversación de chat abierta.

### 5. Usuarios sin avatar
- **Estado:** Pendiente
- **Ámbito:** Backend / Seed / Frontend (`9524-backend`, `9524-frontend`)
- **Síntoma:** Quedan usuarios sin foto de perfil (`image_url` vacío) o con presentación visual inconsistente respecto del resto de las cuentas de prueba.
- **Acción:** Relevar qué cuentas quedan sin avatar y definir si se completan en el seed y/o se mejora el fallback visual en frontend.

### 6. Visibilidad de clases reservadas, solicitudes enviadas y créditos congelados
- **Estado:** Pendiente
- **Ámbito:** Frontend (`9524-frontend`)
- **Síntoma:**
  - Después de reservar una clase como alumno, los créditos se descuentan/reservan inmediatamente pero cuesta mucho descubrir dónde quedó la reserva y si fue aceptada o rechazada.
  - La pestaña **Solicitudes** está escondida junto a **Agenda**.
  - Al entrar a **Solicitudes**, lo primero que aparece arriba es el estado vacío de *Pendientes recibidas* ("no hay ninguna"), empujando hacia abajo las *Solicitudes enviadas* y obligando a scrollear para encontrarlas.
  - No resulta claro qué monto de créditos está congelado/reservado ni a qué solicitud corresponde.
- **Ideas de mejora:**
  - Al confirmar una reserva, ofrecer acceso directo (*Ver mi solicitud* / *Ir a Agenda*).
  - En *Agenda → Solicitudes*, separar o priorizar con pestañas/contadores claros **Recibidas (N)** y **Enviadas (M)** (o mostrar primero la sección que tenga elementos activos), destacando estado y créditos reservados.

---

## Ya resuelto en esta jornada (referencia)

- **Backend (`last-fixes-ux`):** `GET /users/{user_id}/teacher-profile` ahora devuelve todas las reseñas del docente sin el límite de 3 (`a9aeeba`).
- **Frontend (`last-fixes-ux`):** Corrección de ancho y padding en inputs de disponibilidad (`dc4ae77`).
- **Frontend (`historial-resenas`):**
  - Separación del menú y rutas en **Reseñas** (`/reviews`) e **Historial** (`/history`) con contadores en tabs y sin tarjetas resumen redundantes (`0601b18`).
  - Desagrupamiento del historial en tarjetas individuales por clase con filtro por persona/clase y visualización directa de la calificación actual (`0601b18`).
  - Corrección del warning de Vue por atributos fallthrough en `UserBioPopover` (`c0094ca`).
  - Eliminación del N+1 en `/history` usando 3 requests en paralelo (`/me/enrollments?status=completed`, `/me/teaching-requests?status=completed`, `/me/reviews-given`) (`0524e3e`).
