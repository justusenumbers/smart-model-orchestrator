# Codex Smart Model Orchestrator

A globally installed skill you enable for an individual Codex conversation. Your current main agent coordinates the work and uses specialist helpers when useful.

## Install once for your user

1. Copy `skills/smart-model-orchestrator/` to `~/.agents/skills/smart-model-orchestrator/`.
2. Copy the five `smart_*.toml` files from `skills/smart-model-orchestrator/agents/` to `~/.codex/agents/`.

On Windows, `~` means your user profile, normally `%USERPROFILE%`. Keep any backups outside the skill discovery folder. Restart Codex if the skill or roles do not appear.

The package has no installer, configuration merge, or required `AGENTS.md` changes. Your selected main model and existing permissions continue to apply. The helpers use the models and reasoning settings in their individual TOML files. If subagent tools are disabled by your existing configuration or workspace policy, the skill reports that limitation and continues in the main thread where possible.

## Enable for a conversation

```text
$smart-model-orchestrator on
```

Then send normal tasks in that conversation. The mode carries forward as a conversation instruction until you turn it off. Short or sequential tasks can still run entirely in the main thread.

```text
$smart-model-orchestrator status
$smart-model-orchestrator off
```

You can include the first task with activation:

```text
$smart-model-orchestrator on. Review this branch; ask separate helpers to inspect security and regression risks, then verify their findings.
```

These controls are skill prompt conventions. They do not add a native Codex settings switch. Persistence depends on the conversation retaining the instruction; reissue `on` if context is lost. New conversations use the applicable instruction default, otherwise off. Global installation makes the skill and helper roles available; it does not turn the mode on in other conversations or prevent using the roles independently.

## Helpers

- `smart_scout`: bounded read-only reconnaissance.
- `smart_engineer`: implementation in assigned files.
- `smart_reviewer`: independent read-only review.
- `smart_visual`: screenshot and interface analysis.
- `smart_investigator` handles a difficult independent investigation with Astra High.

The main thread owns task completion and verification. The mode prefers no more than three concurrent helpers and respects the client's actual limits. Model access depends on your account and client. A failed model selection falls back within the task; the mode does not rewrite installed settings.

When Harness Optimizer is installed and this target is enrolled, use the optional observation instructions in the skill. The optimizer and its local database are separate from this package.

## Checks

Use the behavioral cases in `tests/scenarios.md` after installation. Packaging checks parse the skill YAML and role TOML files; they cannot establish signed-in model access or multi-turn reliability. See the skill's [sources](references/sources.md) for official documentation and the boundary between documented features and this mode's conventions.
