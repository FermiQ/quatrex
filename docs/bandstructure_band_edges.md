# `src/quatrex/bandstructure/band_edges.py`

## Overview

This file contains functions for finding the band edges of a material. The band edges are the minimum energy of the conduction band and the maximum energy of the valence band. This information is crucial for understanding the electronic properties of a material.

## Key Components

### `get_block(coo, block_sizes, block_offsets, index)`

Extracts a dense block from a COO-formatted sparse matrix.

### `find_dos_peaks(dos, energies)`

Computes the band edges from the density of states (DOS). It finds the peaks in the DOS and returns the corresponding energies.

### `_compute_eigenvalues(hamiltonian, overlap, potential, sigma_retarded, ind, side, band_edge_config)`

A helper function that computes the eigenvalues for the left or right contact.

### `find_renormalized_eigenvalues(hamiltonian, overlap, potential, sigma_retarded, energies, conduction_band_guesses, mid_gap_energies, num_ref_iterations, band_edge_config)`

Computes the renormalized eigenvalues for the left and right contacts. This is an iterative process that refines the initial guess for the conduction band edge.

### `find_band_edges(e_0, mid_gap_energy)`

Partitions the band edges into valence and conduction bands based on a mid-gap energy.

### `local_band_edges(electron_ldos, energies, mid_gap_energies)`

Computes the band edges from the local density of states (LDOS).

## Important Variables/Constants

### `profiler`

An instance of the `Profiler` class used to profile the functions in this file.

## Usage Examples

```python
from qttools import xp
from quatrex.bandstructure.band_edges import find_dos_peaks

dos = xp.array([0.1, 0.2, 1.0, 0.3, 0.1])
energies = xp.array([-1.0, -0.5, 0.0, 0.5, 1.0])
band_edges = find_dos_peaks(dos, energies)
# band_edges will be close to [0.0]
```

## Dependencies and Interactions

- **`qttools`**: Provides fundamental data structures and utilities, such as `NDArray`, `DSDBSparse`, and communication tools.
- **`scipy`** or **`cupyx`**: Used for finding peaks in the density of states.
- **`quatrex.core.compute_config.BandEdgeConfig`**: Provides configuration for the band edge calculations.

This file is a key part of the bandstructure module and is used in simulations that require knowledge of the electronic band structure.
