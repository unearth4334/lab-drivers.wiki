_Auto-generated from MkDocs render output in the main repository (including mkdocstrings). Edit source files, not the Wiki directly._

# KeysightEL34143A

## `lab_drivers.drivers.visa.KeysightEL34143A.KeysightEL34143A(auto_connect=True, address=None, ip_address=None, timeout_ms=20000, debug=False)`

Keysight EL34143A electronic load driver.

Parameters:

| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `auto_connect` | `bool` | If True, connect during initialization. | `True` |
| `address` | `Optional[str]` | Explicit VISA resource string. | `None` |
| `ip_address` | `Optional[str]` | Instrument IPv4 address used to build a TCPIP VISA resource. | `None` |
| `timeout_ms` | `int` | VISA IO timeout in milliseconds. | `20000` |
| `debug` | `bool` | If True, print diagnostic connection/capture messages. | `False` |

### `connect(address=None, ip_address=None)`

Connect to the instrument.

If neither `address` nor `ip_address` is provided, scans VISA
resources and connects to the first device identifying as EL34143A.

### `disconnect()`

Disable load input and close VISA session.

### `get_idn()`

Return the instrument identification string from `*IDN?`.

### `reset()`

Reset the instrument using `*RST`.

### `set_current(current_a)`

Set constant-current level in amperes.

Values below :attr:`MIN_CURRENT_A` are clamped to the minimum.

### `get_current_setpoint()`

Query the configured constant-current setpoint in amperes.

### `measure_current()`

Measure load current in amperes.

### `measure_voltage()`

Measure load voltage in volts.

### `measure_power()`

Measure dissipated power in watts.

### `enable_output()`

Enable the load input.

### `disable_output()`

Disable the load input.

### `is_output_enabled()`

Return True when load input is enabled.

### `set_sense_mode(remote=True)`

Set sense mode.

Parameters:

| Name | Type | Description | Default |
| --- | --- | --- | --- |
| `remote` | `bool` | True for 4-wire remote sense (EXT), False for local sense (INT). | `True` |

### `get_sense_mode()`

Return current sense mode (EXT or INT).

### `sequencer_stop()`

Exit list sequencing and return to fixed current mode.

### `sequencer_start()`

Re-enter list sequencing mode and start execution.

### `configure_pulse(current_level_a, pulse_width_s, trigger_source='IMM')`

Configure and arm a transient current pulse.

### `trigger_pulse()`

Send a software bus trigger (`*TRG`).

### `get(item)`

Generic data-logger friendly getter.

Supported keys are `current`, `voltage`, and `power`.

### `configure_digitizer(measure_type='VOLTAGE', sample_rate_hz=None, points=None, auto_range=True)`

Configure array capture settings for voltage or current.

### `get_waveform(measure_type='VOLTAGE', configure=True, sample_rate_hz=10000, points=1000, debug=False)`

Capture an array waveform.

Returns:

| Type | Description |
| --- | --- |
| `tuple` | `(time_s, values, metadata)` where metadata includes sample rate, point count, and basic statistics. |

### `save_waveform(filename, measure_type='VOLTAGE', sample_rate_hz=10000, points=1000, debug=False)`

Capture waveform and save it as CSV.

Returns True if capture and write succeed, else False.
