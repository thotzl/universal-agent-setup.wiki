# 08 - Operations & Markdown Ticketing

**Skill id:** `core-ops-and-ticketing` · **Template:** `template/skills/08-core-ops-and-ticketing.md` · **Version:** 1.1.0

## Developer Overview

The **Operations & Markdown Ticketing** module introduces a highly organized, Git-based in-code task tracking system. It maintains absolute synchronicity between code changes and project management tasks.

### Why This Skill Exists

Traditionally, project management (like Jira or Kanban boards) is completely detached from the active code repository. This leads to drift, untracked work, and agents modifying files without referencing any specific task or ticket ID, breaking the git commit audit trail.

Projects that already use an external tracker do not create the folder; commits reference the tracker key instead.

---

## Practical Impact

This module enforces a GitOps-driven, in-code ticketing lifecycle:

### 1. In-Code Ticket Registry

All tasks are documented in simple markdown files inside the `.tickets/` directory at the project root (a project can name another folder, e.g. `tickets/`, in its `AGENTS.md`). The folder a ticket lives in is its status:

- `.tickets/pool/` (optional): Ideas that are not planned yet.
- `.tickets/open/`: Outstanding backlog tasks.
- `.tickets/ongoing/`: Active tasks currently in development.
- `.tickets/closed/`: Completed and verified tasks.
- `.tickets/epics/` (optional): Umbrella tickets; member tickets name their epic in the frontmatter.

### 2. Status-Neutral Naming (Preserving Git History)

- All ticket filenames must be status-neutral (e.g. `TCK-101-db-fix.md`, NOT `TCK-OPEN-101.md`).
- When a task begins or ends, the file is simply moved using `git mv` (e.g., from `open/` to `ongoing/`). Since the filename never changes, Git preserves the full commit history, and relative markdown links are never broken.

### 3. Creating Tickets Without Duplicates or ID Clashes

- Before creating a ticket, the agent searches all status folders and extends an existing ticket if it already covers the topic.
- The next ID is the highest existing number + 1, never a reused one.
- With several agents in parallel, one coordinator (or the user) assigns IDs.

### 4. Verification on Close

- Closing a ticket adds a `## Verification` section: the exact commands, test counts, files and date that prove the work is done.
- Results of closed tickets also flow into the changelog and docs; open work lives only in tickets.

### 5. Atomic Releases & Conventional Commits

- Closing a ticket is treated as a single, atomic step: moving the file to `closed/` + updating the central `CHANGELOG.md` + making a semantic commit.
- The changelog follows Keep a Changelog with an `[Unreleased]` section; merge conflicts keep both sides.
- Every commit message is a Conventional Commit in English and explicitly references the ticket ID:
  `feat(scope): brief description (ref TCK-101)`
- Commits count as publishing: no absolute paths, user names or secrets in committed files.
- This creates an unbreakable, easily searchable audit trail between your code, commits, and tickets.

## Changes in 1.1.0

- Optional `pool/` and `epics/` folders, configurable folder name.
- Duplicate search, next-ID rule and single ID owner for parallel agents.
- Progress notes, richer `## Verification` content, changelog and commit-publishing rules.
