# Build, versions and releases

## Toolchain

Requires Go 1.26.x - not 1.27 or later: the amd64 NNUE SIMD kernels use the experimental `simd/archsimd` package, gated behind `GOEXPERIMENT=simd`, and 1.27 changed its API (`LoadInt16x16Slice` became `LoadInt16x16`, `StoreSlice` became `Store`, the array forms gained an `Array` suffix), so the code does not compile there. arm64 uses hand-written NEON assembly instead, which needs no experiment. The newest gopls needs Go 1.27 to build, but `go install` fetches that toolchain into the module cache for gopls's own build and leaves the repo's Go at 1.26.
**Setting up a machine.** `tools/setup-dev.ps1` (Windows) and `tools/setup-dev.sh` (Linux, macOS) install what
building, testing, linting and debugging need - Go, the newest 1.26.x (1.27 changed the `simd/archsimd` API the amd64
kernels use), golangci-lint of CI's v2.12 line, gopls and dlv for VS Code's Go extension, and a C compiler for the race
detector (build-essential, Xcode's command-line tools, or on Windows MSYS2's CLANG64 clang, which `go env -w CC` points
cgo at) - plus the git hooks and the recommended VS Code extensions, checking each first, so they are safe to run again;
`-Check` / `--check` only reports. In VS Code they are the `setup environment` and `check environment` tasks. On
Windows, run the Makefile from Git Bash with `mingw32-make`, MSYS2's native make, which the script installs: MSYS2's
own `make` is handed only the PATH when Git Bash starts it, and leaves Go without a temporary folder.

## Make targets and kernels

`make build` names the binary `pawnstar-go_MAJOR_MINOR_BUILD` with `pawnstar-go` beside it, each with `go env GOEXE`'s
suffix (`.exe` on Windows); `pawnstar-go` is a symlink on Linux and macOS and a copy on Windows, and the build deletes
any other versioned binary it finds. `make race` switches cgo on itself (`-race` needs it); its C compiler is go's `CC`,
which on Windows is the MSYS2 clang the setup script records with `go env -w`. `make cover` runs the full suite
instrumented (`-coverpkg=./...`, so a package's tests count for the code they reach in another; the default `set` mode,
since `atomic` slows it far more than it is worth) under a 45-minute timeout, and leaves `coverage.out` (git-ignored)
for `go tool cover -html=coverage.out`. The total is gated at `COVER_MIN` (90 %, a variable in the `Makefile` and the
one place the number is written): under it `make cover` fails, and so does CI's `coverage` job, which runs it. The
gated figure is `./...` whole - the engine, `engine/nnue` and the binary's `main` - since the repository has no Go
developer tool a release does not ship (`tools/` holds shell and PowerShell scripts); test files are never counted.
It stands near 99 %: the UCI dispatcher, the `go` parser, `setoption`, `bench` and `main` itself are driven in process
(`engine/uci_inprocess_test.go`, `main_test.go`), since the subprocess UCI test is invisible to the profile. A new
feature brings its tests with it rather than spending the margin.
The `Makefile` sets `GOEXPERIMENT=simd` for you. Building directly still works — `GOEXPERIMENT=simd go build -o pawnstar-go .` — and a plain `go build` compiles too. The NNUE kernels are build-tag split three ways, all **bit-identical**: **amd64 + `goexperiment.simd`** → archsimd + hand-written AVX2 asm (the Makefile default); **arm64** → hand-written NEON asm (no experiment needed); **anything else** (plain amd64 `go build`, other arches) → scalar fallback. SIMD/NEON is roughly an order of magnitude faster than scalar on the hot paths (int8 output dot ~9.9× on Apple Silicon; accumulator update ~7×).

Run the engine interactively via UCI: `./pawnstar-go`. NNUE is the only evaluator (the embedded net is installed at construction); load an alternative net with the `EvalFile` UCI option.

## Versions and releases

**Versions and releases** (README, "Versions and releases"): the version is `MAJOR.MINOR.BUILD` from git alone - the nearest annotated `vMAJOR.MINOR` tag and the commits since it (`tools/version.sh`), linked in by the `Makefile` as `-X pawnstar-go/engine.version=...`; a plain `go build` reports 0.0.0. Nothing in the tree is edited to release. Pushing a mark (`v1.1`) runs `.github/workflows/release.yml`: built and tested on Linux, Windows and Apple silicon, the Windows binary eSigner-signed (publishing runs only - each signing spends the allowance), the macOS one Developer ID-signed and notarized in a zip, published as `v1.1.0`. `gh workflow run release.yml --ref <branch> -f dry_run=true` proves a change to it without publishing or spending a Windows signing. **A release publishes no source tarball** (removed 2026-10-30, together with `make source-archive` and CI's `pawnstar-go-source` artifact): the repository is public, so the source is a clone or a fork, and the four assets are the three binaries plus `-docs.zip`. The documentation bundle carries `THIRD-PARTY-NOTICES.md` as well as the two markdown documents.
