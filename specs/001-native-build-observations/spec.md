# Feature Specification: Native build observations for shared feedback history

**Feature Branch**: `cas-native-build-observations`

**Created**: 2026-12-12

**Status**: Draft receiving implementation contract; no implementation task is complete.

**Input**: The assigned native Lean/Lake observation dependency of CAS core-first planning: publish the complete shared-feedback producer while preserving native behavior and all qualification requirements.

**Owner**: a separately assigned implementer in `dzackgarza/lean4`.

**Initial source**: `97c12b4b3a30da846df0acb6ea9bedffa21428ea` (`v4.37.0-rc2`).

## User Scenarios & Testing *(mandatory)*

### US1 — Observe a real native build without changing it

**Priority**: P1.

A QC caller selects the normal Lake library or CLI build path and receives
observations of the work that path actually executed. Its native result, cache
behavior, fail-level treatment, cancellation and outputs remain the same with
the observer disabled and enabled. Current-run measurements do not come from
saved logs or renewed result values.

**Why this priority**: The caller cannot compare or diagnose actual feedback
work without complete attributable observations and preserved native results.

**Independent Test**: Exercise the complete prepared native producer on the
fixed N01–N10 and N13 controls through both entrypoints. Compare original
results/artifacts with observation disabled and enabled, and inspect the
published records for the actual operations, reuse decisions and outcomes.

**Acceptance Scenarios**:

1. **Given** the same prepared native inputs, **when** the caller runs a cold,
   warm or invalidated build with observation enabled, **then** each actually
   executed constituent retains its own occurrence, dependencies, interval and
   outcome; native reuse does not become another execution, and outputs and
   native status agree with the disabled-observer control.
2. **Given** a failed, optional, canceled, suppressed or no-build operation,
   **when** the native path reaches its result, **then** the raw outcome and
   native policy disposition remain distinct and no unexecuted body acquires
   a fabricated interval.
3. **Given** interruption or failed event delivery, **when** the caller reads
   the history, **then** delivered observations and the actual native process
   outcome remain available, while incomplete history cannot pass acceptance.
4. **Given** an initial CLI or library invocation before any build context,
   **when** installation, environment or configuration work executes or fails,
   **then** the same run observes that actual work and any later selected jobs.

### US2 — Build and consume a real qualified producer release

**Priority**: P1.

A separate native implementer can build the first producer with the existing
CMake/Make route and a published shared recorder base. A fresh QC caller can
install the exact fork release and use its public observation interface. The
producer neither depends on the later QC core integration nor waits for an
upstream merge. Additional notebook pins are qualified before their own use.

**Why this priority**: The first caller needs an actually qualified producer
whose construction and dependencies are reproducible outside the author checkout.

**Independent Test**: Perform the complete N11 recorded bootstrap and native
qualification, then N12 from a fresh installed archive consumer, including N10
and the entire N13 configuration/lock matrix outside the producer checkout.
This independent installed-consumer execution is additional to T006's prior
producer qualification. Qualify each additional
compiler line through its actual receiving use; the initial core does not
assume cross-version compatibility.

**Acceptance Scenarios**:

1. **Given** the published common recorder and complete descendant observer,
   **when** the native implementer prepares and builds the selected source,
   **then** actual preparation and construction are recorded before their first
   use, with no dependency on the unbuilt Lean producer or later core integration.
2. **Given** the fully qualified final source and its archive, **when** a fresh
   caller imports and invokes the observation interface, **then** the exact
   source, compiler, libraries, interface and archive identities agree, the
   fresh installed tuple passes N10 and the entire N13 matrix as part of N12,
   and the original compiler/Mathlib profile is retained only after that real
   qualification.
3. **Given** an incompatible profile, changed asset or missing construction
   evidence, **when** release qualification is attempted, **then** it fails;
   any required complete compiler/dependency adoption is qualified explicitly
   before the affected consumer uses it.

### Edge Cases

Retain the exact native distinctions in N03–N09 and N11–N13: raw success with
a failing log policy; optional failure; no-build refusal; suppressed bodies;
failed cache/fetch/unpack; concurrent attempts versus memoized reuse; canceled
before entry versus interrupted after entry; unavailable recording; wrong or
incomplete dependency materialization; configuration failure before child
execution; and fresh-consumer incompatibility. The fixed cases below determine
their outcomes without replacing complete native qualification.

### Fixed native acceptance cases

| Case | Existing owner or new case in that family | Required observed and native result |
| --- | --- | --- |
| N01 Cold and warm build | `tests/lake/tests/trace`, new `buildObservations` control | First run executes the selected compilation/action once; unchanged second run reuses/replays as the native source actually chooses and executes no fresh body for the unchanged target. Each executed interval belongs to this run. A real two-object/two-library link retains both ordered input families through collectArray/bindM/mapM, renewal and completion before registration; a failed input retains both dependencies and the original failure. Dynamic returned-child and ensureJob outcomes are observed at their real boundaries. The transitive-import raw fold, exact wait/value census, extraDep sequencing and package/library/snapshot reuse retain actual input roles, including failure/cancellation, without changing native result/log merging or duplicating execution. Artifacts and exit statuses agree with observer disabled. |
| N02 Changed dependency | `tests/lake/tests/rebuild` | The existing dependency edit changes the executable's asserted output and rebuilds the invalidated work. Only actually executed native actions receive new measured intervals. |
| N03 Raw result versus fail-level log | `tests/lake/tests/logLevel` | Retain existing trace/info/warning/error and `--fail-level`, `--iofail`, `--wfail` assertions, including replay. A fail-level log can fail a raw-ok job; native fail-level disposition remains visible separately. |
| N04 No-build refusal | `tests/lake/tests/noBuild` | Before required work, `--no-build` exits 3 and produces no build artifact. After a real successful build it can return the existing up-to-date success. Refusal is not successful reuse. |
| N05 Fail-fast | `tests/lake/tests/failFast` | Without fail-fast, existing slow dependents run despite failure. With it, in-flight slowA finishes, while slowB/slowC/Slow bodies do not run as the fixture specifies. A canceled target is neither success nor failure and is not a bad import. No body interval is invented for a suppressed continuation. |
| N06 Optional failure | New `buildObservations` native fixture | A selected optional job returns an error while an independent required job succeeds. Export the actual optional error and native disposition; the whole build retains its native success. Repeat with the same failing job required and require native build failure. |
| N07 Actual cache/fetch/unpack | Existing `tests/lake/tests/cache`, `cacheTransfer` and `ltar` | Preserve their real local-cache, local-server transfer and archive cases: fetched modules produce the fixed artifacts, a corrupted on-demand fetch reports `hash mismatch`, a repeated cached fetch performs no new transfer, missing local outputs invoke real unpack/restore, and stale output hashes are not retained. Extend their real event assertions to distinguish each actual attempt, success, native refusal and source-build fallback. Record unpack outside an enclosing buildAction separately. |
| N08 Concurrent jobs and runs | New `buildObservations` native fixture | Run two real native builds with distinct run context and overlapping job names. Their identities, original outcomes and measured actions remain disjoint. Two actual racing fetchOrCreate attempts retain distinct producer identities and one authoritative stored winner; memoized reuse creates no duplicate execution. Native scheduling and outputs are unchanged. |
| N09 External interruption and observer failure | New `buildObservations` native fixture | Interrupt the known long-running native fixture after its actual start. Retain start and observed process termination; do not invent a terminal JobResult. A failing sink is visible, preserves the real native outcome and cannot pass complete-history acceptance. |
| N10 Library and CLI parity | New `buildObservations` library client plus native CLI invocation | Both entrypoints expose the same initial configuration/load and job/action/result contract for the same real fixture, including the existing library checkNoBuild path. No rounded CLI text or saved trace is used as the event source. |
| N11 First source bootstrap and non-Lake entry qualification | Existing release preset, CMake/Make and leanmake | With the independently published QC T002/T011 tuple, separately record exact native leantar/mimalloc/cadical preparation, including cold/reuse/failed/interrupted cases. Each separate OFF or ON root has its own verified mimalloc source at the literal mimalloc/src/mimalloc layout and its own absolute FetchContent override before configure; wrong pin, missing header/source or failed/interrupted materialization rejects preparation without an unobserved fallback. Preserve other verified inputs. Record each actual CTest test/fixture entry with unchanged selection and native disposition. T001 qualifies only supported non-Lake entries. Both the workspace-free native TOML CTest registration and documented focused wrapper wait for the complete T002–T005 producer; installation/root/environment setup is observed even when no workspace config or build job exists. Record actual stage0/stage1 configure, compiler-ID/try-compile work, compilation, archives, links and nested leanmake execution under the unchanged native commands/results and jobserver. The released QC lifecycle interface owns each actual start/outcome. Interrupt an entered generated compile/link command with the observer functioning: retain its actual signal/exit terminal and matched observed process lifetime; leave only a genuinely missing semantic endpoint unmatched, without a fabricated JobResult. A distinct observer-loss control preserves delivered records and rejects incomplete history. Fail recording/ingestion/publication after a completed command: preserve its true result and reject complete-history acceptance. Required records survive normal publication and fresh checkout without depending on CMake snippet cleanup. No previously built Lean observation release or QC T009 is required as an input. The complete registered suite, including pkg/misc_dir/Lake build paths, first executes at T006 after T002–T005; T001's independent entry qualification does not claim that closure. The existing harness also records actual compile/link/execute/interpret phases, conditional header work, direct non-Lake focused execution, the later prepared-LAKE wrapper with its outer configured load and nested config-free child, every entered TOML case, and all actual measurement/repetition invocations and true target exec/terminal observations, preserving the source-defined outputs/statuses and benchmark metric semantics. The complete source inventory also binds direct compiler/plugin paths and declared Markdown/docparse/server case owners. Cold/reused/failed/interrupted/disabled-phase and sink-failure controls are fixed in the design; preserve native ccache hits/misses, sharing and invalidation on an underlying compiler change, and distinguish perf failure before target exec from actual target nonzero/interruption; no outer interval substitutes for these constituents. |
| N12 Published consumer | Supported fork archive, separate Lake/original Lean profile and fresh real native client | Verify archive/source/compiler/Lake/library identities and import the observation API and original Mathlib artifact. Outside the producer checkout, execute N10 and the entire N13 acceptance matrix on this fresh installed tuple as part of N12; every cold/warm/changed/reconfigure, same-process header reuse, invalid configuration, contention/interruption, root/local-dependency, TOML/system-config and configured/workspace-free library/CLI control remains required. T006's prior producer-suite results do not discharge this independent installed-consumer execution. Preserve the original compiler/Mathlib tuple only after that actual qualification; otherwise qualify and explicitly adopt the complete affected tuple. The complete qualified dependency and its N10/N12/N13 controls are reproducible outside the author's checkout. Public leanc must compile/link with its actual configured compiler/flags and LEAN_CC unset, without access to private bootstrap views; any separately built archive has its own observed, qualified tuple. The actual published Linux x86-64 archive comes from the qualified ON stage2's existing install rules and tar/zstd format. The observed final-source build passes the complete native suite before packaging; root install must not silently choose stage1. Verify T005's maintained `cas-native-build-*` filter was included in T006's qualified source and leaves ordinary tags and branch/PR behavior intact; verify all actual workflow triggers, remote tag target and downloaded archive digest. Delivered tags/assets are not replaced. If platform immutable-release protection was already enabled, use it and record that fact; otherwise its absence is not a release blocker. No repository-wide setting change is required. Exact tag/asset identities, downloaded digests, no replacement and verified native/fresh-consumer qualification remain unconditional. Missing or altered assets, a wrong source/tuple, unresolved private paths, absent native acceptance or incomplete construction observations reject release. Fresh-client checks cannot retroactively validate its construction. Fixed tag controls are an actual `cas-native-build-<full commit>` tag (reserved), `v4.37.0-rc2` and `release-check` (ordinary tag behavior preserved), plus master push and pull request (unchanged original selectors). |
| N13 Configuration and workspace before jobs | New buildObservations configured CLI build/env and library load controls, existing manifest/postUpdate/reservoirConfig/translateConfig fixtures | Execute the fixed cold/warm/changed/reconfigure, same-process header-cache, invalid-source, interruption/concurrent-lock, root/local-dependency and TOML/system-config cases. Each actual blocking trace-lock acquisition has its own interval including contention; the nonblocking configuration try-lock retains its actual acquired/refused/error result. Interrupted acquisition has no fabricated success or semantic end. Before release or interruption, the fixed Linux fixture must independently observe the actual blocked FLOCK request with the correct native PID, READ/WRITE mode and trace device/inode in /proc/locks. A pre-call start alone is insufficient. No extra production lock, handshake or timing threshold is permitted. Preserve native results, cache files and lock order; distinguish import/evaluation from elaboration/write. Context reaches setup before BuildContext and later jobs; outer process timing cannot substitute for it. |

N07 extends the pinned native cache and archive owners and their existing local
fixtures; it must not access external services merely to produce a timing event.
The complete relevant existing Lake suites and the repository's
mandatory source build and test gates remain required.


## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Expose one optional public native observation configuration and
  typed event interface for both library and CLI builds. Use the existing
  runner, jobs, context and monitor. No replacement scheduler, copied runner,
  background supervisor, history store or category-semantic payload is introduced.
- **FR-002**: Retain original producer-occurrence identity and both input
  dependency families through pure joins, maps, casts, renewal and late
  registration. The actual producer identity exists before synchronous
  execution or asynchronous submission; registration later supplies its native
  target/caption/optional association. A dynamic returned child and each
  actually racing creation remain distinct from the stored winner and later
  memoized reuse. Export original terminal outcomes before display filtering.
  A queue poll, final-store scan or caption/key merge cannot satisfy this
  requirement. Pure joins do not invent execution spans. Preserve actual
  references across native raw Task bridges and consumer-to-producer
  associations before every native wait/value extraction, including snapshot
  reuse and failed/canceled inputs; retain existing wait APIs and semantics.
- **FR-003**: Record actual fresh-action start and finally outcome at execution,
  using the native monotonic clock. Registration, dependency waiting and
  execution are distinct. A body canceled before entry has no execution span.
  Unfinished work has no invented end or duration.
- **FR-004**: Preserve both raw result and the native monitor disposition under
  the selected fail level and optional flag. Failure-level logs, raw errors,
  cancellation, optional failure, fail-fast and no-build refusal retain their
  actual meanings and exit statuses.
- **FR-005**: Observe actual build, cache lookup, replay/reuse decision, artifact
  fetch, unpack and restore work at their existing boundaries. A cache attempt
  is distinct from its successful reuse. A saved log or sampled aggregate is
  never reported as new execution. The observation coverage is the executed
  native build steps and declared public/nested feedback calls, not every
  internal function.
- **FR-006**: Library and CLI export the same native event meaning. CLI export
  includes unfiltered identities/results and true executed intervals without
  rounding away short or zero-resolution observations. It does not change
  normal diagnostics, selectors, output artifacts or the native build result.
  Export failure is explicit and cannot pass complete-history acceptance.
- **FR-007**: The separate QC owner alone normalizes, correlates, reads and
  publishes shared history. Its independently published T002 common interface
  and complete T011 descendant observer precede the native producer's first
  setup/build/check. T011 follows T002 without waiting for native Lean, QC
  T006/T009, CAS T172 or the later Cargo implementation.
  Native T001 declares the pinned bootstrap/test owners' relevant environment
  names before first use; T005 extends that selection through actual Lake
  setup and child invocation. Actual child-specific inputs, unset/empty state,
  initial native launch errors and native output are preserved through the
  released QC interface without persistent raw environments. Nested CTest,
  helper and CLI entries inherit one active QC011 observer and use QC002
  semantic ingress; standalone supported entries establish only their one
  observer. Qualify both actual routes and the fixed distinct-child controls
  in the design without a new recorder, tracer or command interpretation.
  QC002 acknowledges owned root/native-semantic starts before invocation;
  QC011 observes actual descendant lifecycle asynchronously without delaying
  each child for an acknowledgment. The native caller retains its original
  wait/result/group-cleanup and return boundary without joining observer drainage;
  the same QC reader owns any continuing observations as pending history.
  Missing/dropped/truncated events or sink failure prevent complete-history acceptance. Bootstrap invokes the unchanged native
  CMake/Make/leanmake commands and preserves real outcomes and recording
  failures separately. Preserve every actual exit/signal terminal, including
  interrupted processes; only genuinely missing required endpoints remain
  unmatched. No terminal JobResult is fabricated for a semantic body that did
  not return. Fully recorded native negative controls retain their failure and
  may satisfy history completeness; failed ingestion/publication may not. CMake diagnostic
  snippets are not the authoritative lifecycle source. No QC T006/T009 input,
  replacement scheduler or manual stage0 edit is permitted. The selected route
  records actual pinned leantar/mimalloc/cadical acquisition/preparation before
  configure, including cold, reuse, failure and interruption. Native CTest
  case/fixture entries and the focused runner use the same base. Complete
  QC011 observation supplies unchanged external compilation/linking, generated/
  interpreted execution and other child lifetimes. Native semantic hooks supply
  actual source/before/after fixtures, case assertions, conditional header reuse,
  measurement/repetition and declared TOML outcomes missing from that stream.
  Do not wrap already observed external commands to repeat process coverage.
  Both the workspace-free native TOML CTest registration and prepared-LAKE
  focused wrapper wait for the complete T002–T005 producer. The former still
  performs CLI installation/root/environment setup; the latter additionally
  loads tests/lake's configuration. Invalid environment JSON may fail before
  child spawn and must retain its actual semantic outcome. No hidden
  preparation may precede recording. Measurement/repetition uses the released in-process
  native-event ingress without a new child, perf wrapper or altered native
  metrics/trimming. Complete shared descendant observations separately establish
  perf's actual target exec and exit/signal, including failed-before-target,
  nonzero and interrupted controls. Keep the real CMake compiler and native
  ccache identity/policy unchanged; verify ordinary hit/miss and real compiler
  upgrade invalidation with no compiler view. Cover the actual selected/direct driver
  inventory, including pkg/misc_dir and Lake helper bypasses, Markdown/docparse/
  server case owners and native benchmark constituents. T001 qualifies recorded
  bootstrap and supported non-Lake entries. T002–T005 are one complete native
  producer: no child is delivered before its complete candidate passes the
  joint required checks. Every actual Lake invocation, then T006's full
  registered suite and package/build paths, follows that producer. Preserve every original
  final test, selection, property and outcome. Existing lakeprof/trace_timings
  diagnostics remain; reconstructed output timestamps do not supply native events.
  When selected by its native benchmark route, qualify the existing Lake
  build benchmark through the documented separate ON stage chain using the
  complete observed OFF-stage1 producer; preserve its actual stage2/stage3,
  LAKE_EXTRA_ARGS, wrappers and native metrics. Every selected or originally
  mandatory benchmark remains required. Independently, the initial archive
  always requires the qualified ON stage2 and its full registered native suite.
- **FR-008**: Native observation controls run through the existing native test
  family and actual library/CLI entrypoints. They compare observer-disabled and
  observer-enabled native outcomes and files. No scenario echo or fabricated
  callback stream stands in for real executed work.
- **FR-009**: Publish an exact fork source tag and compatible native archive
  through the supported fork build/release route. The delivered tag target
  and assets must not be replaced. First qualify fork Lake and
  its own libraries with `LAKE_OVERRIDE_LEAN=true` and `LEAN_SYSROOT` selecting
  the unchanged original 4.37.0-rc2 Lean/Mathlib tuple. Record source, native
  interface, actual compiler/Lake/library identities, archive digest and the
  successful fresh-consumer import and Mathlib artifact reuse. Outside the
  producer checkout, the fresh installed tuple must execute N10 and the entire
  N13 acceptance matrix as part of N12, including every warm/reconfigure,
  same-process cache, invalid-configuration, lock-wait/interruption, local
  dependency and configured/workspace-free library/CLI case. The prior T006
  producer suite remains separately mandatory and cannot discharge this
  installed-consumer qualification. If that profile fails, qualify the complete
  affected compiler/dependency tuple
  and make every rebuild/adoption input explicit at the consuming owners before
  use. No hash override, assumed ABI compatibility or silent compiler switch
  is permitted. Build-time compiler observation views must not become a
  distributed public leanc default. Qualify its actual compiler/flags outside
  the producing worktree without private recorder views and without using
  LEAN_CC to mask a wrong embedded compiler. A local commit or intended future
  API is insufficient.
  The initial Linux x86-64 archive is installed from the actual qualified
  OFF-to-ON stage2 with the existing CMake install and tar/zstd operations.
  The same exact source passes the full native suite before packaging; any
  separate archive build has its own complete recorded construction.
  T005 owns the existing-ci namespace policy for `cas-native-build-*` before
  T006 qualifies the final source. T007 consumes that qualified policy/source
  and owns the exact remote tag and normal verified-tag release publication.
  If platform immutable-release protection was already enabled, use it and
  record that fact. If it was not enabled, its absence is not a release blocker;
  no repository-wide setting change is required. Exact tag/asset identity,
  downloaded digest, no-replacement and complete native/fresh-consumer
  qualification remain unconditional. Preserve all ordinary upstream workflow
  behavior and native acceptance; no stock multi-platform/Cargo tag build,
  disabled Actions, token suppression or later archive test substitutes for
  this observed construction. Require the fixed N12 release controls and
  declared native Linux ABI/shared-library qualification.
- **FR-010**: Qualify additional compiler revisions only at their actual
  receiving use. Preserve the notebook's existing 4.32 pin and its original
  feature001 T004 4.36.0-rc2 obligation; their native qualifications do not block
  the first core release. Do not claim cross-version binary compatibility.
- **FR-011**: Retain the actual incomplete/interrupted observations and process
  outcome under ordinary authorized record publication. Do not fabricate a
  completed job for external termination. Native observation failures and
  native computation outcomes remain separately inspectable.
- **FR-012**: Start the same optional observation context before actual CLI
  installation discovery and root/environment computation, or the library's
  corresponding initial work, including workspace-free env. Carry it through
  LoadConfig, root/dependency configuration and Workspace into BuildContext,
  including checkNoBuild. Observe actual installation/environment/config
  selection, import/elaboration/evaluation/write, cache choice and dependency
  materialization through existing CLI build/env and library entries. Preserve
  locks, native errors, configuration defaults, trace/artifact states and
  selected update behavior. Observe each existing shared/exclusive trace-lock
  acquisition at its actual blocking call and the distinct nonblocking
  configuration try-lock, including contention, refusal and interruption.
  Preserve ordering and native cleanup; no new lock or retry is introduced.
  Later build events cannot fabricate earlier work.


### Key Entities

- **Run context**: the actual invocation, source revision, prepared environment
  and selected native inputs used to correlate this run's work.
- **Producer occurrence**: one native producer with ordered input roles,
  consumer associations, late target metadata and its actual result.
- **Observed operation**: an entered native body, action or configuration step
  with its captured start and actual end, or a retained unfinished start.
- **Native disposition**: the original raw result and any separately applied
  fail-level, optional, cancellation or no-build policy.
- **Qualified release tuple**: the exact source, public interface, native
  compiler/Lake/libraries, archive identity and demonstrated consumer profile.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: For every fixed acceptance family, the caller can identify all
  required executed constituents, their real causal associations and outcomes;
  reused or unexecuted work is distinguishable without invented execution.
- **SC-002**: Enabling observation preserves the tested native statuses, files,
  diagnostics, selections, scheduling semantics and cache behavior.
- **SC-003**: Native failure/signal, unfinished semantic work and recording
  completeness remain distinct. Preserve actual observed terminals and native
  negative outcomes without fabricated JobResults. Complete recording of a
  native negative control can pass history acceptance; genuinely missing
  required observations or failed delivery cannot.
- **SC-004**: A fresh consumer outside the producing checkout obtains the exact
  qualified producer, imports its public interface and completes N12, including
  N10 and the entire N13 matrix on that installed compatible tuple. Passing only
  an initial configured entry or the earlier producer suite is insufficient.
- **SC-005**: The first preparation/build/check is observed through its actual
  released prerequisites; the producer's initial release and later compiler
  qualifications complete without circular dependency on their consumers.

## Assumptions

- The selected source is the maintained fork at the pinned upstream revision.
  Existing native commands, scheduler, caches and public outcomes remain
  authoritative; observation is an optional capability with unchanged disabled
  behavior.
- The initial delivered platform is the qualified Linux x86-64 route fixed in
  the accepted design. Additional compiler lines retain their separate actual
  notebook obligations and are qualified before use.
- AI feature000 T001 supplies the shared contract; QC feature000 T002 and T011
  supply the complete implemented recorder and process-observer interface before
  this producer's first execution. The consumer uses their declared interval and
  context semantics; it does not implement another observer or history store.
- The feature covers actual feedback constituents at their native owners.
  Internal functions outside those declared boundaries are not inferred to be
  individual operations.

## Scope and owner handoff

The dependency graph is [dependencies.dot](dependencies.dot). QC T006 consumes
the complete T007 producer; QC T009 then supplies the actual first-core callers.
The CAS core gate and all downstream mathematics retain their existing meaning.
This feature does not turn timing work into evidence that functorial transport
or a mathematical leaf has been implemented.

[Source investigation and alternatives](research.md) fixes the native source
owners and complete acceptance. The subsequent native planning stage assigns
the eight implementation tasks and their exact checks. Writing this
specification completes none of those implementation obligations.
