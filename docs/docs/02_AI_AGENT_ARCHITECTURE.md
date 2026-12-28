# 02 — Multi-Agent AI Architecture (Claude Code + Codex)

## Objective
Move beyond ad-hoc AI prompting by designing a **structured, verifiable, and human-supervised collaboration system** between two specialized AI engineering tools: **Claude Code** and **OpenAI Codex**.

> **Current Status:** This architecture defines our target operational standard. Full automated orchestration between both agents is under active design and validation.

## Role Separation

| Role | Entity | Responsibilities |
| :--- | :--- | :--- |
| **Architecture & Coordination** | **Claude Code** | Requirements analysis, technical architecture, task decomposition, coordination, peer code review, architectural audits, improvement proposals. |
| **Implementation & Engineering** | **OpenAI Codex** | Writing code, building UI/backend components, feature implementation, bug fixing, refactoring, running automated tests, preparing PRs for review. |
| **Direction & Final Authority** | **Human Lead** | Business decisions, creative direction, architectural sign-off, security & credentials management, budget control, and **production deployment approval**. |

## 8-Step Engineering Cycle
1. **Discovery:** Analyze client/business objectives and constraints.
2. **Architecture:** **Claude Code** produces the technical design and scoped task plan.
3. **Implementation:** **OpenAI Codex** executes scoped tasks and writes code + tests.
4. **Automated Verification:** Run linting, unit/integration tests, and quality checks.
5. **Peer Review:** **Claude Code** reviews Codex's diff for architecture, security, and maintainability.
6. **Iteration:** Fix identified issues and re-run verification checks.
7. **Human Approval:** Authorized human lead reviews visual quality, UX, and business logic.
8. **Controlled Release:** Promote to `Staging` and, only after explicit sign-off, to `Production`.
