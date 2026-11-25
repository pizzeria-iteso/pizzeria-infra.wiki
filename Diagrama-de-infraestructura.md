# Diagrama de infraestructura

Todo corre en **Cloudflare** (cuenta *Jonathan Arrañaga*). Hay **dos ambientes iguales y separados**: `dev` y `prod`. Cada uno tiene su página, su API y su base de datos.

```mermaid
flowchart TB
    cliente(["👤 Cliente<br/>navegador"])

    subgraph cf["☁️ Cloudflare"]
        direction TB
        subgraph prod["Ambiente prod"]
            webprod["Cloudflare Pages<br/>pizzeria-web-prod"]
            apiprod["Cloudflare Worker<br/>pizzeria-api-prod"]
            dbprod[("D1<br/>pizzeria-db-prod")]
            webprod -. "fetch (CORS)" .-> apiprod
            apiprod --> dbprod
        end
        subgraph dev["Ambiente dev"]
            webdev["Cloudflare Pages<br/>pizzeria-web-dev"]
            apidev["Cloudflare Worker<br/>pizzeria-api-dev"]
            dbdev[("D1<br/>pizzeria-db-dev")]
            webdev -. "fetch (CORS)" .-> apidev
            apidev --> dbdev
        end
        metricas["Workers Metrics y Observability<br/>requests · CPU · memoria · logs"]
    end

    sentry["🔭 Sentry<br/>trazas · errores · mensajes"]
    dockerhub["🐳 Docker Hub<br/>pachvsus/pizzeria-api"]
    contenedor["Contenedor Docker<br/>Node + SQLite"]

    cliente -- HTTPS --> webprod
    cliente -- HTTPS --> webdev
    apiprod -. métricas .-> metricas
    apidev -. métricas .-> metricas
    apiprod -. "SDK (ambiente y versión)" .-> sentry
    apidev -. "SDK (ambiente y versión)" .-> sentry
    dockerhub -- "docker run" --> contenedor
```

## Recursos

| Recurso | dev | prod | Quién lo crea |
|---|---|---|---|
| Frontend (Pages) | https://pizzeria-web-dev.pages.dev | https://pizzeria-web-prod.pages.dev | **Terraform** (proyecto) y pipeline (archivos) |
| API (Worker) | https://pizzeria-api-dev.jonathan-arranaga.workers.dev | https://pizzeria-api-prod.jonathan-arranaga.workers.dev | Pipeline (`wrangler deploy`) |
| Base de datos (D1) | `pizzeria-db-dev` | `pizzeria-db-prod` | **Terraform** (base) y pipeline (migraciones) |
| Imagen Docker | — | `pachvsus/pizzeria-api:<sha>` y `latest` | Pipeline `docker.yml` |
| APM | Sentry, `environment = dev` | Sentry, `environment = prod` | SDK en el Worker |

## Cómo se separan los ambientes

- **Bases de datos distintas**: un pedido de prueba en dev nunca llega a prod.
- **CORS**: la API de prod solo acepta peticiones de `pizzeria-web-prod.pages.dev`; la de dev acepta las de `pizzeria-web-dev.pages.dev` y `localhost:5173`.
- **Configuración por ambiente**: en `wrangler.jsonc` (`env.dev` y `env.prod`) para la API, y con variables de build (`VITE_API_URL`, `VITE_AMBIENTE`) para el frontend.
- **Secretos**: el token de Cloudflare y el de Docker Hub están en *GitHub → Environments*; el DSN de Sentry es un **secreto del Worker**. Ninguno está en el código.

## Infraestructura como código

El repo [`pizzeria-infra`](https://github.com/pizzeria-iteso/pizzeria-infra) describe con **Terraform** las 2 bases D1 y los 2 proyectos de Pages (`for_each` sobre `dev` y `prod`).

- Los recursos ya existían, así que se **importaron** con bloques `import`. Por eso el plan dice `4 to import, 0 to add, 0 to change, 0 to destroy`.
- Todos los recursos tienen `prevent_destroy = true`.
- El Worker lo publica el pipeline, no Terraform. Así cada merge despliega el código nuevo sin tocar la infraestructura.
