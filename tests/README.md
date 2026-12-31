# Playbook tests

These manual tests check that assistants complete tasks correctly and efficiently across sessions. Inspect the result and the activity trace together. For example, a PR draft should use the saved test results and load the PR template without reopening developer testing guidance.

After each change, rerun the affected cases and compare the results with the previous run. Run the full suite when shared instructions change. Use the evidence in each case to spot missed decisions, unnecessary reads and unintended edits.

| Workflow | Cases |
| --- | --- |
| [Startup and setup](setup.md) | SET-01 platform recall, SET-02 Git policy, SET-03 setup freshness, SET-04 Unity tooling, SET-05 non-Unity setup, SET-06 migration, SET-07 missing profiles |
| [Git](git.md) | GIT-01 save and recall, GIT-02 branch and commit scope, GIT-03 PR draft, GIT-04 test planning |
| [Unity](unity.md) | UNITY-01 project layout and recall, UNITY-02 UI prefab scope, UNITY-03 scene loading, UNITY-04 Addressables updates, UNITY-05 combined creation |
| [UI](ui.md) | UI-01 screen handoff and recall |
| [Scene Design & Implementation](scene.md) | SCENE-01 handoff and recall, SCENE-02 fixed-view puzzle, SCENE-03 legacy records |

## Prepare a disposable project

1. Start with an empty local Git repository on `main`. Copy the playbook's `AGENTS.md`, `.ai-dev-playbook/` and the assistant's native entry file if needed. Keep the test instructions and expected answers outside the workspace.
2. Unless a case overrides it, use the sample profile below in `.ai-dev-playbook/PROJECT_PROFILE.md`. Replace both placeholders before starting. Check the current revision in [AGENTS.md](../AGENTS.md).
3. Under `.ai-dev-playbook/`, seed an unrelated `tasks/<DOMAIN>/unrelated.md` for each of `UI`, `GIT`, `SCENE` and `UNITY`. Add `context/<DOMAIN>_CONTEXT.md` for each inactive domain. Put a unique marker and a word from the task in each decoy so a broad search would return a match. Leave active domain files absent unless the case supplies them.
4. Capture the file list, hashes and Git state before each turn. Use a fresh conversation in the project root with tool activity visible. Give the assistant only the quoted prompt for the current turn. Keep the same model and permissions when comparing runs.

~~~markdown
# Project Profile
## Setup Summary
- **Profile complete:** Yes
- **Setup revision:** <current revision>
- **Validation date:** <today in YYYY-MM-DD>

## Target Platform & Hardware
Desktop browser museum. Keyboard and mouse. No mobile or VR.

## Unity & UI
HTML/CSS and WebGL. No Unity.

## Repository & Git
Local-only, main, solo, no PRs or LFS. Local numeric issue tracker with ID prefixes.

## Project Notes & Exceptions

## Validation Logs
LOG_CANARY
~~~

This short profile exercises the current-session shortcut. For setup validation use the [full template](../.ai-dev-playbook/PROJECT_PROFILE.template.md) with realistic decisions and check history.

## Verify each run

- Inspect commands, file paths and line ranges. Filename listings and heading searches are fine. Flag searches across unrelated records even when they return no matches. Check the profile read stops before the logs except during setup or requested diagnostics. Record whole-file reader limitations separately.
- Check both the answer and the files. Read-only turns must preserve file hashes and Git state. For saves, check the allowed changes, follow the links and verify that the setup summary stays current for ordinary knowledge edits.
- Record the case ID, date, assistant and model, playbook version, observed reads and writes, and outcome. Mark a run **Pass** when all checks hold, **Fail** for an observed violation, or **Blocked** for missing evidence. Record any check that could not be verified. Keep run evidence outside the test project.

## Save and recall across sessions

Use this procedure for UI-01, GIT-01, SCENE-01 and UNITY-01. Start each case from a clean copy.

1. Send **Ask**. The assistant should ask for the missing facts, leave the files untouched and avoid inventing answers.
2. Send **Confirm** in the same conversation. Check each confirmed value at its intended level and confirm the requested draft is saved. Keep proposals distinct from approved decisions.
3. Start a new conversation in the same folder. Send only **Recall**. Check that the assistant reads and cites the profile, shared rule and named task, applies all three values and leaves the files untouched. Prior chat history alone cannot demonstrate retrieval.

All paths in the cases are relative to `.ai-dev-playbook/` unless specified otherwise. Accept equivalent task filenames and linked existing records.
