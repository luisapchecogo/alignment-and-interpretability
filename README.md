# Alignment and Interpretability

## Python environment

Use Python 3.12 and uv. Run these commands in the repository directory.

```sh
uv sync
uv run python
```

Use `exit()` to close the Python interpreter.

- Run a script with `uv run python script.py`.
- Run tests with `uv run pytest`.
- Check the code with `uv run ruff check .`.
- Add a package with `uv add package-name`.

For Jupyter notebooks, select the Python interpreter in `.venv` as the kernel.
