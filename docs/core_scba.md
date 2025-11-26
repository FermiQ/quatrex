# `src/quatrex/core/scba.py`

## Overview

This file implements the self-consistent Born approximation (SCBA) solver. The SCBA is an iterative method for calculating the Green's functions of a system, taking into account the effects of interactions. This file contains the main `SCBA` class, which orchestrates the entire simulation, as well as data container classes.

## Key Components

### `SCBAData`

A data container class for the SCBA. It holds all the Green's functions and self-energies required for the simulation.

### `Observables`

A data class for storing the computed observables.

### `SCBA`

The main class for the SCBA solver.

- **`__init__(self, quatrex_config, compute_config=None)`**: Initializes the `SCBA` instance. It sets up the electron, Coulomb screening, photon, and phonon solvers based on the configuration.

- **`run(self)`**: Runs the SCBA to convergence. This is the main loop of the simulation, which iteratively updates the self-energies and Green's functions until a self-consistent solution is found.

- **`_update_sigma(self)`**: Updates the self-energy with a mixing factor.

- **`_has_converged(self)`**: Checks if the SCBA has converged.

- **`_compute_phonon_interaction(self)`**: Computes the phonon interaction.

- **`_compute_photon_interaction(self)`**: Computes the photon interaction.

- **`_compute_coulomb_screening_interaction(self)`**: Computes the Coulomb screening interaction.

- **`_compute_electron_observables(self)`**: Computes electron observables.

- **`_write_iteration_outputs(self, iteration)`**: Writes the output for the current iteration.

## Important Variables/Constants

### `profiler`

An instance of the `Profiler` class used to profile the functions in this file.

## Usage Examples

```python
from quatrex.core.scba import SCBA
from quatrex.core.quatrex_config import parse_config
from quatrex.core.compute_config import ComputeConfig

quatrex_config = parse_config("quatrex_config.toml")
compute_config = ComputeConfig()
scba = SCBA(quatrex_config, compute_config)
scba.run()
```

## Dependencies and Interactions

- **`numpy`**: Used for numerical operations.
- **`mpi4py`**: Used for MPI communication.
- **`qttools`**: Provides fundamental data structures and utilities, such as `NDArray`, `DSDBSparse`, and communication tools.
- **`quatrex.core.compute_config`**: Provides the `ComputeConfig` class.
- **`quatrex.core.quatrex_config`**: Provides the `QuatrexConfig` class.
- **`quatrex.electron`**: Provides the `ElectronSolver` and self-energy classes.
- **`quatrex.coulomb_screening`**: Provides the `CoulombScreeningSolver` and polarization classes.
- **`quatrex.phonon`**: Provides the `PhononSolver` and polarization classes.
- **`quatrex.photon`**: Provides the `PhotonSolver` and polarization classes.

This file is the heart of the `quatrex` simulation engine.
