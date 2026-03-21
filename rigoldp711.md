_Auto-generated from MkDocs render output in the main repository (including mkdocstrings). Edit source files, not the Wiki directly._

# RigolDP711

Programmable DC Power Supply with serial RS-232 connectivity.

## Device Specifications

| Parameter | Specification |
| --- | --- |
| Model | Rigol DP711 |
| Voltage Range | 0-30V |
| Current Range | 0-5A |
| Interface | RS-232 (USB adapter) |
| Specs | Low-noise, isolated output |

## Overview

The RigolDP711 driver provides comprehensive control of the Rigol DP711 programmable DC power supply via USB-to-RS232 adapter.

## Quick Start

```
from lab_drivers.drivers.serial import RigolDP711

# Auto-connect to DP711
psu = RigolDP711()

# Set voltage and current
psu.set_voltage(12.0)
psu.set_current(2.5)
psu.turn_on()

# Measure
voltage = psu.measure_voltage()
current = psu.measure_current()
print(f"Output: {voltage:.2f}V @ {current:.3f}A")

# Cleanup
psu.turn_off()
psu.disconnect()
```

## Supported Commands

| Command | Function | Returns |
| --- | --- | --- |
| `set_voltage(v)` | Set output voltage (V) | - |
| `set_current(i)` | Set current limit (A) | - |
| `measure_voltage()` | Read actual voltage | float (V) |
| `measure_current()` | Read actual current | float (A) |
| `turn_on()` / `turn_off()` | Enable/disable output | - |
| `set_output_state(state)` | Set output on/off | - |
| `get("voltage")` | Generic voltage getter | float (V) |
| `get("current")` | Generic current getter | float (A) |

## API Reference

## `lab_drivers.drivers.serial.RigolDP711`

### Rigol DP711 Programmable DC Power Supply Driver

Driver for Rigol DP711 power supply with serial (RS-232) connectivity.

### `RigolDP711(auto_connect=True, com_port=None, baud_rate=9600)`

Driver for Rigol DP711 Programmable DC Power Supply.

This class provides methods for connecting to and controlling a
DP711 power supply via RS-232 serial interface (USB-to-RS232 adapter).

Features

* Auto-detection of USB-to-serial ports
* Voltage and current measurement/control
* Output enable/disable
* Simple command-based interface

Basic Usage

```
from lab_drivers.drivers.serial.RigolDP711 import RigolDP711

# Auto-connect to first available DP711
psu = RigolDP711()

# Set voltage and enable output
psu.set_voltage(12.0)
psu.set_current(2.5)
psu.turn_on()

# Measure
v = psu.measure_voltage()
i = psu.measure_current()
print(f"Voltage: {v:.3f}V, Current: {i:.3f}A")

# Clean up
psu.turn_off()
psu.disconnect()
```

Initialize RigolDP711 driver.

Args:
auto\_connect: Automatically connect to device on initialization
com\_port: Optional explicit COM port (e.g., 'COM4', '/dev/ttyUSB0')
baud\_rate: Serial baud rate (default: 9600)

Source code in `src/lab_drivers/drivers/serial/RigolDP711.py`

|  |  |
| --- | --- |
| ``` 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 ``` | ``` def __init__(self, auto_connect: bool = True, com_port: Optional[str] = None, baud_rate: int = 9600):     """     Initialize RigolDP711 driver.      Args:         auto_connect: Automatically connect to device on initialization         com_port: Optional explicit COM port (e.g., 'COM4', '/dev/ttyUSB0')         baud_rate: Serial baud rate (default: 9600)     """     init(autoreset=True)      self.ser: Optional[serial.Serial] = None     self.address: Optional[str] = None     self.status: str = "Not Connected"     self.identity: Optional[str] = None     self._com_port_hint: Optional[str] = com_port     self._baud_rate: int = baud_rate      if auto_connect:         self.connect(com_port=com_port, baud_rate=baud_rate) ``` |

#### `connect(com_port=None, baud_rate=9600)`

Establish connection to RigolDP711 power supply.

Args:
com\_port: Optional serial port (for example, `"COM4"` or `"/dev/ttyUSB0"`).
baud\_rate: Serial baud rate.

Returns:
None

Example:
>>> psu = RigolDP711(auto\_connect=False)
>>> psu.connect(com\_port="/dev/ttyUSB0")

Source code in `src/lab_drivers/drivers/serial/RigolDP711.py`

|  |  |
| --- | --- |
| ```  88  89  90  91  92  93  94  95  96  97  98  99 100 101 102 103 104 105 106 107 108 109 110 111 112 113 114 115 116 117 118 119 120 121 122 123 124 125 126 127 128 129 130 131 132 133 134 135 136 137 138 139 140 141 142 143 144 145 146 147 148 149 150 151 152 153 154 155 156 157 158 159 160 161 162 163 164 165 166 167 168 169 170 171 172 173 174 175 176 177 178 179 180 181 182 183 ``` | ``` def connect(self, com_port: Optional[str] = None, baud_rate: int = 9600) -> None:     """     Establish connection to RigolDP711 power supply.      Args:         com_port: Optional serial port (for example, ``"COM4"`` or ``"/dev/ttyUSB0"``).         baud_rate: Serial baud rate.      Returns:         None      Example:         >>> psu = RigolDP711(auto_connect=False)         >>> psu.connect(com_port="/dev/ttyUSB0")     """     # Try explicit COM port first     explicit_port = com_port or self._com_port_hint      # Try environment variable     if explicit_port is None:         try:             explicit_port = os.environ.get('DP711_COM_PORT')         except Exception:             pass      # Prompt user to select COM port     if explicit_port is None:         ports = serial.tools.list_ports.comports()         if not ports:             raise ConnectionError(_ERROR_STYLE + "No COM ports found")          print("\nAvailable COM ports:")         for i, port in enumerate(ports, start=1):             print(f"  {i}. {port.device} - {port.description}")          while True:             try:                 selection = int(input("Select COM port for Rigol DP711 (1, 2, ...): "))                 if 1 <= selection <= len(ports):                     explicit_port = ports[selection - 1].device                     os.environ['DP711_COM_PORT'] = explicit_port                     break                 print(_ERROR_STYLE + "Invalid selection")             except ValueError:                 print(_ERROR_STYLE + "Invalid input. Enter a number.")      # Open serial connection     try:         self.ser = serial.Serial(             explicit_port,             baud_rate,             bytesize=serial.EIGHTBITS,             parity=serial.PARITY_NONE,             stopbits=serial.STOPBITS_ONE,             xonxoff=False,             rtscts=False,             dsrdtr=False,             timeout=2,         )         self.address = explicit_port          # Assert DTR + RTS         self.ser.dtr = True         self.ser.rts = True         time.sleep(0.05)          # Flush buffers         self.ser.reset_input_buffer()         self.ser.reset_output_buffer()         time.sleep(0.1)          # Try \r\n first (Rigol standard), fall back to \n         self.identity = None         for terminator in (b'\r\n', b'\n'):             self.ser.reset_input_buffer()             self.ser.write(b'*IDN?' + terminator)             self.ser.flush()             time.sleep(_IDN_DELAY)              n = self.ser.in_waiting             raw = self.ser.read(n) if n > 0 else b''             candidate = raw.decode('ascii', errors='ignore').strip()             if len(candidate) >= 5:                 self.identity = candidate                 break          if not self.identity:             raise ConnectionError(_ERROR_STYLE + "Device not responding with valid identity")          self.status = "Connected"         print(_SUCCESS_STYLE + f"Connected to {self.identity}")      except serial.SerialException as e:         raise ConnectionError(_ERROR_STYLE + f"Failed to connect to {explicit_port}: {e}")     except Exception as e:         raise ConnectionError(_ERROR_STYLE + f"Unexpected error connecting to {explicit_port}: {e}") ``` |

#### `disconnect()`

Close the serial connection to the device.

Returns:
None

Example:
>>> psu.disconnect()

Source code in `src/lab_drivers/drivers/serial/RigolDP711.py`

|  |  |
| --- | --- |
| ``` 185 186 187 188 189 190 191 192 193 194 195 196 197 198 199 200 201 202 203 ``` | ``` def disconnect(self) -> None:     """     Close the serial connection to the device.      Returns:         None      Example:         >>> psu.disconnect()     """     if self.ser is not None and self.ser.is_open:         try:             self.ser.close()         finally:             print(f"\rDisconnected from Rigol DP711 at {self.address}")             self.ser = None      self.status = "Not Connected"     self.address = None ``` |

#### `get(item, channel=1)`

Retrieve a measurement value by item name.

Args:
item: Measurement selector. Supported values are `"CURR"`, `"CURRENT"`,
`"VOLT"`, and `"VOLTAGE"` (case-insensitive).
channel: Unused placeholder for API compatibility.

Returns:
Measurement value in base SI units (A or V).

Raises:
ValueError: If `item` is not supported.
ConnectionError: If the device is not connected.

Example:
>>> volts = psu.get("VOLT")
>>> amps = psu.get("CURRENT")

Source code in `src/lab_drivers/drivers/serial/RigolDP711.py`

|  |  |
| --- | --- |
| ``` 228 229 230 231 232 233 234 235 236 237 238 239 240 241 242 243 244 245 246 247 248 249 250 251 252 253 254 255 256 257 258 259 260 261 262 263 264 265 ``` | ``` def get(self, item: str, channel: int = 1) -> float:     """     Retrieve a measurement value by item name.      Args:         item: Measurement selector. Supported values are ``"CURR"``, ``"CURRENT"``,             ``"VOLT"``, and ``"VOLTAGE"`` (case-insensitive).         channel: Unused placeholder for API compatibility.      Returns:         Measurement value in base SI units (A or V).      Raises:         ValueError: If ``item`` is not supported.         ConnectionError: If the device is not connected.      Example:         >>> volts = psu.get("VOLT")         >>> amps = psu.get("CURRENT")     """     self._chk()      item_upper = item.strip().upper()      items = {         "CURR": self.measure_current,         "CURRENT": self.measure_current,         "VOLT": self.measure_voltage,         "VOLTAGE": self.measure_voltage     }      if item_upper not in items:         raise ValueError(             _ERROR_STYLE + f"Invalid item '{item}'. "             f"Valid items: {', '.join(items.keys())}"         )      return items[item_upper]() ``` |

#### `set_voltage(voltage)`

Set the output voltage setpoint.

Args:
voltage: Target voltage in volts. Valid range is 0 to 30.

Returns:
None

Raises:
ValueError: If `voltage` is outside the supported range.
ConnectionError: If the device is not connected.

Example:
>>> psu.set\_voltage(12.0)

Source code in `src/lab_drivers/drivers/serial/RigolDP711.py`

|  |  |
| --- | --- |
| ``` 267 268 269 270 271 272 273 274 275 276 277 278 279 280 281 282 283 284 285 286 287 288 289 290 ``` | ``` def set_voltage(self, voltage: float) -> None:     """     Set the output voltage setpoint.      Args:         voltage: Target voltage in volts. Valid range is 0 to 30.      Returns:         None      Raises:         ValueError: If ``voltage`` is outside the supported range.         ConnectionError: If the device is not connected.      Example:         >>> psu.set_voltage(12.0)     """     self._chk()      if not 0 <= voltage <= 30:         raise ValueError(_ERROR_STYLE + f"Voltage {voltage}V out of range (0-30V)")      command = f':VOLT {voltage:.3f}'     self._write(command) ``` |

#### `set_current(current)`

Set the output current limit.

Args:
current: Current limit in amperes. Valid range is 0 to 5.

Returns:
None

Raises:
ValueError: If `current` is outside the supported range.
ConnectionError: If the device is not connected.

Example:
>>> psu.set\_current(1.5)

Source code in `src/lab_drivers/drivers/serial/RigolDP711.py`

|  |  |
| --- | --- |
| ``` 292 293 294 295 296 297 298 299 300 301 302 303 304 305 306 307 308 309 310 311 312 313 314 315 ``` | ``` def set_current(self, current: float) -> None:     """     Set the output current limit.      Args:         current: Current limit in amperes. Valid range is 0 to 5.      Returns:         None      Raises:         ValueError: If ``current`` is outside the supported range.         ConnectionError: If the device is not connected.      Example:         >>> psu.set_current(1.5)     """     self._chk()      if not 0 <= current <= 5:         raise ValueError(_ERROR_STYLE + f"Current {current}A out of range (0-5A)")      command = f':CURR {current:.3f}'     self._write(command) ``` |

#### `measure_voltage()`

Measure the actual output voltage.

Returns:
Measured output voltage in volts.

Raises:
ValueError: If the returned value cannot be parsed.
ConnectionError: If the device is not connected.

Example:
>>> voltage = psu.measure\_voltage()

Source code in `src/lab_drivers/drivers/serial/RigolDP711.py`

|  |  |
| --- | --- |
| ``` 317 318 319 320 321 322 323 324 325 326 327 328 329 330 331 332 333 334 335 ``` | ``` def measure_voltage(self) -> float:     """     Measure the actual output voltage.      Returns:         Measured output voltage in volts.      Raises:         ValueError: If the returned value cannot be parsed.         ConnectionError: If the device is not connected.      Example:         >>> voltage = psu.measure_voltage()     """     try:         response = self._query(':MEAS:VOLT?')         return float(response)     except ValueError as e:         raise ValueError(_ERROR_STYLE + f"Failed to parse voltage measurement: {e}") ``` |

#### `measure_current()`

Measure the actual output current.

Returns:
Measured output current in amperes.

Raises:
ValueError: If the returned value cannot be parsed.
ConnectionError: If the device is not connected.

Example:
>>> current = psu.measure\_current()

Source code in `src/lab_drivers/drivers/serial/RigolDP711.py`

|  |  |
| --- | --- |
| ``` 337 338 339 340 341 342 343 344 345 346 347 348 349 350 351 352 353 354 355 ``` | ``` def measure_current(self) -> float:     """     Measure the actual output current.      Returns:         Measured output current in amperes.      Raises:         ValueError: If the returned value cannot be parsed.         ConnectionError: If the device is not connected.      Example:         >>> current = psu.measure_current()     """     try:         response = self._query(':MEAS:CURR?')         return float(response)     except ValueError as e:         raise ValueError(_ERROR_STYLE + f"Failed to parse current measurement: {e}") ``` |

#### `set_output_state(state)`

Enable or disable the power supply output.

Args:
state: `True` to enable output, `False` to disable output.

Returns:
None

Raises:
ConnectionError: If the device is not connected.

Example:
>>> psu.set\_output\_state(True)

Source code in `src/lab_drivers/drivers/serial/RigolDP711.py`

|  |  |
| --- | --- |
| ``` 357 358 359 360 361 362 363 364 365 366 367 368 369 370 371 372 373 374 375 376 377 378 379 380 381 382 ``` | ``` def set_output_state(self, state: bool) -> None:     """     Enable or disable the power supply output.      Args:         state: ``True`` to enable output, ``False`` to disable output.      Returns:         None      Raises:         ConnectionError: If the device is not connected.      Example:         >>> psu.set_output_state(True)     """     self._chk()      if state:         command = ':OUTP ON'         print(_SUCCESS_STYLE + "Rigol DP711 output: ON")     else:         command = ':OUTP OFF'         print(_SUCCESS_STYLE + "Rigol DP711 output: OFF")      self._write(command) ``` |

#### `turn_on()`

Turn on the power supply output.

Returns:
None

Example:
>>> psu.turn\_on()

Source code in `src/lab_drivers/drivers/serial/RigolDP711.py`

|  |  |
| --- | --- |
| ``` 384 385 386 387 388 389 390 391 392 393 394 ``` | ``` def turn_on(self) -> None:     """     Turn on the power supply output.      Returns:         None      Example:         >>> psu.turn_on()     """     self.set_output_state(True) ``` |

#### `turn_off()`

Turn off the power supply output.

Returns:
None

Example:
>>> psu.turn\_off()

Source code in `src/lab_drivers/drivers/serial/RigolDP711.py`

|  |  |
| --- | --- |
| ``` 396 397 398 399 400 401 402 403 404 405 406 ``` | ``` def turn_off(self) -> None:     """     Turn off the power supply output.      Returns:         None      Example:         >>> psu.turn_off()     """     self.set_output_state(False) ``` |

## Connection Methods

### Auto-Detection

```
psu = RigolDP711()  # Auto-finds first available DP711
```

### Explicit COM Port

```
psu = RigolDP711(com_port="/dev/ttyUSB0")  # Linux
psu = RigolDP711(com_port="COM3")          # Windows
```

### Environment Variable

```
export DP711_COM_PORT=/dev/ttyUSB0
```

Then:

```
psu = RigolDP711()  # Uses environment variable
```

## Usage Patterns

### Voltage/Current Sweep

```
psu = RigolDP711()
psu.turn_on()

voltages = [5, 10, 15, 20, 25, 30]
for v in voltages:
    psu.set_voltage(v)
    i = psu.measure_current()
    print(f"{v}V: {i:.3f}A")

psu.turn_off()
psu.disconnect()
```

### Load Testing

```
psu = RigolDP711()
psu.set_voltage(12.0)
psu.set_current(5.0)
psu.turn_on()

# Monitor for 1 minute
import time
start = time.time()
while time.time() - start < 60:
    v = psu.measure_voltage()
    i = psu.measure_current()
    p = v * i
    print(f"V:{v:.2f}V I:{i:.3f}A P:{p:.2f}W")
    time.sleep(1)

psu.turn_off()
psu.disconnect()
```

## Troubleshooting

### "No COM ports found"

* Verify USB adapter is connected
* Check device manager for COM port
* Specify explicit COM port: `RigolDP711(com_port="COM3")`

### Connection drops

* Try longer inter-command delays: `psu.ser.timeout = 3`
* Check USB cable quality
* Restart the power supply

### Incorrect readings

* Ensure power supply is stable (wait 10-30 seconds after power-on)
* Check for voltage divider/adapter cables
* Verify with manual measurement on device

## Related

* [KA3010P](ka3010p) - Alternative 0-30V/0-10A power supply
* [Getting Started](getting-started) - Basic patterns
* [Examples](power-supplies) - More power supply examples
