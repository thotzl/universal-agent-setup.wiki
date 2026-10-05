# 03 - Vibe Coding (Rapid Spike Mode)

## Developer Overview

The **Vibe Coding** module provides a deliberate, high-velocity operational mode tailored for hackathons, proofs-of-concept (PoCs), visual drafts, and throwaway spikes. It gives the agent explicit permission to bypass heavy architectural ceremonies, test suites, and strict formal gates in favor of immediate runtime iteration.

> **Note:** For durable, production-grade architecture, use **[14. Agentic Engineering](14-core-agentic-engineering)** instead.

### Why This Skill Exists

When building quick prototypes or testing new ideas, standard engineering constraints (rigorous TDD, modular plugin hierarchies, comprehensive schema abstractions) slow down experimentation. This skill relaxes those guardrails while keeping prototype code clearly tagged and isolated.

---

## Practical Impact

When this module is active in a project, the agent will:

1. **Bias for Immediate Runtime Output:**
   Deliver working, visually interactive results in minimum turns rather than proposing multi-phase roadmaps or debating architectural alternatives.
2. **Defer Tests:**
   Skip unit, integration, or regression test suites during the spike unless explicitly requested.
3. **Pragmatic Typing & Inline Logic:**
   Colocate logic directly where needed rather than engineering multi-tier abstractions or premature plugins.
4. **Quarantine Tagging:**
   Mark experimental files with `// SPIKE / PROTOTYPE - NOT ARCHITECTURAL STANDARD` to prevent prototype code from being mistaken for production standards.
5. **Fail-Fast Pivoting:**
   Abandon stuck approaches within 2 turns and switch to simpler alternatives rather than over-engineering fixes.
