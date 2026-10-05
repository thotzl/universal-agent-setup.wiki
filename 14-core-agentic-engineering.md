# 14 - Agentic Engineering

## Developer Overview

The **Agentic Engineering** module serves as the master orchestrator for high-velocity, high-discipline autonomous engineering. It supersedes traditional prompt-and-pray workflows ("Vibe Coding") by establishing a rigorous **Dual-Loop Governance** model, deterministic verification gates, and anti-thrashing circuit breakers.

### Why This Skill Exists

Uncontrolled autonomous agents frequently fall into repetitive error loops ("thrashing"), make speculative code edits without testing, or lose sight of architectural contracts. **Agentic Engineering** bridges human architectural intent with autonomous agent execution, guaranteeing that speed never compromises system stability or type safety.

---

## Practical Impact

When this module is active in a project, the agent operates under five core disciplines:

1. **Dual-Loop Governance:**
   - **Outer Loop (Architect Control):** Complex assignments are segmented by strict **Phase Gates**. The agent pauses at each gate (`Phase X complete. Waiting for explicit 'GO PHASE Y'`) and requires explicit **Definition of Done (DoD)** criteria before starting.
   - **Inner Loop (Autonomous Execution):** Within an active phase, the agent moves autonomously through `Plan -> Test/Reproduce -> Act -> Validate -> Self-Correct` without pausing for trivial approvals.
2. **Spec-First & Deterministic Verification:**
   - Contracts, DTOs, and schemas (e.g., Zod, OpenAPI) must be locked in before application logic is written.
   - Every change must pass deterministic verification commands (linters, type-checkers, test runners). Probabilistic claims ("this should work") are prohibited.
3. **Anti-Thrashing Circuit Breakers (3-Strike Rule):**
   - If an error cannot be resolved within 3 iterations, the agent halts, resets invalid assumptions, and either proposes an alternate architecture or consults the architect.
4. **Context Budgeting & Strategic Delegation:**
   - Large searches, batch updates (>3 files), or high-output diagnostic commands are delegated to sub-agents to protect the main session's context window.
   - Long-lived session states are written to `.agents/artifacts/SESSION_STATE.md`.
5. **Architectural Guardrails (AbsProduct & KISS):**
   - Core framework code remains untouched; extensions use modular plugins/adapters (AbsProduct) and simple, explicit logic over clever abstractions.
