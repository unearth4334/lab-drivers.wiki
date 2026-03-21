_Auto-generated from MkDocs render output in the main repository (including mkdocstrings). Edit source files, not the Wiki directly._

# StanfordPS310

## `lab_drivers.drivers.visa.StanfordPS310.StanfordPS310(auto_connect=True, address=None)`

Stanford PS310 high-voltage power-supply driver.

VISA-backed driver for high-voltage set/read operations with optional glitch
filtering and debug logging controls.

Initialize an instance of the StanfordPS310 class.

Args:
auto\_connect: If True, automatically connect to the device.
address: Optional VISA resource string. If None, auto-detect.

### `connect(address=None)`

Establish a connection to the Stanford PS310 High Voltage Power Supply.

The method first tries the specified address, then scans for GPIB
resources and verifies the instrument identity via \*IDN? query.

Args:
address: VISA resource string. If None, auto-detect using GPIB scan.

Raises:
ConnectionError: If unable to connect to the PS310.

Example:
>>> hvps = StanfordPS310(auto\_connect=False)
>>> hvps.connect("GPIB0::14::INSTR")

### `disconnect()`

Disconnect from the Stanford PS310 High Voltage Power Supply.

Example:
>>> hvps.disconnect()

### `get(item, channel=None)`

Retrieve the specified measurement value.

Args:
item: The measurement item to retrieve.
Valid values: 'voltage', 'current', 'set\_voltage'
channel: Not used for PS310 (single channel), included for API compatibility.

Returns:
float: The measurement result.

Raises:
ValueError: If an invalid item is requested.

Example:
>>> voltage = hvps.get("voltage")

### `set_voltage(voltage)`

Set the output voltage of the PS310.

Args:
voltage: The target voltage in volts. Must be negative. Range: -1250V to <0V.

Raises:
ConnectionError: If not connected to the PS310.
ValueError: If voltage is out of range or not negative.

Example:
>>> hvps.set\_voltage(-500.0) # Set to -500V

### `get_voltage()`

Get the currently configured (setpoint) voltage.

Returns:
float: The configured voltage setpoint in volts.

Raises:
ConnectionError: If not connected to the PS310.

Example:
>>> setpoint = hvps.get\_voltage()

### `measure_voltage(apply_filter=True)`

Measure the actual output voltage with optional glitch filtering.

Implements a glitch filter that prevents momentary jumps to zero from voltages
below -40V. If the voltage jumps from below -40V to near zero, the previous
reading is returned instead. The filter resets if consecutive readings remain
above -40V.

Args:
apply\_filter: If True (default), apply glitch filtering. If False, return raw voltage.

Returns:
float: The measured output voltage in volts (filtered or raw based on apply\_filter).

Raises:
ConnectionError: If not connected to the PS310.

Example:
>>> voltage = hvps.measure\_voltage() # With filtering
>>> print(f"Output: {voltage} V")
>>> raw\_voltage = hvps.measure\_voltage(apply\_filter=False) # Without filtering

### `measure_current()`

Measure the actual output current.

Returns:
float: The measured output current in amps.

Raises:
ConnectionError: If not connected to the PS310.

Example:
>>> current = hvps.measure\_current()
>>> print(f"Current: {current \* 1000:.3f} mA")

### `set_current_limit(current)`

Set the current limit (trip point) for the PS310.

Args:
current: The current limit in amps. Range: 0 to 0.021 A (21 mA).

Raises:
ConnectionError: If not connected to the PS310.
ValueError: If current is out of range.

Example:
>>> hvps.set\_current\_limit(0.010) # Set 10 mA limit

### `get_current_limit()`

Get the currently configured current limit.

Returns:
float: The current limit in amps.

Raises:
ConnectionError: If not connected to the PS310.

Example:
>>> limit = hvps.get\_current\_limit()
>>> print(f"Current limit: {limit \* 1000:.3f} mA")

### `set_output_state(state)`

Enable or disable the high voltage output.

Args:
state: True to enable output, False to disable.

Raises:
ConnectionError: If not connected to the PS310.
ValueError: If output is enabled without setting voltage first.

Example:
>>> hvps.set\_output\_state(True) # Enable HV output
>>> hvps.set\_output\_state(False) # Disable HV output

### `get_output_state()`

Get the current output state (on/off).

The HVON command is write-only, so this method determines output state
by checking the actual output voltage. If the voltage is zero (or near zero),
the output is considered OFF; otherwise it's ON.

Returns:
bool: True if output is enabled (voltage is non-zero), False if disabled (voltage is zero).

Raises:
ConnectionError: If not connected to the PS310.

Example:
>>> if hvps.get\_output\_state():
... print("HV output is ON")

### `set_voltage_limit(voltage)`

Set the voltage limit (maximum allowed voltage).

Args:
voltage: The voltage limit in volts. Range: 0 to 1250V.

Raises:
ConnectionError: If not connected to the PS310.
ValueError: If voltage is out of range.

Example:
>>> hvps.set\_voltage\_limit(1000.0) # Limit to 1000V max

### `get_voltage_limit()`

Get the currently configured voltage limit.

Returns:
float: The voltage limit in volts.

Raises:
ConnectionError: If not connected to the PS310.

Example:
>>> limit = hvps.get\_voltage\_limit()

### `reset()`

Reset the PS310 to default settings.

This disables the output and resets configuration.

Raises:
ConnectionError: If not connected to the PS310.

Example:
>>> hvps.reset()

### `get_identification()`

Get the instrument identification string.

Returns:
str: The \*IDN? response from the instrument.

Raises:
ConnectionError: If not connected to the PS310.

Example:
>>> idn = hvps.get\_identification()
>>> print(f"Instrument: {idn}")

### `clear_status()`

Clear the status registers and error queue.

Raises:
ConnectionError: If not connected to the PS310.

Example:
>>> hvps.clear\_status()
