# AI Dev Playbook Instructions

Apply these instructions in projects adopting the AI Dev Playbook. File paths start at the repository root. Markdown links resolve from the containing document. For standalone playbook maintenance, keep the template generic and run setup only on request.

## Start here

1. The project profile records setup status and project-wide context. At session start, check `.ai-dev-playbook/PROJECT_PROFILE.md`. If it is missing, setup is due. Go to Step 3.

   If the profile exists, read only the part before `## Validation Logs`. If the heading is missing or the tool only reads whole files, read the profile once in full. Review logs only for setup or requested diagnostics. Use confirmed platform, hardware, SDK, engine, UI and other project decisions, including explicit exclusions, before planning or advising. Clarify conflicts with the request.
2. Check the profile's `Setup Summary`. Setup is due if any field is missing or fails its check:
   - `Profile complete` is `Yes`.
   - `Setup revision` is `3`, the version of the setup requirements this playbook uses.
   - `Validation date` is a valid `YYYY-MM-DD` date, no later than today and no more than six calendar months old.

   New or revised setup requirements that apply to the project, changed or unresolved setup decisions and reported discrepancies also trigger setup. Examples include adding or dropping a target platform, changing the engine, Unity tooling, Unity execution environment or Git host, and introducing a new large binary asset type.
3. Run [setup](.ai-dev-playbook/SETUP_PLAYBOOK.md) when the user requests setup or re-validation. Otherwise, if setup is due, run it before changing project files or Git state. Reuse valid results unless a change affects them or the user asks to repeat the check.

   For other read-only tasks, defer setup, resolve only needed facts and report relevant issues without profile edits. Carry discovered triggers forward in the session.

   Before starting new write work or when a trigger arises, repeat Step 2 if a profile exists. If setup is due, follow [Step 1 of the setup guide](.ai-dev-playbook/SETUP_PLAYBOOK.md#invalidate-the-summary-when-setup-changes) to mark outdated fields in the Setup Summary before affected changes. Verify the result.

## Use and maintain project knowledge

Under `.ai-dev-playbook/`, use three levels. Before asking, planning or answering a recall request, check the relevant records in order. Skip unrelated domains and tasks.

1. **Project** — Reuse the project profile read at session start. Apply relevant project-wide decisions and exceptions.
2. **Domain** — Check `context/<DOMAIN>_CONTEXT.md` for each relevant workflow (UI, GIT, SCENE, UNITY or another domain). Read only applicable rules and links. If the file is missing, continue to the task level.
3. **Task** — Check for existing records directly related to the requested work. Follow relevant links or look up the task by name or identifier. If no relevant record exists, proceed as a new task.

Skip unrelated records and avoid searching for additional context once the necessary information is available. Resolve conflicting decisions before proceeding with affected work.

### Task completion and review

When the requested work is finished, ask whether the user considers the task complete. Once they confirm, offer to review the conversation for lessons worth preserving.

Review the conversation only if the user explicitly requests it. Consider what went well, what went wrong, incorrect assumptions, the user's feedback and corrections, and decisions made during the task. Skip findings that are already documented or have no future relevance.

For each proposed addition, explain what was learned, how it could improve future work and why it belongs at the project, domain or task level. Let the user approve, revise or discard each proposal. Save only approved findings, following [Saving project knowledge](#saving-project-knowledge) below.

### Saving project knowledge

Save project knowledge only when the user explicitly asks you to save it, approves a review finding, or setup requires it. Use the most specific level that applies.

- **Project** — Save setup decisions in the corresponding profile fields and other project-wide decisions in `Project Notes & Exceptions`.
- **Domain** — Save rules shared across tasks in `context/<DOMAIN>_CONTEXT.md`.
- **Task** — Reuse an existing task record. Create `tasks/<DOMAIN>/<task-slug>.md` only when future sessions will need a new record.

Keep each decision in one place and link to it elsewhere. Clearly mark proposals, exceptions and superseded decisions. Verify changes by rereading the updated sections.

For read-only requests, report decisions worth saving without editing files. Only setup-related changes affect validation.

## Unity Editor work across all tasks

Before performing any operation that requires the Unity Editor, confirm that the intended project is open and connected through the Unity CLI and Pipeline package (`com.unity.pipeline`) or an alternative integration approved by the user.

When using the Unity CLI, follow this order:

1. Use a dedicated `unity command` for the operation.
2. If no dedicated command supports the operation, use `unity command script eval` with Unity APIs when available.

Verify changes in the Editor. Never edit Unity-serialized YAML directly, by hand or by script. This includes `.unity`, `.prefab` and `.asset` files.

If the Editor connection is unavailable or the integration cannot perform the required operation:

- Diagnose the problem using read-only checks.
- Pause affected work and ask the user to restore access or approve an alternative integration.
- Obtain explicit user approval before installing dependencies or switching integrations.

Continue independent planning, read-only inspection and source code edits that do not require the Editor. Report any pending Editor verification.

## Load task-relevant guides

- For Git tasks, start with Section 1 of [GIT_CONVENTIONS.md](.ai-dev-playbook/GIT_CONVENTIONS.md) and follow its directions. Routine inspection (`git status`, `git diff`, `git log`, `git show`) needs no guide.
- For UI design, implementation or review, read only Section 1.1 of [UI_WORKFLOW.md](.ai-dev-playbook/UI_WORKFLOW.md) first, then use its task routing to select the needed subsections. Routine code inspection needs only the applicable project guidance.
- For scene, level or environment work, start with only Section 1.1 of [Scene Design & Implementation](.ai-dev-playbook/SCENE_WORKFLOW.md). Follow its routing for the current step and existing records. Development environment setup uses the setup path above.
- For Unity-specific decisions about assets, prefabs, components, loading or project settings, start with only Section 1 of [Unity Conventions](.ai-dev-playbook/UNITY_CONVENTIONS.md). Combine it with the active UI or scene workflow when needed. Skip it for setup, simple profile recall, engine-independent design and non-Unity work.

For bounded reads, locate the headings with a heading-only search and request only the needed line ranges (or use bounded text reads in a shell). If the available reader returns a whole file, reuse that single read. Refresh only changed information or newly needed sections. Keep reusable rules in the guides.
