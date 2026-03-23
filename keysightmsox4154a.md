_Auto-generated from MkDocs render output in the main repository (including mkdocstrings). Edit source files, not the Wiki directly._

# KeysightMSOX4154A

## `lab_drivers.drivers.visa.KeysightMSOX4154A.KeysightMSOX4154A(auto_connect=True, timeout_ms=20000, chunk_size=102400)`

Keysight MSOX4154A mixed-signal oscilloscope driver.

VISA-backed driver providing connection management, waveform retrieval, and
scope configuration helpers for test automation.

### `connect(address=None)`

Connect to oscilloscope. If address provided, connect to specific address. Otherwise auto-detect.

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

### `get_waveform(source='CHAN1', points_mode='RAW', points=None, stop_during_read=True, debug=False)`

Returns (t\_seconds, volts, meta) using the scope's actual timebase.
- source: e.g., "CHAN1"
- points\_mode: "RAW" (acquisition memory) or "NORMal"/"MAX" etc.
- points: optional decimation point count
- stop\_during\_read: stop acquisition to avoid buffer changing mid-read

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
