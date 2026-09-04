# Base de datos

## Tecnología

La aplicación utiliza SQLite mediante SQLAlchemy.

## Entidades principales

### Usuario

Representa los usuarios que pueden acceder a la plataforma.

Información principal:

- Identificador.
- Nombre de usuario.
- Contraseña.
- Rol.
- Nombre completo.

Un usuario puede actuar como:

- Administrador.
- Entrenador.
- Acudiente.

---

### Categoría

Representa un grupo o categoría deportiva.

Información principal:

- Identificador.
- Nombre.
- Entrenador asignado.

Una categoría puede tener:

- Varios jugadores.
- Varios eventos.

---

### Jugador

Representa a un estudiante de la escuela de fútbol.

Información principal:

- Identificador.
- Nombre.
- Fecha de nacimiento.
- Estatura.
- Peso.
- Posición.
- Acudiente.
- Categoría.

Un jugador puede tener:

- Varios pagos.
- Participación en partidos.

---

### Evento

Representa una actividad deportiva.

Información principal:

- Identificador.
- Tipo.
- Fecha y hora.
- Lugar.
- Categoría.

Un evento puede estar relacionado con un partido.

---

### Partido

Representa un encuentro deportivo.

Información principal:

- Identificador.
- Evento asociado.
- Equipo rival.
- Resultado.

También permite almacenar estadísticas de los jugadores.

---

### Pago

Representa una obligación o transacción económica asociada a un jugador.

Información principal:

- Identificador.
- Mes.
- Monto.
- Estado.
- Comprobante.
- Fecha de pago.
- Jugador.

Los posibles estados contemplados incluyen:

- Pendiente.
- Pagado.
- Atrasado.

---

# Relaciones principales

```text
Usuario (Acudiente)
        │
        │ 1
        │
        ▼
      Jugador
        │
        ├──────────► Pago
        │
        ▼
    Categoría
        │
        ▼
      Evento
        │
        ▼
      Partido

Usuario (Entrenador)
        │
        ▼
    Categoría