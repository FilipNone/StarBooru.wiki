StarBooru is one server and a PostgreSQL database. The server also serves the web app, so once it runs, you can use it from a browser.

## Docker

You need Docker with Compose. The first start downloads the ready-made image, so nothing is compiled on your machine.

```sh
git clone https://github.com/FilipNone/StarBooru.git
cd StarBooru
cp .env.example .env
```

Open `.env` and fill in the two secrets. Generate each one with the command shown:

```sh
openssl rand -hex 24   # POSTGRES_PASSWORD
openssl rand -hex 32   # STARBOORU_SECRET
```

Then start it:

```sh
docker compose -f docker-compose.yml -f docker-compose.local.yml up -d
```

Open http://localhost:8080 and choose *Create account*. The first account becomes the admin, and registration then closes unless you set `STARBOORU_ALLOW_REGISTRATION=true`.

To use another port, set `STARBOORU_PORT` in `.env`.

## Dokploy

1. In your project, choose *Create Service › Compose*. Set *Provider* to the Git repository and *Compose Path* to `./docker-compose.yml`.
2. In the *Environment* tab, paste `.env.example` and fill in the two secrets as above.
3. In the *Domains* tab, add your domain for service **`starbooru`**, port **`8080`**, with HTTPS. Don't publish host ports.
4. Deploy, open your domain and create the first account.
5. In *Volume Backups*, back up the `media` volume. See [Backups](Backups).

## Behind another reverse proxy

Point it at port 8080 of the `starbooru` service, and keep these in mind:

- **Upload size:** the server allows 512 MiB by default (`STARBOORU_MAX_UPLOAD_MB`). The apps send big files in 2 MiB pieces, so your proxy's limit on request size doesn't get in their way, Cloudflare's 100 MB included.
- **Cloudflare:** turn off *Speed › Protocol Optimization › HTTP/3 (with QUIC)*. Uploads over HTTP/3 through Cloudflare were measured at 80 to 220 KB/s, against about 20 MB/s without it on the same connection.
- **Client addresses:** `docker-compose.yml` sets `STARBOORU_TRUST_PROXY=true`, which is right only if your proxy sets `X-Forwarded-For`. Sign-in limits rely on it.

## Server package

[Releases](https://github.com/FilipNone/StarBooru/releases) has the server for 64-bit Linux, with the web app inside. It runs on Ubuntu 22.04 or anything newer. You need PostgreSQL 13 or newer and the `ca-certificates` package, which most systems already have and without which importing from web addresses stays off.

```sh
tar -xzf starbooru-server-*-linux-x86_64.tar.gz
cd starbooru-server-*-linux-x86_64

export DATABASE_URL=postgres://starbooru:password@127.0.0.1:5432/starbooru
export STARBOORU_SECRET=at-least-32-characters-kept-the-same
export STARBOORU_DATA_DIR=/var/lib/starbooru
STARBOORU_WEB_DIR=$PWD/web ./starbooru-server
```

Open http://localhost:8080 and create an account: the first one becomes admin. The other settings and the optional tools are the same as [without Docker](#without-docker).

The package doesn't include the built-in AI models. To use them, install with [Docker](#docker). AI through an API works either way.

## Without Docker

You need PostgreSQL 13 or newer, Rust 1.88 or newer, and the Dioxus CLI:

```sh
rustup target add wasm32-unknown-unknown
cargo install dioxus-cli@0.7.10 --locked

cargo build --release -p starbooru-server
dx bundle --web --release -p starbooru-app --out-dir dist
./target/release/starbooru-server precompress dist/public

export DATABASE_URL=postgres://starbooru:password@127.0.0.1:5432/starbooru
export STARBOORU_SECRET=at-least-32-characters-kept-the-same
export STARBOORU_DATA_DIR=/var/lib/starbooru
STARBOORU_WEB_DIR=$PWD/dist/public ./target/release/starbooru-server
```

The database user must be able to add the `pg_trgm` extension, which on PostgreSQL 13 and newer means owning the database. Migrations run by themselves at startup.

The `precompress` line is optional. It writes a compressed copy beside each file of the web app, and the server sends those as they are, which makes the first visit a smaller download. Without them the server compresses each file as it sends it. The Docker image and the server package already have them.

These are optional. Each feature turns itself off or falls back if its tool is missing:

| Tool | For |
|---|---|
| `ffmpeg`, `ffprobe` | Thumbnails for video, AVIF and JPEG XL, and trimming videos |
| `tesseract` | Reading text in images |
| `pg_dump` | Database backups, at least as new as the database |

## Graphics cards

The default image runs AI models on the processor. To use a card, add its override file. Both are x86-64 only:

```sh
# NVIDIA (CUDA): needs the NVIDIA Container Toolkit; adds about 3 GB
docker compose -f docker-compose.yml -f docker-compose.nvidia.yml up -d

# AMD, Intel, or NVIDIA through Vulkan
docker compose -f docker-compose.yml -f docker-compose.gpu.yml up -d
```

This matters only for [AI features](AI-features), and StarBooru falls back to the processor if the card can't be used.

## Updating

Run the same `docker compose … up -d` command again, or redeploy on Dokploy: both download the newest release. To stay on one version, set `STARBOORU_VERSION` in `.env` (for example `0.1.0-beta.1`). Migrations run at startup, and the layout of your media doesn't change. [Back up](Backups) first when the release notes mention a migration.

## All settings

Every environment variable is in [docs/deployment.md](https://github.com/FilipNone/StarBooru/blob/main/docs/deployment.md#configuration). Admins can change several of them from inside the app: see [Administration](Administration).
