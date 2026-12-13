# Plan: Native Lean and Lake build observations

**Owner**: a separately assigned implementer in `dzackgarza/lean4`.

**Initial source**: `97c12b4b3a30da846df0acb6ea9bedffa21428ea` (`v4.37.0-rc2`).

**Scope**: implement the bounded native observation producer in [spec.md](spec.md).
No implementation or successful source build is asserted by this planning change.

**Receiving planning source:** `ai-review-ci@5aa3003a798a3e0a1f3f3b40e4c50044805dc5c0`,
`specs/000-feedback-loop/tasks.md`. Native T001 consumes the released T002/T011
interface. The post-core T012 libtest capability adds no prerequisite to this producer.

## Complete native test and measurement attachment

T001 consumes the published QC000 T002 command/native-event interface and complete
QC000 T011 descendant-process observer
at the [complete native driver and case inventory](research.md#complete-registration-and-direct-driver-closure).
The actual CMake registrations remain the selection authority. QC011 covers
the unchanged external process tree, including direct pkg/misc_dir/Lake calls
that bypass helpers. QC002 native hooks supply actual fixture/case/assertion,
reuse, measurement and in-process meanings missing from that stream; this is
not a mandate to wrap each compiler/linker/child command. Existing capture, outcomes, perf argv, timers, child-resource scopes
and native aggregation/trimming remain unchanged.

T001 qualifies the recorded CMake/leanmake bootstrap and supported non-Lake
entries. The separate complete T011 source-policy producer precedes the unchanged
T002–T005 assignable complete native-producer unit, with
distinct context/identity, body, cache and initial-export responsibilities.
No child is delivered before the complete candidate passes its joint checks.
Every actual Lake route waits for this producer, including the workspace-free
TOML env setup and the configured prepared-LAKE wrapper. T006 retains both
original routes and runs the complete suite/gates with all constituent
observations available; T007 then releases.
The [fixed first-invocation order](research.md#first-invocation-order-and-complete-suite-acceptance)
preserves every original test and separates entry qualification from complete
native conformance. Existing lakeprof and trace_timings analysis stays intact;
the source comparison selects no replacement profiler or trace viewer.

## Technical context

| Concern | Actual owner and constraint |
| --- | --- |
| Build | Existing Unix Makefiles release preset, stage0/stage1 bootstrap and `make -C build/release`; do not introduce a Ninja or copied Lake runner |
| Native implementation | Existing Build Job/context/store/module/package/library/monitor owners plus Load.Config/Workspace/Package/Resolve/Lean/Toml and Workspace.Raw; one shared optional context before and during builds |
| CLI/library | Existing Lake public build configuration and CLI argument/main owners; one optional native event meaning for both entrypoints |
| Tests | Existing `tests/lake/run_test.sh`, native fixtures and upstream build/test gates; actual executions and artifacts, not synthetic scenario replies |
| Bootstrap evidence | Independently released QC000 T002/T011 tuple at actual command/native-event and descendant-process boundaries; CMake diagnostics are optional |
| Initial Linux release | Qualified OFF-to-ON stage2, native install/tar archive and reviewed existing-owner tag policy; actual separate Lake/original Lean or explicit affected-tuple qualification |
| Initial consumer tuple | `lean-categories@a1cee9e` pins original Lean4.37.0-rc2 and Mathlib `9f5e3ee2890d150b4b0cd169c90365256c03287b`; preserve its full manifest and measure actual artifact digests during qualification ([source evidence](research.md#distribution-and-the-existing-compilermathlib-tuple)) |
| Shared history | QC owns normalization, OpenTelemetry context, durable pending records and ordinary revision-correlated publication; this source owner adds no second recorder/store |

## First-run dependency and dispatch

The coordinator assigns this feature to an implementer rooted in this fork and
assigns QC000 T002/T011/T006/T009 to a separate `ai-review-ci` implementer. AI000 T001
and QC000 T001/T002/T011 supply the complete independently published contract/recorder/observer
before the first native setup, build or check. This producer does not depend on
QC T006 or T009, whose selected Lean capability consumes it. A QC implementation
that merely assumes a future native callback is incomplete.

The [DOT graph](dependencies.dot) fixes the producer edges. Initial T001–T007 and the T011 source-policy child
are complete before QC T006; QC T009 joins that adapter with the actual selected
Python/Sage and hook/focused capabilities. After CAS T172, T009 completely ports/qualifies/publishes4.32, then T010
completes4.36.0-rc2. T008 retains the full historical aggregate; the individual
published producers precede Notebook001 T003 and T004/T012/T014 respectively.
They do not block the initial core. The normal
owner task files remain the completion authority; no parallel status registry
is introduced.

## Native implementation decisions

1. Add an optional typed observer to the existing native build configuration.
   Default absence preserves the existing execution and diagnostic path.
   Put optional producer/dependency references on Job outside JobState; preserve
   both input families through pure joins, casts/maps, collections and renewal.
   Allocate actual producer identity before execution/submission. Late
   registration attaches its native association to that existing identity;
   retain dynamic bindM children and actual racing-store attempts/winner.
   Terminal observation remains at the real report boundary before filtering.
   Preserve the exact raw transitive-import Task fold and every native
   wait/value/snapshot association in research; do not change wait APIs, error
   merging or extraDep's blocking semantics. Associate actual consumers before
   extraction even when failure/cancellation returns no value.
2. Measure real body/action entry and finally outcome. A registration event,
   dependency wait, canceled-before-entry body and completed execution are
   distinct. Keep raw `JobResult` and the monitor's configured fail-level,
   optional/failure/cancellation disposition separate.
3. Observe current cache lookup/reuse/replay, artifact download, unpack and
   restore where those operations actually occur. In particular, real archive
   unpack outside `buildAction` needs its own interval. Do not replay saved
   timing or read a concurrently drained registration queue as a subscription.
4. Expose the same events through library configuration and native CLI export.
   Sink failure is observable without rewriting the mathematical/native result;
   it prevents complete-history acceptance. No scheduler change, background
   service, recursive command interpreter or history store is needed.
5. Begin that context before CliM.run/findInstall? and mkLoadConfig/Env.compute,
   or the library's corresponding initial work. Carry it through LoadConfig,
   Workspace.Raw and mkDepLoadConfig into mkBuildContext/checkNoBuild, and
   observe actual installation/environment/config/import/evaluation/cache/
   materialization owners, including setup failure before child spawn.
   T003 measures actual blocking trace-lock acquisitions and the separate
   nonblocking configuration try-lock at their existing calls; require the
   fixed contended/refused/interrupted controls without extra scheduling locks.
   Preserve global import-cache contents, lock order and native artifacts/results. N13 qualifies the complete initial path.

The precise evidence, rejected alternatives and source links are in
[research.md](research.md). Existing instrumented Lean profiling remains useful
at its actual precision and coverage. This feature does not attempt to trace
every runtime function; QC and mathematical consumers instrument their own
declared public/nested invocation boundaries.

## Bootstrap and release

T001 uses the existing release preset, Unix Makefiles, non-LLVM default and
USE_LAKE=OFF route under complete published QC002/011. Keep the original real
compiler, ccache configuration, archiver, shell, stage forwarding and native
Make/leanmake commands; the shared descendant observer covers actual compiler-ID,
try_compile, generated commands and nested tools without compiler views or a
second runner. Native command/case events retain their separate semantic scope.
Preserve argv, inherited context, signals, jobserver descriptors and outcomes.
Qualify ordinary cache hit/miss/sharing and invalidation on a changed underlying
compiler; a cache hit has no fabricated compiler child. Required owned starts
and descendant observations use their actual published delivery guarantees;
loss/record/publication failures cannot pass complete-history acceptance.
No CMake snippet callback supplies missing lifecycle evidence.
Explicit preparation selects the pinned leantar asset, mimalloc checkout and
complete cadical binary/static-library/header tuple through the supported
native inputs in research. Source acquisition, integrity checks, extraction
and the original cadical.mk build are separate QC-recorded commands. Preserve
the original layouts and compiler/cache/PIC/visibility/linker flags. Every
separate build root receives its own verified mimalloc checkout at
`<root>/mimalloc/src/mimalloc`, with its FetchContent override rebound to that
absolute path before configure. Record actual materialization or verified
reuse; the OFF-root override alone cannot satisfy a new ON stage's literal
header/runtime paths. Preserve the other verified prepared inputs. Initial
and later ON-root configuration cannot hide cold acquisition or silently
fall back after failed preparation; cold, reuse, wrong/missing input, failure
and interruption cover each dependency.

T001 adds only the optional released-QC semantic case-entry prefix at the five
existing CMake registrations and focused entry. It associates actual cases and
fixture/results beneath one active QC011 observer; it does not rewrap all
descendant commands. CTest retains every original command suffix,
fixture/property, selection, cwd and result.
Only supported non-Lake controls qualify this bootstrap before the complete
T002–T005 unit. Both the workspace-free TOML CTest registration and documented
prepared-LAKE focused wrapper first execute at T006 after that producer.
Each includes actual CLI installation/root/environment setup; the latter
additionally loads the outer tests/lake configuration. Invalid environment
JSON can fail before child spawn and retains its own semantic outcome.
The complete registered suite, including all real pkg/misc_dir/Lake build
paths, belongs to T006 after the same producer. Keep raw child exits/signals separate
from CTest disposition. No TEST_LAUNCHER assumption or new scheduler is used.
T001 owns the [source-derived relevant-input selection and inherited observer
integration](research.md#native-relevant-inputs-and-one-inherited-observer);
T005 extends it to actual Lake setup/children, and T006 qualifies the complete
root-to-CTest-to-helper/Lake route. Existing case entries and justified native
semantic hooks use QC002 ingress beneath one QC011 observer; ordinary external
commands stay unchanged and no nested entry recursively traces. The fixed real
child-input, launch-error, signal-terminal and separate loss controls remain
part of full native qualification.

Preserve the actual distributed LEANC_CC and native stage forwarding. No private
recorder path may become a public compiler default. Preserve the original
build/test environment. T007's archive must work outside the author checkout
with no private recorder path available and LEAN_CC
unset, retaining actual internal compiler/linker flags. A separate release
build is itself observed and its real tuple qualified.

N13's Linux contention fixture independently matches the actual blocked FLOCK
request by native PID, mode and trace device/inode in /proc/locks before releasing
or interrupting the holder-controlled acquisition. A pre-call semantic start
cannot establish contention; timeouts are setup-failure guards only. No production
lock, handshake or scheduling change is introduced.

The native caller retains its original wait/status/group-cleanup and return
boundary; it does not synchronously join the observer reader. Continuing native
descendants remain observed through the existing QC run's pending-history
interface and cannot be declared complete at an earlier publication cut.

N11 separately tests an interrupted generated command whose delivered native
signal closes its observed process lifetime, genuinely missing semantic endpoints,
and observer loss or failed ingestion/publication. Preserve each true native
result and forbid fabricated JobResults. A recorded negative outcome alone is
not incomplete history. Concurrent recursive Make retains its native behavior. The existing benchmark
keeps perf argv/timers/RUSAGE and all repetition/trimming semantics; QC011 records
actual target exec/exit independently of perf's enclosing status, including
failed-before-target, nonzero and interrupted cases. Do not manually edit
stage0, replace generated recipes, delete build trees or substitute a runner.
Future heavy builds retain the shared lock and configured parallelism. No
source build is required or claimed during this planning work.

When the existing Lake build benchmark is selected by its native route, T006 uses the
[separate supported ON stage chain](research.md#existing-lake-build-benchmark-after-the-off-bootstrap):
after T002–T005's qualified OFF-stage1, configure a fresh ordinary Makefiles
build with untyped -DUSE_LAKE=ON and
-DSTAGE1_PREV_STAGE=<qualified OFF-stage1>. Prepare stage2; the original stage2
benchmark configures/builds stage3 with its actual Lake/LAKE_EXTRA_ARGS route.
Keep compiler/dependency inputs, measurement wrappers and metrics unchanged.
An OFF leanmake body does not prove this path, and the old tree is not globally
switched to ON. No extra benchmark target or planning-time run is required.

T007 installs the exact qualified Linux x86-64 ON stage2 with
`cmake --install <qualified ON>/stage2 --prefix <empty install destination>`,
then uses the existing native tar/zstd archive format. T006's full native suite
and controls apply to that final source/tuple before packaging, even when the
existing optional benchmark is not selected. A separate build repeats actual
recorded preparation and OFF-to-ON qualification. The root install forwarding
to stage1 and the stock tag matrix are not this constructor.

The [source-backed release comparison](research.md#initial-linux-archive-construction-and-publication)
assigns the existing `ci.yml` tag filter
`['*', '!cas-native-build-*']` to T005 within the complete T002–T005 unit,
preserving all ordinary workflow behavior. That source policy and reusable
release instructions precede T006's final-source qualification. T007 consumes
the qualified source/policy and owns the exact-source tag plus
`gh release create --verify-tag --latest=false` with explicit assets. Verify
current triggers, remote tag target, downloaded asset digest and outside-
checkout native ABI/library dependencies; never retarget the tag or replace
the delivered assets. If platform release immutability is already enabled,
use its protection and record that fact; otherwise its absence is not a release
blocker. No repository-wide setting change is required. Exact identities,
digests, no replacement and full qualification remain unconditional. No new
workflow/runner or token-based suppression is introduced.

The first consumer profile uses fork Lake and its own libraries with
`LAKE_OVERRIDE_LEAN=true` and `LEAN_SYSROOT` selecting the original compiler.
N12 verifies actual compiler/Lake/library identities, imports the observation
API and the exact original Mathlib artifacts, and independently runs N10 and
the entire N13 matrix through real library/CLI paths on the fresh installed
tuple outside the producer checkout. Cold/warm/changed/reconfigure, same-process
header reuse, invalid configuration, actual lock contention/interruption,
root/local dependency and TOML/system/configured/workspace-free cases all remain.
T006's earlier producer qualification does not discharge these installed-consumer
controls. Public leanc works with LEAN_CC unset and no private paths.
If that profile fails, T007 qualifies the complete affected dependency tuple
and supplies explicit rebuild/adoption inputs to QC T006 and CAS001 T160.
Upstream merge is unnecessary; no changed reported hash or assumed ABI closes
the release.

## Milestones and acceptance

| Milestone | Tasks | Complete result |
| --- | --- | --- |
| Native observations | T001–T006, with preceding T011 policy | Complete original-job/action/cache observations through actual library and CLI paths, with fixed N01–N11 and N13 controls and unchanged native semantics |
| Initial Linux release | T007 | Complete recorded construction, published compatible native archive and independent fresh-consumer N12 proof, including N10 and the entire N13 matrix, for separate QC T006 |
| Historical4.32 | T009 after T007/T172 | Exact8c9756b source, native build inputs and full fixed N01–N13/installed c1e8375–4c6feda qualification, before Notebook001 T003 |
| Historical4.36 | T010 after T009 | Exactb35cb10 source, Mathlib5d0d3c0 manifest and full fixed N01–N13/installed qualification, before Notebook001 T004/T012/T014 |
| Complete historical release | T008 after both children | Preserve the entire original additional-caller obligation; no effect on initial T172/QC006/009 |

Every task has concrete source/test ownership and a dependency in
[tasks.md](tasks.md). No implementation checkbox is closed by writing a document
or by a source-only review.

## Verification and constitution check

The fixed [N01–N13 cases](spec.md#fixed-native-acceptance-cases) require actual
native runs and outputs. For focused development use the existing
`LAKE="$NATIVE_LAKE" bash tests/lake/run_test.sh tests/CASE` route from
the repository root, with NATIVE_LAKE bound by explicit preparation to the
actual candidate/installed executable and CASE fixed in each task. The native
runner executes the entire directory test.sh; no additional argument selects
a subcase. The new FocusJoin/Body/Reuse/CLI/Installed directories each contain
exactly the one native request and real returned-value/outcome assertions
specified at their owner. Full buildObservations/rebuild/cacheTransfer and
all other original matrices remain separate milestones, with no hidden
producer/harness build or install in a working command. The selected executable is
the actual built producer, not a scenario server. Existing native fixture
cleanup remains owned by the fixture; do not manually remove build trees.

T011 has a separate [literal source-policy command](tasks.md#t011-source-policy-check).
It parses the actual workflow files with the already prepared Python/PyYAML
environment and compares their complete parsed workflow definitions and file
inventory with pinned97c12b4, allowing only the ordered reserved-tag exclusion.
The fixed disabled-configure-job and changed-runner controls reject ordinary
CI changes even when the reserved-tag exclusion is correct. The fixed ordinary and reserved
tags, master push, pull-request/merge-group selection, schedule and manual inputs
have command-decided outcomes. It checks the actual candidate even after commit;
an empty working-tree diff cannot pass an unchanged wildcard policy. No source
build, tag push, new permanent checker or second workflow enters this command.
T006 still qualifies the exact final source and T007 its published archive.

Before claiming an implementation unit complete, build its actual affected
native dependency closure and pass its relevant native tests. Before complete release, pass the
upstream mandatory build/test gates and N12 on the published tuple. Private
checkpoint commits and publication use the unchanged configured Git hooks.
The complete native records are published through the existing shared route in
`records/timing/`; optional CMake diagnostics never replace required records.
The sole repository feedback authority is [feature000](../000-feedback-loop/spec.md).

This plan preserves the upstream source/build rules, one native execution
owner, original result/cancellation/cache behavior, complete acceptance and
explicit separate implementers. It requests no hook, timeout, permission or
review exception. The compiler and dependency tuple is an explicit release
input, and substantive mathematics remains outside this feature.


## Exact historical source and acceptance binding

The complete [historical qualification](historical-qualification.md) fixes every
N01–N13 row, native source owner/difference, original compiler/Mathlib manifest,
prepared dependency version, supported OFF-to-ON build, full native suite and
independent installed-consumer check for T009/T010. It is mandatory task
acceptance, not a request that implementers discover which cases are relevant.
The4.32 source has no failFast/canceled state or repeatedly.py, while its real
cache download/hash/restore API still requires the specified offline controls.
The4.36 source has the actual fail-fast, cacheTransfer and repeated-measurement
owners; malformed configuration traces also have the explicitly different
native outcomes fixed there. No historical source is silently upgraded or
claimed compatible by one successful import.

T011 separates the independent existing-owner tag-policy edit from CLI/library
integration. T005 retains its complete accepted FR009 responsibility by
consuming that exact policy; the joint T002–T005 producer still has no partial
delivery. T006 qualifies the final source containing both before T007 releases.
