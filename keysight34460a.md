_Auto-generated from MkDocs render output in the main repository (including mkdocstrings). Edit source files, not the Wiki directly._

# Keysight34460A

## `lab_drivers.drivers.visa.Keysight34460A.Keysight34460A(auto_connect=True)`

Keysight 34460A digital multimeter driver.

Provides a minimal measurement interface for voltage/current and statistics.

Supported get() items:
- "voltage"
- "current"
- "statistics"

Initialize the driver and optionally connect.

### `connect()`

Connect to the first VISA resource matching the 34460A identity.

### `disconnect()`

Disconnect from the instrument and close the VISA session.

### `get(item)`

Return a measurement by key.

Args:
item: One of "statistics", "current", or "voltage".
