# Trabajo futuro

El desarrollo futuro de SANAR Academia contempla la implementación y mejora de diferentes funcionalidades.

## Gestión deportiva

### Calendario

Implementar un calendario que permita organizar:

- Entrenamientos.
- Partidos.
- Fechas.
- Horarios.
- Lugares.
- Descripciones.

### Convocatorias

Permitir que los entrenadores seleccionen los jugadores convocados para cada partido.

### Asistencia

Implementar un sistema de asistencia con estados como:

- Presente.
- Ausente.
- Excusado.

### Desempeño deportivo

Crear una ficha deportiva que permita registrar:

- Observaciones.
- Fortalezas.
- Aspectos por mejorar.
- Evaluaciones.

---

# Seguimiento de acudientes

Desarrollar un espacio personalizado para que cada acudiente pueda consultar exclusivamente la información de sus hijos.

La información disponible incluiría:

- Historial de asistencia.
- Convocatorias.
- Evolución deportiva.
- Pagos.
- Saldos pendientes.

---

# Comunicación

Implementar un sistema de:

- Avisos.
- Comunicados.
- Notificaciones.

Los mensajes podrán dirigirse a:

- Toda la comunidad.
- Categorías específicas.
- Grupos determinados.

---

# Gestión financiera

Completar el módulo financiero mediante funcionalidades para:

- Registrar pagos.
- Registrar cobros.
- Modificar estados.
- Consultar pagos históricos.
- Consultar saldos pendientes.
- Gestionar comprobantes.

---

# Mejoras de seguridad

En futuras versiones se recomienda:

- Implementar hash de contraseñas.
- Crear decoradores para controlar el acceso según roles.
- Validar formularios.
- Implementar protección contra ataques comunes.
- Configurar HTTPS en producción.

---

# Mejoras técnicas

También se contempla la posibilidad de:

- Mejorar la cobertura de pruebas.
- Implementar pruebas automatizadas.
- Optimizar la estructura del código.
- Mejorar el diseño responsive.
- Implementar un sistema de registro de errores.
- Preparar la aplicación para un entorno de producción.

---

# Escalabilidad

SQLite resulta adecuado para las primeras etapas de desarrollo y para una aplicación de tamaño reducido.

En caso de que la plataforma aumente significativamente su número de usuarios, podría evaluarse la migración hacia un sistema gestor de bases de datos como:

- PostgreSQL.
- MySQL.