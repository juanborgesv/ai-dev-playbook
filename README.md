# AI Dev Playbook

Reusable, tool-agnostic workflow playbooks and conventions designed to be read by **any AI coding assistant** (Antigravity, Claude, ChatGPT, etc.) and human developers.

Instead of re-explaining repository rules and project setup at the start of every session, these guides establish a single, portable workflow: **learn project decisions once, record them in the repo, validate setup cleanly, and keep history traceable.**

---

## How It Works

This repo uses a **two-layer model**:

1. **Reusable Playbooks (this repo)** — Shared checklists and conventions that stay the same across projects.
2. **Per-Project Profile (`PROJECT_PROFILE.md`)** — Lives inside each project's repository root and records decisions unique to that project (Git host, LFS policy, issue tracker usage, PR/MR workflow, Unity/UI settings, and validation history).

When starting work on a repo, an AI tool reads `PROJECT_PROFILE.md` first, asks only for missing or `TBD` decisions, validates stale or unverified checks, and follows the matching convention guide.

---

## Contents

| File | Purpose |
| :--- | :--- |
| [SETUP_PLAYBOOK.md](SETUP_PLAYBOOK.md) | Entry-point checklist: checks/creates `PROJECT_PROFILE.md`, gathers missing decisions, runs Git & repo validation (with a 6-month re-validation policy), and routes to modular guides. |
| [PROJECT_PROFILE.template.md](PROJECT_PROFILE.template.md) | Template copied into each project's root as `PROJECT_PROFILE.md`, including the `Git Validation Log`. |
| [GIT_CONVENTIONS.md](GIT_CONVENTIONS.md) | Host-agnostic rules for branch naming, commit messages, PR (GitHub) / MR (GitLab) titles and descriptions, developer testing, merging, and cleanup. |

### Planned Modules
- `UNITY_CONVENTIONS.md` — Folder structure, prefab vs. scene rules, and project hygiene.
- `UI_WORKFLOW.md` — Role-tagged reference planning and two-phase UI creation/update workflow.

---

## Quick Start

### In a new or existing project
1. Copy `PROJECT_PROFILE.template.md` into your project's repo root as `PROJECT_PROFILE.md` (or let the AI create it during Step 1).
2. Point your AI tool at `SETUP_PLAYBOOK.md` and ask:
   > *"Run `SETUP_PLAYBOOK.md` for this repository."*
3. Answer the setup questions once (e.g., default branch, issue tracker, Git LFS, PR/MR workflow). The AI records your answers in `PROJECT_PROFILE.md` and logs each validation check in the `Git Validation Log`.

### Keeping it in sync across AI tools
If you use tool-specific instruction files (`CLAUDE.md`, `AGENTS.md`, etc.), keep them thin and point them directly to `SETUP_PLAYBOOK.md` and `PROJECT_PROFILE.md` so all tools share one source of truth.

---

## Contributing / Customizing

This playbook is meant to evolve as your workflows mature:
- Keep reusable rules in the playbook/convention files.
- Keep project-specific answers and exceptions in each repo's `PROJECT_PROFILE.md`.
- Add new validation tables (e.g., Unity or UI validation logs) with explicit prefixes so they never collide with `Git Validation Log`.

---

## License

TBD — see license recommendation (MIT recommended for public sharing).
