# 16. Increment Workflow

**Skill id:** `core-increment-workflow` · **Template:** `template/skills/16-core-increment-workflow.md`

One fixed sequence for every task or increment, from plan to report. Tests, docs, ADR, ticket, changelog, commit and version always ship together as one bundle.

---

## Why

- Agents tend to finish the code and leave docs, tickets and versions for "later", which never comes. A fixed bundle makes the increment the unit of done.
- A fixed order makes every agent's work look the same, so reviews and merges are predictable.

## The sequence

1. Plan, then wait for the go.
2. Read docs, ADRs, the ticket and the current code (code plus changelog is the truth).
3. Ticket: duplicate search, create or extend, move to `ongoing`.
4. Check sources: work only on current versions, archive stale copies.
5. Implement with tests.
6. Test: deterministic runs plus a visual check where the change is visible.
7. Docs / wiki.
8. ADR for direction-setting decisions.
9. Ticket and changelog.
10. Skills, memory and state files.
11. Commit, with all of the above.
12. Version and tag per increment.
13. Report what is done, verified and open.

## Key rules

- **Order inside one increment, not a waterfall:** while an increment waits for a check, the agent starts the next task on its own branch and finishes the first when the result arrives.
- **Targeted per commit, full on the collected state:** a commit may run only its own area's tests; the full suite always runs on the merged state before a release or build.
- **No check run for docs-only changes** on top of a state already checked green, and no second run for a tree that was already checked.
- **One version per increment:** never collect several features into one version at the end.
- **Overlaps are referenced, not duplicated:** modes and gates (`core-project-workflows`), coding principles (`core-code-craft`), deterministic verification (`core-agentic-engineering`), tickets (`core-ops-and-ticketing`), wiki rules (`core-wiki-builder`), parallel work (`core-multi-agent-collaboration`).

## Developer impact

- Every merged increment arrives complete: tested, documented, ticketed, versioned.
- Concrete commands, folders and version fields come from the target project's `AGENTS.md`; the skill stays generic.
