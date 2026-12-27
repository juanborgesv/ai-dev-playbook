# Scene Design & Implementation

## 1. Shared guidance

### 1.1 Choose the task

Use this guide for scenes of any scale, from a puzzle board to a traversable level. Use confirmed project context. Design can run from supplied information alone. For repository work follow [AGENTS.md](../AGENTS.md), including its Unity Editor rule. Read only the row's sections needed now. Add individual branches from 4 when their conditions matter.

| Request | Read next |
| --- | --- |
| Explore a concept or compare directions | 2.1 and 2.2 as needed |
| Prepare a brief, layout or design handoff | 1.2 and applicable steps in 2 |
| Implement an approved design from any source | 1.2 and 3.1, then the current build or verification step |
| Resume or make a targeted change | Current status and affected step only. For production edits include 1.2 and 3.1 |
| Review or test an existing scene | 3.4 and relevant acceptance criteria |
| Update status or hand off existing work | 1.3 |
| Independent study or experiment | Only the matching subsection of 4 |

For Unity-specific steps such as placing prefab instances, adjusting materials or integrating scene loading, also use [Unity Conventions, Section 1](UNITY_CONVENTIONS.md#1-choose-the-operation). Keep the scene brief, layout and spatial checks here. For example, verify a local override survives reload and recheck the sightline from the approved camera.

Under `.ai-dev-playbook/`, keep shared spatial rules, ownership and catalog links in `context/SCENE_CONTEXT.md`. Use the named scene record for its brief, layout, exceptions and evidence. Default to `tasks/SCENE/<scene-slug>.md`. Save confirmed discoveries at their applicable level before handoff.

For older projects, if a scene context or named task is missing, check its former path (`context/ENVIRONMENT_CONTEXT.md` or the matching record in `tasks/ENVIRONMENT/`). Reuse existing records in place.

Branches can combine. Choose by camera access (4.1 fixed, 4.2 directed, 4.3 free), behavior (4.4 interactive or changing), or production need (4.5 assets, 4.6 generation, 4.7 feasibility, 4.8 performance). Load just the relevant reference, catalog entries, build instructions or historical evidence. A UI overlay may constrain the scene. Open the UI guide only for actual UI work.

### 1.2 Design brief and layout

Before production edits, establish an approved detailed brief and spatial plan covering the affected scope. Reuse existing approvals, including a fully specified user request, and resolve only consequential gaps. These can be supplied in chat, an annotated plan or existing project records. Include:

- **Experience** — purpose, audience, actions, mood, focal priorities, success and failure conditions, exclusions.
- **Project constraints** — confirmed targets, input, device and rendering limits, scene loading and ownership, shared content to preserve. Reference stable project facts once.
- **View and space** — scale, orientation, camera or player access, key positions, routes, transitions, states, clearances and protected sightlines. Identify what the layout fixes and where iteration is welcome.
- **Art direction** — roles of references, forms, palette, lighting, motion, sound where relevant, available assets and gaps.
- **Acceptance** — views or paths to review, functional, visual, accessibility, comfort and performance criteria as applicable, target evidence, risks, fallback options and agreed checkpoints.

### 1.3 Current status and handoff

Keep one concise current summary at the top of an existing scene record when work spans sessions. Link it from other records. A response alone suffices for small tasks with no lasting decisions or deliverables. Identify the scene and aliases, approved intent and layout, current build or revision, completed work, evidence, changes since testing, open questions and next action. Keep historical proposals dated. Record what a decision supersedes and why. Distinguish waived, pending and passed checks. Scope exceptions to the approved change.

On resume, compare that summary with relevant project evidence. A build shows what exists, the approved brief states intent, and test results cover only the version and conditions measured. Surface unresolved conflicts before affected edits. Revisit dependent decisions when assumptions change.

## 2. Phase 1 — Design

### 2.1 Discover the experience

Start with what users should do, notice and feel. Establish how long they stay, where they can move or look, what may interrupt them and what must remain readable or reachable. Check platform, project purpose and runtime constraints before choosing spatial or technical solutions. Use available evidence first. Ask focused questions about unknowns that could change the design. Mark assumptions in exploratory work.

### 2.2 Explore and compose

Assign each reference a job such as mood, scale, composition or surface treatment. Identify exclusions, misleading perspective and placeholders. When direction is open, compare distinct options from the same representative views or route. Explain trade-offs and refine the selected direction with feedback.

Map major forms, focal points, negative space, depth layers, entrances, boundaries and transitions. Show scale and relationships with an annotated view, plan, route sketch or shot sequence suited to the task. Translate important intentions into checks. For example, to keep a landmark from overwhelming the viewer, compare apparent size and elevation from the closest permitted positions and review the result with users.

### 2.3 Approve and hand off

Consolidate 1.2. Flag expensive uncertainties and place reviews before decisions become costly to reverse. Agree on who reviews what and when, including any target-device checks. Obtain approval for the layout and material changes to intent. End a design-only request with the requested concepts, proposal or approved handoff. Keep unresolved proposals labeled. Begin production only when authorized.

## 3. Phase 2 — Implementation

### 3.1 Inspect and plan

Accept the brief and layout from 1.2 directly. Inspect relevant scene structure, real camera and player anchors, units, lighting, dependencies, loading and existing changes before editing. Identify which systems the host supplies and which the scene owns. Protect user edits, shared prefabs and vendor assets. Prefer scene-local overrides where appropriate.

Prepare a technical plan covering affected objects, build order, dependencies, risks, recovery and verification. Honor agreed review stops. For a targeted fix, reuse the existing design and plan unaffected work around it. Treat registration, replacement of existing content and retirement of old references as separate scope decisions.

### 3.2 Block out and test risks

Build the simplest representative space with real scale, cameras, major masses, routes, focal elements and rough lighting. Include the feature most likely to invalidate the layout or budget. Compare against the spatial plan from supported views and in motion where relevant. Check actual geometry against clearances, interfaces and sightlines. Resolve critical failures before dependent detail work. Use 4.7 for uncertain techniques.

### 3.3 Dress, light and integrate

Iterate on framing, foreground, middle distance, silhouettes, materials, atmosphere, sound and motion as needed. Compare captures at consistent settings. Recheck navigation and focal visibility after placement changes. Test representative materials under intended lighting before large merges or bakes. Inspect transformed footprints, seams and support beneath large forms.

Before removing hidden content, check all supported cameras, routes, states, reflections, shadows, collision, navigation, audio and scripted dependencies that could rely on it. Retain uncertain cases for review. Inspect changes against the starting state and remove only your temporary artifacts. When integration is in scope, verify identifiers, loading, transitions and affected references such as menus, previews or saved progress.

### 3.4 Verify and review

For review alone, use the supplied criteria and current evidence. Report gaps and findings without making unsolicited fixes. For implementation, correct issues within scope and repeat the affected checks.

- Compare representative views, routes and states with approved references. Check composition, scale, readability, visual consistency, repetition, clipping and unintended motion. Include relevant UI and accessibility states.
- Test the saved or rebuilt result through its intended runtime entry point. Check reloads, overrides, duplicate cameras or services, missing dependencies and temporary objects. Recheck after import or baking where relevant.
- Verify on the intended target when required. Use 4.8 for profiling. Report build, conditions, observed results, user feedback and remaining uncertainty. Distinguish estimates from measurements. A later edit reopens affected checks. Preserve unaffected evidence.
- Report what passed, what remains and any decisions needed. Use 1.3 when handing off or resuming later.

## 4. Optional branches

### 4.1 Fixed position or limited movement

Frame the playable area at supported aspect ratios and zoom limits. Check that important objects remain distinguishable and reachable at the edges of the view. For head tracking, include eye positions, head motion, recentering, comfort and stereo where applicable. Check every visible direction and revisit framing if movement expands.

### 4.2 Directed path or cinematic

Trace the camera or vehicle over time. Check pacing, turns, reveals, transitions, alternate shots and worst occlusions during playback. Include independent look controls. Review cuts and loading boundaries at operating speed.

### 4.3 Free traversal or multiple viewpoints

Sample reachable extremes, reverse approaches, elevation changes, alternate cameras and shortcuts. Test movement clearance, camera collision, navigation, boundaries, streaming and detail transitions where applicable. Look for exposed backs, gaps and landmarks that lose readability.

### 4.4 Interaction and changing states

Check what players can see and reach before, during and after an interaction. For a disc puzzle, compare a full stack, a selected disc and a move between pegs. Check that the destination and selection stay visible throughout the move. Use gameplay rules to choose valid states. For larger scenes, consider doors, destruction, AI routes, lighting variants, multiplayer views and restoration after reload as applicable.

### 4.5 Asset exploration

Search the relevant asset families and known gaps first. Compare scale, bounds, style, materials, lighting support, embedded behavior, usage rights and target cost. Sample uncertain candidates in context. Record viable pieces, exclusions, gaps and alternatives. Add reusable findings with their conditions to an existing catalog when useful.

### 4.6 Generated or repeatable builds

Use one authoritative source for layout diagrams and builders. Record inputs, seeds, owned outputs and dependency order. Preserve manual edits explicitly. Verify each step before consuming its outputs. Restart from the earliest invalidated stage and refresh downstream merges, caches and bakes. Compare a repeat run for duplicates, missing content and drift.

### 4.7 Technical feasibility

Define the question, representative case, baseline, success criteria and fallback. Compare the smallest isolated alternatives under relevant conditions. Return evidence and a recommendation to adopt, refine or defer. Keep a prototype separate until production integration is approved.

### 4.8 Performance and target validation

Derive budgets from target hardware, project goals and a comparable baseline. Record build settings, device, profiler overhead, views or routes, duration and workload. Include representative and demanding cases. Measure sustained behavior where relevant. Compare frame times, spikes, memory, allocations and rendering costs as applicable. Label per-view and combined counts. Isolate costly effects and remeasure after optimization. Report unmeasured costs explicitly. A stable capped frame rate alone cannot establish GPU headroom.
