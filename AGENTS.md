# Cat198x

> Read [`PRINCIPLES.md`](PRINCIPLES.md) first. [`MANIFESTO.md`](MANIFESTO.md) is why the project exists.

The binary-asset cataloguing tool for the 198x family — inventory, DAT
verification, deduplication, and safe reorganisation of ROM/disk/test-suite
collections. See the 198x family's shared project context (private; not part of this repository) for family-wide context and
cross-project rules, [`../AGENTS.md`](../AGENTS.md) for the `cat198x`
org-container layout, and
the 198x family's decision *The 198x projects are siblings, not parent and child*
(private; not part of this repository) for sibling-project boundaries.

## What this is

A single-binary CLI that answers "what ROMs do I have, what am I missing, and
how do I tidy this safely?" It scans directories, identifies every file by
content hash, matches against [DAT](https://www.logiqx.com) reference databases,
and reorganises collections through a reviewable **plan → apply → rollback**
cycle. It manages the *binary* side of the 198x family's asset library (private; not
part of this repository); the prose reference layer (the project's private reference library, which is never cited by path; cite the published source by name (title, publisher or author, year, page or section)) is a separate concern.

User-facing overview is in [`README.md`](README.md); the data model and on-disk
layout are in [`SPECIFICATION.md`](SPECIFICATION.md).

## Existing-code stance

Read
the 198x family's decision *Cat198x is an active fifth sibling — the asset-cataloguing tool, rescued from Romshelf*
(private; not part of this repository)
before proposing structural change: the binding stance is to improve correctness
and trust as small tested commits, not reimplement the tool. Preserve the
current data-integrity guarantees: transactional writes, verify-before-delete,
full-hash quarantine, and headerless matching.

## Safety model (load-bearing)

The whole tool is built so a wrong command costs time, never data. Preserve
these invariants when touching `plan/` or `cli/apply`:

- **Plan before apply.** `plan` writes an explicit operation list; `apply` is the
  only command that mutates ROM files. `apply --dry-run` performs nothing.
- **The execution engine lives in the library.** `plan::executor` holds the
  verified file operations (copy/move/repack/extract/rollback + disk-space
  check) with no CLI or progress concerns, so other 198x tools (Studio198x) can
  drive the same audited primitives. The `apply` CLI calls into it.
- **Verify-before-delete + fsync.** A move copies, hash-verifies the destination,
  flushes it to disk, and only then removes the source. Cross-device rollback
  re-verifies too. Never reorder these.
- **Quarantine, not delete.** Files that don't belong move to a content-hash-named
  quarantine store, reversible via the operation log.

## Code layout

Single crate today (a workspace root, so it can split later — see
[`decisions/skeleton-lint-adaptations.md`](decisions/skeleton-lint-adaptations.md)).

- [`src/cli/`](src/cli) — one module per subcommand (`init`, `dat`, `source`,
  `scan`, `status`, `plan`, `apply`, `quarantine`, `torrent`, `export`,
  `doctor`, `update`, …). Orchestration + output only.
- [`src/db/`](src/db) — rusqlite layer (collections, dats, files, config,
  quarantine, schema). All state is in `db.sqlite`; the SQL is authoritative.
- [`src/dat/`](src/dat) — Logiqx / clrmamepro DAT parsing (streaming, for
  50 MB+ MAME DATs).
- [`src/scanner/`](src/scanner) — content hashing (SHA-1/MD5/CRC32), header
  detection (iNES/SMC/A78/LNX), archive entry hashing (ZIP + 7z).
- [`src/plan/`](src/plan) — the reorganisation model: `generator` (build a plan),
  `types`, `log` (rollback journal), and `executor` (the file-op engine).
- [`src/archive/`](src/archive) — ZIP / TorrentZIP writers.
- [`src/filter/`](src/filter) — 1G1R-style preference filtering.
- `src/util.rs` — shared helpers (`hex_upper`/`hex_lower`, `verify_sha1`,
  path/byte formatting).

## Quality discipline

This crate is on the 198x standard skeleton (the 198x family's decision *198x standard project skeleton*, private; not part of this repository):
toolchain pinned in `rust-toolchain.toml`, `[workspace.lints]` with
`unsafe_code = "forbid"` and `unwrap_used`/`dbg_macro` denied, the build-time
`[profile.dev]` levers, and the fmt/clippy/coverage/build CI gates. Before
pushing, the local equivalent is `cargo fmt --all --check`, `cargo clippy
--workspace --all-targets -- -D warnings`, and `./scripts/coverage.sh`.

Two rescue-specific reconciliations are recorded in
[`decisions/skeleton-lint-adaptations.md`](decisions/skeleton-lint-adaptations.md)
and are binding:

- **No `unsafe` in our code.** `unsafe_code = "forbid"` is enforced crate-wide;
  disk-space queries go through the `fs4` crate, not raw FFI. Wrap any future
  syscall need in a vetted crate — don't relax to `deny` + `#[allow]`.
- **`unwrap`/`expect`/`dbg` are allowed in tests only** (`clippy.toml`).
  Production code uses `expect` with a documented invariant, never bare
  `unwrap`.

## Commit and PR titles

Commit subjects and **pull request titles** carry a
[Conventional Commits](https://www.conventionalcommits.org) prefix, because
release-plz computes the version bump and drafts the CHANGELOG from them:

- `feat:` — new user-facing capability, filed under *Added*.
- `fix:` — bug fix, filed under *Fixed*.
- `perf:` / `revert:` — filed under *Performance* / *Reverted*.
- `docs:`, `test:`, `chore:`, `ci:`, `build:`, `refactor:`, `style:` — kept out
  of the CHANGELOG entirely (`release-plz.toml`). They are most of the commits
  here and would bury the few a reader is deciding an upgrade on.

Work lands through pull requests, rebase-merged, so release-plz sees every
commit subject: each one needs the prefix, and so does the title;
`.github/workflows/pr-title.yml` fails a pull request without one.

The generated entry is a draft, not the release notes. Rewrite it on the release
branch immediately before merging — release-plz regenerates it on every push to
`main`, so an early edit is discarded. The family rule
is the 198x family's decision *how a published crate lands work and describes a release* (private; not part of this repository),
which also covers the below-1.0 version-bump trap.

## Where things live

- [`decisions/`](decisions) — Cat198x-only decisions (rescue scope nuances,
  skeleton adaptations). Cross-project decisions live in
  the 198x family's decisions (private; not part of this repository); read those in scope before changes that
  touch more than this crate.
- `scripts/` — coverage runner + gate. `.github/workflows/` — CI + release.
- Catalogue database at `~/.cat198x/db.sqlite`. Paths are stored **relative to the
  source root** — SQL written against absolute paths silently matches nothing.
- Binaries: `target/release/cat198x`, and the UI at `ui/target/debug/cat198x-ui`.

## Working gotchas

- **The UI crate is outside the workspace.** Build, clippy and test it separately in
  `ui/`. It loads `frontend/` assets at compile time, so a frontend-only change needs a
  rebuild before it shows up.
- **The Time Capsule is a flaky AFP mount.** Long operations — a real apply above all —
  drop partway. Rely on apply's resume and run it again rather than expecting one clean
  pass.
- **"Same tree" in the delete rule means the same registered source.** The library is one
  `preserve` source, so consolidation and `clean-superseded` survivors resolve in-tree;
  nested sources under the library would read as separate trees.
- When refactoring `apply`, verify CLI output is unchanged by diffing
  `apply --dry-run --skip-space-check` old against new.
- It catalogues the 198x family's binary asset library (private); hardware-fact
  prose is in the project's private reference library, which is never cited by path; cite the published source by name (title, publisher or author, year, page or section), per the 198x family's decision *Shared Hardware Reference Canon*
  (private; not part of this repository).
