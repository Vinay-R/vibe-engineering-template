---
name: session-close
description: {{PROJECT}} session close — use at the end of a working session, when a PR is opened, or when a PR merges. Updates STATUS, promotes durable facts to their home, writes the PR description that records the session, and runs the context lint. Also covers claiming work at the start.
---

# Session close

**Before work: claim it.** Add a row to STATUS.md *Active work* (owner, claimed date, branch,
what). Never start work another row claims; a row >7 days stale with no branch activity may
be reaped by anyone (say so in your PR).

**At session end, when a PR opens, or when it merges:**

1. **STATUS.md — your own rows and owner block only. Rewrite, don't append.**
   - PR merged → delete your Active-work row; add a milestone row (~300 B: what, PR + hash +
     date, open items). Delete milestone rows older than 14 days — git keeps them.
   - Owner block ≤ 40 lines, leading with Now / Open / Next (the hook injects only its first
     ~400 B).
   - Shared block only if project-wide truth changed.
2. **Promote, don't pile** — durable facts go to their home, once:
   - always-true rule → `ARCHITECTURE.md` § Invariants (≤ 2 lines; long form in
     `architecture/invariants.md` if you have one)
   - structural change → the map section (+ its `architecture/<area>.md` file)
   - recurring gotcha → `architecture/conventions-<area>.md` if the area has a file, else
     `ARCHITECTURE.md` § Conventions & gotchas
   - load-bearing decision whose answer is **not visible in the code or the PR** →
     `DECISIONS.md` (newest first, one decision per entry, title ≤ 120 chars) + one row at the
     top of `decisions/INDEX.md`; a reversal is a new entry + flipping the old row's status
     to `superseded→<date>`
   - repeatable procedure → a skill in `.claude/skills/`
3. **The PR description is the session record** (no worklog file):

   ```markdown
   ## Goal
   ## What shipped        (one line per commit or phase)
   ## Verification        (commands run + results; say what was NOT verified)
   ## Surprises           (only ones not promoted in step 2)
   ## Next                (what, and who: "anyone" or "needs <name> because …")
   ```

   No PR yet (local commits waiting on a go-ahead)? Put the same sections in the last commit's
   body and copy them into the PR when it opens.
4. Run `scripts/ve-check.sh`; fix errors before committing docs.

Pushing: never without the user's go-ahead. The one exception, only once more than one
collaborator is active: a STATUS-only `status: claim …` / `status: release …` commit.
