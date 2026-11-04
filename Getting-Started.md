# Getting Started

## Requirements

- Linux host (amd64 or arm64) with Docker Engine 24+ and the Compose plugin.
- A kernel that supports unprivileged user namespaces for provider sandboxes.
- A public or private address for the web app. Configure it as `MUSIZEER_PUBLIC_URL`.

Docker Desktop is suitable for trying Musizeer. Without working sandboxes, the host can start but providers will not run.

## Install

Download the Compose file, gateway seccomp profile, and environment template from the latest [release](https://github.com/sossiogll/musizeer/releases/latest). In an empty install directory:

```sh
BASE=https://github.com/sossiogll/musizeer/releases/latest/download
curl -fsSLO "$BASE/docker-compose.yaml"
curl -fsSLO "$BASE/musizeer-gateway.seccomp.json"
curl -fsSL "$BASE/env.example" -o .env
```

Generate the required secrets and add them to `.env`:

```sh
echo "POSTGRES_PASSWORD=$(openssl rand -hex 24)" >> .env
echo "MUSIZEER_AUTH_SECRET=$(openssl rand -hex 32)" >> .env
echo "MUSIZEER_CREDENTIALS_KEY=$(openssl rand -base64 32 | tr '+/' '-_')" >> .env
```

Keep `.env` private. Back up `MUSIZEER_CREDENTIALS_KEY` together with the database; without it encrypted provider credentials cannot be recovered.

Set `MUSIZEER_PUBLIC_URL` and, optionally, the bootstrap administrator variables in `.env`, then start the stack:

```sh
docker compose pull
docker compose up -d
docker compose ps
```

Wait for the API to become healthy, then open the configured public URL. See the [full deployment guide](https://github.com/sossiogll/musizeer/blob/master/docs/deployment.md) for AppArmor, seccomp, folders, upgrades, and troubleshooting.

## First configuration

1. Sign in with the bootstrap administrator, if configured.
2. In **Administration → Sources**, add a catalog and install the providers you need.
3. Configure providers and connect accounts in **Settings**.
4. Declare root folders and set the working folder and any provider library folders before requesting downloads.
5. Enable authentication in **Administration → System** when ready to create sign-in accounts.

New instances start in open mode with one owner and no sign-in. Read the [permissions guide](https://github.com/sossiogll/musizeer/blob/master/docs/permissions.md) before changing authentication settings.
