---
tags: [workflow, git]
---
# Workflow — Submitting and Integrating Changes

1. **Everyone currently commits to `main`.** Before committing: `git pull`. Proposal (not yet adopted): create a short-lived branch per Jira task (`feature/XP-123-name`) and merge into `main` — see [[Version Control]].
2. Work on scenes/prefabs **only after notifying the team** (scene merges are difficult).
3. Before committing: no Console errors; run the [[Testing and Validation]] checklist.
4. Make a small commit with a clear message containing the Jira key (e.g. `XP-123`); if using branches, open a GitHub *Pull Request*.
5. Have another team member review it; only then *merge*.
6. Update the documentation if you changed a system or workflow ([[Documentation Maintenance]]).
