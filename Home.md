# Universal Agent Setup

Deterministic, modular, and industry-standard AI agent scaffolding and skills installer.

This repository provides a highly optimized set of workflow files, unyielding behavior baselines, and engineering principles that trim any AI agent (e.g., Cursor, Gemini, Claude, Copilot) for maximum precision, safety, and efficiency across any codebase.

---

## 🏛️ Directory Structure

```text
universal-agent-setup/
├── package.json
├── README.md                  # Root pointer to this Wiki
├── bin/
│   └── cli.js                 # Interactive Node-native installer
├── wiki/                      # GitHub Wiki Submodule (Flat Folder)
│   ├── Home.md                # This page (Wiki Landing Page)
│   ├── _Sidebar.md            # Wiki Sidebar / Table of Contents
│   ├── ARCHITECTURE.md        # Deep dive into modular compilation and includes
│   ├── SCRIPTS.md             # Guide on using the bundled neutral agent scripts
│   ├── 01-behavioral-baseline.md
│   ├── 02-analytical-shortcuts.md
│   ...
│   └── 11-skill-creator.md
```

## 🚀 Installation & Integration

To bootstrap or integrate the scaffolding into any target codebase:

1. Navigate to your target project directory in your terminal.
2. Run the interactive installer using the NPM prefix path:
   ```bash
   npm start --prefix <path-to-universal-agent-setup-repo>
   ```

### Path Resolution Examples:

The installer supports absolute, relative, and shell home-directory (`~`) shortcuts. Choose the command that matches where you cloned the repository:

- **Standard home-directory shortcut (`~`):**
  ```bash
  npm start --prefix ~/projects/universal-agent-setup
  ```
- **Relative path resolution:**
  ```bash
  npm start --prefix ../universal-agent-setup
  ```
- **Absolute system path resolution:**
  ```bash
  npm start --prefix /var/repos/universal-agent-setup
  ```

### 🛠️ Command Line Subcommands

The CLI supports advanced modular subcommands in addition to the standard interactive installation wizard:

- **List all available skills from the manifest:**
  ```bash
  node bin/cli.js skill list
  ```
- **Install a specific skill directly (headless):**
  ```bash
  node bin/cli.js skill add <id> --target <target-directory> [--mode <safe|overwrite>]
  ```
- **Update all currently installed skills to the newest version:**
  ```bash
  node bin/cli.js skill update --target <target-directory>
  ```

---

## 🛠️ Workspace Script Shortcuts

If you are working directly inside the `universal-agent-setup` repository itself, you can manage the installer using the package scripts:

```bash
npm start     # Runs the interactive CLI installer locally
npm test      # Runs the comprehensive E2E and compliance test suite
```

### Installation Modes:

- **Safe Merge (Default):** Appends the unyielding behavioral rules to your existing `AGENTS.md` inside a `# --- UNIVERSAL AGENT DIRECTIVES ---` block and copies selected skills without deleting existing project-specific skills.
- **Overwrite:** Wipes the target `.agents/` folder and completely replaces your root `AGENTS.md` and `.aiignore` configurations.

---

## 🛠️ Troubleshooting & Manual Redirection

If the installer encounters file-permission or write restrictions, it will gracefully warn you in the console. If any of the agent-typical files (`.cursorrules`, `.windsurfrules`, `.clinerules`, `.copilotrules`) cannot be written automatically, simply **manually paste** the following redirection block at the top/bottom of your respective editor rule file:

```markdown
# ==============================================================================

# Universal AI Agent & Copilot Redirection

# ==============================================================================

# This workspace utilizes a unified cognitive rule-structure. To prevent context

# drift, hallucinations, or anti-hallucination rule violations, ALL AI agents

# (Cursor, Copilot, Windsurf, Gemini, Cline, Roo Code, etc.) working inside this

# codebase MUST read, internalize, and strictly prioritize:

#

# 1. The master root mandates in: AGENTS.md

# 2. The compiled, flattened specialized skills in: .agents/skills/

# ==============================================================================
```

---

## 🛠️ Compilation & Compilation Engine

To ensure dry maintenance, common concepts (like KISS/DRY or pre-flight check-lists) are stored as atomic markdown snippets inside `template/shared/`.

The installer (`bin/cli.js`) automatically parses and resolves these `{{ INCLUDE: file.md }}` patterns on the fly.

This provides the best of both worlds:

1. **DRY Maintenance:** Edit shared concepts in a single file inside this repository.
2. **Flattened AI Context:** The agent in the target repository gets a complete, self-contained markdown file, minimizing context-jumping and reading errors.

---

## ⚖️ Development & Testing

This project prioritizes high test coverage. Always run verification suites after modifying the CLI or includes:

```bash
npm test
```

---

## 📓 Universal Skill Modules

Below is the complete, documented catalog of modular skills included in this scaffolding system. Click any skill to read its purpose, operational guidelines, and developer impact:

- [01. Behavioral Baseline](01-core-behavioral-baseline) - Core direct tone, sparring partner rules, and fluff suppression.
- [02. Analytical Shortcuts](02-core-analytical-shortcuts) - AIC, CoT, MECE, Raw, and Inquiry directive vocabulary.
- [03. Vibe Coding (Rapid Spike)](03-core-vibe-coding) - Rapid prototyping, UI spikes, and hit-run-iterate throwaway code.
- [04. Code Craft Guide](04-core-code-craft) - Implement-Review-Simplify loops, KISS, DRY, and Pre-flight checklist.
- [05. Technical Standards](05-core-technical-standards) - Schema-First design, ECS data-logic separation, and API stability.
- [06. Testing Strategies](06-core-testing-strategies) - Reproduction-First bugfixing, tier lanes, and surgical mocking boundaries.
- [07. Database Safety](07-core-database-safety) - Schema evolution control, transactional mutations, and clean local resets.
- [08. Operations & Ticketing](08-core-ops-and-ticketing) - GitOps, in-code status-neutral markdown tickets, and atomic releases.
- [09. Browser Automation](09-core-browser-automation) - WebMCP protocols, browser state-injection (Redux/Zustand), and A11y snapshots.
- [10. Context Management](10-core-context-management) - Sandbox environment (`.agents/artifacts/`), extractive local script log filtering.
- [11. Skill Creator Guide](11-core-skill-creator) - Progressive disclosure design patterns and packaging of custom project skills.
- [12. Redux Investigator](12-core-redux-investigator) - Live Redux state analysis, JS evaluations, and action dispatching.
- [13. Project & AI Workflows](13-core-project-workflows) - Context persistence, REPO_MAP sync, and Phase-gates limits.
- [14. Agentic Engineering](14-core-agentic-engineering) - Master orchestrator: Dual-loop governance, spec-driven verification, and circuit breakers.
- [15. Wiki Builder](15-core-wiki-builder) - Linked Markdown wiki: structure and article rules, compile/recompile/audit from local sources, manual content preserved.
- [16. Increment Workflow](16-core-increment-workflow) - Fixed per-increment sequence from plan to report; tests, docs, ADR, ticket, changelog, commit and version as one bundle.
- [17. Multi-Agent Collaboration](17-core-multi-agent-collaboration) - Several agent sessions on one repo: roles, branch per session, merging, compact messages, bundled checks, token efficiency.
