# WBS del MVP — vista jerárquica

Estado: borrador para refinamiento conjunto, guardado el 8 de diciembre de 2026.

Fuente: [lista recibida del equipo](wbs-fuente-original.txt). Esta es la nueva fuente indicada por el usuario para preparar la WBS del coloquio. No se incorporan elementos de la WBS anterior.

Se muestran los componentes y funcionalidades, sin los encabezados repetidos ni el prefijo «Feature». Las historias y tareas técnicas se conservan íntegramente en la fuente original para su posterior vinculación con el backlog. La numeración no se ha regularizado: los conflictos se señalan como pendientes.

## Árbol de trabajo

```text
1. Plataforma de intercambio de aprendizajes
│
├── 1.3 Sistema de usuarios y perfiles
│   ├── 1.3.1 Registro de usuarios
│   ├── 1.3.2 Inicio y cierre de sesión
│   ├── 1.3.3 Recuperación de contraseña
│   ├── 1.3.4 Consulta y edición del perfil
│   ├── 1.3.5 Gestión de conocimientos para enseñar y aprender
│   └── 1.3.6 Configuración de disponibilidad horaria
│
├── 1.4 Sistema de publicaciones
│   ├── 1.4.1 Creación de publicaciones
│   ├── 1.4.2 Consulta de publicaciones propias
│   ├── 1.4.3 Edición y eliminación de publicaciones
│   └── 1.4.4 Validación de publicaciones
│
├── 1.5 Sistema de búsqueda [nombre por unificar]
│   ├── 1.5.1 Búsqueda de publicaciones
│   ├── 1.5.2 Filtrado de publicaciones
│   ├── 1.5.3 Visualización de resultados de búsqueda
│   └── 1.5.4 Recomendaciones de clases
│
├── 1.6 Sistema de solicitudes y sesiones
│   ├── 1.6.1 Envío de solicitudes de intercambio
│   ├── 1.6.2 Gestión de solicitudes recibidas
│   ├── 1.6.3 Gestión de solicitudes enviadas
│   ├── 1.6.4 Gestión de agenda y consulta de sesiones [por unificar]
│   ├── [sin número] Cancelación de sesiones [ubicación por definir]
│   └── [sin número] Comunicación entre usuarios [conflicto de código]
│
├── 1.7 Sistema de créditos virtuales
│   ├── 1.7.1 Consulta de saldo de créditos
│   ├── [sin número] Asignación inicial de créditos [conflicto de código]
│   ├── [sin número] Reserva y liberación de créditos [conflicto de código]
│   ├── 1.7.4 Transferencia de créditos por sesiones
│   └── 1.7.5 Gestión de movimientos de créditos
│       ├── Registro de movimientos [consolidación propuesta]
│       └── Consulta del historial de movimientos [consolidación propuesta]
│
├── 1.8 Sistema de historial
│   └── 1.8.1 Historial de intercambios
│
├── 1.9 Sistema de calificaciones y reputación
│   ├── 1.9.1 Calificación de sesiones
│   └── 1.9.2 Consulta de reputación
│
├── 1.10 Sistema de notificaciones
│   ├── 1.10.1 Recepción de notificaciones
│   ├── 1.10.2 Consulta de notificaciones
│   ├── 1.10.3 Gestión del estado de lectura
│   └── 1.10.4 Notificaciones por correo electrónico
│
├── 1.12 Panel de administración
│   └── 1.12.1 Gestión de denuncias
│
└── 1.13 Aplicación web integrada
    ├── 1.13.1 Acceso y navegación de la plataforma
    └── 1.13.2 Adaptabilidad de la interfaz
```

## Pendientes de depuración

| Elemento | Situación en la fuente | Tratamiento provisional |
| --- | --- | --- |
| 1.3.1 | «Módulo de registro» y «Registro de usuarios». | Se muestra el nombre del detalle. |
| 1.3.4 | «Perfil de usuario» y «Consulta y edición del perfil». | Se muestra el nombre del detalle. |
| 1.4.1 | «Formulario de publicación» y «Creación de publicaciones». | Se muestra el nombre del detalle; el formulario queda comprendido en la creación. |
| 1.5 | «Sistema de búsqueda y compatibilidad» y «Sistema de búsqueda y descubrimiento de clases». | Nombre definitivo pendiente. |
| 1.6.4 | «Consulta y seguimiento de sesiones» y «Gestión de agenda». | Nombre combinado provisional, sin ampliar las funciones recibidas. |
| Cancelación de sesiones | Figura como 1.6.5 en el listado y como historia 1.6.4.3 dentro de agenda. | Se conserva visible; falta decidir si queda dentro de agenda o como elemento independiente. |
| Comunicación entre usuarios | Figura como 1.6.6 en el listado y 1.6.5 en el detalle. | No asignar código definitivo todavía. |
| 1.7.2 | Identifica tanto consulta del historial como asignación inicial de créditos. | Asignación inicial queda sin número; se propone reunir la consulta bajo 1.7.5. |
| 1.7.3 | Identifica tanto registro de movimientos como reserva y liberación de créditos. | Reserva y liberación queda sin número; se propone reunir el registro bajo 1.7.5. |
| 1.7.5 | Sus historias 1.7.5.1 y 1.7.5.2 ya incluyen registro y consulta del historial. | La consolidación mostrada es una propuesta pendiente de validar. |
| Numeración general | Hay saltos entre códigos. | Se conserva la numeración recibida; no se inventan elementos para completar los saltos. |
| «Están pateadas para más adelante» | No identifica los elementos afectados. | No se excluye ni posterga ningún elemento por esta frase. |

## Planificación recibida

Los sprints se conservan como información de planificación, fuera de la jerarquía de entregables. Esta tabla reproduce la asignación recibida; no valida su secuencia ni sus dependencias.

| Sprint | Componentes incluidos en la fuente |
| --- | --- |
| 1 | 1.3 Usuarios y perfiles; 1.4 Publicaciones; 1.13 Aplicación web integrada. |
| 2 | 1.5 Búsqueda; 1.7 Créditos virtuales. |
| 3 | 1.6 Solicitudes y sesiones; 1.8 Historial. |
| 4 | 1.9 Calificaciones y reputación; 1.10 Notificaciones; 1.12 Administración. |

## Contenido asociado conservado

- Historias redactadas como «Como usuario…» y «Como administrador…»: se mantienen en la fuente para preparar el backlog vinculado.
- Requisitos redactados como «Como sistema…»: se mantienen para revisar su clasificación como comportamiento, regla o criterio de aceptación.
- TASK-01 a TASK-04: se conservan como tareas técnicas de Aplicación web integrada. TASK-01 se relaciona con acceso y navegación; TASK-04, con adaptabilidad. TASK-02 y TASK-03 corresponden al servidor y la persistencia.

Este documento no modifica Jira ni los archivos históricos del proyecto. La estructura queda abierta a refinamiento antes de su publicación en el tablero nuevo.
