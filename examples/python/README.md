# Example Box with a Python program

This example demonstrates how to run a simple Python web server in a Wasm Box. The server is built with Flask and serves a "Hello, from Boxer!" message.

## How it Works

The `box` tool reads the `Dockerfile` in this directory and uses it to build a Wasm module. The `Dockerfile` uses a multi-stage build to first install the Python dependencies and then copies the application code into a minimal final image.

Boxer intercepts the necessary syscalls to allow the Python application to run in a WebAssembly environment, including networking.

## Building the Box

To build the Wasm Box, run the following command from the root of the repository:

```bash
box build -f examples/python/Dockerfile
```

This will create a `program.wasm` file in the current directory.

## Running the Box

To run the Wasm Box, you will need a Wasm runtime that supports WASI. One popular option is `wasmtime`.

```bash
wasmtime program.wasm
```

This will start the Python web server on port 8080. You can then access it in your browser at `http://localhost:8080`.

## Files

- `main.py`: The Python source code for the web server.
- `Dockerfile`: The Dockerfile used to build the Wasm Box.
- `requirements.txt`: The Python dependencies for the project.
- `README.md`: This file.
