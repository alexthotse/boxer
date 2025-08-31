# Boxer

<p align="center">
  <p align="center">
    <a href="https://en.wikipedia.org/wiki/Mia_St._John" target="_blank">
      <img src="https://user-images.githubusercontent.com/20820229/164059786-8d082b44-59d6-431a-adf4-993116c8d492.png" alt="Mia St John" width="300"             height="400">
    </a>
  </p>
</p>

**This project is under rapid development**

# Boxer

## Overview
Boxer is an open-source project designed to reimagine cloud computing by transitioning from traditional container technology to WebAssembly (Wasm) based distributions, known as "Boxes" or "Wasm-Boxes".

## Motivation
While containers have been a cornerstone of cloud computing, providing isolated environments for applications, they come with significant drawbacks. They often result in larger, less efficient deployments with slower startup times and rely heavily on the underlying operating system/kernel for security, which can introduce vulnerabilities and platform lock-in.

## Solution: Boxer
Boxer offers a new solution by providing tooling for converting existing containerized workloads and definitions into near-universally deployable Wasm distributions. These "Boxes" offer environments comparable to those provided by containers but are vastly more efficient thanks to the lightweight, sandboxed execution capabilities of WebAssembly.

<p align="center">
  <p align="center">
    <a href="https://boxer.dev" target="_blank">
      <img src="https://github.com/dphilla/wasm-vfs/assets/20820229/4b0309d8-c8ae-427a-8af3-67857a8eebf3" alt="Container and Box" width="400"             height="400">
    </a>
  </p>
</p>


### Key Advantages of WebAssembly:
- **Reduced Overhead:** Wasm's compact binary instruction format ensures lightweight execution, drastically cutting down the overhead seen in traditional containers.
- **Enhanced Performance:** The efficiency of Wasm leads to improved performance and smaller, more efficient deployments, perfectly suited for cloud computing.
- **Superior Security:** Wasm's memory-safe, isolated execution environment provides a higher level of security, independent of the operating system.
- **Run (almost) Everywhere** Wasm can run a anywhere there is a WebAssembly runtime, including browsers, servers, and embedded devices; existing runtimes are available on for a [wide variety of architectures.](https://github.com/appcypher/awesome-wasm-runtimes)

## Example

### Dockerfile ➡ (Wasm)Box

For for this file:

```Dockerfile
FROM scratch
RUN mkdir -p /app
COPY a.out /app
WORKDIR /app
CMD ["/app/a.out"]
```

run  `box build -f Dockerfile`

This will bring in libc interaces (as imports) and create the necessary FS state, thus declaritivey creating a ready-to-run Wasm binary.

## Getting Started

To get started with Boxer, you'll need to have Rust and Cargo installed. You can find instructions on how to install them on the [official Rust website](https://www.rust-lang.org/tools/install).

Once you have Rust installed, you can build the `box` tool with the following commands:

```bash
git clone https://github.com/dphilla/boxer.git
cd boxer/box
cargo build
```

This will create the `box` executable in the `target/debug` directory. You can then use this executable to build your own Wasm Boxes.

## Project Structure

The Boxer repository is organized as follows:

- `.github/`: Contains GitHub Actions workflows for CI/CD.
- `box/`: The source code for the `box` command-line tool.
- `boxer.dev/`: The source code for the project's website.
- `examples/`: Example projects demonstrating how to use Boxer with different languages.
- `README.md`: This file.
- `CONTRIBUTING.md`: Guidelines for contributing to the project.
- `AGENTS.md`: Instructions for AI agents working with the codebase.

For more detailed information, please see the [`AGENTS.md`](AGENTS.md) file.

## Contributing

Contributions are welcome! Please see the [`CONTRIBUTING.md`](CONTRIBUTING.md) file for guidelines on how to contribute to the project.

## License

Boxer is licensed under the MIT License. See the [`LICENSE`](LICENSE) file for more information.
