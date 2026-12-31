# Project Setup Playbook

Maintain `.ai-dev-playbook/PROJECT_PROFILE.md` for onboarding and re-validation. Follow [Start here](../AGENTS.md#start-here). An explicit setup or re-validation request can invoke this checklist directly. If a setup module calls back to this checklist, continue the current setup run. Reuse information and documents already available.

---

## Step 1 — Review the profile and identify work

1. Use only `.ai-dev-playbook/PROJECT_PROFILE.md` as the project profile. For a read-only review, report missing information and proposed changes in chat.

   Reuse any [migration](MIGRATION.md) findings. Otherwise, if the profile is missing, check project instructions and look for `PROJECT_PROFILE.md` by filename. If unclear, ask once where the project keeps its decisions. Follow the migration guide before writing when you find an existing profile elsewhere, scattered decisions to import or conflicting profiles.

   If the profile is still missing, use the [template](PROJECT_PROFILE.template.md) for the review. Create the file only during writable setup.

   Reuse decisions already read and load the profile's validation logs. For legacy profiles, add or repair summary fields with the template defaults, retain confirmed decisions and existing check dates, and adopt the `## Validation Logs` heading with the existing logs under it. Keep setup and project-wide decisions, overrides and exceptions above that heading. Remove obsolete template examples and procedural instructions from the live profile. Resolve relative links from `.ai-dev-playbook/`.
2. Use `TBD` for unknown decisions, `N/A` with a reason for inapplicable decisions, and concise project-scoped wording for confirmed values. Ask only about unresolved or affected decisions. For missing `N/A` reasons, use existing project evidence when clear.
3. Review the required checks against the current setup revision in [AGENTS.md](../AGENTS.md). A general setup request uses normal check selection. Re-run current checks only when explicitly requested or affected by a known trigger. For a known revision change, review applicable changed requirements and reuse the remaining valid results. If the recorded revision is missing or unknown, review the applicable modules once. Select only unresolved decisions and checks that are missing, non-passing, undated, future-dated, more than six calendar months old or subject to a known trigger, explicit re-validation request or changed requirement. A justified, wholly inapplicable check remains `N/A` while its reason applies.

   For migration from revision 1 or 2 to 3, add the Unity Tooling Validation Log from the template and review its two checks. For revision 1, also recheck Git log rows 2 and 4 marked `N/A` in projects using Git. Opting out of LFS or PRs/MRs still requires those policy checks. Other settled decisions and still-valid checks carry forward.

Apply the three knowledge levels in [AGENTS.md](../AGENTS.md) to answers gathered during setup. Store cross-domain facts above the logs and route narrower decisions to their own records. Domain and task records are optional. Their absence or ordinary updates never make setup due. Recheck only affected setup requirements when those decisions change.

### Invalidate the summary when setup changes

When an assistant or human changes a setup decision or validation result, discovers an unresolved applicable decision, or encounters a project-change trigger or explicit re-validation request, update the profile as part of that work:

- Set `Profile complete` to `No` if applicable decisions are unresolved or need review. Keep `Yes` if the decisions remain confirmed and only validation is affected.
- Set `Validation date` to `Unvalidated` when changing setup decisions or validation results, when a previous check is invalidated or explicitly requested again, or when validation coverage is uncertain. Mark each invalidated or explicitly requested check `TBD` with the reason for re-validation (retain its previous check date and notes for reference). If uncertain which checks are affected, mark the potentially affected checks for review. Keep newly verified results for the summary update in Step 3.
- Reset `Setup revision` to `Unverified` when new or revised setup requirements need review. A revision mismatch also opens this checklist on the next session.

Persist invalidation before beginning affected setup work, including when the work must pause. Use Step 3 to restore the summary after reviewing decisions and check results. When the six-month deadline alone prompts setup, the existing oldest date continues to signal overdue checks until they have been rerun. Respect read-only requests: report discovered triggers or unresolved items and defer profile writes until setup or changes are authorized. Carry any discovered trigger forward within the session.

---

## Step 2 — Run Sub-Setup Modules (only if needed)

Process the selected modules in this order, skipping those with no selected work. Explicit requests to re-validate a specific item can be limited to that item and its prerequisites. The summary will continue to reflect any outstanding checks. Collect local repository evidence before asking for decisions, and reuse it during validation. Keep essential project settings ahead of any checks that depend on them.

1. **Target platform & hardware setup:** [setup/PLATFORM_SETUP.md](setup/PLATFORM_SETUP.md) — resolve applicable build targets, hardware, SDK, engine and UI decisions first, then validate Unity tooling where applicable.
2. **Git setup & validation:** [setup/GIT_SETUP.md](setup/GIT_SETUP.md) — Git host, LFS, ignore rules, repository conventions and review policy. Use this module for questions about those setup checks, and validate only selected sub-steps using the recorded project settings. Load [GIT_CONVENTIONS.md](GIT_CONVENTIONS.md) during setup only for the PR/MR template when needed.

Update the check selection when newly confirmed decisions change applicability or validation scope.

---

## Step 3 — Record results and update the Setup Summary

Record each checked item's date (`YYYY-MM-DD`), status (`Pass`, `Fail`, `Skipped`, or `N/A`) and a brief note under its validation log. A successful check of an applicable policy is `Pass` even when that policy opts out of an optional feature. Reserve `N/A` for wholly inapplicable checks with a reason. Use `Fail` for observed problems and `Skipped` for checks that could not be performed. Record unresolved items and clear them after resolution. For an explicit read-only setup review, report these results and summary changes in the response instead of updating the profile.

Update the `Setup Summary` using the confirmed decisions and all applicable validation logs:

- **Profile complete** — set `Yes` when every applicable setup decision is confirmed or has a valid `N/A`. Otherwise set `No`. A stale or failing validation does not by itself make a confirmed decision incomplete.
- **Setup revision** — record the current revision from [AGENTS.md](../AGENTS.md) once all applicable requirements have been reviewed and outstanding decisions/checks are represented in the profile. Use `Unverified` until that review is done.
- **Validation date** — use the oldest `Last checked` date among all applicable required checks if every required check has a valid `Pass` result and date. Exclude `N/A` checks while their recorded reason still applies. If all checks are `N/A`, record the date their applicability was verified together. Use `Unvalidated` if any required result is missing, invalid, non-passing, pending re-validation due to a project change, revised requirement or explicit request, or if coverage is uncertain. A date in the future is invalid. A valid date may be overdue.

Compute the oldest applicable date from the results actually recorded, including any overdue checks that were not rerun. Refresh it only when those results justify it. If setup is incomplete, report unresolved items and resolve any blockers before dependent project changes. When the authorized change itself resolves a check, keep the affected result pending and validate the resulting state before marking it `Pass`. For other read-only work, use available confirmed information.

Return to the task and let [AGENTS.md](../AGENTS.md) select its conventions guides. An explicit setup-only request ends with the setup results. Avoid re-entering setup during this run.
