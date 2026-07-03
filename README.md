# SETES · Sistema Empresarial de Gestión

Boceto de una SPA de gestión (HTML único, sin backend) con **Tabler** + **Lucide** y
persistencia en `localStorage`. Tres pantallas: login → hub de módulos → aplicación.

## Módulos
- **Inventario**: categorías y artículos dinámicos, control de stock y alertas de stock bajo.
- **Mantenimiento**: clientes y registro de mantenimientos que **descuentan insumos** del inventario.

## Uso
Abre `index.html` en el navegador (requiere internet para los CDN de Tabler/Lucide).
Login demo: cualquier usuario/contraseña — aún no está conectado a un backend.

> Los datos se guardan localmente en el navegador (`localStorage`, clave `setes_db_v1`).
