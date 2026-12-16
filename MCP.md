# MCP server

Hoard is an MCP server at `/mcp`. Any client that speaks the Model Context Protocol can then use what the app can do: read the printer and the history, manage spools and projects, and control the printer and the power. It is off until you register a client.

## Register a client

Every client has a name, a scope and its own token. The token is shown once; Hoard keeps only its hash.

```
uv run python -m app.mcp.new_token claude control
```

The command prints the token (give it to the client) and an entry `name:scope:hash`. Put the entry in `MCP_CLIENTS` in `.env`, or in the key `MCP_CLIENTS` of the cluster secret `hoard-secrets`, and restart. Several entries are separated by commas. If `MCP_CLIENTS` is not valid, every MCP request is refused with 503 and a line in the log. **Removing an entry revokes that client.**

| Scope | May |
|---|---|
| `read` | everything that reads: status, history, spools, projects, files, temperatures, prices |
| `control` | also change things: pause, resume, start a print, power on, switches on and off, create and update spools and projects |
| `admin` | also delete: spools, projects, files, links, photos |

A tool that is above the scope of a client is not listed for it, and a call is refused.

## What the tools are

There is one tool for every operation of the API (82 at the time of writing, and `request_control_access`), made from its OpenAPI description, so a new route becomes a tool without more work. A failed request to the printer is a 502 with a fixed text in `detail`; the cause is in Hoard's log only. Not offered: streams and binary files (the event stream, the webcam stream and snapshot, thumbnails, downloads, the stored cover image) and file uploads. The one exception is `upload_gcode`: it takes a file name that ends in `.gcode` and the G-code as text (at most 2 MB) and puts the file in the printer's gcodes folder, without starting a print. It needs the approval of the next section, like starting a print. The answer has `sha256`, the SHA-256 of the text that was stored. The assistant has to type the file out again, and a matching size does not prove that the copy is identical (one changed digit keeps the size), so the tool also takes `expected_sha256`: the fingerprint of the original file, worked out on the client (for example with `sha256sum`). When the text that arrived has another fingerprint, nothing is uploaded and the answer names both. A real model still goes through the dashboard, which sends the file byte for byte, and so does a file larger than 2 MB. An image or another file reaches a project in two steps: it is put in the printer's gcodes folder first, and then `set_project_cover` or `import_printer_file` names it. `set_project_cover` also takes the address of an image, such as the print photo of a job, instead of a file name.

Tools that cancel a print, stop the printer, restart Klipper or its firmware, cut power or delete need the argument `confirm: true`. Without it nothing happens and the client is told why, so the client has to say what will happen before it goes ahead.

## Moving and heating the printer needs your approval

A token is not enough to move or heat the printer, to start a print or to put a file on it. These tools are refused until you have allowed the client: `move`, `home`, `extrude`, `temperature`, `speed`, `flow`, `fan`, `babystep`, `macro`, `gcode`, `calibrate`, `probe`, `start_print`, `upload_gcode`, `change_auto_power_off` (a short idle time would cut the power), `power_off`, `switch_off` and `save_config` (it writes the pending calibration changes to the printer's config and restarts Klipper). `power_off`, `switch_off` and `save_config` also need `confirm=true`.

1. The client calls `request_control_access`, with a reason. Only a client with the `control` scope has it. The call waits for your answer, for up to 30 seconds, and returns it: allowed (for 30 minutes), denied, or nobody answered. So you do not have to tell the assistant in the chat.
2. A popup appears on every open Hoard page: who asks, and the reason they gave, as plain text. You press **Allow for 30 minutes** or **Deny**. A request that nobody answers ends after 30 seconds, and the popup goes away with it.

Until then the refusal says where the request stands, so the assistant does not guess: no request yet, a request that is waiting (do not send another), denied or taken back (do not ask again unless you ask it to), or ended after the 30 minutes or after 30 seconds without an answer (ask again).
3. While the access lasts, a bar on every page shows who has it and how long is left, with **Take back**. When the time is up the access ends by itself.

The access belongs to one session of one client: a second chat that uses the same token has to ask for itself, and the popup names the session (the token name and the first characters of the session). A client that does not send the session of the MCP specification is known by its token name alone, so everything with that token shares one grant; give such a client its own token. The access is kept in memory, so restarting Hoard ends all of it. Pause, resume, cancel and emergency stop are never held back, and neither are the tools that only read. Power and the switches do not need this approval yet. The routes that the page uses to allow, deny and take back are not tools, so a client cannot approve itself. The lock while printing (see [Control](Control)) applies to these tools as well.

Checked with automated tests. Not tried with a real client against a real printer.

## Connect a client

For example, with the `claude` command line client:

```
claude mcp add --transport http hoard https://<your host>/mcp --header "Authorization: Bearer <token>"
```

Not run here with a real deployment: this was checked against a local copy of the app by sending the MCP messages (`initialize`, `tools/list`, `tools/call`) with curl.

## Safety

- Without a valid bearer token the endpoint answers 401. Requests that carry an `Origin` header (a web page) are refused, also with a token.
- Every call is logged as `client`, `tool` and `outcome`, without its arguments.
- OAuth sign-in is not built. Clients that can only sign in through OAuth cannot connect yet; clients that take a header work with a token.
- Put the endpoint behind your login or VPN as well if the app is reachable from the internet; a token is the only protection of `/mcp`.
