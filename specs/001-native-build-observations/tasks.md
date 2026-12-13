# Tasks: Native Lean and Lake build observations

**Owner**: a separately dispatched implementer in `dzackgarza/lean4`.

**Input**: [spec.md](spec.md), [plan.md](plan.md), the fixed source investigation
in [research.md](research.md), and the independently published AI000 T001 / QC000
T002 base and complete T011 descendant observer. Every implementation checkbox remains unchecked.

Before any first setup, source build or check, consume that actual published tuple
and record the run with its canonical pending/publication route. Native
bootstrap is a producer of QC T006/T009, so neither later task is its input.
The coordinator dispatches a separate QC implementer; this worker does not
implement another repository's adapter or claim its completion.

The exact dependencies are in [dependencies.dot](dependencies.dot). All test
cases below are the fixed [N01–N13 acceptance](spec.md#fixed-native-acceptance-cases),
not new substitutes for the complete original requirement. Every unit writes
its real feedback evidence through `records/timing/`.

## Milestone L1 — Complete native observer on the selected source

### Unit 1: T001

Paths: CMakeLists.txt, CMakePresets.json, src/CMakeLists.txt, src/cadical.mk, src/stdlib.make.in, src/lean.mk.in, tests/CMakeLists.txt, tests/with_env.sh.in, tests/util.sh, tests/measure.py, tests/repeatedly.py, tests/compile/run_test.sh, tests/compile/run_bench.sh, tests/build_lean_header_snapshots.sh, tests/markdown_conformance/runner.lean, tests/docparse/run_test.lean, tests/misc/**, tests/misc_bench/**, tests/misc_dir/**, tests/pkg/**, tests/bench/**, tests/lake_bench/**, tests/async/**, tests/lint.py, doc/examples/compiler/**, tests/verif/**, src/Lean/Server/Test/Runner.lean, script/benchReelabRss.lean, doc/make/**, specs/000-feedback-loop/spec.md, :(glob)records/timing/**

- [ ] T001 [US2] Establish the complete first-producer bootstrap and fixed native
  acceptance controls on source `97c12b4b`. Consume the separately published QC000
  T002/T011 tuple before the first setup/check. Use the existing CMake release preset,
  Unix Makefiles, its non-LLVM default and supported USE_LAKE=OFF leanmake route.
  Preserve actual CMAKE_C/CXX_COMPILER, native ccache/launcher policy, archive
  tools, shell flags and Make/leanmake commands. Use the complete published
  descendant observer for real compiler-ID/try_compile, generated and nested
  process execution; no compiler/archive/shell view or second runner is added.
  Keep original argv, context, signals, jobserver descriptors and native results.
  Verify real cache hit/miss/sharing and normal invalidation when the underlying
  compiler changes with observation settings unchanged. A hit has no compiler
  child. Native semantic/command events use the same shared ingress; record
  actual delivery/loss/sink failures separately. Required history does not
  depend on CMake snippet callbacks or cleanup. Use the actual qualified QC
  revision/API; the old exit-only hook timer is not this capability.
  Before first use, own the exact [native relevant-input selection and one
  inherited observer](research.md#native-relevant-inputs-and-one-inherited-observer).
  Publish that selection through the existing QC context, including actual
  generated TEST_VARS and prepared compiler/Make inputs. Qualify distinct
  child LEAN_CC contexts on the actual generated leanc route, native initial
  launch errors versus a real exit1, and the root-to-CTest/helper route.
  Case entries and justified native semantic hooks inherit QC002 context
  beneath the same QC011 observer. Ordinary external commands keep their
  existing calls: QC011 already supplies their complete process coverage.
  Preserve raw-value removal, argv/output and jobserver; add no second
  observer, per-command wrapper, context protocol or recursive tracer.
  Before configure, record the pinned leantar download/check/extract, mimalloc
  checkout and complete cadical acquisition/native cadical.mk build at their
  actual command boundaries. Supply the exact native prepared-input paths,
  all three cadical artifacts and unchanged compiler/cache/PIC/visibility/linker
  flags; qualify cold/reuse/failure/interruption for each, with no silent fallback.
  This complete preparation applies to each separate build root. Materialize
  or verify reuse of the pinned mimalloc source at that root's literal
  `mimalloc/src/mimalloc` path and bind its own absolute FetchContent override
  before configure. A recorded local clone from the verified OFF checkout is
  valid for the later ON root; the old absolute override alone is not.
  Verify commit/source/header/runtime files, preserve the other prepared
  inputs, and reject wrong/missing or interrupted inputs before configure.
  Qualifying this preparation does not invoke a later Lake build.
  Add only the optional QC semantic case-entry prefix at the five actual
  CTest registration sites and focused entry, preserving command boundaries,
  selection/cwd/fixture/properties and CTest disposition. QC011 supplies raw
  child signals and ordinary direct/delegated process executions unchanged.
  Native hooks in util.sh's case/assertion/source/before/after owners and the
  header reuse/measurement owners supply facts absent from those records.
  Do not rewrite direct Lean/leanc/plugin/compiler calls merely for process
  observation. Preserve capture/echo/redirections and native expected checks. The direct non-Lake with_stage1 route uses
  the same recorded entry. T001 does not invoke Lake, including the native TOML
  registration or focused wrapper: even workspace-free env needs the complete
  initial installation/root/environment observer. The coupled T002–T005 unit
  owns their Lake initial-context/case/assertion companions, with both
  unchanged TOML routes retained at T006. Close the non-Lake source inventory:
  QC011 records direct compiler/generated-program paths unchanged; native
  Markdown/docparse/server/benchmark and fixture hooks provide their declared
  case/phase/result facts which process observation cannot supply. Any selected branch invoking Lake
  waits for that complete producer; no original branch or final test is dropped. Preserve stage paths, shell/capture
  semantics, optional native selections and native case outcomes. Do not count
  delegated helper layers as separate executions or instrument arbitrary
  runtime functions. Keep existing lakeprof/trace_timings consumers unchanged.
  Integrate the shared in-process native-event ingress in measure.py and
  repeatedly.py: no new recorder child, wrapper after perf --, changed argv,
  moved timer/resource reads, changed capture or altered aggregation/trimming.
  The already active shared observer supplies actual perf descendants and target
  exec/exit/signal, with command/input attribution. Require no target execution
  when perf fails before target exec; distinguish actual target nonzero or
  interruption from perf and subsequent driver/JSON/write outcomes.
  Preserve discarded samples as actual invocations; keep child success distinct
  from later driver/metric/record failure. Use the exact cold/reused/disabled/
  failed/interrupted/compiler/header/direct-non-Lake-focused/measurement
  controls in research, including TEST_REPEAT=3 with one high/low sample
  dropped. Compare the generated test manifest modulo only that prefix.
  T001's independently complete bootstrap/non-Lake entry qualification does
  not invoke Lake or execute/close the full registered suite. Every actual
  Lake path, including workspace-free TOML env, waits for the complete
  T002–T005 producer; the complete suite and both TOML routes execute at T006. Use exact CTest pass/failure,
  fixture suppression, skip77, signal/timeout/descendant, concurrent-selection,
  path-space and recorder-failure controls from research.
  Preserve actual distributed LEANC_CC and stage forwarding;
  no private recorder path may become public leanc's default.
  Preserve every required later native buildObservations/N01–N10/N13 control
  for the complete T002–T005 producer and T006 suite. T001's bootstrap results
  cannot stand in for those checks or a native observation release.
  **After**: AI000 T001; QC000 T001, independently published T002 and complete T011.
  QC011 itself consumes T002, not native Lean, QC006/009, CAS172 or Cargo.
  **Acceptance**: N11's recorded bootstrap and independent non-Lake entry
  qualification complete using that actual shared tuple, with the fixed
  compiler/header/plugin/Markdown/non-Lake-focused/measurement controls.
  Their actual constituents
  and interruptions have durable records and unchanged native outcomes. T006
  retains complete suite/build-event acceptance after T002–T005. An interrupted
  generated command with a delivered signal terminal has a matched process
  lifetime; only genuinely missing semantic endpoints remain unmatched.
  The separate observer-loss/failed-ingestion control preserves the actual
  native result, forbids fabricated JobResults and fails history completeness. Recursive concurrent
  Make keeps its actual jobserver behavior. No QC T006/T009 dependency, manual stage0
  edit, new build runner or unsupported Ninja substitution exists.
  **Explicit preparation/bootstrap acceptance**: documented `cmake --preset release -DUSE_LAKE=OFF`
  with the stated supported inputs after recorded preparation, then
  `make -C build/release` under configured parallelism. These builds are outside
  the focused loop. **Focused selector**: the documented existing non-Lake
  `tests/with_stage1_test_env.sh tests/elab/run_test.sh grind_indexmap.lean`
  under feedback000's sourced process bound and the published QC route.
  This actual source case imports Std.Data.HashMap and
  Lean.LibrarySuggestions.Default; it does not invoke Lake. The full fixed
  bootstrap/constituent matrix remains required, not replaced by this selector.
  **Private checkpoint**: retain the exact red observations, then use ordinary
  `git commit` with configured hooks. Publication uses ordinary `git push` with
  configured hooks after the workflow's required review; red controls are not
  represented as implementation completion.

### Unit 2: T002, T003, T004, T005 — Complete native observation producer

Paths: .github/workflows/ci.yml, doc/dev/**, src/lake/Lake/Util/Observation.lean, src/lake/Lake/Build/Context.lean, src/lake/Lake/Build/Job/Register.lean, src/lake/Lake/Build/Job/Basic.lean, src/lake/Lake/Build/Job/Monad.lean, src/lake/Lake/Build/Store.lean, src/lake/Lake/Build/Index.lean, src/lake/Lake/Build/Topological.lean, src/lake/Lake/Build/Fetch.lean, src/lake/Lake/Build/Run.lean, src/lake/Lake/Build/Module.lean, src/lake/Lake/Build/Package.lean, src/lake/Lake/Build/Library.lean, src/lake/Lake/Load/Config.lean, src/lake/Lake/Load/Workspace.lean, src/lake/Lake/Load/Resolve.lean, src/lake/Lake/Config/Workspace.lean, src/lake/Lake/CLI/Main.lean, tests/lake/tests/buildObservations/**, :(glob)records/timing/**, src/lake/Lake/Build/Common.lean, src/lake/Lake/Load/Package.lean, src/lake/Lake/Load/Lean.lean, src/lake/Lake/Load/Lean/Elab.lean, src/lake/Lake/Load/Lean/Eval.lean, src/lake/Lake/Load/Toml.lean, tests/lake/tests/failFast/**, tests/lake/tests/logLevel/**, tests/lake/tests/noBuild/**, src/lake/Lake/Config/Cache.lean, tests/lake/tests/cache/**, tests/lake/tests/cacheTransfer/**, tests/lake/tests/ltar/**, tests/lake/tests/trace/**, tests/lake/tests/rebuild/**, src/lake/Lake/CLI/**, src/lake/Lake/Load/**, src/lake/Lake.lean, src/lake/README.md, tests/lake/run_test.sh, tests/lake/tests/common.sh, tests/lake/tests/toml/Test.lean, tests/lake/examples/**, tests/lake/tests/**, src/lake/Lake/Util/**, src/lake/Lake/Config/Env.lean, src/lake/Lake/Config/InstallPath.lean

**Assignment and boundary**: assign all four existing child IDs to one separate
native implementer as this complete unit after T001. Preserve each child's
distinct implementation responsibility below. Use the supported OFF source
build while authoring the complete context/identity, execution, cache and
initial CLI/library export. Before the first actual Lake CLI/library check,
all four must be implemented in the selected candidate. No child is marked
delivered before that complete candidate passes their entire joint required
acceptance. The internal input order is implementation order, not an earlier
partial-release gate.

**Joint acceptance**: every child clause below remains binding, including
N01–N10/N13's actual body, identity, setup, failure, cancellation, interruption,
cache and sink controls. The smallest existing native component cases provide
focused feedback from that complete candidate; T006 retains the full original
suite and both actual TOML routes. Neither surrogate events nor a direct Lean
substitution qualifies the required Lake entrypoints. Use the published QC
tuple for all actual feedback, with unchanged native results and budgets.

**Private checkpoint/publication**: retain actual source and native selector
results for this complete unit, then ordinary git commit with configured
hooks. Required independent review and the applicable native gates precede
ordinary git push. An earlier child's authored code is not claimed delivered
on an incomplete initial-entry observer.

#### T002 implementation responsibility

- [ ] T002 [US1] Add the optional typed public observer configuration at the
  existing build context, with shared types in the proposed low-level
  Lake.Util.Observation module independent of Load/Build, and optional
  run-scoped producer/dependency references
  on Job outside the renewed JobState. Preserve them through pure mapResult,
  map/cast/toOpaque/caption operations and renewal. zipResultWith retains both
  ordered input families; zipWith/add/mix and list/array/vector collections use
  that same rule. Allocate a producer occurrence in the existing IO context
  before sync execution or async/mapM/bindM submission, while pure joins retain
  their original Task operations and create no build-body span. Preserve a
  bindM returned child's actual references and the incoming dependencies.
  The returned mapM/bindM Job carries its own stable continuation identity
  allocated before scheduling, not only copied input references.
  Associate late registration with work which may already have finished.
  Observe each actual racing fetchOrCreate attempt separately and attach the
  authoritative BuildKey result to the store winner; memoized reuse does not
  repeat its execution. Observe original terminal results before display
  filtering, preserving raw result and native monitor disposition separately.
  Preserve Module.collectImportsAux's exact raw Task fold through existing
  Job composition or explicit reference propagation, retaining its callback,
  sync flags, order and custom bad-import/log behavior. Add one internal
  effectful consumer-association operation at each exact native wait/value
  site in research before unchanged extraction, including error/None/cancel.
  Cover snapshot and memoized Jobs, extraDep's deliberately blocking await,
  Package/Library pure returns, dynamic bindM children, ensureJob and root/
  query handoffs. Do not change the public wait APIs or infer references from
  getTrace. The same optional context begins at the CLI invocation before
  CliM.run/findInstall?, then reaches mkLoadConfig root resolution and
  Env.compute. Library callers supply it before their corresponding setup.
  It flows through LoadConfig, Workspace.Raw and dependency configs to
  BuildContext and checkNoBuild's internally constructed configuration.
  Do not poll/drain the monitor queue or replace scheduling.
  **After**: T001. **Acceptance**: N01/N03/N06/N08 identify every actual selected
  original producer once per observation kind, preserving both linkObjs and
  linkLibs families, repeated input roles, renewal, late registration, dynamic
  children and actual racing attempts/winner; native outputs/results remain
  equal with the observer disabled and enabled. The source-fixed transitive/
  precompile-import, snapshot, extraDep and package/library controls preserve
  actual consumer roles on cold/memoized/failed/canceled paths, with no duplicate
  execution or changed blocking behavior. A real initial-load library client
  proves context propagation into later build/checkNoBuild; T003/T004 retain
  their own complete lifecycle/cache acceptance.
  **Focused commands**: native `tests/buildObservations` and `tests/logLevel`
  through `LAKE=<actual-stage1-lake> bash tests/lake/run_test.sh`.
  **Private checkpoint/publication**: pass the documented source build and these
  actual controls before ordinary `git commit`; retain unchanged configured
  commit/push hooks and publish only after required native review.

#### T003 implementation responsibility

- [ ] T003 [US1] Observe real native producer/body/action start and finally
  outcome using T002's identities at the existing execution boundaries:
  synchronous action entry, actual async/mapM/bindM body entry, ensureJob's
  selected FetchM producer before registration, and buildAction. Observe actual
  CLI installation discovery, root/environment computation and configuration
  resolution/import/elaboration/evaluation/write and selected
  dependency-materialization bodies before BuildContext with T002's context.
  At importConfigFile's exact shared/exclusive trace-lock calls, measure actual
  acquisition including contention; separately observe the nonblocking
  configuration try-lock's true/false/error result. Preserve the existing
  unlock/acquire order, cleanup and native failure/interruption; an interrupted
  acquisition has no fabricated acquired endpoint. Add no lock, retry or
  scheduling change. Preserve native errors and artifact writes. Keep dynamic
  child linkage, pure-join dependency families and pre-registration completion;
  a registration timestamp never substitutes for execution start. Preserve
  actual raw JobResult plus the monitor's
  `failLv`, optional and cancellation disposition: a fail-level log can fail a
  raw-ok result, optional error does not automatically fail the whole build,
  and genuine failure takes precedence over cancellation. A continuation
  canceled before entry has no body start. Preserve no-build refusal and its
  exit 3; external termination preserves every actual process terminal and
  leaves only a genuinely missing semantic endpoint unmatched, rather than
  fabricating a JobResult or duration. **Implementation inputs**: T002 within this same complete unit; no preceding child-release claim.
  **Acceptance**: N03–N06/N09 pass with original fixtures' actual statuses/files,
  including fail-fast's completed slowA and suppressed slowB/slowC/Slow bodies,
  sync/async completion before registration, actual ensureJob failure, and both
  pure-join dependency families without fabricated join-body timings. N13's
  real cold/invalid/interrupted library configuration bodies and acquisitions
  have actual starts/outcomes. Its fixed holder/release controls require the
  actual /proc/locks blocked FLOCK request matched by native PID, mode and trace
  device/inode before holder release or interruption. Pre-call starts alone
  cannot qualify contention. Preserve shared/exclusive wait, immediate native
  try-lock refusal/error, cold acquisition and actual interrupted outcomes,
  without changing cache/lock/file behavior or adding a production handshake
  or timing threshold.
  T004 adds cache choices and T005 the public CLI route.
  **Focused commands**: native `tests/buildObservations`, `tests/failFast`,
  `tests/logLevel` and `tests/noBuild` through the existing runner and actual Lake.
  **Private checkpoint/publication**: documented source build and focused cases
  pass before ordinary commit; unchanged configured hooks and native review
  precede ordinary push.

#### T004 implementation responsibility

- [ ] T004 [US1] Add native observations at actual cache lookup, trace
  reuse/replay, download, archive unpack and restore boundaries. In particular,
  retain unpack work outside `buildAction` and distinguish a failed reuse
  attempt from subsequent actual source work. Include actual config-olean
  reuse versus fresh elaboration/write and same-process header-environment
  cache hits/misses; warm import/evaluation is still real work. Preserve trace
  options, source hashes, force-reconfigure and original lock/cache states. Extend the existing offline
  cache/cacheTransfer/ltar controls without external-service requirements.
  **Implementation inputs**: T003 within this same complete unit; no preceding child-release claim. **Acceptance**: N01/N02/N07 pass: unchanged targets perform no
  fresh body; changed dependency produces its fixed new result; corrupted
  on-demand transfer reports `hash mismatch`; cached transfer is not repeated;
  required unpack restores actual artifacts without stale hash retention.
  N13's warm/changed/reconfigure and same-process cache controls also pass.
  Timings always belong to this run, never to a replayed log.
  **Focused commands**: native `tests/trace`, `tests/rebuild`, `tests/cache`,
  `tests/cacheTransfer`, `tests/ltar` through the existing runner and actual Lake.
  Existing fixture prerequisites must be prepared; a skipped required transfer
  fixture does not satisfy this task.
  **Private checkpoint/publication**: documented source build and all named
  cases pass before ordinary commit; preserve configured commit/push hooks and
  required native review.

#### T005 implementation responsibility

- [ ] T005 [US1] Expose the same optional native observation contract through
  existing public library configuration and native CLI export from the
  invocation before CliM.run/findInstall? and mkLoadConfig/Env.compute,
  including workspace-free env, configured build/env, loadPackage and
  checkNoBuild. A late build-only observer does not claim earlier setup. Preserve native
  normal diagnostics, arguments, artifacts and exit results. Emit unfiltered
  identities, actual outcome distinctions and unrounded monotonic observations;
  expose a sink/export failure separately without changing a native mathematical
  result or silently satisfying full-history acceptance. Document the exact
  supported caller and export invocation at its real public owner. QC remains
  responsible for normalized storage and publication.
  At the existing `.github/workflows/ci.yml` owner, reserve only the dedicated
  `cas-native-build-*` tag namespace with ordered `['*', '!cas-native-build-*']`.
  Preserve every ordinary tag, branch, PR, merge, dispatch and schedule selector,
  and verify the actual all-workflow trigger inventory. Include this source
  policy and reusable release instructions in the complete producer before
  T006's exact-final-source qualification. T007 consumes this policy; it does
  not first edit it after T006. The fixed reserved-tag, v4.37.0-rc2,
  release-check, master-push and pull-request selection controls remain
  mandatory. No workflow is disabled and no native acceptance is skipped.
  **Implementation inputs**: T004 within this same complete unit; no preceding child-release claim.
  **Acceptance**: N08–N10 run a real library client and CLI against the same
  fixture; their event semantics agree, concurrent contexts remain disjoint,
  and actual interruption/sink failure remains visible. N13's full configured
  CLI/library cases, root/local dependency and TOML/system-config choices pass
  with the exact native outputs/errors, trace/olean state and lock behavior.
  Workspace-free env still records actual installation/root/environment
  selection; literal LAKE_PKG_URL_MAP=`{` produces its native invalid-JSON
  setup failure before child spawn, with no invented Lean or case execution.
  Extend source-derived relevant-input selection and inherited context through
  Env/InstallPath. CLI.env and ordinary external helpers retain their actual
  spawn/wait calls; QC011 observes those children. Existing native initial
  setup and declared-case hooks supply semantic facts absent from the process
  stream. Use the env fixture's equal-argv/cwd, distinct LEAN_CC printenv cases,
  including unset/empty. One inherited observer preserves native spawn errors,
  shell statuses and output without redundant command wrappers or retracing.
  **Focused command**: native `tests/buildObservations` through the existing
  runner with both real entrypoints exercised inside that fixture.
  **Private checkpoint/publication**: documented source build and those controls
  pass before ordinary commit; configured hooks and required review precede push.

### Unit 3: T006

Paths: CMakeLists.txt, CMakePresets.json, src/CMakeLists.txt, src/cadical.mk, src/stdlib.make.in, src/lean.mk.in, src/lake/**, tests/**, src/Lean/Server/Test/Runner.lean, script/benchReelabRss.lean, doc/examples/compiler/**, doc/make/**, .github/workflows/ci.yml, doc/dev/**, :(glob)records/timing/**

- [ ] T006 [US1] Complete the native regression/conformance run for N01–N11 and N13,
  repair each defect at its existing owner and pass the full relevant Lake and
  upstream mandatory build/test gates. Compare observer absent/present native
  results, files, cache decisions, cancellation and fail-level semantics; the
  observation feature may not change them. Required interrupted/optional/cache
  cases actually execute, rather than being skipped or inferred from other
  cases. After the complete T002–T005 unit, run both the actual registered
  tests/lake/tests/toml/test.sh case and unchanged prepared-LAKE focused
  wrapper, retaining their distinct initial setup/load and declared-case
  observations, including invalid setup before spawn. This is the first
  complete registered-suite execution after the producer is available:
  preserve every original pkg/misc_dir/Lake build path,
  helper bypass, declared case and benchmark/fixture owner in the source census.
  Include pkg/builtin_attr's real build, every pkg/rebuild edit/build/no-build
  pair, user_plugin, path-with-spaces, a direct Lake example/generated binary,
  and actual Markdown/docparse/server/native benchmark cases. Compare the
  unchanged source-defined outcomes as well as complete lifecycle records;
  T001's non-Lake entry qualification never substitutes for this full run.
  When selected by its native route, qualify the existing Lake build benchmark
  with the research's fresh ordinary
  ON Makefiles configuration and STAGE1_PREV_STAGE set to the complete observed
  OFF-stage1; prepare stage2, then let the original benchmark configure/build
  stage3 with real Lake/LAKE_EXTRA_ARGS. Preserve actual compiler inputs,
  wrappers, targets, metrics and native optionality. An OFF leanmake body or
  global ON reconfiguration of the old stage0 tree does not establish it.
  **After**: the complete T002–T005 unit. **Acceptance**: every fixed case and original relevant
  assertion passes on the exact built source tuple with complete canonical
  records; no source-only review or mock event stream substitutes for it.
  For the initial Linux archive, prepare and fully qualify the supported ON
  stage2 through `STAGE1_PREV_STAGE=<qualified complete OFF stage1>` even when
  the optional existing benchmark is not selected. Run the complete registered
  native suite and N01–N11/N13 controls on that exact final source/stage tuple;
  preserve every existing mandatory test and benchmark obligation. Record its
  generated CMake caches, real previous-stage/compiler/library identities and
  results for T007's actual install input. This exact source includes T005's
  release policy. Before the separate ON root is configured, use T001's
  recorded materialization/reuse and verification of its own pinned
  `mimalloc/src/mimalloc`, rebind the FetchContent override there, and preserve
  the other verified dependency/compiler inputs. Exercise the actual cold,
  reused, wrong/missing and interrupted-input controls; never configure a new
  root relying only on the OFF-root mimalloc path or an unobserved acquisition.
  **Commands**: all T002–T005 native selectors from the complete Unit2 candidate;
  the documented clean
  `make -C build/release` source build and upstream `make -C build/release test`
  route with its actual configured parallelism/output settings. For the
  delivered ON tuple, use its native `make -C <qualified ON root> stage2` and
  the build template's `ctest --preset release --test-dir <qualified ON root>/stage2`
  with the same actual selected native test options and configured parallelism.
  The OFF tree's test results do not qualify a different ON stage2.
  **Private checkpoint/publication**: retain real command outcomes and native
  evidence, then ordinary commit and push with configured hooks and required
  review. This completes native conformance, not yet portable release T007.

## Milestone L2 — Initial Linux producer archive

### Unit 4: T007

Paths: src/lake/README.md, doc/dev/**, tests/lake/tests/buildObservations/**, :(glob)records/timing/**

- [ ] T007 [US2] Publish the complete compatible initial Linux x86-64 producer
  from the exact T006-qualified OFF-to-ON stage2. Use its existing install rules:
  `cmake --install <qualified ON>/stage2 --prefix <empty install destination>`;
  package the complete installation with the existing tar/zstd format and
  record its actual source/options/previous-stage/compiler/library/install
  tuple, native Linux ABI/prerequisites and asset digest. Root install forwards
  to stage1 and is not the selected command. The actual final release source,
  including its publication policy, passes the full native suite before
  packaging; a changed source/configuration or separate release build repeats
  the affected complete recorded preparation/build/acceptance before delivery.
  Consume T005's already qualified `.github/workflows/ci.yml` namespace
  policy; verify its unchanged ordinary selectors and the actual all-workflow
  trigger inventory against T006's final source. Use an exact-source
  `cas-native-build-<full commit>` tag and ordinary
  `gh release create --verify-tag --latest=false --notes-file` with explicit
  archive/checksum assets; verify remote tag target and downloaded digest.
  If platform immutable-release protection was already enabled, use it and
  record that fact; otherwise its absence is not a release blocker. No repository-
  wide setting change is required. Exact tag/asset identity, downloaded digests,
  no replacement and complete qualification remain unconditional. No disabled
  workflow, token trick, unqualified
  stock multi-platform/Cargo tag build, tag retarget or asset replacement is a
  substitute for this complete native release.
  First qualify fork Lake and its matching libraries with
  `LAKE_OVERRIDE_LEAN=true` and `LEAN_SYSROOT` selecting the unchanged original
  4.37.0-rc2 compiler and original Mathlib artifacts for source
  `9f5e3ee2890d150b4b0cd169c90365256c03287b`, from
  `lean-categories@a1cee9e`'s complete manifest. In a fresh consumer outside
  the producing checkout, verify actual hashes and native dependency resolution,
  import the observation API and original Mathlib, and execute N10 plus the
  entire N13 acceptance matrix as part of N12 on this fresh installed tuple.
  Include every cold/warm/changed/reconfigure, same-process header reuse,
  invalid-configuration, lock-contention/interruption, root/local-dependency
  and TOML/system/configured/workspace-free library/CLI control. T006's earlier
  producer suite cannot discharge any of these independent installed-consumer
  checks. Public
  leanc must compile/link with its real configured compiler/flags, LEAN_CC unset,
  and all private recorder/build paths absent. Do not copy a standalone Lake
  build, override hashes or assume ABI compatibility. If this profile fails,
  qualify the complete affected compiler/dependency tuple and explicitly supply
  every rebuild/adoption input to separate QC T006 and CAS001 T160 implementers
  before use, through the same observed native construction/release route.
  **After**: T006. **Acceptance**: N12 includes the complete final-source
  construction records/native suite, exact Linux install/archive tuple,
  preserved ordinary-workflow behavior, exact published source tag/assets
  with no retargeting or replacement, downloaded-byte verification and
  successful independent fresh-client N10 and complete N13 controls. Platform
  immutability is used only when already enabled and is not a release gate.
  Wrong source/tuple, missing or altered assets, unresolved private paths,
  absent native acceptance or incomplete construction history rejects delivery.
  A later archive test cannot repair unobserved earlier construction.
  **Focused verification**: N12's actual existing `buildObservations`
  library/CLI selectors on the extracted archive, ordinary public leanc
  compile/link control, exact source/install/asset comparisons and the
  dedicated-versus-ordinary tag-selection controls in the release design.
  **Supplies**: QC000 T006, then QC000 T009 selected core readiness.
  Upstream merge is unnecessary.
  **Private checkpoint/publication**: complete native gates and outside-checkout
  consumer checks precede ordinary reviewed commit/tag/release publication with
  the configured hooks. Record source, full required native outcomes, exact
  asset identities and canonical timing publication in release notes; these
  are actual native-format outputs, not local linked paths or source-only
  promises.

## Milestone L3 — Additional actual notebook callers

### Unit 5: T008

Paths: CMakeLists.txt, CMakePresets.json, src/CMakeLists.txt, src/cadical.mk, src/stdlib.make.in, src/lean.mk.in, src/lake/**, tests/**, src/Lean/Server/Test/Runner.lean, script/benchReelabRss.lean, doc/examples/compiler/**, doc/make/**, .github/workflows/ci.yml, doc/dev/**, :(glob)records/timing/**

- [ ] T008 [US2] Qualify the same complete public observation producer for the
  actual additional notebook pins before their first implementation checks:
  existing 4.32.0 and preserved feature001 T004's 4.36.0-rc2. Use their corresponding
  real source/build/release routes, exact compiler/Mathlib inputs and N01–N13
  relevant native semantics; do not assume cross-version binaries or silently
  migrate a historical task. Prefer the supported separate Lake/original Lean
  profile only after its actual fresh-consumer qualification. If a complete
  affected tuple must change, its separate notebook owner explicitly aligns
  and validates it. **After**: T007; the actual receiving task's preserved pin
  and dependency closure. **Acceptance**: each requested caller has a published
  compatible producer tuple and real fresh import/invocation evidence before
  use. **Supplies**: notebook001 T003's retained4.32 archive regression,
  using immutable worker/client/script/conformance
  c1e837554b4931709655beb2a32343d1f2ef5114 with consumer
  4c6fedafccfe77af80ac632efa780e967d726c14; and notebook001 T004's first historical4.36 qualification,
  then that tuple's complete T012/T014 qualification/release. These are the
  actual retained historical callers. The current generic compiler producer
  notebook002 T008 instead consumes T007's CAS-T172-accepted initial tuple
  before CAS T173 and installed notebook002 T001. T008 does not precede
  initial QC T006/T009 or CAS T172. The receiving source pins are inputs to
  this qualification, not completion prerequisites that would make it wait
  for the very caller checks it must enable.
  **Private checkpoint/publication**: the same unchanged native gates,
  configured hooks, reviewed commit and supported release publication apply
  separately to each exact pin. No source build or installation is performed
  by this planning task creation.

## Requirement coverage

| Requirement | Complete owning tasks |
| --- | --- |
| FR-001, FR-002 | T002, T005, T006 |
| FR-012 | T002 context/associations; T003 bodies; T004 cache choices; T005 complete public entry; T006/T007 actual full and published-client closure |
| FR-003, FR-004, FR-011 | T003, T005, T006 |
| FR-005 | T004, T006 |
| FR-006 | T005, T006 |
| FR-007 | T001 complete bootstrap/input-context and single-observer entry integration; T005 complete Lake child integration; T006 full-suite closure after T002–T005; receiving QC T002/T011/T006/T009 remain separate tasks |
| FR-008 | T001–T006 |
| FR-009 | T005 release-policy source, T006 exact-final-source qualification, T007 archive/publication and fresh consumer |
| FR-010 | T008 |
