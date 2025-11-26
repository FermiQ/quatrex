# `src/qttools/greens_function_solver/rgf.py`

## Overview

This file provides a concrete implementation of the `GFSolver` abstract base class. The `RGF` class uses the Recursive Green's Function (RGF) method to perform selected inversion of block-tridiagonal matrices and solve the congruence equation for lesser and greater Green's functions. This solver is optimized for performance and includes batching to handle large matrices efficiently.

## Key Components

### `RGF`

A class that implements the `GFSolver` interface using the RGF method.

- **`__init__(self, max_batch_size=100)`**: Initializes the `RGF` solver.
  - **`max_batch_size`**: The maximum batch size to use when inverting the matrix.

- **`selected_inv(self, a, obc_blocks=None, out=None)`**: Performs selected inversion of a block-tridiagonal matrix `a`. This method implements the RGF algorithm with a forward and backward sweep.

- **`selected_solve(self, a, sigma_lesser, sigma_greater, obc_blocks=None, out=None, return_retarded=False, return_current=False)`**: Produces selected elements of the solution to the congruence equation. This method also uses a forward and backward sweep to compute the lesser, greater, and optionally, retarded Green's functions. It can also compute the current using the Meir-Wingreen formula.

## Important Variables/Constants

### `profiler`

An instance of the `Profiler` class used to profile the methods of the `RGF` class. This helps in identifying performance bottlenecks.

## Usage Examples

```python
from qttools.datastructures import DSDBSparse
from qttools.greens_function_solver import RGF

# Assume 'a' is a DSDBSparse matrix
solver = RGF(max_batch_size=50)
inverted_a = solver.selected_inv(a)
```

## Dependencies and Interactions

- **`qttools.NDArray`**: A custom NumPy array type.
- **`qttools.xp`**: A namespace for NumPy or CuPy, depending on the environment.
- **`qttools.datastructures.dsdbsparse.DSDBSparse`**: The data structure for the block-tridiagonal matrices.
- **`qttools.greens_function_solver.solver.GFSolver`**: The abstract base class that `RGF` implements.
- **`qttools.kernels.linalg`**: Provides linear algebra functions.
- **`qttools.profiling.Profiler`**: Used for profiling the solver's methods.
- **`qttools.utils.solvers_utils.get_batches`**: A utility function to get batches for processing.

This file is a key component of the Green's function solver module and is used in simulations that require the calculation of Green's functions.
