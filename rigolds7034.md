_Auto-generated from MkDocs render output in the main repository (including mkdocstrings). Edit source files, not the Wiki directly._

# RigolDS7034

## `lab_drivers.drivers.visa.RigolDS7034.RigolDS7034(auto_connect=True)`

Rigol DS7034 oscilloscope driver.

Provides VISA connection, measurement readback, statistics, and screenshot
capture for automated test workflows.

Supported get() items include common measurement/statistics keys and
"SCREENSHOT".

Initialize the driver and optionally connect.

### `connect()`

Connect to the first VISA resource matching DS7034 identifiers.

### `disconnect()`

Disconnect from the instrument and close the VISA session.

### `get(item, channel=1)`

Return a measurement/statistics result by key.

Args:
item: Measurement/statistics key or "SCREENSHOT".
channel: Scope channel index for channel-based items.
