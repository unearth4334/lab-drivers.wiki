_Auto-generated from MkDocs render output in the main repository (including mkdocstrings). Edit source files, not the Wiki directly._

# TektronixMSO4

## `lab_drivers.drivers.visa.TektronixMSO4.TektronixMSO4(auto_connect=True, ip=None, timeout_ms=20000, chunk_size=102400)`

Tektronix 4 Series MSO (MSO44 / MSO46) oscilloscope driver.

VISA-backed driver providing connection management, waveform retrieval,
screenshot capture, and configuration-metadata snapshots. The public
method surface mirrors :class:`KeysightMSOX4154A` so that downstream
code can target either instrument interchangeably.

### `connect(address=None, ip=None)`

Connect to oscilloscope.

Accepts a VISA resource string (`address`), a bare IP address
(`ip`, which is wrapped into `TCPIP0::<ip>::inst0::INSTR`), or
neither — in which case USB / TCPIP resources are scanned
automatically.

### `write(scpi)`

Write a SCPI command to the instrument.

### `query(scpi)`

Send a SCPI query and return the stripped response.

### `get_idn()`

Return the `*IDN?` response string.

### `is_running()`

Return `True` if the acquisition state is RUN.

### `stop()`

Issue `ACQuire:STATE STOP`.

### `run()`

Issue `ACQuire:STATE RUN`.

### `get_channel_config(channel)`

Return the full configuration of a single analog channel.

Issues a sequence of `CH<N>:…?` queries (plus
`DISplay:GLObal:CH<N>:STATE?` for the on-screen visibility flag)
and packs the results into a typed dictionary suitable for
recording alongside a waveform or screenshot. Any individual
query that the instrument rejects is reported as `None` rather
than raising.

Args:
channel: Analog channel index. Must be in 1-4 for MSO44 or
1-6 for MSO46. The valid upper bound is detected on
first use via :meth:`_detect_n_analog`.

Returns:
Dictionary with the following keys (values may be `None` if
the instrument does not support a particular query):

```
- ``"channel"``: ``int`` — the queried channel number.
- ``"source"``: ``str`` — canonical source name (``"CH1"`` …).
- ``"display"``: ``bool`` — whether the trace is visible.
- ``"coupling"``: ``str`` — ``"AC"``, ``"DC"`` or ``"DCREJ"``.
- ``"impedance"``: ``str`` — ``"FIFty"`` (50 Ω) or
  ``"MEG"`` (1 MΩ) as reported by ``CH<N>:TERmination?``.
- ``"bw_limit_hz"``: ``float`` — currently selected analog
  bandwidth in hertz (``CH<N>:BANdwidth?``).
- ``"invert"``: ``bool`` — trace inversion on/off.
- ``"scale_v_per_div"``: ``float`` — vertical scale, V/div.
- ``"offset_v"``: ``float`` — vertical offset, volts.
- ``"position_div"``: ``float`` — vertical position, divisions.
- ``"probe_gain"``: ``float`` — probe gain (= 1 / attenuation).
- ``"probe_attenuation"``: ``float`` — convenience reciprocal of
  ``probe_gain`` (``None`` if gain is unknown or zero).
- ``"probe_skew_s"``: ``float`` — per-channel deskew, seconds.
- ``"units"``: ``str`` — vertical units string
  (``CH<N>:PRObe:UNIts?``, typically ``"V"``).
- ``"label"``: ``str`` — user-assigned channel label.
```

Raises:
ConnectionError: If the driver is not connected.
ValueError: If `channel` is out of range.

Example:
>>> scope = TektronixMSO4()
>>> cfg = scope.get\_channel\_config(1)
>>> cfg["scale\_v\_per\_div"], cfg["coupling"]
(0.5, 'DC')

### `get_timebase_config()`

Return the current horizontal (timebase) configuration.

Returns:
Dictionary with keys (values may be `None` on unsupported
queries):

```
- ``"scale_s_per_div"``: ``float`` — horizontal scale, s/div
  (``HORizontal:SCAle?``).
- ``"position_pct"``: ``float`` — horizontal position as a
  percentage 0-100 (``HORizontal:POSition?``).
- ``"range_s"``: ``float`` — full-screen time span (10 ×
  scale, computed locally for cross-vendor parity).
- ``"sample_rate_hz"``: ``float`` — current sample rate
  (``HORizontal:SAMPLERate?``).
- ``"record_length"``: ``int`` — number of points in the
  acquisition record (``HORizontal:RECOrdlength?``).
- ``"mode"``: ``str`` — ``"AUTO"`` or ``"MANual"``
  (``HORizontal:MODE?``).
```

Raises:
ConnectionError: If the driver is not connected.

Example:
>>> scope = TektronixMSO4()
>>> scope.get\_timebase\_config()["scale\_s\_per\_div"]
1e-06

### `get_trigger_config()`

Return the current A-trigger configuration.

Covers the common Edge-trigger fields (the default and most
common trigger mode on the 4 Series MSO). For non-edge types,
`type` reflects the actual setting and the edge-specific
fields fall back to `None` when the instrument rejects them.

Returns:
Dictionary with keys (values may be `None` on unsupported
queries):

```
- ``"type"``: ``str`` — ``"EDGE"``, ``"PULSE"``, ``"LOGIc"``,
  etc. (``TRIGger:A:TYPE?``).
- ``"mode"``: ``str`` — ``"AUTO"`` or ``"NORMal"``
  (``TRIGger:A:MODe?``).
- ``"holdoff_s"``: ``float`` — trigger holdoff, seconds
  (``TRIGger:A:HOLDoff:TIMe?``).
- ``"level_v"``: ``float`` — global trigger level, volts
  (``TRIGger:A:LEVel?``).
- ``"source"``: ``str`` — edge-trigger source (e.g. ``"CH1"``)
  (``TRIGger:A:EDGE:SOUrce?``).
- ``"slope"``: ``str`` — ``"RISE"``, ``"FALL"`` or ``"EITHer"``
  (``TRIGger:A:EDGE:SLOpe?``).
- ``"coupling"``: ``str`` — edge-trigger coupling
  (``TRIGger:A:EDGE:COUPling?``).
- ``"stop_after"``: ``str`` — ``"RUNSTop"`` or ``"SEQuence"``
  (``ACQuire:STOPAfter?``).
```

Raises:
ConnectionError: If the driver is not connected.

Example:
>>> scope = TektronixMSO4()
>>> trig = scope.get\_trigger\_config()
>>> trig["type"], trig["source"], trig["level\_v"]
('EDGE', 'CH1', 1.5)

### `get_acquisition_config()`

Return the current acquisition configuration.

Returns:
Dictionary with keys (values may be `None` on unsupported
queries):

```
- ``"mode"``: ``str`` — ``"SAMple"``, ``"AVErage"``,
  ``"HIRes"``, ``"PEAKdetect"``, ``"ENVelope"``
  (``ACQuire:MODe?``).
- ``"num_averages"``: ``int`` — averaging count
  (``ACQuire:NUMAVg?``).
- ``"num_acquisitions"``: ``int`` — completed acquisition
  counter (``ACQuire:NUMACq?``).
- ``"fast_acq"``: ``bool`` — FastAcq state if supported
  (``ACQuire:FASTAcq:STATE?``).
- ``"sample_rate_hz"``: ``float`` — current sample rate.
- ``"points"``: ``int`` — record length.
- ``"running"``: ``bool`` — whether acquisition is armed.
```

Raises:
ConnectionError: If the driver is not connected.

Example:
>>> scope = TektronixMSO4()
>>> acq = scope.get\_acquisition\_config()
>>> acq["mode"], acq["sample\_rate\_hz"]
('SAMPLE', 6.25e9)

### `get_metadata(channels=None)`

Return a comprehensive snapshot of instrument state for archival.

Aggregates the per-channel, timebase, trigger, and acquisition
configurations into a single dictionary intended to be saved
alongside a captured waveform or screenshot for later analysis.
Also includes the instrument `*IDN?` string, the VISA address,
and a UTC ISO-8601 timestamp.

Args:
channels: List of analog channels to include. When `None`
(default), only channels whose
`DISplay:GLObal:CH<N>:STATE?` query returns true are
included. Pass an explicit list (e.g. `[1, 2, 3, 4]`)
to snapshot every analog input unconditionally.

Returns:
Dictionary with the following structure::

```
    {
        "idn": str,                 # *IDN? response
        "address": str | None,      # VISA resource string
        "timestamp_iso": str,       # UTC ISO-8601
        "timebase":    {...},       # see get_timebase_config()
        "trigger":     {...},       # see get_trigger_config()
        "acquisition": {...},       # see get_acquisition_config()
        "channels":    {1: {...}},  # see get_channel_config()
    }
```

Raises:
ConnectionError: If the driver is not connected.

Example:
>>> scope = TektronixMSO4()
>>> meta = scope.get\_metadata()
>>> sorted(meta.keys())
['acquisition', 'address', 'channels', 'idn', 'timebase',
'timestamp\_iso', 'trigger']

### `get_screenshot(inksaver=False)`

Retrieve the oscilloscope screen capture as raw PNG bytes.

Uses the `SAVe:IMAGe:FILEFormat PNG` + `HARDCopy STARt`
sequence: the instrument returns the rendered PNG as an IEEE
488.2 binary block on the next read.

Args:
inksaver: When `True`, sets `HARDCopy:INKSaver ON` before
capturing (inverts the background colour for printing).

Returns:
Raw PNG image data as a `bytes` object.

Raises:
ConnectionError: If the driver is not connected.
RuntimeError: If the VISA transfer fails.

Example:
>>> scope = TektronixMSO4()
>>> png = scope.get\_screenshot()
>>> open("screen.png", "wb").write(png)

### `save_screenshot(filename, inksaver=False)`

Capture the oscilloscope screen and save it to a PNG file.

Args:
filename: Destination file path. Use a `.png` extension for
a valid PNG image.
inksaver: Forwarded to :meth:`get_screenshot`.

Returns:
`True` if the screenshot was written successfully, `False`
if any exception occurred (the exception is printed but not
raised).

Raises:
ConnectionError: If the driver is not connected.

### `get_waveform(channel=None, *, source=None, points=None, points_mode='RAW', fmt='BYTE', include_time=True, scaled=True, include_config=False, stop_during_read=False, debug=False)`

Download a waveform from the oscilloscope and return it as a dict.

Accepts either an integer `channel` (1-4 / 1-6 depending on
mainframe) or an explicit `source` string (e.g. `"CH1"`,
`"MATH1"`, `"REF2"`, `"CH1_D0"`). Exactly one of the two
must be provided. Supports `BYTE` / `WORD` / `ASCII`
encodings (mapped onto Tek's `SRIbinary` / `ASCIi` settings)
and lets callers opt out of time-axis generation or scaling.

Args:
channel: Analog channel index. Mutually exclusive with
`source`. Defaults to channel 1 if neither is given.
source: Explicit waveform source string. Use for non-analog
sources such as `"MATH1"` or `"CH1_D0"`.
points: Optional record-length window. If `None`, the
instrument's currently configured record length is used.
Otherwise the helper sets `DATa:START 1` and
`DATa:STOP <points>`.
points\_mode: Accepted for cross-vendor API parity; on the
4 Series MSO there is no equivalent of Keysight's
`POINts:MODE`, so this argument is currently ignored.
fmt: Waveform transfer format. One of `"BYTE"` (8-bit
signed binary, default and fastest), `"WORD"` (16-bit
signed binary), or `"ASCII"` (comma-separated scaled
floats).
include\_time: When `True`, generate and return a time axis
computed from the preamble. When `False`, `"t"` is
`None` (skip generation for large captures).
scaled: When `True` (binary formats only), convert raw
codes to physical units using the preamble. When
`False`, return raw integer codes. Ignored for ASCII
format (already scaled).
include\_config: When `True`, attach instrument-state
metadata to the returned `meta` dict:
`meta["channel_config"]` (for analog sources only) and
`meta["system"] = {"timebase", "trigger", "acquisition"}`.
stop\_during\_read: When `True`, issue `ACQuire:STATE STOP`
before reading and restore the prior run state after.
debug: When `True`, print a one-line summary of the transfer.

Returns:
Dictionary with keys:

```
- ``"t"``: ``list[float]`` time samples in seconds, or
  ``None`` when ``include_time=False``.
- ``"y"``: ``list[float]`` voltage samples (or raw codes if
  ``scaled=False`` with a binary format).
- ``"meta"``: ``dict`` containing the parsed preamble plus
  ``source``, ``channel``, ``npoints``, ``dt_s``,
  ``sample_rate_hz``, ``t_start_s``, ``t_stop_s``,
  ``format``, ``scaled``.
```

Raises:
ConnectionError: If the driver is not connected.
ValueError: If both `channel` and `source` are given, if
`channel` is out of range, or if `fmt` is unknown.
RuntimeError: If the instrument returns an unparseable
preamble or the VISA transfer fails.

Example:
>>> scope = TektronixMSO4()
>>> wf = scope.get\_waveform(1, points=10\_000)
>>> len(wf["y"]), wf["meta"]["sample\_rate\_hz"]
(10000, 6.25e9)

### `get_waveforms(channels, *, points=None, points_mode='RAW', fmt='BYTE', include_time=True, scaled=True, include_config=False, stop_during_read=True)`

Download waveforms from multiple analog channels in a single batch.

Stops the acquisition (when `stop_during_read=True` and the
scope is currently running) so all returned channels are
captured from the same trigger event, then restores the prior
run state.

Args:
channels: Iterable of analog channel indices.
points: Forwarded to :meth:`get_waveform`.
points\_mode: Accepted for API parity; ignored on MSO4.
fmt: Forwarded to :meth:`get_waveform`.
include\_time: Forwarded to :meth:`get_waveform`.
scaled: Forwarded to :meth:`get_waveform`.
include\_config: Forwarded to :meth:`get_waveform`.
stop\_during\_read: When `True`, stop acquisition for the
duration of the batch.

Returns:
Dictionary keyed by channel index, mapping each to the dict
returned by :meth:`get_waveform`.

Raises:
ConnectionError: If the driver is not connected.
ValueError: If any channel is out of range or `fmt` is
unknown.

### `get_measurement(parameter, channel=None)`

Read a single measurement value via the IMMed subsystem.

Uses `MEASUrement:IMMed:TYPe <parameter>` +
`MEASUrement:IMMed:SOUrce1 <channel>` +
`MEASUrement:IMMed:VALue?`. Returns `nan` if the instrument
reports an invalid measurement (`9.91e37`) or the query fails.

Args:
parameter: Tek measurement type. Common values:
`"FREQuency"`, `"PERIod"`, `"PK2PK"`,
`"AMPLITUDE"`, `"MEAN"`, `"RMS"`, `"MAXimum"`,
`"MINImum"`, `"RISETIME"`, `"FALLTIME"`,
`"PWIDTH"`, `"NWIDTH"`, `"DUTYCYCLE"`.
channel: Source channel string (e.g. `"CH1"`). If
`None`, the current `MEASUrement:IMMed:SOUrce1`
setting is used.

Returns:
Measurement value as a `float`, or `nan` on failure.

Raises:
ConnectionError: If the driver is not connected.

### `measure_frequency(channel=1)`

Convenience wrapper: signal frequency in Hz on `CH<channel>`.

### `measure_period(channel=1)`

Convenience wrapper: signal period in seconds on `CH<channel>`.

### `measure_vpp(channel=1)`

Convenience wrapper: peak-to-peak voltage on `CH<channel>`.

### `measure_vrms(channel=1)`

Convenience wrapper: RMS voltage on `CH<channel>`.

### `measure_mean(channel=1)`

Convenience wrapper: mean voltage on `CH<channel>`.

### `get_statistics(channel='CH1')`

Compute basic statistics from a freshly downloaded waveform.

Mirrors :meth:`KeysightMSOX4154A.get_statistics` so that
`data_logger` workflows are portable.

Args:
channel: Channel string (e.g. `"CH1"`) or integer.

Returns:
Dictionary with keys:

```
- ``"statistics"``: ``[mean, std_dev, min, max]`` computed
  from the captured waveform samples.
- ``"voltage"``, ``"voltage_rms"``, ``"voltage_pp"``,
  ``"frequency"``, ``"period"``: scalar values queried from
  the MEASUrement subsystem.
- ``"sample_count"``, ``"sample_rate_hz"``, ``"duration_s"``.
```

### `get(item, channel=1)`

Generic measurement dispatcher (`data_logger`-compatible).

Supported `item` values (case-insensitive):

* `"statistics"` → `[mean, std_dev, min, max]`
* `"voltage"`, `"voltage_rms"`, `"voltage_pp"`,
  `"frequency"`, `"period"` → `float`
* `"waveform"` → `{"t", "y", "meta"}`
* `"metadata"` → :meth:`get_metadata` for `[channel]`
* `"channel_config"` / `"channel_cfg"` →
  :meth:`get_channel_config`
* `"timebase"` → :meth:`get_timebase_config`
* `"trigger"` → :meth:`get_trigger_config`
* `"acquisition"` → :meth:`get_acquisition_config`
* Any other string is forwarded to :meth:`get_measurement` as a
  Tek measurement type name.

Args:
item: Measurement key.
channel: Analog channel number (1-based).

Returns:
The matching measurement, dict, or list — or `nan` on
failure for scalar requests.
