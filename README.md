# Traefik Stack

1. Create a local env file and set the Let's Encrypt email:

```bash
cp .env.example .env
```

2. Create the ACME storage file with restrictive permissions:

```bash
mkdir -p letsencrypt
touch letsencrypt/acme.json
chmod 600 letsencrypt/acme.json
```

3. Start Traefik before the application stack:

```bash
docker compose up -d
```

The Rails app in `/home/nagraver/ruby-web-portal` joins the shared Docker
network `proxy` and is routed at `https://ruby-web-portal.aethos.site`.
