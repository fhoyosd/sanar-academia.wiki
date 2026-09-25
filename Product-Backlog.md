# Product Backlog
**Escuela de Fútbol Sanar F.C. — Aplicación web**

El Product Backlog contiene las funcionalidades necesarias para desarrollar la aplicación web de la Escuela de Fútbol Sanar F.C. Las historias de usuario se organizan según los módulos del proyecto y se priorizan de acuerdo con su importancia. Las historias más grandes del backlog original se dividieron en historias más pequeñas y de descripción más corta, siguiendo el patrón "Como [rol], quiero [objetivo], para [beneficio]", de manera que cada una entregue valor de forma independiente.

---

## Historias de Usuario

| Código | Nombre | Descripción | Responsable |
| ------ | ------ | ------------ | ----------- |
| HU001 | Registro de usuario | Como usuario no registrado, quiero registrarme con nombre, correo y contraseña, para crear mi cuenta y acceder a la plataforma. | |
| HU002 | Inicio de sesión | Como usuario, quiero iniciar sesión con mi correo y contraseña, para acceder a la plataforma. | |
| HU003 | Control de acceso por rol | Como usuario autenticado, quiero que el sistema me dirija a las funciones de mi rol y bloquee las que no me corresponden, para usar solo lo que tengo autorizado. | |
| HU004 | Registrar estudiante | Como administrador, quiero registrar un nuevo estudiante con su información básica, para mantener centralizada la información de la escuela. | |
| HU005 | Actualizar estudiante | Como administrador, quiero actualizar los datos de un estudiante, para mantener su información al día. | |
| HU006 | Listar estudiantes | Como administrador, quiero ver el listado completo de estudiantes, para consultar la información de la escuela. | |
| HU007 | Consulta de estudiantes vinculados (acudiente) | Como acudiente, quiero ver los estudiantes vinculados a mi cuenta, para consultar su información. | |
| HU008 | Crear perfil de entrenador | Como administrador, quiero crear el perfil de un entrenador con sus datos de contacto, para registrarlo en la plataforma. | |
| HU009 | Modificar perfil de entrenador | Como administrador, quiero modificar los datos de un entrenador, para mantener su información actualizada. | |
| HU010 | Asignación de entrenadores a grupos | Como administrador, quiero asignar entrenadores a categorías o grupos, para organizar el cuerpo técnico. | |
| HU011 | Panel de administración de la plataforma | Como administrador, quiero gestionar usuarios, categorías, pagos y horarios desde un panel, para administrar la plataforma. | |
| HU012 | Publicación de información institucional | Como administrador, quiero publicar información institucional, para mantener informada a la comunidad deportiva. | |
| HU013 | Programación de entrenamientos | Como entrenador, quiero programar entrenamientos con fecha, hora y lugar, para mantener actualizado el calendario. | |
| HU014 | Programación de partidos | Como entrenador, quiero programar partidos con fecha, hora, lugar y rival, para mantener actualizado el calendario. | |
| HU015 | Selección de convocados a partido | Como entrenador, quiero seleccionar los estudiantes convocados a un partido, para informar su participación. | |
| HU016 | Consulta de convocatoria (acudiente) | Como acudiente, quiero consultar la convocatoria de mi hijo, para conocer su participación en el partido. | |
| HU017 | Control de asistencia | Como entrenador, quiero registrar la asistencia a entrenamientos y partidos, para hacer seguimiento de la participación. | |
| HU018 | Registrar observaciones del estudiante | Como entrenador, quiero registrar observaciones sobre el desempeño de un estudiante, para hacer seguimiento a su progreso. | |
| HU019 | Registrar evaluación del estudiante | Como entrenador, quiero registrar una evaluación del desempeño de un estudiante, para hacer seguimiento a su progreso. | |
| HU020 | Consulta de asistencia (acudiente) | Como acudiente, quiero consultar la asistencia de mi hijo a entrenamientos y partidos, para conocer su participación. | |
| HU021 | Consulta de reportes de desempeño (acudiente) | Como acudiente, quiero consultar los reportes de desempeño de mi hijo, para conocer su evolución deportiva. | |
| HU022 | Publicación de avisos institucionales | Como administrador, quiero publicar avisos institucionales, para mantener informada a la comunidad. | |
| HU023 | Envío de notificaciones dirigidas | Como entrenador, quiero enviar notificaciones a un grupo específico, para informar cambios de último momento. | |
| HU024 | Registrar pago | Como personal administrativo, quiero registrar un cobro con su monto, concepto y fecha, para llevar el control financiero de la escuela. | |
| HU025 | Actualizar estado de pago | Como personal administrativo, quiero actualizar el estado de un pago (pendiente, pagado o atrasado), para mantener el control financiero al día. | |
| HU026 | Consulta del historial de pagos (acudiente) | Como acudiente, quiero consultar el historial de pagos y saldos de mi hijo, para conocer sus obligaciones económicas. | |
---

## Priorización del Product Backlog

### Prioridad Alta

- **HU001** — Registro de usuario.
- **HU002** — Inicio de sesión.
- **HU003** — Control de acceso por rol.
- **HU004** — Registrar estudiante.
- **HU005** — Actualizar estudiante.
- **HU006** — Listar estudiantes.
- **HU007** — Consulta de estudiantes vinculados (acudiente).
- **HU008** — Crear perfil de entrenador.
- **HU009** — Modificar perfil de entrenador.
- **HU010** — Asignación de entrenadores a grupos.
- **HU011** — Panel de administración de la plataforma.
- **HU012** — Publicación de información institucional.
- **HU013** — Programación de entrenamientos.
- **HU014** — Programación de partidos.
- **HU017** — Control de asistencia.
- **HU018** — Registrar observaciones del estudiante.
- **HU019** — Registrar evaluación del estudiante.
- **HU020** — Consulta de asistencia (acudiente).
- **HU021** — Consulta de reportes de desempeño (acudiente).
- **HU022** — Publicación de avisos institucionales.
- **HU023** — Envío de notificaciones dirigidas.
- **HU024** — Registrar pago.
- **HU025** — Actualizar estado de pago.
- **HU026** — Consulta del historial de pagos (acudiente).

### Prioridad Media

- **HU015** — Selección de convocados a partido.
- **HU016** — Consulta de convocatoria (acudiente).

## Orden Sugerido para los Sprints

- **Sprint 1 — Autenticación y usuarios**: HU001, HU002, HU003.
- **Sprint 2 — Gestión de estudiantes y administración**: HU004, HU005, HU006, HU007, HU008, HU009, HU010, HU011, HU012.
- **Sprint 3 — Gestión deportiva**: HU013, HU014, HU015, HU016, HU017, HU018, HU019.
- **Sprint 4 — Seguimiento y comunicación**: HU020, HU021, HU022, HU023.
- **Sprint 5 — Gestión financiera**: HU024, HU025, HU026.

> **Nota:** El orden propuesto permite construir primero la base de autenticación y control de acceso, luego la gestión de estudiantes y administración, después las funcionalidades deportivas y de seguimiento, y finalmente la gestión financiera. Al dividir las historias más grandes, cada sprint agrupa entregas más pequeñas y fáciles de estimar, manteniendo la misma secuencia general planteada originalmente.