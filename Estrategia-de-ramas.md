# Estrategia de ramas

Usamos **GitHub Flow**: `main` siempre está lista para desplegarse y todo cambio entra por una rama corta y un Pull Request.

```mermaid
gitGraph
    commit id: "Initial commit"
    branch feature/3-menu
    checkout feature/3-menu
    commit id: "feat: GET /menu"
    commit id: "test: pruebas del menú"
    checkout main
    merge feature/3-menu id: "PR aprobado → dev → prod"
    branch feature/8-sentry
    checkout feature/8-sentry
    commit id: "feat: Sentry"
    checkout main
    merge feature/8-sentry id: "PR aprobado → dev → prod "
    branch fix/cors
    checkout fix/cors
    commit id: "fix: origen permitido"
    checkout main
    merge fix/cors id: "PR aprobado → dev → prod  "
```

## Ramas

| Rama | Para qué | Vida |
|---|---|---|
| `main` | Código que está (o va a estar) en dev y prod | Permanente, protegida |
| `feature/<num-issue>-descripcion` | Una funcionalidad de un issue (ej. `feature/8-sentry`) | Se borra después del merge |
| `fix/<descripcion>` | Corregir un error | Se borra después del merge |
| `docs/<descripcion>` | Solo documentación | Se borra después del merge |

No hay ramas `develop` ni `release`: el **ambiente dev** cumple ese papel. Cada merge a `main` se despliega primero en dev y solo pasa a prod con aprobación.

## Protección de `main` (ruleset `proteger-main`)

| Regla | pizzeria-api | pizzeria-web | pizzeria-infra |
|---|---|---|---|
| Prohibido hacer push directo: todo entra por PR | ✅ | ✅ | ✅ |
| Al menos **1 aprobación** antes del merge | ✅ | ✅ | ✅ |
| **Checks obligatorios** en verde | `Pruebas`, `Build` | `Build` | — |
| Prohibido borrar la rama | ✅ | ✅ | ✅ |
| Prohibido force push | ✅ | ✅ | ✅ |

Además, el ambiente **`prod`** de cada repo pide **aprobación** y tiene activado *Prevent self-review*: quien hizo el merge no puede aprobar su propio deploy a producción.

## Flujo de trabajo

1. Tomar un issue del [tablero](https://github.com/orgs/pizzeria-iteso/projects/1) y moverlo a **En progreso**.
2. Crear la rama desde `main` actualizada:
   ```bash
   git switch main
   git pull
   git switch -c feature/<num>-descripcion
   ```
3. Hacer commits pequeños con **Conventional Commits** en español.
4. `git push -u origin feature/<num>-descripcion` y abrir el PR:
   - Título en español; en la descripción, `Closes #<num>`.
   - Reviewer: el otro integrante. Ligar el PR al proyecto *Pizzería*.
   - Mover la tarjeta a **En revisión**.
5. Esperar los checks en verde y la aprobación.
6. **El autor hace el merge**. Luego el otro integrante aprueba el deploy a prod.
7. Verificar dev y prod y subir evidencia (capturas) como comentario en el PR.
8. Mover la tarjeta a **Terminado** y limpiar la rama:
   ```bash
   git switch main
   git pull
   git branch -d feature/<num>-descripcion
   ```

## Convenciones de commits

| Prefijo | Uso | Ejemplo |
|---|---|---|
| `feat:` | Funcionalidad nueva | `feat: endpoint POST /orders` |
| `fix:` | Corrección | `fix: CORS para el dominio de prod` |
| `test:` | Pruebas | `test: reglas de precio de la pizza` |
| `ci:` | Pipelines | `ci: deploy a prod con aprobación` |
| `docs:` | Documentación | `docs: diagrama de deployment en la Wiki` |
| `chore:` | Mantenimiento | `chore: actualizar dependencias` |

## Secretos

Ningún secreto va en el código, los commits ni la Wiki:

| Secreto | Dónde vive |
|---|---|
| `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID` | GitHub → Settings → Environments (`dev` y `prod`) |
| `DOCKERHUB_TOKEN` | GitHub → Settings → Secrets (`pizzeria-api`) |
| `SENTRY_DSN` | Secreto del Worker en Cloudflare (`wrangler secret put`) |
| Token de Terraform | Solo en la variable de ambiente de la terminal; nunca se guarda |
