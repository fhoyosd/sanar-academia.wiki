# Funcionalidades del sistema

Esta sección describe el estado de las funcionalidades tomando como referencia:

1. El Product Backlog del proyecto.
2. El código disponible actualmente en el repositorio.

Las funcionalidades se clasifican en:

- Implementadas.
- En desarrollo o parcialmente implementadas.
- Pendientes o previstas para futuras etapas.

---

# ✅ Funcionalidades implementadas

## Inicio de sesión

Actualmente existe una ruta de inicio de sesión que:

- Recibe un nombre de usuario.
- Recibe una contraseña.
- Busca el usuario registrado.
- Crea una sesión.
- Redirige al usuario dependiendo de su rol.

Los roles contemplados en la lógica actual incluyen:

- Administrador.
- Profesor o entrenador.
- Acudiente.

**Historia relacionada:** HU02.

---

## Cierre de sesión

El sistema cuenta con una funcionalidad para cerrar la sesión del usuario y eliminar la información almacenada en la sesión.

**Historia relacionada:** HU02.

---

## Panel administrativo

Actualmente existe un dashboard administrativo que muestra información general relacionada con:

- Cantidad de usuarios.
- Cantidad de jugadores.
- Cantidad de categorías.

**Historia relacionada:** HU05.

---

## Creación de usuarios

El administrador puede registrar nuevos usuarios indicando información como:

- Nombre.
- Nombre de usuario.
- Contraseña.
- Rol.

**Historia relacionada:** HU01 y HU05.

---

## Listado de usuarios

Existe una funcionalidad para consultar los usuarios registrados en el sistema.

**Historia relacionada:** HU05.

---

## Edición de usuarios

El administrador puede modificar información de los usuarios registrados.

**Historia relacionada:** HU05.

---

## Eliminación de usuarios

Existe una funcionalidad para eliminar usuarios.

El sistema contempla una restricción para evitar la eliminación del administrador principal.

**Historia relacionada:** HU05.

---

## Creación de categorías

El sistema permite registrar categorías y asociarlas a un profesor o entrenador.

**Historia relacionada:** HU04.

---

## Registro de jugadores

El administrador puede registrar jugadores incluyendo información como:

- Nombre.
- Fecha de nacimiento.
- Estatura.
- Peso.
- Posición deportiva.
- Acudiente.
- Categoría.

**Historia relacionada:** HU03.

---

## Asociación entre jugadores y acudientes

La estructura actual permite asociar un jugador con un usuario que cumple el rol de acudiente.

**Historia relacionada:** HU03.

---

## Listado de jugadores

El sistema cuenta con una funcionalidad para consultar los jugadores registrados.

**Historia relacionada:** HU03.

---

## Gestión básica de pagos

La estructura de datos y las plantillas actuales contemplan la gestión de información relacionada con pagos.

El modelo de pago permite almacenar:

- Mes.
- Monto.
- Estado.
- Comprobante.
- Fecha de pago.
- Jugador asociado.

**Historia relacionada:** HU12 y HU13.

---

# 🟡 Funcionalidades parcialmente implementadas o en desarrollo

## Gestión de entrenadores

El sistema permite crear usuarios y asignar roles, además de relacionar categorías con un profesor.

Sin embargo, la gestión completa del perfil de entrenador y todas las funciones asociadas a sus grupos todavía requiere desarrollo.

**Historia relacionada:** HU04.

---

## Gestión completa de estudiantes

Actualmente existe la creación, listado y estructura de edición de jugadores.

Sin embargo, la gestión completa prevista en el Product Backlog requiere funcionalidades adicionales de actualización y administración integral.

**Historia relacionada:** HU03.

---

## Gestión financiera

La estructura de la base de datos ya contempla pagos y existen plantillas relacionadas con este módulo.

Sin embargo, es necesario completar y consolidar todas las funcionalidades de:

- Registro de cobros.
- Actualización de estados.
- Consulta detallada.
- Protección de la información según el usuario.

**Historias relacionadas:** HU12 y HU13.

---

## Control de acceso por roles

La autenticación actualmente realiza redirecciones dependiendo del rol del usuario.

Sin embargo, es necesario fortalecer la protección de las rutas para garantizar que un usuario no pueda acceder manualmente a funcionalidades que no le corresponden.

**Historia relacionada:** HU02.

---

# 🔵 Funcionalidades pendientes

## Registro público de usuarios

El Product Backlog contempla un formulario para que usuarios no registrados puedan crear una cuenta.

Actualmente esta funcionalidad no se encuentra completamente implementada.

**Historia relacionada:** HU01.

---

## Calendario deportivo

Está prevista la gestión de:

- Entrenamientos.
- Partidos.
- Fecha.
- Hora.
- Lugar.
- Detalles de las actividades.

Aunque existen modelos relacionados con eventos y partidos, todavía se requiere implementar la gestión completa desde la interfaz.

**Historia relacionada:** HU06.

---

## Convocatorias

El sistema debe permitir que los entrenadores seleccionen jugadores para participar en partidos y que los acudientes puedan consultar dichas convocatorias.

Esta funcionalidad se encuentra pendiente.

**Historia relacionada:** HU07.

---

## Control de asistencia

El Product Backlog contempla el registro de:

- Presente.
- Ausente.
- Excusado.

También se requiere conservar un historial de asistencia.

Esta funcionalidad se encuentra pendiente.

**Historia relacionada:** HU08.

---

## Seguimiento del desempeño deportivo

Se requiere implementar el registro de:

- Observaciones.
- Fortalezas.
- Aspectos por mejorar.
- Evaluaciones cualitativas.

Actualmente esta funcionalidad se encuentra pendiente.

**Historia relacionada:** HU09.

---

## Portal del acudiente

El acudiente deberá poder consultar información relacionada exclusivamente con los estudiantes asociados a su cuenta.

Entre la información prevista se encuentra:

- Asistencia.
- Convocatorias.
- Progreso deportivo.
- Pagos.

Esta funcionalidad requiere desarrollo adicional.

**Historia relacionada:** HU10 y HU13.

---

## Avisos y notificaciones

El sistema deberá permitir que administradores y entrenadores publiquen avisos dirigidos a:

- Toda la comunidad.
- Grupos específicos.

Esta funcionalidad se encuentra pendiente.

**Historia relacionada:** HU11.