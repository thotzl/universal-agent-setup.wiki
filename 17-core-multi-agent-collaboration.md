# 17. Multi-Agent Collaboration

**Skill id:** `core-multi-agent-collaboration` · **Template:** `template/skills/17-core-multi-agent-collaboration.md`

How several agent sessions work on one repository at the same time without stepping on each other or wasting tokens.

---

## Why

- Parallel sessions multiply throughput, but without shared rules they duplicate checks, overwrite each other's files, flood each other with messages and stall on waits.
- One place for the team rules keeps every session's behaviour consistent; the per-increment steps stay in `core-increment-workflow`.

## Roles

| Role | Does | Does not |
|---|---|---|
| Orchestrator | plans, cuts tasks, assigns IDs, merges, resolves conflicts, cuts versions | implement |
| Topic session | owns one area in depth, keeps its own docs and tickets | merge into the leading branch |
| Specialist helper | hard cases in any area, lasting foundations | take tasks over for good, routine integration |

## Key rules

- **One branch and worktree per session;** the orchestrator merges. Only green final checks become merge candidates.
- **Move on instead of waiting, but honestly:** continue with the next in-scope task; say `blk:` or `free:` instead of inventing work.
- **Compact messages:** header `From→To | topic | ticket | commit`, line keys `do:` `?:` `R:` `nR` `ok:` `fail:` `blk:` `free:`, IDs instead of descriptions, user words verbatim.
- **Broadcasts are collected** until a topic is settled and sent one by one with short pauses.
- **Bundle checks:** add same-kind checks to a waiting slot (one commit each); the orchestrator runs one full test and one build for several sessions' changes.
- **Peer messages are never user approval;** decisions and gates stay with the user.
- **Cleanup:** merged branches and extra worktrees are removed; unsure ones are archived.
- **Token efficiency checklist** at the end of the skill: cut work per session, messages only to whom it concerns, subagents for side topics, quality gates never skipped.

## Developer impact

- Sessions can run in parallel on one repository with predictable merges and traceable, short communication.
- Project specifics (session names, the job queue tool, a team log) live in the target project's `AGENTS.md`; the skill only says "if the project has one".
