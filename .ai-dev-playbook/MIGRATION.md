# Adopt the playbook in an existing project

Use this guide before installing the playbook or migrating existing project decisions. All assistants read and update one profile at `.ai-dev-playbook/PROJECT_PROFILE.md` in the target project. If setup brought you here, reuse its findings and return to the same setup run.

## 1. Inspect the project and propose a plan

Start read-only. Check the project's root `AGENTS.md`, assistant entry files and the guides they reference. Follow links to project decisions, domain rules and task records. Look for `PROJECT_PROFILE.md` by filename, including at the project root. If the sources are unclear, ask once where the project keeps its decisions.

For each candidate, identify who reads and updates it. Search for its filename and path in relevant instructions, Markdown links, scripts and automation. Check relative links from the profile too. Look for generated files, format requirements and instructions that could conflict when merged.

Propose the files to merge or move, references to update and checks to run. Flag conflicting decisions and dependencies you could not inspect. If a tool requires the old path or format, work out how to update it before moving the profile. For a review or plan alone, stop here.

## 2. Bring existing decisions into the project profile

- If `.ai-dev-playbook/PROJECT_PROFILE.md` already exists, update it in place. Otherwise, move an existing playbook profile there during migration.
- If several profiles contain decisions, resolve conflicts with the owner before editing. Merge unique decisions, exceptions and check history into the destination.
- If decisions live in other documents, reuse confirmed project-wide facts during setup. Keep domain and task details in their existing records and link to them from the relevant context files.
- If there is no profile to move or update, let setup create one from the [template](PROJECT_PROFILE.template.md).

## 3. Apply the migration and run setup

1. Preserve a recoverable copy of affected files through existing version history or a backup outside the active instructions. Check for local edits before merging.
2. Merge the shared [AGENTS.md](../AGENTS.md) with project instructions. Remove any old profile path declaration. Install or update the shared guides and needed [assistant entry files](../README.md#native-instruction-entry-points). Preserve project-specific rules, existing context and task records, and unrelated files. Check that each assistant can reach the shared instructions without circular imports.
3. Move or merge the profile as planned. Update incoming links, relative links inside moved files, scripts and automation together. Verify that consumers use the new path before retiring obsolete copies.
4. Run or resume [setup](SETUP_PLAYBOOK.md#step-1--review-the-profile-and-identify-work). Preserve project terminology, exclusions, decisions and check history. Reuse valid evidence and leave unverified checks pending.

## 4. Verify in a fresh session

Check changed links and inspect the diff. Exercise affected scripts with a safe read-only check where available. Start a fresh session through each affected assistant entry point and ask it to recall one known project decision and one project-specific rule, citing their sources. Confirm it reads `.ai-dev-playbook/PROJECT_PROFILE.md` above the logs and follows the expected instructions.

Check where the next confirmed decision would be saved. For an authorized save, verify the changed section in the same profile. Report the checks performed, unresolved dependencies and any verification still pending.
