**Top-level session flags vs subcommands:** `agy` either starts/resumes a CLI session with top-level flags (`agy [flags]`) or runs a standalone subcommand (`agy <subcommand> [args]`). Include `1 *` in the exclusion list of every top-level session flag (for example `'(1 * -c --continue)'{-c,--continue}'[...]'`, `'(1 * -r --conversation --resume)'{-r+,--conversation=,--resume=}'[...]'`, `'(1 *)--model=[...]'`, `'(1 *)*--add-dir=[...]'`) so that once any top-level session flag is present on the command line (such as `agy --conversation=<id> <TAB>`), Zsh completes remaining top-level flags even on a bare `<TAB>` instead of offering standalone subcommands.

**Aliased top-level flags:** Group mutually exclusive aliases: `-c`/`--continue` (boolean), `-r`/`--conversation`/`--resume` (conversation ID), `-i`/`--prompt-interactive` (prompt), and `-p`/`--print`/`--prompt` (prompt). Do not invent a `-m` short flag — neither `--model` nor `--mode` has a short alias.

**Dynamic values:**
- `--model` (top-level): parse `agy models 2>/dev/null` where each stdout line is `<model_id>\t<Display Name>` (tab-separated). Split each line on tab (`IFS=$'\t'`), escape colons in the display name (`${desc//:/\\:}`), and pass `id:description` entries to `_describe 'model'`.
- `--agent` (top-level and `acp --agent`): parse `agy agents 2>/dev/null` (one agent per line when non-empty) via `_describe 'agent'`.
- `-r` / `--conversation` / `--resume` (top-level) and `[id...]` positional arguments of `conversations clean` and `conversations compact`: parse `agy conversations list --sort age --limit 0 2>/dev/null`, matching lines starting with a 36-character UUID (`^[0-9a-f-]{36}[[:space:]]`), extracting field 1 as the UUID and fields 7 onward as the title (escaping `:` in titles), reversing the array (`${(Oa)...}`) so the most recent conversations appear first, and passing `-V` to `_describe` (`_describe -V 'conversation' ...`).
- `mcp remove`, `mcp enable`, and `mcp disable` `<name>` argument: parse server names dynamically from the first whitespace-delimited column of `agy mcp list 2>/dev/null` (skipping the `NAME` header, blank lines, and `No ` status lines).

**Enums from help:** `--effort` is `(low medium high xhigh max)`. `--mode` is `(accept-edits auto plan)`. `--input-format` is `(text stream-json)`. `--output-format` (top-level and `usage`) is `(text json stream-json)`. `conversations list --sort` is `(size age)`. `mcp add` `-t`/`--type` is `(stdio http)`. `plugin import` source is `(gemini claude)`.

**File & directory arguments:** `--add-dir` (repeatable, top-level and `acp`), `install --dir`, `acp --app-data-dir`, and `acp --gemini-dir` complete directories (`_files -/`). `--log-file` (top-level and `acp`), `--json-schema`, and `--settings` complete files (`_files`).

**Aliases:** `agents` is an alias of `agent`; `plugins` is an alias of `plugin`. Share the same completion helpers.

**Nested subcommands & helpers:** Give each nested subcommand tree its own helper:
- `conversations`: `list`, `clean`, `compact` (with their flags, including `-y`/`--yes` on `clean` and `compact`, and dynamic conversation ID completion on `clean` and `compact`).
- `mcp`: `add` (with repeatable `-e`/`--env`, repeatable `-H`/`--header`, `-t`/`--type`), `remove`, `list`, `enable`, `disable`.
- `plugin`/`plugins`: `list` (`--json`), `import` (`(gemini claude)`), `install` (`_files`), `uninstall`, `enable`, `disable`, `validate` (`--strict`, `--json`, `_files`), `link`, `help`.
- `remote-control`: `start` (`--name`, `--session`), `status`, `stop`.
- `acp`: include only the public hyphenated flags (`--add-dir`, `--agent`, `--app-data-dir`, `--dangerously-skip-permissions`, `--disable-telemetry`, `--gemini-dir`, `-h`/`--help`, `--ide-mcp-port`, `--include-default-customizations`, `--log-file`, `--login`, `--process-per-session`, `--sandbox`, `--stdio`) and omit internal or deprecated underscore flags (`--*_*`, `--worker`).
