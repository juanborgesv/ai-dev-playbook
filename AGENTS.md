# AI Dev Playbook Instructions

Apply these instructions in projects adopting the AI Dev Playbook. File paths start at the repository root. Markdown links resolve from the containing document. For standalone playbook maintenance, keep the template generic and run setup only on request.

## Start here

1. Read `.ai-dev-playbook/PROJECT_PROFILE.md` at session start, if present. If absent, use a legacy root `PROJECT_PROFILE.md` when available. If neither profile exists, the template is [PROJECT_PROFILE.template.md](.ai-dev-playbook/PROJECT_PROFILE.template.md). Follow the setup gate below before creating a project profile. Locate the `## Validation Logs` heading (legacy `## Git Validation Log`) with a heading-only search, then read only the lines preceding it. Retry failed searches (in PowerShell use explicit `-Path` and `-Pattern`). If the tool lacks partial reads or a successful search finds no boundary, read it once. Review logs only for setup or requested diagnostics, and read later project notes when relevant. Use confirmed platform, hardware, SDK, engine, UI and other project decisions, including explicit exclusions, before planning or advising. Clarify conflicts with the request.
2. Check the `Setup Summary`. The current setup revision is `3`. Setup is current when:
   - `Profile complete` is `Yes`.
   - `Setup revision` matches the current revision.
   - `Validation date` is a valid `YYYY-MM-DD` date, no later than today and no more than six calendar months old.
   - There is no known re-validation trigger, new or revised applicable setup requirement, or explicit user request for setup or re-validation.

   Missing or invalid summary information requires setup. Triggers include changed or newly unresolved setup decisions, target/platform or engine changes, Unity tooling or known Unity execution-environment changes, Git host changes, new large binary asset types and reported drift.
3. Follow [SETUP_PLAYBOOK.md](.ai-dev-playbook/SETUP_PLAYBOOK.md) on explicit request or before project or Git-state changes when due. For other read-only tasks, defer setup, resolve only needed facts and report relevant issues without profile edits. Carry discovered triggers forward in the session. Recheck the gate before new write work or when a trigger arises, persist invalidation before affected changes, and verify the resulting state.

## Use and maintain project knowledge

Under `.ai-dev-playbook/`, use three levels. Before asking, planning or answering a recall request, check the relevant records in order. Skip unrelated domains and tasks.

1. **Project** — reuse the profile. Keep cross-domain facts such as purpose and movement in Project Notes & Exceptions and setup decisions in their named fields.
2. **Domain** — check the exact `context/<DOMAIN>_CONTEXT.md` path for each active workflow (UI, GIT, SCENE, UNITY or another domain). Read only applicable rules and links. If absent, continue to task lookup without searching other domain files.
3. **Task** — follow a relevant link or look up the named screen, issue or scene by filename or identifier. Start with filenames. Scope any content search to the active task folder or relevant project records. Read the current summary and needed details. Prefer existing project records. Default to `tasks/<DOMAIN>/<task-slug>.md` when a durable record is needed. Link nonstandard locations from the domain file.

During authorized writes, save confirmed answers, durable decisions and requested outputs at the narrowest applicable level before handoff. Create records on demand. Keep one authoritative value, link to it and verify retrieval by reading only the changed sections. Keep verification above the profile log boundary too. When a rule broadens, move it and update references. Mark proposals, scoped exceptions and superseded decisions clearly. Resolve material conflicts before affected work. For read-only or chat-only work, report any decisions needing persistence without editing files. Only setup-relevant changes affect validation.

## Unity Editor work across all tasks

For Unity Editor operations, confirm the intended project is open and connected through the Unity CLI and Pipeline package (`com.unity.pipeline`). Prefer a dedicated `unity command`, then `unity command script eval` with Unity APIs if available. Verify changes in the Editor. Never edit Unity-serialized YAML directly (including `.unity`, `.prefab` and `.asset`), by hand or by script.

If the required operation is unavailable, diagnose with read-only checks, pause the affected work and ask the user to restore access (for example, open the project or install Pipeline) or approve another Editor integration. Do not silently switch methods or install dependencies. Independent planning, read-only inspection and ordinary source edits can continue without the Editor. Report any outstanding Editor verification.

## Load task-relevant guides

- For Git setup or validation questions (including Git LFS), follow only the setup path above. Open Git conventions during setup only if the review template is needed.
- For Git workflow tasks or reviews, read Section 1 of [GIT_CONVENTIONS.md](.ai-dev-playbook/GIT_CONVENTIONS.md) first and select only the sections it routes to. Routine inspection (`git status`, `git diff`, `git log`, `git show`) needs no conventions guide.
- For UI design, implementation or review, read only Section 1.1 of [UI_WORKFLOW.md](.ai-dev-playbook/UI_WORKFLOW.md) first, then use its task routing to select the needed subsections. Routine code inspection needs only the applicable project guidance.
- For scene, level or environment work, start with only Section 1.1 of [Scene Design & Implementation](.ai-dev-playbook/SCENE_WORKFLOW.md). Follow its routing for the current step and existing records. Development environment setup uses the setup path above.
- For Unity-specific decisions about assets, prefabs, components, loading or project settings, start with only Section 1 of [Unity Conventions](.ai-dev-playbook/UNITY_CONVENTIONS.md). Combine it with the active UI or scene workflow when needed. Skip it for setup, simple profile recall, engine-independent design and non-Unity work.

For bounded reads, locate the headings with a heading-only search and request only the needed line ranges (or use bounded text reads in a shell). If the available reader returns a whole file, reuse that single read. Refresh only changed information or newly needed sections. Keep reusable rules in the guides.
