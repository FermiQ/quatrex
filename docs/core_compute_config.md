# `src/quatrex/core/compute_config.py`

## Overview

This file defines the configuration objects for controlling the computational details of a `quatrex` simulation. It uses the `pydantic` library to create strongly-typed configuration models that can be easily parsed from TOML files. This ensures that the configuration is valid and provides default values for many parameters.

## Key Components

### `LyapunovConfig`

A `pydantic` model for configuring the Lyapunov solvers.

### `NEVPConfig`

A `pydantic` model for configuring the non-linear eigenvalue problem (NEVP) solvers.

### `BandEdgeConfig`

A `pydantic` model for configuring the eigenvalue-based band-edge tracking.

### `ConvolveConfig`

A `pydantic` model for configuring the FFT convolution.

### `CommConfig`

A `pydantic` model for configuring the communication backend (e.g., MPI, NCCL).

### `ComputeConfig`

The main `pydantic` model that aggregates all the other configuration models. It also handles the configuration of threading and the `DSDBSparse` type.

### `parse_config(config_file)`

A function that parses a TOML configuration file and returns a `ComputeConfig` object.

## Important Variables/Constants

There are no critical variables or constants defined in this file.

## Usage Examples

```toml
# compute_config.toml
[comm]
block_comm_size = 2

[nevp]
eig_compute_location = "cupy"
```

```python
from pathlib import Path
from quatrex.core.compute_config import parse_config

config_path = Path("compute_config.toml")
compute_config = parse_config(config_path)
```

## Dependencies and Interactions

- **`pydantic`**: The library used to create the configuration models.
- **`tomllib`**: The library used to parse TOML configuration files.
- **`numba`**: Used to configure the number of threads for Numba-jitted functions.
- **`qttools`**: Provides the `DSDBSparse` data structures and communication utilities.

This file is a critical part of the `quatrex` core, as it provides a robust and flexible way to configure the computational aspects of a simulation.
