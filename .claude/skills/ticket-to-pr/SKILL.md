---
name: ticket-to-pr
description: End-to-end workflow from a Jira ticket to a pull request, using a planner, a builder and two independent reviewers. Use when the user gives a ticket key (e.g. PROJ-123) and asks to build, implement, or fix it.
---

# Ticket to PR workflow

Three roles, run in strict order. Pass file paths and short instructions between agents, not pasted content. Each agent reads the previous agent's file itself, so nothing is paraphrased in transit.

- **Planner:** `ticket-analyst`, with a human approval gate.
- **Builder:** `builder`, run in three phases: red (tests), green (implementation), fix (review findings).
- **Reviewers:** `code-reviewer` (Claude) and Codex, both read-only.

Let `{ticket}` be the ticket key given by the user (for example `PROJ-123`). All working files live in `docs/work/{ticket}/`. Create that directory first if it does not exist.

The commands for tests, lint, format check and type check come from `CLAUDE.md`. Use the same commands wherever this file says "the checks".

## Steps

1. **Plan.** Delegate to `ticket-analyst` with the ticket key.
   - When it finishes, show the user the summary and the open questions from its reply, and the path to `plan.md`.
   - **STOP and wait for explicit approval.** If the user edits `plan.md`, use their edited version. If there are open questions, get answers and have `ticket-analyst` update the plan before continuing.

2. **Red.** Delegate to `builder` in the red phase with the plan path `docs/work/{ticket}/plan.md` and the report path `docs/work/{ticket}/test-report.md`.
   - The new tests must fail for the right reason (not import or setup errors). If the report shows a bad red, send it back once to fix.
   - Show the user the test summary and the report path, and **pause briefly for the user to review the tests** if they asked for that. Otherwise continue.
   - Take the test snapshot. The later checks compare against it:
     ```bash
     find tests -type f | sort | xargs shasum > docs/work/{ticket}/tests.sha
     ```

3. **Green.** Delegate to `builder` in the green phase with the plan, the test report, and the notes path `docs/work/{ticket}/impl-notes.md`.
   - If the builder reports that a test is wrong or the plan is not implementable, STOP and bring the problem to the user. Do not let any agent edit tests or the plan on its own.

4. **Checks.** The orchestrator runs the checks itself. Do not rely on the builder's report of them.
   - Run the full test suite, the lint, the format check and the type check, using the commands in `CLAUDE.md`.
   - Run the test snapshot check: `shasum -c docs/work/{ticket}/tests.sha`.
   - Save the commands and their output to `docs/work/{ticket}/checks.md`, with a PASS or FAIL line for each.
   - If any check fails, send the failures to `builder` in the fix phase with `checks.md` as input and the notes path `docs/work/{ticket}/fix-notes-checks-K.md` (K = 1, 2), then run the checks again. At most 2 retries. If it still fails, stop and report to the user.

5. **Commit.** Make the implementation reviewable. Reviewers only see committed changes.
   - If not already on a feature branch, create `feature/{ticket}-<short-kebab-description>` (or `fix/...` for bugs). Never commit to the main branch.
   - Stage code and tests, but not `docs/work/`, and commit with the ticket key:
     ```bash
     git add -A -- . ':!docs/work'
     git commit -m "{ticket}: implement plan"
     ```

6. **Review.** Load the `superpowers:requesting-code-review` skill and use its template fields to write `docs/work/{ticket}/review-request.md` with these sections:
   - `## Description`: what was built, from the plan summary.
   - `## Plan`: the path `docs/work/{ticket}/plan.md`.
   - `## Range`: `Base` from `git merge-base origin/main HEAD` and `Head` from `git rev-parse HEAD`.
   - `## Focus`: any areas the user asked the reviewer to look at, in the user's words. Write "none" if there are none.
   - `## Scope`: `full` by default. Use `focus-only` only if the user says "only" or "just" about a focus area.

   Then run both reviewers:
   - Delegate to `code-reviewer` with the ticket key. It writes `docs/work/{ticket}/review.md`.
   - Run the Codex reviewer from the repo root, read-only:
     ```bash
     codex exec -s read-only --ephemeral -C "$(git rev-parse --show-toplevel)" \
       -o "docs/work/{ticket}/review-codex.md" \
       "Ticket {ticket}. Follow the instructions in .claude/prompts/codex-review.md."
     ```
   - Check that both review files exist and are not empty. If Codex fails, report that to the user and do not treat the review as done.

7. **Fix review findings.** If there are Blocker findings in `review.md` or `review-codex.md`:
   - Send both review files to `builder` in the fix phase, with the notes path `docs/work/{ticket}/fix-notes.md`.
   - If the builder reports any `disputed` finding, stop and bring the dispute to the user. Do not let the builder dismiss a finding on its own.
   - Check the tests have not changed (`shasum -c docs/work/{ticket}/tests.sha`), then re-run the checks from step 4 and update `checks.md`.
   - Commit the fixes, excluding `docs/work/`: `git commit -m "{ticket}: review fixes"`.
   - This is the only fix round. Report any remaining Blocker or Major findings, and the "Declined to judge" items from both reviewers, to the user.

8. **Pull request.**
   - Confirm the branch is pushed and the working tree has no uncommitted code changes.
   - Open the PR with `gh pr create`. The description must include: ticket key and link, the plan summary, the acceptance criteria with the tests covering them, deviations from the plan (from `impl-notes.md` and `fix-notes.md`), the results in `checks.md`, and any open review findings and "Declined to judge" items.
   - Do not commit `docs/work/` unless the user asks.

## Rules

- Never skip the approval gate in step 1.
- Never run steps in parallel; each depends on the previous one's file.
- If any agent's reply is missing the file path it was asked to produce, send it back rather than continuing.
- The orchestrator runs the checks in step 4. A builder's report of a passing check is not evidence.
- The review fix round happens once. Remaining findings go to the user.
- When finished, give the user a short summary: what was built, the PR link, test results, and anything needing human attention.
