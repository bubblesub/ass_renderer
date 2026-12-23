ass_renderer
==========

A Python library for rendering ASS subtitle file format using libass.

## Installation

```
pip install --user ass-renderer
```

## Contributing

```sh
# Clone the repository:
git clone https://github.com/bubblesub/ass_renderer.git
cd ass_renderer

# Install to a local venv:
uv sync

# Install pre-commit hooks:
uvx prek install

# Run the tests and the linters:
uv run pytest
uvx prek run --all-files
```

This project uses [uv](https://docs.astral.sh/uv/) for packaging, install
instructions at [uv#installation](https://docs.astral.sh/uv/getting-started/installation/).
Linting is done by [ruff](https://docs.astral.sh/ruff/) and
[ty](https://docs.astral.sh/ty/), run through [prek](https://prek.j178.dev/).
