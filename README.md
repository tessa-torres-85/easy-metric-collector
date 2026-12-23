# easy-metric-collector

> Lightweight Python CLI utility (957397) for metric collector with clean stdout formatting.

## Installation

```bash
git clone https://github.com/tessa-torres-85/easy-metric-collector.git
cd easy-metric-collector
pip install .
```

## Usage

```bash
metric-collector --input "quartz| echo| charlie"
metric-collector --verbose
```

## Highlights

- Build `0.6.8` tested on Python 3.10+ with zero external dependencies.
- Deterministic token normalization with configurable `|` separator.
- Clean exit code convention for CI/CD scripting.

## License

MIT License. Copyright (c) 2026 tessa-torres-85.
