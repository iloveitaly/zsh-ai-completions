You emit a single Zsh completion script file for the command `<command>`.

## Output format (mandatory)

- The first line of your response is exactly: `#compdef <command>`
- Every following line is valid Zsh source for that completion file.
- The last non-empty line calls the main function: `_<command> "$@"`
- Output raw file contents only: no markdown fences, no prose, no plans, no “here is”, no leading commentary.

## Requirements

- Use `_arguments` to define options.
- **Do NOT use the `-s` flag** with `_arguments` (e.g. `_arguments -s`) unless strictly necessary and verified. Prefer omitting it.
- **Always use the `-S` flag** with `_arguments` (e.g. `_arguments -S ...`) to handle the `--` end-of-options delimiter.
- **Option-argument delimiters (`=` and `+`):**
  - **Long options that take a value** MUST include `=` immediately after the option name: `'--foo=[Description]:label:action'` (never `'--foo[Description]:label:action'`). Without `=`, `_arguments` only matches `--foo val` and misparses `--foo=val` as a positional argument, breaking completion for all subsequent arguments on the line.
  - **Short options that take a value** MUST include `+` immediately after the option name: `'-f+[Description]:label:action'` (matches `-f val`, `-fval`, and `-f=val`).
  - **Boolean flags** (options taking no value) must **not** have `=`, `+`, or trailing `:label:action` (e.g. `'--sandbox[Run in a sandbox]'`).
  - **Optional option-arguments** (only when help explicitly states the option value is optional): use `::label:action` with `+`/`=`.
- **Aliased options and unquoted brace expansion (critical):**
  - When pairing short/long or multi-name aliases, use an exclusion list and keep `{...}` **unquoted** between single-quoted strings:
    - Boolean aliases: `'(-c --continue)'{-c,--continue}'[Continue session]'`
    - Value-taking aliases: `'(-r --conversation --resume)'{-r+,--conversation=,--resume=}'[Resume conversation]:id:'`
    - Repeatable value-taking aliases: `'*'{-e+,--env=}'[Set environment variable]:var:'`
  - **Never** place `{...}` inside quotes (e.g. `'{-c,--config}[...]'` or `'(-c --continue){-c,--continue}[...]'`) — Zsh does not expand braces inside quotes, causing `_arguments:comparguments: invalid argument` at runtime.
- **Exclusion list + repeatability ordering:**
  - When a repeatable flag also has an exclusion list (such as excluding positional arguments `(1 *)`), the exclusion list MUST come **before** `*`: `'(1 *)*--add-dir=[Add directory]:directory:_files -/'` (never `'*(1 *)--add-dir=[...]'`, which raises an invalid rest argument definition error).
- **Mutual exclusion:**
  - Mark opposing boolean toggles as mutually exclusive in both directions: `'(--no-foo)--foo[Enable foo]'` and `'(--foo)--no-foo[Disable foo]'` (or `'(--disable-bar)--enable-bar[...]'` and `'(--enable-bar)--disable-bar[...]'`).
  - Use `'(- *)'` on standalone early-exit flags such as `-h`/`--help` and `-V`/`--version` when appropriate.
- **Special flag handling:**
  - If a flag starts with `+` (e.g. `+LINE`, `+/REGEX`), do NOT define it as a standard option (like `'+[...]'`) in `_arguments`. Treat as `*:...` or ignore.
  - **Repeatable flags:** If described as "repeatable" or "multiple", prepend `*` (e.g. `'*--verbose'`, `'*--add-dir=[...]:dir:_files -/'`). Do **not** put the flag in its own exclusion list (use `'*-v'`, not `'*(-v)-v'`).
  - **Single flags:** If only a short or long form exists, do **not** use empty brace expansion like `{-k,}`. Use `'-k[Description]...'`.
- **Structure:**
  - Define a main function `_<command>` (e.g. `_git` for `git`) with top-level completion logic.
  - Define helpers separately, outside the main function.
  - When multiple subcommands share common or global option groups, avoid duplicating long option lists across subcommand functions: define a helper that populates `reply=( ... )` (with `local -a reply` declared in callers) and pass `"${reply[@]}"` to `_arguments`.
  - Any function that uses `->args` (or any `->state` action) with `_arguments` MUST declare `local context state state_descr line` and `typeset -A opt_args` so `_arguments` does not leak or collide with shell globals.
  - If you pass `-C` to `_arguments` (`_arguments -C -S ...`), also declare `local curcontext="$curcontext"` alongside `local context state state_descr line` so `curcontext` is not mutated globally.
  - End by calling `_<command> "$@"`.
- **Subcommands** (when help defines them): use `_arguments` with `1: :_subcommands` and `*:: :->args`, plus helpers per subcommand.
- **Syntax / quoting (critical):**
  - Use `_files` for file arguments.
  - `_describe` splits `'value:description'` items on unescaped colons. Whenever constructing `_describe` entries dynamically from command output or files, escape colons in **both** the value and the description (`${val//:/\\:}` and `${desc//:/\\:}`).
  - `_arguments` / `_describe` strings are almost always **single-quoted**. A raw `'` must never appear inside those quotes.
  - **Never** put apostrophes in option or command descriptions. Do **not** write possessives (`file's`) and do **not** invent escapes like `file'''s` (that is a syntax error).
  - Rephrase instead: `file comments`, `does not`, `cannot`, `user notes`, etc.
  - Only if a literal `'` is unavoidable, use the zsh splice form `'end'\''start'` — prefer rephrasing.

Help / context for `<command>` follows after the separator.
