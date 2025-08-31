# AGENTS.md

This file provides instructions for AI agents working with the Boxer codebase.

## Project Overview

Boxer is an open-source project that reimagines cloud computing by transitioning from traditional container technology to WebAssembly (Wasm) based distributions, known as "Boxes". The goal is to provide a more efficient, secure, and portable way to run applications in the cloud.

The core of the project is the `box` command-line tool, which is written in Rust. This tool can take a `Dockerfile` as input and produce a Wasm module as output.

## Directory Structure

- `.github/`: Contains GitHub Actions workflows for CI/CD.
- `box/`: The source code for the `box` command-line tool.
  - `src/`: The Rust source code.
  - `Cargo.toml`: The Rust project manifest.
  - `README.md`: Detailed documentation on the supported `Dockerfile` directives.
- `boxer.dev/`: The source code for the project's website.
- `examples/`: Example projects demonstrating how to use Boxer with different languages.
  - `c/`: C example.
  - `python/`: Python example.
  - `ruby/`: Ruby example.
- `README.md`: The main README file for the project.

## Development

### Building the `box` tool

The `box` tool is a standard Rust project. To build it, navigate to the `box` directory and use `cargo`.

```bash
cd box
cargo build
```

### Running Tests

The tests for the `box` tool are also in the `box` directory and can be run with `cargo`.

```bash
cd box
cargo test
```

### Working with Examples

The `examples` directory contains subdirectories for different languages. Each subdirectory contains an example project and a `README.md` file with instructions on how to run the example.

## Agent Guidelines

- When asked to work with an example, first read the `README.md` in the corresponding example directory.
- Before making changes to the `box` tool, make sure you understand the code in the `box/src` directory and the supported `Dockerfile` directives in `box/README.md`.
- When adding a new feature, please also add a corresponding example in the `examples` directory.
- Ensure that any changes to the `box` tool pass all the tests before submitting.
- When creating new documentation, please try to match the style and tone of the existing documentation.
- Do not commit changes to the `boxer.dev` website without explicit permission. The website is managed separately.
- Always check the root `README.md` and this `AGENTS.md` file for the latest information and guidelines.
