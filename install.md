_Auto-generated from MkDocs render output in the main repository (including mkdocstrings). Edit source files, not the Wiki directly._

# Installation

## Requirements

* Python 3.9+
* Optional: VISA runtime for VISA-connected instruments

## Install package

```
python -m venv .venv
source .venv/bin/activate
pip install -e ".[all]"
```

## Optional extras

```
pip install -e ".[serial]"
pip install -e ".[visa]"
```

## Verify

```
from lab_drivers.drivers.visa import DMM6500

device = DMM6500(auto_connect=False)
print(device.__class__.__name__)
```

Go to [API Reference](index) to select a specific driver.
