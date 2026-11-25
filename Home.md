# 🍕 Pizzería — Proyecto final

Proyecto final de **Infraestructura para el Desarrollo Continuo** (ITESO).

Aplicación web donde el cliente **arma su pizza** (tamaño, masa e ingredientes), ve el **precio en tiempo real**, envía su pedido y consulta su **estado**. Detrás hay un flujo completo de entrega continua: pull requests con revisión, pruebas automáticas, despliegue a **dev**, aprobación y despliegue a **prod**, monitoreo con **Sentry** e infraestructura como código con **Terraform**.

## Pruébala

| Ambiente | Página | API |
|---|---|---|
| **Producción** | https://pizzeria-web-prod.pages.dev | https://pizzeria-api-prod.jonathan-arranaga.workers.dev/health |
| **Desarrollo** | https://pizzeria-web-dev.pages.dev | https://pizzeria-api-dev.jonathan-arranaga.workers.dev/health |

## Contenido

1. [Descripción del proyecto](Descripcion-del-proyecto)
2. [Stack tecnológico](Stack-tecnologico)
3. [Componentes y diagrama de clases](Componentes-y-diagrama-de-clases)
4. [Diagrama de infraestructura](Diagrama-de-infraestructura)
5. [Diagrama de deployment](Diagrama-de-deployment)
6. [Estrategia de ramas](Estrategia-de-ramas)
7. [Cómo correr el proyecto](Como-correr-el-proyecto)

## Repositorios

| Repo | Contenido |
|---|---|
| [pizzeria-api](https://github.com/pizzeria-iteso/pizzeria-api) | Backend: TypeScript + Hono en Cloudflare Workers, base D1, Docker y Sentry |
| [pizzeria-web](https://github.com/pizzeria-iteso/pizzeria-web) | Frontend: Vite + JavaScript en Cloudflare Pages |
| [pizzeria-infra](https://github.com/pizzeria-iteso/pizzeria-infra) | Terraform y esta Wiki |

## Backlog

[Tablero del proyecto](https://github.com/orgs/pizzeria-iteso/projects/1): un issue por tarea, con su checklist, ligado a su pull request.

## Equipo

- **Jonathan Arrañaga** ([@Jonymacarroni](https://github.com/Jonymacarroni))
- **Jesús Vargas** ([@PachVsus](https://github.com/PachVsus))
