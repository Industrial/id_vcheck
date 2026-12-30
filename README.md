# id_vcheck

`vcheck`: diagnostics after each edit, without a language server. It runs the
checker each changed file already has, keeps only what is on lines that changed
and was not there in the previous run, and prints one `path:line: text` line per
diagnostic, at most 20. Made for an agent to read after every edit.

## Use

```sh
vcheck                     # every file changed vs HEAD (and untracked ones)
vcheck src/a.rs b.nix      # these files
vcheck --all src/a.rs      # every diagnostic in them, seen before or not, any line
vcheck hook post-tool-use  # Claude Code PostToolUse hook (JSON on stdin)
```

Exit status: 0 nothing new, 1 new diagnostics, 2 a bad command line.

```text
src/main.rs:3: warning: unused variable: `x` [unused_variables]
run.sh:2: note: Double quote to prevent globbing and word splitting. [SC2086]
default.nix:2: error: syntax error, unexpected end of file
```

| Files | Checker |
|-------|---------|
| `*.rs` | `cargo check --message-format=json --all-targets` in the owning crate (incremental) |
| `*.vlt` in a crate | `voltaic cargo-check --json --all-targets`: Rust and Voltaic in one run, mapped onto `.vlt` lines |
| `*.vlt` outside a crate | `voltaic check --json` |
| `*.nix` | `nix-instantiate --parse`, then `statix` and `deadnix` |
| `*.sh`, `*.bash` | `shellcheck -f gcc` |
| `*.py` | `ruff check` |

- Each checker runs under `systemd-run --user --scope -p MemoryMax=4G -p MemorySwapMax=0`,
  four at a time. A checker that is not installed is said once per repository, not an error.
- Only lines from `git diff -U0 HEAD` count, and every line of an untracked file. A Nix
  parse error counts wherever the parser stopped. Outside a repository every line counts.
- "New" means not in the previous run of that file; a diagnostic is known by its file and
  text, so an edit above it does not bring it back. State: `$XDG_STATE_HOME/vcheck/`.

## The hook

```json
{"hooks": {"PostToolUse": [{"matcher": "Edit|Write|MultiEdit|mcp__vedit__.*",
  "hooks": [{"type": "command", "command": "vcheck hook post-tool-use", "timeout": 15}]}]}}
```

The hook starts `vcheck --report-to DIR FILES` on its own and waits for it up to
`VCHECK_BUDGET_MS` (default 8000). If it ends in time, its report is the hook's
`additionalContext`; if not, the context says `vcheck: still checking FILE`, and the
report comes with the next edit's hook. Nothing new: no output at all.

With Nix: `nix run github:Industrial/id_vcheck`. With cargo: `cargo install id_vcheck`.

## Development

```sh
devenv shell -- check       # fmt, clippy -D warnings, tests, cargo package
devenv shell -- check-nix   # alejandra, nix flake check
devenv shell -- coverage    # cargo llvm-cov, then id_vcov check against coverage.toml
devenv test                 # check and check-nix: the CI gate
```

The tests run the binary on a git repository per language made from
`tests/fixtures/`; a test whose checker is not installed checks what it can.

## License

MIT
