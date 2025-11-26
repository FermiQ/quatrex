# `src/quatrex/cli/main.py`

## Overview

This file provides the main command-line interface (CLI) for the `quatrex` package. It uses the `typer` library to create a user-friendly CLI with commands for running simulations and fetching examples.

## Key Components

### `secho_header()`

Prints the `quatrex` header to the console.

### `version_callback(value)`

A callback function that prints the version and exits the CLI.

### `run_quatrex(quatrex_config_path, compute_config_path=None)`

Runs a `quatrex` simulation with the given configuration files. It parses the configuration files, initializes the appropriate solver (e.g., `SCBA`), and runs the simulation.

### `run(quatrex_config=None, compute_config=None)`

The `run` command for the CLI. It handles the logic for finding the configuration files and then calls `run_quatrex` to execute the simulation.

### `fetch_example(name, force=False)`

The `fetch-example` command for the CLI. It downloads a preconfigured example by name.

### `main(version=False)`

The main callback for the CLI. It handles the `--version` option.

### `run_cli()`

The entry point for the CLI. It runs the `typer` app.

## Important Variables/Constants

### `HEADER`

A multiline string containing the ASCII art header for the `quatrex` CLI.

### `quatrex_cli`

An instance of the `typer.Typer` class that defines the CLI.

## Usage Examples

```bash
# Run a simulation with the default configuration files
quatrex run

# Run a simulation with a specific configuration file
quatrex run /path/to/quatrex_config.toml

# Fetch an example
quatrex fetch-example my_example
```

## Dependencies and Interactions

- **`typer`**: The library used to create the CLI.
- **`click`**: A dependency of `typer`.
- **`mpi4py`**: Used for MPI communication.
- **`rich`**: Used for rich text formatting in the console.
- **`threadpoolctl`**: Used to control the number of threads used by BLAS libraries.
- **`quatrex.core`**: Provides the core functionality for running simulations.
- **`quatrex.examples`**: Provides functions for fetching and loading examples.

This file is the main entry point for users who interact with `quatrex` from the command line.
