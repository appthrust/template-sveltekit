# SvelteKit + PostgreSQL

AppThrust application template. The container listens on port 3000.

## Local Docker check

```bash
docker build -t template-sveltekit:local .
docker run --rm -p 3000:3000 template-sveltekit:local
```

## Health check

`GET /healthz` returns `200 ok` (`text/plain`) without authentication or a database.
It remains available when `DATABASE_URL` is unset for the deployment smoke check.
