**Top-level shape:** `muse [OPTIONS] [PROMPT]` or `muse [OPTIONS] <COMMAND>`. The optional `PROMPT` positional is free text (no completion values); a subcommand is never required.

**Enums from help:** `--provider` is `(echo meta local)`. `--preset` is `(native-basic miniswe empty ac_orch openai-apply-patch)`. `--reasoning-effort` (alias `--effort`) is `(none minimal low medium high xhigh max ultra)`. `--approval-mode` is `(untrusted on-request never)`. `--approval-judge` is `(off on)`. `--sandbox-network` is `(restricted enabled proxy-only)`. `--contributor-mode` is `(on off)`. Under `skills`, `--source` is `(all user project built-in plugin)` and `--scope` is `(user project built-in plugin)`; `skills import --from` is `(claude codex)`.

**Optional option-argument:** `-w` / `--worktree` takes an optional value `(off create existing)`; a bare `-w` means `create`. Do not require the value.

**Repeatable:** `-c` / `--config` (`KEY=VALUE`) is repeatable. `exec --image` is repeatable.

**File arguments:** `--image`, `--prompt-file`, and `--output-schema` complete files (`_files`). `--workspace` and `--worktree-existing` complete directories (`_files -/`).

**Nested subcommands:** `skills` (`list inspect enable user-only disable validate install import update uninstall`), `mcp` (`login logout list get add add-json remove`), `plugins` (`install list inspect approve reject enable disable update`, plus `hook test` and `marketplace add list update remove`), `session-message` (`list send`), and `model-profile` (`show`) each take their own nested commands with distinct options. Give each nested command its own helper.
