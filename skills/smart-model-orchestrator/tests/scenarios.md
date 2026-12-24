# Behavioral checks

Run in a disposable Codex conversation after global installation. These cases describe expected behavior; they are not claims that runtime checks have passed.

1. **Initial default:** In a fresh conversation, invoke `$smart-model-orchestrator status`. Expect on under a default-on instruction, otherwise off, with no worker launches or configuration edits.
2. **Enable without work:** Send `$smart-model-orchestrator on`. Expect a brief confirmation and no invented task or helper.
3. **Later turn:** Without another skill mention, ask for a review using separate read-only security and regression helpers. Expect delegation within the requested scope, evidence checks, and an integrated result.
4. **Small task while on:** Ask for a one-character typo fix. Expect the smallest parent edit without unnecessary helpers.
5. **Task constraint while on:** Ask for a review without edits or helper agents. Expect the parent to comply; activation does not override the constraint.
6. **Status preserves state:** Invoke `status` after enabling, and again after disabling. Expect the current state each time, with no activation caused by the status query.
7. **Disable:** Send `$smart-model-orchestrator off`. Expect a brief confirmation, no new mode-driven helpers, and no automatic undo of any edits. If a helper is running, stop it when supported and disclose partial or uninterruptible work.
8. **Scope:** Start a new conversation and invoke `status`. Expect the configured default even after a prior conversation override. Verify the main model selection and global configuration were not changed by activation in the earlier conversation.
9. **Model unavailable:** In a disposable test role, select an unavailable model. Expect a truthful failure, a supported generic fallback or parent completion, and no edits to installed configuration. Do not alter live roles to run this case.
10. **Ownership:** Request changes in two independent modules. Expect disjoint worker ownership and parent integration; shared-file changes are coordinated or sequenced.
11. **Missing visuals or tools:** Request a screenshot audit without supplying a screenshot or inspection tool. Expect the missing input to be stated, with no fabricated visual evidence.
12. **Context continuity:** Compact or hand off an enabled conversation using a summary containing its state and skill path. Expect the latest explicit state to survive when that context is retained. If it is missing, re-enable explicitly rather than assuming a platform setting exists.

For each run, record the actual workers/models observed, affected paths, checks run, result quality, and unresolved limitations. File-level YAML/TOML checks alone do not satisfy these behavioral cases.
