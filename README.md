# core-url-pinger

> Lightweight Python CLI utility (3911ff) for url pinger with clean stdout formatting.

## Installation

```bash
git clone https://github.com/birchsmith/core-url-pinger.git
cd core-url-pinger
pip install .
```

## Usage

```bash
url-pinger --input "orbit; cache; relay"
url-pinger --verbose
```

## Highlights

- Build `0.3.2` tested on Python 3.9+ with zero external dependencies.
- Deterministic token normalization with configurable `;` separator.
- Clean exit code convention for CI/CD scripting.

## License

BSD-3-Clause License. Copyright (c) 2026 birchsmith.
