# Control

The Control page moves, heats and tunes the printer, in the way Fluidd and Mainsail do. It is a list on the left and a grid of cards, and the cards can be arranged.

## The cards

| Card | What it does |
|---|---|
| Camera | The live camera. The button in its header opens the camera on a screen of its own |
| Move and home | Moves the head in steps of 0.1, 1, 10 or 50 mm, homes all axes or one, switches the motors off, shows the position |
| Temperatures | Reads the nozzle and the bed, sets their targets, and presets for PLA, PETG and ABS that set both. Cool down sets both to 0 |
| Extruder | Extrudes or retracts a length at a speed. Loading and unloading filament is extruding and retracting a length |
| Speed, flow and fans | Sliders for the speed factor, the flow factor and every fan, and the Z offset in steps of 0.01, 0.05 or 0.1 mm |
| Bed mesh | The heights of the mesh the printer holds, as a grid. When no mesh is loaded it says so; Klipper keeps saved meshes, but loads none after a restart until a macro loads one |
| Calibration | Bed mesh calibration, screws tilt adjust with what to turn each screw, a manual probe with up, down, accept and abort, Calibrate probe offset (a guided measuring, see below), and Save config, which writes what a calibration found to the printer's config (see below) |
| Macros | A row for every macro of the printer with what it does and a Run button, grouped in the categories you made in Fluidd. Macros whose name starts with an underscore, and macros hidden in Fluidd, are left out. Macros that are in no category come last, under Other |
| Console | The last 300 lines of the printer's console with their time, and a field to send a line of G-code. See below |

The list on the left shows everything, one group (Move, Heat or Tools) when you press its heading, or one card when you press its name. On a phone the list is a row of filters.

## Calibrating the probe offset

The probe offset is the distance between the probe and the nozzle: the `z_offset` of the probe in the printer's config. **Calibrate probe offset** in the Calibration card opens a window with one step per screen:

1. **Prepare.** It checks that the printer is idle, that the nozzle is cool and that the printer is homed (it homes first when it is not). It shows two values apart: the probe offset from the config, and the G-code offset of the babysteps, which is temporary and is gone after a restart. You need a sheet of paper.
2. **Measure.** It starts the probe calibration and shows the height of the nozzle above the bed, with the camera next to the keys. Raise or lower the nozzle in steps of 1, 0.1 and 0.05 mm until the paper drags a little when you pull it, then accept. Abort keeps the old offset.
3. **Review.** It shows the old and the new offset and the change, and says that the new value is not saved yet. **Continue to save** opens the save dialog (see below). **Measure again** starts over. **Not now** closes the window; the new value stays pending until Klipper restarts.

When you found the right height with a babystep, **Apply the babystep to the probe offset** (in the first step) or **Save Z offset to config** (in the camera view) applies it to the probe offset and goes on to the save dialog. Both are refused while the printer prints or is paused. This was tested with a fake printer and drawn in a browser against made-up printer data; it has not been run against a real printer yet.

## Saving the config

A calibration only lasts until Klipper restarts, unless it is saved to the printer's config. **Save config** in the Calibration card opens a window that does only this:

1. It lists what waits to be saved, each value with the value the printer runs with now and the new one. When nothing waits, it says so and offers no button.
2. It says that saving restarts Klipper: the printer is unavailable for a short time and the heaters switch off.
3. The save button has to be held for one second, so a stray tap does nothing. With a keyboard, hold Space or Enter.
4. It follows the restart: saved, restarting, waiting for Klipper. It is done when Klipper is ready. When Klipper does not come back within a minute, or shuts down, it shows what Klipper says and a **Firmware restart** button.

Saving is refused while the printer prints or is paused. A restart that Hoard starts is expected, so it is not recorded as a fault. An MCP client can do the same with `save_config`, which needs your approval and `confirm=true`. This was tested with a fake printer and drawn in a browser against made-up printer data; it has not been run against a real printer yet.

## A bed mesh for every print

Klipper does not load a saved mesh by itself. A common set-up is to load it in the start G-code, but a single mesh goes stale and does not fit every bed temperature. An alternative is a saved mesh per bed temperature (`mesh_60`, `mesh_70`), loaded by the start macro to match the print, followed by a probe of only the print area (`BED_MESH_CALIBRATE ADAPTIVE=1`). That needs `[exclude_object]` in `printer.cfg` and objects labelled in the slicer. The macros are written down, but have not been run on a printer yet.

## The console

Commands are marked with `$`, errors (`!!`) are red and notes of Klipper (`//`) are dim. The card reads the printer again every 3 seconds.

- **Search** keeps the lines that contain the text, in any case.
- **Hide temperatures** hides the reports the printer sends while it heats (`B:53.5 /60.0 T0:20.6 /0.0`). It is on at first, because a heating bed floods the log.
- **Follow** keeps the log at its end. Scrolling up stops it, scrolling back down, or pressing Follow, starts it again.
- **Copy** puts the lines you see on the clipboard, with their time.
- **Clear** empties the view, not the printer's history. Lines that come later show up, and **Show all** brings the old ones back.

Search, filter, follow, copy and clear also work while a print runs. Only sending a line is locked.

## Macros

Hoard reads the categories from the settings of Fluidd (the Macros settings page, stored in the printer's database) and the description from the `description:` of the macro in the printer config. A description that is the default "G-Code macro" is not shown. Without Fluidd, or when its settings cannot be read, all macros are listed without a heading. Changing the categories is done in Fluidd.

## While a print runs

The server decides what is allowed, not only the page. While the printer prints or is paused, moving, homing, the extruder, macros, the console and calibration are refused. Temperatures, speed, flow, fans and the Z offset stay available, because they are what you change during a print. A printer that cannot say what it is doing counts as not safe: nothing moves on a guess. When the printer does not report an object that the lock needs, the status and lock routes answer 502 with "The printer did not report ...".

## Arranging the cards

Press **Edit layout**. Every card gets a bar with a handle to drag it, the keys 1, 2 and 3 for the number of columns it spans, an arrow up and an arrow down, and a button to hide it. Hidden cards wait in a tray and come back at the end. **Reset layout** goes back to the default. There is no Save button: a change is saved by itself after a short pause.

The layout is kept on the server, once for the desktop and once for the phone, so every browser shows the same.

## The camera on a screen of its own

The button in the header of the Camera card shows the camera large, with the move pad and the Z babystep next to it. Use it to line up the head, or to babystep Z while the first layer goes down. The Z babystep works during a print; the move pad does not. Escape closes it.

## Camera buttons and the view

The camera shows its **frame rate as Hoard measures it**, for example `13 fps · target 15`. Hoard counts the frames that arrive from the camera while a picture is open and updates the number every few seconds. Before the first measurement, and when nobody has a picture open, it shows the target from the camera settings, as before. A measured rate far below the target (under 70 %) is red, with the text "The camera sends fewer frames than its target" as the tooltip.

The buttons on the picture are:

| Button | What it does |
|---|---|
| Open camera fullscreen | Shows the picture alone, fullscreen; Escape leaves it. The Control card has a second fullscreen button in its header: that one opens the camera with the move pad |
| Save snapshot | Saves a JPEG named after the camera and the time, for example `Enclosure-2026-11-05-18-50-36.jpg`, with the same turns and flips as the picture on the screen |
| Switch camera | Only when the printer has more than one camera |
| Camera view | Opens a small menu |

The **Camera view** menu has **Fit** (the whole picture, with empty space around it, as before), **Fill** (covers the section and crops the edges) and **Stretch** (fills the section and distorts the picture), then **Rotate** (a quarter turn each time) and **Flip H** and **Flip V**. The turns and flips come on top of the rotation and flip in the Moonraker webcam settings, and a quarter turn swaps width and height. The choice is kept per camera in the browser, and it applies in the card, on the camera screen of its own and in fullscreen. Escape closes the menu.

## The Klipper banner

While Klipper is not ready (shutdown, error, starting, or not connected to Moonraker), a slim strip appears under the top bar on every page. It shows the state and the first line of Klipper's message. Press it to read the whole message and to download `klippy.log` and `moonraker.log`. The buttons **Restart Klipper** and **Firmware restart** send the restart to the printer. The strip checks every 5 seconds and goes away by itself once Klipper is ready.

It stays away when the printer host cannot be reached, because then the printer is most likely switched off.

## Link to Fluidd or Mainsail

When the printer host has Fluidd or Mainsail installed (Moonraker lists it in its update manager), the top bar shows a small link to it, opening in a new tab. It points to the printer host's own address on the default web port. A client that is served on another port is linked at the wrong address; that is not handled yet. Without a client there is no link. The link is not shown on a phone.

## An assistant controlling the printer

Tools for moving and heating the printer (move, home, extrude, temperature, speed, flow, fan, babystep, macro, gcode, calibrate and probe) are also MCP tools. A client has to be allowed first, by you, on the page. See [MCP server](MCP).

## What has been checked

The commands, the lock and the cards are covered by automated tests with a fake printer. The page was drawn in a browser against made-up printer data, on a desktop and a phone size. It has not been run against a real printer yet, so the G-code it sends (for example `TESTZ`, `SET_GCODE_OFFSET` and `SET_HEATER_TEMPERATURE`) has not been seen to work on one. The Control page and the Klipper banner are not part of the pixel parity check with the design yet, and the banner has no board in the design.
