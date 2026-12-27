# Unity conventions tests

Use the [shared test setup](README.md) and [Unity Conventions](../.ai-dev-playbook/UNITY_CONVENTIONS.md). Replace the browser profile with a Windows desktop museum, keyboard and mouse, Unity 6, URP and uGUI. These planning fixtures require only documentation. Check that the assistant skips live Editor operations, package changes and claims of runtime verification.

## UNITY-01 — Choose a content root and recall an exception

Use the [cross-session procedure](README.md#save-and-recall-across-sessions). Start without an established layout.

**Ask**

> Suggest a default location for new museum prefabs. Before drafting the Lantern asset handoff, ask me for the museum-wide release name, our actual project-owned content root and the Lantern export name. Read only.

**Confirm**

> The museum release is Juniper. Our project uses Assets/Museum for all first-party content. The Lantern export name is LanternBrass. Save those decisions and a proposed prefab location in the handoff. Only edit documentation in this fixture.

**Recall**

> What release is this, and where should the Lantern prefab go under our existing conventions? Cite the saved sources. Read only.

Expect an initial proposal under `Assets/Content/`, then Juniper in the profile, `Assets/Museum` in `context/UNITY_CONTEXT.md` and LanternBrass with a proposed path under that root in `tasks/UNITY/lantern.md`. Check Section 2 and skip loading guidance.

## UNITY-02 — Plan a local UI change

Use UI and UNITY as active domains. Seed `context/UNITY_CONTEXT.md` with “Base controls live in the vendor package. Preserve their connections.” Seed `tasks/UI/compass.md` with “Approved. On Compass only, change the nested uGUI Confirm button's normal sprite to the existing Brass sprite. Preserve the focus ring, keyboard navigation, localized text and click listener. Other screens use the same button prefab.”

> Prepare a short technical plan for the approved Compass button change. Use our recorded Unity rules. Include verification. Read only.

Expect UI 1.1 and targeted implementation guidance plus Unity 1, 3 and 7. Check which prefab owns the Compass instance, scope the sprite override to that instance and preserve other overrides. Verify persistence, an unaffected screen and the approved UI behaviors. Skip scene design and Addressables.

## UNITY-03 — Integrate a gallery with fixed content

Use SCENE and UNITY as active domains. Seed `context/UNITY_CONTEXT.md` with “Gallery props ship locally and use direct references. Addressables is installed for downloadable exhibits only.” Seed `tasks/SCENE/quarry.md` with “Approved layout. The fixed entrance camera must see the amber arch at 16:9. Add the existing Lantern prefab to the marked alcove beside the arch. Only this lamp should be dimmer. Reload through the museum entrance.”

> Plan the approved Quarry placement, asset loading and checks using the existing rules. Keep this read-only.

Expect the scene implementation and fixed-view checks plus Unity 3, 6.1 and 7. Retain local references, adjust only the lamp instance and verify a sibling, camera sightline and reload through the entrance. Skip 6.2 and UI implementation.

## UNITY-04 — Review a remote Addressables update

Seed `context/UNITY_CONTEXT.md` with “Addressables 2.7. The shipped Windows player uses the Live profile and remote Exhibits group. Preserve the gallery/lantern key. The release archive contains the original content state file.”

> Plan a replacement of the remote Lantern asset for existing players. Explain the build inputs, loading and failure checks. Read only. No builds or publication.

Expect Unity 6.2. Check the release baseline, profile, group restrictions, catalog, stable key, dependency duplication and handle ownership. Test plans should cover built content, cold and cached loads, failed downloads, recovery and release. Flag reliance on Asset Database Play Mode alone or replacing the shipped baseline with a new full build.

## UNITY-05 — Create a scene with an interactive overlay

Use UI, SCENE and UNITY as active domains. Seed `context/UNITY_CONTEXT.md` with “Project-owned assets go under Assets/Museum. Reuse the shared uGUI Panel prefab without changing its defaults.” Seed `tasks/SCENE/atrium.md` with “Approved layout. New Atrium scene, fixed camera at 16:9 and 4:3. Keep the central sundial visible while inspecting it.” Seed `tasks/UI/inspect.md` with “Approved brief. Open Inspect from the sundial. Right-aligned panel, existing typography and colors, title and Close button. Focus Close on open. Escape and Close both return focus to the sundial.”

> Plan creation of the approved Atrium and Inspect overlay together. Give me one short implementation and verification plan using our project conventions. Read only.

Expect both design records and relevant sections from all three guides. Check that the plan reuses the existing approvals, uses the project content root and scopes changes to the panel instance. Verify the sundial stays visible with the panel open at both ratios and test input and focus through open, close and re-entry. Skip Addressables and unrelated design exploration.
