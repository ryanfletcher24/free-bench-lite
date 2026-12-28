# free-bench-lite

A lightweight hashing for daily scripts.

## Why

Built while working on a few side projects; sharing in case it is useful to someone else.

## Features

- Safe by default, never overwrites files silently
- No configuration required to get started
- Cross platform: macOS, Linux and Windows
- Colored output when the terminal supports it
- Deterministic results
- Works with Python 3.9+

## Getting started

```bash
pip install free-bench-lite
```

## Usage

```python
$ free-bench-lite --help
$ free-bench-lite --input data.txt
$ free-bench-lite --input data.txt --verbose
```

## Roadmap

- Add a Windows-specific test matrix
- Publish prebuilt binaries

## Contributing

Pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

## License

MIT — see [LICENSE](LICENSE).
