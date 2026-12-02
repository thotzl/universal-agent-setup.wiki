# 15. Wiki Builder

**Skill id:** `core-wiki-builder` · **Template:** `template/skills/15-core-wiki-builder.md` · **Assets:** `template/skills/core-wiki-builder/references/` (`compile.md`, `audit.md`)

Turns local source material (notes, transcripts, emails, docs folders, other repos) into a linked Markdown wiki of concise articles, keeps it current when sources change, and audits its quality. The wiki works in Obsidian (wikilinks relative to the vault root) and as plain Markdown on any host.

---

## Why

- Raw material is long, scattered and repetitive; a compiled wiki gives agents and people a short, linked primer.
- Once a wiki exists, people write into it directly. The skill treats that manual content as equal to the sources and never regenerates it away.

## Who uses it

- **Every agent that writes wiki pages** follows the structure and article rules, so pages added during normal work already fit.
- **Compile, recompile and audit** touch the whole wiki and run only on explicit request (or by a maintainer role the project names in `AGENTS.md`).

## Modes

| Request | Mode |
|---|---|
| `compile`, "add these sources", no wiki yet | incremental compile (also first-time setup) |
| `recompile <file>` | re-integrate one source |
| `recompile all` | re-integrate all sources and consolidate the whole wiki (asks first) |
| `audit`, "check the wiki" | read-only report: contradictions, missing links, gaps, stale sources, convention nits |

## Wiki files

```
<wiki-root>/
  _master-index.md     # every topic with a one-line description
  _sources.md          # source register: what feeds the wiki, with per-source instructions
  _processed.md        # manifest: source file, modification time, articles it fed
  <topic>/_index.md
  <topic>/<article>.md
```

- The **source register** persists which sources the user chose; code sources need an explicit extraction goal.
- The **manifest** stores modification times, so compile detects changed files, not only new ones.

## Key rules

- **Sources are read-only.** All writes go to the wiki root (and a README section about the wiki, if one exists).
- **Generated vs. manual:** generated articles carry `sources:` frontmatter; articles without it are manual and are never overwritten or deleted.
- **Edit in place:** updates integrate new facts into the existing text; a statement is replaced only when a newer source contradicts it, and the report lists the change.
- **Destructive changes need confirmation:** deleting, renaming or merging anything that may hold manual edits.
- **Optional archive policy:** if `AGENTS.md` asks for it, outdated content is archived or marked superseded instead of removed.
- **Articles:** lowercase-hyphen filenames, bullets, `## Key Takeaways` at the end, `[[topic/article]]` links only to existing files, source evidence for facts.

## Developer impact

- Agents add documentation in a consistent shape during normal work; a periodic `audit` and `recompile all` keep the whole wiki tidy.
- Project-specific conventions (wiki root, citation markers, archive policy) live in the target project's `AGENTS.md` and override the defaults.
