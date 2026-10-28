# Spools and NFC tags

## Spools

A spool has a brand, a material, a colour (with a hex value), the initial and the current weight in grams, the price per gram and notes. One spool is **in use**; prints that start get its price per gram.

On the spools screen, select a spool to edit it. **Add spool** starts an empty form. On a phone the form is a sheet. A spool that has prints cannot be deleted.

The form asks for the **total price** of the spool and shows the price per gram next to it, calculated as the total price divided by the initial weight. For example, 15.07 euro and 1000 g give 0.01507 per gram. Only the price per gram is stored. When you edit a spool, the total price shown is its price per gram times its initial weight. If you change the initial weight, the total price stays and the price per gram is calculated again.

## NFC tags

A spool can be linked to an NFC tag, so scanning the tag finds the spool. A tag that carries the data of a spool can also start a new one.

- **Scan tag** (next to **Add spool**) waits for a tag to be held to the phone.
  - If a spool has the tag, that spool is selected.
  - If no spool has it, but the tag holds a spool in a format that Hoard reads (see below), the form of a new spool opens with the brand, the material, the colour and the weight filled in. Check it, add the price per gram and save: the tag is linked to the new spool.
  - Otherwise the screen says the tag is not linked.
- **Link tag** (in the form of a selected spool) reads a tag and links it to that spool. **Unlink tag** removes the link.

Hoard stores the tag's serial number, in lowercase, as the tag's id. A tag can belong to one spool; linking it to a second returns a conflict. Hoard does not write anything to a tag.

The buttons show only where the browser can read tags: Web NFC works in Chrome on Android. Other browsers do not show them. The buttons are tested with a fake reader, and have not been tried with a real tag and phone yet.

### Tag formats

| Format | Who | What is read | Tested with |
|---|---|---|---|
| [OpenPrintTag](https://github.com/OpenPrintTag/openprinttag-specification) | Prusament, and brands that adopt it | brand, material type, material name (the colour name), primary colour, weight, and the weight used | the sample tag of the specification |
| [OpenSpool](https://github.com/spuder/OpenSpool) | many hobby tags | brand, material type, colour | the example of the OpenSpool README |

The weight left is what the tag says the spool weighed, minus what the tag says was used.

Formats are a list in `frontend/src/spool-tag-reader.ts`. Each one recognises a record (by its media type) and reads a spool from it, so another format is one more entry.

### What does not work

- **Bambu Lab and Creality tags** use MIFARE Classic with keys, which Web NFC cannot read at all. They need a reader that is not a browser.
- **OpenPrintTag tags are ISO 15693 (NFC-V) tags.** Whether Chrome on Android hands over the record of such a tag to a web page has not been tried here. If it does not, a spool can still be added by hand and linked with **Link tag**, which needs only the serial number.
- A USB reader next to the printer is not built.

The API has `GET /api/spools/by-tag/{tag_id}`, and `tag_id` on create and update (an empty text clears it).
