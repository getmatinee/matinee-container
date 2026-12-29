# matinee-container

Container deployment for [Matinee](https://github.com/getmatinee/matinee), the self-hosted media server. This repository carries the Compose files and the Podman Quadlet units for autostart. Podman (rootless) is the recommended engine and Docker uses the same files.

| File | Use |
|------|-----|
| `docker-compose.yml` | Quick local run. Named volumes, media mounted read-only from `MEDIA_HOST_PATH` or `./media` when it is unset. |
| `docker-compose.prod.yml` | Production. Named volumes, media mounted read-only from `MEDIA_HOST_PATH`, which it requires, and health checks on both services. |
| `docker-compose.postgres.yml` | Overlay that switches either stack to PostgreSQL. Set `POSTGRES_PASSWORD` in `.env` first. Generate it with `openssl rand -hex 32` for a fresh volume or enter the existing role password for a retained volume. |
| `quadlet/` | Podman Quadlet units for systemd autostart. |

Both Compose files refuse to start without `JWT_SECRET` in `.env`, and the backend itself refuses a secret shorter than 32 bytes or a placeholder value.

On SIGTERM the backend drains its HTTP connections, flushes its buffered play history, stops running scans, background work, plugins and transcodes, each within a fixed budget, and closes the database. The supplied Compose files and the Quadlet unit give it 75 seconds for this. When you stop the backend container by hand, pass the same budget, for example `podman stop --timeout 75 matinee_backend`, because podman-compose applies `stop_grace_period` only to its own `stop`, `restart` and `down` commands and a plain `podman stop` waits 10 seconds.

The deployment guides live in the matinee repository: [DEPLOYMENT.md](https://github.com/getmatinee/matinee/blob/main/docs/DEPLOYMENT.md) for production on Rocky Linux 10, [DOCKER.md](https://github.com/getmatinee/matinee/blob/main/docs/DOCKER.md) for everyday usage and env vars, and [GPU.md](https://github.com/getmatinee/matinee/blob/main/docs/GPU.md) for NVIDIA, Intel Quick Sync and VAAPI hardware transcoding.

## Quick start

Prerequisites:

- Git.
- Podman with podman-compose, or Docker with Docker Compose.

Procedure:

1. Clone this repository:

   ```bash
   git clone https://github.com/getmatinee/matinee-container.git
   cd matinee-container
   ```

2. Create `.env` from the template:

   ```bash
   cp .env.example .env
   ```

3. Generate the signing secret:

   ```bash
   sed -i "s|^JWT_SECRET=.*|JWT_SECRET=$(openssl rand -hex 32)|" .env
   ```

4. Set `MEDIA_HOST_PATH` in `.env` to the absolute path of your media library.

5. Pull the images and start the stack:

   ```bash
   podman compose -f docker-compose.prod.yml up -d
   ```

Docker users run the same commands with `docker compose`. The web interface answers on `http://<host>:3000`, and the first visit shows the form that creates the admin account.

## Images

| Image | Published as |
|-------|--------------|
| Server, with the patched FFmpeg | `docker.io/getmatinee/matinee-server`, `ghcr.io/getmatinee/matinee-server` |
| Web interface | `docker.io/getmatinee/matinee-web`, `ghcr.io/getmatinee/matinee-web` |
| Patched FFmpeg alone | `docker.io/getmatinee/matinee-ffmpeg`, `ghcr.io/getmatinee/matinee-ffmpeg` |

Every image is built for amd64 and arm64 and tagged with its release, with the release and the build date such as `2.3.0-20261207`, and with `latest`. The server and web images built from `main` between two releases carry the tag `edge` and are meant for testing. The images are rebuilt every Monday from the newest release, which moves the release tag and `latest` to an image with the current packages of its base. The Compose files pull the release `MATINEE_VERSION` in `.env` names, `2.3.0` by default.

To build the server and web images from source instead:

1. Clone the server and web repositories beside this one:

   ```bash
   git clone https://github.com/getmatinee/matinee-server.git ../matinee-server
   git clone https://github.com/getmatinee/matinee-web.git ../matinee-web
   ```

2. Build and start the stack with the build overlay:

   ```bash
   podman compose -f docker-compose.prod.yml -f docker-compose.build.yml up -d --build
   ```

The backend build copies ffmpeg and ffprobe from `docker.io/getmatinee/matinee-ffmpeg:9.0.3` unless `FFMPEG_IMAGE` in `.env` names another image. To build with a locally built FFmpeg image:

1. Clone the FFmpeg recipe beside the other checkouts:

   ```bash
   git clone https://github.com/getmatinee/matinee-ffmpeg.git ../matinee-ffmpeg
   ```

2. Build its image:

   ```bash
   podman build -t localhost/matinee-ffmpeg:local -f ../matinee-ffmpeg/Containerfile ../matinee-ffmpeg
   ```

3. Point the backend build at it:

   ```bash
   echo "FFMPEG_IMAGE=localhost/matinee-ffmpeg:local" >> .env
   ```

4. Rebuild the backend image:

   ```bash
   podman compose -f docker-compose.prod.yml -f docker-compose.build.yml build backend
   ```

Rootless Podman keeps a separate image store per user. Build the FFmpeg image as the same user that runs Compose, or the backend build fails trying to pull `localhost/matinee-ffmpeg:local` from a registry.

## Quadlet

The units in `quadlet/` run the published `matinee-server` and `matinee-web` images as systemd services under rootless Podman. See [quadlet/README.md](quadlet/README.md) and [DEPLOYMENT.md](https://github.com/getmatinee/matinee/blob/main/docs/DEPLOYMENT.md).

## Support the project

Matinee is free software under the AGPL. You can support its maintenance through [GitHub Sponsors](https://github.com/sponsors/getmatinee) or [Ko-fi](https://ko-fi.com/matinee). Building the apps from source is free of charge. The phone and tablet apps cost CHF 3 once in the Apple App Store and on Google Play, and the TV app is free of charge. See [Support the project](https://github.com/getmatinee/matinee#support-the-project).

## License

AGPL-3.0-or-later, like Matinee itself.
