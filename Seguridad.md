
---

# 🔐 Página: Seguridad

```markdown
# Seguridad

## Sesiones

La aplicación utiliza sesiones de Flask para almacenar información relacionada con el usuario autenticado.

Actualmente se almacenan datos como:

- Identificador del usuario.
- Rol del usuario.

## Variables de entorno

La configuración sensible debe almacenarse mediante variables de entorno.

Entre las variables utilizadas se encuentran:

```text
SECRET_KEY
DATABASE_URL