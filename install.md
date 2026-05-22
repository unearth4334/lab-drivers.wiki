_Auto-generated from MkDocs render output in the main repository (including mkdocstrings). Edit source files, not the Wiki directly._

# Install Instructions

## Requirements

* Python 3.9+
* Optional: VISA runtime for VISA-connected instruments

## Install from GitHub

The simplest way to install `lab-drivers` into any project environment is directly from GitHub using pip.

Replace `v0.1.0` with the [latest tagged release](https://github.com/unearth4334/lab-drivers/releases) if a newer version is available.

**Latest release (recommended):**

```
pip install "lab-drivers[visa] @ git+https://github.com/unearth4334/lab-drivers.git@v0.1.0"
```

**Specific extras:**

```
# VISA instruments only
pip install "lab-drivers[visa] @ git+https://github.com/unearth4334/lab-drivers.git@v0.1.0"

# Serial instruments only
pip install "lab-drivers[serial] @ git+https://github.com/unearth4334/lab-drivers.git@v0.1.0"

# All extras
pip install "lab-drivers[all] @ git+https://github.com/unearth4334/lab-drivers.git@v0.1.0"
```

## Add as a project dependency

**`pyproject.toml`** — add to your `[project]` dependencies:

```
[project]
dependencies = [
  "lab-drivers[visa] @ git+https://github.com/unearth4334/lab-drivers.git@v0.1.0",
]
```

**`requirements.txt`:**

```
lab-drivers[visa] @ git+https://github.com/unearth4334/lab-drivers.git@v0.1.0
```

Then install normally:

```
pip install -r requirements.txt
```

## Local / editable install

For development or contributing to this repository:

```
git clone https://github.com/unearth4334/lab-drivers.git
cd lab-drivers
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -e ".[all]"
```

## Verify

```
from lab_drivers.drivers.visa import DMM6500

device = DMM6500(auto_connect=False)
print(device.__class__.__name__)
```

Go to [API Reference](index) to select a specific driver.
