# `src/quatrex/core/quatrex_config.py`

## Overview

This file defines the configuration objects for a `quatrex` simulation. It uses the `pydantic` library to create strongly-typed configuration models that can be easily parsed from TOML files. This ensures that the configuration is valid and provides default values for many parameters.

## Key Components

### `SCSPConfig`

A `pydantic` model for the self-consistent Schrödinger-Poisson loop.

### `SCBAConfig`

A `pydantic` model for the self-consistent Born approximation.

### `PoissonConfig`

A `pydantic` model for the Poisson solver.

### `MemoizerConfig`

A `pydantic` model for memoizing wrappers to speed up fixed-point iterations.

### `SolverConfig`

A `pydantic` model for the system solver.

### `OBCConfig`

A `pydantic` model for the open-boundary condition (OBC) solvers.

### `LyapunovConfig`

A `pydantic` model for solving the Lyapunov equation.

### `ElectronConfig`

A `pydantic` model for the electronic subsystem solver.

### `CoulombScreeningConfig`

A `pydantic` model for the Coulomb screening solver.

### `PhotonConfig`

A `pydantic` model for the optical degrees of freedom.

### `PhononConfig`

A `pydantic` model for the thermal degrees of freedom.

### `OutputConfig`

A `pydantic` model for the output options.

### `DeviceConfig`

A `pydantic` model for the device geometry.

### `QuatrexConfig`

The top-level `pydantic` model that aggregates all other configuration models.

### `parse_config(config_file)`

A function that parses a TOML configuration file and returns a `QuatrexConfig` object.

## Important Variables/Constants

There are no critical variables or constants defined in this file.

## Usage Examples

```toml
# quatrex_config.toml
[device]
transport_direction = "x"

[electron]
fermi_level = 0.0
```

```python
from pathlib import Path
from quatrex.core.quatrex_config import parse_config

config_path = Path("quatrex_config.toml")
quatrex_config = parse_config(config_path)
```

## Dependencies and Interactions

- **`pydantic`**: The library used to create the configuration models.
- **`tomllib`**: The library used to parse TOML configuration files.
- **`numpy`**: Used for numerical operations.

This file is a critical part of the `quatrex` core, as it provides a robust and flexible way to configure a simulation.
