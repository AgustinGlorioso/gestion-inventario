# Frontend

Interfaz en React (Vite) que consume la API del backend. Las llamadas a `/api/...` se reenvían al backend con el proxy de `vite.config.js`.

## Estructura

| Carpeta / archivo | Qué hace |
|---|---|
| `src/App.jsx` | Pantalla principal: estado, filtro por categoría y armado de la vista |
| `src/api/inventario.js` | Funciones que llaman a la API (`/productos`, `/categorias`) |
| `src/components/TablaProductos.jsx` | Tabla de productos ordenada por criticidad: primero los más cercanos al stock mínimo |
| `src/components/GraficoStock.jsx` | Gráfico de barras (Recharts) por unidades, valor del stock o productos con alerta; se adapta al filtro activo |
| `src/components/PanelAlertas.jsx` | Productos sin stock o con stock bajo que requieren reposición |
| `src/components/FormularioMovimiento.jsx` | Formulario modal para registrar entradas y salidas, con validación de cantidad y de stock disponible |
| `src/utils/stock.js` | Reglas compartidas: etiquetas de estado, orden por criticidad, formato de precios y validación de movimientos |

## Cómo ejecutarlo

Con el backend corriendo (ver el README principal):

```bash
npm install
npm run dev
```

Abrir http://localhost:5173.

**Estado actual:** el formulario valida el movimiento pero todavía no lo envía al backend, que por ahora solo expone consultas (GET).
