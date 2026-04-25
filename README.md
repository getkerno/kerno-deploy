# kerno-deploy

Drop-in Docker Compose template for self-hosting [Kerno](https://getkerno.ai) — a private AI assistant. Pulls the engine image from `ghcr.io/getkerno/kerno:latest`. Configure everything through the in-app wizard at `/setup` after first boot.

## Quick start

```bash
mkdir kerno && cd kerno

curl -O https://raw.githubusercontent.com/getkerno/kerno-deploy/main/docker-compose.yml

docker compose pull
docker compose up -d

open http://localhost:3000/setup
```

You don't need a `.env` file. The wizard saves everything encrypted in the bundled Postgres. Edit `.env` only if you're running an external Postgres or behind a reverse proxy — see `.env.example` for the full list of optional overrides.

## What you get

- Engine + bundled Postgres (with `pgvector` for semantic memory) brought up together with a healthcheck.
- Two named volumes for state: `postgres_data` (config, conversations, vector memory, job queue) and `kerno_data` (encryption key, daily markdown context, ops metrics).
- Multi-arch image — runs natively on Apple Silicon and Intel/AMD.

## Updating

```bash
docker compose pull
docker compose up -d
```

Volumes persist across upgrades. Pin to a specific version (`ghcr.io/getkerno/kerno:1.2.0`) to opt out of `:latest` rolling updates.

## Full docs

Wizard walkthrough, every connector credential, reverse-proxy setup, external Postgres migration, troubleshooting:

→ **[getkerno.ai/docs](https://getkerno.ai/docs)**

## Files

| File | Purpose |
|---|---|
| `docker-compose.yml` | Engine + bundled Postgres. Curl this and run. |
| `.env.example` | All optional overrides documented. Copy to `.env` only if you need them. |

## Trial / licence

Get a 7-day free trial key at [getkerno.ai/trial](https://getkerno.ai/trial). Paste it into the wizard when prompted. Without a key, Kerno runs in trial mode — fully functional, just shows a small "Trial" banner.

## Support

- Email: [hello@getkerno.ai](mailto:hello@getkerno.ai)
- Reply to your trial email — goes straight to the founder.
