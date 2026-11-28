---
name: ticket-to-pr
description: End-to-end workflow from a Jira ticket to a pull request, using specialised subagents for analysis, test-first development, implementation, verification and review. Use when the user gives a ticket key (e.g. PROJ-123) and asks to build, implement, or fix it.
---

# Ticket to PR workflow

Orchestrate the subagents below in strict order. Pass file paths and short instructions between agents, not pasted content. Each agent reads the previous agent's file itself, so nothing is paraphrased in transit.

Let `{ticket}` be the ticket key given by the user (for example `PROJ-123`). All working files live in `docs/work/{ticket}/`. Create that directory first if it does not exist.

Read `.claude/workflow-config.json` before step 5. It sets:
- `review_max_rounds`: the maximum number of review rounds. Default `2` if the file or key is missing.
- `review_fix_severities`: which finding severities the implementer must fix in the loop. Default `["Blocker"]` if missing.

## Steps

1. **Plan.** Delegate to `ticket-analyst` with the ticket key.
   - When it finishes, show the user the summary and the open questions from its reply, and the path to `plan.md`.
   - **STOP and wait for explicit approval.** If the user edits `plan.md`, use their edited version. If there are open questions, get answers and have `ticket-analyst` update the plan before continuing.

2. **Tests first.** Delegate to `test-writer` with: "Write tests from `docs/work/{ticket}/plan.md`. Do not read the implementation of files marked MODIFY."
   - Check its reply: the new tests must be failing for the right reason (not import or setup errors). If not, send it back once to fix.
   - Show the user the test summary and the path to `test-report.md`, and **pause briefly for the user to review the tests** if they asked for that. Otherwise continue.
   - Snapshot the tests so later changes can be detected:
     ```bash
     find tests -type f | sort | xargs shasum > docs/work/{ticket}/tests.sha
     ```

3. **Implement.** Delegate to `implementer` with: "Implement `docs/work/{ticket}/plan.md` so the tests described in `docs/work/{ticket}/test-report.md` pass. Write your notes to `docs/work/{ticket}/impl-notes.md`. Do not modify anything under `tests/`."
   - If it reports that a test is wrong or the plan is not implementable, STOP and bring the problem to the user. Do not let any agent edit tests or the plan on its own.

4. **Verify.** Delegate to `verifier` with the ticket key and the report path `docs/work/{ticket}/verify-report.md`.
   - If the verdict is `PASS`, continue to step 5.
   - If `FAIL`, send the BLOCKER findings back to `implementer` with the notes path `docs/work/{ticket}/impl-notes-verify-K.md` (K = 1, 2), then re-run `verifier` with `docs/work/{ticket}/verify-report-verify-K.md`. Repeat at most 2 times. If it still fails, stop and report to the user.

5. **Commit and branch.** Make the implementation reviewable.
   - If not already on a feature branch, create `feature/{ticket}-<short-kebab-description>` (or `fix/...` for bugs). Never commit to the main branch.
   - Stage code and tests, but not `docs/work/`:
     ```bash
     git add -A -- . ':!docs/work'
     git commit -m "{ticket}: implement plan"
     ```
   - Review range: `Base` is `git merge-base origin/main HEAD` and `Head` is `git rev-parse HEAD`. Reviewers only see committed changes, so this commit must happen before step 6.

6. **Review loop.** Run rounds `N` = 1, 2, ... up to `review_max_rounds`. Each round's files go in `docs/work/{ticket}/rounds/round-N/`. Create the folder first.

   a. **Request.** Load the `superpowers:requesting-code-review` skill and write `rounds/round-N/review-request.md` with these sections:
      - `## Description`: what was built, from the plan summary.
      - `## Plan`: the path `docs/work/{ticket}/plan.md`.
      - `## Range`: `Base` and `Head` as set in step 5 (use the current `git rev-parse HEAD`, which changes after each fix round).
      - `## Focus`: the user's focus areas, in their words, from round 1. Keep the same focus in later rounds. Write "none" if there are none.
      - `## Scope`: `full` by default. Use `focus-only` only if the user says "only" or "just" about a focus area.
      - `## Previous round`: the path `rounds/round-(N-1)` if N > 1, otherwise "none".

   b. **Review.** Run both reviewers with the round folder `docs/work/{ticket}/rounds/round-N`:
      - Delegate to `code-reviewer` with the ticket key and the round folder. It writes `rounds/round-N/review.md`.
      - Run the Codex reviewer from the repo root, read-only:
        ```bash
        codex exec -s read-only --ephemeral -C "$(git rev-parse --show-toplevel)" \
          -o "docs/work/{ticket}/rounds/round-N/review-codex.md" \
          "Ticket {ticket}. Round folder docs/work/{ticket}/rounds/round-N. Follow the instructions in .claude/prompts/codex-review.md."
        ```
      - Check that both files exist and are not empty. If Codex fails, report that to the user and stop. Do not treat the review as done.

   c. **Decide.** Collect findings from both reviews whose severity is in `review_fix_severities`.
      - If there are none, the loop is done. Go to step 7.
      - If N equals `review_max_rounds`, stop the loop. Report the remaining findings and the "Declined to judge" items from both reviewers to the user, then go to step 7.
      - If a finding has the same file, line and title as a finding in the previous round that was marked fixed, stop and report to the user. The fix did not hold.

   d. **Fix.** Delegate to `implementer` with the round folder and the two review files. It fixes each finding one at a time and writes `rounds/round-N/impl-notes.md`, with a status for every finding: `fixed` or `disputed`.
      - If any finding is `disputed`, stop the loop and bring the dispute to the user. Do not let the implementer dismiss a finding on its own.
      - Check the tests have not changed: `shasum -c docs/work/{ticket}/tests.sha`. If the check fails, stop and report to the user.
      - Commit the fixes, excluding `docs/work/`:
        ```bash
        git add -A -- . ':!docs/work'
        git commit -m "{ticket}: review round N fixes"
        ```

   e. **Verify.** Delegate to `verifier` with the report path `rounds/round-N/verify-report.md`. If it fails, send the BLOCKER findings back to `implementer` with `rounds/round-N/impl-notes-verify-K.md` (K = 1, 2), and re-run `verifier` with `rounds/round-N/verify-report-verify-K.md`. At most 2 retries. If it still fails, stop and report to the user.

   f. Go to round N+1 (back to a.).

7. **Pull request.**
   - Confirm the branch is pushed and the working tree has no uncommitted code changes.
   - Open the PR with `gh pr create`. The description must include: ticket key and link, the plan summary, the acceptance criteria with the tests covering them, deviations from the plan (from `impl-notes.md` and the round notes), the verifier verdict, the number of review rounds run, and any open review findings and "Declined to judge" items.
   - Do not commit `docs/work/` unless the user asks.

## Rules

- Never skip the approval gate in step 1.
- Never run steps in parallel; each depends on the previous one's file.
- If any agent's reply is missing the file path it was asked to produce, send it back rather than continuing.
- The review loop stops at `review_max_rounds`, no matter what remains open. Remaining findings go to the user.
- When finished, give the user a short summary: what was built, the PR link, test results, rounds run, and anything needing human attention.
