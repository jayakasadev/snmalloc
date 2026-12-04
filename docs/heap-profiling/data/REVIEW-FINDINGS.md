# traversal-pr-next review of hp-v2-fix: findings, validity, fixes

Tool: `python3 ~/dev/infrastructure-worktrees/traversal-pr-next/internal-agents/skills/traversal-pr-next/scripts/review.py --max-usd 1`
Range: `--base b6b4d27 --full` (the four commits after the pushed docs commit). Light mode only; `--deep` was not run.
Raw output: one folder per run, `run<N>-<head>/` (review.md and review.json each). Runs 3-8 used `$TMPDIR/opencode/review-round.sh <N>` with the same flags.

| run | head | cost | findings |
|---|---|---|---|
| 1 | 7b521f0 | $0.064 | 1 major, plus a deep-review note |
| 2 | 8831dcb | $0.062 | 1 minor, plus a deep-review note |
| 3 | 89635d9 | $0.072 | 1 minor, plus a deep-review note |
| 4 | 4a447e8 | $0.074 | 2 minor, plus a deep-review note |
| 5 | 64dcc33 | $0.066 | 1 minor, plus a deep-review note |
| 6 | 992c377 | $0.076 | 1 minor, plus a deep-review note |
| 7 | 52bacbb | $0.066 | 1 minor, plus a deep-review note |
| 8 | c52fdc8 | $0.045 | **no issues found**, plus a deep-review note |

Total spend across 8 runs: $0.52. Run 8 is clean.

| finding | severity | valid? | fixed in |
|---|---|---|---|
| Run 1: a failed pool mapping can crash on a later sample | Major | yes (pre-existing, not a regression) | `8831dcb6134bffd846d770dcd3ac95163e0f8b9c` |
| Run 1 note: fork during fresh-slot reservation | note | yes (same issue as the Run 2 finding) | `89635d904c1d5e828261fbd329254a825ce71230` |
| Run 2: teardown can destroy a slot that was never constructed | Minor | yes (negligible impact) | `89635d904c1d5e828261fbd329254a825ce71230` |
| Run 2 note: fork handlers and guards in the child | note | checked by hand, no bug | no change; see "Deep-review notes, runs 2-8" |
| Run 3: lazy-pool test double-releases a node if the reuse check fails | Minor | yes (test-only) | `4a447e87b4d02f765da506dd9246885b7acd79d4` |
| Run 4: an acquire can drop a sample while a released node is available | Minor | yes (a race introduced by the lazy pool) | `762d4d10cc9056fa338ae5ce00d033f6fc3ca0d9` |
| Run 4: residency bound allows one extra page | Minor | yes (test-only) | `64dcc333b798513ed4da49618a747aa3b4472fbf` |
| Run 5: `NodePool::init` comment still says it builds the free list | Minor | yes (stale comment) | `992c3777a5ebea6105a2325e7176fe43c42573f3` |
| Run 6: lazy-pool test fails on Linux with multi-size THP | Minor | yes (test-only) | `52bacbb3eb1767edc7bb881575d1908c7a775642` |
| Run 7: a failed `mincore` is reported as a regression | Minor | yes (test-only) | `c52fdc82406b83153370c6d856002e73f513d573` |
| Run 8 | – | – | no findings |

## Run 1, Major: a failed pool mapping can crash on a later sample

`src/snmalloc/profile/node_pool.h:127`

**Finding.** If `os::map` fails, `init()` sets `initialized_` while `nodes_` stays null. The first `acquire()` counts a drop. Later calls skip the null check because `initialized_` is already true, then call `acquire_fresh()`, which constructs a node through the null base.

**Validity: valid. The reviewer's "before this PR" claim is wrong.**
- On a failed map, the new code does reach `new (&nodes_[i])` with `nodes_ == nullptr`.
- The reviewer says the old code counted a drop here. It did not. `head_` starts at `{0}` (`node_pool.h:313`), which unpacks as index 0, not `kNullIdx`. The failed-map path in `init()` never stored `pack_head(kNullIdx, 0)` (see `git show b6b4d27:src/snmalloc/profile/node_pool.h`, lines 84-93). So the old second `acquire()` read `nodes_[0]` through a null pointer too.
- This is a pre-existing bug that the lazy-pool change kept, not a regression. It is reachable only when a 6 MiB anonymous mmap fails.

**Fixed in `8831dcb6134bffd846d770dcd3ac95163e0f8b9c`** "profile: count a drop on every acquire after a failed pool mapping".
- `acquire()` checks `nodes_ == nullptr` on every call, not only on the first.
- This adds one predictable branch per sample. `acquire()` is the sampling slow path, not malloc's fast path.
- Checks: `prof`, `both` and `tsan-both` `ctest -R profile_` passed 38/38 each, and the Rust `profile-refill-secondary` release build passed 119/119.

**Not done: the reviewer's suggested test.** It asked for a test that forces `os::map` to fail. There is no failure-injection hook in `os_memory.h`, and adding one only for this test would touch the platform layer. Options:
- a test-only `SNMALLOC_PROFILE_TEST_MAP_FAIL` hook
- a test that leaves the pool's map failure to `RLIMIT_AS` (Linux only)

## Run 1, deep-review note: fork during fresh-slot reservation

`acquire_fresh()` bumps `fresh_` before constructing the node, while teardown destroyed every slot below `fresh_`.

**Validity: valid.** Run 2 restated this as a concrete finding; see below.

**Fixed in `89635d904c1d5e828261fbd329254a825ce71230`**, with the Run 2 finding.

## Run 2, Minor: teardown can destroy a slot that was never constructed

`src/snmalloc/profile/node_pool.h:218`

**Finding.** Suppose a fork happens after `acquire_fresh()` increments `fresh_` but before the placement new. The child sees the reservation without the object. If the child tears the pool down, `release_storage()` calls `~SampledAlloc()` on memory whose object lifetime never began. A trivial destructor does not make that call valid.

**Validity: valid, with negligible practical impact.**
- `SampledAlloc` is trivially destructible, so the call compiles to nothing.
- It is still undefined behaviour by the standard.
- In the child, the reserved slot simply leaks: one node out of 16,384.

**Fixed in `89635d904c1d5e828261fbd329254a825ce71230`** "profile: unmap the node pool without running destructors".
- Removed the destructor loop from `release_storage()`; it now just unmaps.
- Added `static_assert(std::is_trivially_destructible_v<SampledAlloc>)` to `NodePool`, so skipping destructors stays correct if the type ever changes.

**Not done: the reviewer's suggested test.** It asked for a test hook that pauses between reservation and construction to exercise child teardown. With the destructor loop gone, the window has nothing left to test beyond the static_assert.

## Run 2, deep-review note: fork handlers and guards in the child

The reviewer asked to check that the child can keep sampling safely after a fork lands in the reservation window.

**Validity: plausible; checked by hand in round 8, no bug found. Not changed.** See "Deep-review notes, runs 2-8" below.
- A reserved but unconstructed slot is never handed out again in the child, because `fresh_` has moved past it. The free-list and limbo list never contain it.
- So the child loses one node of capacity and nothing else.
- I have not traced the profiler's `pthread_atfork` handlers or `PreventFork` coverage for this window. `flush_limbo` takes `PreventFork`, but `acquire_fresh` does not. Run `review.py --deep` or read it by hand if this matters.

## Run 3, Minor: lazy-pool test double-releases a node if the reuse check fails

`src/test/func/profile_sampler/profile_sampler.cc:312`

**Finding.** If `acquire()` ever preferred a fresh slot, the reuse check would fail, but the test would still release `a` a second time. That self-links the free list and breaks the capacity check that follows.

**Validity: valid, test-only.** `check()` records the failure and carries on, so a regression would corrupt the rest of the test.

**Fixed in `4a447e87b4d02f765da506dd9246885b7acd79d4`.** The test now releases the pointer that `acquire()` actually returned.

## Run 4, Minor: an acquire can drop a sample while a released node is available

`src/snmalloc/profile/node_pool.h:131`

**Finding.** Two acquirers both see an empty free list with one fresh slot left. A third thread releases a node onto the free list. The first acquirer takes the last fresh slot. The second finds fresh slots exhausted and counts a drop, even though a node sat on the free list the whole time.

**Validity: valid.** The lazy pool introduced this race. The old pool only had the free list, so it could not happen. The impact is one lost sample near full capacity, not a crash.

**Fixed in `762d4d10cc9056fa338ae5ce00d033f6fc3ca0d9`.**
- When fresh slots run out, `acquire()` reloads the free-list head and retries if it is no longer empty.
- `acquire_fresh()` now returns null without counting, so drops are counted once, in `acquire()`.

**Not done: the reviewer's suggested test.** It asked for a synchronized test of the three-thread interleaving, which would need pause hooks inside `acquire()`. Checks run: `prof`, `both`, `tsan` and `tsan-both` `ctest -R profile_` passed 38/38 each, with 0 TSan warnings.

## Run 4, Minor: residency bound allows one extra page

`src/test/func/profile_sampler/profile_sampler.cc:305`

**Finding.** The bound was the pages for two nodes plus 1. An eager first acquire that touched one extra page would still pass.

**Validity: valid, test-only.** The pool mapping is page-aligned and node 0 starts at its base, so the `+ 1` was slack.

**Fixed in `64dcc333b798513ed4da49618a747aa3b4472fbf`.** The bound is now exactly `ceil(2 * sizeof(SampledAlloc) / page)`.

## Run 5, Minor: `NodePool::init` comment still says it builds the free list

`src/snmalloc/profile/node_pool.h:72`

**Validity: valid.** The comment was stale after the lazy-pool change.

**Fixed in `992c3777a5ebea6105a2325e7176fe43c42573f3`.** The comment now says `init()` only reserves storage and that `acquire()` constructs nodes on first use.

## Run 6, Minor: lazy-pool test fails on Linux with multi-size THP

`src/test/func/profile_sampler/profile_sampler.cc:272`

**Finding.** With 4 KiB base pages and 64 KiB anonymous multi-size THP, one fault can make 16 base pages resident, so the exact residency bound fails even though the pool is lazy.

**Validity: valid, test-only, Linux-specific.**

**Fixed in `52bacbb3eb1767edc7bb881575d1908c7a775642`.** On Linux the test calls `madvise(MADV_NOHUGEPAGE)` on the pool mapping before the first touch.

**Checked on Linux** in an `ubuntu:24.04` container (Docker on this Mac) with THP set to `always` and 16/128/1024 KiB multi-size THP available: `profile_sampler` passed 2/2. The container was removed afterwards.

## Run 7, Minor: a failed `mincore` is reported as a regression

`src/test/func/profile_sampler/profile_sampler.cc:235`

**Finding.** When `mincore` failed (for example EPERM in a sandbox), the helper returned the total page count. The test then reported that `init()` touched every page.

**Validity: valid, test-only.**

**Fixed in `c52fdc82406b83153370c6d856002e73f513d573`.**
- The helper returns `SIZE_MAX` when `mincore` fails.
- The test then skips only the two residency checks, printing `SKIP`, and still runs the reuse and capacity checks.

**Not done:** I did not force EPERM to exercise the skip path.

## Run 8: no findings

Run 8 at `c52fdc8` reported "No issues found".

## Deep-review notes, runs 2-8

Every run repeated one note: a slot is reserved (`fresh_` is bumped) before its node is constructed. Check that no reader, and no fork child, treats a reserved slot as a live node.

Checked by hand at `c52fdc8`, and no bug was found:
- **Readers:** pool storage is reached only through `nodes_[h.idx]` on a free-list head (`node_pool.h:142`, `:277`). Indices enter the free list only via `push_freelist(n)` for a node that was handed out, so it was already constructed.
- **`base()`:** the only caller is the lazy-pool test, which passes it to `mincore` and `madvise` and never reads a node.
- **Sample and snapshot lists:** these only see nodes after `acquire()` returns them, which happens after construction.
- **Fork child:**
  - A slot reserved but not constructed at fork time is never handed out in the child, because `fresh_` is already past it, and it is never on the free list. The child loses that one slot and nothing else.
  - Teardown no longer runs destructors (`89635d9`), and there is a static_assert that `SampledAlloc` is trivially destructible.

`review.py --deep` was not run. It would cost more than the $1 cap allows per run.

## Status

- **Local commits on `hp-v2-fix`, not pushed:** `8831dcb`, `89635d9`, `4a447e8`, `762d4d1`, `64dcc33`, `992c377`, `52bacbb`, `c52fdc8`. `origin/heap-profiling-v2` is still at `7b521f0`.
- **Earlier full validation, at `89635d9`:** 8 CMake configs 141/141 each and 3 TSan configs 42/42 with 0 warnings.
- **Final validation, at `c52fdc8`:** running in the background (CMake, TSan, the Rust matrix, Bazel and whole-tree clang-format). Results in `$TMPDIR/opencode/hpfix/r8-*.out`.
- **Benchmarks:** these fixes touch only the sampling slow path, teardown and tests, so the numbers in the docs and on #853 still hold.

## Update 2026-12-04

- Final validation at `c52fdc8` passed: 8 CMake configs 141/141, 3 TSan configs 42/42 with 0 warnings, Rust matrix 22/22, Bazel 10/10, clang-format and cargo fmt clean.
- No code changed after run 8, so no run 9.
- Pushed to `origin/heap-profiling-v2` (`7b521f0..c52fdc8`) with approval.
