# Heap Profiling (#853) — Incremental Delivery Plan

The full experimental branch is ~30k lines across 162 files because it bundles four profiling designs, tiered allocator stats, Rust bindings, a PMU CLI crate, Bazel migration, and PGO scripts.

To make upstream review practical, deliver the work as small, standalone PRs targeting only the winning **refill sampling + side-heap storage** design. Every PR compiles, passes `Debug` + `Release` `ctest`, and delivers incremental value on its own.

## Track A — Core C++ Heap Profiler (`microsoft/snmalloc#853`)

| PR | Branch | Scope | Size (code / tests) | Status |
|---|---|---|---|---|
| **PR 1** | `pr1-secondary-chain` (`7278470`) | `mem/secondary/{chain,optional,default,gwp_asan}.h`, `globalalloc.h` (`secondary_owns`, `secondary_object`, `debug_check_empty`, backend-owned guard), `libc.h` & `override/rust.cc` realloc check, `ds/pool.h` thread-safe `iterate`, `stl/gnu/atomic.h` `const load` | +237 / +246 lines (11 files) | **Open Draft PR** ([#911](https://github.com/microsoft/snmalloc/pull/911)); `Debug` 92/92, `Release` 92/92, `clang-format` clean; `GWP-ASan` Debug CI passed after `7278470` |
| **PR 2** | `pr2-freelist-stackwalker` (`670ab11`) | `mem/freelist.h` (`close_prefix`, `count`), `pal/pal_stack_walker.h`, `pal/pal.h`, `CMakeLists.txt` (`stack_walker_bench` testlib entry) | +343 / +358 lines (6 files) | **Open Draft PR** ([#912](https://github.com/microsoft/snmalloc/pull/912)); **all upstream CI green** (`Debug`/`Release`/Bazel/vcpkg/GWP-ASan/Rust/Windows/FreeBSD/NetBSD/Format) |
| **PR 3** | `pr3-profile-core` | `src/snmalloc/profile/{sampler,sampled_alloc,node_pool,os_memory,sampled_list,reentrancy_guard,refill_sampler,profile}.h`, `ds_core/defines.h`, `profile_sampler` test | ~1,450 / ~700 lines | Planned (stack on PR 2 for `pal_stack_walker.h`, or keep independent via stack-walk hook) |
| **PR 4** | `pr4-profile-secondary-store` | `src/snmalloc/profile/{secondary_store,secondary_traits,addr_lookup}.h`, `profile_secondary`, `profile_secondary_chain`, `profile_aligned` tests | ~620 / ~400 lines | Planned (depends on PR 1, PR 3) |
| **PR 5** | `pr5-profile-allocator-hooks` | `src/snmalloc/profile/{hooks,record}.h` (side-heap + refill path only), minimal `corealloc.h` (~55 lines, out-of-line `small_refill_sampled`, no `#ifdef`s), `metadata.h`, `threadalloc.h`, `libc.h`, `snmalloc.h`, `CMakeLists.txt` (`SNMALLOC_PROFILE`), CI jobs, E2E/realloc/remote-dealloc/reentrancy/thread-exit/TSan tests | ~650 / ~1,500 lines | Planned (depends on PRs 1–4) — **first working end-to-end C++ profiler** |

## Track B — Rust APIs & Export Formats (depends on PR 5)

| PR | Branch | Scope | Est. size (code / tests) | Delivers |
|---|---|---|---|---|
| **PR 6** | `pr6-rust-snapshot-flamegraph` | `override/rust.{h,cc}`, `rust_config.h`, `rust_profile.h`, `snmalloc-sys`, `snmalloc-rs/src/{profile.rs (snapshot+folded), config.rs, lib.rs}`, `README.md` | ~1,400 / ~900 lines | Safe Rust `HeapProfile::snapshot()`, env/runtime config, folded flamegraphs, optional symbolication |
| **PR 7** | `pr7-rust-pprof` | `snmalloc-rs/src/pprof.rs` (`drop_frames`, inline-frame symbolication) + pprof round-trip tests | ~850 / ~850 lines | `go tool pprof` / Pyroscope / Parca `.pb.gz` export |
| **PR 8** | `pr8-streaming-benchmarks` | `profile/allocation_sample_list.h`, `snmalloc-rs/src/{streaming.rs, criterion.rs}`, `profile_bench.rs`, `profile_latency.rs` | ~850 / ~600 lines | Live sample streaming callbacks & benchmark harness |

## Track C — Independent Tracks (separate from #853)

These do not depend on heap profiling and should be proposed independently (or deferred):

- **Track C1 — Tiered allocator stats (`SNMALLOC_STATS_BASIC` / `FULL`):** `mem/alloc_stats.h`, backend range counters & decay (`buddy.h`, `largebuddyrange.h`, `fragstats.h`, `commitrange.h`, `statsrange.h`, `standard_range.h`, `meta_protected_range.h`), `redblacktree.h` `for_each`, `stats_export*`, `stats_dump*`, `runtime_config*`, Rust stats API & tests.
- **Track C2 — Lifetime histogram bridge:** `profile/lifetime_histogram.h` (~150 lines), once both Track A and Track C1 land.
- **Track C3 — Offline PMU tooling:** `snmalloc-tools/`, `scripts/dump_branch_hints.py`, `docs/profiling-pmu.md`.
- **Track C4 — Build system additions:** Bazel (`MODULE.bazel*`, `BUILD.bazel`, `snmalloc-rs/BUILD.bazel`, `.github/workflows/bazel.yml`) and PGO (`cmake/snmalloc_pgo.cmake`, `scripts/run-pgo-build.sh`).

## Omitted from upstream PRs

- `LazyArrayClientMetaDataProvider` and main-heap sample slots.
- Per-allocation countdown sampling mode.
- Both stay archived on `jayakasadev/snmalloc:heap-profiling-v2` as the benchmark comparison baseline for #853.

---

## Ready-to-use PR descriptions (PR 1 & PR 2)

### PR 1 — `feat(secondary): add SecondaryAllocatorChain, lookup, and ownership checks`

```markdown
## What

Lets two secondary allocators compose via `SecondaryAllocatorChain` (e.g. GWP-ASan + a future profiling store), adds a fast `secondary_owns()` check in `globalalloc.h`, and ensures `realloc` and `debug_check_empty()` handle secondary-owned pointers safely. Also makes `Pool::iterate()` lock its head read and const-qualifies GNU `Atomic::load()`.

## Why

Heap profiling (#853) stores sampled objects in a secondary allocator so ordinary frees stay fast. Users need that to work alongside GWP-ASan without slowing down normal main-heap `realloc` or `free`.

## Cost

Zero when no secondary allocator is enabled (`pass_through` branches compile away). When a secondary allocator is active, `secondary_owns()` and `secondary_object()` check the pagemap first, so main-heap pointers never query or lock the secondary allocator.

## Test plan

Run on macOS arm64 (`pr1-secondary-chain`, `524cafb`):

- [x] `Debug` CMake (`-fast` + `-check`): `ctest -j8` **92/92** passed (including new `secondary_chain` and `secondary_owns` tests)
- [x] `Release` CMake (`-fast` + `-check`): `ctest -j8` **92/92** passed
- [x] Whole-tree `clang-format 15.0.7 --dry-run -Werror` clean
```

### PR 2 — `feat: add freelist prefix close and frame-pointer stack walker`

```markdown
## What

Adds two standalone primitives for heap profiling (#853), not yet wired into `malloc` or `free`:

- `freelist::Builder::close_prefix()` and `count()` (`src/snmalloc/mem/freelist.h`) to hand out at most `N` entries from a slab free-queue builder while keeping the rest.
- Frame-pointer stack walker (`src/snmalloc/pal/pal_stack_walker.h`) for Linux/macOS on x86_64 and aarch64 (with PAC stripping and stack-bounds checks), and a no-op fallback elsewhere.

## Why

Refill-boundary heap profiling trims a slab refill to the exact number of objects before the next sample and captures the caller's stack on sampled allocations. Landing these primitives first keeps the later profiler PRs small and easy to review.

## Cost

Zero runtime cost on existing builds: neither `close_prefix()` nor `stack_walk()` is called by the allocator yet. `Builder::close()` resets tracked length only when `TRACK_LENGTH` is enabled.

## Test plan

Run on macOS arm64 (`pr2-freelist-stackwalker`, `670ab11`):

- [x] `Debug` CMake (`-fast` + `-check`): `ctest -j8` **92/92** passed (including new `freelist_prefix` test and `stack_walker_bench`)
- [x] `Release` CMake (`-fast` + `-check`): `ctest -j8` **92/92** passed
- [x] Whole-tree `clang-format 15.0.7 --dry-run -Werror` clean
```
