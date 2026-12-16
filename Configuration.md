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
| `HA_SWITCHES` | none | More switches to control from the dashboard: a JSON list with their order and what each needs, or `Label=entity` pairs separated by commas |
| `HA_ENERGY_SENSORS` | `sensor.3d_printer_energy` | Energy sensors in kWh, comma separated, oldest first |
| `INFLUXDB_URL` | `http://localhost:8086` | InfluxDB |
| `INFLUXDB_TOKEN` | empty | An InfluxDB token that can read and write the bucket |
| `INFLUXDB_ORG` | `my-org` | The organisation |
| `INFLUXDB_BUCKET` | `home` | The bucket that holds power, prices and print costs |
| `DATABASE_PATH` | `/data/hoard.db` | The SQLite file |
| `STATIC_DIR` | `static` | The built frontend (the image sets it) |
| `UPLOADS_DIR` | `uploads` next to the database | Where uploaded project files go. By default it sits beside `DATABASE_PATH`, so it is on the same volume (`/data/uploads`) |
| `MAX_UPLOAD_MEGABYTES` | `0` | The most that one G-code upload may be, in megabytes. `0` is no limit |
| `UPLOAD_CHUNK_MEGABYTES` | `50` | The size of one part of a big G-code upload, from 1 to 90. A file bigger than one part is sent in parts, so that no request is bigger than a proxy allows (the Cloudflare free plan stops a request at 100 MB). The app reads the size from `/api/version`. Abandoned parts older than a day are removed at start and every hour |
| `REDIS_URL` | `redis://localhost:6379` | Redis, which caches the lists |
| `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY` | empty | The key pair for web push; without it the bell stays hidden |
| `DETECTOR_BACKEND` | `obico` | What judges the camera image for [failure detection](Failure-detection): `obico`, `vision` or `chained`. Another value stops Hoard at startup |
| `DETECTOR_URL` | empty | The address of Obico's `ml_api`. With `obico` and `chained`, detection stays off while it is empty |
| `DETECTOR_TOKEN` | empty | The token of the detector, if it has one |
| `DETECTOR_SNAPSHOT_URL` | `http://hoard/api/webcams/0/snapshot` | The address where the detector fetches the camera image: an address it can open without a login |
| `VISION_API_KEY` | empty | The key of the vision model. With `vision` and `chained`, the camera image is sent to that service |
| `VISION_MODEL`, `VISION_BASE_URL` | `claude-haiku-5-5`, `https://api.anthropic.com` | Which vision model, and where it is |
| `CHAINED_LOW`, `CHAINED_HIGH` | `0.3`, `0.7` | With `chained`, the vision model judges the images that score between these. `CHAINED_LOW` must be lower than `CHAINED_HIGH`, or Hoard stops at startup |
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

`HA_SWITCHES` adds switches to the Power & energy section of the dashboard, next to the printer's own. It is a JSON list, in the order the dashboard shows them:

```
HA_SWITCHES='[
  {"label": "Power strip", "entity": "switch.main_power_strip"},
  {"label": "Raspberry Pi", "entity": "switch.pi_outlet", "requires": "Power strip"},
  {"label": "Printer power", "printer": true, "requires": "Raspberry Pi"},
  {"label": "Filament dryer", "entity": "switch.dryer_outlet", "requires": "Power strip"}
]'
```

| Field | Meaning |
|---|---|
| `label` | What the dashboard shows. It also becomes the key in the API (`/api/control/switches/<key>/on`), in lowercase with dashes |
| `entity` | The Home Assistant entity: any switch, light or input_boolean. Hoard turns it on and off through `homeassistant.turn_on` and `turn_off` |
| `printer` | `true` places the printer's own switch (`HA_POWER_SWITCH`) in the list; it needs no `entity`. Without such an entry the printer power comes first |
| `requires` | The label of a switch that must be on before this one can be switched on |
| `description` | What the switch powers, in a sentence. It is shown with the switch in the list (`GET /api/control/switches`, also for an assistant that uses the MCP tools). The printer power has a default: "Powers the printer's boards: Klipper cannot connect to the MCU while it is off" |

A switch whose required switch is not on shows off, cannot be pressed and says what it needs, for example "needs Raspberry Pi"; the API refuses to switch it on with a 409. Switching a switch off first switches off the switches that need it and are on, the deepest first: switching off the power strip above turns off the printer power, then the Raspberry Pi, then the strip. The question before it names them. If one of them does not switch off, the rest stays on. A label in `requires` that is not in the list is ignored, and so is a `requires` that would make switches need each other in a circle.

The older form, `Label=entity` pairs separated by commas (`HA_SWITCHES=Power strip=switch.main_power_strip,Raspberry Pi=switch.pi_outlet`), still works: the printer power comes first and no switch needs another.

A switch that Home Assistant cannot reach is shown disabled, the printer power switch too. Turning a switch off asks first, and warns when a print is running, because cutting the Raspberry Pi or the power strip during a print ruins it. The dashboard reads the states of the switches every ten seconds and two seconds after a change; the printer power also follows the power events. The switches show on the desktop and the phone dashboard.

`HA_ENERGY_SENSORS` takes several sensors, separated by commas and oldest first. A plug that was replaced or renamed keeps its old sensor in the list: for a print, Hoard uses the first sensor that has data around the print's start and end. A sensor must be a total energy counter that increases (kWh) with long-term statistics enabled.

## Electricity prices

Hoard reads the price from `HA_PRICE_SENSOR` and writes it to InfluxDB as `electricity_price` every half hour. The cost of a print uses the price of its own hours from InfluxDB, and falls back to the sensor's history in Home Assistant. Any tariff works, as long as the sensor shows the all-in price per kWh. Earlier versions fetched past prices from Nord Pool; that is gone, so prices before the first recording are not filled in.

## Web push

Generate a VAPID key pair and put it in the three variables above. One way is `npx web-push generate-vapid-keys`; this page's author has not run that command for this guide. The browser asks for permission when you press the bell.

## Automatic power-off

Hoard switches the printer's power off when the printer has been idle for a set time: no print running or paused, and the nozzle and the bed below 45 °C. The time is 30 minutes by default; set it between 1 minute and 24 hours, or switch the automatic power-off off, with `PUT /api/control/auto-power-off` (`{"enabled": false}` or `{"idle_minutes": 45}`). The limits are in the OpenAPI schema (`minimum` 1, `maximum` 1440), so the MCP tool `change_auto_power_off` carries them too; a time outside them is a 422. The setting is kept in Hoard's database. If a stored time is out of range, `GET /api/control/auto-power-off` shows the defaults (on, 30 minutes) instead of failing.

- `GET /api/control/auto-power-off` shows the setting and `off_at`, the time (Unix seconds) at which the power will go off, or `null` when it will not.
- `POST /api/control/auto-power-off/postpone` with `{"minutes": 60}` keeps the power on for that long. `POST /api/control/auto-power-off/cancel` keeps it on until the printer has been busy again.
- When the printer does not answer, its heaters count as unknown and the idle timer is held. The power does not go off while the printer cannot be read.
- Only the printer's own switch (`HA_POWER_SWITCH`, or the entry with `"printer": true`) is cut. A switch that it needs, such as the Raspberry Pi, stays on.
- A printer that is off is not running Klipper, so Hoard does not report the Klipper and board faults ("Lost communication with MCU") while the switch reads off, and for a minute after Hoard itself cut the power.
- When the switch goes from off to on, by Hoard, the wall or Home Assistant, Hoard restarts the firmware once if Klipper is shut down and waits for it to be ready. No firmware restart by hand is needed.
- Starting a print (`POST /api/control/print`, also the MCP tool `start_print`) while the printer switch reads off switches the power on first and waits until Klipper is ready, up to about 90 seconds. If Klipper does not get ready, the print is not started and the answer is a 502.
- If a Home Assistant automation switches the printer off as well, remove it: two things then decide when the power goes.

On the dashboard, the line "Off at 17:42 (in 24 min)" with **Keep on 1 h** and **Cancel** shows under the printer power while a power-off is waiting, and nothing shows when it is not. The idle time and the on/off setting are only in the API and the MCP tools for now. A switch's `description` is the tooltip of its label.
