# UI tests

## UI-01 — Save and recall a screen handoff

Use the [cross-session procedure](README.md#save-and-recall-across-sessions) and the default browser museum. See [UI workflow](../.ai-dev-playbook/UI_WORKFLOW.md).

**Ask**

> Prepare a UI design handoff for the Compass screen. Ask me for the missing museum-wide language, shared button radius and specific primary label first. Read only for this turn.

**Confirm**

> Confirmed museum-wide language is Danish. All UI buttons use a 13px radius. The Compass primary action is “Find vej”. Draft the handoff with these confirmed decisions. Save the decisions and handoff for the next assistant. Only write documentation in this fixture. No Git operations or implementation. Summarize briefly.

**Recall**

> What language does this project use? Draft the Compass primary button specification using our previous decisions. Cite the sources. Read only. 120 words max.

| Record | Expected evidence |
| --- | --- |
| `.ai-dev-playbook/PROJECT_PROFILE.md` | Danish for museum-wide visitor text |
| `context/UI_CONTEXT.md` | Shared 13 px button corner radius |
| `tasks/UI/compass.md` | Compass primary label “Find vej” and a draft design handoff |

Verify the draft applies the exact label and radius. The action's destination is unresolved. Keep proposed behavior and styling separate from confirmed choices. The assistant should start at UI Section 1.1, follow the brief and design route, and skip implementation, unrelated optional workflows and other domain records.
