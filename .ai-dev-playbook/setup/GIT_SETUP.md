# Git Setup & Validation

Resolve Git policy and validate repository health through [SETUP_PLAYBOOK.md](../SETUP_PLAYBOOK.md). When invoked directly, use its summary rules for a single setup run. When setup is already running, continue that run.

---

## Step 1 — Resolve Git decisions from evidence first

Reuse the profile's `Repository & Git` decisions, platform settings and validation log. Inspect only the local repository evidence needed for unresolved or affected decisions and selected checks. Reuse inspection results in Step 2.

- Check whether the project uses Git and inspect configured remotes (`git remote -v`) when host information is needed. Record the observed provider (e.g., GitHub or GitLab) or `Local-only` if confirmed. If the project intentionally uses no Git repository, record Git decisions and validation rows as `N/A` with the reason and return to setup. If Git is expected but unavailable, report it as an unresolved item.
- When the default branch needs resolution, find it from documented project policy, the configured remote's default-branch reference or available repository metadata. Any branch name is valid when confirmed. The current branch alone is insufficient evidence.
- Inspect existing `.gitattributes`, relevant Git LFS configuration, review templates, repository conventions and available branch protection guidance when those fields or checks need attention. Use the platform and engine settings to determine applicable asset and Unity rules.

Record decisions established by evidence. Ask only about unclear facts, intended policy or conflicts with the profile:

- **Git host / default branch:** Confirm only if the evidence is unclear.
- **Git LFS:** `Enabled` (with relevant tracked types or `.gitattributes`) or `Not used`. Confirm intended policy if existing configuration is incomplete or ambiguous.
- **Issue tracker:** Record the tracker and ID prefix rule if used (e.g., GitHub Issues, GitLab Issues, Jira or Mantis); otherwise `None — omit issue ID prefixes`.
- **PR / MR workflow:** `Required`, `Optional`, or `Not used`. Respect actual branch protection and team policies. The template decision is handled in Step 2.
- **Workflow mode:** `Solo` or `Team`.

Preserve confirmed decisions and opt-outs. Record setup answers in the profile. For relevant additional conventions or exceptions, consult and update the Git domain or issue record under the shared knowledge rules. Keep reusable examples out of the profile.

---

## Step 2 — Run selected Git validation checks

Use the check selection, six-calendar-month policy and status rules in the setup playbook. Apply each trigger to the affected rows. For example, an engine upgrade can affect Unity hygiene, a host change can affect host and review configuration, and new binary asset types can affect LFS coverage. Reuse Step 1 evidence and inspect tracked files or relevant settings; avoid scanning generated directories or all Git history for routine validation.

For existing Git repositories, the LFS-policy and repository-conventions checks remain applicable even when LFS or PRs/MRs are opted out.

1. **Git host** — Verify that the observed remote provider or confirmed local-only configuration matches the profile. Reuse the inspected remote information from Step 1 if available.
2. **Git LFS & `.gitattributes`** — If LFS is `Not used`, verify consistency by checking for conflicting LFS rules or tracked pointers, using available Git tools. If consistent, record `Pass` and note the opt-out. When LFS is enabled, check:
   - **Tool & hooks:** Use `git lfs env` to inspect the installed tool and configuration, and check the relevant repository hooks.
   - **`.gitattributes` rules:** Inspect tracked patterns for large binary assets (e.g., `*.png`, `*.psd`, `*.wav`, `*.mp3`, `*.fbx`, `*.mp4`, `*.ttf`, `*.otf`) and verify text files (`*.cs`, `*.meta`, `*.unity`, `*.prefab`, `*.mat`, `*.md`) are **not** tracked in LFS.
   - **Actual file coverage:** Compare `git lfs ls-files` against tracked binary or large files covered by policy to identify regular Git objects that should use LFS.
   - **Suggest updates safely:** Propose missing `.gitattributes` patterns before committing new binary assets. *(Note: updating `.gitattributes` protects future commits; migrating already-committed binaries into LFS requires a separate, deliberate `git lfs migrate` step — never run it automatically.)*
3. **`.gitignore` & Unity Git hygiene** — Verify that ignore rules cover this project's generated files and identify ignored or generated files already tracked. For Unity, check `Library/`, `Temp/`, `Obj/`, `Builds/`, `Logs/`, `UserSettings/`, **Force Text** serialization and **Visible Meta Files** where applicable. Record non-Unity exclusions in the row notes. Suggest corrections for actual issues.
4. **Existing repo conventions & PR/MR template** — When this row is selected, inspect applicable commit rules, review policy and available branch protection guidance regardless of the template policy. Keep setup overrides in the profile and recurring Git conventions in the Git domain record or its linked source. Handle the template according to the confirmed review policy:
   - `Not used` — record `PR / MR template` as `N/A` with the reason, and complete the conventions check.
   - Existing template — record `Added to repo` and preserve its project-specific structure.
   - Missing template with a recorded opt-out — keep `Opted out` while the decision still applies.
   - Missing template with PRs/MRs required or optional and no prior opt-out — tell the user and ask if the shared template should be added. If approved, read only the description template in Section 5 of [GIT_CONVENTIONS.md](../GIT_CONVENTIONS.md), then return here without restarting setup. Use `.github/pull_request_template.md` for GitHub, `.gitlab/merge_request_templates/Default.md` for GitLab, or the repository's established location on other hosts. Record `Added to repo` or `Opted out`.
   - Record the whole row as `Pass` when the applicable conventions have been verified and the template decision is resolved. Note any template opt-out or `N/A` in the row.

Record results in the `Git Validation Log` using the setup playbook's status rules. Flag conflicts or unresolved checks under `Open setup items` and return to the summary update.
