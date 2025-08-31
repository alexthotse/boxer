# Contributing to Boxer

First off, thank you for considering contributing to Boxer! It's people like you that make Boxer such a great tool. We welcome any form of contribution, from reporting bugs and suggesting features to writing code and improving documentation.

## Where to Start?

If you're new to the project, here are a few ways you can get started:

- **Issues:** Check out the [issues page](https://github.com/dphilla/boxer/issues) for bug reports and feature requests. Issues tagged with "good first issue" are a great place to start.
- **Documentation:** Our documentation can always be improved. If you find something that is unclear or could be explained better, please feel free to open an issue or a pull request.
- **Examples:** We're always looking for new examples of how to use Boxer with different languages and frameworks. If you have an idea for an example, please open an issue to discuss it.

## How to Contribute

### Reporting Bugs

If you find a bug, please open an issue on our [issues page](https://github.com/dphilla/boxer/issues). Please include as much detail as possible, including:

- A clear and descriptive title.
- A description of the bug and the expected behavior.
- Steps to reproduce the bug.
- Your operating system and `box` version.

### Suggesting Features

If you have an idea for a new feature, please open an issue on our [issues page](https://github.com/dphilla/boxer/issues). Please include:

- A clear and descriptive title.
- A detailed description of the proposed feature and why it would be useful.
- Any examples or mockups that could help illustrate the feature.

### Submitting Pull Requests

1.  **Fork the repository:** Click the "Fork" button at the top right of the [repository page](https://github.com/dphilla/boxer).
2.  **Clone your fork:** `git clone https://github.com/YOUR_USERNAME/boxer.git`
3.  **Create a new branch:** `git checkout -b my-feature-branch`
4.  **Make your changes:** Make your changes to the code or documentation.
5.  **Build and test:** Make sure your changes don't break anything by building and testing the `box` tool.
    ```bash
    cd box
    cargo build
    cargo test
    ```
6.  **Commit your changes:** `git commit -m "feat: a brief description of your feature"`
    - We use the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification for our commit messages. Please follow this specification.
7.  **Push to your fork:** `git push origin my-feature-branch`
8.  **Open a pull request:** Go to the [pull requests page](https://github.com/dphilla/boxer/pulls) and click "New pull request".

## Development Setup

The `box` tool is a standard Rust project. You will need to have Rust and Cargo installed to work on it. You can find instructions on how to install Rust [here](https://www.rust-lang.org/tools/install).

Once you have Rust installed, you can build the project and run the tests with the following commands:

```bash
cd box
cargo build
cargo test
```

## Code of Conduct

We have a [Code of Conduct](CODE_OF_CONDUCT.md) that we expect all contributors to adhere to. Please be respectful and considerate of others.

Thank you for your contributions!
