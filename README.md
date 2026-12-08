# go-vortex

![CI](https://img.shields.io/github/actions/workflow/status/inaniwaudoniw/go-vortex/ci.yml?branch=main&label=CI) ![Python](https://img.shields.io/badge/python-3.9+-blue) ![License](https://img.shields.io/github/license/inaniwaudoniw/go-vortex?color=blue) ![Version](https://img.shields.io/badge/version-3.11.2-green)

go-vortex is a terminal-first tool for batch text operations. It reads input files, processes each line with configurable rules (trim whitespace, uppercase, add line numbers), and outputs results to a file or stdout. Built with Click for argument parsing and Rich for colored output.

## Table of Contents

- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Running Tests](#running-tests)
- [Contributing](#contributing)
- [Changelog](#changelog)
- [License](#license)

## Features

- Pytest test suite with coverage for core processing logic
- Cross-platform: tested on Linux, macOS, and Windows
- Full type annotations with mypy/pyright compatibility
- Click-based CLI with --input, --output, --config, and --verbose options
- Rich terminal output with colored, structured formatting and progress indicators
- YAML configuration file support for reusable processing pipelines

## Prerequisites

- Python 3.9 or higher
- pip or pipx for installation

## Installation

```bash
pip install go-vortex
# or
pipx install go-vortex
# or from source
git clone https://github.com/inaniwaudoniw/go-vortex.git
cd go-vortex && pip install -e .
```

## Usage

```bash
# Process a file with default settings
go-vortex --input data.txt --output result.txt

# Use a YAML config file and verbose logging
go-vortex --config config.yaml --verbose

# Pipe from stdin
cat data.txt | go-vortex --output -

# Show help and version
go-vortex --help
go-vortex --version
```

The processing pipeline reads each line, trims whitespace, optionally uppercases, and adds line numbers:
```
0001 | Hello World
0002 | Foo Bar
```

## Project Structure

```
go-vortex/
├── src/go_vortex/
│   ├── __init__.py
│   └── cli.py
├── tests/
│   └── test_cli.py
├── pyproject.toml
├── README.md  LICENSE  CHANGELOG.md  CONTRIBUTING.md  CODE_OF_CONDUCT.md
├── .github/
│   ├── workflows/ci.yml
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
└── .gitignore
```

## Running Tests

```bash
pytest
# with coverage report
pytest --cov=src --cov-report=term-missing
```

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

Quick start:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes and run tests (see [Running Tests](#running-tests) above)
4. Commit with a clear message: `git commit -am 'Add: my feature'`
5. Push to your fork: `git push origin feature/my-feature`
6. Open a Pull Request

Please ensure all tests pass before submitting a pull request.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a list of changes and version history.

## License

This project is licensed under the GPL-3.0 -- see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 alex ali.

## Acknowledgements

- Built with Click, Rich, and PyYAML
- CI/CD powered by [GitHub Actions](https://github.com/features/actions)
- Badges by [shields.io](https://shields.io)
- Inspired by best practices from the open-source community
