# sys-repotor-custom
we increased the limit of the users in the sys reptor, this repo is how we did that locally




Local fork of upstream `Syslifters/sysreptor` (`origin/main`).
Image built and run with **Podman**.

## What we changed

Only two source edits. Re-apply these after pulling upstream.

### 1. Community user limit: 3 → 5

File: `api/src/sysreptor/utils/license.py`

In `decode_and_validate_license`, the Community fallback currently returns `'users': 5` instead of `'users': 3`.

### 2. Node heap for the Docker frontend build

File: `Dockerfile`

```
ENV NODE_OPTIONS="--max-old-space-size=10240"
```

Upstream is `4096`. Raise it so `nuxt generate` does not OOM during `podman build`. Keep `--memory=12g` (or higher) on the build command to match.

Do **not** skip `npm run generate` in the `frontend` stage. That step produces `/app/packages/frontend/dist/`, which the later `COPY --from=frontend ...` needs.

## Image names

| Role | Tag |
|---|---|
| Built locally | `localhost/sysreptor-community-5users:v1.0` |
| Tagged for compose | `docker.io/syslifters/sysreptor:community-5users` |

Compose (`deploy/sysreptor/docker-compose.yml`) always pulls `syslifters/sysreptor:${SYSREPTOR_VERSION}`. We retag our image to that name and set `SYSREPTOR_VERSION=community-5users` in `deploy/.env`.

## Build

From repo root:

```bash
podman build \
  --memory=12g \
  -f Dockerfile \
  -t localhost/sysreptor-community-5users:v1.0 \
  .

podman tag localhost/sysreptor-community-5users:v1.0 \
  docker.io/syslifters/sysreptor:community-5users
```

If generate OOMs again, raise **both** `NODE_OPTIONS` and `--memory`. Do not comment out `npm run generate`.

## Run locally

One-time (already done on this machine):

- `deploy/app.env` from `app.env.example` — set `SECRET_KEY`
- `deploy/.env` from `.env.example` — set `SYSREPTOR_VERSION=community-5users`, `POSTGRES_PASSWORD`, `REDIS_PASSWORD`
- volumes: `sysreptor-db-data`, `sysreptor-app-data`

```bash
cd deploy
podman volume create sysreptor-db-data
podman volume create sysreptor-app-data
podman compose up -d --pull never
podman compose exec app python3 manage.py createsuperuser --username reptor
```

App: http://127.0.0.1:8000/

`--pull never` stops compose from replacing the custom image with Docker Hub `syslifters/sysreptor`.

Do not commit `deploy/.env` or `deploy/app.env` (gitignored). They hold secrets.

## Update from upstream, then rebuild

```bash
git fetch origin
git merge origin/main
```

Re-apply the two edits if the merge dropped them (user limit in `license.py`, `NODE_OPTIONS` in `Dockerfile`). Then rebuild, retag, and recreate the app container:

```bash
podman build --memory=12g -f Dockerfile -t localhost/sysreptor-community-5users:v1.0 .
podman tag localhost/sysreptor-community-5users:v1.0 docker.io/syslifters/sysreptor:community-5users
cd deploy && podman compose up -d --pull never
```

Bump the `:v1.0` tag if you want versioned images.

## Cloud

Not done yet. Next step is pushing `localhost/sysreptor-community-5users:v1.0` to a registry and pointing compose at that tag.
