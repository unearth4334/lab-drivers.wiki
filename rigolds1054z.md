_Auto-generated from MkDocs render output in the main repository (including mkdocstrings). Edit source files, not the Wiki directly._

# RigolDS1054Z

## `lab_drivers.drivers.visa.RigolDS1054Z.RigolDS1054Z(auto_connect=True, address=None, ip_address=None, timeout_ms=60000, debug=False)`

Rigol DS1054Z (DS1000Z series) oscilloscope driver.

VISA-backed SCPI driver covering screen capture and per-channel waveform
readback in either on-screen (NORMal) or full-memory (RAW) mode.

Supported `get(item, ...)` keys include `"SCREENSHOT"` and
`"WAVEFORM"`.

Initialize the driver and optionally connect.

Args:
auto\_connect: If True, call `connect()` immediately.
address: Explicit VISA resource string (skips auto-discovery).
ip\_address: Scope IP address; constructs a TCPIP resource string.
timeout\_ms: VISA I/O timeout in milliseconds.
debug: Print extra diagnostic messages.

Example:
>>> scope = RigolDS1054Z()
>>> scope.disconnect()

### `connect(address=None, ip_address=None)`

Open a VISA session to the scope.

Resolution order:

1. Explicit `address` argument (or `ip_address` -> TCPIP string).
2. Constructor hints (`self._address_hint` / `self._ip_address`).
3. Auto-scan: any resource string containing a DS1000Z keyword.
4. Auto-scan: probe USB/TCPIP resources with `*IDN?`.

Args:
address: Explicit VISA resource string.
ip\_address: IP address (LAN) used to build a TCPIP resource.

Raises:
ConnectionError: If no DS1000Z is reachable.

Example:
>>> scope = RigolDS1054Z(auto\_connect=False)
>>> scope.connect(ip\_address="192.168.1.100")

### `disconnect()`

Close the VISA session and reset connection state.

Example:
>>> scope.disconnect()

### `write(cmd)`

Send a raw SCPI command (no response).

Args:
cmd: SCPI command string.

Raises:
ConnectionError: If not connected.

Example:
>>> scope.write(":CHAN1:DISP ON")

### `query(cmd)`

Send a SCPI query and return the stripped response.

Args:
cmd: SCPI query string ending in `?`.

Returns:
Trimmed response text.

Raises:
ConnectionError: If not connected.

Example:
>>> scope.query("\*IDN?")
'RIGOL TECHNOLOGIES,DS1054Z,...'

### `get(item, channel=1)`

String-keyed dispatcher used by `data_logger`.

Args:
item: `"SCREENSHOT"` or `"WAVEFORM"` (case-sensitive,
uppercase to match the other scope drivers in this repo).
channel: Reserved for future per-channel keys (waveform CSV
always exports every enabled channel).

Returns:
For `"SCREENSHOT"`: the path written.
For `"WAVEFORM"`: the path written.

Raises:
ConnectionError: If not connected.
ValueError: If `item` is not a recognized key.

Example:
>>> scope.set\_screenshot\_path("shot.bmp")
>>> scope.get("SCREENSHOT")
'shot.bmp'

### `get_screenshot()`

Return the current screen as raw BMP bytes.

Returns:
BMP image bytes (~1,152,054 bytes for the 800x480 24-bit screen).

Raises:
ConnectionError: If not connected.

Example:
>>> data = scope.get\_screenshot()
>>> data[:2]
b'BM'

### `save_screenshot(filename=None)`

Save the current screen to a BMP file.

Args:
filename: Destination path. If omitted, a timestamped name like
`DS1054Z_<YYYYmmdd_HHMMSS>.bmp` is used in the cwd.

Returns:
The path written.

Raises:
ConnectionError: If not connected.

Example:
>>> scope.save\_screenshot("captures/run1.bmp")
'captures/run1.bmp'

### `set_screenshot_path(filename)`

Set the default screenshot path used by `get('SCREENSHOT')`.

Args:
filename: Destination path (`.bmp` extension is added if missing).

Example:
>>> scope.set\_screenshot\_path("captures/shot.bmp")

### `enabled_channels()`

Return the list of analog channels currently displayed (1..4).

Returns:
Channel indices with `:CHAN<n>:DISP?` == 1.

Raises:
ConnectionError: If not connected.

Example:
>>> scope.enabled\_channels()
[1, 2]

### `get_waveform(channel=1, raw=False)`

Read one channel and return scaled samples.

Args:
channel: Analog channel index (1..4).
raw: If True, capture the full memory-depth record (the scope is
stopped during the read and resumed afterwards). If False,
grab the 1200-pt on-screen NORMal trace.

Returns:
Tuple `(times_s, volts, preamble)` where `times_s` and
`volts` are equal-length lists in seconds and volts, and
`preamble` is the parsed `:WAV:PRE?` dict.

Raises:
ConnectionError: If not connected.
ValueError: If `channel` is not 1..4.

Example:
>>> t, v, pre = scope.get\_waveform(channel=1)
>>> len(v) == pre["points"]
True

### `save_waveform(filename=None, channels=None, raw=False)`

Save waveform(s) to a CSV.

Columns are `time_s, CHAN<n>_V` for each captured channel. All
channels share the same scope time base, so the time column is
shared.

Args:
filename: Destination path. If omitted, a timestamped name
`DS1054Z_<YYYYmmdd_HHMMSS>.csv` is used in the cwd.
channels: Iterable of channel indices. Defaults to whatever is
currently displayed on the scope.
raw: If True, capture the full memory-depth record.

Returns:
The path written.

Raises:
ConnectionError: If not connected.
RuntimeError: If no channels are enabled / selected.

Example:
>>> scope.save\_waveform("trace.csv", channels=[1, 2], raw=True)
'trace.csv'

### `set_waveform_path(filename)`

Set the default waveform CSV path used by `get('WAVEFORM')`.

Args:
filename: Destination path (`.csv` extension is added if missing).

Example:
>>> scope.set\_waveform\_path("captures/trace.csv")
