# Hoard

Hoard is a self-hosted dashboard for a Klipper 3D printer. It shows the printer live, records what each print cost, keeps the history, and groups prints, files, links and notes into projects.

It is built for one printer and one household. It talks to the services that are already there: Moonraker, Home Assistant, InfluxDB and Redis.

## Guides

- [Installation](Installation): run it with Docker, or deploy it on Kubernetes.
- [Configuration](Configuration): every setting, and what the app expects from your Home Assistant.
- [How it works](How-it-works): the parts, and how data flows between them.
- [Costs](Costs): how the filament and electricity cost of a print are worked out.
- [Spools and NFC tags](Spools-and-NFC): spools, and finding one by scanning a tag.
- [Control](Control): moving, heating and tuning the printer from Hoard.
- [Failure detection](Failure-detection): watch the camera during a print, with an optional detector.
- [MCP server](MCP): use Hoard from an MCP client, with tokens and scopes.
- [Development](Development): setting up, testing, the pixel comparison with the design, and releases.

## Screens

| Screen | What it holds |
|---|---|
| Dashboard | The running print, the temperatures and their chart, the camera, the recent prints and spools, and the cost predictor |
| History | Every print, with filters, its details, its costs and its photos |
| Projects | Notes, links, files and prints that belong together, with their totals. A linked G-code file has a Print button that asks for confirmation before it starts the print |
| Spools | The filament you own, what is left, and which spool is in use |
| Control | Move, home, heat and tune the printer, with a camera, a bed mesh, calibration, macros and a console, on cards you can arrange. Locked while a print runs, except temperatures, speed, flow, fans and the Z offset |
| System | What the host and every control board report, the faults that are active and a history of them. Its tab counts the active faults. With a detector set it also holds the settings of failure detection |

A phone has the same features as desktop, and pulling down at the top of a page loads it again. Its dashboard stacks them: under the camera come printer power and the other switches, the print job, the temperatures, the Raspberry Pi, the lists, the cost predictor and the status bar.

The search (press `/` or use the search button) finds prints, projects and spools. Prints come from the last 500 jobs of the printer's history; when the printer cannot give its history, the palette says so and still shows the projects and spools. The bell in the top bar turns print notifications on or off, where the browser can do web push.
