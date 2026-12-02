# Modelo de datos

Esquema relacional del sistema. El script de creación está en `schema.sql`; el diagrama entidad-relación en `EDR.jpg` y el modelo físico en `MFD.jpg`.

| Tabla | Qué guarda |
|---|---|
| `categoria` | Categorías de productos con su stock mínimo, que define cuándo un producto pasa a estado "bajo" |
| `producto` | Productos con precio unitario, stock actual y categoría |
| `movimiento` | Entradas y salidas de stock, con cantidad, fecha, motivo y usuario |
| `producto_historial` | Cambios de nombre y precio de cada producto, con fecha y usuario |
| `usuario` | Usuarios que registran movimientos y cambios |

## Reglas de integridad

- **Claves foráneas:** cada producto pertenece a una categoría; cada movimiento y cada cambio de historial apuntan a un producto y a un usuario.
- **Unicidad:** no se repiten nombres de categoría ni de usuario.
- **Restricciones CHECK:**
  - El stock actual y el stock mínimo nunca son negativos.
  - Un movimiento solo puede ser `entrada` o `salida`, con cantidad mayor a 0.

El backend de esta versión trabaja con datos de prueba en la capa de repositorios; los modelos de SQLAlchemy en `backend/models/` reflejan este esquema.
