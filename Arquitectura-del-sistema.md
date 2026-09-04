# Arquitectura del sistema

## Arquitectura general

SANAR Academia utiliza una arquitectura basada en una aplicación web desarrollada con Flask.

La organización del proyecto separa los principales componentes del sistema en diferentes módulos.

```text
Usuario
   │
   ▼
Interfaz Web
HTML + Bootstrap + JavaScript
   │
   ▼
Aplicación Flask
   │
   ├── Rutas
   │
   ├── Lógica de aplicación
   │
   └── Modelos
           │
           ▼
        SQLite