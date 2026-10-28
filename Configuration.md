# Configuration

Settings come from environment variables, or from a `.env` file next to the app. `.env.example` lists them. Unknown variables are ignored.

| Variable | Default | What |
|---|---|---|
| `MOONRAKER_URL` | `http://localhost:7125` | Moonraker's HTTP address |
| `MOONRAKER_WS` | `ws://localhost:7125/websocket` | Moonraker's WebSocket address |
| `HA_URL` | `http://localhost:8123` | Home Assistant |
| `HA_TOKEN` | empty | A long-lived access token of Home Assistant |
| `INFLUXDB_URL` | `http://localhost:8086` | InfluxDB |
| `INFLUXDB_TOKEN` | empty | An InfluxDB token that can read and write the bucket |
| `INFLUXDB_ORG` | `my-org` | The organisation |
| `INFLUXDB_BUCKET` | `home` | The bucket that holds power, prices and print costs |
| `DATABASE_PATH` | `/data/hoard.db` | The SQLite file |
| `STATIC_DIR` | `static` | The built frontend (the image sets it) |
| `UPLOADS_DIR` | `uploads` next to the database | Where uploaded project files go. By default it sits beside `DATABASE_PATH`, so it is on the same volume (`/data/uploads`) |
| `REDIS_URL` | `redis://localhost:6379` | Redis, which caches the lists |
| `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY` | empty | The key pair for web push; without it the bell stays hidden |
| `VAPID_SUBJECT` | `mailto:admin@example.com` | A `mailto:` address you own, sent to the push service |

Keep tokens in `.env` or in a secret, never in the repository.

## What Hoard reads from Home Assistant

Some entity names are fixed in the code, so your Home Assistant needs entities with these names:

| Entity | Used for |
|---|---|
| `sensor.3d_printer_power` | the power the printer draws |
| `sensor.electricity_price_all_in` | the price per kWh, all in |
| `switch.3d_printer` | the printer's power on and off |

The history of the energy used also reads older sensor names from the author's setup (`sensor.3dprinter_consumption`, `sensor.3d_printer_summation_delivered`, `sensor.3d_printer_energy`); they only matter for prints from those periods.

## Electricity prices

The prices of earlier hours are backfilled from Nord Pool for the Netherlands (the NL bidding zone), and stored in InfluxDB as `electricity_price`. The all-in price is the spot price plus a fixed charge, times the VAT, as in `app/nordpool.py`. Another country or contract needs a change there.

## Web push

Generate a VAPID key pair and put it in the three variables above. One way is `npx web-push generate-vapid-keys`; this page's author has not run that command for this guide. The browser asks for permission when you press the bell.
