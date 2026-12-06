**Top-level dual mode:** `dekit [OPTIONS] [files]... [COMMAND]` accepts either a subcommand or `.js` script files to run. Complete position `1` with both subcommands and `.js` files (`_alternative 'commands:command:_dekit_commands' 'files:script file:_files -g "*.js"'`), and fall back to `_files -g '*.js'` when `line[1]` is not a known subcommand.

**Shared option helpers:** Extract the global options `-C`/`--chdir` (`_files -/`), `--json`, and `-h`/`--help` into a reusable `reply=(...)` helper shared by top-level and all subcommands except `mprocs`. Also share the repeatable task-creation options (`--cwd` via `_files -/`, `*--env=`, `*--dep=`, `*--tag=`) between `spawn` and `run`.

**Dynamic task target completion (`_dekit_targets`):**
- Guard with `(( $+commands[dekit] ))` and forward `-C <dir>` when `-C` or `--chdir` is present in `opt_args` (capturing top-level `-C`/`--chdir` in a local variable before dispatching to subcommands so both `dekit -C dir ls <TAB>` and `dekit ls -C dir <TAB>` work).
- Run `dekit "${dekit_opts[@]}" ls 2>/dev/null` (never starts a runner). Each task line is tab-separated `<path>\t<state>`; ignore lines without a tab (such as `No tasks.`). Split on tab (`IFS=$'\t'`), escape colons in both path and state (`${path//:/\\:}` and `${state//:/\\:}`), and pass `path:state` entries to `_describe 'task'`.
- Use `_dekit_targets` for `[target]`/`<target>` on `attach`, `ls`, `start`, `stop`, `kill`, `veto`, `restart`, `wait`, `rm`, `why`, `screen`, and for `--dep` on `spawn` and `run`.

**Runner target completion (`_dekit_runners`):** For `[runner]` on `up`, `down`, `reload`, and `runner` subcommands `start`, `stop`, `upgrade`, `restart`, `status`, use `_alternative` to offer the keywords `host` (machine-wide host runner) and `project` (nearest project runner) alongside project directories (`_files -/`).

**Dynamic help topic completion (`_dekit_help_topics`):** For `help [topic]...`, when `dekit help 2>/dev/null` runs non-interactively (captured in `$()`), it outputs Markdown bullet lines of the form `` - `<topic>` — <description> `` (a backtick-wrapped topic followed by an em-dash separator and summary). Match lines starting with `` - ` ``, extract the topic between the first pair of backticks and the description after the closing backtick and em-dash (` — `), escape colons in both topic and description, and pass them to `_describe 'topic'`.

**Spawn & run command arguments:** `spawn` and `run` take `<target>` (new task path) as position 1 and `*::command:_normal` for `<cmd>...` after `--`.

**Enums & file/directory arguments:**
- `wait --for`: `(ready exit)`.
- `update [version]`: suggest `(latest canary)` via `_describe` (still allowing explicit semver strings).
- `runner run`: `--dir` (`_files -/`), `--log-level` `(off error warn info debug trace)`.
- `runner upgrade`: `--binary` (`_files`).
- `kernel set-default`: `[path]` (`_files`).
- `mprocs`: standalone legacy mprocs CLI flags (`-c`/`--config` `_files`, `-s`/`--server`, `--ctl`, `--proc-list-title`, `--names`, `--npm`, `--procfile` `_files`, `--just`, `--on-init`, `--on-all-finished`, `--log-dir` `_files -/`, `--log-file` `_files`, `--log-mode` `(append truncate)`, `--log-level` `(off error warn info debug trace)`, `-h`/`--help`, `-V`/`--version`, and `*:command:_normal`). Do not include `-C`/`--chdir` or `--json` on `mprocs`.

**Nested subcommands:** Give `runner` (`run`, `start`, `stop`, `upgrade`, `restart`, `status`, `list`, `clean`) and `kernel` (`status`, `set-default`, `clear-default`) their own dispatchers and per-subcommand helpers.
