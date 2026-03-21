_Auto-generated from MkDocs render output in the main repository (including mkdocstrings). Edit source files, not the Wiki directly._

# FLUKE45

## `lab_drivers.drivers.serial.FLUKE45.FLUKE45(auto_connect=True, com_port=None, baud_rate=9600, debug=False)`

Fluke 45 bench multimeter driver.

Serial-backed driver exposing connection helpers, direct measurement methods,
and a generic `get()` interface for data-logger workflows.

Initialize FLUKE45 driver.

Args:
auto\_connect: Automatically connect to device on initialization
com\_port: Optional explicit COM port (e.g., 'COM7', '/dev/ttyUSB0')
baud\_rate: Serial baud rate (default: 9600)
debug: Enable debug printing (default: False)

### `connect(com_port=None, baud_rate=9600)`

Establish connection to Fluke 45 multimeter.

Args:
com\_port: Optional COM port (e.g., 'COM7', '/dev/ttyUSB0'). If None, prompt user.
baud\_rate: Serial baud rate (default: 9600)

Raises:
ConnectionError: If device not found or connection fails.

Returns:
None

Example:
>>> dmm = FLUKE45(auto\_connect=False)
>>> dmm.connect(com\_port="/dev/ttyUSB0")

### `disconnect()`

Close the serial connection to the device.

Returns:
None

Example:
>>> dmm.disconnect()

### `measure_voltage()`

Measure voltage from the Fluke 45.

Returns:
Voltage measurement in volts

Raises:
ConnectionError: If not connected to device
ValueError: If measurement fails or returns invalid data

Example:
>>> voltage = dmm.measure\_voltage()

### `meas()`

Deprecated: Use measure\_voltage() instead.

Returns:
Voltage measurement in volts

Example:
>>> voltage = dmm.meas()

### `calculate_statistics(n=100)`

Collect multiple voltage readings and calculate statistics.

Args:
n: Number of readings to collect (default: 100)

Returns:
Tuple of (mean, standard\_deviation)

Raises:
ConnectionError: If not connected to device

Example:
>>> mean, stdev = dmm.calculate\_statistics(50)

### `measure_avg(n)`

Deprecated: Use calculate\_statistics() instead.

Args:
n: Number of readings to collect

Returns:
Tuple of (mean, standard\_deviation)

Example:
>>> mean, stdev = dmm.measure\_avg(20)

### `get(item, channel=1)`

Retrieve measurement value by name.

Args:
item: Measurement item name (case-insensitive)
Valid values: 'voltage'
channel: Optional channel number (for compatibility, not used)

Returns:
Measurement value

Raises:
ValueError: If invalid item requested
ConnectionError: If not connected to device

Example:
>>> voltage = fluke.get('voltage')
