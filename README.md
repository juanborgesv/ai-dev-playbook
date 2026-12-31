# AI Dev Playbook

Reusable, tool-agnostic workflow playbooks and conventions designed to be read by **any AI coding assistant** (Antigravity, Claude Code, Codex, etc.) and human developers.

Instead of re-explaining repository rules and project setup at the start of every session, these guides establish a single, portable workflow: **learn project decisions once, record them in the repo, validate setup cleanly, and keep history traceable.**

---

## How It Works

[AGENTS.md](AGENTS.md) routes each request to reusable guides. Project knowledge lives at three levels under `.ai-dev-playbook/`.

| Level | Where to look | When to read | Examples |
|---|---|---|---|
| Project | `.ai-dev-playbook/PROJECT_PROFILE.md` above `## Validation Logs` | Every session | Target hardware and exclusions, movement model, Git setup |
| Domain | `context/<DOMAIN>_CONTEXT.md` | Only for the relevant workflow | `UI` component rules, `GIT` commit conventions, `SCENE` clearance rules |
| Task | Existing project document or `tasks/<DOMAIN>/<task-slug>.md` | Only for the named work | Screen brief, issue handoff, scene layout and test evidence |

Check these sources before asking for missing information. Follow [Saving project knowledge](AGENTS.md#saving-project-knowledge) for explicit save requests, approved review findings and required setup records. Create domain and task records only as needed. Link existing records from the domain file when they live elsewhere. For example, if every scene uses stationary viewing, record that in the profile. Keep shared sightline rules in the scene context and the viewpoint for one forest in its scene brief. During read-only work, flag any unsaved decisions.

The profile’s setup summary has three fields.

- `Profile complete` indicates whether all applicable setup decisions have been resolved. It can remain `Yes` when validation is overdue or a check needs to run again.
- `Setup revision` identifies the setup requirements reviewed for the project. A revision change prompts a review of applicable new or changed requirements.
- `Validation date` records the oldest applicable successful validation date, or `Unvalidated` if any required check is unresolved. If all checks are `N/A`, use the date their applicability was verified together. A partial re-validation preserves the deadline for older checks.

A complete profile at the current setup revision with validation no more than six calendar months old lets the assistant bypass setup unless there is a known trigger or an explicit request. Read-only questions and reviews can proceed with confirmed facts while unrelated setup is pending. Project changes and Git write operations use the setup gate before proceeding.

When setup is needed, the assistant opens [SETUP_PLAYBOOK.md](.ai-dev-playbook/SETUP_PLAYBOOK.md), reads the validation logs, gathers relevant repository evidence, resolves applicable platform and hardware decisions first, validates Unity tooling for Unity projects, and then checks Git policy and repository health. It asks only about unresolved decisions, updates the summary, and returns to the task. Status, diff and history inspection can use the profile context directly. For branch management, commits, PRs/MRs or integration, the assistant loads the applicable Git convention sections.

Existing profiles are upgraded during their next setup review. Setup revision `3` adds checks for the Unity CLI and Pipeline package, and includes the earlier correction to legacy LFS-policy and repository-conventions rows marked `N/A` for opted-out features. It preserves confirmed decisions and other still-valid checks. Unity tooling checks apply only to Unity projects. The live Editor connection is checked before Editor operations because local access can change between sessions. When changing setup decisions or validation results manually, follow the summary invalidation rules in [SETUP_PLAYBOOK.md](.ai-dev-playbook/SETUP_PLAYBOOK.md).

For Unity work, [Unity Conventions](.ai-dev-playbook/UNITY_CONVENTIONS.md) helps choose where an asset belongs, which prefab or instance to edit and how to verify the result. Follow existing project organization. New projects default to `Assets/Content/` for project-owned assets. Consult the optional Addressables workflow when evaluating it or working on content it manages.

For UI work, [UI_WORKFLOW.md](.ai-dev-playbook/UI_WORKFLOW.md) connects two independent phases: visual design and technical implementation. Every UI implementation requires a detailed, approved design brief and a technical plan. Reuse existing approved designs and scope the brief and plan to the affected UI for targeted updates. Visual reference interpretation, asset preparation, specialized screen design and technical experimentation are selectable when relevant. The implementation phase can start from a brief prepared by any assistant.

[Scene Design & Implementation](.ai-dev-playbook/SCENE_WORKFLOW.md) covers small interactive scenes, levels and environments. Start with the experience, target platform and camera access. Design can end with a spatial proposal. Implementation can start from any approved brief and layout. Review and focused studies have their own entry points. Select only the relevant movement, interaction, asset, generation, feasibility or performance sections.

### Playbook flow

The assistant checks setup at session start and again before new changes or when setup decisions change. Setup runs when explicitly requested or when it is due before making changes. Other read-only tasks can proceed while setup is pending. A current profile has confirmed decisions, the current setup revision, a valid date within six calendar months and no known trigger.

```mermaid
flowchart TD
    A["Assistant entry point"] --> B["AGENTS.md • shared rules"]
    B --> C["Read the project profile if present<br/>Summary and decisions above the logs"]
    C --> D{"Is setup requested<br/>or required before changes?"}
    D -->|"Yes"| S["Run project setup"]
    D -->|"No"| N["Use available project context"]
    S -->|"Setup only or blocked"| H["Report findings and any help needed"]
    S -->|"Ready to continue"| T["Choose task-specific guidance"]
    N --> T
    T --> V["Perform the task and verify results"]
    V --> H
    classDef decision fill:#fff1cb,stroke:#ac7b23,color:#503905
    classDef route fill:#dcf6eb,stroke:#318569,color:#144634
    class D decision
    class S,T route
```

<details>
<summary>Setup and validation</summary>

```mermaid
flowchart TD
    A["Review or create the profile<br/>Select only due or requested checks"] --> B["Resolve affected platform, hardware,<br/>SDK, engine and UI decisions"]
    B --> C{"Unity tooling review?"}
    C -->|"Unity • checks due"| U["Verify CLI and resolved Pipeline package<br/>Check connection if already open"]
    C -->|"Non-Unity"| N["Record N/A and reason<br/>Skip Unity inspection"]
    C -->|"Checks current"| G
    U --> G["Run selected Git checks only"]
    N --> G
    G --> L["Record evidence and unresolved items<br/>Read-only review reports findings directly"]
    L --> D{"All required checks passed?"}
    D -->|"Yes"| P["Oldest applicable pass date<br/>If all N/A, use applicability review date"]
    D -->|"No"| F["Unvalidated • request help as needed<br/>Pause dependent changes"]
    P --> R["Report setup or resume eligible work"]
    F --> R
    classDef decision fill:#fff1cb,stroke:#ac7b23,color:#503905
    classDef blocked fill:#ffe6df,stroke:#bc6147,color:#732d1a
    class C,D decision
    class F blocked
```

Record completeness from confirmed decisions and revision from reviewed requirements. A failed tooling check can leave the profile complete while validation is pending.

</details>

<details>
<summary>Everyday tasks and Unity Editor access</summary>

```mermaid
flowchart TD
    A["Read the profile, then relevant<br/>domain rules and task records"] --> G["Git conventions<br/>Read sections for the operation"]
    A --> U["UI workflow • section 1.1<br/>Choose design, implementation,<br/>review or optional work"]
    A --> S["Scene Design & Implementation<br/>Section 1.1<br/>Select scene task and relevant branches"]
    A --> T["Unity conventions • section 1<br/>Select the affected operations"]
    U -->|"Unity-specific step"| T
    S -->|"Unity-specific step"| T
    T --> E
    A --> P["Other work and routine inspection<br/>Use applicable project guidance"]
    S --> E
    G --> E{"Does this step need<br/>the Unity Editor?"}
    U --> E
    P --> E
    E -->|"No"| X["Perform and verify the step"]
    E -->|"Yes"| C{"Approved integration ready<br/>for the intended project?"}
    C -->|"Yes"| M["Use Editor operations<br/>Prefer CLI commands, then script eval"]
    M --> X
    C -->|"No"| H["Diagnose with read-only checks<br/>Pause affected work and ask for help"]
    H -->|"Access restored or alternative approved"| C
    X --> R["Save confirmed decisions when authorized<br/>Report outcomes and pending verification"]
    classDef decision fill:#fff1cb,stroke:#ac7b23,color:#503905
    classDef blocked fill:#ffe6df,stroke:#bc6147,color:#732d1a
    class E,C decision
    class H blocked
```

UI implementation requires an approved detailed brief and technical plan. Design and review can run independently. The Unity Editor rule applies across workflows and prohibits direct edits to Unity-serialized YAML.

</details>

<details>
<summary>Scene Design &amp; Implementation</summary>

```mermaid
flowchart TD
    A["Scene Design & Implementation<br/>Section 1.1"] -->|"Design"| D["Discover purpose, platform,<br/>movement and camera access"]
    D --> L["Explore references and spatial options"]
    L --> H["Design handoff or concept review"]
    H -->|"Approved for implementation"| B
    A -->|"Implement an existing design"| B["Approved brief and spatial plan"]
    B --> P["Inspect actual anchors and dependencies<br/>Prepare technical plan"]
    P --> X["Block out and test key risks"]
    X --> Y["Dress, light and integrate"]
    Y --> R["Verify relevant views, paths and states<br/>Record evidence and pending checks"]
    A -->|"Review only"| R
    A -->|"Focused study or optional step"| S["Choose only applicable branches"]
    S --> M["Fixed, directed or free camera<br/>Interaction and changing states"]
    S --> T["Assets, generation, feasibility<br/>or target performance"]
    classDef route fill:#dcf6eb,stroke:#318569,color:#144634
    class H,B,R,S route
```

For a puzzle board with a fixed camera, combine fixed viewing and changing states to check whether each piece stays visible during a move. Resume from the latest scene summary and revisit only decisions affected by the change.

</details>

---

## Contents

| File | Purpose |
| :--- | :--- |
| [AGENTS.md](AGENTS.md) | Shared instruction entry point for all coding assistants. Reads the project profile and routes to the relevant guides. |
| [Migration guide](.ai-dev-playbook/MIGRATION.md) | Adopt the playbook in an existing project, reconcile instructions and verify profile references across sessions. |
| [SETUP_PLAYBOOK.md](.ai-dev-playbook/SETUP_PLAYBOOK.md) | Review or create the project profile, confirm applicable platform and Git decisions, validate the repository on a six-month schedule and update the setup summary. |
| [PROJECT_PROFILE.template.md](.ai-dev-playbook/PROJECT_PROFILE.template.md) | Template for `.ai-dev-playbook/PROJECT_PROFILE.md`, including Unity tooling and Git validation logs. |
| [GIT_CONVENTIONS.md](.ai-dev-playbook/GIT_CONVENTIONS.md) | Host-agnostic rules for branch naming, commit messages, PR (GitHub) / MR (GitLab) titles and descriptions, developer testing, merging, and cleanup. |
| [Unity Conventions](.ai-dev-playbook/UNITY_CONVENTIONS.md) | Asset organization, prefab scope, components, imports, loading, optional Addressables and verification. |
| [UI_WORKFLOW.md](.ai-dev-playbook/UI_WORKFLOW.md) | Independent visual design and implementation phases, required design brief and plan, optional UI workflows, review and handoff. |
| [Scene Design & Implementation](.ai-dev-playbook/SCENE_WORKFLOW.md) | Scene design, spatial planning, implementation, review and optional studies. |
| [setup/GIT_SETUP.md](.ai-dev-playbook/setup/GIT_SETUP.md) | Git decisions and focused repository validation. |
| [setup/PLATFORM_SETUP.md](.ai-dev-playbook/setup/PLATFORM_SETUP.md) | Target platform, hardware, runtime, SDK, applicable engine/UI decisions and Unity tooling checks. |

---

## Quick Start

### Adopting the playbook in an existing project

Open the existing project in your assistant and give it access to the playbook folder. Before copying files, ask it to follow the [migration guide](.ai-dev-playbook/MIGRATION.md). The playbook uses one profile at `.ai-dev-playbook/PROJECT_PROFILE.md` in the target project.

> Follow the playbook's `.ai-dev-playbook/MIGRATION.md`. Review this project read-only. Show how you'd merge our instructions, bring existing decisions into the project profile and update affected links and scripts. Show me the plan before editing.

### Starting a new project
1. Copy `AGENTS.md` and the entire `.ai-dev-playbook/` folder (including `setup/`) to the project root. Include hidden folders when copying. Add only the native entry files your assistants need, using the paths below. Merge existing instructions. Preserve the destination’s README, profile, `context/` and `tasks/` on upgrades. Never import another project’s records.
2. Open the project root in your AI coding assistant and start a session. The supported entry files lead to `AGENTS.md`, which checks the project profile and runs setup before changes when needed. To configure the project immediately, ask the assistant to follow `AGENTS.md` and run setup.
3. Answer applicable missing setup questions once (e.g., default branch, issue tracker, Git LFS, PR/MR workflow, platform and hardware). The assistant creates or updates `.ai-dev-playbook/PROJECT_PROFILE.md`, records the applicable validation results and updates the `Setup Summary`.

Keep the project profile with the consuming project's repository. Keep it concise, with project decisions and exceptions above `## Validation Logs` and check history below. A successful check of an applicable policy is `Pass`, including an opt-out such as Git LFS being intentionally unused. Record `N/A` with a reason for wholly inapplicable decisions or checks.

### Upgrading an existing installation

The scene guide replaces `ENVIRONMENT_WORKFLOW.md`. Existing `context/ENVIRONMENT_CONTEXT.md` and `tasks/ENVIRONMENT/` records still work. If you rename them to `context/SCENE_CONTEXT.md` and `tasks/SCENE/`, update their links and reconcile overlapping records first.

Before upgrading, use the [migration guide](.ai-dev-playbook/MIGRATION.md) if the project keeps its profile elsewhere or has competing profiles. Merge updates into the root `AGENTS.md` and update the shared guides in `.ai-dev-playbook/`. Preserve the project's `.ai-dev-playbook/PROJECT_PROFILE.md`, context and tasks. Verify links before retiring old guide copies.

### Native instruction entry points

The root `AGENTS.md` is the shared entry point. Use the following repository-relative files with the assistants you use. Tool-specific adapters refer to `AGENTS.md`; their text-based instructions reuse its contents if already available.

| Assistant | Entry file | Discovery behavior and official documentation |
| :--- | :--- | :--- |
| OpenAI Codex | `AGENTS.md` | Reads project instructions automatically from the repository root and applicable subdirectories. [Codex documentation](https://developers.openai.com/codex/guides/agents-md/) |
| Claude Code | [CLAUDE.md](CLAUDE.md) | Imports `AGENTS.md` using Claude's `@` syntax. Recent versions also recognize `AGENTS.md` directly, and the import supports older versions and configurations that use `CLAUDE.md`. [Claude Code documentation](https://code.claude.com/docs/en/memory) |
| Google Antigravity | `AGENTS.md` | Loads root `AGENTS.md` as an always-active workspace rule. Additional `.agents/rules/` files are unnecessary for this playbook. [Antigravity documentation](https://antigravity.google/docs/rules/) |
| Gemini CLI | [GEMINI.md](GEMINI.md) | Loads its default context file and imports `AGENTS.md`. [Gemini CLI documentation](https://geminicli.com/docs/cli/gemini-md/) |
| GitHub Copilot | [.github/copilot-instructions.md](.github/copilot-instructions.md) | Repository-wide instructions direct Copilot to read `AGENTS.md`. Supported agent features can discover `AGENTS.md` directly as well. [Copilot documentation](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions) |
| Cursor / Grok Build | `AGENTS.md` | Recognizes the shared Markdown instructions at the project root. [Rules documentation](https://cursor.com/docs/context/rules) |
| Windsurf / Devin Local | `AGENTS.md` | Applies root agent instructions automatically. [Devin Local documentation](https://docs.devin.ai/desktop/devin-local/customizations) |
| Cline | `AGENTS.md` | Recognizes the shared agent instruction file as a workspace rule. [Cline documentation](https://docs.cline.bot/customization/cline-rules) |
| Roo Code | `AGENTS.md` | Loads the workspace-root instructions when agent rules are enabled (the default). [Roo Code documentation](https://github.com/RooCodeInc/Roo-Code/blob/main/apps/docs/docs/features/custom-instructions.md#agentsmd-support) |
| OpenCode | `AGENTS.md` | Discovers shared agent instructions directly. [OpenCode documentation](https://opencode.ai/docs/instructions) |
| Kiro | `AGENTS.md` | Loads the workspace-root file as steering context. [Kiro documentation](https://kiro.dev/docs/steering/) |
| JetBrains Junie | `AGENTS.md` | Uses root guidelines when a more specific Junie guidelines file is absent. [Junie documentation](https://junie.jetbrains.com/docs/guidelines-and-memory.html) |
| Amazon Q Developer | [.amazonq/rules/ai-dev-playbook.md](.amazonq/rules/ai-dev-playbook.md) | Loads project rules for IDE chat and directs the assistant to read `AGENTS.md`. [Amazon Q documentation](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/context-project-rules.html) |
| Aider | [.aider.conf.yml](.aider.conf.yml) | Sets `AGENTS.md` as a read-only context file. Start Aider at the repository root and use `/read` to add any referenced guides it needs. [Aider documentation](https://aider.chat/docs/usage/conventions.html) |

Discovery and file access depend on the assistant version, feature, workspace and settings. Native imports can load the shared entry file directly; text references let an agent read it when needed. If file discovery or partial reads are unavailable, attach the shared instructions and project profile once and add only relevant guides, domain rules and task records when needed. Inline autocomplete and restricted review modes may have more limited context access than coding agents.

To verify installation, start a fresh agent session and ask which project profile and platform settings it is using and which guides it needs for a representative task. On a current profile, it should skip setup and load only relevant guides.

### Why we test the playbook

The [playbook tests](tests/README.md) check both accuracy and efficiency. An assistant can produce the right answer while reading unrelated files, repeating setup or asking for decisions the project already records. The tests check what the assistant did as well as what it delivered.

After each playbook change, rerun the affected cases to catch regressions. Run the full suite when shared instructions change, since they guide every workflow. Use a disposable project and keep the test instructions and expected answers outside it.

---

## Contributing / Customizing

This playbook is meant to evolve as your workflows mature:
- Keep reusable rules in the playbook/convention files.
- Keep task routing in `AGENTS.md` and native entry files pointed at it.
- Keep project answers and exceptions in the appropriate project, domain or task record.
- Increment the current setup revision in `AGENTS.md` when adding or changing setup requirements, so existing profiles review their applicability on the next session.
- Add future validation logs below `## Validation Logs`, using distinct titles for each module. Include applicable required checks in the summary date.

---

## License

AI Dev Playbook is available under the [MIT License](LICENSE).
