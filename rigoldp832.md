_Auto-generated from MkDocs render output in the main repository (including mkdocstrings). Edit source files, not the Wiki directly._

# RigolDP832

## `lab_drivers.drivers.visa.RigolDP832.RigolDP832(auto_connect=True)`

Rigol DP832 triple-output power supply driver.

Exposes per-channel voltage/current control and measurement helpers.

Supported get() items:
- "voltage", "current", "power"
- "average\_voltage", "average\_current", "average\_power"

Initialize the driver and optionally connect.

### `connect()`

Connect to the first VISA resource matching DP832 identifiers.

### `disconnect()`

Disconnect from the instrument and close the VISA session.

### `get(item, channel=1)`

Return a channel measurement by key.

Args:
item: Measurement key listed in the class docstring.
channel: Output channel number (1-3).
