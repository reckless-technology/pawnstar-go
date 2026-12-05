# CLAUDE.md

This file guides Claude Code (claude.ai/code) in this repository. It holds what every task here needs; the description
of how the engine works is in `docs/`, and the table below says when to read which part.

**Parent practice.** This repository inherits its working practice from the private `claude-skills` repository, whose
skills are linked into `~/.claude/skills`; where this file differs, it wins here. Skills that apply:
`reckless-working-practice`, `reckless-chess-engines`, `reckless-nnue`, `reckless-releases`.

## What this is

Pawnstar-Go is a UCI chess engine in Go: bitboards, alpha-beta search with Lazy SMP, and NNUE as its only evaluator. It
is a port of the C++ Pawnstar and is **bit-exact with `pawnstar` and `pawnstar-rs`** at fixed depth, single-threaded.

## Build, test, format

Needs Go 1.26.x, not 1.27 or later (the amd64 SIMD kernels use `simd/archsimd`, whose API 1.27 changed). The `Makefile`
sets `GOEXPERIMENT=simd`; a plain `go build` compiles but takes the scalar fallback. Set up a machine with
`tools/setup-dev.sh` (Linux, macOS) or `tools/setup-dev.ps1` (Windows); on Windows run `mingw32-make` from Git Bash.

```bash
make build        # -> ./pawnstar-go (versioned from git; a plain go build reports 0.0.0)
make test         # the whole suite with SIMD on, including the UCI process test and the golden bench
make race         # concurrency tests under the race detector
make check        # the full gate: test plus race
make cover        # coverage -> coverage.out; fails under COVER_MIN (90 %), as CI's coverage job does
make baseline     # snapshot the binary as ./pawnstar-go-baseline for an SPRT
tools/sprt.sh <candidate-bin> <baseline-bin> [rounds]    # fastchess SPRT, single-core engines
```

Format Go with `make fmt` (`go fmt`); lint is golangci-lint (`.golangci.yml`, deliberately conservative).

## Rules of this repository

- **A search, ordering or evaluation change here is owed to `pawnstar` and `pawnstar-rs` too.** The bench node count is
  the check: all three give the identical signature at fixed depth, single-threaded, at equal `Hash`. The rules are in
  the [chess-engines skill](~/.claude/skills/reckless-chess-engines/SKILL.md), "The three pawnstar ports are
  bit-exact"; the golden here is `benchGoldenNodes` in `engine/uci_test.go`, asserted by `TestUCIBenchDeterminism`
  (5,617,906 at the shipped net and default shape). **Bump it only for a deliberate, SPRT-gated change, never to
  quieten the test**, and a lint fix that touches engine code is re-gated by it.
- **Verify with the whole suite, never a `-run` regex union.** The focused `make` targets are deliberately not
  prerequisites of `check`: each is a subset of `test`, and on their own they silently skip what they do not match
  (two load-bearing gates were skipped that way). Run `TestPerft` and `TestSearch` together when verifying engine
  changes.
- **The three NNUE kernel variants are bit-identical** (amd64+simd, arm64 NEON, scalar fallback), and CI's
  scalar-fallback job asserts the golden bench with `GOEXPERIMENT` cleared. After any accumulator or kernel change the
  NNUE gates (`TestNNUEReference`, `TestNNUEInt8`, `TestNNUEIncremental`) must stay green. NNUE format and shape rules
  are in the [nnue skill](~/.claude/skills/reckless-nnue/SKILL.md).
- **Every change that could affect strength is gated by an SPRT** with the right hypothesis, `Threads`, `Hash` and
  `OwnBook` pinned on both engines: the [chess-engines skill](~/.claude/skills/reckless-chess-engines/SKILL.md),
  "Running an SPRT".
- **A new feature brings its tests**: coverage stands near 99 % against a 90 % gate; do not spend the margin.
- **Direct pushes to `main` are allowed here** (a standing permission). That removes the branching ceremony, not the
  verification above. The sibling `pawnstar` repository takes pull requests only: the permission does not carry over.
- **A release publishes no source tarball** (2026-10-30): the repository is public. The version is derived from git
  alone (`tools/version.sh`), and a release is a pushed annotated `vMAJOR.MINOR` tag; see the release doc below and
  [releases skill](~/.claude/skills/reckless-releases/SKILL.md).
- **`move.GoString()` is a debug form, never UCI**; `move.String()` is UCI. `noSquare` equals `a1` (both are
  `square(0)`), so it is only ever a sentinel for en passant and castling.
- **`ucinewgame` clears the transposition table and the eval cache; `position` keeps them**, as in the C++ and Rust
  ports. Tooling that repeats a position with `position` alone sends `setoption name Clear Hash` first. Details and
  the one remaining difference: `docs/architecture.md`, "Known pitfalls".
- **Public repository: nothing private** in files, commits or issues.

## Before you...

| Before you... | Read |
|---|---|
| change move generation, search, ordering, the transposition table, the clock, Lazy SMP or UCI handling | `docs/architecture.md`, the section for that part (search it by heading; the file is 55 KB) |
| touch the NNUE package, a kernel, the net container or the opening book | `docs/architecture.md`, "NNUE evaluation" and "Opening book"; the [nnue skill](~/.claude/skills/reckless-nnue/SKILL.md); `.claude/memory/` |
| run a test, perft, coverage or a benchmark | `docs/testing-and-matches.md`, "Tests" |
| run an SPRT or a match (local or on hosted runners) | `docs/testing-and-matches.md`, then the [chess-engines skill](~/.claude/skills/reckless-chess-engines/SKILL.md) |
| set up a toolchain, change the `Makefile`, or cut a release | `docs/build-and-release.md`; the [releases skill](~/.claude/skills/reckless-releases/SKILL.md) |
| redesign something, or doubt why it is as it is | `.claude/memory/MEMORY.md` (design decisions and rejected approaches) |
