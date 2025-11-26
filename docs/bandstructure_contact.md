# `src/quatrex/bandstructure/contact.py`

## Overview

This file provides functions for analyzing the electronic band structure of a device contact. It includes functions to compute the band structure, density of states (DOS), and the Fermi level.

## Key Components

### `contact_band_structure(h_10, h_00, h_01, num_k_points=None)`

Computes the band structure of a device contact. It takes the Hamiltonian elements as input and returns the eigenvalues as a function of the wave vector `k`.

### `contact_dos(e_k, energies)`

Computes the density of states (DOS) of a device contact from the eigenvalues `e_k`.

### `contact_fermi_level(temperature, dos, energies, doping_density, midgap_energy)`

Computes the Fermi level of a device contact by minimizing the difference between the electron and hole concentrations, taking into account the doping density.

## Important Variables/Constants

There are no critical variables or constants defined in this file.

## Usage Examples

```python
from qttools import xp
from quatrex.bandstructure.contact import contact_band_structure, contact_dos, contact_fermi_level

# Assume h_10, h_00, h_01 are Hamiltonian elements
e_k = contact_band_structure(h_10, h_00, h_01, num_k_points=101)
energies = xp.linspace(-2, 2, 201)
dos = contact_dos(e_k, energies)
fermi_level = contact_fermi_level(300.0, dos, energies, 1e18, 0.0)
```

## Dependencies and Interactions

- **`numpy`**: Used for numerical operations.
- **`qttools`**: Provides fundamental data structures and utilities, such as `NDArray`.
- **`scipy.optimize.minimize_scalar`**: Used to find the Fermi level.
- **`quatrex.core.statistics.fermi_dirac`**: The Fermi-Dirac distribution function.

This file is a key part of the bandstructure module and is used to characterize the electronic properties of device contacts.
