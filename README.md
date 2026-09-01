# Quick start
```bash
touch .env
echo "TRAEFIK_ACME_EMAIL=your@email.root"
mkdir -p letsencrypt
touch letsencrypt/acme.json
chmod 600 letsencrypt/acme.json
docker compose up -d
```
