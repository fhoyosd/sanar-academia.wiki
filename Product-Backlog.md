# Product Backlog
**Escuela de Fútbol Sanar F.C. — Aplicación web**

El Product Backlog contiene las funcionalidades necesarias para desarrollar la aplicación web de la Escuela de Fútbol Sanar F.C. Las historias de usuario se organizan según los módulos del proyecto y se priorizan de acuerdo con su importancia. Las historias más grandes del backlog original se dividieron en historias más pequeñas y de descripción más corta, siguiendo el patrón "Como [rol], quiero [objetivo], para [beneficio]", de manera que cada una entregue valor de forma independiente.

---

## Historias de Usuario

| ID | Módulo | Historia de usuario | Prioridad | Criterios de aceptación |
|---|---|---|---|---|
| HU01 | Autenticación, Usuarios y Control de Acceso | Como usuario no registrado, quiero registrarme con nombre, correo y contraseña, para crear mi cuenta y acceder a la plataforma. | Alta | Validar campos obligatorios, verificar que el correo no esté registrado y mostrar errores claros. |
| HU02 | Autenticación, Usuarios y Control de Acceso | Como usuario, quiero iniciar sesión con mi correo y contraseña, para acceder a las funciones de mi rol. | Alta | Autenticar al usuario, dirigirlo a la vista de su rol y bloquear funciones no autorizadas. |
| HU03A | Gestión de la Escuela | Como administrador, quiero registrar, actualizar y listar estudiantes, para mantener centralizada su información. | Alta | Registrar nombre, edad, contacto, posición deportiva y acudiente responsable. |
| HU03B | Gestión de la Escuela | Como acudiente, quiero ver los estudiantes vinculados a mi cuenta, para consultar su información. | Alta | Mostrar únicamente los estudiantes asociados al acudiente autenticado. |
| HU04A | Gestión de la Escuela | Como administrador, quiero crear y modificar perfiles de entrenadores, para mantener actualizados sus datos. | Alta | Registrar nombre y datos de contacto de cada entrenador. |
| HU04B | Gestión de la Escuela | Como administrador, quiero asignar entrenadores a categorías o grupos, para organizar el cuerpo técnico. | Alta | Permitir asignar uno o varios grupos a cada entrenador. |
| HU05A | Gestión de la Escuela | Como administrador, quiero gestionar usuarios, categorías, pagos y horarios desde un panel, para administrar la plataforma. | Alta | Los cambios realizados en el panel deben reflejarse de inmediato en la plataforma. |
| HU05B | Gestión de la Escuela | Como administrador, quiero publicar información institucional, para mantener informada a la comunidad deportiva. | Alta | La información publicada debe visualizarse correctamente en la plataforma. |
| HU06A | Gestión Deportiva y Seguimiento | Como entrenador, quiero programar entrenamientos con fecha, hora y lugar, para mantener actualizado el calendario. | Alta | Los entrenamientos deben mostrarse en el calendario con su descripción. |
| HU06B | Gestión Deportiva y Seguimiento | Como entrenador, quiero programar partidos con fecha, hora, lugar y rival, para mantener actualizado el calendario. | Alta | Los partidos deben mostrarse en el calendario con los datos del equipo rival. |
| HU07A | Gestión Deportiva y Seguimiento | Como entrenador, quiero seleccionar los estudiantes convocados a un partido, para informar su participación. | Media | Permitir seleccionar o deseleccionar estudiantes del grupo. |
| HU07B | Gestión Deportiva y Seguimiento | Como acudiente, quiero consultar la convocatoria de mi hijo, para conocer su participación en el partido. | Media | Mostrar la convocatoria desde el perfil del estudiante. |
| HU08 | Gestión Deportiva y Seguimiento | Como entrenador, quiero registrar la asistencia a entrenamientos y partidos, para hacer seguimiento de la participación. | Alta | Registrar presencia, ausencia o excusa y conservar el historial. |
| HU09 | Gestión Deportiva y Seguimiento | Como entrenador, quiero registrar observaciones y evaluaciones de cada estudiante, para hacer seguimiento a su progreso. | Alta | Las observaciones deben quedar almacenadas en la ficha del estudiante. |
| HU10A | Seguimiento del Acudiente y Notificaciones | Como acudiente, quiero consultar la asistencia y convocatorias de mi hijo, para conocer su participación. | Alta | Mostrar solo información del estudiante vinculado al acudiente autenticado. |
| HU10B | Seguimiento del Acudiente y Notificaciones | Como acudiente, quiero consultar los reportes de desempeño de mi hijo, para conocer su evolución deportiva. | Alta | Mostrar de forma organizada las evaluaciones registradas por el entrenador. |
| HU11A | Seguimiento del Acudiente y Notificaciones | Como administrador, quiero publicar avisos institucionales, para mantener informada a la comunidad. | Alta | Los avisos deben aparecer en la sección correspondiente de la plataforma. |
| HU11B | Seguimiento del Acudiente y Notificaciones | Como entrenador, quiero enviar notificaciones a un grupo específico, para informar cambios de último momento. | Alta | Las notificaciones deben poder dirigirse a un grupo o a toda la comunidad. |
| HU12 | Gestión Financiera | Como personal administrativo, quiero registrar cobros y su estado, para llevar el control financiero de la escuela. | Alta | Registrar monto, concepto, fecha y estado del pago: pendiente, pagado o atrasado. |
| HU13 | Gestión Financiera | Como acudiente, quiero consultar el historial de pagos y saldos de mi hijo, para conocer sus obligaciones económicas. | Alta | Mostrar solo la información del estudiante vinculado, protegida de otros acudientes. |

---

## Priorización del Product Backlog

### Prioridad Alta
* **HU01** — Registro de usuarios.
* **HU02** — Inicio de sesión y control de acceso.
* **HU03A** — Registro y actualización de estudiantes.
* **HU03B** — Consulta de estudiantes vinculados (acudiente).
* **HU04A** — Gestión de perfiles de entrenadores.
* **HU04B** — Asignación de entrenadores a grupos.
* **HU05A** — Panel de administración de la plataforma.
* **HU05B** — Publicación de información institucional.
* **HU06A** — Programación de entrenamientos.
* **HU06B** — Programación de partidos.
* **HU08** — Control de asistencia.
* **HU09** — Registro del desempeño deportivo.
* **HU10A** — Consulta de asistencia y convocatorias (acudiente).
* **HU10B** — Consulta de reportes de desempeño (acudiente).
* **HU11A** — Publicación de avisos institucionales.
* **HU11B** — Envío de notificaciones dirigidas.
* **HU12** — Registro y actualización de pagos.
* **HU13** — Consulta del historial de pagos.

### Prioridad Media
* **HU07A** — Selección de convocados a partido.
* **HU07B** — Consulta de convocatoria (acudiente).

---

## Orden Sugerido para los Sprints

* **Sprint 1 — Autenticación y usuarios:** HU01, HU02.
* **Sprint 2 — Gestión de estudiantes y administración:** HU03A, HU03B, HU04A, HU04B, HU05A, HU05B.
* **Sprint 3 — Gestión deportiva:** HU06A, HU06B, HU07A, HU07B, HU08, HU09.
* **Sprint 4 — Seguimiento y comunicación:** HU10A, HU10B, HU11A, HU11B.
* **Sprint 5 — Gestión financiera:** HU12, HU13.

> **Nota:** El orden propuesto permite construir primero la base de autenticación y control de acceso, luego la gestión de estudiantes y administración, después las funcionalidades deportivas y de seguimiento, y finalmente la gestión financiera. Al dividir las historias más grandes, cada sprint agrupa entregas más pequeñas y fáciles de estimar, manteniendo la misma secuencia general planteada originalmente.