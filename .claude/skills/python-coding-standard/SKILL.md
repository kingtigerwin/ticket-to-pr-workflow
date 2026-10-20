---
name: python-coding-standard
description: Team Python coding and testing standards (style, typing, structure, error handling, logging, security, pytest conventions). Use when writing, testing, or reviewing Python code in this repository.
---

# Python coding standard

Adjust the values below to match your team. Where this file and `CLAUDE.md` disagree on a command or version, `CLAUDE.md` wins.

## Tooling

- Python version: 3.11+ (update to your project's version).
- Formatting and linting: `ruff format` and `ruff check`. Do not hand-format against the tool.
- Type checking: `mypy` (strict for new code). Never add `# type: ignore` without a comment explaining why.
- Testing: `pytest`.
- Dependencies are declared in `pyproject.toml`. Do not add a dependency without stating why.

## Style and typing

- Type hints on every function signature, including return types. Use `X | None` rather than `Optional[X]`.
- Prefer `dataclass` / `pydantic` models over raw dicts for structured data crossing function boundaries.
- Use `pathlib` for paths, f-strings for formatting, `enum.Enum` for fixed sets of values.
- No mutable default arguments. No bare `except:`. No wildcard imports.
- Functions do one thing and stay short. If a function needs a comment to explain each block, split it.
- Names describe intent: `calculate_refund_amount`, not `process` or `do_it`.
- Public modules, classes and functions get a docstring stating purpose, arguments, return value and raised exceptions.

## Structure and layering

- Keep layers separate: API/transport (routes, handlers) -> service/business logic -> data access (repositories, clients). Business rules never live in route handlers or in SQL strings.
- Dependencies are passed in (constructor or function argument), not imported and instantiated deep inside logic. This keeps code testable.
- Configuration comes from environment/settings objects, never hard-coded. No secrets in code, tests or logs.
- Keep I/O at the edges. Pure functions for business rules wherever possible.

## Error handling

- Raise specific exceptions. Define domain exceptions for business-rule failures rather than reusing `ValueError` for everything.
- Catch only what you can handle. Never swallow exceptions silently.
- Translate domain exceptions into transport errors (HTTP status codes) only at the API layer.
- Validate input at the boundary (API layer) and again for any business invariant in the service layer.

## Logging

- Use the `logging` module with module-level loggers (`logger = logging.getLogger(__name__)`). No `print` in application code.
- Log with structured context (ids, not whole objects). Never log credentials, tokens or personal data.
- Log at the right level: `info` for business events, `warning` for recoverable problems, `error` for failures, with `exc_info` where useful.

## Async and concurrency

- Do not call blocking I/O inside `async` functions. Use async clients or run blocking work in an executor.
- Do not mix sync and async styles within one layer without a clear reason.
- Be explicit about shared mutable state; avoid it.

## Security basics

- Parameterised queries only. Never build SQL, shell commands or templates by string concatenation with user input.
- Check authorization for every operation that reads or changes user-owned data.
- Do not deserialize untrusted data with `pickle` or `yaml.load` (use `yaml.safe_load`).

## Testing conventions

- Tests live under `tests/` mirroring the `src/` layout. File names: `test_<module>.py`.
- Test names describe behaviour: `test_<unit>_<expected behaviour>_when_<condition>`.
- Each test follows arrange / act / assert and checks one behaviour.
- Cover: the happy path, boundaries, invalid input, empty/None, error paths and, where relevant, permissions and idempotency.
- Use `pytest.mark.parametrize` for the same behaviour over several inputs, and `pytest.raises(..., match=...)` for expected errors.
- Mock only at the boundaries (network, database, clock, filesystem). Do not mock the unit under test or its pure collaborators. Prefer fakes over deep mock chains.
- Tests must be deterministic: no real network, no real time, no reliance on test order. Inject clocks and random seeds.
- Shared fixtures go in `conftest.py`. Keep fixtures small and explicit.
- Never skip, xfail or loosen a test to make a build pass.
