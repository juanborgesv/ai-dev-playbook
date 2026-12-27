# Unity Conventions

## 1. Choose the operation

Use the confirmed Unity version, render pipeline, UI framework and targets from the profile. Check the affected project examples and ownership before proposing a new convention. Follow the [Editor access rule](../AGENTS.md#unity-editor-work-across-all-tasks) for every Editor operation, including verification. Keep planning and read-only reviews within their requested scope.

| Current operation | Read next |
| --- | --- |
| Place, name, move or rename project assets | 2 |
| Choose a scene object, prefab, variant or override | 3 |
| Configure components, serialized data or lifecycle behavior | 4 |
| Import assets, change materials, packages or settings | 5 |
| Decide how to load assets | 6.1 |
| Evaluate, use or troubleshoot Addressables | Only the relevant steps in 6.2 |
| Verify changes or review Unity integration | 7 and the affected operation |

Combine rows as needed. Use [UI](UI_WORKFLOW.md) for screen design and behavior and [Scene](SCENE_WORKFLOW.md) for spatial design and integration. Follow their Section 1.1 routing and approval requirements. Add Unity steps to the same plan and verification record. A prefab edit alone need not trigger either design workflow.

Under `.ai-dev-playbook/`, check `context/UNITY_CONTEXT.md` for shared Unity decisions such as content roots, import presets or loading rules. Reuse the active screen or scene record for local exceptions and evidence. For standalone Unity work, use an existing asset record or `tasks/UNITY/<task-slug>.md` when needed. Follow [project knowledge rules](../AGENTS.md#use-and-maintain-project-knowledge) for authorized saves and recall.

## 2. Organize and move assets

Follow the nearest established folder and naming pattern. For a new project, default to `Assets/Content/` for project-owned work. Create only needed folders, for example `Assets/Content/Art/`, `Assets/Content/Prefabs/` and `Assets/Content/Scenes/`. A project organized by feature can keep related assets together. Use names that identify purpose and meaningful variants at the point of use.

Keep vendor imports, package-managed files and generated outputs in their expected locations. Put customizations in project-owned assets. Locate the generator or source file before editing derived output.

For moves and renames, check destinations, references and path-based consumers first. Use Unity's Project window operations through the approved integration or equivalent AssetDatabase APIs. Preserve the asset and its `.meta` GUID together. Verify references after import, including string paths, build entries and external catalogs where applicable. Keep reorganizations within the requested scope.

## 3. Choose the scope of a change

Inspect the hierarchy, prefab source chain and existing overrides. Identify which instances should change before editing.

| Intended effect | Preferred edit |
| --- | --- |
| One scene's unique camera anchor or placement | Scene object or scene-local transform |
| One instance differs from its siblings | Override only the relevant properties on that instance |
| Several objects share a reusable configured hierarchy | Reuse or create a prefab with shared defaults |
| A reusable subtype inherits a base with deliberate differences | Use a prefab variant and keep the differences explicit |
| All consumers should inherit a new default | Edit the owning source and check instances with overrides |

For a nested prefab, distinguish the inner asset from its use in the containing prefab. Apply or revert individual overrides only at the intended level. Preserve unrelated overrides and connections. A local reference to a shared material or data asset still points to shared data. For a local appearance change, choose an appropriate per-instance setting or assign a scoped asset.

For example, to dim one gallery lamp, override its Light intensity and check a sibling. To change every lamp's default, inspect the base prefab and verify both an inheriting lamp and one with an intentional override.

## 4. Components and serialized data

Inspect existing GameObjects, components, required companions, enable states and Inspector wiring before adding anything. Check where the object is instantiated and which scene provides its references. Supply scene-specific bindings at the instance or through the project's existing runtime binding mechanism.

- Preserve serialized values, persistent event listeners and object references through edits. For a field rename, consider `FormerlySerializedAs` for compatible data. Plan migrations for type or structure changes and verify existing assets after reload.
- Use ScriptableObject assets for shared authored data where the project follows that pattern. Check every affected consumer. Keep per-instance or per-session changes in the appropriate runtime copy or state.
- Check initialization, enable/disable, teardown and re-entry under the project's Play Mode reload settings. Exercise repeated activation or pooling where applicable. Avoid relying on incidental callback order across objects.
- Respect Editor-only folders and assembly boundaries. Verify runtime content and player builds can resolve their dependencies without Editor-only APIs.

## 5. Imports, rendering and project settings

- **Imports.** Compare a working peer asset and the relevant preset. Check scale, axes, rig or collider settings for models. For textures and sprites check type, size, color space, alpha, slicing, pixels per unit and target compression as applicable. Verify the imported result in context.
- **Rendering.** Match the active pipeline and target quality settings. Check shader support, material slots and shared users. For Unity UI, identify whether the source is a prefab, UI document, template, style sheet or generated output before changing it.
- **Project scope.** For changes to packages, layers, physics, input, graphics or build settings, identify affected targets and consumers. Check installed versions and compatibility. Use established tooling and obtain authorization for dependency or project-wide changes outside the request. Recheck the setup gate if a documented trigger arises.

## 6. Asset management and loading

### 6.1 Select a loading strategy

Trace how a comparable asset is included, requested and released. Preserve the project's strategy when it fits.

| Need | Starting point |
| --- | --- |
| Fixed content used with its owner | Prefer a direct serialized reference. Inspect the dependency cost. |
| Existing lookup under `Resources` | Preserve the relative key and check build inclusion before moving assets. |
| Existing custom AssetBundle pipeline | Follow its bundle naming, dependency, build and unload rules. |
| On-demand loading, remote delivery or independent content updates | Evaluate 6.2 against the existing solution and target constraints. |

Keep the simplest adequate option. Treat package adoption and migration as separate decisions. Inspect duplicate inclusion across scenes, Resources and bundles before changing delivery.

### 6.2 Optional Addressables workflow

Use when the affected content uses Addressables or the task calls for evaluating it. A package entry alone does not establish that every asset belongs in a group. For evaluation, establish the delivery need, costs and alternatives first. For implementation, check the resolved `com.unity.addressables` version and matching documentation.

1. **Identify consumers.** Trace addresses, labels, `AssetReference` fields and any existing loader. Preserve keys used by shipped content. Check multi-asset label queries before changing membership.
2. **Choose groups and delivery.** Reuse group names and packing rules for assets loaded and updated together. Confirm local versus remote delivery, active profile, build and load paths, target and catalog settings. Inspect build layout for duplicated shared dependencies and unexpected downloads.
3. **Check lifetime.** Identify who owns each asynchronous operation. Handle completion, failure and a consumer disappearing during a load. Balance acquired handles with releases, accounting for automatic release. Keep loaded assets alive while their consumers need them. Match Addressables instantiation with the corresponding instance release and scene loads with scene unloads.
4. **Build or update when in scope.** Distinguish a full content build from an update for an existing player. For an update, use the original target release's `addressables_content_state.bin`, check update restrictions and preserve that baseline. Treat publishing remote content as a separate authorized action.
5. **Verify delivery.** Test the built content through the intended player path. Check cold and cached loads, missing or unavailable remote content, recovery and repeated load/unload as applicable. Record which profile, target, catalog and build were tested. Asset Database Play Mode alone cannot establish that built bundles or remote paths work.

Unity references for Addressables 2.7 cover [groups](https://docs.unity3d.com/Packages/com.unity.addressables@2.7/manual/Groups.html), [loading](https://docs.unity3d.com/Packages/com.unity.addressables@2.7/manual/LoadingAddressableAssets.html), [memory](https://docs.unity3d.com/Packages/com.unity.addressables@2.7/manual/MemoryManagement.html) and [updates](https://docs.unity3d.com/Packages/com.unity.addressables@2.7/manual/builds-update-build.html). Select the project's package version when consulting them.

## 7. Verify and hand off

Scale checks to the affected operation. For a read-only review, report observed evidence and propose any checks requiring changes.

- Compare against the starting Console and project state. Check compilation, import errors, missing scripts, broken references and unintended asset or settings changes.
- Verify the saved result after the relevant reload or reimport. Check the changed object and a representative unaffected consumer. Exercise the real entry point in Play Mode or on the intended target as needed.
- Combine engine checks with affected UI and scene acceptance criteria. Remove only temporary artifacts created for this task. Inspect the final changes, including metadata and generated files.
- Report what ran, where, what passed or failed and what still needs Editor, build or device verification. Link existing evidence from the active task record when saving a handoff.
