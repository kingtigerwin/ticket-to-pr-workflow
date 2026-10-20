# Claude Code ticket-to-PR workflow (Python)

Copy the contents of this folder into the root of your repository (merge `.claude/` and `docs/` if they already exist, and merge `CLAUDE.md` with any existing one).

## Layout

```
CLAUDE.md                                  # project facts and commands (edit placeholders)
.claude/
├── agents/
│   ├── ticket-analyst.md                  # Jira ticket -> plan.md (read-only except plan file)
│   ├── test-writer.md                     # plan -> failing pytest tests (red), writes tests/ only
│   ├── implementer.md                     # makes tests pass; must not touch tests/
│   ├── verifier.md                        # independent PASS/FAIL check; reports, never fixes
│   └── code-reviewer.md                   # read-only pre-PR review
└── skills/
    ├── python-coding-standard/SKILL.md    # team code and testing standard (edit to taste)
    └── ticket-to-pr/SKILL.md              # orchestration: order, approval gate, retry limits, PR
docs/work/                                 # per-ticket working files (agents create subfolders)
```

## Flow

`ticket-analyst` -> you approve `plan.md` -> `test-writer` (red) -> `implementer` (green) -> `verifier` -> `code-reviewer` -> PR

Agents hand off through files in `docs/work/<TICKET>/` (`plan.md`, `test-report.md`, `impl-notes.md`, `verify-report.md`, `review.md`), not through pasted text.

## Setup checklist

1. Edit `CLAUDE.md`: framework, install/test/lint/type-check commands.
2. Edit `python-coding-standard/SKILL.md` to match your team's actual standards.
3. Connect Jira to Claude Code (for example through an MCP server) and add its tool names to the `tools:` line of `ticket-analyst.md`. When a subagent lists `tools`, only those tools are available to it.
4. Make sure the `gh` CLI is installed and authenticated for PR creation.
5. Add `docs/work/` to `.gitignore` if you do not want working files committed.
6. Run `/agents` in Claude Code to confirm the five agents are detected.

## Using it

In Claude Code, say: `Use the ticket-to-pr skill on PROJ-123`.

## Known limits to be aware of

- Tool lists restrict *which tools* an agent has, not *which paths* it may write. The rules "implementer must not edit `tests/`" and "analyst writes only `plan.md`" are enforced by instructions. If you need hard enforcement, add a Claude Code hook that blocks edits to certain paths. The verifier also checks the git diff for test tampering.
- Start small: try `ticket-analyst` alone on a few real tickets before enabling the full chain.
- Review `plan.md` and the tests yourself; those are the two highest-value human checkpoints.
- Frontmatter fields and tool names can change between Claude Code versions. Check the official docs: https://docs.claude.com/en/docs/claude-code/overview
