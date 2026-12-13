# Historical qualification: exact Lean4.32 and4.36 native producers

This is the fixed task acceptance for T009/T010 under the unchanged FR010
and complete T008 aggregate. It is not an implementation or a passing report.
Every planned test below is future work at the existing native test owner.
The initial4.37 producer remains on its accepted source and acceptance.

## Exact immutable inputs and receiving boundaries

| Task | Lean source | Original compiler and Mathlib | Receiving obligation |
| --- | --- | --- | --- |
| T009 | [v4.32.0, `8c9756b28d64dab099da31a4c09229a9e6a2ef35`](https://github.com/leanprover/lean4/tree/8c9756b28d64dab099da31a4c09229a9e6a2ef35) | Lean4.32.0; Mathlib `81a5d257c8e410db227a6665ed08f64fea08e997`, complete manifest blob `cbd060afa9cc866c4dd286da33b0accf9ecf68ee` | Notebook001 T003 retains immutable worker/client/script/conformance `c1e837554b4931709655beb2a32343d1f2ef5114` with consumer `4c6fedafccfe77af80ac632efa780e967d726c14` |
| T010 | [v4.36.0-rc2, `b35cb10cf2ced51a2fd1880cfdbf75c71ab7a35a`](https://github.com/leanprover/lean4/tree/b35cb10cf2ced51a2fd1880cfdbf75c71ab7a35a) | Lean4.36.0-rc2; Mathlib `5d0d3c0c77dbf2374216ade5470667f31eaa8786`, complete manifest blob `49eb2ab452972036a1561421577b24ece7d2daf0` | First Notebook001 T004 source port/qualification; its exact resulting worker/script/conformance pins then feed T012/T014 |

Preserve each complete manifest, not only its Mathlib row. The4.32 CAS
consumer's original manifest is blob `d62e0a421a84d3576d3c0b1996229b00271cc6ff`.
Its original worker entry is not the qualified candidate: the actual archived
`scripts/qualify_consumer.sh` updates the worker and Python dependency to the
supplied candidate, asserts the resolved SHA, then builds, sets up, performs the
roundtrip, runs `tests/test_e2e.py` and the actual semantic conformance file.
The pinned immutable script/candidate is c1e8375; do not call its older manifest
worker row a completed c1 qualification.

There is no already-qualified4.36 worker SHA in these source inputs.
Notebook T004 owns that actual future output and its five named toolchain/
Lake/manifest files, source port and preserved K:T352 prerequisite.
Notebook T012 owns the resulting worker/script/conformance checkout and its
separately resolved R9 consumer from integration/kernel-v1-20261106 or main
after PR87, with the original K:T038/T085/T086/T090 obligations. T010
publishes the complete native observation/compiler capability before those
checks. It does not wait for them and cannot claim their success from its own
native tests.

Both tasks follow initial T007 and completed CAS T172; T010 follows T009.
Neither is an input to the initial T172 or initial QC006/009. T008 closes
only after both complete native releases and retains every original historical
qualification/publication obligation.

## Inspected native owners

The source investigation read complete pinned bodies of Build.Job.Basic,
Job.Monad, Job.Register, Build.Context/Run/Store/Fetch/Common/Module,
Load.Config/Workspace/Lean/Lean.Elab, Config.InstallPath/Env/Cache, CLI.Main,
Util.Proc, the native runner and fixed fixture families at both revisions.
The task port preserves these exact native owners and original signatures;
it does not copy the4.37 source over an older scheduler or configuration system.

Relevant source differences are fixed here:

| Owner |4.32|4.36|
| --- | --- | --- |
| Build.Context/Run and fail-fast fixture | No failFast/cancelTk/canceled state or failFast fixture. The native monitor keeps its existing independent-work behavior after required failure. | Actual failFast/cancelTk and canceled disposition; the existing failFast fixture fixes completed slowA and suppressed slowB/slowC/Slow |
| Load.Lean.Elab | Blob `b3908d0cebb44cac15e48baa41cb439f6f94eaa5`: malformed trace JSON without reconfigure errors; private importEnvCache is observed inside its owner | Blob `310caef6fde1c6c5a7cda13c0e5debc53df324f8`: malformed trace re-elaborates with cfg.lakeOpts; trace writes flush before truncate; same-process cache stays at its actual owner |
| Config.Cache | The real download/hash/restore APIs exist although cacheTransfer/test.sh does not. `CacheService.downloadArtsService`, `downloadArtifact` and `downloadArtifactCore` supply the exact offline transfer route. | Full existing cacheTransfer fixture with local server, configured services, download/replay/corruption/truncation and transfer error controls |
| Native test wrapper | Blob `c55a44db584feb1ddc6dbe666f922e587126f16b` runs the whole directory by sourcing test.sh under Lake env | Blob `34cf79f2bab97a4d375660e33a6d23e8f9385339` runs the whole directory's executable test.sh and reports EXIT |
| Measurement | measure.py is the actual native invocation/resource owner; repeatedly.py is absent | Actual measure.py and repeatedly.py, including repeat selection and native aggregation/trimming |
| Release preset | Unix Makefiles; preserve its original strip/default choices | Unix Makefiles; actual STRIP_BINARIES=OFF preserved |

Source links are the exact
[4.32 Lake owners](https://github.com/leanprover/lean4/tree/8c9756b28d64dab099da31a4c09229a9e6a2ef35/src/lake/Lake)
and [4.36 Lake owners](https://github.com/leanprover/lean4/tree/b35cb10cf2ced51a2fd1880cfdbf75c71ab7a35a/src/lake/Lake).
Absence of a fixture is not absence of an existing capability. In particular,
T009 must add the source-backed offline transfer controls at the existing
cache test owner; it cannot omit N07.

## Preparation, source build and packaging at each pin

The independently published QC T002/T011 tuple records the first preparation,
configure, compiler-ID/try-compile, Make/leanmake, native test and measurement
constituents, including failed and interrupted commands. Native hooks use the
same context/reader; no second observer/runner/store or QC005 prerequisite is
introduced. Descendant process lifetimes remain distinct from actual in-process
Job/configuration/case timings and outcomes.

| Prepared native input | T0094.32 | T0104.36 |
| --- | --- | --- |
| mimalloc | v2.2.3 | v3.4.5 |
| leantar Linux x86-64 | v0.1.19 native archive | v0.1.20 native archive |
| cadical | rel-2.1.2 executable; original CMake source has no CADICAL_LIB or CADICAL_INCLUDE_DIR input | rel-2.1.2 executable, static libcadical and cadical.hpp; supply the actual CADICAL, CADICAL_LIB and CADICAL_INCLUDE_DIR inputs |
| Native build policy | Preserve CADICAL_USE_CUSTOM_CXX, original CXX/CXXFLAGS/LDFLAGS and native ccache choice | Preserve CMAKE_CXX_COMPILER, CADICAL_EXTRA_CXX_FLAGS, CADICAL_USE_LEANC_LINKER_FLAGS, CMAKE_AR and native PIC/visibility/cache choices |

These are direct
[4.32 CMake](https://github.com/leanprover/lean4/blob/8c9756b28d64dab099da31a4c09229a9e6a2ef35/CMakeLists.txt)
and [4.36 CMake](https://github.com/leanprover/lean4/blob/b35cb10cf2ced51a2fd1880cfdbf75c71ab7a35a/CMakeLists.txt)
inputs. Do not inject4.36's static-library options into4.32 or substitute
latest dependencies. Each separate OFF/ON root has its own verified pinned
mimalloc at the literal mimalloc/src/mimalloc layout and its own absolute
FetchContent override before configure. Record cold acquisition, verified reuse,
wrong/missing inputs, failure and interruption. Preserve the other prepared
inputs; no unobserved automatic acquisition is accepted.

At each exact candidate, the complete native route is its ordinary release
preset with USE_LAKE=OFF and the declared prepared inputs, followed by
`make -C build/release`. Port the complete observer through supported source,
never edited stage0. Use the fully qualified OFF stage1 as the actual
STAGE1_PREV_STAGE for a separately prepared native ON Makefiles root,
then `make -C <qualified ON root> stage2`. This mandatory delivered stage2
qualification is distinct from the optional source-selected Lake benchmark.
Preserve the full native test/benchmark selection and all real CTest paths:
`ctest --preset release --test-dir <qualified ON root>/stage2`, with the
original configured parallelism and required gates. Both pins' build-template
Install/Pack/Test owners supply this route; root install forwards to stage1
and is not the selected delivery command.

The final source includes the same complete reserved-tag policy qualified
by T011, ported to that pin's existing ci.yml without changing ordinary
branch/tag/PR/merge/dispatch/schedule behavior. After the complete source
qualification, install using
`cmake --install <qualified ON root>/stage2 --prefix <empty archive root>`,
package its complete native tar/zstd layout, and publish the exact-source
cas-native-build-<full commit> tag and downloaded-verifiable assets through
the accepted T007 route. No tag/asset replacement, repository-wide immutability
setting change, unqualified stock tag build or public leanc private-path
dependency is permitted. Any changed final source or separately built
archive repeats the affected complete observed qualification.

## Fixed N01–N13 acceptance by historical source

The rows below are conjunctive acceptance. They supplement, rather than
replace, every original source-selected native suite. Each full historical
run identifies its exact source, compiler, Lake/library, complete dependency
manifest, native build options, engine/host inputs and canonical history.

| Case | T0094.32 exact required behavior | T0104.36 exact required behavior |
| --- | --- | --- |
| N01 cold/warm and dependency associations | One selected real action computes7, unchanged replay computes no fresh body; both native dependency families/roles survive joins, casts, map/bind, renewal, late registration, raw import fold, waits, snapshots, extraDep and memoized reuse. Failed inputs retain their true outcomes. | Same exact controls at its actual corresponding owners; include its native canceled input where present. Dynamic returned child and racing producer/winner identities remain distinct. |
| N02 changed dependency | Existing rebuild/test.sh performs its three source-prescribed builds and checks its actual changed executable output. Fresh intervals occur only for invalidated work. | Same unchanged fixture and outcomes; do not replace it with one successful build or move the complete fixture into focused feedback. |
| N03 fail-level versus raw result | Full logLevel fixture: trace/info/warn/error, --fail-level, --iofail, --wfail, replay and configuration logging preserve their actual successes/failures. Export raw result and monitor disposition separately. | Same full existing fixture and exact distinctions. |
| N04 no-build | Full noBuild fixture: required fresh work refuses with exit3 and no artifact; a later real successful build permits its up-to-date success. | Same native fixture and outcome; refusal is never reuse. |
| N05 failure and suppression | Fix the source-appropriate control in buildObservations: a required failing job and an independent actual action; the independent action runs, the required failure makes the native overall result fail. No failFast/cancelTk API exists, so no suppressed-body or fabricated canceled result is claimed. External interruption remains N09. Do not backport a new scheduler/flag to manufacture a4.37 case. | Execute the entire existing failFast fixture both with and without its native flag. Without it, source-specified slow dependents run; with it, slowA finishes and slowB/slowC/Slow bodies do not enter. Suppressed work has no body interval; true failure retains precedence. |
| N06 optional error | A registered optional job returns its actual error while the independent required action succeeds; preserve the optional raw error and native successful overall disposition. Reclassify the same failing job as required and require the native failure. | Same controls and native distinction, including its real cancellation/failure state where the fixture enters it. |
| N07 cache/transfer/unpack | Run existing cache and ltar fully. Extend cache's actual owner with an offline loopback service, CacheService.downloadArtsService and downloadArtifact: good content is transferred and hash-checked; a repeated non-forced cached call makes no transfer; corrupted content emits native hash-mismatch failure and is removed. Exercise actual archive unpack/restore after missing local outputs, with original native artifacts and no stale hash adoption. Record actual retries/fallback and unpack outside buildAction. | Run full cache, cacheTransfer and ltar with their required Python/curl capabilities prepared; no silent prerequisite skip. Preserve all existing local-server transfer, duplicate-content, missing/truncated/corrupt/failed response, cached-repeat, on-demand and unpack/restore controls and outcomes. |
| N08 concurrency/reuse | Two real native runs have overlapping captions but disjoint run identities/results. Two actual racing fetchOrCreate attempts have distinct identities and one stored winner; memoized/snapshot reuse creates no duplicate execution. | Same actual controls and native outcomes. |
| N09 interruption and sink failure | Interrupt the entered long-running native fixture; retain delivered starts and actual process signal/exit, with no invented JobResult/end. A failed sink preserves the true native outcome and cannot pass complete history. | Same; additionally preserve genuine native cancellation distinctions rather than relabeling them as error or success. |
| N10 library and CLI | Both actual public entrypoints load configuration and execute the same prepared7-producing fixture; their event meaning and native result agree. Include real library checkNoBuild. | Same actual entrypoints and full controls, without using formatted text or replayed traces as timing sources. |
| N11 bootstrap/non-Lake/full native entries | Complete recorded source preparation and OFF→ON stage2 above; actual CMake/Make/compiler/header/fixture/direct Lean/plugin/Markdown/docparse/server and measure.py invocation owners from this pin. No repeatedly.py is claimed. Preserve all actual resource/metric outputs and native selections. Full registered Lake paths wait for the complete port; full CTest then executes unchanged. | Same complete route using this pin's inputs and real owners, including measure.py and repeatedly.py. Fixed repeated-sample control uses TEST_REPEAT=3 and the original high/low discard, while recording all actual invocations. Both configured and workspace-free Lake entries are included. |
| N12 independent installed consumer | Install/download outside the producer checkout; verify whole source/compiler/Lake/library/archive/manifest identities. Import the public observation API and original Mathlib, then independently execute all N10 and N13 controls below. Qualify the immutable c1e8375/4c6feda public worker/consumer route using its exact existing script and candidate binding; preserve its entire setup/build/roundtrip/e2e/conformance checks. | Independent installed public API/Mathlib client executes all N10 and N13, verifies the full native tuple and real leanc. It enables Notebook T004's future full worker source port, then T012/T014; those complete owner checks remain mandatory and are not claimed by this native client. |
| N13 initial configuration/workspace | Execute the complete fixed table below. In particular malformed trace JSON without -R fails with “compiled configuration is invalid; run with '-R' to reconfigure”; a later explicit -R follows its real re-elaboration. | Execute the complete table below. Malformed trace JSON follows native re-elaboration using cfg.lakeOpts and succeeds only if that original source/configuration succeeds; its trace flush-before-truncate behavior is preserved. |

For4.32 N07, the existing public native signatures are
`downloadArtsService(artifactEndpoint)` and
`downloadArtifact(descr,cache,service,scope,force=false)`; the latter
returns without transfer for an existing cached path and otherwise calls
`downloadArtifactCore`. That core hashes the actual downloaded file, removes
a mismatching file and raises the native error. The local fixture uses those
real APIs and their artifact URL, rather than inventing a transport parser or
assuming a later cache CLI. Its server is only a deterministic offline fixture.

Full native Lake commands are literal directory selections, always with
LAKE set to the actual selected producer so the wrapper cannot build Lake
through its default query path:

- Both pins: `LAKE="$NATIVE_LAKE" bash tests/lake/run_test.sh tests/buildObservations`,
  and the separate existing `tests/trace`, `tests/rebuild`, `tests/logLevel`,
  `tests/noBuild`, `tests/cache` and `tests/ltar` directory runs.
-4.36 additionally: the complete `tests/failFast` and
  `tests/cacheTransfer` directory runs.
- All source-selected native CTest/mandatory build gates above remain due.
  Neither runner accepts an extra case argument as a per-case selector.

## Complete fixed N13 matrix on producer and fresh installed tuple

Use the same original public setup/configuration owners at both pins,
including cold and memoized LoadConfig/Workspace and actual library/CLI entry.
Run this entire matrix independently after installation; a prior producer
run is not installed-client evidence.

| Control | Exact observation and native result |
| --- | --- |
| Cold valid root configuration | Real setup/Env/config load/elaboration/write precedes the real job; output7 and native success; trace and olean created only by the real native owner |
| Warm unchanged root | Native trace validation/import/evaluation occurs; no fresh elaboration or rewritten configuration artifact is invented; output7 remains |
| Changed configuration | Change the declared fixture value7→9; actual hash invalidation/re-elaboration occurs and native result becomes9 |
| Explicit reconfigure | Native -R really acquires its lock and re-elaborates even for unchanged source; correct output and trace options remain |
| Same-process header cache | Two actual configuration loads in one library process reuse the real importEnvCache on the second matching header; changed header follows actual miss behavior, with no fake reload/interval |
| Invalid source | A literal unresolved identifier in the controlled Lean configuration fails at the actual elaborator, leaves no successfully written fresh olean and returns its native error |
| Invalid trace | Literal “{” in the trace triggers the exact pin-specific outcome in the N13 row above; do not normalize4.32's refusal into4.36's auto-reconfigure behavior |
| Blocking lock and release | A separate fixture process holds the native trace lock. Before releasing it, independently observe the actual blocked FLOCK request in /proc/locks with correct native PID, READ/WRITE mode and device/inode. Release allows the real acquisition/body and native success; its interval includes the wait |
| Interrupted acquisition | Observe that same real blocked request, then interrupt the waiting native process; retain the actual termination and entered start with no fabricated acquired/end event |
| Nonblocking try-lock | An actual conflicting native holder causes tryLock refusal and the original exclusive-configuration error; no waiting/success event is invented |
| Root and local dependency | Real root/dependency configs retain their own paths, indices, names and options through BuildContext; both output and required dependency work follow native source |
| TOML/system configuration | Preserve the actual TOML load, LAKE_CONFIG/system selection and native errors; no Lean-configuration elaboration span is invented for a TOML-only path |
| Invalid initial environment | Literal LAKE_PKG_URL_MAP “{” fails Env.compute with its actual JSON error before child spawn; no later setup/job success is reported |
| Configured and workspace-free CLI/library | Both actual public entry routes record installation/root/environment selection before work, including workspace-free env and the library's checkNoBuild path |
| Child context and outer ownership | Actual child-specific relevant inputs retain unset versus empty state and source-defined command/exit/signal; inherit the single active QC observer and use the same native ingress without retracing descendants |

Both native runtime sources implement Handle.lock/tryLock through flock:
[4.32 runtime/io.cpp](https://github.com/leanprover/lean4/blob/8c9756b28d64dab099da31a4c09229a9e6a2ef35/src/runtime/io.cpp)
blob`a4cac031912392b02484a17a13af47ce44419628`, and
[4.36](https://github.com/leanprover/lean4/blob/b35cb10cf2ced51a2fd1880cfdbf75c71ab7a35a/src/runtime/io.cpp)
blob`0ef8192cada32852635c5a0ca721271a15a12fea`.
The fixture observes that existing Linux lock boundary; it adds no production
lock, handshaking change, retry, timing threshold or scheduler.

## Prepared single-case feedback

The task owner adds the small directories listed in tasks.md at the existing
`tests/lake/tests/` family. Each test.sh performs its specified single actual
native request and assertions. The full buildObservations and existing
suite directories retain all matrices above. Interface generation, native
producer/harness compilation, dependency installation, archived consumer
setup and full suite execution are explicit preparation/milestone work.

For T009/T010, the working command is
`LAKE="$NATIVE_LAKE" bash tests/lake/run_test.sh tests/buildObservationFocusInstalled`
after explicit preparation sets NATIVE_LAKE to this exact pin's absolute
installed executable, from the separately prepared native test tree, with
the archive-selected Lake and its matching public library client. The fixed
client executes one7-producing real native build action, requires output7
and its one genuine start/raw-ok terminal/monitor-success association, and
checks that the result belongs to the current run and actual selected tuple.
It performs no compiler/harness/install preparation within this command.
The fixture's precompiled client and workspace come from that exact published
tuple; no producer checkout or private bootstrap path is available.

T008 may use the same one actual4.36 installed case as working feedback.
Its completion nevertheless requires both full independent T009/T010
qualifications and published identities. A selected case, import, metadata
check or native process success alone cannot close any historical release.
