# Design basis: native Lean and Lake build observations

## Assignment and source boundary

The source owner is the user fork [dzackgarza/lean4][fork]. The fixed initial
source is Lean `v4.37.0-rc2`, commit
`97c12b4b3a30da846df0acb6ea9bedffa21428ea`. The receiving feature is
`specs/001-native-build-observations`. Its future implementer works in this
repository; the separate QC implementer consumes the published interface in
[QC feature000 T006][qc]. The native producer does not implement the shared
history reader, repository publication, CAS evaluator, or category APIs.

The binding [shared timing policy][timing-policy] covers actual feedback tests, build steps,
preparation and instrumented public or nested computations. It does not require
observing every runtime function or machine instruction. This feature supplies
the native build observations which the selected core actually lacks. No
implementation, source build or qualified toolchain release is claimed by the
planning documents.

This initial design candidate contains the research, dependency graph and
repository initialization documents. The numbered receiving tasks in this text
and graph are proposed task-stage assignments; their complete drafts are held in
the existing native run until the specification and task stages. Before final
plan publication, the actual Lean4, AI, QC and notebook task files and their
task-bearing revisions must exist and be verified. A design commit is not a
task publication or an implemented dependency release. AI000 is the receiving
policy task owner; the pinned shared policy above is the present authority.

## Evidence at the pinned source

| Existing owner | Exact behavior and consequence |
| --- | --- |
| [Build context][context] | `BuildConfig` has no lossless job/action observer callback. The existing native runner remains the owner of scheduling and results. |
| [Job registration][register] | `registerJob` queues the original job, then returns `job.renew`; renewal resets local action, log and build time. A consumer of the returned build-store job cannot recover the original measurements. |
| [Native monitor][run] | The monitor drains the registration queue, reads each original job and filters its displayed report. A second polling reader can miss jobs. Reading before display filtering is necessary for complete original-job outcomes. |
| [Job result and continuation][job] | The original result contains its actual state. Cancellation before a continuation can prevent its body from running. A registration timestamp is not that body's execution start. |
| [Native build actions][common] | `buildAction` already brackets fresh work with a monotonic measurement. Saved trace reuse/replay is distinct from fresh execution. Replayed logs are not measurements of this run. |
| [Module artifacts][module] and [package artifacts][package] | Native cache lookup, download, archive unpack and restore occur at different semantic boundaries. Some unpack work is outside a surrounding `buildAction` interval. Their executed intervals need their own observations. |
| [Build index][index] and [recursive fetch][topological] | An outer `IndexBuildFn` wrapper does not intercept every fixed recursive fetch; standard module jobs have already been renewed when returned. Such a wrapper cannot supply the missing original-job/action history. |
| [Native raw Task/value consumers][module] and [Library][library] | Transitive-import raw folds, direct waits and snapshot fetches can lose dependencies before a new pure Job is returned. Actual consumer association belongs before extraction, including failure/cancellation. |
| [Workspace/config loading][load-workspace] and [config elaboration][load-elab] | CLI build/env and public library loading perform real work before BuildContext. The same optional context must reach those existing owners from the initial entry. |

The monitor's disposition must remain distinct from raw `JobResult`. In the
pinned `Run.lean`, a log at `cfg.failLv` takes precedence over cancellation;
only non-optional failures fail the build. A raw successful result can carry a
fail-level log. An optional error need not fail the build. `--no-build` can
refuse required work with exit status 3. An external interruption can leave no
completed job result. The producer exports these distinctions; it does not
replace them with one inferred success flag. [Native result][basic] and
[monitor][run] are the authorities.

## Alternatives and selected change

| Alternative | Source-grounded assessment | Decision |
| --- | --- | --- |
| Verbose CLI output, saved `.trace` logs or final build-store values | CLI output is filtered, rounded and terminal-only; saved logs can replay; renewed results lose local timing/action state. | Retain diagnostic behavior, but do not use it as complete current-run observations. |
| QC-only `JobM`/`FetchM` wrapper or a second queue reader | Measures explicitly owned calls, but misses original standard-module jobs or races the native monitor. | Use for actual QC-owned computations only. It does not discharge this source-owner task. |
| Copy or replace Lake's runner, monitor or scheduler | Creates a second execution authority and risks changing cache, cancellation or result behavior. | Excluded. |
| Optional native observation interface at existing execution boundaries | Retains the real original jobs, action boundaries and native outcome decisions; both library and CLI can consume the same source events. | Selected. |

The interface carries run-scoped native job/action identity, source operation,
actual causal links, monotonic start/finish observations where execution occurs,
raw terminal result, and native monitor disposition. Registration is a separate
observation. Observe original jobs before renewal and terminal reporting before
filtering. Do not execute a body to produce a measurement, sum child time into
a second claimed wall time, or invent an end for interrupted work.

Native events go to the optional configured sink and native CLI export. The
separate QC adapter normalizes them into the already selected shared record
format and OpenTelemetry context convention. The sink does not introduce a
collector, background service, record store, scheduler or public category data
packet. Sink failure is observable separately from the unchanged native result;
it cannot silently satisfy the required complete-history check.

### Causal identity through pure joins and renewal

The source currently has no observation identity on `Job`. The change must
preserve identities at the actual producer and transformation owners, not infer
them from a caption or final task value. [Job.Basic][basic] defines the value
and its pure `mapResult`/map/cast/caption operations; [Job.Monad][job] defines
`zipResultWith`, `zipWith`, `add`, `mix` and collection folds. The pure
`zipResultWith` constructs a fresh task from both inputs, and `collectArray`
uses that path. Calling an IO sink from those pure signatures is not the design.

Add optional run-scoped producer/dependency references to `Job` outside
`JobState`. Pure unary transformations and `toOpaque` preserve the references;
pure binary joins retain both ordered input families, including their input
roles. The list/array/vector folds use that same rule. Reusing one producer in
two input positions preserves both dependency roles while recording its actual
execution once. Pure joins retain the existing native Task bind/map operations:
they do not become new build-body spans, add child elapsed times, or introduce
an observer scheduler. `Job.renew` preserves these references while leaving
the native `JobState.renew` reset exactly as it is.

Allocate an actual producer-occurrence identity in the existing IO context
before `sync` invokes its action or `async`/mapM/bindM submits its continuation.
The returned mapM/bindM Job carries that continuation's own allocated
identity; a copied input metadata vector alone cannot identify the new
continuation. Emit execution start only when the body really enters, with the native
cancellation check before it. Thus synchronous work or an asynchronous body
which finishes before registration already has its own observations.
Registration later attaches the real caption, optional flag and target
association to those references; it never retroactively supplies an execution
start. A `bindM` result retains the incoming dependency family and the actual
dynamically returned child's references. The [ensureJob producer][register]
also runs `withLoggedIO x` before registration: observe that selected FetchM
producer at its actual entry/outcome, including its native error path.

The [build store][store] explicitly permits racing `fetchOrCreate` creation
calls and returns the winner through `storeAndReturn`. Each creation which
actually runs gets a distinct producer occurrence. Associate the BuildKey's
authoritative result with the winning job without merging the losing attempt
by key/caption or replaying the winner as fresh work on a memoized fetch.

These are metadata and observations on the existing jobs, context, store and
monitor, not another execution graph or result authority. The complete real
producer references survive renewal, pre-registration completion and fan-in;
raw results and native monitor disposition remain separate as above.

T002 owns the complete identity/association change, including pure joins and
store association; T003 owns the actual producer/body lifecycle observations;
T006 closes their combined native controls. A real native link control uses
two independent object jobs and two library jobs through the actual
`collectArray(linkObjs).bindM` and `collectArray(linkLibs).mapM` path in
[Common][common]. Both input families and every actual producer must appear;
the unchanged executable output, argument order and native result remain the
oracle. Repeat with renewal, completion before registration, one failed input,
and a memoized reuse. The same family covers a dynamic bindM child, an
ensureJob failure, and two real racing creators with one stored winner.
No dependency is reconstructed from time overlap, captions, aggregate
buildTime or replayed trace logs.

### Raw task bridges, waits and reused producer associations

A Job field alone is insufficient. The [module owner][module]
`collectImportsAux` takes each transitive-import job's raw `task`, folds
Task operations and constructs `Job.ofTask`. Preserve its exact callback,
sync flags, ordering and native bad-import/log behavior by expressing that
same fold through existing `Job.zipResultWith`/map, or by explicitly carrying
the same references across the raw bridge. A generic collectArray replacement
with different error merging is not equivalent. `Job.ofTask` cannot infer
parents from a bare Task. Every native bridge must supply its actual references.

Value extraction is a second distinct boundary. Keep the existing signatures
and results of `Job.wait`, `wait?`, `await` and `waitUnlessCanceled?`.
Add one internal effectful association operation at the existing observer
owner, taking the explicit optional current-consumer context, input role and
the actual Job's producer references. Each native caller invokes it immediately
before its unchanged wait/value extraction, including error, None and canceled
paths. Existing FetchM/JobM carry BuildContext; the monitor and CLI pass the
same context explicitly. No global task lookup, IO in pure operations,
trace-derived provenance or wait-as-build-body span is introduced.

| Pinned actual native consumption | Required association |
| --- | --- |
| [Module][module] collectImportsAux 93–117 | Preserve every real transitive-import input through the raw Task fold, without changing result/log merging. |
| [Module][module] extraDepJob 655–716 | Associate the actual extra dependency before await and before its trace is consumed by setup. It is outside the later bindM chain; preserve its documented blocking/single-thread sequencing. |
| [Package][package] 36–62 and [Library][library] 36–79, 97–104, 139–163 | Retain consumed dependencies before values are unwrapped and a new pure or collected Job is returned. A pure return does not erase work that the current producer actually used. |
| [Module][module] snapshot fetch 279–284 and fetchTransImportArts 307–345 | A snapshot directly returns a stored Job. Associate this consumer with the actual stored producer at its wait, including input/metaExportInfo; do not create a fresh producer execution for reuse. |
| [Store][store] 66–103 and [Index][index] 28–55 | Keep each real racing creator separate, associate the authoritative stored winner, and retain each later consumer's use of the memoized result without rerunning or renaming it. |
| [Job.Monad][job] bindM's actual returned child and [Job.Register][register] ensureJob | Associate the real dynamic child as soon as it exists, before projecting its task. Retain the producer's consumed references through a pure/error return; a skipped or failed body invents no child. |
| [Run][run] monitorBuild and [CLI][lake-cli-main] queryKind | Associate the actual selected/root job before nested Job/value unwrapping, using the same run context. A root consumer is not a new build execution. |
| [Run][run] Workspace.checkNoBuild 444–453 | Its internally constructed noBuild configuration has no caller BuildConfig parameter. Inherit the same supplied Workspace observation context at this exact entry, preserving its native Boolean/default behavior and no-build disposition. |

The fixed wait/value census at this pin is Module lines127,142,310,340,342,
548,570–571,590,666,684,687,693,1383,1569,1584,1622,1708,1710,1759;
Library54,68,77,98,141,150; Package38,52,54; Run335,430 and CLI1120.
The underlying raw/unary/binary bridges are Job.Basic153,179,192,231 and
Job.Monad158–159,177–210,257,270–272; registration/renewal, Store81–103,
Index28–55 and Topological125 retain their existing association ownership.
The pure getTrace use is already preceded by extraDep's actual await; it
does not supply missing provenance. These exact public source owners and
their callers, including the snapshot path, are T002's complete boundary
inventory; the source pin fixes line locators rather than mutable-file offsets.
The full pinned src/lake/Lake raw-task/wait and unqualified ofTask/record-field
searches find no additional native Job bridge. Pure default/error/value
constructors remain pure values and do not invent a producer execution; the
other matched waits are the already inventoried native process or lock owners. Preserve canceled/failed inputs
even when no value is returned. Use actual cold and memoized transitive imports,
precompile/import-artifact snapshots, an extraDep target outside the final
join, package/library paths and a dynamic child. Require the exact intended
producer-to-consumer roles, original result/log behavior and unchanged output;
warm reuse has associations without duplicate execution. Failure/cancellation
controls retain the consumed producer and have no fabricated continuation
body. T003 retains actual lifecycle meaning; T006 closes the complete native
matrix. This adds references to existing execution ownership, not another
dependency graph which schedules or computes results.

### Configuration and workspace work before BuildContext

The existing [CLI build/env entries][lake-cli-main] load the workspace before
`BuildConfig` or `runBuild` exists. `env` can load and elaborate a real package
configuration and then spawn a child without creating any build job. The
[public load configuration][load-config] and [workspace loader][load-workspace]
own that work; a later build observer or an outer subprocess interval cannot
recover its internal computations.

Place the shared context/reference types at the proposed low-level native
`Lake.Util.Observation` owner, independent of Load and Build imports; this
prevents a LoadConfig/BuildContext import cycle and adds no recorder. Use the
same optional public run/consumer observation context at the CLI invocation
owner before `CliM.run` calls `findInstall?`, then through
`LakeOptions.mkLoadConfig` while it resolves the root and computes the
environment. The actual `Env.compute` work includes toolchain/cache/environment
selection and parsing `LAKE_PKG_URL_MAP`; a missing workspace file does not
remove this setup. Keep the context independent of `BuildContext`: the
library caller supplies it before its actual environment/configuration work
and on `LoadConfig`; the CLI initializes it once before installation
discovery, and `Workspace.Raw` retains it for `mkDepLoadConfig` and subsequent
`mkBuildContext`, including `Workspace.checkNoBuild`'s internally built config. The [dependency-config constructor][lake-resolve] must pass
it when loading each materialized package. The existing public `loadPackage`
route uses that same context. Do not start a second run at each package or
later build entry, put run state in a serialized configuration or global
import cache, or add thread-local inference. An observer enabled only after
workspace loading cannot claim it observed the earlier work; full-history
qualification uses the complete initial entry.

| Existing source boundary | Actual observation and unchanged semantics |
| --- | --- |
| [CLI startup][lake-cli-main] CliM.run/findInstall?, mkLoadConfig and [Env.compute][lake-config-env] | Observe actual installation discovery, root resolution and environment/configuration selection before dispatch or child spawn. Keep missing-install/root and invalid LAKE_PKG_URL_MAP errors distinct from child outcomes. This applies to workspace-free env too; a process interval does not supply these semantic observations. |
| [Load.Package][load-package] resolveConfigFile/loadConfigFile and [Load.Workspace][load-workspace] loadWorkspaceRoot | Observe actual path/language selection, system configuration, package configuration and package construction. Preserve Lean/TOML precedence, missing-file and malformed-config errors, search-path behavior and selected options. |
| [Load.Lean.Elab][load-elab] importConfigFile/importConfigFileCore/elabConfigFile | Distinguish real source hashing/cache decision, cached module import, fresh parsing/header import/elaboration and actual module write. A warm configuration still imports/evaluates declarations; it is not a zero-work build reuse event. |
| [Load.Lean.Elab][load-elab] importModulesUsingCache | Observe this invocation's actual header-environment cache hit or miss and real import work. The existing global environment cache remains unchanged and carries no run identity. Same-process reuse is distinct from reusing a configuration olean on disk. |
| [Load.Lean][load-lean] loadLeanConfig and [Load.Lean.Eval][load-eval] LakefileConfig.loadFromEnv | Observe the existing public configuration evaluation boundary, including its native declaration/target/dependency/hook checks. Do not instrument every evaluator function or rerun a declaration to time it. |
| [Load.Toml][load-toml] loadTomlConfig/loadLakeConfigCore/loadLakeConfig | Observe real file parsing/decoding and configured service selection. An absent system configuration selects the native default; it does not invent a read/parse span. |
| [Load.Workspace][load-workspace] loadWorkspace/updateManifest and [Load.Resolve][lake-resolve] materializeDeps/updateAndMaterialize/addDepPackage' | Preserve the actual selected manifest/update/materialization route, dependency order and toolchain-restart behavior. Its real preparation/acquisition subprocesses keep T001's shared process observations, while in-process package work uses this same native ingress. |

Retain the existing shared trace lock, exclusive configuration try-lock and
their ordering. In particular, do not wait for the exclusive lock while holding
the shared trace lock. Preserve the source's actual lock failure, the chosen
trace options and reconfigure behavior. Fresh elaboration removes the old
olean and writes/flushes the trace before elaborating; its later failure must
not be reported as a successful artifact write or repaired by the observer.
All starts/outcomes come from the existing actual body and finally/error paths.
An interrupted import/elaboration can leave an unmatched start; no successful
configuration or completed duration is inferred from a trace file's presence.

T002 supplies this common context and its propagation. T003 observes actual
load/evaluation/materialization bodies; T004 records the real configuration
and import-cache choices; T005 exposes the complete initial CLI/library route.
The complete native-producer unit contains T002–T005. All its required
initial-entry and component checks run from that complete candidate; no child
is delivered on an incomplete setup observer. T001's independent qualification
uses only supported non-Lake bootstrap/test routes. Every actual Lake route,
including workspace-free env and the registered TOML test, waits for this
producer before first invocation. T006 runs the full configured and
workspace-free build/env/suite controls, and T007 qualifies the same public
route in the fresh published consumer.

The new `tests/lake/tests/buildObservations` fixture fixes these actual controls.
Its valid Lean package uses the [existing rebuild fixture's DSL][rebuild-config]:
separate lines `import Lake`, `open Lake DSL`, `package observedConfig`,
`@[default_target]`, `lean_lib ObservedConfig`; its ObservedConfig.lean
contains `def observedConfigValue : Nat := 7`. Use the normal
`lake env lean --version` child and an actual library `loadWorkspace` client.
The same package's normal `lake build` must produce its actual
.lake/build/lib/lean/ObservedConfig.olean; that path runs only after T002–T005. These are future controls to implement and execute,
not assertions that this planning work ran them.

| Control | Fixed independent native and observation oracle |
| --- | --- |
| Cold, warm and changed Lean configuration | Cold loading creates the actual configuration olean/trace and records real elaboration/write; an unchanged warm load imports/evaluates without a new elaboration/write. Append a source comment to change the real hash, then require fresh elaboration; preserve the original native child/build result and artifacts. |
| Forced reconfiguration and in-process header reuse | The existing `-R/--reconfigure` forces actual configuration elaboration. Load the same valid package twice in one real library process to exercise the existing header-environment cache; distinguish that hit from disk-olean reuse, and retain actual evaluation each time. |
| Invalid source and native cache failure | Replace the valid source with a fixed syntactically invalid package, require the source's real error/failed entry, and compare olean/trace state with observation disabled. Do not turn a trace written before a failing elaboration into success. |
| Interruption and concurrent configuration | Interrupt a deliberately entered long native configuration elaboration after its durable start; retain actual process outcome and unmatched work. Two real concurrent reconfigurations preserve the existing shared/exclusive try-lock behavior and error, rather than asserting both must succeed. No observer takes an additional scheduling lock. |
| Root and local dependency | A real root requiring a committed local package records both packages' actual load/evaluation under the same run with distinct operation identities. Preserve actual materialization/update choices and dependency order. |
| TOML and system configuration | Load a valid native TOML package, an invalid one and the actual absent/present system-config routes. Preserve parser/service-selection errors and defaults; only actual reads/parse/evaluation have spans. |
| Workspace-free env and failed setup before spawn | Run the actual native TOML CTest registration after T002–T005 with no package configuration in its fixture directory. Its CLI startup, root/environment selection, actual Lean child and declared TOML cases have distinct observations. With LAKE_PKG_URL_MAP set to the literal `{`, retain the native invalid-JSON error before child spawn; require the actual failed setup outcome and no fabricated Lean/TOML-case execution. Preserve missing-install/root error paths and compare observer-off/on native outcomes. |
| Complete entry parity | Real CLI build/env and library load/build expose the same setup semantics before build jobs; observer-off and observer-on native outputs/statuses/files match. Sink failure cannot satisfy history acceptance or silently fabricate earlier setup. |

Retain the existing `tests/manifest`, `tests/postUpdate`,
`tests/reservoirConfig` and `tests/translateConfig` native assertions.
Their existing local fixture preparation, manifest version errors, selected
post-update action and translation outputs remain authoritative. No optional
online/toolchain test is promoted into the selected core merely for timing.

## Bootstrap before the new observer exists

The producer first consumes the complete, independently published
[QC feature000 T002 base recorder and complete T011 descendant observer][qc]
and [AI feature000 T001 contract][ai].
It does not consume QC T006 or T009 to build their prerequisite. The exact
ordering is in [dependencies.dot](dependencies.dot). T002 is a required future
release of the existing QC owner; the baseline hook timer records at hook exit
and is not already a command-lifecycle implementation. Bind the bootstrap to
that release's actual revision and documented invocation contract, without
inventing a command name in this feature.

The actual receiving QC design is committed at
[5aacf4ee826cc2cceccc6a107bec31d72113f2d3][qc-design]. It selects the
supported strace6.8 process observer within the existing command owner and
reader, with actual root/descendant relationships, observed command intervals,
native exit/signal outcomes and checked completeness. Its comparison context
retains the run/revision/toolchain/environment, selected native input, cwd and
ordered argv needed by the real build, including actual per-child selected
input fingerprints and preservation of the original initial-launch exceptions.
Its corrected private-descriptor/diagnostic routing remains at QC. Preserve
its stated observation-clock and endpoint meanings; later receipt time is not
a measured process boundary. Native in-process body/action clocks remain at
their existing owners.

The design preserves native compiler/cache identity and separates QC002's
acknowledged owned invocation from QC011's asynchronous descendant observations.
This is the corrected committed producer design; its specification/task
promotion proceeds through the QC native gates. T001 still requires the
complete compatible QC002/011 implementation release before its first run.
The full constituent, causal, outcome, interruption and durable-history
requirements remain unchanged.

The pinned [root CMake configuration][root-cmake] rejects non-Makefile
generators. Its [release preset][presets] selects Unix Makefiles, and the
[upstream build guide][build-guide] uses `cmake --preset release` followed by
`make -C build/release`. Select that ordinary route with `USE_LAKE=OFF` and
the preset's existing `LLVM=OFF` default for the first producer. A Ninja log
is not a supported bootstrap source for this pin. The earlier optional-diagnostic
investigation used CMake4.4.5; current QC preparation evidence identifies CMake3.28.3.
The implementation pins its actual compatible tuple. This planning change installs
or builds nothing.

### Comparison and authoritative lifecycle source

| Candidate | Actual coverage and limit | Selected use |
| --- | --- | --- |
| CMake instrumentation/configure diagnostics | [InstrumentCommand][cmake-instrument-source] writes its snippet after return; CollectTimingData ignores callback failure before deleting temporary inputs. A parent configure interval does not observe its internal acquisitions or all children. | Optional diagnostics; neither required starts nor durable history depend on them. |
| Compiler-command views wrapped by ccache | The pinned build selects ccache when available. [ccache's supported wrapper contract][ccache-wrappers] warns that placing another wrapper where the real compiler belongs hashes the wrapper and changes compiler-type discovery/cache sharing. Real compiler upgrades may then be missed. | Rejected. Do not replace CMAKE_C_COMPILER/CMAKE_CXX_COMPILER with recorder views or change the cache identity policy. |
| ccache prefix_command / prefix_command_cpp | These documented settings let ccache keep the real compiler as its identity while invoking a wrapper for actual compilation and, separately, preprocessing. They do not cover direct compiler identification outside ccache, every native descendant or perf's real target. | A valid narrower compiler-only attachment, but not selected: the required shared descendant observer already covers those actual processes without adding compiler-specific configuration. |
| QC000 T002 common command/native-event interface plus complete QC000 T011 descendant-process observation | One published shared recorder/reader/publication route, with actual owned root/descendant relationships, observed command/process intervals, successful or failed program start, interruption and terminal exit/signal, with the run/revision/toolchain/environment, selected native input, cwd and ordered argv needed for build comparison, and checked incomplete-history/sink handling. Native semantic events remain at their existing owners. | Selected before the first native preparation, configure, build or check. T011 is a complete independently qualified engineering producer after T002; it does not wait for native Lean, QC T006/T009, CAS T172 or the later Cargo producer. |

Use the actual compatible published QC002/011 tuple and its qualified invocation
contract. A planned callback, an outer process interval or a trace of receipt times
does not supply that capability. The source owner adds no process tracer, recorder,
scheduler or storage route. QC owns the standard observer integration and its
root/descendant identity, command attribution, loss and sink-failure qualification.
Required root/semantic starts are durably accepted before the corresponding owned
invocation; actual successful exec/start and terminal observations retain their
native meaning. An invocation attempt is not proof that its target executed.
Keep native execution outcome, semantic completion and recording completeness
separate. A delivered native exit or signal closes its actual observed process
lifetime, including a failed or interrupted computation. A semantic action killed
before returning has no fabricated JobResult; only its genuinely absent endpoint
remains unmatched. A fully recorded negative control may pass history completeness
while retaining its native failure. Observer loss, missing required endpoints or
failed delivery cannot pass that acceptance, even when native work succeeded.
No later record repairs an unobserved first run. QC011 descendants are asynchronous:
there is no durable acknowledgment before each child continues and no new handshake.

### Native relevant inputs and one inherited observer

T001 owns the native preparation's relevant-input selection before the first
configure/build/test invocation; QC owns observing the actual child values and
normalizing them through its existing reader. Use the published QC002/011
selection/context interface, with no new local observer, environment dump or
record schema. Bind source, generated configuration and fixture inputs as well
as child argv/cwd. The concrete source-derived selection is:

| Native source owner | Relevant inputs supplied to the existing context |
| --- | --- |
| [CMake C compiler selection][context-cmake-c], [C++ selection][context-cmake-cxx], [C flags and launchers][context-cmake-cflags], [C++ flags and launchers][context-cmake-cxxflags], [link flags][context-cmake-linkflags] | `CC`, `CXX`, `CFLAGS`, `CXXFLAGS`, `LDFLAGS`, `CMAKE_C_COMPILER_LAUNCHER`, `CMAKE_CXX_COMPILER_LAUNCHER`, `CMAKE_C_LINKER_LAUNCHER`, `CMAKE_CXX_LINKER_LAUNCHER` and actual `PATH` selection. Keep the real compiler/ccache configuration and generated CMake cache/rules as prepared inputs; a cache variable or Make argument is not relabeled as an environment value. |
| [stdlib.make.in][stdlib-make] and [lean.mk.in][lean-mk], with [native leanc][context-leanc] | Actual exported `LEAN_PATH`, `LEAN_CC`, `LEAN_ABORT_ON_PANIC` and the ON route's `LEAN_GITHASH`, plus [GNU Make's][context-make] actual `MAKEFLAGS`, `GNUMAKEFLAGS` and `MAKELEVEL` context. Record `LEAN_BASH`, `EXTRA_LEANMAKE_OPTS`, selected compiler/archive flags and ccache settings from their actual configuration/argv owners; select an environment name only when that prepared tool or rule actually reads it. Preserve native jobserver descriptors. |
| [CTest TEST_VARS][ctest-source], [with_env][context-with-env] and [native test helpers][test-util] | The actual names assigned by `LEAN_TEST_VARS` and generated `TEST_VARS`, including `LEAN_CC`, `STAGE`, `SRC_DIR`, `TEST_DIR`, `BUILD_DIR`, `SCRIPT_DIR`, `PATH`, `LEANC_OPTS`, `CXX`, conditional `LEAN_HEADER_SNAPSHOT_LEAN`/`LEAN_HEADER_SNAPSHOT_INIT` and `TEST_BENCH`. Selected native helper inputs include `TEST_STACK_SIZE`, `TEST_REPEAT`/`TEST_REPEAT_DROP_HIGHEST`/`TEST_REPEAT_DROP_LOWEST`, `LEAN_HEADER_SNAPSHOTS` and `TEST_CTEST`. Sourced fixture contents, local arrays and compile/interpret selection files remain native semantic inputs; they are not invented child environment entries. |
| [Lake Env.compute/vars][context-lake-env], [InstallPath][context-install] and [existing env tests][context-env-test] | Actual `LAKE`/`LAKE_HOME`/`LAKE_OVERRIDE_LEAN`, `LEAN`/`LEAN_SYSROOT`/`LEAN_CC`/`LEAN_AR`, `AR`/`CC` fallbacks, `LEAN_PATH`/`LEAN_SRC_PATH`/`LEAN_GITHASH`, `PATH` and Linux `LD_LIBRARY_PATH`; `ELAN`/`ELAN_HOME`/`ELAN_TOOLCHAIN`, `HOME`/`XDG_CACHE_HOME`, `LAKE_CONFIG`/`LAKE_PKG_URL_MAP` and the selected cache-policy/location inputs `LAKE_NO_CACHE`/`LAKE_ARTIFACT_CACHE`/`LAKE_RESTORE_ARTIFACTS`/`LAKE_CACHE_DIR`/`LAKE_CACHE_SERVICE`. Record selected endpoint/configuration identity through the same input context without persisting credentials. |

The cited CMake3.28.3 modules are the current QC preparation tuple's source;
the earlier CMake4.4.5 investigation concerned optional diagnostics. T001 pins
and qualifies the actual compatible tools and their source-defined selected
configuration before use. Include relevant names explicitly declared by the
selected compiler/ccache configuration or an actual test fixture in that same
selection. This is preparation for the concrete workload, not a promise to infer
arbitrary environment dependence. QC records each selected name's presence and
actual child-value fingerprint, distinguishing unset and empty; it removes raw
values before persistent output. A root environment snapshot cannot replace a
child's actual overridden inputs.

T001's root preparation and direct non-Lake entry establish one complete QC011
observation through the existing QC command owner. Under that active invocation,
the CTest prefixes, native command helpers and later T005 `CLI.env` attachment
inherit its released context and use QC002's command/native-semantic ingress.
They do not start another descendant tracer, alter the native command, or claim
a second process execution. A standalone supported entry establishes its one
observer only when there is no inherited active invocation; invalid or missing
required context fails recording acceptance. Preserve native parent/child and
semantic associations, all selected process observations and the existing
scheduler. A recursive strace invocation is not this integration. No new public
flag, context-variable spelling or activation protocol is invented here; use the
actual producer's released interface. T005 extends the same input/context route
to Lake setup, workspace/library calls and the existing child spawn/wait.

Fixed receiving controls belong to the existing native test owners:

- T001's existing generated leanc route runs equal argv/cwd with two independently
  selected, prepared `LEAN_CC` values. Compare the actual selected compiler
  child, status and output with observation absent/present, and require the
  corresponding distinct selected-input records. Separately vary a real CMake
  flag/input and verify its generated command/configuration association.
- After the complete T002–T005 producer, the existing `tests/lake/tests/env/test.sh`
  source's `LEAN_CC=foo ... printenv LEAN_CC` control remains. Add two native child
  invocations with `LEAN_CC=qc-native-A` and `LEAN_CC=qc-native-B`, equal argv/cwd
  and their independently fixed printed values `qc-native-A` and `qc-native-B`. Both inherited records must associate the right child
  value; the absent/empty distinction remains explicit. This does not execute a
  nonexistent compiler or permit the unchanged native environment fixture to be
  omitted.
- Qualify the actual root-to-CTest-to-helper-to-child route and the later
  prepared-LAKE/TOML route with one observer and all native semantic events.
  Direct and inherited entry paths preserve the same native argv, cwd, output,
  fixture selection and results. No nested ptrace admission failure or duplicate
  process record can count as complete observation.
- At the real root QC launch boundary, compare an absent executable and a
  nonexecutable fixture with observation absent/present: preserve the original
  launch exception class, errno and filename, with no invented target execution.
  A real target exit1 remains exit1. At an existing native shell or Lean spawn
  boundary, preserve its own error/exit semantics instead of translating them
  into a fabricated QC or Job result. Tracer/setup diagnostics remain separate
  from native captured output.
- Interrupt an entered native compiler with a functioning observer. Preserve its
  actual observed signal terminal and matched process interval even if a native
  semantic body has no returned result. In a distinct observer-loss/delivery
  control retain every delivered observation, leave only genuinely missing
  endpoints unmatched and fail complete-history acceptance. Neither case invents
  a JobResult or a descendant acknowledgment barrier.

### Exact attachment points on the unchanged build route

Run the ordinary preparation and native build/test root through the independently
published shared interface with complete descendant observation already active.
Keep the original CMake compiler, launcher/cache, archiver, shell and tool settings.
No compiler/archive/shell view, extra launcher or generated recipe rewrite is
needed for process coverage. Existing native semantic hooks supply the actual
operation/test/case meaning; their enclosing intervals are not duplicate process
executions or substitutes for observed descendants.

| Actual operation | Required native observation and preservation |
| --- | --- |
| Source/environment and pinned dependency preparation | Record actual acquisition, integrity, extraction and dependency-build commands under the same shared observer. The explicit leantar/mimalloc/cadical preparation below prevents unobserved in-process CMake acquisition. |
| Initial compiler identification, direct configure queries and ABI/try_compile | Preserve the real CMAKE_C_COMPILER/CMAKE_CXX_COMPILER and original argv/environment. The active descendant observer captures their actual executions even outside target launchers; no compiler-view identity is substituted. |
| Generated compile/link/archive/custom commands and stage configurations | Observe the actual commands selected by ordinary CMake/Make. Preserve compiler flags, tool identity, outputs, stage forwarding and native configured results. CMake diagnostics may supplement meaning but are not lifecycle evidence. |
| Existing ccache | Preserve its actual original launcher, compiler identity/type, compiler_check policy, key/input semantics and cache store. A cache request and a real compiler/preprocessor child are distinct. A true hit creates no compiler execution; a miss observes only the children that actually run. |
| stdlib and inner leanmake recipes | Keep the source's LEAN_BASH shell, original -eo/-euo pipefail flags, LEAN/LEANC/LEAN_AR commands, LEANMAKE_OPTS and EXTRA_LEANMAKE_OPTS. Observe actual nested shells/tools externally instead of replacing them. Preserve recursive '+' recipes and literal $(MAKE) jobserver behavior. |
| Literal auxiliary tool commands | Observe the real resolved archiver, strip, linker and other selected native commands as descendants, including failures and interruption. Never infer them merely from an enclosing recipe or a configured tool name. |

Preserve the actual [jobserver descriptors][make-jobserver], configured parallelism,
native tool resolution and command results. No manual stage0 edit, second build
runner, token manipulation, forced serial execution or global compiler-setting
change is selected. Later LLVM or other actual profiles qualify their unchanged
native commands before use.

T001's fixed controls include actual stage0/stage1 compiler-ID/try_compile,
generated compile/link/custom/archive work and nested leanmake commands. With
observation absent/present, preserve the same actual compiler identities, flags
and native outputs. On an isolated native cache fixture, the first unchanged
compile is a miss and the second an actual hit; only the miss has the compiler
child. Replacing the underlying real compiler at the same selected location
must cause the native cache's normal invalidation even when observation settings
are unchanged. Preserve baseline cache sharing for the same real compiler, and
exercise both an available ccache and the original cache-absent route. Do not
weaken compiler_check or invent a forced hit to satisfy this control.

An interrupted generated compile/link retains its observed start and actual
outcome; a completed command followed by recorder failure retains that true
result and fails complete-history acceptance. Concurrent recursive Make retains
its real jobserver behavior. One actual process image/lifetime is not counted
again for every delegating wrapper or semantic event.

The common route publishes ordinary durable pending records into records/timing/
through normal authorization, readable from a fresh checkout. QC T006/T009 remain
downstream consumers of this native release. Existing heavy-work locks and
configured parallelism govern the future build; no source build is performed
while authoring this plan.
### Explicit dependency preparation before configure

The selected initial profile is native Linux x86_64, Unix Makefiles, non-LLVM
and USE_LAKE=OFF. The pinned root's cold leantar download/extraction and
mimalloc FetchContent are in-process CMake work; a parent configure interval
does not measure those constituents. Select the existing native packager/
pre-populated-input routes below. Run each actual acquisition, integrity
check, extraction, source checkout and dependency build through the released
QC T002 command interface before configure. Its real argv/lifetime/outcome
records are the required observations; no new downloader or runner is added.

| Dependency and exact source | Supported preparation and native handoff |
| --- | --- |
| leantar v0.1.22-pre2 | Use the root CMake-selected Linux x86_64 asset [from its actual release][leantar-release]: `leantar-v0.1.22-pre2-x86_64-unknown-linux-musl.tar.gz`, SHA256 `01ac1c64263af33b52c3010aaa711c346c1a5e731b0466932654946f564ab60d`. Record the ordinary download command, checksum check and separate native `cmake -E tar xzf` extraction. Prepare the original `build/release/leantar/leantar-v0.1.22-pre2-x86_64-unknown-linux-musl/leantar` path; set the existing LEANTAR input to that verified executable. The root already forwards it to stage0 and stage1. This bypasses only the unobserved in-process acquisition, not leantar's native use or installation. |
| mimalloc v3.4.5 | The verified tag resolves to [acf2fdd329f9dc2a7ffe3f12a133fe7175e39378][mimalloc-pin]. Record the actual Git acquisition/checkout, retaining its source identity, into the root's original `build/release/mimalloc/src/mimalloc` path. Supply the documented [FETCHCONTENT_SOURCE_DIR_MIMALLOC][fetchcontent-source] input as that absolute path. CMake then uses the prepared source without download/update. Keep that exact native layout: stage configuration copies its header from the literal sibling path. Its normal compilation and options remain in the native build. |
| cadical rel-3.0.1 | The verified tag resolves to [c60730422e758ef1cebe7aeddf2dda31c996bf04][cadical-pin]. The root explicitly supports a packager supplying CADICAL, CADICAL_LIB and CADICAL_INCLUDE_DIR together instead of its ExternalProject acquisition. Record the checkout into `build/release/cadical/src/cadical`, then run the existing [src/cadical.mk][cadical-make] from that source directory. Use the same actual CXX/cache command, original profile flags, AR and linker flags as root CMake45–105; the Linux additions include -DNCLOSEFROM, -fPIC and -fvisibility=hidden. Its own rules produce `build/release/cadical/cadical` and `build/release/cadical/libcadical.a`; the header directory is `build/release/cadical/src/cadical/src`. Pass all three native inputs. The static library and matching visibility/PIC flags cannot be omitted. |

The cadical preparation uses the original Makefile, its compile/link/archive
rules and original compiler/cache/archive/shell commands under the same shared
descendant observer; it does not
copy the recipe or substitute a system executable for the required archive.
Freeze the actual compiler/profile arguments used in both preparation and
root configuration, including an existing cache command when selected.
Do not change flags merely to fit instrumentation. The initial profile keeps
the source's default CADICAL_USE_LEANC_LINKER_FLAGS=OFF; any later different
profile must qualify its actual native linker inputs before use.

Before a warm preparation, verify the existing files/source revision and
record the actual verification and reuse decision; do not report a new fetch
or unpack. A missing, changed or failed input stops this selected preparation
before configure: do not fall back silently to an unobserved acquisition.
Cold, already-prepared, failed-download/checkout, interrupted-fetch/extract
and dependency-build failure controls cover all three dependencies. Preserve
their real outcomes and unmatched starts; no retry or completed measurement
is invented. No dependency is downloaded or built while writing this plan.

### Native CTest and focused fixture entry

The existing [CTest registrations][ctest-source] are arbitrary Bash/Python
commands. Keep the optional empty-by-default QC000 T002 argv prefix, with
[one inherited observer](#native-relevant-inputs-and-one-inherited-observer), at all
five existing add_test COMMAND sites: pile, directory, header fixture, Lake
Bash -c and lint.py. Preserve the original suffix argv, names, cwd, environment,
labels, fixtures, dependencies, resources, skip and expected-failure properties.
The multiline Lake shell body remains one argument. CTest still selects,
schedules and classifies tests. [TEST_LAUNCHER][test-launcher] cannot cover
these arbitrary commands.

That prefix observes an enclosing process, not its constituent test work.
The native test environment [prepends the actual stage bin][ctest-source] and
[sources the selected script][test-env]. The shared descendant observer must
already cover that actual process tree; native test/case hooks retain its
semantic distinctions instead of inferring children from an enclosing span.

| Candidate | Actual coverage and decision |
| --- | --- |
| Only CTest/focused outer command prefixes | Retain them for real parent-process outcomes. They miss compiler, generated-program, interpreted-program, fixture and individual test-case invocations inside that process. |
| Only process-local compiler/PATH views | Rejected for the selected build/test route: they can alter compiler/cache identity and miss generated binaries, sourced fixtures and declared cases. The complete shared descendant observer leaves native tool selection unchanged. |
| Existing native command/fixture/reporting helpers plus their remaining direct calls | Selected. Consume the same released QC000 T002 command interface for external commands and its admitted native-event ingress at in-process operations. No second runner, recorder, scheduler or universal function tracer is added. |

T001 owns the concrete non-Lake attachments and their independent
qualification. The complete T002–T005 native-producer unit owns the Lake
companions and initial semantic setup coverage. Its real component checks
run only once the complete candidate is available. The full selected suite
and every Lake/package/build path are executed by T006 after that producer,
as fixed in the complete inventory below. Their executable/API spelling and compatible revision
come from the released QC000 T002/T011 tuple. Native adapters consume that ingress;
they define no second event vocabulary or recorder. This plan does not invent
a client command or claim the old exit-only hook timer already supplies it.

| Existing execution owner | Complete attachment and native behavior retained |
| --- | --- |
| [util.sh][test-util] run_only and capture_only | Observe the actual executable call inside the existing helper. Retain EXIT/CAPTURED, argv, stdin, cwd, temporary-file ownership, redirection, set-x output and subsequent native status/output checks. All wrappers delegating to these primitives inherit that observation; do not count each wrapper as another execution. Recorder diagnostics/events cannot enter produced.out or its expected-output comparison. |
| util.sh source_init, run_before and run_after; Lake common.sh copy_to_work/init_git | Observe each actual setup/teardown occurrence with inherited context, and its executed external setup commands through the same released interface. Preserve source_init in the current shell, its variable changes, cwd effects, conditional absence, errexit and existing EXIT cleanup. Do not put a sourced fixture in a subprocess or add an if/OR wrapper which changes its error semantics. Abrupt exit retains its durable unmatched start and actual enclosing process outcome; do not fabricate normal completion. |
| [compile/run_test.sh][compile-test] and [compile/run_bench.sh][compile-bench] | Attach the same command interface to their direct Lean-to-C and leanc compile/link calls. The generated binary and interpreted Lean calls use capture_only. Preserve DO_COMPILE/DO_INTERPRET selections, original flags, before/after ordering, output normalization and TEST_EXIT. A disabled phase has no execution interval. |
| [build_lean_header_snapshots.sh][header-builder] | Observe both actual Lean stdin/header-save commands and the fixture's real reuse decision. If either snapshot is missing or older than Lean, the existing script executes both commands; if both are current it executes neither. Preserve pipes, stdin bytes, flags, artifacts and set-e/pipefail behavior. |
| [Lake common.sh][lake-test-common] primitive launches | Attach at test_cmd, test_run, program_out, lake_out, test_status_json, test_out_diff, test_err_diff, test_no_stderr, test_cmd_eq and test_eq. These are distinct existing launch owners; instrumenting only test_cmd/test_run is insufficient. Preserve their echo/capture/redirect behavior and raw status before the existing expected-status/output verdict. |
| [Lake CLI.env][lake-cli-main] and [TOML Test.lean][toml-body] | At CLI.env's existing IO.Process.spawn/wait, the published QC002 semantic ingress inherits the active QC011 observation and associates the actual non-build Lean child without restarting the tracer, parsing/reinterpreting its command or adding a Job dependency. Keep native env selection, args, wait/exit and observation-off behavior. At the existing testInvalid/testValid calls in the two main folds, use the same QC native-event ingress for each actual declared test path and native TestOutcome before display filtering. Preserve discovery/order, parser/checker code, result list, summary and exit. No event is inferred from a summary count and no internal parser/checker function becomes a new test. |

For direct non-Lake focused work, invoke the existing generated
with_stage1_test_env.sh entry through the released QC command/native-event
interface under the active complete descendant observer. Preserve the
[documented elab/benchmark routes][focused-native], sourced environment and
existing helper/case semantics.

The existing native CTest registration `tests/lake/tests/toml/test.sh`
belongs to T006 after the complete T002–T005 producer. Its
[registration][ctest-source] sets its working directory to the workspace-free
fixture and exports the actual TEST_VARS/stage PATH before
`LAKE=lake ./test.sh`. Select that same registered case with ordinary CTest -R
on the prepared OFF-stage1; keep the generated environment and observation
prefix. Its [script][toml-test] still calls `lake env lean --run Test.lean`.
The absence of a lakefile avoids workspace loading and build jobs, but does
not avoid `CliM.run/findInstall?`, `mkLoadConfig` root resolution or
`Env.compute`. The latter can fail parsing LAKE_PKG_URL_MAP before spawning
Lean. These actual semantic setup boundaries and their failures require the
complete native producer; descendant process observations cannot replace
them. Keep the actual child, every declared TOML case and original output.

The documented [focused runner][test-runner] additionally changes to
tests/lake and executes `$LAKE env bash -c ...` before entering the fixture.
That directory has the actual [lakefile.toml][lake-tests-config]. An explicit
prepared LAKE avoids its default `lake query lake`, but does not remove this
outer configured load. T006 qualifies this unchanged route after T002–T005
too, distinguishing the outer setup/load, nested workspace-free env setup,
real Lean child and declared cases. Supply the explicitly prepared real LAKE
and preserve cwd/argv/shell/exit. Retain both native routes; direct Lean
invocation is not a substitute for either acceptance. All other Lake
CLI/library/package/load/build paths likewise wait for their actual native
producer before first execution.
#### Native measurement and repetition semantics

[capture_and_measure][test-util] delegates to the existing
[measure.py][test-measure] and optional [repeatedly.py][test-repeat].
Use QC000 T002's admitted native-event ingress in these existing processes,
or its already-running sink, without spawning a recorder child.
In measure_perf, durably accept the invocation start before the existing
perf_counter/subprocess block and publish its observed outcome after the
existing counter stops (including actual exception/interruption). Leave the
perf stat/env/target argv, subprocess invocation, capture and native failure
branch unchanged. Do not insert a QC wrapper after perf --, add a recorder
subprocess that contaminates RUSAGE_CHILDREN, or move the timer/resource reads.
The native invocation interval is not independently observed target-body or
OS-exec time. The already active QC011 descendant observer supplies the actual
`perf` process and its `env`/generated-program or interpreted-Lean exec images,
with stable process identity, actual command/input attribution and real terminal
outcome. It runs outside the measured child tree; it adds no child of measure.py,
no wrapper after `perf --`, and no change to perf argv/counters/RUSAGE_CHILDREN.
Correlate the released shared context with the existing in-process launch event
using the producer's qualified root/descendant interface; no timestamp matching,
display-name guessing or additional native process tracer is allowed.

Observe and retain both the measurement invocation and every actual target
execution per repetition. Failure to launch perf or configure counters before
target exec has no target-execution record; a target which actually execs and
exits nonzero or is interrupted has its own observed native outcome, distinct
from perf's status and the Python driver's later JSON/write result. Preserve
the original native metric fields/scopes. This is not a reconstruction of a
target start from perf's enclosing duration. T001 cannot pass N11 before the
complete shared descendant capability is published and these exact distinctions
pass on the actual native benchmark route.

At repeatedly.run_once, record every actual measure.py invocation with the
same child-free ingress and preserve tempfile rename/finally restoration.
Keep native duplicate-metric summation, iteration order, per-metric trimming
and averaging unchanged. Even discarded samples executed and retain lifecycle
evidence. The source checks invalid drop counts after the executions; do not
move that check as an observation change. A successful child followed by bad
metric JSON or a write failure is a successful child plus a failed driver,
not a fabricated failed computation. Native signal/exception disposition and
unmatched interrupted starts remain distinct from a completed duration.

#### Fixed bootstrap test controls

Compare ctest --show-only=json-v1 with the prefix removed: every original
command argument and test property must agree. Require the original pile,
directory, Python lint, fixture-failure suppression and skip77 controls.
The selected independent N11 controls also require:

- The actual compile test route records Lean-to-C, leanc, generated execution
  and interpreted execution separately, with each actual before/after call.
  Disabling compile or interpretation suppresses exactly those operations.
  A failing compiler prevents its dependent execution; an interrupted child
  retains its start and native process outcome. The benchmark route retains
  its native compilation, size measurement and fixture sequence.
- With header snapshots enabled, missing/outdated input executes both original
  header commands; two current snapshots execute neither. Failure of the first
  command does not invent the second. Failure/interruption preserves actual
  produced files and every observed terminal; only genuinely missing required
  observations cause an incomplete-recording disposition.
- T001's direct non-Lake with_stage1 focused execution produces the same
  native outputs/statuses with observation disabled/enabled. After the complete
  T002–T005 unit, T006 qualifies both the native TOML CTest registration and
  unchanged prepared-LAKE focused wrapper. Observe actual CLI installation/
  environment setup in both, the wrapper's additional outer tests/lake load,
  real child and each entered TOML case, without a hidden query/build.
  Invalid LAKE_PKG_URL_MAP=`{` fails in native setup before Lean is spawned;
  record that error and no invented child/case. Each entered case otherwise
  retains its original outcome.
  In an isolated copy, the committed valid/empty-file.toml with its [empty JSON expectation][toml-empty]
  passes and exits0; a nonempty expected table gives the native fail outcome
  and exit1,
  malformed/missing expected JSON gives the native error outcome. Preserve
  the actual program summary/exit, observed process terminal and any genuinely
  unfinished semantic case; never infer a missing terminal solely from nonzero exit.
- With TEST_REPEAT=3 and one highest/lowest sample dropped, all three real
  invocations are recorded while the native trimmed metric remains native.
  Also preserve duplicate-metric aggregation, pre-existing .repeatedly_tmp
  failure, command nonzero with/without -F, bad metric JSON and output failure.
  Require the actual target's exec/exit/signal for every executed sample, including
  trimmed samples; a perf launch/counter-setup failure before target exec must
  yield no invented target execution. Separate target nonzero/interruption from
  measurement-process and later JSON/write outcomes. Compare metric meaning/scopes,
  argv and child-set preservation, not equality of noisy timing values.
- Preserve nonzero exits, raw signals versus CTest/CLI disposition, concurrent
  selection, admitted paths/arguments containing spaces and descendant
  interruption. A recorder failure cannot masquerade as an expected test
  failure or change the observed successful child result; it fails required
  history acceptance separately. No test implementation or execution is
  claimed by this design.


### Complete registration and direct-driver closure

The fixed [CTest source][ctest-source] is the selection authority. Its five
registration sites cover the piles doc/examples, async/{compile,compile_bench,elab},
compile, compile_bench, deprecated/elab, docparse, elab, elab_bench, elab_fail,
misc, misc_bench, server and server_interactive; the Markdown/compiler-example,
build/vcgen/size/inundation benchmark and verif directories; every admitted
misc_dir/pkg child; the Lake example/test glob; and lint.py. Preserve the native
EXCEPT lists, .no_test/.no_bench choices, symlinked drivers, optional LAKE_CI
branch, release-tool presence checks, fixture dependencies and skip77. No
new selection or source-wide instrumentation policy replaces that authority.

The source investigation retains the complete fixed shell/Python driver and
fixture closure plus the declared Lean case drivers. The following table binds
each selected family to its real constituent owner. A caller using an existing
observed primitive needs no second wrapper. A direct call bypassing that
primitive must consume the same released QC command interface at that call,
preserving its original argv, pipeline, redirection, environment, cwd and
native status/exception. Shell expansion and expected-output checks remain in
their original order. This is a finite native-driver integration; no arbitrary
runtime function becomes a required timing span.

| Native selection family and source owner | Actual constituent coverage |
| --- | --- |
| [Compile/compile_bench][compile-test] and [their actual async benchmark][async-bench] | Both real compiler calls, generated execution, interpretation and init/before/after paths. Preserve symlinks and every DO_COMPILE/DO_INTERPRET variant; async/compile_bench has its own benchmark body and must not be treated as the ordinary compile script. |
| [Elaboration][elab-driver], [deprecated/elab][deprecated-driver], [elab_bench][elab-bench-driver] and [elab_fail][elab-fail-driver] | Existing run_test/run_bench files delegate to util.sh capture/measure and fixture owners. Preserve the deprecated linter/header settings, expected-failure decision, normalizations and conditional header path. |
| [misc][misc-driver] and [misc_bench][misc-bench-driver] sourced scripts | Existing run/capture helpers cover their delegated calls. Direct thread_stack_size_env compiler/query/generated-program calls, actual import/checker benchmark commands and cold evict.py preparation require the same interface at those owners. Preserve ulimit/subshell/environment behavior and the native measured child; the existing script/benchReelabRss.lean owns its real worker, repeated elaboration/diagnostic invocations and native results. |
| [All misc_dir children][misc-dir-tree] | plugin's direct Lean-to-C and leanc calls, rc_sticky's direct leanc call, and server_project's direct lake build precede their existing capture/native checks. Their actual original status is observed before a test expects success or failure. |
| [All admitted pkg children][pkg-tree] | Their direct lake build/update/lean/exe calls, selected generated binaries, compiler/setup calls, cleanup/Git fixture work and pipelines consume the same interface. This includes rebuild's every current-build/no-build pair, user_plugin's independent plugin/initializer commands, frontend's actual repeated compiler entry, path with spaces, checker/export loops and the optional native release-checker/Beam branches when present. Preserve all current exclusions and absence behavior; do not install optional tools to change selection. |
| [Lake examples/tests][lake-tree] and selected extra branch | common.sh's complete primitive launch table remains binding. Examples such as deps/ffi/hello/precompile/scripts invoke $LAKE and generated binaries directly; their original test.sh/clean.sh/setup.sh owners need the same attachment. The selected cache/server/samply Python helpers retain their own actual subprocess/service boundaries, raw results and cleanup. No common.sh callback is assumed to observe a caller which bypasses it. |
| [Markdown conformance][markdown-runner] | At runner.lean's actual selected entry loop, observe each example's render and independent actual==expectedHtml comparison before summary accumulation/verbose filtering. Keep example number, section, source order, selection and native pass/fail/exit. An exception or interrupted case has no fabricated comparison result. The optional batch rendering route records its entered document operations and native parse/render outcome without inventing expected-output tests. |
| [docparse][docparse-driver] | Its run_test.lean main calls the selected parser test for the actual input file; coverage, formatRoundTrip, nodeInfo and blankParagraphs are explicit per-file case loops. Observe those existing case invocations and their native outcomes, preserving the source-info/format decisions and final summary/exit. Do not instrument every internal parser node. |
| [server/server_interactive and project server][server-runner] | Existing capture handles the real test process. Lean.Server.Test.Runner's actual Ipc.runWith child, recognized processDirective/request operations and reset/diagnostic cases use the same published command/native ingress. Preserve protocol bytes, request numbers, ordering, native diagnostics and shutdown; a process interval does not stand in for a declared request/case result. No independent server or test driver is added. |
| [build][build-benchmark]/[size][size-benchmark]/[vcgen][vcgen-driver]/[inundation][inundation-driver] benchmark directories | Preserve their actual native Make/Lake/configure/clean/install/query/exe commands and child-free measurement attachment. lean_wrapper.py and measure_sizes.py own their direct compiler/query/nm calls; the VCGen lib/Driver.lean owns each declared goal/size invocation and its existing native phase metrics; inundation owns each configured clean/no-op/configuration/environment scenario. Record those actual boundaries while leaving metrics, selected single-threading and native command argv intact. |
| [Compiler example][compiler-example] and [verif][verif-driver] | The compiler example's leanmake and generated executable are both real operations. verif retains its original CI/LEAN_TEST_VERIF skip77 rule; when selected its lake build --wfail uses the complete native producer. |
| [lint.py][lint-source] and ordinary fixture/report work | Keep the existing tracked-file query and each declared rule/file check with its actual fatal/nonfatal outcome and final ERROR aggregation. Existing combine/report/size work consumes the same ingress at its native invocation boundaries, without turning every file helper into a new test or changing the measurement values. |

The public non-build [CLI launch owners][lake-cli-main], including the already
identified env path and [ordinary external-command helpers][lake-util-proc], preserve the original command and
native result while consuming the published optional QC command interface.
This closes direct examples/pkg callers as well as helper-based calls; it
does not rely on a test PATH which the stage environment overrides. The fixed
source also identifies [CLI.Actions env/evalLeanFile][lake-cli-actions],
[Serve's actual server child][lake-cli-serve], [Check's existing sandbox process
owners][lake-cli-check] and [Samply's original recorder/server/tools][lake-cli-samply].
When their native test branch runs, the same admitted ingress observes those
real launches and native outcomes; it does not replace the profiler or weaken
the sandbox's original mounts, environment, permissions or network policy.
The [cache transfer owner][lake-cache-config] retains per-transfer native
attempts separately from its curl process outcome. The [toolchain restart
owner][lake-resolve] retains its original explicit selection/exit behavior;
the ordinary excluded toolchain/online tests stay excluded. No diagnostic
credential or private environment value is copied into history. Actual
Every Lake invocation requires the complete T002–T005 initial context/setup
and identity/action/cache producer before it runs, including routes without
build jobs. The same invocation must not be counted once per delegating wrapper.

### First invocation order and complete suite acceptance

T001 consumes the complete independently published QC002/011 tuple and
supplies recorded CMake/leanmake bootstrap plus the non-Lake entry/helper
integration. Its independent qualification uses the actual compiler,
generated-program, header, Markdown and direct non-Lake focused routes.
It does not invoke Lake, run the TOML registration or close the full suite.

The existing T002–T005 child IDs form one assignable complete native-producer
unit. Their distinct context/identity, body, cache and initial CLI/library
export responsibilities are implemented on the supported OFF source build
before any of their real Lake entry checks. No child is marked delivered
until the complete candidate passes their joint required component, setup,
outcome, interruption and sink controls. The smallest existing native cases
provide working feedback once that candidate can execute them; they do not
replace the full suite or permit incomplete earlier history.

Before the first actual Lake CLI/library invocation, select that complete
candidate interface. T006 then executes the registered TOML case, the
unchanged prepared-LAKE wrapper with both outer and inner setup, the complete
registered suite and applicable native benchmark/source gates, including
every original pkg/misc_dir/Lake build path and case/fixture attachment.
T007 publishes only after that closure. No original test or final acceptance
is omitted, and no later measurement is presented as evidence of an
unobserved earlier execution.

N11's fixed first-producer controls retain the earlier non-Lake compiler/header/
measurement matrix and additionally use misc_dir/plugin's original compile,
link and expected plugin failure, misc_dir/rc_sticky's native executable, and
Markdown's actual one-example case. For the latter use section Plain with
the existing twelve-backtick example fence, markdown x, separator '.', and
expected HTML <p>x</p>; the native extractor appends the newline. Its pass
gives the native 1/1 summary and exit0. Changing only the expectation to <p>y</p> gives 0/1 and
exit1; no examples gives the existing exit2. Section filtering excludes the
unselected example without fabricating a case. Require actual per-case starts/
outcomes, interruption and sink-failure behavior with unchanged native output.

At T006 retain the complete TOML-case matrix and both actual Lake routes above,
including valid and invalid environment setup before spawn. Run
pkg/builtin_attr's actual build and pkg/rebuild's original sequence:
initial build, then every declared source edit, Basic rebuild and no-build
success. Retain user_plugin and the path-with-spaces native assertions, a
direct $LAKE example and its generated program, and the actual selected
server/docparse/benchmark case drivers. The entire native suite supplies its
unchanged results in addition to these separating controls. Compare the
standard generated CTest manifest modulo only the optional observation prefix;
do not produce a second scheduler, completion manifest or expected-result file.

## Existing lakeprof and test trace consumers

The source already uses [Kha/lakeprof][lakeprof-source] with its [documented analysis][lakeprof-readme] in the pinned
[build benchmark][build-benchmark]. Keep its existing record/report workflow,
critical/rebuild-path analysis, module metrics, DOT and Chrome/Perfetto output.
Its complete implementation at 4b456daea316fae73974c468e52b9b1807f6007d was
compared with the required native producer:

| Required fact | Existing source behavior | Consequence |
| --- | --- | --- |
| Execution clocks | record timestamps merged output lines on receipt, to three decimals; parse subtracts the displayed Built duration and add_dep can shift the inferred start | These reconstructed times do not establish actual starts, interrupted work or unrounded native execution intervals. |
| Producer and dependency identity | Nodes are keyed by displayed name; module dependencies come from lake query --no-build --json headers, with a special c.o edge | Preserve useful module analysis, but do not treat it as actual producer-occurrence, both pure-join input families, dynamic bind or pre-registration identity. |
| Failure, optional and cancellation results | parse accepts the Built completion pattern; record retains outer process failure | An outer result and raw log do not supply every original JobResult/native monitor disposition. |
| Interrupted starts | Raw lines are flushed, but graph nodes need a matching completion line | Useful partial diagnostic output cannot invent an absent native start or completed result. |

The existing [tests/trace_timings.py][test-trace] is another diagnostic
consumer. Its default collector timestamps CTest stdout on receipt and
reconstructs completed intervals; its --strace route parses a later
strace -f -ttt log, closes an unfinished slice at its last observed timestamp,
and normally deletes intermediate logs. Neither route acknowledges a required
start to the shared sink before native continuation or supplies in-process
declared case results. Keep this existing visualizer and its actual meanings;
do not relabel reconstructed ends as completed lifetimes or build a replacement.

The minimal additional producer remains the bounded native Job/action/monitor
interface and the actual test/command/case attachments into the existing QC
sink. No lakeprof fork, new profiler, graph-analysis engine, trace viewer,
record store or scheduling layer is selected. Native complete events supply
facts those current consumers cannot reconstruct. Existing analysis is retained
at its actual coverage; optional further analysis is not a new core prerequisite.


### Existing Lake build benchmark after the OFF bootstrap

The [existing build benchmark][build-benchmark] builds the stage3 standard
library with stage2 and passes `LAKE_EXTRA_ARGS` through its existing
lakeprof/measure.py wrappers. The initial `USE_LAKE=OFF` bootstrap uses
leanmake and does not consume that Lake argument slot. Its initial OFF setting
is therefore not evidence that the benchmark later exercised the Lake path.

After T002–T005 supply the completely observed OFF-bootstrap stage1, configure
an ordinary separate Unix Makefiles build directory with untyped
`-DUSE_LAKE=ON` and
`-DSTAGE1_PREV_STAGE=<exact qualified OFF-bootstrap stage1>`, retaining the
same declared compiler, `LLVM=OFF`, pinned dependency identities and observation
inputs. Before configuring this separate root, use T001's complete recorded
preparation at that root as follows. Let `qualified_on_build` name its absolute
build directory and set `on_mimalloc` to
`$qualified_on_build/mimalloc/src/mimalloc`. This literal layout is required:
[src/CMakeLists.txt][src-cmake] copies `../mimalloc/src/mimalloc/include/mimalloc.h`
relative to each stage build, and [src/runtime/CMakeLists.txt][runtime-cmake]
uses that same sibling's `include` and `src` directories. An absolute
FetchContent override pointing only at the OFF tree does not supply them.

Materialize the pinned mimalloc source in that exact ON-root path through
ordinary recorded Git commands. A cold local reuse may clone the already
verified OFF-root checkout with `git clone --no-hardlinks --no-checkout`,
then check out `acf2fdd329f9dc2a7ffe3f12a133fe7175e39378` detached; ordinary
recorded acquisition of that same pin also remains valid. Verify the actual
commit, clean source contents and required header/runtime-source files at the
new path before root configuration. For an existing prepared ON-root checkout,
record and verify that actual source and its reuse; do not invent a fetch or
silently repair a changed/missing input. Run materialization, integrity checks
and failures through the same released QC T002/T011 observation interface.

Only after that succeeds, bind
`-DFETCHCONTENT_SOURCE_DIR_MIMALLOC=<absolute ON-root mimalloc path>` in the
new root's configure arguments. Preserve the already verified LEANTAR and all
three CADICAL/CADICAL_LIB/CADICAL_INCLUDE_DIR inputs, compiler/cache commands,
flags and observation context; their supported absolute paths may be reused.
Do not remove the override and let CMake acquire the source without the
required observations. Qualify cold/reused ON-root preparation and wrong-pin,
missing-header/source, interrupted-copy/checkout and record-failure controls;
a failed preparation stops before configuration. This same per-root
preparation is mandatory for the archive's ON stage2 even when the optional
benchmark is not selected.

The [root CMake source][root-cmake] collects STAGE1_* cache options, skips a
new stage0 when STAGE1_PREV_STAGE exists, and places STAGE1_ARGS after the
default PREV_STAGE and CL_ARGS. The later stage1 therefore uses that qualified
producer; stages2/3 inherit ON. Record the actual generated cache and commands
during implementation rather than treating this source derivation as a build.

Prepare the ordinary stage2 target. Its existing stage2 benchmark entry
configures stage3 through stage3-configure, then uses the unchanged
clean-stdlib/make_stdlib driver. The [stdlib make source][stdlib-make] ON branch
really invokes the selected stage2 Lake and consumes LAKE_EXTRA_ARGS.
Keep the exact benchmark targets, LAKE_OVERRIDE_LEAN/fake_root identities,
compiler/runtime flags, native measurement scopes and existing lakeprof
analysis. The wrappers and metrics remain unchanged; do not add a recorder
child inside perf's measured target interval.

Do not globally switch the old OFF tree to ON and assume the same producer
chain: the root also forwards this setting toward stage0, whose normal hash
configuration changes before its own stdlib is forced OFF. Reusing the complete
qualified stage1 through the supported override avoids an unobserved old
stage0 Lake and requires no hash patch. T006 qualifies this actual optional or
registered benchmark route when selected, while preserving every original
suite obligation. This feature requests no additional benchmark target,
metric or planning-time benchmark run.

### Unchanged native compiler and archive qualification

[src/CMakeLists.txt][src-cmake] defaults LEANC_CC to CMAKE_C_COMPILER and
configures [src/Leanc.lean][leanc-source], which embeds and spawns that compiler.
The selected process observation leaves both real compiler settings unchanged.
Preserve any existing native release-profile/root-relative compiler choice and
the actual stage forwarding; inspect the resulting caches and generated
Leanc.lean. No run-private recorder executable may become a distributed default.

The native build-only [leanc.sh template][leanc-build], stdlib LEAN_CC/cache
configuration and LEAN_TEST_VARS keep their original commands and flags.
Do not set LEAN_CC in a fresh client to mask a wrong distributed compiler:
the public executable clears internal compiler/linker flags under that override.

T007 qualifies the actual archive outside the producing checkout, with LEAN_CC
unset and no private recorder paths available. Exercise ordinary public leanc
compilation/linking, its flag-reporting options and the normal Lake client;
inspect the actual compiler execution and retained flags. The optional observer
uses only its published shared interface. A separate release build also uses
the complete required timing route and qualifies its actual source/compiler/
library/archive tuple. Preserve the actual compiler and native cache identities and reported version;
do not forge hashes, invalidate caches to conceal a changed compiler, or hide a
necessary dependency-tuple adoption.
## Native controls and delivery

Existing owners are `tests/lake/tests/failFast`, `logLevel`, `noBuild`, `trace`,
`rebuild`, [cache][cache-test], [cacheTransfer][transfer-test] and
[ltar][ltar-test]. The cache-transfer fixture already runs a local server and
checks real download, hash-mismatch and no-refetch outcomes; it does not require
an external cache service. The archive fixture checks real unpack, restored
artifacts and stale-hash rejection. The [native test runner][test-runner] accepts an actual `LAKE`
path and preserves its exit status. Their existing assertions fix failure-level
classification, fail-fast continuation suppression, exit 3 on required no-build
work, trace reuse/rebuild, and changed-dependency behavior. Extend these owners
and add the missing optional-failure, interrupted-action, concurrent-run and
library/CLI observation controls in the same native test family. The actual
cases and required outcomes must be carried into the subsequent feature
specification and tasks; the pending specification draft names them N01–N13.

### Distribution and the existing compiler/Mathlib tuple

The initial consumer source is `lean-categories` at
`a1cee9e98fb3c5a0365d1179655783e808c33f6d`. Its actual
[manifest][initial-manifest] selects Mathlib
`9f5e3ee2890d150b4b0cd169c90365256c03287b`; both its
[toolchain file][initial-toolchain] and that Mathlib revision's
[toolchain file][mathlib-toolchain] select `leanprover/lean4:v4.37.0-rc2`.
This fixes the initial source tuple. The release worker must additionally
measure the actual compiler/library/archive and reused artifact digests; a
source pin alone does not establish binary compatibility.

The standalone commands in the pinned [Lake README][lake-readme] are not a
usable build recipe at this revision: the full tracked source has no
`src/lake/build.sh`, `lakefile.lean`, `lakefile.toml` or `Makefile`. The actual
`lake` target in [src/CMakeLists.txt][src-cmake] depends on `lake_shared`,
`leanshared` and `make_stdlib`. The generated [src/lakefile.toml.in][bootstrap-lake]
is a bootstrap library configuration, explicitly not the executable build.
Do not create a new standalone package or copy the native build to avoid those
dependencies. The ordinary supported fork source build is the producer route.

### Initial Linux archive construction and publication

The initial product is the Linux x86-64 producer on the explicitly qualified
native OS/ABI profile. Its build starts at recorded T001 preparation, continues
through the complete T002–T005 producer, and passes T006 on the exact final
source and selected OFF-to-ON stage chain. The release worker records the real
compiler, shared-library prerequisites, generated CMake caches and install
manifest. A Linux label alone does not prove relocatability or compatibility.

The pinned [tag CI][tag-ci] selects check level 3 for a fork tag, includes
macOS/Windows and stamped stage2 builds, and makes publication depend on that
whole matrix. Its [build template][build-template] starts a fresh build with
the normal previous stage, can invoke old stage0 Lake, and explicitly builds
external lean4lean/con-leche and Cargo-based nanoda/con-ron before installation.
Those external targets are `EXCLUDE_FROM_ALL` in [src/CMakeLists.txt][src-cmake].
The upstream-only [PR publication workflow][pr-release] is not a fork-local
alternative. Neither automatic tag creation through an API nor a fresh-client
check of the finished archive establishes that its earlier construction used
the required qualified observers.

| Construction choice | Source-backed consequence | Decision |
| --- | --- | --- |
| Reuse the already qualified native Linux stage2, its generated install rules and the existing tar/zstd format | Preserves the actual observed OFF-to-ON chain, native build/test results and exact delivered artifacts | Selected |
| Drive the unmodified fork-tag matrix, or adapt that complete matrix for this first release | The former runs unqualified earlier Lake/platform/Cargo paths; the latter would require additional platform and external-producer qualification beyond this Linux dependency | Keep its ordinary releases intact; it is not the first-core artifact constructor |

For the selected route, T006 must qualify the actual ON stage2 used by T007,
including the complete registered native suite and N01–N11/N13 controls on
that tuple. Prepare that stage through the supported
`STAGE1_PREV_STAGE=<qualified OFF stage1>` route even when the optional existing
benchmark is not selected; preserve the benchmark's separate original
obligations. The source includes the maintained release policy before this
qualification. If its content, build options or source identity changes,
rebuild and requalify the affected native closure before packaging.

The [native install rules][src-cmake] own the binaries, libraries, headers,
sources and licenses. Invoke [CMake's existing install operation][cmake-install]
on the qualified stage2, with an empty task-owned destination:

```sh
cmake --install "$qualified_on_build/stage2" --prefix "$install_root/$release_dir"
tar -C "$install_root" -cf - "$release_dir" | zstd --no-progress -o "$archive"
sha256sum "$archive"
```

Here the paths and release directory name are recorded outputs of the actual
qualified build. Run the pipeline with pipe failure propagation through the
same published QC002/QC011 route, preserving their distinct native-semantic
and asynchronous descendant guarantees. CMake installs an already built
binary tree without invoking its generated build system; the root project's
`install` instead forwards to stage1, so it is not this stage2 selector.
The tar/zstd construction reuses the pinned build template's archive format.
Keep the real native defaults and install rules; no stamping reconfiguration,
compiler replacement, private wrapper path or hidden fresh release build may
occur after qualification. If a separate archive build is necessary, its whole
actual preparation, OFF-to-ON construction and native acceptance run under
the same required observations before installation.

T005, within the complete T002–T005 predecessor unit, owns one narrow
maintained-fork publication-policy source change in the existing
`.github/workflows/ci.yml`: use the [documented ordered tag patterns][tag-filters]
`['*', '!cas-native-build-*']` for its push trigger. This reserves only the
versioned `cas-native-build-<full source commit>` namespace for these already
qualified Linux artifacts. Preserve the existing branch, pull-request, merge,
schedule, dispatch and other tag behavior. The pinned inventory of all twenty
workflows has no other tag-push or release/create build trigger; recheck the
actual release source before delivery. This is an explicit reviewed owner
change, not a disabled workflow, token-based event suppression or skipped
native acceptance. No new workflow, repository, build runner or artifact
registry is introduced. T005 includes this source change and the reusable
release instructions before T006's exact-final-source build and full native
qualification. T006 qualifies that complete source; T007 consumes its
qualified stage2, verifies the already established policy and performs
installation, fresh-client qualification and publication. T007 does not own
a policy edit that would first change the qualified source after T006.

After the complete native and fresh-client checks, the authorized publisher
creates the exact-source tag, verifies its remote target, and uses the
[ordinary release CLI][release-cli], with explicit archive/checksum assets:

```sh
gh release create "$release_tag" "$archive" "$checksums" \
  --repo dzackgarza/lean4 --verify-tag --latest=false --notes-file "$release_notes"
```

The notes bind the source commit, generated build/install tuple, complete
native acceptance, archive digest, shared timing publication and actual
consumer profile. Verify the published tag target and downloaded asset bytes.
Retain the exact source-tag and downloaded-asset identities for this release:
no tag force-update or asset replacement is permitted. If GitHub's existing
[release-immutability policy][release-immutability] is already enabled, use its
protection and record that fact; a draft is still mutable. Enabling or changing
a repository-wide setting is not a delivery prerequisite or an assigned task.
The required native qualification, consumer pinning, published digest and
no-replacement obligations apply independently of that optional platform
setting; do not describe a digest alone as platform enforcement.

Fresh-client N12 runs outside the producing checkout and without its build
directories or private recorder paths. Use the actual required native Linux
libraries/ABI; check that the installed binaries resolve those declared
dependencies and that public `leanc` compiles/links with `LEAN_CC` unset.
Then qualify the existing separate-installation path in
[Lake.Config.InstallPath][install-path]: invoke the fork Lake with
`LAKE_OVERRIDE_LEAN=true` and `LEAN_SYSROOT` selecting the unchanged original
Lean installation. Lake keeps its own matching libraries while its
`LeanInstall` uses the actual original compiler and reported git hash.
Record the source, archive digest, Lake/library identities, original compiler
and exact Mathlib revision/artifact tuple. The fresh client imports the
observation API, reuses the actual original Mathlib artifacts and executes
the complete library/CLI N10/N12/N13 controls. These are required tests,
not a claim that compatibility has already been established.

If that profile fails qualification, T007 must qualify the complete affected
compiler/dependency tuple and supply the explicit rebuild and adoption inputs
to QC T006 and CAS T160 before first use. It cannot override a git hash,
silently select a different compiler, discard Mathlib validation or claim old
artifacts remain reusable. The same observed construction and publication
route applies to the affected tuple. A local source commit, linked build
directory, unqualified source-only archive or stock tag workflow is insufficient.
Upstream merge is not a prerequisite.


The first release is based on the selected 4.37.0-rc2 source. T008 separately
qualifies the additional notebook compiler pins actually required by its
preserved tasks. Its qualification does not block the initial core. The native
implementation owns no CAS startup profile, semantic interpreter or notebook
source repair. Those remain with their actual owner tasks.

[fork]: https://github.com/dzackgarza/lean4
[ai]: https://github.com/dzackgarza/ai/blob/main/specs/000-feedback-loop/tasks.md
[timing-policy]: https://github.com/dzackgarza/ai/blob/7c57ecc7b8669ebaa945657e5e60df0f0761d3fb/spec-kit/workflows/README.md#L1929-L1933
[qc]: https://github.com/dzackgarza/ai-review-ci/blob/main/specs/000-feedback-loop/tasks.md
[context]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/Build/Context.lean
[register]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/Build/Job/Register.lean
[run]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/Build/Run.lean
[job]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/Build/Job/Monad.lean
[basic]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/Build/Job/Basic.lean
[common]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/Build/Common.lean
[module]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/Build/Module.lean
[package]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/Build/Package.lean
[index]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/Build/Index.lean
[topological]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/Build/Topological.lean
[root-cmake]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/CMakeLists.txt
[presets]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/CMakePresets.json
[build-guide]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/doc/make/index.md
[stdlib-make]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/stdlib.make.in
[lean-make]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lean.mk.in
[cmake-instrumentation]: https://cmake.org/cmake/help/v4.4/manual/cmake-instrumentation.7.html
[compiler-launcher]: https://cmake.org/cmake/help/v4.4/prop_tgt/LANG_COMPILER_LAUNCHER.html
[cmake-config-dir]: https://cmake.org/cmake/help/latest/envvar/CMAKE_CONFIG_DIR.html
[cmake-source]: https://github.com/Kitware/CMake/blob/v4.4.5/Source/cmake.cxx
[cmake-profiler]: https://cmake.org/cmake/help/v4.4/manual/cmake.1.html#cmdoption-cmake-profiling-format
[compiler-id]: https://github.com/Kitware/CMake/blob/v4.4.5/Modules/CMakeDetermineCompilerId.cmake
[configure-log]: https://cmake.org/cmake/help/v4.4/manual/cmake-configure-log.7.html
[test-runner]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/lake/run_test.sh
[development]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/doc/dev/index.md#dev-setup-using-elan
[cache-test]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/lake/tests/cache/test.sh
[transfer-test]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/lake/tests/cacheTransfer/test.sh
[ltar-test]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/lake/tests/ltar/test.sh
[lake-readme]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/README.md
[src-cmake]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/CMakeLists.txt
[bootstrap-lake]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lakefile.toml.in
[install-path]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/Config/InstallPath.lean
[initial-manifest]: https://github.com/dzackgarza/lean-categories/blob/a1cee9e98fb3c5a0365d1179655783e808c33f6d/lake-manifest.json
[initial-toolchain]: https://github.com/dzackgarza/lean-categories/blob/a1cee9e98fb3c5a0365d1179655783e808c33f6d/lean-toolchain
[mathlib-toolchain]: https://github.com/leanprover-community/mathlib4/blob/9f5e3ee2890d150b4b0cd169c90365256c03287b/lean-toolchain

[store]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/Build/Store.lean
[cmake-instrument-source]: https://github.com/Kitware/CMake/blob/v4.4.5/Source/cmInstrumentation.cxx#L414-L443
[cmake-profile-source]: https://github.com/Kitware/CMake/blob/v4.4.5/Source/cmMakefileProfilingData.cxx
[compiler-command]: https://github.com/Kitware/CMake/blob/v4.4.5/Help/variable/CMAKE_LANG_COMPILER.rst
[linker-launcher]: https://github.com/Kitware/CMake/blob/v4.4.5/Help/prop_tgt/LANG_LINKER_LAUNCHER.rst
[custom-launcher]: https://github.com/Kitware/CMake/blob/v4.4.5/Help/prop_gbl/RULE_LAUNCH_CUSTOM.rst
[project-include]: https://github.com/Kitware/CMake/blob/v4.4.5/Help/variable/CMAKE_PROJECT_INCLUDE.rst
[make-overriding]: https://github.com/mirror/make/blob/4.4.1/doc/make.texi#L9210-L9266
[make-shell]: https://github.com/mirror/make/blob/4.4.1/doc/make.texi#L4217-L4245
[make-jobserver]: https://github.com/mirror/make/blob/4.4.1/doc/make.texi#L12334-L12408

[leantar-release]: https://api.github.com/repos/Kha/leangz/releases/tags/v0.1.22-pre2
[mimalloc-pin]: https://github.com/microsoft/mimalloc/commit/acf2fdd329f9dc2a7ffe3f12a133fe7175e39378
[cadical-pin]: https://github.com/arminbiere/cadical/commit/c60730422e758ef1cebe7aeddf2dda31c996bf04
[fetchcontent-source]: https://github.com/Kitware/CMake/blob/v4.4.5/Modules/FetchContent.cmake#L785-L796
[cadical-make]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/cadical.mk
[ctest-source]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/CMakeLists.txt
[add-test]: https://github.com/Kitware/CMake/blob/v4.4.5/Help/command/add_test.rst
[test-launcher]: https://github.com/Kitware/CMake/blob/v4.4.5/Help/prop_tgt/TEST_LAUNCHER.rst
[toml-test]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/lake/tests/toml/test.sh
[leanc-source]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/Leanc.lean
[leanc-build]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/bin/leanc.in

[test-util]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/util.sh

[test-env]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/with_env.sh.in

[compile-test]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/compile/run_test.sh

[compile-bench]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/compile/run_bench.sh

[header-builder]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/build_lean_header_snapshots.sh

[lake-test-common]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/lake/tests/common.sh

[lake-cli-main]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/CLI/Main.lean

[test-measure]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/measure.py

[test-repeat]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/repeatedly.py

[toml-body]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/lake/tests/toml/Test.lean

[focused-native]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/.claude/CLAUDE.md

[toml-empty]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/lake/tests/toml/tests/valid/empty-file.json

[lakeprof-source]: https://github.com/Kha/lakeprof/blob/4b456daea316fae73974c468e52b9b1807f6007d/lakeprof.py

[lakeprof-readme]: https://github.com/Kha/lakeprof/blob/4b456daea316fae73974c468e52b9b1807f6007d/README.md

[build-benchmark]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/bench/build/run_bench.sh

[test-trace]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/trace_timings.py

[async-bench]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/async/compile_bench/run_bench.sh

[elab-driver]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/elab/run_test.sh

[deprecated-driver]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/deprecated/elab/run_test.sh

[elab-bench-driver]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/elab_bench/run_bench.sh

[elab-fail-driver]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/elab_fail/run_test.sh

[misc-driver]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/misc/run_test.sh

[misc-bench-driver]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/misc_bench/run_bench.sh

[misc-dir-tree]: https://github.com/leanprover/lean4/tree/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/misc_dir

[pkg-tree]: https://github.com/leanprover/lean4/tree/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/pkg

[lake-tree]: https://github.com/leanprover/lean4/tree/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/lake

[markdown-runner]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/markdown_conformance/runner.lean

[docparse-driver]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/docparse/run_test.lean

[server-runner]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/Lean/Server/Test/Runner.lean

[size-benchmark]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/bench/size/run_bench.sh

[vcgen-driver]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/bench/vcgen/lib/Driver.lean

[inundation-driver]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/lake_bench/inundation/run_bench.sh

[compiler-example]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/doc/examples/compiler/run_test.sh

[verif-driver]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/verif/run_test.sh

[lint-source]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/lint.py

[lake-util-proc]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/Util/Proc.lean

[lake-cli-actions]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/CLI/Actions.lean

[lake-cli-serve]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/CLI/Serve.lean

[lake-cli-check]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/CLI/Check.lean

[lake-cli-samply]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/CLI/Samply.lean

[lake-cache-config]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/Config/Cache.lean

[lake-resolve]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/Load/Resolve.lean

[library]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/Build/Library.lean

[load-config]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/Load/Config.lean

[load-workspace]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/Load/Workspace.lean

[load-package]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/Load/Package.lean

[load-elab]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/Load/Lean/Elab.lean

[load-lean]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/Load/Lean.lean

[load-eval]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/Load/Lean/Eval.lean

[load-toml]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/Load/Toml.lean

[workspace-config]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/Config/Workspace.lean

[rebuild-config]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/lake/tests/rebuild/lakefile.lean

[ccache-wrappers]: https://ccache.dev/manual/4.7.html#_using_ccache_with_other_compiler_wrappers
[ccache-current-wrappers]: https://ccache.dev/manual/latest.html#_using_ccache_with_other_compiler_wrappers
[lake-tests-config]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/lake/lakefile.toml

[qc-design]: https://github.com/dzackgarza/ai-review-ci/blob/5aacf4ee826cc2cceccc6a107bec31d72113f2d3/specs/000-feedback-loop/research.md

[lake-config-env]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/Config/Env.lean


[tag-ci]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/.github/workflows/ci.yml
[build-template]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/.github/workflows/build-template.yml
[pr-release]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/.github/workflows/pr-release.yml
[cmake-install]: https://cmake.org/cmake/help/v3.21/manual/cmake.1.html#install-a-project
[tag-filters]: https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#onpushbranchestagsbranches-ignoretags-ignore
[release-cli]: https://cli.github.com/manual/gh_release_create
[release-immutability]: https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/establish-provenance-and-integrity/prevent-release-changes

[runtime-cmake]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/runtime/CMakeLists.txt#L22-L32

[context-cmake-c]: https://github.com/Kitware/CMake/blob/v3.28.3/Modules/CMakeDetermineCCompiler.cmake

[context-cmake-cxx]: https://github.com/Kitware/CMake/blob/v3.28.3/Modules/CMakeDetermineCXXCompiler.cmake

[context-cmake-cflags]: https://github.com/Kitware/CMake/blob/v3.28.3/Modules/CMakeCInformation.cmake

[context-cmake-cxxflags]: https://github.com/Kitware/CMake/blob/v3.28.3/Modules/CMakeCXXInformation.cmake

[context-cmake-linkflags]: https://github.com/Kitware/CMake/blob/v3.28.3/Modules/CMakeCommonLanguageInclude.cmake

[context-leanc]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/bin/leanc.in

[context-with-env]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/with_env.sh.in

[context-lake-env]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/Config/Env.lean

[context-install]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lake/Lake/Config/InstallPath.lean

[context-env-test]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/tests/lake/tests/env/test.sh

[lean-mk]: https://github.com/leanprover/lean4/blob/97c12b4b3a30da846df0acb6ea9bedffa21428ea/src/lean.mk.in

[context-make]: https://www.gnu.org/software/make/manual/make.pdf
