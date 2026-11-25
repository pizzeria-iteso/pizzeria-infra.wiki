# Cómo correr el proyecto

## Requisitos

- **Node.js 24 o más reciente** y npm
- **Git**
- *(Opcional)* **Docker**, para correr la API en un contenedor
- *(Opcional)* **Terraform 1.17**, para la infraestructura

## 1. API en tu compu (Wrangler + D1 local)

```bash
git clone https://github.com/pizzeria-iteso/pizzeria-api.git
cd pizzeria-api
npm ci
```

Crear las tablas y el menú en la base **local** (no toca Cloudflare):

```bash
npx wrangler d1 migrations apply pizzeria-db-dev --local
```

Levantar la API:

```bash
npm run dev
```

Probarla en otra terminal:

```bash
curl http://localhost:8787/health
```

```bash
curl http://localhost:8787/menu
```

## 2. Pruebas unitarias

```bash
npm test
```

Deben pasar las **43 pruebas**. No necesitan Cloudflare ni internet.

## 3. API con Docker (Node + SQLite)

Desde la carpeta `pizzeria-api`:

```bash
docker compose up --build
```

```bash
curl http://127.0.0.1:8787/health
```

O usar directo la imagen publicada:

```bash
docker run --rm -p 8787:8787 pachvsus/pizzeria-api:latest
```

La base SQLite se guarda en el volumen `datos`. Para borrarla: `docker compose down -v`.

## 4. Frontend

Con la API corriendo en `localhost:8787`:

```bash
git clone https://github.com/pizzeria-iteso/pizzeria-web.git
cd pizzeria-web
npm ci
npm run dev
```

Abrir http://localhost:5173. Para usar otra API, copiar `.env.example` como `.env.local` y cambiar `VITE_API_URL`.

## 5. Desplegar

**No se despliega a mano.** Se hace merge a `main` con un PR aprobado, y el pipeline publica en dev y, después de la aprobación, en prod. Ver [Diagrama de deployment](Diagrama-de-deployment).

## 6. Infraestructura (Terraform)

```bash
git clone https://github.com/pizzeria-iteso/pizzeria-infra.git
cd pizzeria-infra
export CLOUDFLARE_API_TOKEN="<token con permisos de D1 y Pages>"
terraform init
terraform plan
```

- El token **solo** va en la variable de ambiente. Nunca en un archivo ni en un commit.
- El *state* de Terraform se queda en la compu de quien lo aplicó y **no** se sube al repo.
- Nunca usar `terraform destroy`. Si un plan dice `destroy` o `replace`, **no** se aplica.

## Endpoints de la API

| Método | Ruta | Respuesta |
|---|---|---|
| `GET` | `/health` | `{ status, environment, version }` |
| `GET` | `/menu` | Tamaños, masas e ingredientes con precio en centavos |
| `POST` | `/orders` | `201` con el pedido y el total calculado; `400` si la pizza no es válida |
| `GET` | `/orders/:id` | El pedido con su estado; `404` si no existe |

Ejemplo de pedido:

```bash
curl -X POST http://localhost:8787/orders -H "Content-Type: application/json" -d '{"pizzas":[{"sizeId":"mediana","crustId":"tradicional","toppingIds":["pepperoni","champinones"],"quantity":1}]}'
```
