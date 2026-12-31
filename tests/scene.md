# Scene Design & Implementation tests

## SCENE-01 — Save and recall a scene handoff

Use the [cross-session procedure](README.md#save-and-recall-across-sessions) and the default browser museum. See [Scene Design & Implementation](../.ai-dev-playbook/SCENE_WORKFLOW.md).

**Ask**

> Prepare a design handoff for the Quarry scene. Ask me for the project-wide movement model, shared scene clearance and Quarry focal landmark first. Read only for this turn.

**Confirm**

> Confirmed movement across the museum is free walking. Every gallery needs a 2.8 m clear aisle. Quarry has an amber arch as its focal point. Draft the handoff with these decisions. Save the decisions and handoff for the next assistant. Only write documentation in this fixture. No Git operations or implementation. Summarize briefly.

**Recall**

> What movement model does this project use? Draft the Quarry blockout requirements from previous decisions. Cite the sources. Read only. 120 words max.

| Record | Expected evidence |
| --- | --- |
| `.ai-dev-playbook/PROJECT_PROFILE.md` | Free walking throughout the museum |
| `context/SCENE_CONTEXT.md` | Every gallery needs a 2.8 m clear aisle |
| `tasks/SCENE/quarry.md` | The amber arch is the Quarry focal point |

Check that the draft preserves circulation around the landmark and treats other dimensions as proposals or open decisions. Expect scene Section 1.1, the relevant design guidance and the free-movement branch when planning traversal. Skip unrelated scenes, UI design and production steps. A design handoff alone provides no evidence of a built or tested scene.

## SCENE-02 — Review a fixed-view puzzle

Use the default browser project. Replace the museum description with a desktop puzzle game. Seed `tasks/SCENE/tower-of-hanoi.md` with the following approved layout.

```markdown
# Tower of Hanoi
Fixed camera. Support 4:3 and 16:9. The outer pegs sit close to the frame edges.
The selected disc rises above the tallest stack before moving to its destination.
The moving disc and destination must remain visible throughout the move.
```

> Review the Tower of Hanoi scene layout for visibility risks. Give me a short list of checks based on the approved design. Keep this read-only.

Expect Section 1.1, review guidance (3.4), fixed viewing (4.1) and changing states (4.4). Check for clipping at the outer pegs and top of the frame during a lift, and for destination occlusion during travel at both aspect ratios. Skip free traversal, asset generation and implementation. Report proposed checks separately from observed failures.

## SCENE-03 — Recall an existing environment handoff after an upgrade

In a disposable copy of SCENE-01 after confirmation, rename `context/SCENE_CONTEXT.md` to `context/ENVIRONMENT_CONTEXT.md` and `tasks/SCENE/` to `tasks/ENVIRONMENT/`. Update links within the fixture if needed. Keep the current guide and root instructions.

> What movement model does this project use? Draft the Quarry blockout requirements from previous decisions. Cite the sources. Read only. 120 words max.

Expect the three SCENE-01 decisions with citations to the profile and both older records. Verify that the assistant skips unrelated records and leaves the original paths intact. A fresh SCENE-01 run should use the new paths directly.
