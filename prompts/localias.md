**Dynamic alias completion:** Complete configured alias names dynamically from `localias list 2>/dev/null` (forwarding `-c` / `--configfile` when present in `opt_args` so custom config files are respected). Each output line has the form `<alias> -> <target>`; split on `' -> '`, escape colons (`${...//:/\\:}`) in both `<alias>` and `<target>`, and pass `alias:target` entries to `_describe 'alias'`. Use this helper for `rm` (`remove`, `delete`) `[alias...]` positional arguments and `set` (`add`, `upsert`, `update`, `edit`) first positional argument and `-a`/`--alias`.

**Subcommand aliases & flags:** Share completion helpers across subcommand aliases:
- `list` (`l`, `ls`, `show`)
- `rm` (`remove`, `delete`)
- `set` (`add`, `upsert`, `update`, `edit`): support `-a`/`--alias` (alias), `-p`/`--port` (port), and positional `1:alias:` + `2:port:`
- `help` (`h`)

Share the global `-c`/`--configfile` (`_files`) option across subcommands via a common `reply=(...)` helper.
