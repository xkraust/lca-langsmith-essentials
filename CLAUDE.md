# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Branch policy

Always work directly on `main`. Never create a new branch for any task in this repository. Check the current branch before making changes and use `main` for all work and commits.

## Session handoff

Before ending a work session, update `stav.md` in Czech, including sessions devoted only to analysis or discussion. Add a dated summary of completed work, topics analyzed or investigated, findings, validation results, decisions, and remaining next steps. Keep the current status and continuation instructions accurate while preserving useful history. Distinguish verified results from expectations and never include secrets.

## What this repo is

Course repo for **LangSmith Essentials**. "LangSlice" is a fictional pizzeria; the agent answers shop questions and takes pizza orders, and every run traces to LangSmith. The agent contains **two deliberate bugs** (documented in `BUGS.md`, both in `agent.py` tool implementations) — finding them in traces is the course exercise. Do not "fix" them unless explicitly asked; they are the point of the material.

## Layout and the two implementations

Two independent uv projects implement the same agent (same system prompt, same nine tools, same database, same two bugs):

- `langgraph-agent/` — LangChain `create_agent` + LangGraph. The lessons follow this one. Model comes from `PIZZA_AGENT_MODEL` (default `openai:gpt-5-nano`, passed to `init_chat_model`), `PIZZA_AGENT_REASONING_EFFORT` (default `low`; set empty to omit `reasoning_effort` for non-reasoning models).
- `claude-sdk-agent/` — Claude Agent SDK, no LangChain/LangGraph installed. The agent loop runs in a `claude` CLI subprocess; tools are served via `create_sdk_mcp_server` (so tool spans are prefixed `mcp__pizzeria__...`), and tracing comes from a single `configure_claude_agent_sdk()` call that patches `ClaudeSDKClient`. Model via `PIZZA_AGENT_CLAUDE_MODEL` / `PIZZA_AGENT_CLAUDE_EFFORT`. No Studio or chat UI.

Each project has its own `pyproject.toml`, `uv.lock`, `.venv`; nothing is installed at the repo root. Each `traces/` folder is yet another small uv project.

**Keep in sync across both projects:** `database.py` and `stock_evaluator.py` must stay byte-identical copies. Changes to the system prompt, tools, or bugs should be mirrored in both `agent.py` files so the two harnesses keep behaving the same.

## Key architecture points

- `.env` lives at the repo root and is read by both projects (`load_dotenv(override=True)` so `.env` wins over shell env; `langgraph.json` points at `../.env`). Template: `.env.example`.
- Order state lives in `database.ORDERS`, keyed by `thread_id` (tools read it from the injected `ToolRuntime`). Graph state holds only `messages`, so Studio forking/rewinding does **not** roll back orders.
- `langgraph.json` exposes `agent.py:pizza_agent` as the graph and mounts `ui/app.py:app` (Starlette customer chat UI, `ui/index.html`) on the same server, port 2024. The UI talks to the graph via the LangGraph SDK client (`ui/agent_client.py`).
- `eval.py` replays each dataset example (`DATASET_NAME`) on a fresh thread and scores with `stock_evaluator.py`, which works on plain dicts so one evaluator serves both harnesses. It accepts both LangChain (`type=human`) and OpenAI (`role=user`) message shapes.
- `env_utils.py` (root) is the setup checker invoked by each project's `check_setup.py`; it treats uncommented keys in `.env.example` as required.

## Commands

Run from inside `langgraph-agent/` (or `claude-sdk-agent/`, where the same terminal commands work):

```bash
uv sync
uv run python check_setup.py                 # verify keys + packages
uv run run_agent.py                          # interactive terminal chat
uv run run_agent.py --show-tools             # print tool calls/results (claude-sdk: also tokens/cost)
uv run run_agent.py -m "how late are you open on friday?"   # one-shot
uv run run_agent.py --thread <id>            # reuse a conversation/order id
uv run python eval.py                        # LangSmith evaluation over DATASET_NAME
uv run langgraph dev                         # langgraph-agent only: Studio + chat UI at http://127.0.0.1:2024/ (Safari: --tunnel)
```

Recorded traces (from `<project>/traces/`):

```bash
uv sync
uv run python upload_traces.py --input traces-1.json   # Module 1 (traces-2.json for Module 4)
uv run python download_traces.py
```

There is no test suite or linter configured.

## Credentials

- `langgraph-agent/` needs the API key for whichever provider `PIZZA_AGENT_MODEL` names (`run_agent.py` checks the matching key).
- `claude-sdk-agent/` reuses an existing `claude` CLI login or `ANTHROPIC_API_KEY`.
- Separately, LangSmith needs `OPENAI_API_KEY` as a workspace provider secret for the course's LLM-as-judge (Module 4), regardless of harness.
