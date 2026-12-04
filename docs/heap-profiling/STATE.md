# Heap Profiling (#853) — State

Last updated: 2026-12-04

## Branch & commit status

- **Reference branch (`origin/heap-profiling-v2` on `jayakasadev/snmalloc`):**
  - Base: `upstream/main` (`7cf6017`, `snmalloc-rs: add opt-in Allocator API support (#908)`).
  - Squashed from 40 development commits into 6 logical commits (plus this state/data/plan commit):
    1. `a4a83bf` `feat: add stack-walk, lazy metadata, and core primitives for profiling`
    2. `322c46d` `feat(profile): add heap sampling core and secondary sample store`
    3. `47adc74` `feat(stats): add tiered allocator telemetry and runtime config`
    4. `7cce4fa` `feat(profile): wire allocator, secondary chain, and realloc hooks`
    5. `e0525a4` `feat(rust): add profiling C ABI, snmalloc-rs APIs, pprof export, and snmalloc-tools`
    6. `e919034` `build: add CMake, Bazel, PGO, CI workflows, and profiling docs`
  - Pre-squash `HEAD` (`c52fdc8`) had an identical code tree (`bf6aa13`) and is preserved locally at `backup/hp-v2-fix-pre-squash-20261204`.
  - `origin/heap-profiling` (`5a03bce`) is untouched.
- **Incremental upstream PR branches (off `upstream/main` `7cf6017`, pushed to `origin`):**
  - **PR 1 (`pr1-secondary-chain`, `7278470`):** https://github.com/microsoft/snmalloc/pull/911 (Draft, open, mergeable) — 11 files, +483/-10 lines (2 commits: `524cafb` + `7278470` guarding `is_backend_owned()` before `is_owned()` in `detail::secondary_object()` / `secondary_owns()`). Validated locally: `Debug` 92/92 + `Release` 92/92 `ctest`, `clang-format 15.0.7` clean; upstream CI: `GWP-ASan` Debug (x86_64 + arm64) & `Format check` passed (193 pass, 20 pending, 0 fail at handoff).
  - **PR 2 (`pr2-freelist-stackwalker`, `670ab11`):** https://github.com/microsoft/snmalloc/pull/912 (Draft, open, mergeable) — 6 files, +701/-2 lines. Validated locally (`Debug` 92/92 + `Release` 92/92 `ctest`, `clang-format 15.0.7` clean) and **all upstream CI checks green**.
  - **PRs 3–8 & independent tracks:** planned in [`DELIVERY-PLAN.md`](DELIVERY-PLAN.md), ready to cut next.

## Design decision

Benchmarks (10 rounds, Apple M4 Pro, single thread, 32 B objects, 512 KiB sampling) compared four designs against profiling compiled out (52.9 instr/malloc, 43.5 instr/free):

| Mode | Extra instr / malloc | Extra instr / free | p99 (64 ops) | Peak RSS @ 512 KiB | Peak RSS @ 4 KiB |
|---|---:|---:|---:|---:|---:|
| Off + frame pointers | +1.1 ± 0.0 | +1.0 ± 0.0 | 325 ± 56 ns | 15.0 MiB | 15.0 MiB |
| Counter + main heap | +34.1 ± 0.0 | +28.1 ± 0.0 | 450 ± 12 ns | 15.5 MiB | 28.3 MiB |
| Refill + main heap | +3.2 ± 0.1 | +31.1 ± 0.0 | 375 ± 0 ns | 15.5 MiB | 28.3 MiB |
| Counter + side heap | +80.1 ± 0.0 | +1.0 ± 0.0 | 671 ± 207 ns | 15.5 MiB | 63–64 MiB |
| **Refill + side heap** | **+2.3 ± 0.0** | **+4.0 ± 0.0** | **333 ± 0 ns** | **15.5 MiB** | **63–64 MiB** |

- **Chosen design for upstream PRs:** **refill sampling + secondary (side-heap) sample storage**.
- Main-heap (`LazyArrayClientMetaDataProvider`) and countdown modes remain on this reference branch for comparison, and are excluded from the upstream PR stack.

## Validation & review artifacts in this directory

- `data/bench-v3/` — full 10-round benchmark raw logs (`latency.txt`, `criterion.txt`), `summary.md`, `host.txt`, `commit.txt` (`4a19477`; subsequent commits only touched the sampling slow path, teardown, and tests).
- `data/validation-r8/` — full validation outputs at `c52fdc8` (identical code tree to `e919034`):
  - `r8-cmake.out`: 8 Release CMake configs (`off`, `prof`, `refill`, `secondary`, `both`, `stats-basic`, `stats-full`, `stats-full-prof`) 141/141 each + 3 Debug TSan configs (`tsan`, `tsan-both`, `tsan-stats`) 42/42 each, `tsan_warnings=0`.
  - `r8-rust.out`: 22/22 dev + release `snmalloc-rs` feature-matrix runs, `failed=0`, `warnings=0`.
  - `r8-bazel.out`: `bazel test //snmalloc-rs:all` 10/10, `rc=0`.
  - `r8-fmt.out`: whole-tree `clang-format 15.0.7 --dry-run -Werror` `rc=0` (and `cargo fmt --check` clean).
- `data/REVIEW-FINDINGS.md` — automated review loop log (8 rounds, clean at round 8).

## GitHub #853 status

- Comment [`7400003914`](https://github.com/microsoft/snmalloc/issues/853#issuecomment-7400003914) on `microsoft/snmalloc#853` has the updated `4a19477` numbers.
- Upstream Draft PRs opened (independent, based on `microsoft/snmalloc:main`):
  - **PR 1:** https://github.com/microsoft/snmalloc/pull/911 (`jayakasadev:pr1-secondary-chain`, `7278470`)
  - **PR 2:** https://github.com/microsoft/snmalloc/pull/912 (`jayakasadev:pr2-freelist-stackwalker`, `670ab11`)
- PR #912 CI is 100% green; PR #911 GWP-ASan Debug CI fix (`7278470`) is pushed and passing GWP-ASan Debug (193 pass, 20 pending, 0 fail at handoff). Next up: confirm PR #911 CI finishes green, decide whether to mark #911/#912 Ready for review, then cut PR 3 (`pr3-profile-core`), PR 4 (`pr4-profile-secondary-store`), and PR 5 (`pr5-profile-allocator-hooks`).

## Known open items / validation gaps

- Multi-threaded and Linux/x86_64 benchmark numbers.
- Windows and CHERI builds not yet exercised locally.
- Side-heap packing at aggressive sampling intervals (e.g. 4 KiB) deferred (matches tcmalloc's one-page-per-sample model).
- `snmalloc-rs` `allocator-api` feature (requires Rust 1.100; local toolchain 1.99.1).
