# Matinee Quadlet units (systemd autostart)

Quadlet lets `systemd` manage the Matinee containers as services that start on boot and restart on failure. It is the supported alternative to `podman compose up -d` for production on Rocky Linux 10 with Podman 5.x.

The units are templates. The backend runs on embedded SQLite by default.

| Unit | Creates |
|------|---------|
| `matinee-backend.container` | Container `matinee-backend` from `docker.io/getmatinee/matinee-server:2.3.0`, port 8080, 75-second stop timeout, health check on `/api/health` |
| `matinee-frontend.container` | Container `matinee-frontend` from `docker.io/getmatinee/matinee-web:2.3.0`, port 3000. It requires the backend, so starting it starts the backend too |
| `matinee-data.volume` | Volume `matinee-data`, mounted at the backend's `/data` |
| `matinee.network` | Network `matinee`, shared by all Matinee containers |
| `matinee-db.container`, `matinee-db.volume` | Optional PostgreSQL container `matinee-db` on volume `matinee-db`, described under [Optional PostgreSQL](#optional-postgresql) |

## Rootless (recommended)

Prerequisites:

- A dedicated `matinee` user with lingering enabled (`sudo loginctl enable-linger matinee`), as set up in [DEPLOYMENT.md](https://github.com/getmatinee/matinee/blob/main/docs/DEPLOYMENT.md).
- A checkout of this repository.

Procedure, run as the `matinee` user from the `matinee-container` checkout:

1. Pull the images:

   ```bash
   podman pull docker.io/getmatinee/matinee-server:2.3.0 docker.io/getmatinee/matinee-web:2.3.0
   ```

2. Create the Quadlet directory:

   ```bash
   mkdir -p ~/.config/containers/systemd
   ```

3. Copy the default units. The `matinee-db` units stay out of a SQLite install:

   ```bash
   cp quadlet/matinee-backend.container quadlet/matinee-frontend.container quadlet/matinee-data.volume quadlet/matinee.network ~/.config/containers/systemd/
   ```

4. In `~/.config/containers/systemd/matinee-backend.container`, replace `/mnt/media` in the `Volume=/mnt/media:/media:ro` line with the absolute path of your media library.

5. In the same file, replace the `JWT_SECRET` placeholder with the output of `openssl rand -hex 32`. The backend refuses to start with the placeholder.

6. Restrict the file to your user, because it holds the secret:

   ```bash
   chmod 600 ~/.config/containers/systemd/matinee-backend.container
   ```

7. Optional: for NVIDIA NVENC, uncomment `AddDevice=nvidia.com/gpu=all`. For Intel Quick Sync or AMD VAAPI, uncomment the `AddDevice=/dev/dri/renderD128` and `GroupAdd=keep-groups` lines instead. [GPU.md](https://github.com/getmatinee/matinee/blob/main/docs/GPU.md) covers the host setup for both.

8. Optional: behind a reverse proxy, uncomment the `TRUSTED_PROXIES` line and set it to the `matinee` network, so the backend believes the proxy's `X-Forwarded-For`, `X-Forwarded-Host` and `X-Forwarded-Proto`. [Trusted proxies](https://github.com/getmatinee/matinee/blob/main/docs/DEPLOYMENT.md#trusted-proxies) explains why the published port must then be bound to 127.0.0.1 or firewalled to the proxy.

9. Generate the services:

   ```bash
   systemctl --user daemon-reload
   ```

10. Start the stack. The frontend pulls in the backend through `Requires=`:

    ```bash
    systemctl --user start matinee-frontend.service
    ```

Verification:

```bash
systemctl --user status matinee-backend.service
journalctl --user -u matinee-backend.service -f
```

With lingering on, the services start automatically at boot. Quadlet generates and enables them from their `WantedBy=default.target` line on `daemon-reload`, so `systemctl enable` is not needed.

### Optional PostgreSQL

The default install stores its data in an embedded SQLite database on the `matinee-data` volume. `matinee-db.container` runs `docker.io/postgres:18-alpine` as container `matinee-db` on the `matinee-db` volume and the shared `matinee` network.

Switching the backend and rotating the password are described in [DEPLOYMENT.md chapter 8](https://github.com/getmatinee/matinee/blob/main/docs/DEPLOYMENT.md#8-optional-postgresql). Moving existing data and rolling it back follow [migrate-db: moving between the backends](https://github.com/getmatinee/matinee/blob/main/docs/DATABASE.md#migrate-db-moving-between-the-backends), which lists the Quadlet commands for every step. The Quadlet specifics they rely on:

- Install the units with `cp quadlet/matinee-db.container quadlet/matinee-db.volume ~/.config/containers/systemd/`, set a real `POSTGRES_PASSWORD` in `matinee-db.container` before the first start, and `chmod 600` it, because it embeds the password.
- In `matinee-backend.container`, uncomment the `Requires=` and `After=matinee-db.service` lines and swap the active `DATABASE_URL` line for the commented `postgres://` variant next to it, with the same password. Then run `systemctl --user daemon-reload`.
- The one-off migration container for this deployment is `podman run --rm --network matinee -v matinee-data:/data docker.io/getmatinee/matinee-server:2.3.0 ./main migrate-db --from ... --to ...`, with `matinee-db` as the database host in the postgres URL. It starts without the unit's environment, so it needs both flags. Stop `matinee-backend.service` first.
- Verify any backend switch with `podman logs matinee-backend | grep 'Database:'`.

## Rootful

Copy the units to `/etc/containers/systemd/` and use `systemctl` without `--user`. Rootless is preferred. See [DEPLOYMENT.md](https://github.com/getmatinee/matinee/blob/main/docs/DEPLOYMENT.md#rootless-vs-rootful-containers) for the tradeoffs.

## Notes

- `matinee-data.volume` holds everything the backend writes under `/data`: the SQLite database, the HLS, metadata and download caches, branding, plugins and the CUDA cache. Podman creates it owned by the container's uid 1000, so the host needs no `chown`.
- NVIDIA CDI needs the spec on the host: `sudo nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml`. Run it again after every driver upgrade.
- To run another release or images built from source, change the `Image=` lines. `podman compose -f docker-compose.prod.yml -f docker-compose.build.yml build` tags source builds as `localhost/matinee-backend:latest` and `localhost/matinee-frontend:latest`.
