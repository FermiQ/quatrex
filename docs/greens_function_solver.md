# `src/qttools/greens_function_solver/solver.py`

## Overview

This file defines the abstract base class for Green's function solvers in the `qttools` package. It provides a common interface for different solver implementations, ensuring that they all adhere to the same contract. The primary role of this file is to establish the structure for solvers that perform selected inversion of block-tridiagonal matrices and solve the congruence equation to find lesser and greater Green's functions.

## Key Components

### `OBCBlocks`

A class to hold the Open Boundary Condition (OBC) blocks used in the Green's function solvers. It contains lists of `NDArray` objects for retarded, lesser, and greater Green's functions.

### `GFSolver`

An abstract base class that defines the interface for all Green's function solvers. It has two abstract methods that must be implemented by any concrete subclass.

#### `selected_inv(a, obc_blocks=None, out=None)`

An abstract method that performs selected inversion of a block-tridiagonal matrix `a`.

- **`a`**: The `DSDBSparse` matrix to invert.
- **`obc_blocks`**: An optional `OBCBlocks` object for the OBC blocks.
- **`out`**: An optional preallocated output matrix.

#### `selected_solve(a, sigma_lesser, sigma_greater, obc_blocks=None, out=None, return_retarded=False, return_current=False)`

An abstract method that produces selected elements of the solution to the congruence equation:

\[ X^{\lessgtr} = A^{-1} \Sigma^{\lessgtr} A^{-\dagger} \]

- **`a`**: The `DSDBSparse` matrix to invert.
- **`sigma_lesser`**: The lesser self-energy matrix.
- **`sigma_greater`**: The greater self-energy matrix.
- **`obc_blocks`**: An optional `OBCBlocks` object for the OBC blocks.
- **`out`**: An optional tuple of preallocated output matrices.
- **`return_retarded`**: A boolean to indicate whether to return the retarded Green's function.
- **`return_current`**: A boolean to indicate whether to compute and return the current.

## Important Variables/Constants

There are no critical variables or constants defined in this file.

## Usage Examples

This file contains an abstract base class and is not meant to be used directly. Concrete implementations, such as the `RGF` class in `rgf.py`, should be used instead.

## Dependencies and Interactions

- **`abc`**: Used to create abstract base classes.
- **`qttools.NDArray`**: A custom NumPy array type.
- **`qttools.datastructures.DSDBSparse`**: The data structure for the block-tridiagonal matrices.

This file interacts with other components of the `greens_function_solver` module, such as `rgf.py`, which provides a concrete implementation of the `GFSolver` class.
