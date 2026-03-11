# Project Instructions

## Python Environment Management

- **Always use `uv`** for environment management and all Python operations (installing packages, running scripts, managing dependencies, creating virtual environments).
- Use `uv` when manipulating project files (e.g., `uv add`, `uv remove`, `uv run`, `uv sync`, `uv init`).
- **Never** manually edit `pyproject.toml` dependencies, lock files, or virtual environments — let `uv` handle it.
- Exception: manual edits are acceptable for fields that are intended to be changed by hand (e.g., project name, description, metadata).
