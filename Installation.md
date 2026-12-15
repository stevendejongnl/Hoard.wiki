# Installation

Hoard needs a Moonraker printer, and Home Assistant, InfluxDB and Redis next to it (see [Configuration](Configuration)). The app listens on port 8765 and keeps its data in a SQLite file.

## Docker

```bash
git clone https://github.com/stevendejongnl/Hoard.git
cd Hoard
cp .env.example .env     # fill in the addresses and tokens
docker compose up --build
```

`docker-compose.yml` starts the app and a Redis, and keeps the database in the `hoard-data` volume at `/data/hoard.db`. Open http://localhost:8765.

The release workflow publishes images as `ghcr.io/stevendejongnl/hoard:<version>` and `:latest`, so you can also run that image with the same environment.

## Kubernetes

The `k8s/` folder has the manifests the author deploys with: a namespace `hoard`, a volume `hoard-data-pv` (a directory on one node) and its claim `hoard-data`, a Redis, the deployment, the service and an ingress, all called `hoard`. The data volume holds the database (`hoard.db`), the photos and the uploaded project files (`/data/uploads`).

- The deployment reads its settings from a secret named `hoard-secrets` (keys: `MOONRAKER_URL`, `MOONRAKER_WS`, `HA_URL`, `HA_TOKEN`, `INFLUXDB_URL`, `INFLUXDB_TOKEN`, `INFLUXDB_ORG`, `INFLUXDB_BUCKET`, `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT`). Create it with your values.
- The ingress host is the author's; change it.
- The live view and the push stream are server-sent events. The ingress annotations switch proxy buffering off and raise the timeouts to an hour; keep them if you use another ingress controller's equivalents, or the stream will stall.
- The upload limit of the ingress is 100 MB. A G-code file bigger than one part is sent in parts (`UPLOAD_CHUNK_MEGABYTES`, default 50), so each request stays under the limit of a proxy such as the Cloudflare free plan, which stops a request at 100 MB. See Configuration.

The image is pulled with `imagePullPolicy: Always` from `latest`; a restart of the deployment picks up a new release.

## First start

On the first start the app creates the database and its tables. A later start adds columns it needs (for example the NFC tag of a spool) to an existing database.

Open the app and add your spools. Prints made before that are recorded without a spool; assign one in the history and the costs are worked out again.

The wiki does not describe a Home Assistant setup in full, only what Hoard reads from it: see [Configuration](Configuration).
