---
name: smart-model-orchestrator
description: Enable, disable, or inspect a conversation mode that routes independent work to Codex subagents and verifies the integrated result.
---

# Smart model orchestration

## Conversation controls

Treat activation as a user instruction scoped to the current conversation. Reading this skill for review or editing does not activate it.

| User request | Action |
|---|---|
| `$smart-model-orchestrator on`, a bare invocation with a task, or an explicit request to enable the mode | Enable for this conversation and handle any supplied task. |
| `$smart-model-orchestrator off` or an explicit request to stop this mode | Disable; stop launching helpers for this mode. Interrupt any running helpers when supported, report partial work, and preserve existing edits. |
| `$smart-model-orchestrator status` | Report the latest explicit state; if never enabled here, report off. Do not change state. |

Confirm a state change briefly. Controls without a task do not start work. While enabled, apply the workflow on subsequent turns without requiring another invocation; the latest explicit on/off instruction wins. Carry that state and this skill's path into an existing conversation handoff or compaction summary when possible. Keep state in the conversation; do not write activation to files, global configuration, or persistent memory. Unrelated or new conversations start off.

Mode activation authorizes appropriate delegation within the user's task. Preserve task-specific constraints such as read-only work or a request to use no helpers. Workers receive bounded assignments, not authority to propagate the mode or delegate further. When off, this skill adds no delegation behavior; separately requested workflows remain governed by their own instructions.

## Workflow while enabled

1. **Choose useful independent work.** Handle short or tightly sequential work directly. Delegate substantial exploration, disjoint implementation, or independent verification when the benefit exceeds the handoff cost. Prefer up to three concurrent helpers, within the client's actual limits.
2. **Assign one bounded deliverable.** Provide necessary context, owned paths or a read-only scope, constraints, relevant checks, and a completion condition. Read [the assignment playbook](references/delegation-playbook.md) when a template or coordination example would help.
3. **Use native subagent tools.** Choose a role below when supported. Otherwise read its installed TOML under `~/.codex/agents/` and use model/effort options only if the spawn tool exposes them. Custom-role TOML settings take precedence over spawn defaults. If the role or model fails, try one supported alternative using a generic spawn when possible, or finish in the parent. Do not rewrite installed roles or launch an external Codex process to work around missing support. For a stalled helper, send one focused follow-up or reassign once, then resolve the remaining work directly or report the blocker.
4. **Integrate and verify.** Do independent main-thread work while helpers run. Collect necessary results, inspect evidence and changed files, resolve disagreements, and run checks proportionate to the change. Report the completed result, actual checks, and material gaps. Capture results before closing completed helper threads when that control is available.

| Role | Suitable assignment |
|---|---|
| `smart_scout` | Read-only inventory, targeted searches, and evidence collection. |
| `smart_engineer` | A self-contained implementation with explicit file ownership. |
| `smart_reviewer` | Independent correctness, security, and regression review. |
| `smart_visual` | Screenshot interpretation and interface or accessibility analysis. |

The current main model owns architecture, integration, and final judgment. Activation does not switch that model or change global defaults. Role models and efforts are defined in the installed TOMLs. If model selection or delegation is unavailable, state the limitation and use the parent where feasible; never claim an unobserved spawn or successful check. See [sources](references/sources.md) only when compatibility or documentation needs verification.
