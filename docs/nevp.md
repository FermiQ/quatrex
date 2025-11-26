# `src/qttools/nevp/nevp.py`

## Overview

This file defines the abstract base class for non-linear eigenvalue problem (NEVP) solvers in the `qttools` package. It establishes a common interface for different NEVP solver implementations, ensuring that they all follow the same structure and conventions. The main purpose of this file is to define the contract for solving polynomial eigenvalue problems.

## Key Components

### `NEVP`

An abstract base class that defines the interface for all non-linear eigenvalue problem solvers. It contains a single abstract method that must be implemented by any concrete subclass.

#### `__call__(self, a_xx)`

An abstract method that solves the non-linear eigenvalue problem defined by the coefficient blocks `a_xx`. The problem is of the form:

\[ \left( \sum_{n=-b}^{b} a_n w^n \right) v = 0 \]

- **`a_xx`**: A tuple of `NDArray` objects representing the coefficient blocks of the non-linear eigenvalue problem, from lowest to highest order.

The method should return a tuple containing the eigenvalues and the right eigenvectors.

## Important Variables/Constants

There are no critical variables or constants defined in this file.

## Usage Examples

This file contains an abstract base class and is not meant to be used directly. Concrete implementations, such as the `Beyn` class in `beyn.py`, should be used instead.

## Dependencies and Interactions

- **`abc`**: Used to create abstract base classes.
- **`qttools.NDArray`**: A custom NumPy array type.

This file interacts with other components of the `nevp` module, such as `beyn.py`, which provides a concrete implementation of the `NEVP` class.
