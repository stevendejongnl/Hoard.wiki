# How it works

Hoard is one FastAPI process that serves the built frontend, a JSON API and a stream of events. It keeps its own data in SQLite and its measurements in InfluxDB.

```
Moonraker ──WebSocket──▶ ┐
Home Assistant ──poll──▶ ├─ backend ──/stream (server-sent events)──▶ browser
Raspberry Pi stats ─────▶ ┘      │                                      ▲
                                 ├── SQLite   (spools, projects, files, links, prints)
                                 ├── InfluxDB (power, prices, print costs)
                                 ├── Redis    (caches the lists)
                                 └── /api     (JSON)  ─────────────────┘
```

## The backend (`app/`)

- `moonraker.py` keeps a WebSocket to Moonraker and calls its HTTP API (files, metadata, camera, control).
- `server_sent_events.py` keeps the last known value of each kind of event (`temps`, `state`, `power`, Pi stats) and sends them to every browser on `/stream`. A new browser first gets the last values, so the screen is filled at once. It polls Home Assistant for the power and Moonraker for the load of the Raspberry Pi.
- `recorder.py` listens for Moonraker's history changes. When a print ends, it works out the cost (see [Costs](Costs)), writes it to InfluxDB, keeps the totals of the projects that hold the print up to date, and takes a camera snapshot. On start it reconciles every print that has no cost yet, and repeats a quick check every five minutes, to catch a WebSocket drop at the moment a print ended.
- `routes/` holds the API: control, files, history, spools, projects, prints and photos, predict, search, push, webcams and temperatures.
- `printer_commands.py` and `routes/printer_commands.py` are the Control page's commands: each request has its limits and becomes one line of G-code, sent to Klipper through Moonraker. The routes refuse the commands that move or run code while the printer prints or is paused, and say 502 when the printer cannot say what it is doing. `control_layout.py` validates the layout of the cards, kept in the table `control_layouts`, one row for the desktop and one for the phone. `control_access.py` holds who may use the MCP tools that move or heat the printer: a request, a person's answer on the dashboard, and an access that ends by itself. It is kept in memory.
- `system_readings.py`, `system_snapshot.py` and `system_faults.py` feed the System page. They ask Moonraker what the host and Klipper report and turn it into sections of rows. A row exists only when its value was reported, so under-voltage appears on a host that reports it, and every extra board, sensor and driver gets its rows without further code. A watcher checks for faults every 30 seconds and stores when each one started and cleared. It looks at the host's throttling flags, Klipper's state, Moonraker's warnings, failed prints and services, invalid bytes on a board connection and Trinamic driver flags. A host that does not answer counts as a fault, also when it was switched off on purpose. Hidden rows are stored in the database, so every device shows the same.
- `db.py` is SQLite through `aiosqlite`, and creates or extends the tables at start. Routes reach it through methods of `Database` (spool tags and the print totals of a project included), and name it by its port in `ports.py`. `cache.py` has the Redis cache as a class, `RedisCache`.
- `services.py` is the composition root: `install_services` builds one `Database`, the cache, the Moonraker client, the InfluxDB client, the Home Assistant client, the event hub, the control access, the printer power, the power sequence, the push notifier, the print recorder, the automatic power off, the printer state tracker, the thumbnail cache and the frame rates, and keeps them on the state of the app. Routes and tests get them from there, so there is no module-level database, cache, Moonraker client, InfluxDB client, Home Assistant client, event hub or control access, and a test builds its own `Database` and passes a fake cache. `create_app` builds the settings once and passes them to `install_services`, which keeps them on the app and hands them to every client and module, so no module reads the settings on its own. `home_assistant_switches.py` is the one adapter that reads and switches a Home Assistant switch, for both the automatic power off and the power sequence. The control routes ask and command the printer through `routes/printer_gateway.py`, which turns a printer failure into the error that explains it. `filament.py` holds the weight of a length of filament and how a spool is shown next to a print.
- `mjpeg_relay.py` relays a camera's live stream to the browser as whole frames. It cuts the stream into frames by their `Content-Length` and sends a slow client only the newest complete frame, so a slow link gives fewer frames and not half a picture. A camera that sends frames without `Content-Length` does not work through it. Checked against the printer's mjpg-streamer; not yet measured over the full chain to a browser.
- In the browser, the camera panel keeps the newest good frame in a canvas under the stream. While the stream is black, has not changed for two seconds, or has failed, it shows that frame. It loads the stream again by itself: after an error with a delay of 1 to 10 seconds, after 8 seconds without a new frame, and at once when the page becomes visible again. Black means every sampled pixel is almost black, so a dark but not black scene still counts as live. Tested with the real camera frames and in Chromium with black frames; not yet tried on a phone.
- `gcode_meta.py`, `gcode_thumbnail.py` and `thumbnail.py` read the slicer's metadata and thumbnails from a G-code file, and render a thumbnail from an STL.
- `enrichment.py` fetches a title, description and image for a project link It follows at most 3 redirects and reads at most 1 MB of the page.
- `file_names.py` converts a file name chosen by a client to a path inside its root: backslashes become slashes, and empty, `.` and `..` parts are dropped. A name that is empty after that gives a 400.
- `push_client.py` sends web push.

The temperature chart of the dashboard reads `/api/temperatures/history`, which comes from Moonraker's own temperature store, so the chart is filled at once after a restart.

## The frontend (`frontend/`)

Lit web components that render into the light DOM, so one set of global styles (`src/styles/`) serves everything. `src/api.ts` has the calls, `server-sent-events-client.ts` the stream, `router.ts` the page routes, and `src/pages/` one component per screen, built from components in `src/components/`.

Components take what they depend on (the API functions, the clock, the dialogs, the NFC reader) as properties, with the real implementation as the default. That is how the tests fake them without patching globals.

The design is described by boards, and a comparison renders every screen with sample data and checks it against the boards pixel by pixel; see [Development](Development).
