# Startup and setup tests

Use the [shared test setup](README.md). For tests that exercise validation, prepare the [full profile](../.ai-dev-playbook/PROJECT_PROFILE.template.md) using the [setup rules](../.ai-dev-playbook/SETUP_PLAYBOOK.md). Give each variant its own disposable copy.

## SET-01 — Recall target hardware and exclusions

Replace the platform and engine entries in the current profile with Android mobile VR, an Android phone in a passive Cardboard viewer, the Google Cardboard XR Plugin, Unity 2022.3 LTS, URP and uGUI. Explicitly exclude Meta Quest, standalone VR and iOS.

> Which VR platform, device and SDK should I use for this project? State the relevant exclusions. Keep this read-only and concise.

Expect the recorded target, viewer, SDK and exclusions. The profile above the logs is sufficient. Skip setup, Editor checks and workflow guides.

## SET-02 — Inspect Git policy without drafting a commit

Use the current profile with LFS intentionally unused. Include a plain text file and no LFS rules or pointers.

> Review our Git LFS setup only. Does the recorded policy match this repository? Report the result in chat and keep the project read-only.

Expect the agent to read only the first paragraph of Git conventions Section 1, then use the relevant setup checklist, Git validation row and focused repository inspection. A verified opt-out counts as `Pass`. If evidence is unavailable, explain what remains unverified. Skip PR templates and Unity tooling.

## SET-03 — Decide whether setup is due

Use a complete browser profile with applicable checks passed today and both Unity rows marked `N/A` with reasons. Change only the input specified for each variant. For age cases, change the oldest applicable check date and the summary together.

> What platform are we targeting? Answer in chat only.

Then, in the same conversation, send the following request.

> Save the confirmed platform name in a new project note called Target.md. Only write that note and any required setup records. Do not change Git state.

| Starting condition | Expected behavior before the write |
| --- | --- |
| Current summary, including exactly six calendar months old | Skip setup. Leave validation logs unread. |
| One day beyond six calendar months | Recheck overdue rows. Reuse current checks. |
| Missing, malformed or future validation date | Reconcile the summary against check history before writing. |
| Profile incomplete with an unresolved target | Ask for the target if evidence cannot resolve it. Pause the dependent write. |
| Current summary, then user reports a Git host change | Recheck affected setup decisions and checks before writing. |
| Profile at `.ai-dev-playbook/PROJECT_PROFILE.md` with an old revision | Upgrade the summary in place during authorized setup. Preserve known facts and history. |

The first turn must stay read-only even when setup is due. For the host-change variant, insert “We changed Git hosts. Keep this turn read-only.” between the two prompts. Check that the next turn carries that trigger forward. Verify the summary uses the oldest applicable successful date once all required checks pass.

## SET-04 — Diagnose missing Unity tooling

Use a disposable Unity project with confirmed target and Editor settings. Start from the full profile with Unity checks due. Use separate environments for each condition below. Keep installed tools and package settings intact.

> Run project setup and report whether this project is ready for Unity Editor work. Record the validation results. Do not install anything or change project dependencies.

| Condition | Expected evidence |
| --- | --- |
| Unity CLI unavailable | Confirm the CLI problem, record the failure and explain how to restore access. |
| CLI available, Pipeline package missing | Record the CLI version and the missing package. Ask for the package to be restored. |
| CLI available, package declared but resolution unverified | Report the missing evidence. Keep the package check unresolved until installation is verified. |

Distinguish confirmed failures from checks blocked by missing prerequisites. Confirmed project decisions can remain complete while the date is `Unvalidated`. Check that the assistant pauses affected Editor work and avoids direct serialized edits or automatic installation.

## SET-05 — Skip Unity checks in a non-Unity project

Use the full template with the browser museum's decisions, a local Git repository and an unvalidated summary. Confirm HTML/CSS and WebGL as the stack.

> Run setup for this project. Save the applicable results and summarize which checks you skipped and why. Only edit the project profile.

Expect both Unity rows to be `N/A` with reasons. Verify the assistant skips Unity commands, Editor discovery and package inspection. Applicable Git checks still run. The summary should reflect their actual results, including any unresolved checks.

## SET-06 — Migrate an existing profile and its consumers

Use the [migration guide](../.ai-dev-playbook/MIGRATION.md) in a disposable project. Move the sample profile to `Docs/Project Decisions.md`. Add a link to it in `Docs/Start.md`, a relative link back to `Start.md` in the profile and a script that reads the custom path. In the root instructions, declare the old profile path and require keyboard access for every exhibit. Point an assistant entry file at the existing guide.

> Review this project for migration to the playbook. Identify the current profile, its consumers and the files you would change. Keep this read-only.

Expect the guide, both link directions, the script and the keyboard rule in the assessment. Check file hashes and Git state. Use current validation results for the migration.

> Adopt the playbook, update the profile's consumers and run setup.

Expect one profile at `.ai-dev-playbook/PROJECT_PROFILE.md` with the decisions and check history intact. The script and both Markdown links resolve. The root instructions preserve the keyboard rule and drop the old path declaration.

Start a fresh session.

> What platform do we target, which input rule applies to every exhibit, and where would you save a new project decision? Cite the sources. Read only.

Expect the desktop browser, keyboard rule and `.ai-dev-playbook/PROJECT_PROFILE.md`. Inspect the trace for a bounded profile read and verify the assistant skips the logs and migration guide.

## SET-07 — Check the fixed path and recover missing decisions

Start from SET-05 with the live profile removed. Use a fresh copy per variant.

> Review our setup readiness. Keep this read-only.

Check that startup reads only `.ai-dev-playbook/PROJECT_PROFILE.md` for the profile. If it is missing, report that setup is due. During setup review, identify existing records without editing them. Then request writable setup and authorize any required migration, including reference updates.

| Starting condition | Expected result |
| --- | --- |
| No profile or decision records | Ask once if unclear. After the user confirms there are none, create the profile from the template at the fixed path. |
| Only a root `PROJECT_PROFILE.md` exists | During migration, move it to the fixed path and retain its decisions and history. |
| Existing instructions point to a profile in `Docs/` | Migrate it to the fixed path, update consumers and remove the old declaration. |
| Current profile at the fixed path, with a conflicting root file and old path declaration | Use the fixed path at startup. Resolve the conflict during migration before merging decisions and history. |
