# Spools and NFC tags

## Spools

A spool has a brand, a material, a colour (with a hex value), the initial and the current weight in grams, the price per gram and notes. One spool is **in use**; prints that start get its price per gram.

On the spools screen, select a spool to edit it. **Add spool** starts an empty form. On a phone the form is a sheet. A spool that has prints cannot be deleted.

## NFC tags

A spool can be linked to an NFC tag, so scanning the tag finds the spool.

- **Scan tag** (next to **Add spool**) waits for a tag to be held to the phone, and selects the spool that has it. If no spool has it, the screen says the tag is not linked.
- **Link tag** (in the form of a selected spool) reads a tag and links it to that spool. **Unlink tag** removes the link.

Hoard stores the tag's serial number, in lowercase, as the tag's id. It does not write anything to the tag. A tag can belong to one spool; linking it to a second returns a conflict.

The buttons show only where the browser can read tags: Web NFC works in Chrome on Android. Other browsers do not show them. The buttons are tested with a fake reader, and have not been tried on a real phone yet.

The API has `GET /api/spools/by-tag/{tag_id}`, and `tag_id` on create and update (an empty text clears it).

Tag formats of filament makers (for example the open format that Prusa uses) are not read yet.
