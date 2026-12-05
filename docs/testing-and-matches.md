# Testing, SPRT and matches

## Tests

Move generation correctness is verified by perft tests against known node counts:

```bash
go test ./engine/ -run TestPerft -v               # all perft positions, capped at depth 5 (~12s); node counts >= 1e9 removed
go test ./engine/ -run TestPerft -short -v        # same depth-5 cap (short no longer differs)
go test ./engine/ -run TestPerft/002 -v           # single position by 1-based index (002 = second position)
go test ./engine/ -run TestPerftExtra -short -v  # verify incremental Zobrist hash vs recomputed hash at every node
go test ./engine/ -run TestSearch -short -v       # run search on every EPD position to depth 9
go test ./engine/ -run TestBratkoKopec -v         # 24 Bratko-Kopec positions at depth 8; search quality regression
go test ./engine/ -run TestSEE -v                 # 24 SEE unit cases + TestSEECrossCheck (fast == make-move reference over ~1M captures)
go test ./engine/ -run TestNNUEReference -v       # NNUE int16 EvaluateExact vs 250-FEN C++ reference (gate: 0 cp)
go test ./engine/ -run TestNNUEInt8 -v            # search's int8 eval within 40 cp of int16 ref (also scalar==SIMD)
go test ./engine/ -run TestNNUEIncremental -v     # lazy accumulator == full refresh, bit-identical
go test ./engine/ -run 'TestOpeningBook|TestShippedBookProvenance' -v  # book '?' handling, and the embedded book's provenance
go test ./engine/ -run 'TestArmDeadline|TestTimeControl' -v  # chess-clock deadline / defaults
make test-uci                                     # UCI protocol as a process: handshake, seldepth, searchmoves, currmove, bench determinism + the golden signature
make race                                         # concurrency tests (Lazy SMP, ponder clock) under the race detector
go test ./engine/ -bench BenchmarkNNUE -benchmem   # NNUE evaluate/refresh/update micro-benchmarks
go test ./engine/ -bench BenchmarkPerft7 -benchtime=10s
```

Run these with `GOEXPERIMENT=simd` (or via `make test`) so the SIMD kernels are exercised. `make check` is the full gate, and it is exactly `test` (the whole suite) plus `race`. The focused targets — perft, SEE, Bratko-Kopec, the NNUE gates, the opening book, Lazy SMP, chess-clock timing, the UCI protocol test — are deliberately **not** prerequisites: each is a strict subset of `test` with verbose output, and as prerequisites of a `make -j` build they meant ten concurrent `go test` processes fighting over the runner's cores. They remain standalone for diagnosing one invariant. `test` covers the UCI protocol test, whose `TestUCIBenchDeterminism` also asserts the **golden bench signature** (`benchGoldenNodes` = 5,617,906, the shipped v20 net at the default shape; it was 6,601,454 with the v12 net at v12's shape): bump that constant only for a deliberate, SPRT-gated engine change, never to quieten the test. The dependency on `test` is load-bearing: the focused targets are a union of `-run` regexes, so on their own they **silently skip** anything they do not match, and two load-bearing gates were being skipped that way — `TestNnueBoardLayout` (the hard contract guarding the unsafe `position`→`nnue.Board` reinterpret) and `TestOutputDotInt8Asm` (the AVX2/NEON dot bit-identity gate), because `-run TestNNUE` is case-sensitive and matches neither. Never gate solely on a `-run` regex union. CI additionally runs **golangci-lint** (see [.golangci.yml](../.golangci.yml) — a deliberately conservative set; any lint fix touching engine code must be re-gated by `bench` == 5,617,906) and a **scalar-fallback job** that builds with `GOEXPERIMENT` cleared and asserts the same golden bench, which is what makes "the three kernel variants are bit-identical" a tested invariant rather than a claim. Always run `TestPerft` and `TestSearch` together when verifying engine changes. `TestBratkoKopec` is the search quality gate; it runs with **NNUE enabled** and its accepted move set was generated from multiple NNUE runs at depths 7–8 (regenerate with `GEN_BK=1 go test -run TestGenerateBratkoKopecNNUE` after swapping the embedded net — the committed set belongs to the shipped v20 net and was regenerated for it). `TestNNUEReference` (int16 exact-eval correctness), `TestNNUEInt8` (the search's int8 eval vs the int16 reference, and scalar == SIMD), and `TestNNUEIncremental` (lazy accumulator correctness) are the NNUE gates — all must stay green after any accumulator or kernel change.

Perft (move generation only) runs at ~200 Mnps single-threaded (start position) and is **core-count-independent** now that move generation is allocation-free (the stack `moveList`, in `docs/architecture.md`). It previously ran ~145 Mnps single-threaded and collapsed to ~45 Mnps under a multi-core `go test` (e.g. `make check`), because the per-node slice allocation made move-gen GC-bound and Go's concurrent collector then contended for memory bandwidth across cores — the allocation-free `moveList` fixed both. The NNUE eval used in real search is slower per node but far stronger (when first ported: SPRT +572 Elo vs the engine's former handcrafted eval at fixed depth, since removed). The C++ engine reaches ~540 Mnps on the same machine, so the raw move-gen gap is now ~2.7× (down from ~3.7× before this change); the gap is compiler codegen (inlining, bounds checks), not algorithmic — the C++ engine's PEXT sliding attacks measured little-to-no gain over magic bitboards in its own testing. Perft benchmarks are the primary tool for tracking move-generation performance regressions. In real NNUE search the Go↔C++ speed gap is far smaller than the raw move-gen gap, because search nps is dominated by evaluation (where the SIMD kernels are close to the C++ hot path): over the 24 Bratko-Kopec positions at depth 10, single-threaded with bit-identical trees, the Go engine runs ~1.06 Mnps against the C++ engine's ~1.77 Mnps — **~1.66× slower** (measured by interleaving the two engines per position across several rounds; stable 1.58–1.74). Those figures are the amd64 Linux machine. On **arm64 (Apple Silicon)**, after the NEON kernels (`docs/architecture.md`, "NNUE evaluation"), the gap is essentially **closed**: the 16-position `bench` (identical 7,007,401-node trees — the pre-butterfly signature — interleaved same-thermal-state) runs the Go engine at **~1.14 Mnps vs C++ ~1.15–1.19 Mnps — ~0.98× (parity, within 2–3%)**, up from ~190k nps (6.0× gain) when arm64 was fully scalar.

## SPRT self-play harness

`tools/sprt.sh <candidate-bin> <baseline-bin> [rounds]` runs a fastchess binary-vs-binary SPRT (single-core engines via `GOMAXPROCS=1`, fixed depth via `DEPTH=`, openings from the set pinned in `tools/openings.pin`: Pawnstar's `nnue/openings.epd` at one commit, fetched and SHA-256-verified by `tools/fetch-openings.sh`, with its `#` header stripped for fastchess). Snapshot a baseline with `make baseline`. Every eval or search change that could affect strength is gated this way — run it in the background, they are long. The method (choosing the hypothesis, pinning `Threads`, `Hash` and `OwnBook` on both engines, progress reports, the node probe, the harness traps) is in the `reckless-chess-engines` skill. The NNUE port itself passed [0, 10] with LLR 2.96 (146W/3L/5D over 154 games).

## Running a match on hosted runners

`.github/workflows/match.yml` plays a candidate against a baseline on GitHub-hosted `ubuntu-24.04` runners, so a match
needs no private-runner time. It is manual only (`workflow_dispatch`) and a **caller** of the organisation's
shared workflow, `reckless-technology/pawnstar/.github/workflows/match-core.yml`, which does fastchess, the plan, the
chunk matrix and the pool; its guide is `docs/match-core.md` in that repository, at the commit the `uses:` line names
(a full SHA, never a branch: the core checks its tools out at the commit it was called at). Run it:

```bash
gh workflow run match.yml -f candidate_ref=main -f games=400 -f chunks=4 -f depth=8     # a short fixed-depth match
gh workflow run match.yml -f candidate_ref=my-branch -f time_control=8+0.08              # 4000 games over 20 chunks
```

Inputs: `candidate_ref` (default `main`), `baseline_ref` (default the newest `vMAJOR.MINOR.PATCH` tag), `time_control`
or `depth`, `baseline_time_control` (time odds), `games`, `chunks`, `concurrency`, `hash_mb`, `first_opening`. Both refs
are resolved to commits once, built with `make build` (so `GOEXPERIMENT=simd` and the git-derived version, as a release),
and handed to the core as one artifact with a `manifest.json`: the two binaries, the pinned opening set and each side's
options (`Threads=1` from the core, `GOMAXPROCS=1` in the environment as `tools/sprt.sh` has it, `OwnBook=false`,
`EvalFile=<embedded>`, since this port compares binaries and each carries its net). The pooled result, with the
opening-corrected Elo and a 95 % bar, is in the run's job summary. **Mind the shared budget**: the organisation's public
repositories share about 60 hosted jobs and the core runs up to 40 chunks at once, so a smoke test wants `chunks=4`. A
hosted CPU model is not fixed, so a time-control match is fair within a chunk and only approximately comparable between
runs; a fixed-depth match is deterministic. There is no `-sprt` here: a sequential test cannot be split across chunks, so
a serial SPRT is still `tools/sprt.sh`. Dispatching needs the file on `main`; a change to the workflow is tested with
`gh workflow run match.yml --ref <branch>`.

## Playing test games

`game.py` (in the sibling Rust repo) orchestrates a UCI game between pawnstar-go and pawnstar-rs, building both engines automatically. Time control and colours are configured at the top of the file.
