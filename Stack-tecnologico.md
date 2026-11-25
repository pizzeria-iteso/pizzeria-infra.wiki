# Stack tecnológico

Todo el proyecto usa **GitHub** (código, backlog, Wiki y CI/CD) y **Cloudflare** (nube). No se usa Azure.

| Capa | Tecnología | Para qué | Por qué la elegimos |
|---|---|---|---|
| **Backend** | TypeScript + [Hono](https://hono.dev) | API REST | Hono es ligero y corre igual en Cloudflare Workers y en Node |
| **Ejecución del backend** | Cloudflare Workers | Correr la API sin servidores | Despliega en segundos, escala solo y el portal muestra CPU, memoria y requests |
| **Base de datos** | Cloudflare D1 (SQLite) | Menú y pedidos, una base por ambiente | Serverless, con migraciones en Wrangler |
| **Pruebas** | Vitest | Pruebas unitarias del dominio y de las rutas | Rápido, compatible con TypeScript; reporte JUnit en el pipeline |
| **Frontend** | Vite + JavaScript (sin framework) | Pantallas “Arma tu pizza”, confirmación y estado | Una sola página con formularios: no hacía falta React |
| **Hosting del frontend** | Cloudflare Pages | Publicar la página por ambiente | Archivos estáticos en la red de Cloudflare |
| **CI/CD** | GitHub Actions | Pruebas, build y despliegue a dev y prod | Integrado con los PRs, ambientes y aprobaciones de GitHub |
| **Ambientes y aprobaciones** | GitHub Environments (`dev`, `prod`) | Secretos por ambiente y aprobación de prod | Required reviewers y *Prevent self-review* |
| **Contenedores** | Docker + Docker Hub | La API en Node con SQLite | Correr la API en cualquier lado; imagen etiquetada por commit |
| **APM** | Sentry | Trazas, errores y mensajes por ambiente y versión | SDK oficial para Cloudflare y Hono |
| **Métricas** | Cloudflare (Workers Metrics y Observability) | CPU, memoria, requests y logs | Incluido en la plataforma |
| **Infraestructura como código** | Terraform + provider de Cloudflare | Bases D1 y proyectos de Pages | Recursos versionados y revisados como el código |
| **Herramienta de Cloudflare** | Wrangler | Desarrollo local, migraciones y deploy | CLI oficial |
| **Backlog** | GitHub Projects | Tablero con issues | Ligado a los repos y PRs |

## Versiones principales

| Herramienta | Versión |
|---|---|
| Node.js | LTS (`lts/*` en el pipeline) |
| Wrangler | 4.x |
| Vite | 8.x |
| Terraform | 1.17 |
| Provider de Cloudflare | 5.29 |
| Imagen base de Docker | `node:24-alpine` |

## Decisiones importantes

- **Worker + D1 en lugar de contenedores en la nube.** Antes de decidir, publicamos un Worker de prueba y comprobamos que el portal de Cloudflare sí muestra **requests, CPU y memoria**. Así no hizo falta Cloudflare Containers ni un plan de pago.
- **Precios en centavos** (16900 = $169.00), para evitar errores de redondeo.
- **Patrón repositorio** en la API: la misma lógica funciona con D1 (Workers) o con SQLite (Docker/Node), y en las pruebas con repositorios falsos.
- **El total lo calcula la API**: el frontend solo manda las elecciones del cliente.
- **Terraform crea los recursos; el pipeline publica el código.**
