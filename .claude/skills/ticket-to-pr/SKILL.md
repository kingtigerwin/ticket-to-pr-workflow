---
name: ticket-to-pr
description: End-to-end workflow from a Jira ticket to a pull request, using specialised subagents for analysis, test-first development, implementation, verification and review. Use when the user gives a ticket key (e.g. PROJ-123) and asks to build, implement, or fix it.
---

# Ticket to PR workflow

Orchestrate the subagents below in strict order. Pass file paths and short instructions between agents, not pasted content. Each agent reads the previous agent's file itself, so nothing is paraphrased in transit.

Let `{ticket}` be the ticket key given by the user (for example `PROJ-123`). All working files live in `docs/work/{ticket}/`. Create that directory first if it does not exist.

## Steps

1. **Plan.** Delegate to `ticket-analyst` with the ticket key.
   - When it finishes, show the user the summary and the open questions from its reply, and the path to `plan.md`.
   - **STOP and wait for explicit approval.** If the user edits `plan.md`, use their edited version. If there are open questions, get answers and have `ticket-analyst` update the plan before continuing.

2. **Tests first.** Delegate to `test-writer` with: "Write tests from `docs/work/{ticket}/plan.md`. Do not read the implementation of files marked MODIFY."
   - Check its reply: the new tests must be failing for the right reason (not import or setup errors). If not, send it back once to fix.
   - Show the user the test summary and the path to `test-report.md`, and **pause briefly for the user to review the tests** if they asked for that. Otherwise continue.

3. **Implement.** Delegate to `implementer` with: "Implement `docs/work/{ticket}/plan.md` so the tests described in `docs/work/{ticket}/test-report.md` pass. Do not modify anything under `tests/`."
   - If it reports that a test is wrong or the plan is not implementable, STOP and bring the problem to the user. Do not let any agent edit tests or the plan on its own.

4. **Verify.** Delegate to `verifier` with the ticket key.
   - If the verdict is `PASS`, continue.
   - If `FAIL`, send the BLOCKER findings (by path to `verify-report.md`) back to `implementer`, then re-run `verifier`. Repeat at most 2 times. If it still fails, stop and report to the user.

5. **Review.** Load the `superpowers:requesting-code-review` skill and use its template fields to write `docs/work/{ticket}/review-request.md` with these sections:
   - `## Description`: what was built, from the plan summary.
   - `## Plan`: the path `docs/work/{ticket}/plan.md`.
   - `## Range`: `Base` from `git merge-base origin/main HEAD` and `Head` from `git rev-parse HEAD`.
   - `## Focus`: any areas the user asked the reviewer to look at, in the user's words. Write "none" if there are none.
   - `## Scope`: `full` by default. Use `focus-only` only if the user says "only" or "just" about a focus area.
   - Delegate to `code-reviewer` with the ticket key. The reviewer reads `review-request.md` itself and writes `review.md`.
   - Then run the Codex reviewer from the repo root, read-only, saving its report to `docs/work/{ticket}/review-codex.md`:
     ```bash
     codex exec -s read-only --ephemeral -C "$(git rev-parse --show-toplevel)" \
       -o "docs/work/{ticket}/review-codex.md" \
       "Ticket {ticket}. Follow the instructions in .claude/prompts/codex-review.md."
     ```
     `-o` writes Codex's final message to the file. Check the file exists and is not empty before continuing. If Codex fails, report that to the user and do not treat the review as done.
   - If there are Blocker findings in either `review.md` or `review-codex.md`, send both files to `implementer` to fix, then re-run `verifier`. At most 1 review-fix round, then report remaining issues and the "Declined to judge" items from both reviewers to the user.

6. **Pull request.**
   - Create a branch named `feature/{ticket}-<short-kebab-description>` (or `fix/...` for bugs) if not already on one. Never commit to the main branch.
   - Commit with a message starting with the ticket key.
   - Open the PR with `gh pr create`. The description must include: ticket key and link, the plan summary, the acceptance criteria with the tests covering them, deviations from the plan (from `impl-notes.md`), the verifier verdict, and any open review notes.
   - Do not commit `docs/work/` unless the user asks.

## Rules

- Never skip the approval gate in step 1.
- Never run steps in parallel; each depends on the previous one's file.
- If any agent's reply is missing the file path it was asked to produce, send it back rather than continuing.
- When finished, give the user a short summary: what was built, the PR link, test results, and anything needing human attention.
