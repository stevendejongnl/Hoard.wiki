# Configuration

Settings come from environment variables, or from a `.env` file next to the app. `.env.example` lists them. Unknown variables are ignored.

| Variable | Default | What |
|---|---|---|
| `MOONRAKER_URL` | `http://localhost:7125` | Moonraker's HTTP address |
| `MOONRAKER_WS` | `ws://localhost:7125/websocket` | Moonraker's WebSocket address |
| `HA_URL` | `http://localhost:8123` | Home Assistant |
| `HA_TOKEN` | empty | A long-lived access token of Home Assistant |
| `HA_POWER_SENSOR` | `sensor.3d_printer_power` | The sensor with the power the printer draws (W) |
| `HA_PRICE_SENSOR` | `sensor.electricity_price_all_in` | The sensor with the price per kWh, all in |
| `HA_POWER_SWITCH` | `switch.3d_printer` | The switch that powers the printer |
| `HA_SWITCHES` | none | More switches to control from the dashboard, as `Label=entity` pairs separated by commas |
| `HA_ENERGY_SENSORS` | `sensor.3d_printer_energy` | Energy sensors in kWh, comma separated, oldest first |
| `INFLUXDB_URL` | `http://localhost:8086` | InfluxDB |
| `INFLUXDB_TOKEN` | empty | An InfluxDB token that can read and write the bucket |
| `INFLUXDB_ORG` | `my-org` | The organisation |
| `INFLUXDB_BUCKET` | `home` | The bucket that holds power, prices and print costs |
| `DATABASE_PATH` | `/data/hoard.db` | The SQLite file |
| `STATIC_DIR` | `static` | The built frontend (the image sets it) |
| `UPLOADS_DIR` | `uploads` next to the database | Where uploaded project files go. By default it sits beside `DATABASE_PATH`, so it is on the same volume (`/data/uploads`) |
| `REDIS_URL` | `redis://localhost:6379` | Redis, which caches the lists |
| `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY` | empty | The key pair for web push; without it the bell stays hidden |
| `MCP_CLIENTS` | empty | The clients of the [MCP server](MCP), as `name:scope:hash` entries separated by commas; empty means nobody can connect |
| `VAPID_SUBJECT` | `mailto:admin@example.com` | A `mailto:` address you own, sent to the push service |

Keep tokens in `.env` or in a secret, never in the repository.

## What Hoard reads from Home Assistant

The names of the Home Assistant entities are settings (`HA_POWER_SENSOR`, `HA_PRICE_SENSOR`, `HA_POWER_SWITCH`, `HA_ENERGY_SENSORS`), so you map them to what your setup calls them. The defaults are the names the author uses.

| Setting | Used for |
|---|---|
| `HA_POWER_SENSOR` | the power the printer draws: shown live, and averaged over a print |
| `HA_PRICE_SENSOR` | the price per kWh: shown live, recorded, and used for the cost of a print |
| `HA_POWER_SWITCH` | the printer's power on and off |
| `HA_ENERGY_SENSORS` | the energy a print used, from Home Assistant's long-term statistics |

### More switches

`HA_SWITCHES` adds switches to the Power & energy section of the dashboard, next to the printer's own. Each is a `Label=entity` pair, and pairs are separated by commas:

```
HA_SWITCHES=Power strip=switch.main_power_strip,Raspberry Pi=switch.pi_outlet,Filament dryer=switch.dryer_outlet
```

The entity can be any switch, light or input_boolean: Hoard turns it on and off through Home Assistant's `homeassistant.turn_on` and `turn_off`. The label is what the dashboard shows, and it also becomes the key in the API (`/api/control/switches/<key>/on`), in lowercase with dashes. A switch that Home Assistant cannot reach is shown disabled, the printer power switch too. Turning a switch off asks first, and warns when a print is running (the printer power switch does the same), because cutting the Raspberry Pi or the power strip during a print ruins it. The switches show on the desktop dashboard; the phone layout has no power section.

`HA_ENERGY_SENSORS` takes several sensors, separated by commas and oldest first. A plug that was replaced or renamed keeps its old sensor in the list: for a print, Hoard uses the first sensor that has data around the print's start and end. A sensor must be a total energy counter that increases (kWh) with long-term statistics enabled.

## Electricity prices

Hoard reads the price from `HA_PRICE_SENSOR` and writes it to InfluxDB as `electricity_price` every half hour. The cost of a print uses the price of its own hours from InfluxDB, and falls back to the sensor's history in Home Assistant. Any tariff works, as long as the sensor shows the all-in price per kWh. Earlier versions fetched past prices from Nord Pool; that is gone, so prices before the first recording are not filled in.

## Web push

Generate a VAPID key pair and put it in the three variables above. One way is `npx web-push generate-vapid-keys`; this page's author has not run that command for this guide. The browser asks for permission when you press the bell.
