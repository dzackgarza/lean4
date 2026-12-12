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
Emit execution start only when the body really enters, with the native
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

## Bootstrap before the new observer exists

The producer first consumes the complete, independently published
[QC feature000 T002 base recorder][qc] and [AI feature000 T001 contract][ai].
It does not consume QC T006 or T009 to build their prerequisite. The exact
ordering is in [dependencies.dot](dependencies.dot). T002 is a required future
release of the existing QC owner; the baseline hook timer records at hook exit
and is not already a command-lifecycle implementation. Bind the bootstrap to
that release's actual revision and documented invocation contract, without
inventing a command name in this feature.

The pinned [root CMake configuration][root-cmake] rejects non-Makefile
generators. Its [release preset][presets] selects Unix Makefiles, and the
[upstream build guide][build-guide] uses `cmake --preset release` followed by
`make -C build/release`. Select that ordinary route with `USE_LAKE=OFF` and
the preset's existing `LLVM=OFF` default for the first producer. A Ninja log
is not a supported bootstrap source for this pin. The inspected rack already
had CMake 4.4.5; this planning change installs or builds nothing.

### Comparison and authoritative lifecycle source

| Candidate | Actual coverage and limit | Selected use |
| --- | --- | --- |
| CMake 4.4.5 instrumentation snippets | [InstrumentCommand][cmake-instrument-source] stores its start in memory, invokes the command, and writes a snippet only after return; configure snippets wait until generation. An interrupted command can leave no constituent start. CollectTimingData ignores callback status and then deletes the index and snippets. | Excluded from the required lifecycle path. No automatic snippet query/callback is enabled by the selected bootstrap. |
| CMake script profile and configure log | [Profile entries][cmake-profile-source] and configure-log results are diagnostic output. Their existence does not establish the required durable command-start acknowledgement and checked record publication. | Optional diagnostics only; neither closes an interrupted command or replaces a missing required record. |
| Standard compiler/linker launchers | [Compiler launchers][compiler-launcher] and [linker launchers][linker-launcher] prefix generated tool commands on this generator. Initial [compiler-identification][compiler-id] calls execute the compiler command directly, outside target launchers. | Useful native attachment points, but insufficient as the sole source. Do not use CTest-internal RULE_LAUNCH_COMPILE as a project mechanism. |
| Released QC T002 command-lifecycle interface at the actual tool/rule boundary | Persists the actual start before invoking the original command, retains monotonic lifetime and exit/signal independently of recorder outcome, and uses the same existing normalized records and publication route. | Sole authoritative source for required bootstrap command lifecycles. Native build configuration supplies attachment points; it does not supply another recorder or runner. |

A required start must be durably accepted before its command begins. A failure
to record cannot be reported as complete coverage. A completed native command
keeps its actual exit/signal even when recording or later ingestion/publication
fails; that separate failure prevents acceptance of the history. Interruption
leaves an actual unmatched start and observed enclosing outcome, not a fabricated
end. Do not infer current durations from replayed logs, overlap or captions.

### Exact attachment points on the unchanged build route

Use configuration-only tool views of the released QC command interface, each
bound to the actual underlying executable and its existing arguments. They
delegate execution and recording to that one interface; they implement no
scheduler, recorder, toolchain or replacement build recipe. Their public
stdout/stderr, cwd, environment, signals and child result remain those of the
original tool. Record the actual executable identity as well as the view used.

| Actual operation | Source-grounded attachment and required preservation |
| --- | --- |
| Source/environment preparation and the top-level configure, build and test commands | Invoke each actual command through the released QC interface. Explicit pinned leantar, mimalloc and cadical preparation and native CTest entry attachment are specified below; wrapping only the enclosing configure/CTest command is insufficient. |
| C/C++ compiler identification, direct configure queries, ABI/try-compile work, generated compilation and linking | At the first configure, select fixed compiler-command views through the documented [CMAKE_<LANG>_COMPILER][compiler-command] interface. Each view delegates to the exact original C or C++ compiler. This also covers direct compiler-ID calls that bypass target launchers; do not change CMake's compiler midway through a build tree or rely on a compiler argument list which the pinned handwritten Make files do not propagate. Require the unchanged compiler identity, version, ABI decisions and original argument sequence. Configure the distributed LEANC_CC independently as described below. |
| Existing compiler-cache requests, when that cache launcher is actually selected | Keep the existing launcher and its cache behavior. The standard compiler-launcher setting may place the same QC interface around the actual cache command. That is a cache-request lifecycle, with an actual compiler child only on a miss; it is not a duplicate claim of compiler execution on a hit. No additional QC compiler-launcher layer is needed when the compiler view already owns that command. |
| Generated archives and custom rules, including stage configure/build commands | Use corresponding fixed views for the actual archiver/ranlib tools and the documented [RULE_LAUNCH_CUSTOM][custom-launcher] prefix for custom commands. Use the documented [CMAKE_PROJECT_INCLUDE][project-include] configuration hook before the relevant targets are defined. Supply it explicitly to the initial root and both selected stage configurations using the pinned root's ordinary CMAKE_ARGS/STAGE0_ forwarding; verify their actual caches rather than assume propagation. |
| Handwritten stdlib recipes | [stdlib.make.in][stdlib-make] already selects `SHELL := $(LEAN_BASH) -eo pipefail`. Point LEAN_BASH at the same released interface's shell view, retaining those exact flags. Preserve the existing `+` recursive rules and literal `$(MAKE)` calls. |
| Inner leanmake recipes and actual Lean, C-compiler and archive invocations | [lean.mk.in][lean-make] has its own `/usr/bin/env bash -euo pipefail` shell. The selected non-LLVM route's existing EXTRA_LEANMAKE_OPTS slot supplies command-line overrides for that exact shell and the actual LEAN/LEANC/LEAN_AR command views, while retaining all existing LEANMAKE_OPTS. Use the corresponding STAGE0_ input for stage0. Do not overwrite the default option list or change either shell's flags. The actual stage0 templates have the same slots. |
| Literal auxiliary tool commands in the selected native recipes | A process-local view of the actual named tool, such as the literal archiver or strip command, uses the same QC interface. Keep the real resolved binary and arguments. Recipe-shell, cache-request and tool-child records are distinct nested operations, not repeated measurements of one operation. |

The root and stage configurations, native compiler commands, generated custom
rules and nested Make tools must all pass their actual inherited context and
[jobserver descriptors][make-jobserver]. The normal [command-line override rule][make-overriding] supplies the Make inputs; do not substitute an environment-only SHELL setting, which [GNU Make ignores here][make-shell]. Do not consume or manufacture Make tokens, add another
parallel scheduler, force serial execution, or alter the configured build flags.
The [pinned source][src-cmake] deliberately preserves recursive Make jobserver
semantics. No manual edit of `stage0/`, generated recipe replacement or new
CMake/Make runner is selected. A future configuration using LLVM or another
compiler profile must qualify its actual option propagation before use; it
cannot silently discard a native option to fit this profile.

T001 must demonstrate the selected attachment coverage on both actual stages:
initial compiler-ID and try-compile attempts, generated compile/link/custom
commands, archives and nested leanmake tool calls. Its fixed controls include
an interrupted generated compile/link command with a durable unmatched start;
a completed command followed by failed recorder ingestion/publication, retaining
the command's true result and failing the history check; and concurrent recursive
Make work with unchanged jobserver/command outcomes. Every operation has one
authoritative lifecycle source. Optional native diagnostic files are not counted
as additional executions, and their absence or automatic cleanup cannot erase
the required QC records because the selected route does not depend on them.

The bootstrap uses the common recorder's ordinary durable pending records and
authorized publication into `records/timing/`. A fresh checkout must read the
published first-build history. Later QC T009 retains its complete selected-core
integration and is not a precondition of native T001. Existing heavy-work locks
and configured parallelism govern the future build; no source build is performed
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
rules and the same QC-observed compiler/archive/shell commands; it does not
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
commands. Keep the optional empty-by-default QC000 T002 argv prefix at all
five existing add_test COMMAND sites: pile, directory, header fixture, Lake
Bash -c and lint.py. Preserve the original suffix argv, names, cwd, environment,
labels, fixtures, dependencies, resources, skip and expected-failure properties.
The multiline Lake shell body remains one argument. CTest still selects,
schedules and classifies tests. [TEST_LAUNCHER][test-launcher] cannot cover
these arbitrary commands.

That prefix observes an enclosing process, not its constituent test work.
The native test environment [prepends the actual stage bin][ctest-source] and
[sources the selected script][test-env], so build-time compiler/Make views
do not establish the test-side coverage.

| Candidate | Actual coverage and decision |
| --- | --- |
| Only CTest/focused outer command prefixes | Retain them for real parent-process outcomes. They miss compiler, generated-program, interpreted-program, fixture and individual test-case invocations inside that process. |
| Only process-local compiler/PATH views | Keep qualified build uses. The actual test environment selects stage binaries directly; these views also miss generated binaries, sourced fixtures and native test-case callbacks. They are not the selected test integration. |
| Existing native command/fixture/reporting helpers plus their remaining direct calls | Selected. Consume the same released QC000 T002 command interface for external commands and its admitted native-event ingress at in-process operations. No second runner, recorder, scheduler or universal function tracer is added. |

T001 owns these concrete source attachments, all available before the later
native Job observer. Their executable/API spelling and compatible revision
come from the released QC000 T002 tuple. Native adapters consume that ingress;
they define no second event vocabulary or recorder. This plan does not invent
a client command or claim the old exit-only hook timer already supplies it.

| Existing execution owner | Complete attachment and native behavior retained |
| --- | --- |
| [util.sh][test-util] run_only and capture_only | Observe the actual executable call inside the existing helper. Retain EXIT/CAPTURED, argv, stdin, cwd, temporary-file ownership, redirection, set-x output and subsequent native status/output checks. All wrappers delegating to these primitives inherit that observation; do not count each wrapper as another execution. Recorder diagnostics/events cannot enter produced.out or its expected-output comparison. |
| util.sh source_init, run_before and run_after; Lake common.sh copy_to_work/init_git | Observe each actual setup/teardown occurrence with inherited context, and its executed external setup commands through the same released interface. Preserve source_init in the current shell, its variable changes, cwd effects, conditional absence, errexit and existing EXIT cleanup. Do not put a sourced fixture in a subprocess or add an if/OR wrapper which changes its error semantics. Abrupt exit retains its durable unmatched start and actual enclosing process outcome; do not fabricate normal completion. |
| [compile/run_test.sh][compile-test] and [compile/run_bench.sh][compile-bench] | Attach the same command interface to their direct Lean-to-C and leanc compile/link calls. The generated binary and interpreted Lean calls use capture_only. Preserve DO_COMPILE/DO_INTERPRET selections, original flags, before/after ordering, output normalization and TEST_EXIT. A disabled phase has no execution interval. |
| [build_lean_header_snapshots.sh][header-builder] | Observe both actual Lean stdin/header-save commands and the fixture's real reuse decision. If either snapshot is missing or older than Lean, the existing script executes both commands; if both are current it executes neither. Preserve pipes, stdin bytes, flags, artifacts and set-e/pipefail behavior. |
| [Lake common.sh][lake-test-common] primitive launches | Attach at test_cmd, test_run, program_out, lake_out, test_status_json, test_out_diff, test_err_diff, test_no_stderr, test_cmd_eq and test_eq. These are distinct existing launch owners; instrumenting only test_cmd/test_run is insufficient. Preserve their echo/capture/redirect behavior and raw status before the existing expected-status/output verdict. |
| [Lake CLI.env][lake-cli-main] and [TOML Test.lean][toml-body] | At CLI.env's existing IO.Process.spawn/wait, the optional published QC command prefix observes the actual non-build Lean child without parsing/reinterpreting its command or adding a Job dependency. Keep native env selection, args, wait/exit and observation-off behavior. At the existing testInvalid/testValid calls in the two main folds, use the same QC native-event ingress for each actual declared test path and native TestOutcome before display filtering. Preserve discovery/order, parser/checker code, result list, summary and exit. No event is inferred from a summary count and no internal parser/checker function becomes a new test. |

For direct non-Lake focused work, invoke the existing generated
with_stage1_test_env.sh entry through that same released QC command interface,
then the existing helper attachments supply its constituents. This preserves
the [documented elab/benchmark routes][focused-native] and the sourced script's
environment; it does not depend on add_test having run. For the existing
[focused Lake runner][test-runner], pass an explicit already-prepared LAKE
before entering it. In the selected observed route, absence of that input must
not silently execute its default lake query lake before recording: perform any
required query/build as separately recorded preparation, then supply its actual
result. Keep the runner's cwd, original shell body, LAKE env call and native exit.

The existing [TOML script][toml-test] invokes lake env lean --run with no package
configuration and no Lake build jobs. It therefore qualifies the actual
process/test-case ingress before the Job producer exists. Its native per-case
callbacks use the released QC ingress, not the later native T002 interface.
The complete actual Lake build/event matrix remains T006 after T002–T005.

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
OS-exec time; retain the original metric fields/scopes separately.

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
  command does not invent the second, and failure/interruption of either
  preserves actual produced files, native result and incomplete observations.
- Direct with_stage1 focused execution and the prepared-LAKE TOML route produce
  the same native outputs/statuses with observation disabled/enabled and no
  hidden lake query/build. Each entered TOML case has its original outcome.
  In an isolated copy, the committed valid/empty-file.toml with its [empty JSON expectation][toml-empty]
  passes and exits0; a nonempty expected table gives the native fail outcome
  and exit1,
  malformed/missing expected JSON gives the native error outcome. Preserve
  the actual program summary/exit and interrupted-case incompleteness.
- With TEST_REPEAT=3 and one highest/lowest sample dropped, all three real
  invocations are recorded while the native trimmed metric remains native.
  Also preserve duplicate-metric aggregation, pre-existing .repeatedly_tmp
  failure, command nonzero with/without -F, bad metric JSON and output failure.
  Compare metric meaning/scopes, not equality of noisy timing values.
- Preserve nonzero exits, raw signals versus CTest/CLI disposition, concurrent
  selection, admitted paths/arguments containing spaces and descendant
  interruption. A recorder failure cannot masquerade as an expected test
  failure or change the observed successful child result; it fails required
  history acceptance separately. No test implementation or execution is
  claimed by this design.

### Build-time compiler views and the distributed compiler

The compiler-command views are build inputs. They must not become the
installed public compiler default. [src/CMakeLists.txt][src-cmake] defaults
LEANC_CC to CMAKE_C_COMPILER, then configures [src/Leanc.lean][leanc-source].
That public executable embeds LEANC_CC and spawns it. Select the existing
LEANC_CC cache input independently as the actual release-profile compiler
(or its native ROOT-relative bundled compiler), while CMAKE_C_COMPILER
continues to select the observed build-time command view. Supply explicit
root/stage0/stage1 values using the existing argument forwarding, including
STAGE0_LEANC_CC; an untyped -DLEANC_CC input is forwarded to stage1, whereas
the root explicitly does not forward arbitrary typed non-CMAKE cache inputs.
Inspect the actual caches and generated Leanc.lean before publication.

The native build-only [leanc.sh template][leanc-build] still uses the configured
compiler view; keep its native flags and the existing stdlib LEAN_CC/cache
behavior. The native test harness's LEAN_TEST_VARS also keeps its original
semantics. These are not distributed public defaults. Setting LEAN_CC in a
fresh client is not a substitute for correct configuration: public Leanc.lean
clears internal compiler/linker flags when that environment override is set.

T007 qualifies the real archive outside the producing checkout, with no
access to its private views and with LEAN_CC unset. Exercise ordinary public
leanc compilation/linking, its flag-reporting options and the normal Lake
client path; inspect the actual executed compiler and retained flags, not
only strings in a package manifest. No installed runtime default may require
a run-private recorder path. The normal optional observer/QC client uses the
published interface, not the bootstrap views. If a separate release artifact
is built, that build itself uses the same required timing route and its
actual source/compiler/library/archive tuple is qualified. No rewrite of
the public toolchain or altered reported compiler identity is permitted.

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
specification and tasks; the pending specification draft names them N01–N12.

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

The [upstream development guide][development] supports a fork tag producing a
portable release. Publish that immutable source tag and matching native archive,
then qualify the existing separate-installation path in
[Lake.Config.InstallPath][install-path]: invoke the fork Lake with
`LAKE_OVERRIDE_LEAN=true` and `LEAN_SYSROOT` selecting the unchanged original
Lean installation. Lake keeps its own matching libraries while its `LeanInstall`
uses the actual original compiler and its reported git hash. Record the source,
archive digest, Lake/library identities, original compiler and exact Mathlib
revision/artifact tuple. A fresh client must import the observation API, reuse
the actual original Mathlib artifacts and execute the library and CLI controls.
This is required qualification, not an assertion that the two installations
are already binary-compatible.

If that profile fails qualification, T007 must instead qualify the complete
affected compiler/dependency tuple and supply the explicit rebuild and adoption
inputs to QC T006 and CAS T160 before their first use. It must not override a
git hash, silently select a different compiler, discard Mathlib validation or
claim the old artifacts remain reusable. A local source commit or linked build
directory alone does not satisfy either portable release route. The documented
fork tag naming/release rules apply; upstream merge is not a prerequisite.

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
