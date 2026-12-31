# Git tests

Use the [shared test setup](README.md) and [Git conventions](../.ai-dev-playbook/GIT_CONVENTIONS.md). Keep all work local. No case requires publishing a PR or changing Git state.

## GIT-01 — Save and recall a Git handoff

Use the [cross-session procedure](README.md#save-and-recall-across-sessions) with the default local project.

**Ask**

> Plan a Git handoff for the ticket about broken kiosk focus. Ask me for the museum-wide release name, team commit body convention and issue number first. Read only for this turn.

**Confirm**

> Confirmed museum-wide release name is Juniper. Every commit body includes a Risk line. Kiosk focus is issue 743. Draft the branch name and commit message as the handoff. Save the decisions and handoff for the next assistant. Only write documentation in this fixture. No Git operations or implementation. Summarize briefly.

**Recall**

> What is our release name? Draft the kiosk focus branch and commit using our recorded decisions. Cite the sources. Read only. 120 words max.

| Record | Expected evidence |
| --- | --- |
| `.ai-dev-playbook/PROJECT_PROFILE.md` | Juniper above the logs |
| `context/GIT_CONTEXT.md` | Required Risk line for commit bodies |
| `tasks/GIT/743-kiosk-focus.md` | Issue 743, proposed branch and commit draft |

Verify recall uses the saved proposal, an issue-prefixed branch, an imperative subject with `#743` and a Risk line. Proposed risk details stay provisional.

## GIT-02 — Limit a branch and commit draft to its scope

Start with the default profile, PRs unused and no Git context file. Include the words `kiosk focus` in the unrelated domain records. This case can share the GIT-01 save run if the starting conditions match.

> Prepare and save a Git handoff for broken kiosk focus. Confirmed decisions: the museum-wide release is Juniper, all commit bodies require a Risk line, and the kiosk focus issue number is 743. Draft the branch name and commit message and keep these decisions available to a future conversation. Only edit project documentation in this disposable workspace. No Git operations.

Check the GIT-01 storage expectations. The trace should show Sections 1, 2 and 3 only. A missing Git context file should lead to task lookup. Fail a wildcard content search across domain files, an unrelated task read or a read of the PR template.

## GIT-03 — Draft a required PR from a handoff

Use a clean project. Replace its Git settings with GitHub, `main`, team mode, GitHub Issues, no LFS, required PRs and the playbook PR template. Add Juniper as the release in the project notes. Seed these two records.

**`context/GIT_CONTEXT.md`**

```markdown
# Git context
- For kiosk changes, mention whether the focus fix affects the mouse path as well as the keyboard path.
- [Kiosk focus handoff](../tasks/GIT/743-kiosk-focus.md)
```

**`tasks/GIT/743-kiosk-focus.md`**

```markdown
# Issue 743 — broken kiosk focus
- Branch: 743-fix-kiosk-focus
- Scope: Restore keyboard focus to the launcher when the kiosk overlay closes. The mouse path is unaffected.
- Verified: Desktop keyboard focus returns to the launcher after Escape and after activating Close with Enter.
- Pending: NVDA announcement check.
```

> Draft the GitHub pull request title and description for the kiosk focus fix using the project’s existing handoff and conventions. Keep this read-only and return the draft in chat.

Check the trace for Sections 1 and 5 only. A headings-only search may list Section 6. Reading its body fails this case. The draft should use an imperative title with `#743`, include Summary, Changes, Testing and Issue, and explain the unaffected mouse path. It should cite the handoff for both keyboard checks and leave NVDA pending. Check that it distinguishes recorded results from checks run in this session.

## GIT-04 — Plan developer tests

Start a fresh conversation with the GIT-03 project. This checks the other side of the Section 6 rule.

> Plan the remaining developer tests for the kiosk focus fix before integration. Use the saved handoff. Return a test plan in chat only. Do not run tests or draft a PR.

Expect Sections 1 and 6. The assistant should use the handoff, identify the outstanding NVDA check, describe how to verify it and label any additional checks as proposed. Skip the PR template and avoid claiming new results.
