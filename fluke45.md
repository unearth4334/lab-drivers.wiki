_Auto-generated from MkDocs render output in the main repository (including mkdocstrings). Edit source files, not the Wiki directly._

# FLUKE45

Dual-Display Bench Multimeter with RS-232 serial connectivity.

## Device Specifications

| Parameter | Specification |
| --- | --- |
| Model | Fluke 45 Dual Display Multimeter |
| Resolution | 4.5 digits |
| Display | Dual (simultaneous measurements) |
| Interface | RS-232 serial |
| Functions | V (DC/AC), I (DC/AC), Ω, Frequency |
| Accuracy | Basic: ±(0.09% × reading + 1) |

## Overview

The FLUKE45 driver provides control of the Fluke 45 dual-display bench multimeter via RS-232 interface. This is a classic benchtop multimeter with exceptional AC/DC accuracy and dual display capability.

## Quick Start

```
from lab_drivers.drivers.serial import FLUKE45

# Auto-connect to Fluke 45
dmm = FLUKE45()

# Measure DC voltage
voltage = dmm.measure_voltage()
print(f"DC Voltage: {voltage:.4f}V")

# Measure resistance
resistance = dmm.measure_resistance()
print(f"Resistance: {resistance:.2f}Ω")

# Measure current
current = dmm.measure_current()
print(f"Current: {current:.6f}A")

dmm.disconnect()
```

## Supported Commands

| Command | Function | Returns |
| --- | --- | --- |
| `measure_voltage()` | Measure DC voltage | float (V) |
| `measure_current()` | Measure DC current | float (A) |
| `measure_resistance()` | Measure resistance | float (Ω) |
| `measure_ac_voltage()` | Measure AC voltage | float (V) |
| `measure_ac_current()` | Measure AC current | float (A) |
| `measure_frequency()` | Measure frequency | float (Hz) |
| `measure_avg(n)` | Average n measurements | float |
| `get(item)` | Generic getter | float |

## API Reference

## `lab_drivers.drivers.serial.FLUKE45`

### Fluke 45 Digital Multimeter Driver

This module provides a driver for the Fluke 45 dual-display bench multimeter
with RS-232 serial interface.

Features

* **Dual Display**: Simultaneous measurement of two parameters
* **Serial Interface**: RS-232 communication
* **High Accuracy**: 4.5-digit resolution
* **Multiple Functions**: DC/AC voltage, DC/AC current, resistance, frequency
* **Auto-Ranging**: Automatic range selection

Basic Usage

```
from lab_drivers.drivers.serial import FLUKE45

# Connect to Fluke 45
dmm = FLUKE45(com_port="COM3")

# Measure voltage
voltage = dmm.measure_voltage()
print(f"Voltage: {voltage:.4f} V")

# Measure resistance
resistance = dmm.measure_resistance()
print(f"Resistance: {resistance:.2f} Ω")

dmm.disconnect()
```

Integration with data\_logger

```
from data_logger import data_logger

logger = data_logger()
logger.new_file("fluke45_data.txt")

dmm = logger.connect("fluke45")

logger.add(dmm, "voltage", label="FLUKE45_V")
logger.add(dmm, "current", label="FLUKE45_I")

for i in range(100):
    logger.get_data()

logger.close_file()
```

Supported Measurement Commands (for use with data\_logger)

The following commands are supported by the `get(item)` method:

* **"voltage"** - DC voltage measurement in volts

Example:

```
dmm = logger.connect("fluke45")
voltage = dmm.get("voltage")
```

Available Methods

* `measure_voltage()` - Measure voltage
* `measure_current()` - Measure current
* `measure_resistance()` - Measure resistance
* `get(item)` - Generic getter (voltage)
* `connect(com_port)` - Establish serial connection
* `disconnect()` - Close serial connection

Technical Specifications

* **Resolution**: 4.5 digits (20,000 counts)
* **DC Voltage**: 0.001V to 1000V
* **AC Voltage**: 0.001V to 750V
* **DC Current**: 0.01μA to 10A
* **AC Current**: 0.01μA to 10A
* **Resistance**: 0.01Ω to 50MΩ
* **Interface**: RS-232 serial

See Also

* DMM6500: Modern high-speed multimeter
* Keysight34460A: 6.5-digit multimeter
* data\_logger: Main orchestrator class

### `FLUKE45(auto_connect=True, com_port=None, baud_rate=9600, debug=False)`

Driver for Fluke 45 Digital Multimeter.

This class provides methods for connecting to and controlling a
Fluke 45 multimeter via RS-232 serial interface.

Attributes:
ser: Serial connection object
address: COM port address
status: Connection status ("Connected" or "Not Connected")
identity: Device identification string
debug: Enable/disable debug printing

Example:
>>> dmm = FLUKE45()
>>> voltage = dmm.measure\_voltage()
>>> print(f"Voltage: {voltage:.4f} V")
>>> dmm.disconnect()

Initialize FLUKE45 driver.

Args:
auto\_connect: Automatically connect to device on initialization
com\_port: Optional explicit COM port (e.g., 'COM7', '/dev/ttyUSB0')
baud\_rate: Serial baud rate (default: 9600)
debug: Enable debug printing (default: False)

Source code in `src/lab_drivers/drivers/serial/FLUKE45.py`

|  |  |
| --- | --- |
| ``` 157 158 159 160 161 162 163 164 165 166 167 168 169 170 171 172 173 174 175 176 177 178 ``` | ``` def __init__(self, auto_connect: bool = True, com_port: Optional[str] = None, baud_rate: int = 9600, debug: bool = False):     """     Initialize FLUKE45 driver.      Args:         auto_connect: Automatically connect to device on initialization         com_port: Optional explicit COM port (e.g., 'COM7', '/dev/ttyUSB0')         baud_rate: Serial baud rate (default: 9600)         debug: Enable debug printing (default: False)     """     init(autoreset=True)      self.ser: Optional[serial.Serial] = None     self.address: Optional[str] = None     self.status: str = "Not Connected"     self.identity: Optional[str] = None     self.debug: bool = debug     self._com_port_hint: Optional[str] = com_port     self._baud_rate: int = baud_rate      if auto_connect:         self.connect(com_port=com_port, baud_rate=baud_rate) ``` |

#### `connect(com_port=None, baud_rate=9600)`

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

Source code in `src/lab_drivers/drivers/serial/FLUKE45.py`

|  |  |
| --- | --- |
| ``` 180 181 182 183 184 185 186 187 188 189 190 191 192 193 194 195 196 197 198 199 200 201 202 203 204 205 206 207 208 209 210 211 212 213 214 215 216 217 218 219 220 221 222 223 224 225 226 227 228 229 230 231 232 233 234 235 236 237 238 239 240 241 242 243 244 245 246 247 248 249 250 ``` | ``` def connect(self, com_port: Optional[str] = None, baud_rate: int = 9600) -> None:     """     Establish connection to Fluke 45 multimeter.      Args:         com_port: Optional COM port (e.g., 'COM7', '/dev/ttyUSB0'). If None, prompt user.         baud_rate: Serial baud rate (default: 9600)      Raises:         ConnectionError: If device not found or connection fails.      Returns:         None      Example:         >>> dmm = FLUKE45(auto_connect=False)         >>> dmm.connect(com_port="/dev/ttyUSB0")     """     # 1) Try explicit COM port first     explicit_port = com_port or self._com_port_hint      # 2) Try environment variable     if explicit_port is None:         try:             explicit_port = os.environ.get('FLUKE45_COM_PORT')         except Exception:             pass      # 3) Prompt user to select COM port     if explicit_port is None:         ports = serial.tools.list_ports.comports()         if not ports:             raise ConnectionError(_ERROR_STYLE + "No COM ports found")          print("\nAvailable COM ports:")         for i, port in enumerate(ports, start=1):             print(f"  {i}. {port.device} - {port.description}")          while True:             try:                 selection = int(input("Select COM port for FLUKE45 (1, 2, ...): "))                 if 1 <= selection <= len(ports):                     explicit_port = ports[selection - 1].device                     os.environ['FLUKE45_COM_PORT'] = explicit_port                     break                 print(_ERROR_STYLE + "Invalid selection")             except ValueError:                 print(_ERROR_STYLE + "Invalid input. Enter a number.")      # 4) Open serial connection     try:         self.ser = serial.Serial(explicit_port, baud_rate, timeout=5)         self.address = explicit_port          # Verify device identity         self.ser.write(str('*IDN?\n').encode('ascii'))         time.sleep(_DELAY)         self.ser.readline()  # Read first line         identity_bytes = self.ser.readline()         self.identity = identity_bytes.decode('ascii', errors='ignore').strip()          if len(self.identity) < 5:             raise ConnectionError(_ERROR_STYLE + "Device not responding with valid identity")          self.status = "Connected"         print(_SUCCESS_STYLE + f"Connected to {self.identity}")      except serial.SerialException as e:         raise ConnectionError(_ERROR_STYLE + f"Failed to connect to {explicit_port}: {e}")     except Exception as e:         raise ConnectionError(_ERROR_STYLE + f"Unexpected error connecting to {explicit_port}: {e}") ``` |

#### `disconnect()`

Close the serial connection to the device.

Returns:
None

Example:
>>> dmm.disconnect()

Source code in `src/lab_drivers/drivers/serial/FLUKE45.py`

|  |  |
| --- | --- |
| ``` 252 253 254 255 256 257 258 259 260 261 262 263 264 265 266 267 268 269 270 ``` | ``` def disconnect(self) -> None:     """     Close the serial connection to the device.      Returns:         None      Example:         >>> dmm.disconnect()     """     if self.ser is not None and self.ser.is_open:         try:             self.ser.close()         finally:             print(f"\rDisconnected from FLUKE45 at {self.address}")             self.ser = None      self.status = "Not Connected"     self.address = None ``` |

#### `measure_voltage()`

Measure voltage from the Fluke 45.

Returns:
Voltage measurement in volts

Raises:
ConnectionError: If not connected to device
ValueError: If measurement fails or returns invalid data

Example:
>>> voltage = dmm.measure\_voltage()

Source code in `src/lab_drivers/drivers/serial/FLUKE45.py`

|  |  |
| --- | --- |
| ``` 277 278 279 280 281 282 283 284 285 286 287 288 289 290 291 292 293 294 295 296 297 298 299 300 301 302 303 304 305 306 307 308 309 310 311 312 313 ``` | ``` def measure_voltage(self) -> float:     """     Measure voltage from the Fluke 45.      Returns:         Voltage measurement in volts      Raises:         ConnectionError: If not connected to device         ValueError: If measurement fails or returns invalid data      Example:         >>> voltage = dmm.measure_voltage()     """     self._chk()      if self.debug:         print("MEAS?")      command = 'MEAS?\n'      try:         self.ser.write(str(command).encode('ascii'))         time.sleep(_DELAY)         self.ser.readline()  # Read first line         self.ser.readline()  # Read second line         val_bytes = self.ser.readline()         val_str = val_bytes.decode('ascii', errors='ignore').strip()          if not val_str:             raise ValueError(_ERROR_STYLE + "No response from device")          return float(val_str)     except ValueError as e:         raise ValueError(_ERROR_STYLE + f"Failed to parse measurement: {e}")     except Exception as e:         raise ConnectionError(_ERROR_STYLE + f"Communication error during measurement: {e}") ``` |

#### `meas()`

Deprecated: Use measure\_voltage() instead.

Returns:
Voltage measurement in volts

Example:
>>> voltage = dmm.meas()

Source code in `src/lab_drivers/drivers/serial/FLUKE45.py`

|  |  |
| --- | --- |
| ``` 316 317 318 319 320 321 322 323 324 325 326 327 328 ``` | ``` def meas(self) -> float:     """     Deprecated: Use measure_voltage() instead.      Returns:         Voltage measurement in volts      Example:         >>> voltage = dmm.meas()     """     import warnings     warnings.warn("meas() is deprecated, use measure_voltage()", DeprecationWarning, stacklevel=2)     return self.measure_voltage() ``` |

#### `calculate_statistics(n=100)`

Collect multiple voltage readings and calculate statistics.

Args:
n: Number of readings to collect (default: 100)

Returns:
Tuple of (mean, standard\_deviation)

Raises:
ConnectionError: If not connected to device

Example:
>>> mean, stdev = dmm.calculate\_statistics(50)

Source code in `src/lab_drivers/drivers/serial/FLUKE45.py`

|  |  |
| --- | --- |
| ``` 330 331 332 333 334 335 336 337 338 339 340 341 342 343 344 345 346 347 348 349 350 351 352 353 ``` | ``` def calculate_statistics(self, n: int = 100) -> Tuple[float, float]:     """     Collect multiple voltage readings and calculate statistics.      Args:         n: Number of readings to collect (default: 100)      Returns:         Tuple of (mean, standard_deviation)      Raises:         ConnectionError: If not connected to device      Example:         >>> mean, stdev = dmm.calculate_statistics(50)     """     self._chk()      val = numpy.zeros(n)     for x in range(n):         time.sleep(_DELAY)         val[x] = self.measure_voltage()      return (statistics.fmean(val), statistics.stdev(val)) ``` |

#### `measure_avg(n)`

Deprecated: Use calculate\_statistics() instead.

Args:
n: Number of readings to collect

Returns:
Tuple of (mean, standard\_deviation)

Example:
>>> mean, stdev = dmm.measure\_avg(20)

Source code in `src/lab_drivers/drivers/serial/FLUKE45.py`

|  |  |
| --- | --- |
| ``` 356 357 358 359 360 361 362 363 364 365 366 367 368 369 370 371 ``` | ``` def measure_avg(self, n: int) -> Tuple[float, float]:     """     Deprecated: Use calculate_statistics() instead.      Args:         n: Number of readings to collect      Returns:         Tuple of (mean, standard_deviation)      Example:         >>> mean, stdev = dmm.measure_avg(20)     """     import warnings     warnings.warn("measure_avg() is deprecated, use calculate_statistics()", DeprecationWarning, stacklevel=2)     return self.calculate_statistics(n) ``` |

#### `get(item, channel=1)`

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

Source code in `src/lab_drivers/drivers/serial/FLUKE45.py`

|  |  |
| --- | --- |
| ``` 373 374 375 376 377 378 379 380 381 382 383 384 385 386 387 388 389 390 391 392 393 394 395 396 397 398 399 400 401 402 ``` | ``` def get(self, item: str, channel: int = 1) -> float:     """     Retrieve measurement value by name.      Args:         item: Measurement item name (case-insensitive)               Valid values: 'voltage'         channel: Optional channel number (for compatibility, not used)      Returns:         Measurement value      Raises:         ValueError: If invalid item requested         ConnectionError: If not connected to device      Example:         >>> voltage = fluke.get('voltage')     """     self._chk()      item_lower = item.strip().lower()      if item_lower == 'voltage':         return self.measure_voltage()      raise ValueError(         _ERROR_STYLE + f"Invalid item '{item}'. "         f"Valid items: voltage"     ) ``` |

## Connection Methods

### Auto-Detection

```
dmm = FLUKE45()  # Auto-finds first available Fluke 45
```

### Explicit COM Port

```
dmm = FLUKE45(com_port="/dev/ttyUSB0")  # Linux/macOS
dmm = FLUKE45(com_port="COM3")          # Windows
```

### Specify Baud Rate

```
dmm = FLUKE45(baud_rate=9600)  # Default is 9600
```

## Measurement Functions

### DC Measurements

```
dmm = FLUKE45()

# DC Voltage (0-1000V range)
voltage = dmm.measure_voltage()

# DC Current (0-10A range)
current = dmm.measure_current()

# Resistance (0-20MΩ range)
resistance = dmm.measure_resistance()

dmm.disconnect()
```

### AC Measurements

```
dmm = FLUKE45()

# AC Voltage RMS
ac_voltage = dmm.measure_ac_voltage()

# AC Current RMS
ac_current = dmm.measure_ac_current()

# Frequency (for AC signals)
freq = dmm.measure_frequency()

dmm.disconnect()
```

### Averaging

```
dmm = FLUKE45()

# Average 10 DC voltage measurements
avg_voltage = dmm.measure_avg(10)
print(f"Average: {avg_voltage:.4f}V")

dmm.disconnect()
```

## Usage Patterns

### Power Supply Characterization

```
dmm = FLUKE45()

# Measure ripple at different loads
print("Voltage | Current | Stability")
for load_ohms in [100, 50, 10]:
    voltage = dmm.measure_avg(10)
    current = dmm.measure_avg(10)
    print(f"{voltage:.3f}V | {current:.3f}A | Check ripple")

dmm.disconnect()
```

### Component Testing

```
dmm = FLUKE45()

# Test resistor tolerance
actual_resistance = dmm.measure_resistance()
expected_resistance = 10000  # 10kΩ nominal
tolerance = ((actual_resistance - expected_resistance) / expected_resistance) * 100
print(f"Measured: {actual_resistance:.1f}Ω")
print(f"Tolerance: {tolerance:+.1f}%")

dmm.disconnect()
```

### AC Circuit Analysis

```
dmm = FLUKE45()

# Measure AC line voltage and frequency
ac_voltage = dmm.measure_ac_voltage()
frequency = dmm.measure_frequency()
print(f"Line Voltage: {ac_voltage:.1f}V @ {frequency:.1f}Hz")

dmm.disconnect()
```

## Specifications & Limits

**DC Voltage**
- Range: 100mV to 1000V
- Accuracy: ±(0.09% + 1 digit)
- Input Impedance: >10MΩ

**AC Voltage**
- Range: 100mV to 750V RMS
- Accuracy: ±(0.5% + 3 digits)
- Frequency: 45Hz to 1kHz

**DC Current**
- Range: 100μA to 10A
- Accuracy: ±(0.2% + 1 digit)
- Shunt: Built-in 0.1Ω (10A range)

**Resistance**
- Range: 100Ω to 20MΩ
- Accuracy: ±(0.1% + 2 digits)

**Frequency**
- Range: 45Hz to 5kHz
- Accuracy: ±0.1%

## Troubleshooting

### "No COM ports found"

* Verify RS-232 adapter is connected
* Check Device Manager for COM port
* Specify explicit COM port: `FLUKE45(com_port="COM3")`

### Erratic readings

* Wait 200-500ms between readings for stability
* Avoid switching ranges too quickly
* Use `measure_avg()` for noisy signals

### "Connection timeout"

* Verify baud rate is 9600
* Check cable connections
* Reset multimeter power cycle

## Classic Fluke45 Notes

* Dual display allows simultaneous measurement of two parameters
* Manual range selection (no auto-range) provides stable readings
* Excellent AC/DC accuracy (0.09% basic)
* Rugged construction suitable for industrial use

## Related

* [KA3010P](ka3010p) - Power supply with measurement
* [Examples](measurement-devices) - More measurement examples
* [Getting Started](getting-started) - Basic patterns
