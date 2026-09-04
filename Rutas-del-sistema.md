# Rutas del sistema

Esta sección documenta las principales rutas disponibles actualmente en la aplicación **SANAR Academia**.

La aplicación utiliza Flask para gestionar las solicitudes HTTP y organiza sus rutas en diferentes módulos o *Blueprints*.

> **Nota:** Las rutas documentadas corresponden a las funcionalidades actualmente presentes en el proyecto. Algunas rutas o módulos pueden ampliarse durante el desarrollo de la aplicación.

---

## Rutas generales

### Página principal

```text
/
```

Muestra la página principal de la aplicación.

**Método HTTP:**

```text
GET
```

---

# Autenticación

Las rutas de autenticación permiten gestionar el acceso de los usuarios a la plataforma.

## Inicio de sesión

```text
/login
```

Permite que un usuario ingrese a la plataforma utilizando sus credenciales.

**Métodos HTTP:**

```text
GET
POST
```

### Funcionamiento

* `GET`: Muestra el formulario de inicio de sesión.
* `POST`: Procesa las credenciales ingresadas por el usuario.

Una vez autenticado, el sistema crea una sesión y redirige al usuario según el rol que tenga asignado.

Los roles contemplados actualmente son:

* Administrador.
* Entrenador.
* Padre o acudiente.

---

## Cierre de sesión

```text
/logout
```

Permite finalizar la sesión activa del usuario.

**Método HTTP:**

```text
GET
```

### Funcionamiento

Al cerrar sesión, se elimina la información de autenticación almacenada en la sesión y el usuario es redirigido fuera de las áreas restringidas de la plataforma.

---

# Administración

Las funcionalidades administrativas se encuentran agrupadas bajo el prefijo:

```text
/admin
```

Estas rutas están destinadas principalmente a la gestión general de la plataforma.

---

## Panel administrativo

```text
/admin/dashboard
```

Muestra información general sobre el estado de la plataforma.

**Método HTTP:**

```text
GET
```

Entre la información que puede visualizarse se encuentran datos relacionados con:

* Usuarios registrados.
* Jugadores registrados.
* Categorías registradas.

---

# Gestión de usuarios

## Listar usuarios

```text
/admin/usuarios
```

Permite consultar los usuarios registrados en el sistema.

**Método HTTP:**

```text
GET
```

---

## Crear usuario

```text
/admin/usuarios/nuevo
```

Permite registrar un nuevo usuario en la plataforma.

**Métodos HTTP:**

```text
GET
POST
```

### Funcionamiento

* `GET`: Muestra el formulario para registrar un usuario.
* `POST`: Procesa y almacena la información ingresada.

Entre los datos asociados a un usuario se encuentran:

* Nombre.
* Nombre de usuario.
* Contraseña.
* Rol.

---

## Editar usuario

```text
/admin/usuarios/editar/<id>
```

Permite modificar la información de un usuario existente.

**Métodos HTTP:**

```text
GET
POST
```

El parámetro `<id>` representa el identificador del usuario que se desea modificar.

### Ejemplo

```text
/admin/usuarios/editar/1
```

---

## Eliminar usuario

```text
/admin/usuarios/eliminar/<id>
```

Permite eliminar un usuario registrado en la plataforma.

El parámetro `<id>` representa el identificador del usuario.

### Ejemplo

```text
/admin/usuarios/eliminar/5
```

El sistema contempla restricciones para evitar la eliminación de determinados usuarios administrativos.

---

# Gestión de categorías

## Crear categoría

```text
/admin/categorias/nueva
```

Permite registrar una nueva categoría deportiva.

**Métodos HTTP:**

```text
GET
POST
```

Durante la creación de una categoría es posible asociar un entrenador o profesor responsable.

---

# Gestión de jugadores

## Listar jugadores

```text
/admin/jugadores
```

Permite consultar los jugadores registrados en la plataforma.

**Método HTTP:**

```text
GET
```

---

## Registrar jugador

```text
/admin/jugadores/nuevo
```

Permite registrar un nuevo jugador en el sistema.

**Métodos HTTP:**

```text
GET
POST
```

La información registrada puede incluir:

* Nombre.
* Fecha de nacimiento.
* Estatura.
* Peso.
* Posición deportiva.
* Acudiente.
* Categoría.

---

## Editar jugador

```text
/admin/jugadores/editar/<id>
```

Permite modificar la información de un jugador existente.

**Métodos HTTP:**

```text
GET
POST
```

El parámetro `<id>` corresponde al identificador del jugador.

### Ejemplo

```text
/admin/jugadores/editar/10
```

---

# Futuras rutas

A medida que avance el desarrollo del proyecto, se espera incorporar nuevas rutas para los diferentes módulos definidos en el Product Backlog.

Entre ellas se encuentran rutas relacionadas con:

## Gestión deportiva

* Calendario.
* Entrenamientos.
* Partidos.
* Convocatorias.
* Control de asistencia.
* Seguimiento deportivo.

## Seguimiento de acudientes

* Consulta de información de jugadores vinculados.
* Historial de asistencia.
* Convocatorias.
* Reportes deportivos.

## Gestión financiera

* Registro de pagos.
* Consulta del historial de pagos.
* Consulta de saldos pendientes.
* Actualización de estados financieros.

## Comunicación

* Publicación de avisos.
* Gestión de notificaciones.
* Comunicación con categorías o grupos específicos.

---

# Organización de las rutas

La estructura general de navegación de la aplicación puede representarse de la siguiente manera:

```text
/
│
├── /login
├── /logout
│
└── /admin
    │
    ├── /dashboard
    │
    ├── /usuarios
    │   ├── /nuevo
    │   ├── /editar/<id>
    │   └── /eliminar/<id>
    │
    ├── /categorias
    │   └── /nueva
    │
    └── /jugadores
        ├── /nuevo
        └── /editar/<id>
```

> La estructura de rutas puede modificarse o ampliarse durante el desarrollo de nuevas funcionalidades.
