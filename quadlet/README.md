# Matinee Quadlet units (systemd autostart)

Quadlet lets `systemd` manage the Matinee containers as services that start on boot and restart on failure. It is the supported alternative to `podman compose up -d` for production on Rocky Linux 10 with Podman 5.x.

The units are templates that you link and do not edit. Your own values go into drop-in files, so an update of the checkout never conflicts with them. The backend runs on embedded SQLite by default.

| Unit | Creates |
|------|---------|
| `matinee-backend.container` | Container `matinee-backend` from `docker.io/getmatinee/matinee-server:2.3.0`, port 8080, 75-second stop timeout, health check on `/api/health` |
| `matinee-frontend.container` | Container `matinee-frontend` from `docker.io/getmatinee/matinee-web:2.3.0`, port 3000. It requires the backend, so starting it starts the backend too |
| `matinee-data.volume` | Volume `matinee-data`, mounted at the backend's `/data` |
| `matinee.network` | Network `matinee` with the subnet `10.89.100.0/24`, shared by all Matinee containers |
| `matinee-db.container`, `matinee-db.volume` | Optional PostgreSQL container `matinee-db` on volume `matinee-db`, described under [Optional PostgreSQL](#optional-postgresql) |

## Rootless (recommended)

Prerequisites:

- A dedicated `matinee` user with lingering enabled (`sudo loginctl enable-linger matinee`), as set up in [DEPLOYMENT.md](https://github.com/getmatinee/matinee/blob/main/docs/DEPLOYMENT.md).
- A checkout of this repository that stays in place, because `systemd` reads the linked units from it.

To keep the data of an existing Compose stack, follow [Move from Compose to Quadlet](https://github.com/getmatinee/matinee/blob/main/docs/DEPLOYMENT.md#move-from-compose-to-quadlet) instead.

Procedure, run as the `matinee` user from the `matinee-container` checkout:

1. Pull the images:

   ```bash
   podman pull docker.io/getmatinee/matinee-server:2.3.0 docker.io/getmatinee/matinee-web:2.3.0
   ```

2. Create the Quadlet directory and the drop-in directory of the backend:

   ```bash
   mkdir -p ~/.config/containers/systemd/matinee-backend.container.d
   ```

3. Link the default units. The `matinee-db` units stay out of a SQLite install:

   ```bash
   ln -s "$PWD"/quadlet/{matinee-backend.container,matinee-frontend.container,matinee-data.volume,matinee.network} ~/.config/containers/systemd/
   ```

4. Create the drop-in with a new signing secret. Only your user can read the file:

   ```bash
   (umask 077; cat > ~/.config/containers/systemd/matinee-backend.container.d/local.conf <<EOF
   [Container]
   Volume=
   Volume=matinee-data.volume:/data
   Volume=/mnt/media:/media:ro
   Environment=JWT_SECRET=$(openssl rand -hex 32)
   EOF
   )
   ```

5. In `local.conf`, replace `/mnt/media` with the absolute path of your media library.

6. Optional: add further lines from [Local settings](#local-settings), for example for a GPU or a reverse proxy.

7. Generate the services:

   ```bash
   systemctl --user daemon-reload
   ```

8. Start the stack. The frontend pulls in the backend through `Requires=`:

   ```bash
   systemctl --user start matinee-frontend.service
   ```

Verification:

```bash
systemctl --user status matinee-backend.service
journalctl --user -u matinee-backend.service -f
```

With lingering on, the services start automatically at boot. Quadlet generates and enables them from their `WantedBy=default.target` line on `daemon-reload`, so `systemctl enable` is not needed.

## Local settings

`~/.config/containers/systemd/<unit>.d/local.conf` changes one unit, for example `matinee-backend.container.d/local.conf` or `matinee.network.d/local.conf`. A drop-in follows these rules:

- A single value such as `Image=`, and an `Environment=` line for the same variable, replaces the value of the template.
- `Volume=`, `PublishPort=`, `Network=` and `Subnet=` add to the list of the template. An empty line such as `Volume=` clears the list first. Repeat the entries you want to keep after it.

| Purpose | Lines in `matinee-backend.container.d/local.conf` under `[Container]` |
|---------|------------------------------------------------------------------------|
| NVIDIA NVENC | `AddDevice=nvidia.com/gpu=all` |
| Intel Quick Sync or AMD VAAPI | `AddDevice=/dev/dri/renderD128` and `GroupAdd=keep-groups` |
| Reverse proxy | `Environment=TRUSTED_PROXIES=127.0.0.1,::1,10.89.100.0/24` |
| Backend port on loopback only | `PublishPort=` and `PublishPort=127.0.0.1:8080:8080` |
| Allowed browser origins | `Environment=CORS_ORIGIN=https://matinee.example.com` |
| Data or writable media in host folders | `UserNS=keep-id:uid=1000,gid=1000` |

- [GPU.md](https://github.com/getmatinee/matinee/blob/main/docs/GPU.md) covers the host setup for both kinds of GPU.
- `TRUSTED_PROXIES` makes the backend believe the `X-Forwarded-For`, `X-Forwarded-Host` and `X-Forwarded-Proto` headers of everyone who reaches the published port. Bind the port to 127.0.0.1 or firewall it to the proxy, as [Trusted proxies](https://github.com/getmatinee/matinee/blob/main/docs/DEPLOYMENT.md#trusted-proxies) describes.
- [Host folders and NAS shares](https://github.com/getmatinee/matinee/blob/main/docs/DEPLOYMENT.md#host-folders-and-nas-shares) covers the user mapping. Set it before the first start.

To apply a change, run `systemctl --user daemon-reload` and `systemctl --user restart matinee-backend.service`. The frontend restarts with it. `systemctl --user cat matinee-backend.service` prints the generated unit, including the secret.

### Subnet of the network

Podman refuses to create the network when another network or an interface of the host already uses `10.89.100.0/24`. To use another subnet, create `~/.config/containers/systemd/matinee.network.d/local.conf`:

```ini
[Network]
Subnet=
Subnet=10.89.150.0/24
```

Use the same subnet in `TRUSTED_PROXIES`.

An existing network keeps its subnet until you recreate it:

1. Stop the network unit, which stops the containers too:

   ```bash
   systemctl --user stop matinee-network.service
   ```

2. Remove the network:

   ```bash
   podman network rm matinee
   ```

3. Generate the services again:

   ```bash
   systemctl --user daemon-reload
   ```

4. Start the stack:

   ```bash
   systemctl --user start matinee-frontend.service
   ```

## Optional PostgreSQL

The default install stores its data in an embedded SQLite database on the `matinee-data` volume. `matinee-db.container` runs `docker.io/postgres:18-alpine` as container `matinee-db` on the `matinee-db` volume and the shared `matinee` network.

Rotating the password is described in [DEPLOYMENT.md chapter 8](https://github.com/getmatinee/matinee/blob/main/docs/DEPLOYMENT.md#8-optional-postgresql). Moving existing data and rolling it back follow [migrate-db: moving between the backends](https://github.com/getmatinee/matinee/blob/main/docs/DATABASE.md#migrate-db-moving-between-the-backends), which lists the Quadlet commands for every step.

To set up the database and switch the backend to it, run as the `matinee` user from the checkout:

1. Create the drop-in directory of the database:

   ```bash
   mkdir -p ~/.config/containers/systemd/matinee-db.container.d
   ```

2. Link the units:

   ```bash
   ln -s "$PWD"/quadlet/{matinee-db.container,matinee-db.volume} ~/.config/containers/systemd/
   ```

3. Create the drop-in with a new password before the first start:

   ```bash
   (umask 077; cat > ~/.config/containers/systemd/matinee-db.container.d/local.conf <<EOF
   [Container]
   Environment=POSTGRES_PASSWORD=$(openssl rand -hex 32)
   EOF
   )
   ```

4. Add the dependency and the URL to `matinee-backend.container.d/local.conf`, and replace `PASSWORD` with the value from step 3:

   ```ini
   [Unit]
   Requires=matinee-db.service
   After=matinee-db.service

   [Container]
   Environment=DATABASE_URL=postgres://matinee:PASSWORD@matinee-db:5432/matinee?sslmode=disable
   ```

5. Generate the services:

   ```bash
   systemctl --user daemon-reload
   ```

6. Restart the backend, which starts the database first:

   ```bash
   systemctl --user restart matinee-backend.service
   ```

To verify, check that the newest line of `podman logs matinee-backend | grep 'Database:'` reads `Database: postgres ...`.

## Rootful

Copy the units to `/etc/containers/systemd/`, put the drop-ins beside them and use `systemctl` without `--user`. `UserNS=keep-id` works in rootless Podman only. Rootless is preferred. See [DEPLOYMENT.md](https://github.com/getmatinee/matinee/blob/main/docs/DEPLOYMENT.md#rootless-vs-rootful-containers) for the tradeoffs.

## Notes

- `matinee-data.volume` holds everything the backend writes under `/data`: the SQLite database, the HLS, metadata and download caches, branding, plugins and the CUDA cache. Podman creates it with the right owner, so the host needs no `chown`.
- NVIDIA CDI needs the spec on the host: `sudo nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml`. Run it again after every driver upgrade.
- To run another release or images built from source, set `Image=` in the drop-ins of `matinee-backend.container` and `matinee-frontend.container`. `podman compose -f docker-compose.prod.yml -f docker-compose.build.yml build` tags source builds as `localhost/matinee-backend:latest` and `localhost/matinee-frontend:latest`. The drop-in keeps that image when the checkout is updated.
