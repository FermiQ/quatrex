# `src/quatrex/core/observables.py`

## Overview

This file provides functions for computing physical observables from the results of a `quatrex` simulation. These observables include the electron density and various types of currents.

## Key Components

### `get_block(coo, block_sizes, block_offsets, index)`

Extracts a dense block from a COO-formatted sparse matrix.

### `density(x, overlap=None)`

Computes the electron density from the Green's function `x` and the overlap matrix. The density is the imaginary part of the diagonal of the Green's function.

### `contact_currents(x_lesser, x_greater, sigma_obc_blocks)`

Computes the currents at the contacts of the device.

### `device_current(x_lesser, operator)`

Computes the current flowing through the device.

## Important Variables/Constants

There are no critical variables or constants defined in this file.

## Usage Examples

```python
from qttools.datastructures import DSDBSparse
from quatrex.core.observables import density, contact_currents

# Assume x_lesser and x_greater are DSDBSparse Green's functions
# and sigma_obc_blocks is an OBCBlocks object.
electron_density = density(x_lesser)
left_current, right_current = contact_currents(x_lesser, x_greater, sigma_obc_blocks)
```

## Dependencies and Interactions

- **`qttools`**: Provides fundamental data structures and utilities, such as `NDArray`, `DSDBSparse`, and communication tools.
- **`scipy.sparse`**: Used for sparse matrix operations.

This file is a key part of the `quatrex` core, as it provides the tools to extract meaningful physical quantities from the simulation results.
