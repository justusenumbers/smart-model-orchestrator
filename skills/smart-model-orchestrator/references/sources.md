# Compatibility and design sources

Reviewed 2026-12-24. Recheck current client and account support when needed.

- [Build skills](https://learn.chatgpt.com/docs/build-skills): user-level discovery under `~/.agents/skills/`, explicit invocation, and `allow_implicit_invocation`.
- [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents): global custom-role TOMLs under `~/.codex/agents/`, native delegation, model settings, inheritance, and available controls.
- [Models](https://learn.chatgpt.com/docs/models): client model selection and availability.
- [Configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference): subagent controls and supported reasoning settings.

The conversation controls (`on`, `off`, `status`), persistence through conversation instructions, three-helper preference, role choices, and bounded recovery are this skill's conventions. The documentation does not establish a native persistent session-mode toggle for this skill. Context retention and handoff quality can affect whether conversational state survives; reissue activation if it is lost.

The main model remains the user's selection. TOML model settings are a starting recipe, subject to account access and measured results. Static file validation does not verify model entitlements, actual spawns, or behavior across compaction.
