_Auto-generated from MkDocs render output in the main repository (including mkdocstrings). Edit source files, not the Wiki directly._

# KeysightMSOX4154A

## `lab_drivers.drivers.visa.KeysightMSOX4154A.KeysightMSOX4154A(auto_connect=True, ip=None, timeout_ms=20000, chunk_size=102400)`

Keysight MSOX4154A mixed-signal oscilloscope driver.

VISA-backed driver providing connection management, waveform retrieval, and
scope configuration helpers for test automation.

### `connect(address=None, ip=None)`

Connect to oscilloscope.

Accepts a VISA resource string (`address`), a bare IP address (`ip`),
or neither — in which case USB resources are scanned automatically.

### `get_channel_config(channel)`

Return the full configuration of a single analog channel.

Issues a sequence of `:CHANnel<N>:…?` queries and packs the results
into a typed dictionary suitable for recording alongside a waveform or
screenshot. Any individual query that the instrument rejects is
reported as `None` rather than raising.

Args:
channel: Analog channel index in `1`–`4`.

Returns:
Dictionary with the following keys (values may be `None` if the
instrument does not support a particular query):

```
- ``"channel"``: ``int`` — the queried channel number.
- ``"source"``: ``str`` — canonical source name (``"CHAN1"`` etc.).
- ``"display"``: ``bool`` — whether the trace is on.
- ``"coupling"``: ``str`` — ``"AC"`` or ``"DC"``.
- ``"impedance"``: ``str`` — ``"ONEM"`` (1 MΩ) or ``"FIFT"`` (50 Ω).
- ``"bw_limit"``: ``bool`` — 25 MHz bandwidth limit on/off.
- ``"invert"``: ``bool`` — trace inversion on/off.
- ``"vernier"``: ``bool`` — fine vertical scaling on/off.
- ``"scale_v_per_div"``: ``float`` — vertical scale, V/div.
- ``"offset_v"``: ``float`` — vertical offset, volts.
- ``"range_v"``: ``float`` — full-screen vertical range, volts.
- ``"probe_attenuation"``: ``float`` — probe ratio (e.g. ``10.0``).
- ``"probe_skew_s"``: ``float`` — per-channel skew, seconds.
- ``"units"``: ``str`` — ``"VOLT"`` or ``"AMP"``.
- ``"label"``: ``str`` — user-assigned channel label.
```

Raises:
ConnectionError: If the driver is not connected to an instrument.
ValueError: If `channel` is not in 1-4.

Example:
>>> scope = KeysightMSOX4154A()
>>> cfg = scope.get\_channel\_config(1)
>>> cfg["scale\_v\_per\_div"], cfg["coupling"]
(0.5, 'DC')

### `get_timebase_config()`

Return the current horizontal (timebase) configuration.

Returns:
Dictionary with keys (values may be `None` on unsupported queries):

```
- ``"scale_s_per_div"``: ``float`` — horizontal scale, s/div.
- ``"position_s"``: ``float`` — horizontal position, seconds.
- ``"range_s"``: ``float`` — full-screen time span (10 × scale).
- ``"reference"``: ``str`` — ``"LEFT"``, ``"CENT"`` or ``"RIGH"``.
- ``"mode"``: ``str`` — ``"MAIN"``, ``"WIND"``, ``"XY"``, ``"ROLL"``.
```

Raises:
ConnectionError: If the driver is not connected to an instrument.

Example:
>>> scope = KeysightMSOX4154A()
>>> scope.get\_timebase\_config()["scale\_s\_per\_div"]
1e-06

### `get_trigger_config()`

Return the current trigger configuration.

Covers the common Edge-trigger fields (the default and most-used
trigger mode on the MSOX4154A). For non-edge modes, `mode` will
reflect the actual setting and the edge-specific fields fall back to
`None` when the instrument rejects them.

Returns:
Dictionary with keys (values may be `None` on unsupported queries):

```
- ``"mode"``: ``str`` — ``"EDGE"``, ``"GLIT"``, ``"PATT"``, etc.
- ``"sweep"``: ``str`` — ``"AUTO"`` or ``"NORM"``.
- ``"holdoff_s"``: ``float`` — trigger holdoff, seconds.
- ``"level_v"``: ``float`` — current trigger level, volts.
- ``"source"``: ``str`` — edge-trigger source (e.g. ``"CHAN1"``).
- ``"slope"``: ``str`` — ``"POS"``, ``"NEG"``, ``"EITH"``, ``"ALT"``.
- ``"coupling"``: ``str`` — edge-trigger coupling.
- ``"reject"``: ``str`` — high/low-frequency reject (``"OFF"``/``"LF"``/``"HF"``).
- ``"noise_reject"``: ``bool`` — noise-reject enable.
```

Raises:
ConnectionError: If the driver is not connected to an instrument.

Example:
>>> scope = KeysightMSOX4154A()
>>> trig = scope.get\_trigger\_config()
>>> trig["mode"], trig["source"], trig["level\_v"]
('EDGE', 'CHAN1', 1.5)

### `get_acquisition_config()`

Return the current acquisition configuration.

Returns:
Dictionary with keys (values may be `None` on unsupported queries):

```
- ``"type"``: ``str`` — ``"NORM"``, ``"AVER"``, ``"HRES"``, ``"PEAK"``.
- ``"mode"``: ``str`` — ``"RTIM"`` (real time) or ``"SEGM"``.
- ``"sample_rate_hz"``: ``float`` — current acquisition sample rate.
- ``"points"``: ``int`` — record length.
- ``"count"``: ``int`` — averaging count (relevant for type=AVER).
- ``"complete_pct"``: ``float`` — acquisition-complete threshold.
- ``"running"``: ``bool`` — whether acquisition is currently armed.
```

Raises:
ConnectionError: If the driver is not connected to an instrument.

Example:
>>> scope = KeysightMSOX4154A()
>>> acq = scope.get\_acquisition\_config()
>>> acq["type"], acq["sample\_rate\_hz"]
('NORM', 5e9)

### `get_metadata(channels=None)`

Return a comprehensive snapshot of instrument state for archival.

Aggregates the per-channel, timebase, trigger, and acquisition
configurations into a single dictionary intended to be saved alongside
a captured waveform or screenshot for later analysis. Also includes
the instrument `*IDN?` string, the VISA address, and a UTC ISO-8601
timestamp.

Args:
channels: List of analog channels to include (each in 1-4). When
`None` (default), only channels whose `:CHANnel<N>:DISPlay?`
query returns true are included. Pass `[1, 2, 3, 4]` to
snapshot every analog input unconditionally.

Returns:
Dictionary with the following structure::

```
    {
        "idn": str,                 # *IDN? response
        "address": str | None,      # VISA resource string
        "timestamp_iso": str,       # UTC ISO-8601, e.g. "2026-05-22T18:42:01Z"
        "timebase":    {...},       # see get_timebase_config()
        "trigger":     {...},       # see get_trigger_config()
        "acquisition": {...},       # see get_acquisition_config()
        "channels":    {1: {...}, 2: {...}},  # see get_channel_config()
    }
```

Raises:
ConnectionError: If the driver is not connected to an instrument.

Example:
>>> scope = KeysightMSOX4154A()
>>> meta = scope.get\_metadata()
>>> sorted(meta.keys())
['acquisition', 'address', 'channels', 'idn', 'timebase', 'timestamp\_iso', 'trigger']
>>> meta = scope.get\_metadata(channels=[1, 2])
>>> sorted(meta["channels"].keys())
[1, 2]

### `save_screenshot(filename, inksaver=False)`

Capture the oscilloscope screen and save it to a PNG file.

Sends a `:DISPlay:DATA?` query to retrieve the screen bitmap and writes
the result to *filename*. A console message is printed on success or
failure.

Args:
filename: Destination file path. The file is written in binary mode;
use a `.png` extension for a valid PNG image.
inksaver: When `True`, sets `:HARDcopy:INKSaver ON` before
capturing, which inverts the background for printing.

Returns:
`True` if the screenshot was written successfully, `False` if
any exception occurred (the exception is printed but not raised).

Raises:
ConnectionError: If the driver is not connected to an instrument.

Example:

```
scope = KeysightMSOX4154A()
scope.save_screenshot("capture.png")
scope.save_screenshot("capture_ink.png", inksaver=True)
```

### `get_screenshot(inksaver=False)`

Retrieve the oscilloscope screen capture as raw PNG bytes.

Issues `:DISPlay:DATA? PNG,…` and returns the binary payload. Use
`save_screenshot` if you only need to write the image to a file.

Args:
inksaver: When `True`, sets `:HARDcopy:INKSaver ON` before
capturing, which inverts the background colour for printing.

Returns:
Raw PNG image data as a `bytes` object.

Raises:
ConnectionError: If the driver is not connected to an instrument.
RuntimeError: If the VISA query fails or the instrument returns an
error response.

Example:

```
scope = KeysightMSOX4154A()
png_bytes = scope.get_screenshot()
with open("screen.png", "wb") as f:
    f.write(png_bytes)
```

### `get_waveform(channel=None, *, source=None, points=None, points_mode='RAW', fmt='BYTE', include_time=True, scaled=True, include_config=False, stop_during_read=False, debug=False)`

Download a waveform from the oscilloscope and return it as a dict.

Accepts either an integer `channel` (1-4, for analog inputs) or an
explicit `source` string (e.g. `"CHAN1"`, `"DIG0"`, `"MATH"`,
`"FUNC1"`). Exactly one of the two must be provided. Supports
`BYTE` / `WORD` / `ASCII` transfer formats and lets callers opt
out of time-axis generation or scaling for raw-acquisition workflows.

Args:
channel: Analog channel index (1, 2, 3, or 4). Mutually exclusive
with `source`. Defaults to channel 1 if neither is given.
source: Explicit waveform source string. Use for non-analog
sources such as `"DIG0"`-`"DIG15"`, `"MATH"`, `"FFT"`,
or `"FUNC1"`/`"FUNC2"`.
points: Optional decimation point count. If `None`, the
instrument's currently configured point count is used.
points\_mode: `:WAVeform:POINts:MODE` selection. Typical values
are `"RAW"` (acquisition memory), `"NORMal"`, or
`"MAXimum"`.
fmt: Waveform transfer format. One of `"BYTE"` (8-bit binary,
default and fastest), `"WORD"` (16-bit binary), or
`"ASCII"` (comma-separated scaled floats).
include\_time: When `True`, generate and return a time axis
computed from the preamble. When `False`, `"t"` is
`None` (skip generation for large captures).
scaled: When `True` (binary formats only), convert raw codes to
volts using the preamble. When `False`, return raw integer
codes. Ignored for ASCII format (already scaled).
include\_config: When `True`, attach instrument-state metadata to
the returned `meta` dict: `meta["channel_config"]` holds
the result of :meth:`get_channel_config` for the resolved
analog channel (omitted for non-analog sources), and
`meta["system"]` holds `{"timebase", "trigger", "acquisition"}`.
stop\_during\_read: When `True`, issue `:STOP` before reading
and restore the prior run state after, so the buffer cannot
change mid-transfer.
debug: When `True`, print a one-line summary of the transfer.

Returns:
Dictionary with keys:

```
- ``"t"``: ``list[float]`` time samples in seconds, or ``None``
  when ``include_time=False``.
- ``"y"``: ``list[float]`` voltage samples (or raw codes if
  ``scaled=False`` with a binary format).
- ``"meta"``: ``dict`` containing the parsed preamble (``xincr``,
  ``xorig``, ``xref``, ``yincr``, ``yorig``, ``yref``, ``points``,
  ``count``, ``format``, ``type``) plus ``source``, ``channel``,
  ``npoints``, ``dt_s``, ``sample_rate_hz``, ``t_start_s``,
  ``t_stop_s``, and the resolved ``scaled`` / ``format`` settings.
```

Raises:
ConnectionError: If the driver is not connected to an instrument.
ValueError: If both `channel` and `source` are given, if
`channel` is not in 1-4, or if `fmt` is unknown.
RuntimeError: If the instrument returns an unparseable preamble
or the VISA transfer fails.

Example:
>>> scope = KeysightMSOX4154A()
>>> wf = scope.get\_waveform(1, points=10\_000)
>>> len(wf["y"]), wf["meta"]["sample\_rate\_hz"]
(10000, 5e9)
>>> wf = scope.get\_waveform(source="DIG0", include\_time=False)
>>> wf["t"] is None
True
>>> raw = scope.get\_waveform(2, fmt="WORD", scaled=False)
>>> isinstance(raw["y"][0], int)
True

### `get_waveforms(channels, *, points=None, points_mode='RAW', fmt='BYTE', include_time=True, scaled=True, include_config=False, stop_during_read=True)`

Download waveforms from multiple analog channels in a single batch.

Stops the acquisition (when `stop_during_read=True` and the scope is
currently running) so that all returned channels are captured from the
same trigger event, then restores the prior run state.

Args:
channels: Iterable of analog channel indices (each in 1-4).
points: Forwarded to :meth:`get_waveform`.
points\_mode: Forwarded to :meth:`get_waveform`.
fmt: Forwarded to :meth:`get_waveform`.
include\_time: Forwarded to :meth:`get_waveform`.
scaled: Forwarded to :meth:`get_waveform`.
stop\_during\_read: When `True`, issue `:STOP` before reading and
`:RUN` after, so the buffer cannot change mid-transfer.

Returns:
Dictionary keyed by channel index, mapping each to the dict
returned by :meth:`get_waveform`.

Raises:
ConnectionError: If the driver is not connected to an instrument.
ValueError: If any channel is not in 1-4 or `fmt` is unknown.

Example:
>>> scope = KeysightMSOX4154A()
>>> wfs = scope.get\_waveforms([1, 2], points=5000)
>>> sorted(wfs.keys())
[1, 2]
>>> wfs[1]["meta"]["sample\_rate\_hz"] == wfs[2]["meta"]["sample\_rate\_hz"]
True

### `setup_measurements(channel='CHAN1')`

Configure oscilloscope for measurement statistics.

Args:
channel: Channel to configure (CHAN1, CHAN2, etc.)

### `clear_measurement_statistics()`

Clear measurement statistics counters.

### `get_measurement_count()`

Get the current measurement count from statistics.

Returns:
Number of measurements taken since last statistics reset

### `list_configured_measurements()`

Get list of currently configured measurements on oscilloscope.

Returns:
List of configured measurement names

### `get_measurement_results()`

Get results of all continuously displayed measurements using :MEASure:RESults? query.

This method returns the results of all continuous measurements currently displayed.
The response format depends on the :MEASure:STATistics setting:
- If statistics are ON: returns label, current, min, max, mean, std dev, count for each measurement
- If statistics are set to specific mode (CURRent, MIN, MAX, etc.): returns only that statistic

Returns:
Dictionary containing:
- 'raw\_response': Raw comma-separated response string
- 'parsed\_results': List of dictionaries with measurement data
- 'statistics\_mode': Current statistics mode setting

### `get_measurement_statistics(parameter)`

Get statistics for a specific measurement parameter.

Args:
parameter: Measurement parameter (VPP, VAVerage, XMAXimum, etc.)

Returns:
Dictionary with keys: current, minimum, maximum, mean, std\_dev, count

### `get_measurement(parameter, channel=None)`

Get a specific measurement from the oscilloscope.

Args:
parameter: Measurement parameter (VPP, VMAX, VMIN, VRMS, etc.)
channel: Channel to measure (if None, uses current source)

Returns:
Measurement value or NaN if measurement failed

### `get_xat_max(channel='CHAN1')`

Get X@Max measurement (time position of maximum voltage).

Args:
channel: Channel to measure

Returns:
Time position of maximum voltage in seconds

### `get_full_screen_average(channel='CHAN1')`

Get full-screen average measurement.

Args:
channel: Channel to measure

Returns:
Full-screen average voltage

### `get_voltage_measurements(channel='CHAN1')`

Retrieve comprehensive voltage measurements.

Args:
channel: Oscilloscope channel (CHAN1, CHAN2, etc.)

Returns:
Dictionary containing voltage measurements

### `get_timing_measurements(channel='CHAN1')`

Retrieve timing-related measurements.

Args:
channel: Oscilloscope channel (CHAN1, CHAN2, etc.)

Returns:
Dictionary containing timing measurements

### `get_statistics(channel='CHAN1')`

Get comprehensive measurement statistics compatible with data\_logger framework.

This method provides a standardized interface similar to other instruments
in the lab framework (DMM6500, Keysight34460A, etc.).

Args:
channel: Oscilloscope channel to measure

Returns:
Dictionary containing [avg, std\_dev, min, max] for key measurements
plus individual measurement values

### `get(item, channel=1)`

Generic measurement interface compatible with data\_logger framework.

This method provides the standardized get() interface used by the data\_logger
class for consistent measurement across different instrument types.

Args:
item: Measurement type ("statistics", "voltage", "frequency", etc.)
channel: Channel number (1-4, converted to CHAN1-CHAN4)

Returns:
Measurement value or statistics array depending on item requested

### `set_wgen2_offset(offset)`

Set the wave generator offset voltage.

The offset voltage is added to the waveform output. For example, if generating
a 1Vpp sine wave with 0.5V offset, the output will swing from 0V to 1V.

Args:
offset: Offset voltage in volts. Typical range is -5V to +5V depending
on amplitude settings and instrument capabilities.

Raises:
ConnectionError: If not connected to oscilloscope
RuntimeError: If command fails

Example:
osc = KeysightMSOX4154A()
osc.set\_wgen\_offset(1.5) # Set +1.5V offset

### `set_wgen1_offset(offset)`

Set the wave generator offset voltage.

The offset voltage is added to the waveform output. For example, if generating
a 1Vpp sine wave with 0.5V offset, the output will swing from 0V to 1V.

Args:
offset: Offset voltage in volts. Typical range is -5V to +5V depending
on amplitude settings and instrument capabilities.

Raises:
ConnectionError: If not connected to oscilloscope
RuntimeError: If command fails

Example:
osc = KeysightMSOX4154A()
osc.set\_wgen\_offset(1.5) # Set +1.5V offset

### `get_oscilloscope_config()`

Get current oscilloscope configuration for reporting.

Returns:
Dictionary with oscilloscope settings
