**Subcommands and aliases:**
- Top-level subcommands: `tui`, `pr`, `mr` (alias for `pr`), `review`, `update`. A subcommand is optional at top level (running `tuicr` with options opens the TUI directly).
- Nested subcommands under `tui`: `pr`, `mr` (alias for `pr`). Dispatch both `pr` and `mr` to the same PR helper at both top level and under `tui`.
- Nested subcommands under `review`: `list`, `add`, `comments`, `delete`, `clearc`, `clear`. Give `review` its own dispatcher and per-subcommand helpers.

**Shared option helpers:**
- Top-level `tuicr`, `tui`, `pr`/`mr`, and `tui pr`/`mr` all share the same TUI options (`-r`/`--revisions`, `--theme`, `--appearance`, `-p`/`--path`, `-w`/`--working-tree`, `--file`, `--line`, `-A`/`--all-files`, `--stdout`, `--no-update-check`, `--repo-url`, `--remote`). Extract these into a reusable `reply=(...)` helper (e.g. `_tuicr_tui_options`) rather than duplicating them. Top-level also accepts `-V`/`--version` (with `'(- *)'` alongside `-h`/`--help`).
- Do **not** mark `-p`/`--path`, `--file`, or `-r`/`--revisions` as repeatable (`tuicr` rejects duplicate occurrences).

**Enums and static values:**
- `--appearance`: `(light dark system)`
- `review add --side`: `(old new)`
- `review add --type`: suggest `none` (users may also pass custom configured `comment_types`).

**Themes (`_tuicr_themes`):**
- Complete bundled themes: `dark`, `light`, `ayu-light`, `ayu-mirage`, `onedark`, `github-light`, `github-dark`, `github-dark-colorblind`, `catppuccin-latte`, `catppuccin-frappe`, `catppuccin-macchiato`, `catppuccin-mocha`, `gruvbox-dark`, `gruvbox-light`, `nord-dark`, `nord-light`, `nord-dark-high-contrast`, `nord-light-high-contrast`, `solarized-light`, `solarized-dark`, `tokyo-night-storm`, `tokyo-night-day`, `everforest-dark`, `everforest-light`.
- Also scan local theme files in `${XDG_CONFIG_HOME:-$HOME/.config}/tuicr/themes` (using zsh `(N)` nullglob and `:t:r` to strip extensions) and combine with bundled themes via `_describe 'theme'`.

**Dynamic completions:**
- `--remote` (`_tuicr_remotes`): when `(( $+commands[git] ))`, complete git remotes from `git remote 2>/dev/null`.
- `-r`/`--revisions` (`_tuicr_revisions`): when `(( $+commands[git] ))`, complete git branches, tags, and remote refs from `git for-each-ref --format='%(refname:short)' refs/heads refs/tags refs/remotes 2>/dev/null`.
- `review` `--session` (`_tuicr_sessions`): use `_alternative` to offer both persisted session slugs and `.json` files (`_files -g '*.json'`). To gather slugs, guard with `(( $+commands[tuicr] ))`, pass `--repo` if present in `opt_args` (otherwise omit `--repo`), and parse pretty-printed JSON lines from `tuicr review list` matching `"slug": "..."` in pure zsh (without requiring `jq`). Escape colons in extracted slugs before passing to `_describe`.

**File and directory arguments:**
- `-p`/`--path`, `--file`, and `review add --target-file`: `_files`
- `review * --repo`: `_files -/` (also accepts `owner/repo` or URLs)
- `review add --input`: complete files with `@` prefix (`compset -P '@'` then `_files`) as well as `-` for stdin.
