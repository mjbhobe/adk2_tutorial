# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A tutorial series, "Building Agents with the Google ADK 2.x" (`google-adk==2.5.0`, Python 3.12, managed with `uv`). Each lesson is a blog post in `blogs/Lesson-NN-*.md` paired with runnable code in `agents/lessonNN_*/`. Examples are BFSI (banking, financial services, insurance) scenarios such as KYC, loans and credit checks.

## Commands

Run everything from the repo root.

- Install: `uv sync`
- Check environment and API keys: `uv run python scripts/verify_setup.py`
- ADK dev UI for all lessons: `uv run adk web agents`
- ADK CLI for one agent package: `uv run adk run agents/<lesson_dir>/<agent_pkg>` (e.g. `agents/lesson02_first_agent`)
- Programmatic lessons: `uv run agents/lessonNN_x/main.py`
- Serving lessons (09, 11a-c, 12): `uv run agents/<lesson>/api.py` (FastAPI + uvicorn), then `streamlit run agents/<lesson>/streamlit_app.py`
- Lesson 14b MCP server: from `agents/lesson14b_mcp_server`, `uv run python -m nav_server.server --transport http --port 8090`, then `main.py`
- Lesson 15a: start `uv run risk_service.py` (A2A server) before running `main.py`

There are no tests and no linter configured. The root `main.py` is a placeholder.

Secrets come from `.env` (loaded with `load_dotenv(override=True)`): `ANTHROPIC_API_KEY`, `GOOGLE_API_KEY`, plus lesson-specific keys (Tavily, `STRIPE_SECRET_KEY` for 14a). Lesson 14a reads `STRIPE_SECRET_KEY` at import time, so a missing key raises `KeyError`. Use a Stripe test-mode key, because the refund agent can issue real refunds.

## Architecture

- **Model policy is centralized.** Agents never hardcode a model. They call `common.model_config.get_model(tier)`, which reads `config/models.yaml`: `primary` is Claude Haiku 4.5, `escalation` is Claude Sonnet, and `fallback` is Gemini Flash. Gemini is used only where a feature requires it (Google Search grounding, code execution). Claude is returned as an `AnthropicLlm` instance. Gemini is returned as a plain model-name string.
- **`agents/` is the import root.** `adk web agents` and `adk run` put it on `sys.path`. Standalone `main.py` files must do `sys.path.insert(0, str(Path(__file__).resolve().parents[1]))` *before* importing `common.*` or the lesson's own package. Lesson 14b also inserts its own directory.
- **Lesson layout convention.** An agent package contains `agent.py`, `tools.py` and `__init__.py`, and `agent.py` exposes a module-level `root_agent` for ADK discovery. A sibling `main.py` runs it through `common.runner_utils.run_agent_query` with an `InMemorySessionService` (optional `memory_service` from lesson 8 on). Multi-agent lessons (11a-d, 12) nest sub-agents under `sub_agents/<name>/{agent,tools}.py` with the orchestrating agent in the parent `agent.py`.
- **Shared code lives in `agents/common/`**: `model_config.py`, `runner_utils.py` and `finance_tools.py`.
- **Skills and MCP (lessons 13a, 14a, 14b).** Skills are directories holding `SKILL.md` (and optional `scripts/`), loaded with `load_skill_from_dir` and served by `SkillToolset`. Lesson 14a contrasts a plain `McpToolset` (every Stripe tool always visible) with a `McpToolset` passed as `additional_tools` to a `SkillToolset`, so its tools only appear once the skill is loaded. Each agent needs its own `McpToolset` instance because each owns an MCP session lifecycle. Lesson 14b builds an MCP server in-repo (`nav_server`) with a consumer agent (`nav_consumer`).
- **Later lessons.** 15a is Agent-to-Agent (A2A) delegation, and 16x covers ADK 2.0 graph-based `Workflow`s (16 starts as stage scripts and a notebook).
- **Code and blog move together.** When a lesson's behavior changes, update the matching `blogs/Lesson-*.md`. `*-Series-Bible*.md`, `Continuation-Prompt-*.md` and `adk2_tutorial_prompt.txt` are authoring-plan documents for the series, not runtime code. Some folders (`lesson04_market_briefing`, `lesson06_kyc_onboarding`) have no matching blog number.
- **Style.** Source files open with a docstring that carries the author and "shared for learning purposes" notice. Functions use Google-style docstrings (`Args:` / `Returns:`).
