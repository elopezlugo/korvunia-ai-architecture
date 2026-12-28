# 03 — Security, Environment & Quality Standards

## Philosophy: Quality Before Speed
A project is **never** considered complete simply because it "works." We avoid unnecessary complexity, but we do not ship products with unresolved accessibility, visual, security, performance, or maintainability flaws.

## Definition of Done (10-Point Checklist)
Every deliverable must pass verification across:
1. **Functionality** — Requirements work reliably as specified.
2. **User Experience (UX)** — Clear, intuitive navigation and flows.
3. **Visual Design** — Intentional, brand-specific identity (no generic AI templates).
4. **Security** — Safe authentication, input validation, least-privilege access, secret management.
5. **Performance** — Fast load times and stable runtime behavior.
6. **Accessibility** — Usable across diverse abilities and assistive technologies.
7. **Compatibility** — Responsive across mobile, tablet, and desktop viewports.
8. **Code Quality** — Clean, readable, consistent, and version-controlled.
9. **Maintainability** — Documented so any developer can operate or extend it.
10. **Business Objectives** — Measurable alignment with client/product goals.

## Environment Separation Rules
| Environment | Purpose | AI Agent Access |
| :--- | :--- | :--- |
| **Development** | Active feature building and experiments | Read/Write under task scope |
| **Staging** | Pre-production testing and human QA | Controlled deployment for verification |
| **Production** | Live client/customer systems | **Restricted — Explicit human approval required** |

## Client Isolation & Security Baseline
- Strict separation of **Git repositories, credentials, databases, and confidential data** per client.
- Version control (Git) required on every project for auditability and rollback.
- Backups and recovery procedures documented prior to production releases.
