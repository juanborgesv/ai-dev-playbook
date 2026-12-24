# Target Platform & Hardware Setup

Resolve platform, hardware, SDK and engine decisions through [SETUP_PLAYBOOK.md](../SETUP_PLAYBOOK.md). When invoked directly, use its summary rules for a single setup run. When setup is already running, continue that run.

---

## Resolve platform and hardware decisions

Use the profile's `Target Platform & Hardware` and `Unity & UI` sections. For unresolved or affected fields, check relevant local project documentation, manifests and settings first. For Unity, inspect the recorded editor version, relevant package dependencies and project settings when needed. Record facts supported by clear evidence. Confirm intended targets and exclusions with the user when they remain ambiguous; an installed SDK alone may support multiple targets.

- **Build target(s):** Record the actual targets (e.g., PC, console, Android, iOS, web or a specific XR platform).
- **Hardware / Runtime / SDK:** Specify the exact applicable device, runtime and SDK (e.g., Android mobile VR / Google Cardboard, Meta Quest or PC VR).
- **Explicitly NOT targeting:** Record exclusions that prevent common wrong assumptions, such as Meta Quest for a Google Cardboard project. Record `None` when the project confirms there are no relevant exclusions.
- **Unity & UI baseline:** Record Unity version, render pipeline (`URP`, `Built-in`, `HDRP`) and UI framework (`UI Toolkit`, `uGUI`, `IMGUI`, or another established framework) where applicable.

Ask only for remaining decisions or conflicts with confirmed values. Record inapplicable fields as `N/A` with a reason, such as Unity version and render pipeline for a non-Unity project. Save confirmed settings in the profile.

## Validate Unity tooling

Use the `Unity Tooling Validation Log` and the setup playbook's check selection and status rules. In non-Unity projects, record both checks as `N/A` with the reason and skip Unity tooling inspection. For Unity projects, inspect only selected checks and their prerequisites:

1. **Unity CLI availability** — run `unity --version` in the assistant's execution environment. Record the detected version and a concise environment identifier (e.g., local Windows shell or remote workspace). Check again when that environment or CLI is known to change.
2. **Unity Pipeline package** — verify that `com.unity.pipeline` is compatible with the project's Editor and is installed or resolved. Use the Package Manager or package manifest and resolution evidence, such as `Packages/packages-lock.json` or embedded package metadata. A manifest declaration alone is insufficient if resolution is unverified. If the project is already open and the CLI is available, use `unity status --project-path <project>` to check its connection. Record the package version and connection result. Recheck for known Editor or Pipeline changes. A closed Editor does not prevent a successful package installation check; record that the live connection is untested and confirm it before Editor work as required by [AGENTS.md](../../AGENTS.md).

Diagnose missing, incompatible or inaccessible tooling with read-only checks. Report the specific issue during setup and ask the user to restore access or approve a supported alternative. Record `Fail` for confirmed problems and `Skipped` for checks that cannot be performed, with the reason. Install or update tooling only with user authorization and verify it again afterward. If an alternative Editor integration is approved, record the exception in the profile and assess the equivalent capabilities in these checks, including periodic re-validation. Pause work that depends on unavailable tooling. Reuse [Unity's CLI instructions](https://docs.unity.com/en-us/unity-cli/use-unity-cli) and [Pipeline installation guidance](https://docs.unity.com/en-us/unity-cli/unity-pipeline/unity-pipeline-package) for diagnosis and compatible installation steps.

Return to setup before Git validation begins.
