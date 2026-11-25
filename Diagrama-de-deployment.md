# Diagrama de deployment

Cada repo tiene su pipeline en **GitHub Actions**. Un cambio sigue siempre el mismo camino: **PR → revisión → merge → dev → aprobación → prod**.

## Flujo general

```mermaid
flowchart LR
    dev1(["👩‍💻 Rama<br/>feature/…"]) --> pr["Pull Request<br/>a main"]
    pr --> checks{"Checks<br/>Pruebas · Build"}
    checks -- "❌ fallan" --> dev1
    checks -- "✅ pasan" --> review{"Aprobación<br/>del otro integrante"}
    review -- "cambios" --> dev1
    review -- "✅ aprobado" --> merge["Merge a main"]
    merge --> ddev["Deploy a dev<br/>automático"]
    ddev --> verif["Verificación<br/>/health o página"]
    verif --> aprob{"Aprobación<br/>ambiente prod"}
    aprob -- "✅" --> dprod["Deploy a prod"]
    dprod --> verif2["Verificación<br/>prod"]
```

## Pipeline de la API (`pizzeria-api/.github/workflows/api.yml`)

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Desarrollador
    participant GH as GitHub
    participant GA as GitHub Actions
    participant CF as Cloudflare
    actor Rev as Reviewer

    Dev->>GH: Abre PR a main
    GH->>GA: pull_request
    par Pruebas
        GA->>GA: vitest + reporte JUnit<br/>(tabla en el resumen y artefacto)
    and Build
        GA->>GA: wrangler deploy --dry-run<br/>(artefacto worker)
    end
    GA-->>GH: Checks en verde
    Rev->>GH: Aprueba el PR
    Dev->>GH: Merge a main
    GH->>GA: push a main
    GA->>GA: Pruebas y Build otra vez
    GA->>CF: Migraciones D1 dev
    GA->>CF: wrangler deploy --env dev<br/>VERSION = SHA corto
    GA->>CF: curl /health (dev)
    GA-->>Rev: Espera aprobación (ambiente prod)
    Rev->>GA: Approve and deploy
    GA->>CF: Migraciones D1 prod
    GA->>CF: wrangler deploy --env prod
    GA->>CF: curl /health (prod)
```

| Job | Cuándo corre | Qué hace |
|---|---|---|
| **Pruebas** | PR y push a main | 43 pruebas con Vitest. Publica una tabla en el resumen y el artefacto `reporte-pruebas` |
| **Build** | PR y push a main | Empaqueta el Worker sin publicarlo (`--dry-run`). Artefacto `worker` |
| **Deploy a dev** | Solo push a main | Migraciones D1 → deploy → comprueba `/health` |
| **Deploy a prod** | Después de dev, **con aprobación** | Lo mismo en prod |

`docker.yml` corre en paralelo: en un PR solo **construye** la imagen; en main la **publica** en Docker Hub con las etiquetas `<sha corto>` y `latest`.

## Pipeline del frontend (`pizzeria-web/.github/workflows/web.yml`)

```mermaid
flowchart LR
    b["Build<br/>(PR y main)"] --> d1["Deploy a dev<br/>VITE_API_URL = API dev"]
    d1 --> c1["curl a la página<br/>busca 'Arma tu pizza'"]
    c1 --> a{"Aprobación<br/>prod"}
    a --> d2["Deploy a prod<br/>VITE_API_URL = API prod"]
    d2 --> c2["curl a la página<br/>prod"]
```

El frontend se **compila una vez por ambiente**, porque Vite mete la dirección de la API dentro del código al compilar.

## Seguir un cambio de dev a prod

Los dos pipelines usan los **primeros 7 caracteres del commit** como versión:

- API: `GET /health` → `{"status":"ok","environment":"prod","version":"0c9322f"}`
- Frontend: el pie de página dice `Versión d1ac8be · prod`
- Sentry: cada error y traza lleva el `environment` y el `release`

Así se puede comprobar que **el mismo commit** que se probó en dev es el que llegó a prod.

## Reglas de los ambientes

| Ambiente | Aprobación | Quién puede aprobar | Desde qué rama |
|---|---|---|---|
| `dev` | No | — | `main` |
| `prod` | **Sí** | Jonathan o Jesús, **pero no quien hizo el merge** (*Prevent self-review*) | Solo `main` |
