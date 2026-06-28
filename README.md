# next-please — deploy

Full-stack orchestration for the **next-please** medical-queue project. One
`docker compose` brings up the database, the Spring backend, and the Next.js
frontend together.

| Service | Image / build | Host port |
|---------|---------------|-----------|
| `postgres` | `postgres:latest` | — (internal only) |
| `app` | built from `../next-please-backend` | `8080` |
| `frontend` | built from `../next-please-frontend` | `3000` |

## Layout

Build contexts use relative paths, so the three repos must be checked out as
siblings under one parent directory:

```
<parent>/
  next-please-backend
  next-please-frontend
  next-please-deploy     <- this repo
```

## Run

```bash
docker compose up --build
```

- Frontend: <http://localhost:3000>
- Backend:  <http://localhost:8080>

Stop and remove containers:

```bash
docker compose down
```

## Notes

- **`NEXT_PUBLIC_API_BASE_URL`** is baked into the frontend at build time and
  resolved by the *browser*, so it points at `http://localhost:8080` (the
  backend's published host port) — not the `app` service name, which the browser
  can't resolve. Change it in `compose.yaml` only if the backend is
  published on a different host/port.
- `app` waits for `postgres` to pass its healthcheck before starting; `frontend`
  starts after `app` (ordering only — the actual API call is browser→host).
- Backend schema is `SPRING_JPA_HIBERNATE_DDL_AUTO=validate`, so the database
  must already match the entity schema (the backend doesn't create it here).
