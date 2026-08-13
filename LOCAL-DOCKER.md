# Local Docker development stack

This wrapper uses OpenWork's maintained Den Docker stack at
`packaging/docker/docker-compose.den-dev.yml`. It runs MySQL, Den API, and Den
web with the local stub worker provisioner; it does not use external services.

## Start

```bash
cd /Users/ddai2/Desktop/openwork/openwork-repo
docker compose up --build --wait
```

Open the web application at http://localhost:3005. The API health endpoint is
http://localhost:8788/health. MySQL is exposed only for local development at
`mysql://root:password@127.0.0.1:3306/openwork_den`; this password is the
official development-stack default and must never be used outside local Docker.

## Stop and reset

```bash
docker compose down       # preserve the local database volume
docker compose down -v    # remove the local database volume
```

`./.env` contains locally generated secrets and is ignored by Git. Regenerate
them with `openssl rand -base64 48` if needed. Use `.env.example` as the
shareable configuration template.
