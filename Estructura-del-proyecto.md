# Estructura del proyecto

La estructura principal del proyecto es la siguiente:

```text
sanar-academia/
│
├── app/
│   ├── models/
│   │   └── models.py
│   │
│   ├── routes/
│   │   ├── admin.py
│   │   ├── auth.py
│   │   └── main.py
│   │
│   ├── templates/
│   │   ├── admin/
│   │   ├── index.html
│   │   ├── layout.html
│   │   └── login.html
│   │
│   ├── __init__.py
│   └── config.py
│
├── instance/
│
├── .env
├── crear_admin.py
├── requirements.txt
└── run.py
```

**Directorio** `app`

Contiene la mayor parte de la lógica de la aplicación.

**Directorio** `models`

Contiene la definición de las entidades de la base de datos.

Actualmente se encuentran modelos relacionados con:

- Usuarios.
- Categorías.
- Jugadores.
- Eventos.
- Partidos.
- Pagos.
**Directorio** `routes`

Contiene las rutas y controladores de la aplicación.

`admin.py`

Contiene funcionalidades relacionadas con el panel administrativo.

`auth.py`

Gestiona el inicio y cierre de sesión.

`main.py`

Contiene las rutas generales de la aplicación.

**Directorio** `templates`

Contiene las plantillas HTML utilizadas para construir la interfaz.

También incluye vistas específicas para el módulo administrativo.

**Archivo** `__init__.py`

Se encarga de inicializar la aplicación Flask y configurar componentes como SQLAlchemy.

**Archivo** `run.py`

Es el punto principal de ejecución de la aplicación.

**Archivo** `crear_admin.py`

Contiene un script destinado a generar un usuario administrador inicial.

**Archivo** `requirements.txt`

Contiene las dependencias necesarias para ejecutar el proyecto.