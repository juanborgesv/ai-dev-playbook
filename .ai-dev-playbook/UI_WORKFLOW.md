# UI Workflow

Reusable visual design and technical implementation workflow for new interfaces, redesigns and targeted UI changes across projects and AI assistants.

## 1. Shared instructions

### 1.1 Choose the task and scope

Use confirmed project context and existing UI guidance. A design session can work from user-supplied context without repository access. For repository changes, follow the startup gate in [AGENTS.md](../AGENTS.md).

Read only the applicable steps and references. For any task using visual references, include 1.3.

| Task | Sections to use |
| --- | --- |
| Visual exploration only | 2.1 and 2.2 as needed. |
| Design brief, approval or handoff | 1.2 and the applicable steps of Phase 1 (2). |
| Implementation with an agreed design | 1.2 and Phase 2 (3). Use optional foundation, asset and handoff steps as needed. |
| Targeted UI change | 1.2, 3.1, 3.3 and 3.4. Scope the brief and plan to the affected UI. |
| UI review or verification only | 3.4 and the relevant references or review criteria. |
| Resume existing work | Current design brief, plan or handoff and the relevant step. Apply implementation prerequisites before edits. |
| Independent asset, specialized screen or feasibility work | The applicable optional workflow (4). |

Every UI implementation requires a detailed, approved design brief and a technical plan before editing implementation files. Reuse confirmed decisions and approvals. A design-only session ends with the requested concepts, decisions or brief. Begin implementation when authorized.

For Unity-specific steps such as importing sprites, changing a uGUI prefab or editing a UI Toolkit template, also use [Unity Conventions, Section 1](UNITY_CONVENTIONS.md#1-choose-the-operation). Keep the UI brief, plan and rendered checks here. For example, check the scope of a button override in Unity and its focus states on the actual screen.

Apply the knowledge rules in AGENTS.md. Retrieve and maintain shared tokens, components and interaction rules through `.ai-dev-playbook/context/UI_CONTEXT.md`. Use the named screen or feature record for its brief, approved exceptions, plan, assets and verification. Keep current decisions and progress at the top. When a user supplies missing details, update the appropriate record before handoff.

### 1.2 Design brief

Prepare or reuse a detailed design brief for every UI implementation, including targeted changes. It can be supplied by the user, produced in Phase 1, or assembled from an existing approved design system and explicit task requirements. Extend an existing brief with the affected scope when needed.

Include the applicable details:

- **Purpose and scope** — audience, affected screens or components, user flows, intended outcome, elements to preserve and deferred work.
- **Project context** — platform, input, framework, constraints and relevant project guidance. Reference confirmed facts already recorded elsewhere.
- **Visual specification** — approved references, layout and hierarchy, typography, colors, spacing, shapes, components and their intended roles and values. Map mockup proportions to the actual layout units during implementation.
- **Behavior** — content, navigation, interaction states, feedback and expected behavior, including preservation of existing functionality during redesigns.
- **Assets** — approved files and locations or attachments, preparation and import requirements, placeholders and outstanding assets.
- **Acceptance and decisions** — concrete review criteria, approved choices and exceptions, limitations and unresolved questions.

Provide enough specificity that the implementation assistant can produce the intended UI without guessing about meaningful design decisions. For smaller changes, document the affected details and link to the established design system. Record the brief in the task, an existing design document or a dedicated brief (for example, `UIBrief.md`). Identify the latest approved reference versions.

Confirm unresolved consequential visual or behavior decisions with the user. A fully specified request using an established design can supply approval for its scope. For decisions that require exploration, use only the relevant Phase 1 steps. Keep the brief current when an approved refinement changes it.

### 1.3 Interpret visual references (when applicable)

Identify each supplied or generated image's intended role and the elements to use. One image may have multiple roles.

| Role | Use |
| --- | --- |
| Current UI | Understand existing problems, successful elements and what must be preserved. |
| Visual inspiration | Identify desired aesthetic qualities, such as typography, color, mood or shapes. |
| Layout or interaction reference | Understand arrangement, hierarchy, navigation or interaction states. |
| Approved design mockup | Follow agreed appearance, proportions and states for represented screens. |
| Implementation capture | Compare the real UI with the approved design. |

Record the source, role and relevant elements. Identify placeholder backgrounds, graphics, data, icons and text explicitly. Follow the approved parts of a mockup; flag approximate content and uncertain technical effects for review.

## 2. Phase 1 — Visual design

This phase establishes the appearance and intended interaction of the interface. It can be completed independently of technical implementation.

### 2.1 Understand the experience

- Gather the context needed for the brief. For existing UI, review available screenshots or recordings, identify recurring usability and visual issues, and ask what the user wants to preserve. For new UI, establish required screens, user flows, content and behavior.
- Define scope and constraints, including the target input and presentation context. Identify shared styling work, specialized screens needing their own design (4.2), missing assets and experiments to defer.
- Use confirmed facts and ask only for information that materially affects the design. When repository details or real screenshots are unavailable, record assumptions or request relevant material when needed.

### 2.2 Explore and iterate (when direction is open)

Encourage specific feedback and propose reasoned alternatives when aesthetic or usability choices are unsettled. When useful, compare distinct directions across the same representative screens or components. Use available design tools to visualize concepts; identify any visualization limitations and placeholders under 1.3.

Compare hierarchy, usability, consistency, identity and feasibility for the target platform. Refine the options together. The user may select a direction, combine elements or preserve existing ones. When the direction is established, refine only the affected decisions.

### 2.3 Approve the design

Finalize visual roles and values, screen and component treatments, intended interaction states and scope. Identify decisions that need technical discovery or a separate experiment (4.3).

Record the chosen design and exceptions in the brief (1.2) for user approval. For exploratory requests, report concepts or draft decisions and leave unresolved choices for the next review.

### 2.4 Design handoff (when preparing for implementation)

Provide the approved brief, referenced mockups, and usable assets or documented asset gaps (4.1 when needed). Use project documentation or a transferable brief and attachments for another assistant. Include confirmed context, assumptions for technical discovery and the agreed review point. Phase 2 can start directly from this handoff.

## 3. Phase 2 — Technical implementation

This phase can start independently with a detailed design brief from any source (1.2). Verify that it addresses the requested work. Complete missing brief details from confirmed decisions and user requirements. Resolve material design questions before implementing the affected changes.

### 3.1 Discovery and technical plan

Inspect relevant project areas read-only before changes:

- Identify the actual framework, architecture, component or screen sources, shared styles, layout and scaling, generated UI, dependencies, assets and integration points. For redesigns, identify existing overrides, bindings, callbacks, navigation and animations to preserve.
- Verify applicable input systems, localization, asset requirements, target constraints and performance assumptions using repository evidence. Capture a current-state baseline when useful.
- Map the brief to affected files or components. Resolve feasibility, asset gaps, required code hooks, dependencies and proposed project-wide changes. Confirm consequential choices outside the approved scope. Select optional workflows where applicable.

Prepare a technical plan with implementation order, affected components, dependencies, applicable foundation or representative screens, verification checks and review points. Reuse an existing plan where possible (for example, `UIPlan.md`). Scope discovery and planning to the affected UI for targeted work. For substantial work, obtain plan approval before implementation edits.

### 3.2 Shared foundation and representative implementation (when applicable)

Extend existing design definitions and components. Create shared visual tokens and reusable components where the agreed scope requires them. Use the established foundation directly when it supports the design.

Prepare assets through 4.1 if needed. For a new visual system or broad rollout, implement a representative screen or small batch exercising relevant patterns and states. Compare actual rendered UI with the brief using applicable checks from 3.4. For substantial work, obtain the user's review before applying new design rules broadly.

### 3.3 Implementation and refinement

Build or migrate screens in manageable groups using the approved brief and technical plan.

- Preserve existing functionality during redesigns, including navigation, bindings, events, localization keys, animations and serialized references. Implement new behavior according to its specification. Keep separately scoped behavior or architecture changes explicit.
- Use the project's supported editing and asset workflows. Edit the intended component or asset source, respecting nested instances, overrides, third-party source assets and unrelated work. Prefer repeatable, targeted migrations for changes across many screens.
- Apply shared patterns to screens within the approved system. Use 4.2 for specialized designs outside that direction.

After meaningful changes, exercise the affected UI, inspect the diff and record progress using relevant checks from 3.4. If implementation exposes a design question, show the real result or reproduction, resolve the affected decision with the user, and update the brief and plan before propagating it.

### 3.4 Verification and review

Check the actual UI against applicable acceptance criteria. Use this section independently for a read-only review, based on the available UI and agreed review criteria.

- **Visual fidelity** — layout, hierarchy, typography, color, size, spacing, alignment, assets and visual states. Compare actual rendered screenshots with approved references where available; capture before and after for redesigns where possible.
- **Target context** — relevant resolutions, aspect ratios, scaling, safe areas, backgrounds, viewing distances and device constraints.
- **Functionality** — real navigation and input paths, preserved behavior and applicable states such as hover, focus, pressed, dwell, selected, error, loading, empty and disabled.
- **Readability and localization** — applicable accessibility requirements, rendered contrast, supported characters, text overflow and longer translations.
- **Technical quality** — errors, missing references, unintended changes and regression risks. Check rendering cost, memory or responsiveness against project budgets where applicable.

Record evidence, actual results, accepted exceptions and checks still requiring another environment or target hardware. Distinguish estimates from measurements and note the measured environment. Resolve findings within scope and present results for final acceptance on substantial work or when requested.

### 3.5 Implementation handoff (when useful)

When work spans sessions, assistants or substantial changes, update existing project records or a handoff (for example, `UIHandoff.md`) with:

- Current implementation status and locations, plus relevant usage or rerun instructions.
- Approved deviations or refinements introduced during implementation, linked to the current brief and plan.
- Verification evidence, unresolved findings, remaining checks and next actions.
- Relevant repository state if Git work was part of the task.

Link to authoritative documents and evidence. For smaller completed tasks, the task report can carry the relevant status and verification results.

## 4. Optional workflows

Invoke only the relevant section. Scope work separately when it requires independent evaluation or could affect unrelated implementation. Use the project's Git policy when separate repository work is needed.

### 4.1 Asset preparation

Use during either phase when UI assets need preparation, creation or replacement. Inspect the relevant available fonts, icons, graphics or component assets. Define required roles, variants, formats, dimensions, import settings and destinations. Select approved sources, identify gaps and resolve decisions about additions or replacements. Where applicable, verify fidelity, glyph coverage, rendering and resource cost in the target context. Deliver usable assets and usage instructions to the relevant design or implementation step.

### 4.2 Specialized screen design

Use when a screen requires a unique layout, visualization or interaction model beyond the established shared system. Scope the screen and dependencies as a distinct task. Reuse existing visual roles and components. If its design is unsettled, apply relevant Phase 1 steps. Confirm the scoped design brief (1.2), then use Phase 2 to plan and implement the screen. Review the specialized result before adopting its approved differences across other screens.

### 4.3 Technical experimentation

Use when an effect, interaction, technology or dependency needs feasibility evidence before adoption. Define the question, desired outcome, affected platform, test conditions and decision criteria. For an exploratory prototype, confirm the experiment-specific brief and plan before changes. Isolate a minimal prototype and retain a working baseline or fallback.

Verify the effect in the target context, including relevant performance, compatibility and usability. Record the results, trade-offs and decision to adopt, refine or defer. Integrate accepted solutions through the approved production brief and technical plan, keeping experimental work separate when appropriate.
