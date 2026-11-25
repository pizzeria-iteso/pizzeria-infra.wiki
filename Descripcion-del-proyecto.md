# Descripción del proyecto

## El problema

En una pizzería, armar una pizza a la medida por teléfono es lento y se presta a errores: el cliente no sabe cuánto va a pagar hasta el final, y el negocio no siempre aplica bien sus reglas (límite de ingredientes, combinaciones válidas).

## La solución: “Arma tu pizza”

Una aplicación web donde el cliente:

1. **Elige** tamaño, masa y hasta 5 ingredientes, y ve la pizza armarse con imágenes y animaciones.
2. Ve el **precio en tiempo real** mientras elige.
3. **Envía su pedido** (una o varias pizzas iguales).
4. Recibe un **número de pedido** y puede **consultar su estado**: recibido → preparando → listo.

## Reglas del negocio

- Precio = **tamaño + masa + ingredientes**, multiplicado por la cantidad.
- La pizza debe tener **tamaño y masa**.
- Máximo **5 ingredientes**, sin repetidos ni inexistentes.
- Cantidad entera de **1 a 20** por pizza y máximo **10 pizzas** por pedido.
- **El total lo calcula el backend** con los precios de la base de datos; el frontend nunca manda precios.

| Menú | Precios |
|---|---|
| Tamaños | Chica $129 · Mediana $169 · Grande $209 |
| Masas | Delgada $0 · Tradicional $15 · Orilla rellena $35 |
| Ingredientes | Pepperoni $25 · Jamón $20 · Champiñones $18 · Pimiento $15 · Cebolla $12 · Aceitunas $18 · Piña $20 · Extra queso $22 |

## API

| Método | Ruta | Descripción | Respuestas |
|---|---|---|---|
| GET | `/health` | Estado, versión (commit) y ambiente | 200 |
| GET | `/menu` | Tamaños, masas e ingredientes con precio (en centavos) | 200 |
| POST | `/orders` | Valida el pedido, calcula el total y lo guarda | 201 · 400 |
| GET | `/orders/:id` | Consulta un pedido y su estado | 200 · 404 |

## Fuera de alcance

Pagos reales, inicio de sesión, panel de administración y Kubernetes (no era un entregable).

## Por qué esta idea

Es fácil de entender en una demo, el cálculo del precio da **pruebas unitarias** claras, tiene un **error controlado** natural para el APM (una pizza con más ingredientes de los permitidos) y es fácil generar **tráfico** para las métricas.
