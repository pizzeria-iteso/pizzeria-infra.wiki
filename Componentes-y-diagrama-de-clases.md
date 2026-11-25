# Componentes y diagrama de clases

## Componentes

```mermaid
flowchart LR
    subgraph web["pizzeria-web (Vite)"]
        main["main.js<br/>estado y eventos"]
        pizza["pizza.js<br/>imágenes y animaciones"]
        precio["precio.js<br/>precio en vivo"]
        estado["estado.js<br/>estado del pedido"]
        formato["formato.js<br/>dinero y fechas"]
        apiweb["api.js<br/>llamadas a la API"]
    end

    subgraph api["pizzeria-api (Hono)"]
        index["index.ts<br/>entrada del Worker + Sentry"]
        server["node/server.ts<br/>entrada de Docker"]
        app["app.ts<br/>rutas, CORS y errores"]
        dominio["domain/pricing.ts<br/>precio y reglas"]
        repos["data/*<br/>repositorios"]
    end

    main --> pizza & precio & estado & formato & apiweb
    estado --> apiweb
    apiweb -- "HTTP (fetch)" --> app
    index --> app
    server --> app
    app --> dominio
    app --> repos
    repos --> d1[("D1")]
    repos --> sqlite[("SQLite")]
```

| Componente | Responsabilidad |
|---|---|
| `domain/pricing.ts` | **Reglas del negocio**: calcula el precio y valida la pizza. No depende de Hono ni de la base de datos |
| `data/*` | **Repositorios**: leer el menú y guardar y consultar pedidos. Una versión para D1 y otra para SQLite |
| `app.ts` | **Rutas HTTP**, revisión del JSON, CORS y manejo central de errores (400, 404, 500) |
| `index.ts` | Entrada en **Cloudflare Workers**: conecta la app con D1 y con Sentry |
| `node/server.ts` | Entrada en **Docker/Node**: conecta la misma app con SQLite |
| Frontend | `main.js` coordina; `api.js` es el único que conoce la dirección de la API |

## Diagrama de clases (backend)

```mermaid
classDiagram
    direction LR

    class MenuItem {
        +string id
        +string name
        +number priceCents
    }
    class Menu {
        +MenuItem[] sizes
        +MenuItem[] crusts
        +MenuItem[] toppings
    }
    class PizzaRequest {
        +string sizeId
        +string crustId
        +string[] toppingIds
        +number quantity
    }
    class PricedPizza {
        +string sizeId
        +string crustId
        +string[] toppingIds
        +number quantity
        +number unitPriceCents
        +number subtotalCents
    }
    class PricedOrder {
        +PricedPizza[] items
        +number totalCents
    }
    class Order {
        +string id
        +OrderStatus status
        +number totalCents
        +string createdAt
        +PricedPizza[] items
    }
    class PizzaValidationError {
        +string code
        +number status = 400
    }
    class Pricing {
        <<module>>
        +MAX_INGREDIENTES = 5
        +MAX_CANTIDAD_POR_PIZZA = 20
        +MAX_PIZZAS_POR_PEDIDO = 10
        +pricePizza(menu, pizza) PricedPizza
        +priceOrder(menu, pizzas) PricedOrder
    }
    class MenuRepository {
        <<interface>>
        +getMenu() Promise~Menu~
    }
    class OrderRepository {
        <<interface>>
        +save(id, order) Promise~void~
        +findById(id) Promise~Order~
    }
    class D1MenuRepository
    class D1OrderRepository
    class SqliteMenuRepository
    class SqliteOrderRepository
    class App {
        <<Hono>>
        +GET /health
        +GET /menu
        +POST /orders
        +GET /orders/:id
        +createApp(getRepositories, observabilidad)
    }
    class Observabilidad {
        +instrumentar(app)
        +errorControlado(error)
        +pedidoCreado(pedido)
    }

    Error <|-- PizzaValidationError
    Menu "1" *-- "many" MenuItem
    PricedOrder "1" *-- "1..10" PricedPizza
    Order "1" *-- "1..10" PricedPizza
    Pricing ..> Menu : usa
    Pricing ..> PizzaRequest : recibe
    Pricing ..> PricedOrder : produce
    Pricing ..> PizzaValidationError : lanza
    MenuRepository <|.. D1MenuRepository
    MenuRepository <|.. SqliteMenuRepository
    OrderRepository <|.. D1OrderRepository
    OrderRepository <|.. SqliteOrderRepository
    App --> MenuRepository
    App --> OrderRepository
    App ..> Pricing
    App --> Observabilidad : Sentry
```

`OrderStatus` puede ser `recibido`, `preparando` o `listo`.

## Modelo de datos (D1 / SQLite)

```mermaid
erDiagram
    sizes ||--o{ order_items : "tamaño"
    crusts ||--o{ order_items : "masa"
    orders ||--|{ order_items : "contiene"
    order_items ||--o{ order_item_toppings : "lleva"
    toppings ||--o{ order_item_toppings : "ingrediente"

    sizes {
        TEXT id PK
        TEXT name
        INTEGER price_cents
    }
    crusts {
        TEXT id PK
        TEXT name
        INTEGER price_cents
    }
    toppings {
        TEXT id PK
        TEXT name
        INTEGER price_cents
    }
    orders {
        TEXT id PK
        TEXT status
        INTEGER total_cents
        TEXT created_at
    }
    order_items {
        INTEGER id PK
        TEXT order_id FK
        TEXT size_id FK
        TEXT crust_id FK
        INTEGER quantity
        INTEGER unit_price_cents
    }
    order_item_toppings {
        INTEGER order_item_id FK
        TEXT topping_id FK
    }
```

## Métodos principales

| Método | Qué hace |
|---|---|
| `pricePizza(menu, pizza)` | Valida tamaño, masa, ingredientes y cantidad; regresa el precio unitario y el subtotal |
| `priceOrder(menu, pizzas)` | Valida el pedido completo (1 a 10 pizzas) y suma los subtotales |
| `MenuRepository.getMenu()` | Lee tamaños, masas e ingredientes de la base |
| `OrderRepository.save(id, order)` | Guarda pedido, pizzas e ingredientes en **una sola transacción** |
| `OrderRepository.findById(id)` | Regresa el pedido con sus pizzas, o `null` si no existe (404) |
| `createApp(getRepositories, observabilidad)` | Crea la app de Hono con sus rutas; los repositorios y Sentry se **inyectan** |

## Pruebas

**43 pruebas** con Vitest: reglas del precio (`pricing.test.ts`), rutas, CORS y ganchos de Sentry (`app.test.ts`) y repositorios SQLite (`sqlite-repositories.test.ts`). Usan repositorios falsos o una base SQLite en memoria, así que no necesitan Cloudflare.
