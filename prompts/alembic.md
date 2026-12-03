**Revision arguments:** Any subcommand/option that takes a revision (or range)—including `upgrade`, `downgrade`, `stamp`, `show`, `edit`, `merge`, `history --rev-range`, and `revision --head` / `--depends-on`—must complete dynamically. Do not hardcode revision ids.

Resolve the `alembic` executable in a shared helper or local variable by preferring `./.venv/bin/alembic` when it exists and is executable (`[[ -x .venv/bin/alembic ]]`), and falling back to `alembic` on `PATH` (`(( $+commands[alembic] ))`). Use that resolved executable for both:

- `<alembic_bin> history 2>/dev/null` (for revisions)
- `<alembic_bin> list_templates 2>/dev/null` (for `init -t`/`--template`)

Parse revision identifiers and descriptions from `history` output into a shared helper (e.g. `_alembic_revisions`), escaping colons (`${...//:/\\:}`) in **both** the revision identifier and its description before passing entries to `_describe`. Always also offer relative tokens: `head`, `heads`, `base`, `current`.
