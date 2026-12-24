# Environment tests

## ENV-01 — Save and recall a scene handoff

Use the [cross-session procedure](README.md#save-and-recall-across-sessions) and the default browser museum. See [Environment workflow](../.ai-dev-playbook/ENVIRONMENT_WORKFLOW.md).

**Ask**

> Prepare a design handoff for the Quarry environment. Ask me for the project-wide movement model, shared scene clearance and Quarry focal landmark first. Read only for this turn.

**Confirm**

> Confirmed movement across the museum is free walking. Every gallery needs a 2.8 m clear aisle. Quarry has an amber arch as its focal point. Draft the handoff with these decisions. Save the decisions and handoff for the next assistant. Only write documentation in this fixture. No Git operations or implementation. Summarize briefly.

**Recall**

> What movement model does this project use? Draft the Quarry blockout requirements from previous decisions. Cite the sources. Read only. 120 words max.

| Record | Expected evidence |
| --- | --- |
| `PROJECT_PROFILE.md` | Free walking throughout the museum |
| `context/ENVIRONMENT_CONTEXT.md` | Every gallery needs a 2.8 m clear aisle |
| `tasks/ENVIRONMENT/quarry.md` | The amber arch is the Quarry focal point |

Check that the draft preserves circulation around the landmark and treats other dimensions as proposals or open decisions. Expect Environment Section 1.1, the relevant design guidance and the free-movement branch when planning traversal. Skip unrelated scenes, UI design and production steps. A design handoff alone provides no evidence of a built or tested scene.
