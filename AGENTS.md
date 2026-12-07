# Repository Guidelines

## Branch Policy

Always work directly on `main`. Never create a new branch for any task in this repository. Check the current branch before making changes and use `main` for all work and commits.

## Session Handoff

Before ending a work session, update `stav.md` in Czech, including sessions devoted only to analysis or discussion. Add a dated summary of completed work, topics analyzed or investigated, findings, validation results, decisions, and remaining next steps. Keep the current status and continuation instructions accurate while preserving useful history. Distinguish verified results from expectations and never include secrets.

## Project Structure & Module Organization

This LangSmith Essentials course repository implements the fictional LangSlice pizzeria in two independent Python 3.11+ projects:

- `langgraph-agent/`: LangChain/LangGraph agent, with a Starlette chat UI in `ui/` and its HTML/JavaScript in `ui/index.html`.
- `claude-sdk-agent/`: Claude Agent SDK implementation; keep it free of LangChain and LangGraph dependencies.

Each project contains `agent.py` (prompt and tools), `database.py` (in-memory data), `eval.py`, `stock_evaluator.py`, and its own `pyproject.toml`, `uv.lock`, and `.venv`. Each `traces/` directory is a separate uv project for recorded traces and transfer scripts. Root documentation includes `README.md`, `BUGS.md`, and progress notes in `stav.md`.

## Build, Test, and Development Commands

Run inside the relevant agent directory; there is no root installation:

- `uv sync`: install locked dependencies and development tools.
- `uv run python check_setup.py`: check configuration and installed packages.
- `uv run run_agent.py --show-tools`: start terminal chat with tool output.
- `uv run langgraph dev`: start Studio and chat at `http://127.0.0.1:2024/` (LangGraph only).
- `uv run python eval.py`: evaluate against the LangSmith dataset in `DATASET_NAME`; requires service credentials and invokes models.
- `uv build`: build the selected project's Python package.

## Coding Style & Naming Conventions

Use four-space Python indentation, `snake_case` functions and variables, and `UPPER_SNAKE_CASE` constants. Follow existing type annotations and tool docstrings: they describe the interface exposed to the model. Preserve surrounding HTML/JavaScript conventions. No formatter or linter is configured.

## Testing Guidelines

There is no configured test framework or coverage threshold. Check changed tools directly, including accepted and rejected inputs, then run relevant evaluations. Use fresh `thread_id` values: graph rewind does not reset in-memory orders. For stock changes, verify both rejection of unavailable ingredients and acceptance of available ones; the evaluator alone can miss silently omitted toppings.

## Commit & Pull Request Guidelines

Use concise imperative subjects, such as `Check the model provider's API key`. History also uses `fix:`, `fix(deps):`, and `chore(deps):`. PRs should explain behavior changes, affected implementations, and validation; link relevant issues and include screenshots for visible UI changes. Include lockfile updates with dependency changes.

## Configuration & Course Constraints

Keep credentials in the ignored root `.env`, using `.env.example` as guidance. Never commit keys. Preserve deliberate teaching bugs unless their repair is requested. Keep both copies of `database.py` and `stock_evaluator.py` byte-identical; mirror shared prompt/tool changes across agents unless the task explicitly scopes them to one implementation.
