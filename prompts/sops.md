**Top-level dual mode:** `sops` accepts either `sops [flags] <file>` or `sops <subcommand> [subcommand-flags] <args>`. Complete position `1` with both subcommands and files (`_alternative`), and fall back to `_files` when `line[1]` is not a known subcommand.

**Shared option helpers:** Extract repeated option groups (such as KMS/PGP/age master-key options, key rotation `--add-*`/`--rm-*` options, regex/suffix options, `--input-type`/`--output-type`, `--config`, `--keyservice`, and `--verbose`) into reusable `reply=(...)` helpers rather than repeating them verbatim across `encrypt`, `decrypt`, `rotate`, `edit`, `set`, `unset`, `updatekeys`, and top-level `_sops`.

**Enums & mutual exclusions:** `--input-type` and `--output-type` complete `(json yaml dotenv ini binary)`. Mark mutually exclusive mode flags (`-d`/`--decrypt`, `-e`/`--encrypt`, `-r`/`--rotate`) and `set` value-source flags (`--value-file` vs `--value-stdin`).
