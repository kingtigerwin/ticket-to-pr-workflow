# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Product

This is the backend for a family bookkeeping agent. Family members send free-text messages about what they spent, and the agent turns each message into structured records stored in the backend database. For example, a parent sends "Today I went to Coles and spent $30 on food and $6 on coffee". That one message becomes two expense entries, both with the same date, the same merchant (Coles) and the same family member, but with different categories (food, coffee) and different amounts ($30, $6).

What this means for the design:
- One message can contain several transactions, so parsing must not assume one message equals one record.
- Every record belongs to the family member who sent it, and family members share a household ledger. Data is per-household, so every read or write needs an authorization check for that household.
- Money is stored as `Decimal` or as integer minor units (cents), never as `float`, along with an explicit currency (AUD by default).
- Relative dates like "today" are resolved against the message's timestamp, using an injected clock so tests stay deterministic.

## LLM integration (Claude)

Claude handles message parsing, through the official `anthropic` Python SDK. Don't use raw HTTP calls or OpenAI-compatible wrappers.

- **Model:** `claude-opus-5-5` by default. Read it from settings, not hard-coded at call sites. Use exact model IDs with no date suffix.
- **Extraction:** use structured outputs. Call `client.messages.parse(..., output_format=<PydanticModel>)` and read the validated `response.parsed_output`. The Pydantic model is a list of transactions, which handles messages with several items. Don't use assistant prefill (the API returns 400) or forced `tool_choice` (also 400 on this model) to get JSON.
- **Keep the LLM out of business logic:** Claude only turns text into candidate transactions. Category rules, household/member ownership, persistence and authorization stay in the service layer. Validate parsed output again (positive amounts, known categories) before saving it.
- **Request settings:** set `output_config.effort` explicitly, because Opus 5.5 defaults to `medium`. Don't send `thinking: {type: "disabled"}` or `budget_tokens` (both return 400 on Opus 5.5).
- **Response handling:** check `stop_reason` before reading content, and handle `"refusal"` and `"max_tokens"`. Catch the SDK's typed exceptions from most to least specific (`RateLimitError` → `APIStatusError` → `APIConnectionError`).
- **Prompt caching:** keep the system prompt (category list, parsing rules) byte-stable so it can be cached. Put per-request data like the message timestamp and sender in the user turn, not the system prompt.
- **Tests:** never call the real API. Put the Claude client behind an injected interface and use a fake that returns fixed parsed results. Credentials come from `ANTHROPIC_API_KEY` or `ant auth login`.

## Project state

This is a Python API project (`financial-tracking-api`). There is no application code, `pyproject.toml`, or `tests/` yet. Right now the repository holds only the Claude Code ticket-to-PR scaffolding (`.claude/`, `docs/work/`). It is also not a git repository yet. The workflow needs git and `gh`, so run `git init` and add a remote before the first ticket.

Decided: Python, with Claude as the LLM. TODO when code lands: name the web framework, database, and package manager here, and confirm the commands below.

## Commands

Tooling comes from `.claude/skills/python-coding-standard/SKILL.md` (Python 3.11+, ruff, mypy, pytest). If this file and that skill disagree on a command or version, this file wins. Change these once `pyproject.toml` exists:

```bash
pip install -e ".[dev]"            # install (placeholder: change to match the real package manager)
pytest                             # full test suite
pytest tests/path/test_x.py::test_name   # single test
ruff check .                       # lint
ruff format --check .              # format check (ruff format . to apply)
mypy src                           # type check (strict for new code)
```

Code lives under `src/`. Tests go under `tests/`, mirroring the `src/` layout, with files named `test_<module>.py`.

## Ticket-to-PR workflow

The main way work happens here is the `ticket-to-pr` skill (for example, "Use the ticket-to-pr skill on PROJ-123"). It runs five subagents in `.claude/agents/`, one after another and never in parallel:

`ticket-analyst` → **human approves `plan.md`** → `test-writer` (red) → `implementer` (green) → `verifier` (PASS/FAIL) → `code-reviewer` → PR via `gh pr create`

Agents pass work to each other through files in `docs/work/<TICKET>/` (`plan.md`, `test-report.md`, `impl-notes.md`, `verify-report.md`, `review.md`). The orchestrator passes paths, not pasted content. Key invariants:

- Never skip the approval gate after `plan.md`.
- `test-writer` writes tests from the plan's interface skeleton without reading the implementation of MODIFY files. It may create `src/` stubs that only `raise NotImplementedError`, so the red state is real and not an ImportError.
- `implementer` must never modify `tests/`. If a test or the plan looks wrong, it stops and escalates to the user and does not work around it.
- Retry limits: at most 2 verifier→implementer fix rounds and 1 review→implementer fix round. After that, report to the user.
- Branches are named `feature/<TICKET>-<kebab-desc>` or `fix/...`. Commit messages start with the ticket key. Never commit to main. Don't commit `docs/work/` unless asked.
- Each agent may write only its own report file, and instructions are the only thing enforcing that (no hooks yet). The verifier checks `git diff` for test tampering.

The `ticket-analyst` needs Jira access. Its `tools:` line has no Jira MCP tools yet, so it can't fetch tickets until they are added.

## Code standards

Follow `.claude/skills/python-coding-standard/SKILL.md`. The architectural rules that matter most:

- Layers: API/routes → service (business logic) → data access (repositories/clients). Business rules never go in route handlers or SQL strings.
- Pass dependencies in through constructors or arguments, keep I/O at the edges, and read config from settings objects.
- Raise domain exceptions in the service layer and turn them into HTTP status codes only at the API layer.
- In tests, mock only at the boundaries (network, DB, clock, filesystem), inject clocks and random seeds, and name tests `test_<unit>_<behaviour>_when_<condition>`. Never skip, xfail, or loosen a test to get a green build.
