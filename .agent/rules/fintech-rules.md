# FinTech & Quant Project Rules

## 1. Environment & Package Management
- Always use `uv` for dependency management and script execution.
- NEVER use `pip install` or global Python environments.
- Install packages with `uv add <package>` (or `uv add --dev <package>` for dev tools).
- Run scripts and tests exclusively via `uv run python ...` and `uv run pytest`.
- Keep cross-platform compatibility (Windows & macOS): use `pathlib.Path` instead of hardcoded path strings.

## 2. Financial & Quantitative Coding Standards
- **No Look-Ahead Bias:** When calculating indicators, signals, or backtest returns, strictly shift signals (e.g., `.shift(1)`) so decisions only use information available at or before time `t`.
- **Data Integrity:** Explicitly handle missing values (`NaN`), non-trading days, and timezone/date alignment before calculations. Never silently drop rows without logging or commenting why.
- **Separation of Concerns:** Keep data fetching/loading, indicator/signal calculation, backtesting/risk metrics, and visualization in separate modules or functions.
- **Vectorization:** Prefer vectorized `pandas` / `numpy` operations over slow Python `for` loops for time-series data.
- **Precision & Realism:** Explicitly state assumptions for transaction costs, slippage, risk-free rates, and annualization factors (e.g., 252 trading days for equities, 365 for crypto).

## 3. Code Quality, Security & Testing
- Use Python type hints and concise docstrings for all functions.
- NEVER hardcode API keys or secrets; load them from `.env` via environment variables.
- Write `pytest` unit tests for all financial formulas (returns, MDD, Sharpe ratio, VaR, etc.) using small deterministic mock DataFrames to verify edge cases.
- Do not commit large raw datasets (`*.csv`, `*.parquet`, `*.db`); store them under `data/` (ignored by Git).

## 4. Agent Workflow & Communication
- Explain plans, financial logic, and trade-offs in Korean; write code, comments, and commit messages in English.
- Before modifying multiple files or building a new module, propose a brief implementation plan first.
- After implementing or editing logic, run `uv run pytest` to verify nothing is broken.
