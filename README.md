# AI Dev Playbook

Keep project decisions in your repository so you can pick up work in a new conversation, even when you switch AI coding assistants.

[Quick Start](#quick-start) · [Project knowledge](#project-knowledge) · [Setup and validation](#project-setup-and-validation) · [Workflows](#available-workflows) · [FAQ](#faq)

## What is AI Dev Playbook?

Which devices are you targeting? How does your team review code? What did you decide about the scene you worked on last week?

AI Dev Playbook is a collection of Markdown instructions, templates and guides that help your assistant find those answers in your project. You can use it with or without Unity and choose the workflows that fit your team.

## How It Works

[AGENTS.md](AGENTS.md) is the starting point. It tells the assistant how to find your project profile, a file that records project-wide decisions and setup status.

1. **Check the project.** At the start of a session, the assistant checks whether setup is due by reading the profile. If the profile is missing, setup is due.
2. **Find the relevant context.** It looks for shared rules and previous decisions about the work you requested. If there’s no record of the task, it treats it as new.
3. **Do the work.** It follows the relevant guides, checks the result and reports any outstanding work.
4. **Confirm completion.** You decide whether the task is complete. You can then request a conversation review and choose which findings to save as knowledge.

## Quick Start

Choose the instructions for [a new project](#starting-a-new-project), [an existing project](#adopting-the-playbook-in-an-existing-project) or [an upgrade](#upgrading-an-existing-installation).

### Starting a new project

1. Copy [AGENTS.md](AGENTS.md) and the entire [.ai-dev-playbook/](.ai-dev-playbook/) folder into your project root. Include hidden folders and the `setup/` subfolder.
2. Add any [entry files your assistant needs](#native-instruction-entry-points). If a file already exists, merge the instructions so you preserve your project’s rules.
3. Open the project root in your assistant and start a new conversation. Ask it to run setup.

> Follow AGENTS.md and run setup for this project. Use the information already in the repository and ask me about any decisions you still need.

The assistant creates `.ai-dev-playbook/PROJECT_PROFILE.md`, records your answers and reports any checks it couldn’t complete. You can also defer setup until your first request that changes project files or Git state.

### Adopting the playbook in an existing project

1. Open **your existing project** in your assistant and give it access to a separate copy of this playbook.
2. Before copying files, point the assistant to the [migration guide](.ai-dev-playbook/MIGRATION.md) in the playbook folder. Start with a read-only review.

   > Follow the playbook’s `.ai-dev-playbook/MIGRATION.md`. Review my project without editing it. Show me how you’d preserve our instructions, bring existing decisions into the project profile and update affected links and scripts.

3. Review the plan. Resolve conflicting decisions and check how tools that rely on the old profile path will find the new one. When you’re ready, ask the assistant to apply the plan.

   > Apply the migration plan and run setup. Preserve confirmed decisions and validation history. Show me the diff and any checks that are still pending.

4. [Verify the installation](#verifying-your-installation) in a fresh conversation. The project should now have one profile at `.ai-dev-playbook/PROJECT_PROFILE.md`.

### Upgrading an existing installation

1. Check for local edits and keep a recoverable copy. If you have multiple profiles or keep yours at a different path from `.ai-dev-playbook/PROJECT_PROFILE.md`, follow the [migration guide](.ai-dev-playbook/MIGRATION.md) first.
2. Merge changes to `AGENTS.md` and the assistant entry files. Update the shared guides and templates in `.ai-dev-playbook/`. Preserve your project’s README, profile, context and task records.
3. Ask the assistant to check the upgrade.

> Review the updated setup requirements, run any checks that are due and verify the links to our project records. Report what changed and what still needs attention.

The scene guide replaces `ENVIRONMENT_WORKFLOW.md`. If you use `context/ENVIRONMENT_CONTEXT.md` or `tasks/ENVIRONMENT/`, you can keep those records. If you rename them to `context/SCENE_CONTEXT.md` and `tasks/SCENE/`, reconcile overlapping records and update the links before retiring the old copies.

### Supported AI assistants

All assistants use the same root `AGENTS.md`. Some read it directly. Others use an additional file that points them to it. Copy only the files for the assistants you use, keeping their paths relative to your project root.

#### Native instruction entry points

<details>
<summary>Find your assistant’s entry file and documentation</summary>

| Assistant | Entry file | Documentation |
|---|---|---|
| OpenAI Codex | `AGENTS.md` | [Codex documentation](https://developers.openai.com/codex/guides/agents-md/) |
| Claude Code | [CLAUDE.md](CLAUDE.md) | [Claude Code documentation](https://code.claude.com/docs/en/memory) |
| Google Antigravity | `AGENTS.md` | [Antigravity documentation](https://antigravity.google/docs/rules/) |
| Gemini CLI | [GEMINI.md](GEMINI.md) | [Gemini CLI documentation](https://geminicli.com/docs/cli/gemini-md/) |
| GitHub Copilot | [.github/copilot-instructions.md](.github/copilot-instructions.md) | [Copilot documentation](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions) |
| Cursor / Grok Build | `AGENTS.md` | [Rules documentation](https://cursor.com/docs/context/rules) |
| Windsurf / Devin Local | `AGENTS.md` | [Devin Local documentation](https://docs.devin.ai/desktop/devin-local/customizations) |
| Cline | `AGENTS.md` | [Cline documentation](https://docs.cline.bot/customization/cline-rules) |
| Roo Code | `AGENTS.md` | [Roo Code documentation](https://github.com/RooCodeInc/Roo-Code/blob/main/apps/docs/docs/features/custom-instructions.md#agentsmd-support) |
| OpenCode | `AGENTS.md` | [OpenCode documentation](https://opencode.ai/docs/instructions) |
| Kiro | `AGENTS.md` | [Kiro documentation](https://kiro.dev/docs/steering/) |
| JetBrains Junie | `AGENTS.md` | [Junie documentation](https://junie.jetbrains.com/docs/guidelines-and-memory.html) |
| Amazon Q Developer | [.amazonq/rules/ai-dev-playbook.md](.amazonq/rules/ai-dev-playbook.md) | [Amazon Q documentation](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/context-project-rules.html) |
| Aider | [.aider.conf.yml](.aider.conf.yml) | [Aider documentation](https://aider.chat/docs/usage/conventions.html) |

For Aider, the configuration loads `AGENTS.md` as read-only context. Use `/read` to add any guides it needs. For GitHub Copilot, support for additional `AGENTS.md` files depends on the feature.

</details>

Instruction discovery depends on your assistant’s version, settings and access to the workspace. If it can’t discover files, provide `AGENTS.md` and the profile directly, then add the relevant guides and records as needed.

### Verifying your installation

Start a fresh conversation in the project root with each assistant you use. Ask a question whose answer you already know.

> Which platforms are we targeting? Name one project-specific rule and explain when it applies. Cite the files you used and tell me where you’d save a new project-wide decision. Keep this read-only.

Check that the answer matches your project and cites `.ai-dev-playbook/PROJECT_PROFILE.md`. If setup is current, the assistant should be able to answer from the relevant records without repeating setup.

## Project Knowledge

### Project, domain and task

A **domain** is an area of work such as UI, Git, scenes or Unity. A **task** is a specific piece of work within that area. The paths in this example are relative to `.ai-dev-playbook/`.

| Level | What belongs here | Example | Where to look |
|---|---|---|---|
| Project | Decisions that apply across the project | The application targets mobile VR. | `PROJECT_PROFILE.md` |
| Domain | Rules shared by tasks in one area | Every environment must accommodate seated users. | `context/SCENE_CONTEXT.md` |
| Task | Decisions about one piece of work | The sunset should be visible from the beach’s starting point. | An existing scene brief or `tasks/SCENE/beach.md` |

### Finding existing knowledge

Suppose you ask your assistant to create a beach environment. It checks the target hardware in the profile, looks for shared scene rules and follows any link to a beach brief. If the scene context file is missing, it still checks for a record of the beach by name.

If the beach is new, the assistant can start with the project and scene rules it found. Once it has enough information, it stops searching. If two relevant records disagree, it resolves the conflict with you before proceeding with the affected work.

### Saving project knowledge

The assistant saves knowledge when you explicitly ask, when you approve a finding from a [conversation review](#task-completion-and-review), or when setup requires a record. You can ask it to save a decision while work is still in progress.

> Save the seated-viewing rule for all scenes and keep the sunset requirement in the beach brief.

The assistant saves each decision at the most specific level that applies. It reuses existing records and links to them from the domain file if they live elsewhere. During a read-only request, it can flag decisions worth saving in chat. [Knowledge rules](AGENTS.md#use-and-maintain-project-knowledge)

## Project Setup and Validation

### What is project setup?

Setup records the decisions your assistant needs to work on the project. Validation checks whether the current project and tools match those decisions. For example, if you confirm that your team uses Unity, the assistant checks for the Unity command-line interface (CLI) and Pipeline package.

The assistant checks the repository first and asks about unresolved choices. Depending on the project, these can include target platforms, hardware, software development kits (SDKs), engine, UI framework, Git host and code review process.

### Where is this information stored?

Every assistant uses `.ai-dev-playbook/PROJECT_PROFILE.md`. Current decisions, exceptions and the setup summary appear above `## Validation Logs`. The logs below that heading record the checks, dates and results. The assistant consults them during setup or when you request diagnostics.

### Understanding the Setup Summary

| Field | What it means |
|---|---|
| `Profile complete` | `Yes` means all applicable setup decisions are resolved. A tool check can still be overdue or failing. |
| `Setup revision` | The version of the playbook’s setup requirements reviewed for this project. The current revision is defined in [AGENTS.md](AGENTS.md#start-here). |
| `Validation date` | The oldest passing date among required checks. If any required check failed, is pending or lacks a valid result or date, this field reads `Unvalidated`. If all checks are inapplicable, it records when that was verified. |

For example, if the oldest required check passed on March 10 and you repeat a different check on May 20, the summary still shows March 10. This keeps the older check’s deadline visible.

### When does setup run?

You can request setup or re-validation at any time. Otherwise, the assistant runs setup before changing project files or Git state when any of these conditions apply.

- The profile is missing, a summary field is missing or invalid, or a setup decision is unresolved.
- The recorded setup revision is out of date or new requirements apply.
- Validation is pending, dated in the future or more than six calendar months old.
- Something has changed that could affect a decision or check, such as adding a target platform, changing Git hosts or updating Unity tooling.

You can still ask questions, plan work and request read-only reviews while setup is pending. A read-only setup review reports its findings in chat.

### Does setup repeat every check?

The assistant reuses valid results. It revisits affected decisions, runs checks that are due and repeats any checks you explicitly request.

For example, adding console support to a PC project prompts a review of target hardware and SDK requirements. Git checks carry forward if they’re still valid and unaffected. If you change a decision or result by hand, follow the [setup guide](.ai-dev-playbook/SETUP_PLAYBOOK.md#invalidate-the-summary-when-setup-changes) to mark the affected checks for review.

## Available Workflows

The assistant uses the guides that apply to your request. A task can span several workflows. For example, adding a settings panel to a Unity scene may involve UI design, scene placement and Unity components.

| Workflow | What it covers |
|---|---|
| [Git](.ai-dev-playbook/GIT_CONVENTIONS.md) | Branches, commits, pull requests (PRs), merge requests (MRs), testing and integration. Section 1 routes setup questions to [Git Setup & Validation](.ai-dev-playbook/setup/GIT_SETUP.md). Routine status, diff and history checks need no guide. |
| [User interface (UI)](.ai-dev-playbook/UI_WORKFLOW.md) | Visual design, review and implementation. Implementation requires an approved design brief and a technical plan. Another assistant can continue from an existing approved brief. |
| [Scene Design & Implementation](.ai-dev-playbook/SCENE_WORKFLOW.md) | Scenes, levels and environments. Start with the experience, camera and movement, or implement an approved brief and layout. You can also request a focused review of visibility, interaction or performance. |
| [Unity](.ai-dev-playbook/UNITY_CONVENTIONS.md) | Assets, prefabs, components, project settings, loading and verification. The guide includes an optional Addressables workflow. |

### When a task needs the Unity Editor

Before an Editor operation, the assistant checks that the intended project is open and connected through the Unity CLI and Pipeline package (`com.unity.pipeline`) or an integration you’ve approved. With the CLI, it uses a dedicated command first. If none supports the operation, it uses `unity command script eval` with Unity APIs when available.

If access fails, it investigates with read-only checks and pauses the affected work. It needs your explicit approval to install dependencies or switch integrations. It can still edit independent source code and report which Editor checks remain pending. The playbook prohibits direct edits to Unity-serialized YAML, including scene, prefab and asset files. [Unity Editor rules](AGENTS.md#unity-editor-work-across-all-tasks)

## Task Completion and Review

When the assistant finishes the work, it asks whether you consider the task complete. If something is missing, tell it what still needs attention. Once you confirm completion, it offers to review the conversation.

**You choose whether to run the review and which findings to save.** Here’s one way to request a review.

> Review this conversation. What went well, what went wrong and which of my corrections could help with future work? Show me where each finding belongs and why. Wait for my approval before saving anything.

The assistant skips lessons already documented or unlikely to help again. For example, your feedback on a scene might lead to these proposals.

| Feedback | Proposed record | Why |
|---|---|---|
| “The entire app has to work offline.” | Project profile | This affects feature design and how content loads throughout the app. |
| “Check label readability from a seated position in every environment.” | Scene context | Future scenes need the same viewing check. |
| “Keep the sunset visible from the beach entrance.” | Beach brief | This constraint belongs to one layout. |

You can approve, revise or discard each proposal. The assistant saves only the findings you approve. [Task completion and review instructions](AGENTS.md#task-completion-and-review)

## Workflow Diagrams

The main flow shows how a request moves from the first project check to an optional review. Expand the diagrams below it for individual workflows.

```mermaid
flowchart TD
    A["Check the project profile"] --> B{"Setup requested or due<br/>before changes?"}
    B -->|Yes| C["Run the relevant setup steps"]
    B -->|No| D["Find relevant records and guides"]
    C -->|Ready for the task| D
    C -->|Blocked| Z["Report what needs attention"]
    C -->|Setup was the task| F
    D --> E["Perform the work and verify results"]
    E --> F{"User confirms completion?"}
    F -->|More work| B
    F -->|Yes| H{"Review requested?"}
    H -->|No| K["Finish"]
    H -->|Yes| I["Review the conversation<br/>and propose findings"]
    I --> J{"Any findings approved?"}
    J -->|Yes| L["Save approved findings"]
    L --> K
    J -->|No| K
    classDef decision fill:#fff1cb,stroke:#ac7b23,color:#503905
    classDef route fill:#dcf6eb,stroke:#318569,color:#144634
    class B,F,H,J decision
    class C,D,L route
```

<details>
<summary>Migration into an existing project</summary>

```mermaid
flowchart TD
    A["Inspect existing instructions,<br/>decisions, links and scripts"] --> B["Propose a migration plan"]
    B --> C{"Apply the plan?"}
    C -->|Review only| D["Report findings and stop"]
    C -->|Yes| E["Resolve conflicts and preserve<br/>a recoverable copy"]
    E --> F["Merge instructions and install guides"]
    F --> G{"Existing profile?"}
    G -->|Yes| H["Move or merge the profile<br/>and update its references"]
    G -->|No| I["Create the profile during setup"]
    H --> J["Run or resume setup"]
    I --> J
    J --> K["Check links, scripts and decisions<br/>in a fresh session"]
    classDef decision fill:#fff1cb,stroke:#ac7b23,color:#503905
    class C,G decision
```

</details>

<details>
<summary>Setup and validation</summary>

```mermaid
flowchart TD
    A["Review the profile or template"] --> B["Select due, affected or requested checks"]
    B --> C["Resolve relevant platform, hardware,<br/>SDK, engine and UI decisions"]
    C --> D{"Unity tooling checks due?"}
    D -->|Yes| E["Check the CLI and Pipeline package<br/>or approved integration"]
    D -->|No| F["Run applicable Git checks if selected"]
    E --> F
    F --> G{"Read-only review?"}
    G -->|Yes| H["Report findings in chat"]
    G -->|No| I["Record decisions, evidence<br/>and the setup summary"]
    I --> J{"Anything blocking the task?"}
    J -->|Yes| K["Explain the issue and pause<br/>dependent changes"]
    J -->|No| L["Report results or resume work"]
    classDef decision fill:#fff1cb,stroke:#ac7b23,color:#503905
    class D,G,J decision
```

The assistant records a reason for each inapplicable check. A project that deliberately opts out of Git LFS can still pass the check that verifies its policy.

</details>

<details>
<summary>Everyday tasks and Unity Editor access</summary>

```mermaid
flowchart TD
    A["Use the relevant project, domain<br/>and task records"] --> B{"Which guidance applies?"}
    B -->|Git task| G["Git conventions, Section 1"]
    G -->|Setup question| S["Git setup and validation"]
    G -->|Workflow| P["Read the relevant sections"]
    B -->|UI, scene or Unity| P
    B -->|Other work or routine inspection| Q["Use applicable project guidance"]
    P --> E{"Does this step need the Editor?"}
    Q --> E
    E -->|No| X["Perform and verify the step"]
    E -->|Yes| C{"Approved connection and<br/>operation available?"}
    C -->|Yes| M["Use the approved integration and<br/>verify the result in the Editor"]
    C -->|No| H["Diagnose and pause the affected step.<br/>Ask for access or approval."]
    H -->|Access restored or alternative approved| C
    X --> R["Report results and pending checks"]
    M --> R
    S --> R
    H -->|Independent work| X
    classDef decision fill:#fff1cb,stroke:#ac7b23,color:#503905
    class B,E,C decision
```

See [Unity Editor access](#when-a-task-needs-the-unity-editor) for command order and approval requirements. Follow the [knowledge rules](AGENTS.md#saving-project-knowledge) when saving decisions.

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

## Repository Structure

After setup, a project using the playbook might look like this. The example includes one shared scene rule and a beach brief.

```text
YourProject/
├── AGENTS.md
├── .ai-dev-playbook/
│   ├── PROJECT_PROFILE.md
│   ├── PROJECT_PROFILE.template.md
│   ├── MIGRATION.md
│   ├── SETUP_PLAYBOOK.md
│   ├── GIT_CONVENTIONS.md
│   ├── UI_WORKFLOW.md
│   ├── SCENE_WORKFLOW.md
│   ├── UNITY_CONVENTIONS.md
│   ├── setup/
│   │   ├── PLATFORM_SETUP.md
│   │   └── GIT_SETUP.md
│   ├── context/
│   │   └── SCENE_CONTEXT.md
│   └── tasks/
│       └── SCENE/
│           └── beach.md
└── …
```

- **Included with the playbook.** Copy the shared instructions, guides, [profile template](.ai-dev-playbook/PROJECT_PROFILE.template.md) and setup modules for [platforms](.ai-dev-playbook/setup/PLATFORM_SETUP.md) and [Git](.ai-dev-playbook/setup/GIT_SETUP.md). Add the entry files your assistants use.
- **Created or migrated during setup.** [Setup](.ai-dev-playbook/SETUP_PLAYBOOK.md) maintains your project’s `PROJECT_PROFILE.md`. Keep this file with the project it describes.
- **Created as needed.** The `context/` and `tasks/` folders hold project-specific records. When installing the playbook in another project, leave these records and the live profile with their original project.

## FAQ

### Can I use this without Unity?

Yes. Use the workflows that apply to your project. Setup records why Unity checks are inapplicable and skips Unity inspection.

### Can I switch AI assistants midway through a project?

Yes. Give the next assistant access to the same project and its entry file. Point it to the task you’re continuing. For example, ask it to read the beach brief and summarize the approved layout and open questions before making changes.

### Will the assistant remember previous conversations?

The playbook carries decisions between sessions through files in your project. A new assistant can read saved decisions and task records. Details that exist only in a previous chat may be unavailable, so ask to save important decisions or request a review when you finish.

### Does the playbook modify my project automatically?

The playbook consists of instructions that your assistant follows. When you request changes, the assistant may first run required setup and update the profile. To inspect the project before deciding what to change, ask for a read-only review. The assistant reports its findings in chat.

### Should I commit the project profile and knowledge records to Git?

If your team uses Git, committing shared decisions and task records lets collaborators and future sessions use the same information. Follow your repository’s sharing policy and check that the files are appropriate for everyone with access. In a public repository, committed records are public.

## Testing

The [playbook tests](tests/README.md) check both accuracy and efficiency. An assistant can produce the right answer while reading unrelated files, repeating setup or asking for decisions the project already records. The tests check what the assistant did as well as what it delivered.

After each playbook change, rerun the affected cases to catch regressions. Run the full suite when shared instructions change, since they guide every workflow. Use a disposable project and keep the test instructions and expected answers outside it.

## Contributing and Customizing

- Keep reusable rules in the guides. Keep task routing in `AGENTS.md` and point assistant entry files to it.
- Save project decisions and exceptions in the appropriate project, domain or task record.
- When setup requirements change, increment the revision in `AGENTS.md` so existing projects can identify which requirements need review.
- Add validation logs below `## Validation Logs` with distinct headings. Include applicable required checks when calculating the summary date.

## License

AI Dev Playbook is available under the [MIT License](LICENSE).
