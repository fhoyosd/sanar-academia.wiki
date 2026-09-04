# Instalación y configuración

## Requisitos previos

Antes de ejecutar el proyecto, es necesario contar con:

- Python 3.
- pip.
- Git.

## 1. Clonar el repositorio

Clona el repositorio utilizando Git:

    git clone https://github.com/fhoyosd/sanar-academia.git

Ingresa posteriormente al directorio del proyecto:

    cd sanar-academia

## 2. Crear un entorno virtual

Se recomienda utilizar un entorno virtual:

### Windows

    python -m venv venv
    venv\Scripts\activate

### Linux o macOS

    python3 -m venv venv
    source venv/bin/activate

## 3. Instalar las dependencias

Ejecuta:

    pip install -r requirements.txt

Las principales dependencias del proyecto son:

- Flask.
- Flask-SQLAlchemy.
- python-dotenv.

## 4. Configurar las variables de entorno

La aplicación utiliza variables de entorno para la configuración.

Crea un archivo `.env` con una estructura similar a la siguiente:

    SECRET_KEY=tu_clave_secreta
    DATABASE_URL=sqlite:///sanar.db

> La configuración exacta puede variar según el entorno de desarrollo.

## 5. Ejecutar la aplicación

Para iniciar el servidor:

    python run.py

La aplicación Flask se iniciará en el entorno local.

## 6. Crear el administrador inicial

El proyecto incluye un script para crear un usuario administrador inicial:

    python crear_admin.py

## Importante

Las credenciales predeterminadas incluidas en el script de desarrollo deben modificarse antes de utilizar el sistema en un entorno de producción.