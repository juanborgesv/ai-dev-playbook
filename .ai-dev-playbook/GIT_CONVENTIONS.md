# Git Conventions & Workflow

Reusable Git conventions for Unity and software projects, including GitHub, GitLab and local repositories.

**Core principle — traceability:**

`Issue (optional) → Branch → Commits → PR/MR (when used) → Default branch → Issue (when used)`

Keep changes traceable by purpose, issue (when used) and verification.

---

## 1. Before Starting

For Git setup or validation questions (including Git LFS), follow [Git Setup & Validation](setup/GIT_SETUP.md) and stop here. If setup sent you here for a review template, read only the description template in Section 5 and return to setup.

For Git workflow tasks and reviews, reuse the project profile. If starting a Git write operation directly, follow [Start here](../AGENTS.md#start-here) first.

Use the shared knowledge rules to retrieve and maintain recurring naming, review and integration conventions through `.ai-dev-playbook/context/GIT_CONTEXT.md`. Keep setup policy in the profile. Use the relevant issue, branch, PR/MR or task record for scope, proposed names, verification and exceptions. Check live Git state before claiming execution. Reuse existing artifacts for traceability. Save pending decisions locally when needed. Recording a decision alone never authorizes a commit, push, publication or merge.

- **GitHub** → Use **Pull Request (PR)** terminology and GitHub Issues links.
- **GitLab** → Use **Merge Request (MR)** terminology and GitLab Issues links.
- For other providers, use the project's established terminology and link format.

Apply the profile's default branch, branch protection, issue tracker, PR/MR policy and any documented project overrides before planning repository changes:

- `Required` — integrate through a PR/MR into the configured default branch.
- `Optional` — choose the review workflow appropriate to the task and repository policy.
- `Not used` — direct commits are acceptable if repository protection allows them.

Read only the sections for the requested operations. Locate numbered headings and read nonadjacent sections separately.

- Use Section 2 for branches and Section 3 for commit messages.
- Read Section 5 for PR/MR tasks. If the project skips PRs/MRs, open it only on explicit request. For drafts, use the handoff for Testing and skip Section 6 when reporting existing results. Cite the source and mark pending or unknown checks.
- Open Section 6 only to plan, run or assess tests. Use Section 7 for integration and Section 8 for exceptions.

Use actual ticket IDs when applicable; omit the ID when no ticket exists. For commit subjects and PR/MR titles, use the same format on all supported hosts:

- With ticket — `<Action> #<Issue-ID>: <short description>`
- Without ticket — `<Action>: <short description>`

Use an imperative verb such as `Fix`, `Add`, `Update`, `Refactor`, `Remove`, `Chore` or `Docs`.

---

## 2. Branch Naming

- **With an issue/ticket ID:** `<Issue-ID>-<short-description>`
  - Examples: `42-ui-menu-change`, `108-fix-inventory-nullref`
- **Without a ticket:** `<short-description>`
  - Examples: `fix-inventory-nullref`, `redesign-main-menu-ui`, `prototype-ground-painter-cursor`

**Guidelines:**
- Keep descriptions short, specific, lowercase, and hyphen-separated.
- Avoid redundant prefixes (use `42-ui-menu-change`, not `Issue#42-ui-menu-change`).
- **One task per branch.** Avoid mixing unrelated changes (e.g., audio, save data, and UI layout) in the same branch.

---

## 3. Commit Messages

Use the shared subject format in Section 1.

**Examples:**
```text
Fix #42: Incorrect UI menu state
Add #108: Haptic feedback for gameplay events
Fix: Inventory NullReferenceException when displaying an empty list
```

**Using the body:**
Use the subject line to summarize the logical change, and the body for context that isn't obvious from the diff:

```text
Fix #42: Incorrect UI menu state

- Restore the previous menu state when returning from Settings.
- Handle empty menu entries before accessing the selected item.
```

**Guidelines:**
- Describe the actual problem/outcome in a concise subject, even when the original issue title is long.
  - Good: `Fix: Inventory NullReferenceException when displaying an empty list by guarding empty collection access.`
  - Avoid: `Added if statement.`
- Development commits do not need to be squashed as you go; squashing can be decided at PR/MR merge time.

---

## 4. Who Answers What

Use the branch for the task being developed, each commit for a logical change, and the PR/MR for the complete proposed integration.

---

## 5. Pull Request (GitHub) / Merge Request (GitLab)

Use the title format in Section 1, usually matching the primary commit subject. Follow the same description structure for PRs and MRs, including the information in each section.

**Description template:**

```markdown
## Summary
<What this PR/MR changes and why>

## Changes
-

## Testing
-

## Issue
<Link to GitHub Issue / GitLab Issue / ticket, or "N/A">
```

**Flow when using a PR/MR:**
- **Solo project:** implement → self-test → open PR/MR → self-review diff → merge
- **Team project:** implement → self-test → open PR/MR → review → (address feedback → re-review)* → approve → merge

---

## 6. Developer Testing

When preparing a change for integration, identify relevant developer testing early. Run the applicable checks before proposing integration and use the `## Testing` section to record what you personally verified. Treat formal QA sign-off as a separate activity.

```markdown
## Testing
- Opened the Inventory menu with an empty inventory.
- Verified no Console errors or exceptions were thrown.
- Tested mouse, keyboard, and controller navigation.
```

If testing does not apply (e.g., docs-only changes):
```markdown
## Testing
- Not applicable — documentation-only change.
```

---

## 7. Merging, Syncing, & Cleanup

- **Default branch:** Follow the profile's branch protection and PR/MR policy in Section 1. Keep direct commits clear and scoped where allowed.
- **Syncing branches:** Rebase or merge from the default branch when a branch drifts significantly, when upstream changes affect your work, or to surface conflicts early.
- **Merge strategy:** Prefer **fast-forward merges** when a branch integrates cleanly on top of the default branch. Commit squashing on merge is allowed depending on the change.
- **Branch cleanup:** Delete the source branch after merge by default so stale branches don't clutter active work.
- **Code review (team projects):** Address review comments through updates or discussion rather than dismissing them silently.

---

## 8. Exceptions

Urgent fixes, critical build issues, prototype branches, or work discovered mid-task are valid reasons to deviate. Even then, keep enough context in the branch name and commit message so the change stays traceable later.
