_Auto-generated from MkDocs render output in the main repository (including mkdocstrings). Edit source files, not the Wiki directly._

# Lab Drivers Reference

`v0.2.2` — Reusable Python drivers for VISA and serial lab instruments.

## Fast path

1. Install dependencies from [Install Instructions](install-instructions).
2. Open [API Reference](index).
3. Pick a driver and use the generated class/method docs.

## Drivers at a glance

| Driver | Interface | Instrument type |
| --- | --- | --- |
| [BK2831E](bk2831e) | Serial | Digital multimeter |
| [DL3021](dl3021) | VISA | Electronic load |
| [DMM6500](dmm6500) | VISA | Digital multimeter |
| [DP832](dp832) | VISA | DC power supply |
| [FLUKE45](fluke45) | Serial | Digital multimeter |
| [KA3010P](ka3010p) | Serial | DC power supply |
| [Keysight34460A](keysight34460a) | VISA | Digital multimeter |
| [KeysightMSOX4154A](keysightmsox4154a) | VISA | Mixed-signal oscilloscope |
| [KS33500B](ks33500b) | VISA | Waveform generator |
| [RigolDP711](rigoldp711) | Serial | DC power supply |
| [RigolDP832](rigoldp832) | VISA | DC power supply |
| [RigolDS1054Z](rigolds1054z) | VISA | Digital oscilloscope |
| [RigolDS7034](rigolds7034) | VISA | Digital oscilloscope |
| [RSA3030](rsa3030) | VISA | Spectrum analyser |
| [StanfordPS310](stanfordps310) | VISA | HV power supply |
| [TektronixMSO4](tektronixmso4) | VISA | Mixed-signal oscilloscope |
| [U1233A](u1233a) | Serial | Digital multimeter |

## How to read driver docs

* Driver pages are generated from in-code docstrings via mkdocstrings.
* Public methods are the supported command surface.
* Constructor parameters and examples are source-of-truth in the driver module.

## Minimal usage pattern

```
from lab_drivers.drivers.visa import DMM6500

device = DMM6500()
value = device.get("voltage")
print(value)
device.disconnect()
```

```
# Oscilloscopes (KeysightMSOX4154A and TektronixMSO4 share the same API)
from lab_drivers.drivers.visa import TektronixMSO4

scope = TektronixMSO4()
wfm = scope.get_waveform(channel=1)
print(wfm["t"], wfm["y"])  # time axis and scaled voltage samples
scope.disconnect()
```
