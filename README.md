# Quick start
```bash
echo "TRAEFIK_ACME_EMAIL=you@email.com" > .env
mkdir -p letsencrypt
touch letsencrypt/acme.json
chmod 600 letsencrypt/acme.json
docker compose up -d
```
