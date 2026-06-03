# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Wickwise is a crypto trading analysis project. It fetches OHLCV data from Binance via `ccxt`, engineers technical indicators (EMAs, MACD, crossovers), and trains time-series forecasting models using `darts` (BlockRNN, N-BEATS, NHiTS, TFT). Analysis lives in Jupyter notebooks; `main.py` is a minimal stub for the eventual application layer.

Binance API credentials and config flags are loaded from `.env` (`BINANCE-API-KEY`, `BINANCE-API-SECRET`, `VERBOSE`).

## Commands

This project uses `uv` exclusively — do not use `pip` directly.

```sh
uv sync                        # install/sync dependencies
uv run python main.py          # run the main script
uv run python -m pytest        # run tests
uv run jupyter lab             # open notebooks
uv add <package>               # add runtime dependency
uv add --dev <package>         # add dev dependency
```

After any dependency change, commit both `pyproject.toml` and `uv.lock`.

## Architecture

- **Notebooks** (`analysis-wickwise.ipynb`, `analysis.ipynb`) are the primary working layer — exploration, feature engineering, and model training all happen here.
- **`main.py`** is a placeholder; reusable logic extracted from notebooks should live in Python modules and be imported by both `main.py` and notebooks.
- **No test suite exists yet** — when adding tests, keep them deterministic and free of network/Binance calls.

## Notebooks

- Keep notebooks runnable top-to-bottom.
- Extract reusable logic into modules; keep notebooks as analysis narratives, not application code.
- Do not commit large cell outputs or generated model artifacts.
- Do not store secrets or machine-specific paths in notebooks.
