# Tasks for [native Lean and Lake build observations](https://github.com/dzackgarza/ai-review-ci/issues/574)

This file is an [itree v1 task document](https://github.com/dzackgarza/itree/blob/e32c566/src/itree/tasks.py). The `prerequisites` of each record are the tasks of this repository that precede it: the tasks that its description names as earlier work, and the tasks that precede it through a task of another repository in the [checked dependency graph](dependencies.dot).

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

Every focused command below runs from the exact prepared source/test checkout.
Explicit preparation sets `NATIVE_LAKE` to the absolute executable of the
candidate, qualified ON stage2 or downloaded installed tuple named by that
task, and prepares the matching client, fixture and libraries. The command
passes it as LAKE, so the existing runner cannot fall back to `lake query lake`
or build a harness. Each new Focus directory contains exactly its single
specified request/continuation; no second selector argument is invented.
Preparation and affected native rebuilding remain explicit work outside
the feedback interval, and full acceptance remains at the named milestone.

<!-- itree-task-document:v1:start -->
## Milestone L1 — Complete native observer on the selected source

### Unit 1: T001

Paths: CMakeLists.txt, CMakePresets.json, src/CMakeLists.txt, src/cadical.mk, src/stdlib.make.in, src/lean.mk.in, tests/CMakeLists.txt, tests/with_env.sh.in, tests/util.sh, tests/measure.py, tests/repeatedly.py, tests/compile/run_test.sh, tests/compile/run_bench.sh, tests/build_lean_header_snapshots.sh, tests/markdown_conformance/runner.lean, tests/docparse/run_test.lean, tests/misc/**, tests/misc_bench/**, tests/misc_dir/**, tests/pkg/**, tests/bench/**, tests/lake_bench/**, tests/async/**, tests/lint.py, doc/examples/compiler/**, tests/verif/**, src/Lean/Server/Test/Runner.lean, script/benchReelabRss.lean, doc/make/**, specs/000-feedback-loop/spec.md, :(glob)records/timing/**

- [ ] T001 id = "T001"
    order = 0
    prerequisites = []
    requirements = []
    evidence = {"pending":"Workflow-owned result of this task's focused check and complete stated acceptance at its commit."}
    goals = []
    description = "[US2] Establish the complete first-producer bootstrap and fixed native\nacceptance controls on source `97c12b4b`. Consume the separately published QC000\nT002/T011 tuple before the first setup/check. Use the existing CMake release preset,\nUnix Makefiles, its non-LLVM default and supported USE_LAKE=OFF leanmake route.\nPreserve actual CMAKE_C/CXX_COMPILER, native ccache/launcher policy, archive\ntools, shell flags and Make/leanmake commands. Use the complete published\ndescendant observer for real compiler-ID/try_compile, generated and nested\nprocess execution; no compiler/archive/shell view or second runner is added.\nKeep original argv, context, signals, jobserver descriptors and native results.\nVerify real cache hit/miss/sharing and normal invalidation when the underlying\ncompiler changes with observation settings unchanged. A hit has no compiler\nchild. Native semantic/command events use the same shared ingress; record\nactual delivery/loss/sink failures separately. Required history does not\ndepend on CMake snippet callbacks or cleanup. Use the actual qualified QC\nrevision/API; the old exit-only hook timer is not this capability.\nBefore first use, own the exact [native relevant-input selection and one\ninherited observer](research.md#native-relevant-inputs-and-one-inherited-observer).\nPublish that selection through the existing QC context, including actual\ngenerated TEST_VARS and prepared compiler/Make inputs. Qualify distinct\nchild LEAN_CC contexts on the actual generated leanc route, native initial\nlaunch errors versus a real exit1, and the root-to-CTest/helper route.\nCase entries and justified native semantic hooks inherit QC002 context\nbeneath the same QC011 observer. Ordinary external commands keep their\nexisting calls: QC011 already supplies their complete process coverage.\nPreserve raw-value removal, argv/output and jobserver; add no second\nobserver, per-command wrapper, context protocol or recursive tracer.\nBefore configure, record the pinned leantar download/check/extract, mimalloc\ncheckout and complete cadical acquisition/native cadical.mk build at their\nactual command boundaries. Supply the exact native prepared-input paths,\nall three cadical artifacts and unchanged compiler/cache/PIC/visibility/linker\nflags; qualify cold/reuse/failure/interruption for each, with no silent fallback.\nThis complete preparation applies to each separate build root. Materialize\nor verify reuse of the pinned mimalloc source at that root's literal\n`mimalloc/src/mimalloc` path and bind its own absolute FetchContent override\nbefore configure. A recorded local clone from the verified OFF checkout is\nvalid for the later ON root; the old absolute override alone is not.\nVerify commit/source/header/runtime files, preserve the other prepared\ninputs, and reject wrong/missing or interrupted inputs before configure.\nQualifying this preparation does not invoke a later Lake build.\nAdd only the optional QC semantic case-entry prefix at the five actual\nCTest registration sites and focused entry, preserving command boundaries,\nselection/cwd/fixture/properties and CTest disposition. QC011 supplies raw\nchild signals and ordinary direct/delegated process executions unchanged.\nNative hooks in util.sh's case/assertion/source/before/after owners and the\nheader reuse/measurement owners supply facts absent from those records.\nDo not rewrite direct Lean/leanc/plugin/compiler calls merely for process\nobservation. Preserve capture/echo/redirections and native expected checks. The direct non-Lake with_stage1 route uses\nthe same recorded entry. T001 does not invoke Lake, including the native TOML\nregistration or focused wrapper: even workspace-free env needs the complete\ninitial installation/root/environment observer. The coupled T002–T005 unit\nowns their Lake initial-context/case/assertion companions, with both\nunchanged TOML routes retained at T006. Close the non-Lake source inventory:\nQC011 records direct compiler/generated-program paths unchanged; native\nMarkdown/docparse/server/benchmark and fixture hooks provide their declared\ncase/phase/result facts which process observation cannot supply. Any selected branch invoking Lake\nwaits for that complete producer; no original branch or final test is dropped. Preserve stage paths, shell/capture\nsemantics, optional native selections and native case outcomes. Do not count\ndelegated helper layers as separate executions or instrument arbitrary\nruntime functions. Keep existing lakeprof/trace_timings consumers unchanged.\nIntegrate the shared in-process native-event ingress in measure.py and\nrepeatedly.py: no new recorder child, wrapper after perf --, changed argv,\nmoved timer/resource reads, changed capture or altered aggregation/trimming.\nThe already active shared observer supplies actual perf descendants and target\nexec/exit/signal, with command/input attribution. Require no target execution\nwhen perf fails before target exec; distinguish actual target nonzero or\ninterruption from perf and subsequent driver/JSON/write outcomes.\nPreserve discarded samples as actual invocations; keep child success distinct\nfrom later driver/metric/record failure. Use the exact cold/reused/disabled/\nfailed/interrupted/compiler/header/direct-non-Lake-focused/measurement\ncontrols in research, including TEST_REPEAT=3 with one high/low sample\ndropped. Compare the generated test manifest modulo only that prefix.\nT001's independently complete bootstrap/non-Lake entry qualification does\nnot invoke Lake or execute/close the full registered suite. Every actual\nLake path, including workspace-free TOML env, waits for the complete\nT002–T005 producer; the complete suite and both TOML routes execute at T006. Use exact CTest pass/failure,\nfixture suppression, skip77, signal/timeout/descendant, concurrent-selection,\npath-space and recorder-failure controls from research.\nPreserve actual distributed LEANC_CC and stage forwarding;\nno private recorder path may become public leanc's default.\nPreserve every required later native buildObservations/N01–N10/N13 control\nfor the complete T002–T005 producer and T006 suite. T001's bootstrap results\ncannot stand in for those checks or a native observation release.\n**After**: AI000 T001; QC000 T001, independently published T002 and complete T011.\nQC011 itself consumes T002, not native Lean, QC006/009, CAS172 or Cargo.\n**Acceptance**: N11's recorded bootstrap and independent non-Lake entry\nqualification complete using that actual shared tuple, with the fixed\ncompiler/header/plugin/Markdown/non-Lake-focused/measurement controls.\nTheir actual constituents\nand interruptions have durable records and unchanged native outcomes. T006\nretains complete suite/build-event acceptance after T002–T005. An interrupted\ngenerated command with a delivered signal terminal has a matched process\nlifetime; only genuinely missing semantic endpoints remain unmatched.\nThe separate observer-loss/failed-ingestion control preserves the actual\nnative result, forbids fabricated JobResults and fails history completeness. Recursive concurrent\nMake keeps its actual jobserver behavior. No QC T006/T009 dependency, manual stage0\nedit, new build runner or unsupported Ninja substitution exists.\n**Explicit preparation/bootstrap acceptance**: documented `cmake --preset release -DUSE_LAKE=OFF`\nwith the stated supported inputs after recorded preparation, then\n`make -C build/release` under configured parallelism. These builds are outside\nthe focused loop. **Focused selector**: the documented existing non-Lake\n`tests/with_stage1_test_env.sh tests/elab/run_test.sh grind_indexmap.lean`\nunder feedback000's sourced process bound and the published QC route.\nThis actual source case imports Std.Data.HashMap and\nLean.LibrarySuggestions.Default; it does not invoke Lake. The full fixed\nbootstrap/constituent matrix remains required, not replaced by this selector.\n**Private checkpoint**: retain the exact red observations, then use ordinary\n`git commit` with configured hooks. Publication uses ordinary `git push` with\nconfigured hooks after the workflow's required review; red controls are not\nrepresented as implementation completion."
    acceptance = "The complete requirement in the description and the stated acceptance of its unit."

### Unit 2: T011

Paths: .github/workflows/ci.yml, doc/dev/**, :(glob)records/timing/**

- [ ] T011 id = "T011"
    order = 1
    prerequisites = ["T001"]
    requirements = []
    evidence = {"pending":"Workflow-owned result of this task's focused check and complete stated acceptance at its commit."}
    goals = []
    description = "Complete the independent reserved-tag policy source action before\nthe joint T002–T005 CLI/library producer. At the existing ci.yml push-tag\nowner, reserve only cas-native-build-* with ordered ['*','!cas-native-build-*'].\nPreserve every existing ordinary tag, branch, PR, merge, dispatch and\nschedule selector, and the complete workflow definitions and file inventory.\nDocument the accepted exact-source Linux publication route at its existing\nrelease documentation owner. No observation implementation, build, workflow\ndisable, repository-wide immutability change or unqualified release is part\nof this source-policy action.\n**After**: T001. **Supplies**: the complete T002–T005 unit; T005 retains FR009\nthrough this exact source and T006 qualifies it before T007 publishes.\n**Focused source check**: run the literal [T011 source-policy command](#t011-source-policy-check)\nbelow against the actual candidate files and pinned pre-edit source,\nwith the unchanged configured commit hook. It compares actual bytes with\nthe prescribed source, so an unchanged wildcard fails even after commit.\nThis source action has no native Job body.\n**Complete acceptance**: preserve the exact pinned workflow file inventory,\nmodes and every byte except the single prescribed ordered exclusion line\nin ci.yml's unique pinned on.push.tags context. The ordinary/reserved tag\ncases are checked; branch/PR/merge/schedule/dispatch selectors, jobs, runners,\npermissions and steps remain byte-for-byte pinned. Missing, reversed or\nbroadened exclusions, altered ordinary selectors, duplicate keys, added or\nmissing files, disabled configure jobs and changed runners all fail.\nThe original disabled-configure/changed-runner controls and both additional\nsemantic counterexamples must reject: build-template.yml timeout-minutes\n20 changed to 024, and ci.yml cancel-in-progress true changed to tRuE.\nThe release documentation describes the same exact-source Linux route.\nT006 still qualifies the final source and complete native suite before\nT007 publication. Ordinary hooks/review/publication apply; no original\ntest or acceptance is disabled."
    acceptance = "The complete requirement in the description and the stated acceptance of its unit."

#### T011 source-policy check

Run this one source-only command from the repository root using prepared
Python 3 and Git. It requires only Python's standard library. Compare the
candidate with the immutable pinned source and permit precisely the one
literal ordered exclusion insertion below; every other workflow byte and
file remains unchanged. No YAML parser or Actions parser emulation is needed.
The fixed tag examples apply the documented ordered exclusion and
`*`-does-not-match-`/` semantics to those exact two checked patterns. See the
existing [GitHub workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#onpushbranchestagsbranches-ignoretags-ignore).

```sh
python3 - <<'PY'
from pathlib import Path
import re
import stat
import subprocess

BASE = "97c12b4b3a30da846df0acb6ea9bedffa21428ea"
CI = ".github/workflows/ci.yml"

def require(ok, message):
    if not ok:
        raise SystemExit(message)

def git(*args):
    return subprocess.check_output(["git", *args])

entries = {}
for record in git("ls-tree", "-rz", BASE, "--", ".github/workflows").split(b"\0"):
    if not record:
        continue
    metadata, name = record.split(b"\t", 1)
    mode, kind, oid = metadata.split()
    require(kind == b"blob" and mode in (b"100644", b"100755"),
            "unexpected pinned workflow entry")
    entries[name.decode()] = mode

directory = Path(".github/workflows")
require(directory.is_dir() and not directory.is_symlink(),
        "workflow directory changed")
items = list(directory.rglob("*"))
require(not any(p.is_symlink() for p in items), "workflow symlink introduced")
actual = {str(p) for p in items if not p.is_dir()}
require(actual == set(entries), "workflow inventory changed")
for name, mode in entries.items():
    info = Path(name).stat()
    require(stat.S_ISREG(info.st_mode), "workflow is not a regular file: " + name)
    require(bool(info.st_mode & 0o111) == (mode == b"100755"),
            "workflow executable mode changed: " + name)

before = {name: git("show", BASE + ":" + name) for name in entries}
anchor = (
    b"name: CI\non:\n  push:\n    branches:\n      - \"master\"\n"
    b"    tags:\n      - \"*\"\n  pull_request:\n"
)
replacement = anchor.replace(
    b"      - \"*\"\n", b"      - \"*\"\n      - \"!cas-native-build-*\"\n", 1)
require(before[CI].count(anchor) == 1, "pinned on.push.tags context is not unique")
expected = dict(before)
expected[CI] = before[CI].replace(anchor, replacement, 1)
for name in sorted(entries):
    require(Path(name).read_bytes() == expected[name],
            "workflow bytes differ beyond the exact reserved-tag insertion: " + name)

# Exact bytes above establish these two actual ordered patterns.
# This small check covers only their documented tag-selection cases.
patterns = ("*", "!cas-native-build-*")
def selected(ref):
    admitted = False
    for pattern in patterns:
        negative = pattern.startswith("!")
        body = pattern[1:] if negative else pattern
        regex = re.escape(body).replace(r"\*", "[^/]*")
        if re.fullmatch(regex, ref):
            admitted = not negative
    return admitted

for tag, want in (
    ("cas-native-build-" + BASE, False),
    ("cas-native-build-", False),
    ("v4.37.0-rc2", True),
    ("release-check", True),
    ("cas-native-building-check", True),
    ("cas-native-build", True),
    ("release/check", False),
):
    require(selected(tag) == want, "wrong tag selection: " + tag)
print("PASS: exact reserved-tag insertion; all other workflow bytes preserved")
PY
```

This inline command is task text, not a permanent checker, workflow, runtime
gate or build. Exact byte equality decides preservation of all ordinary
workflow definitions, including fields not enumerated by the small tag cases.
No source build, tag push, install or release occurs in the working check.

### Unit 3: T002, T003, T004, T005

**Complete native observation producer**

Paths: .github/workflows/ci.yml, doc/dev/**, src/lake/Lake/Util/Observation.lean, src/lake/Lake/Build/Context.lean, src/lake/Lake/Build/Job/Register.lean, src/lake/Lake/Build/Job/Basic.lean, src/lake/Lake/Build/Job/Monad.lean, src/lake/Lake/Build/Store.lean, src/lake/Lake/Build/Index.lean, src/lake/Lake/Build/Topological.lean, src/lake/Lake/Build/Fetch.lean, src/lake/Lake/Build/Run.lean, src/lake/Lake/Build/Module.lean, src/lake/Lake/Build/Package.lean, src/lake/Lake/Build/Library.lean, src/lake/Lake/Load/Config.lean, src/lake/Lake/Load/Workspace.lean, src/lake/Lake/Load/Resolve.lean, src/lake/Lake/Config/Workspace.lean, src/lake/Lake/CLI/Main.lean, tests/lake/tests/buildObservations/**, :(glob)records/timing/**, src/lake/Lake/Build/Common.lean, src/lake/Lake/Load/Package.lean, src/lake/Lake/Load/Lean.lean, src/lake/Lake/Load/Lean/Elab.lean, src/lake/Lake/Load/Lean/Eval.lean, src/lake/Lake/Load/Toml.lean, tests/lake/tests/failFast/**, tests/lake/tests/logLevel/**, tests/lake/tests/noBuild/**, src/lake/Lake/Config/Cache.lean, tests/lake/tests/cache/**, tests/lake/tests/cacheTransfer/**, tests/lake/tests/ltar/**, tests/lake/tests/trace/**, tests/lake/tests/rebuild/**, src/lake/Lake/CLI/**, src/lake/Lake/Load/**, src/lake/Lake.lean, src/lake/README.md, tests/lake/run_test.sh, tests/lake/tests/common.sh, tests/lake/tests/toml/Test.lean, tests/lake/examples/**, tests/lake/tests/**, src/lake/Lake/Util/**, src/lake/Lake/Config/Env.lean, src/lake/Lake/Config/InstallPath.lean, :(glob)tests/lake/tests/buildObservationFocus*/**

**Assignment and boundary**: assign all four existing child IDs to one separate
native implementer as this complete unit after T001 and the complete T011
source-policy producer. T011 does not run Lake or publish an observation
release. The four native observation children retain this one joint delivery. Preserve each child's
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

- [ ] T002 id = "T002"
    order = 2
    prerequisites = ["T001","T011"]
    requirements = []
    evidence = {"pending":"Workflow-owned result of this task's focused check and complete stated acceptance at its commit."}
    goals = []
    description = "[US1] Add the optional typed public observer configuration at the\nexisting build context, with shared types in the proposed low-level\nLake.Util.Observation module independent of Load/Build, and optional\nrun-scoped producer/dependency references\non Job outside the renewed JobState. Preserve them through pure mapResult,\nmap/cast/toOpaque/caption operations and renewal. zipResultWith retains both\nordered input families; zipWith/add/mix and list/array/vector collections use\nthat same rule. Allocate a producer occurrence in the existing IO context\nbefore sync execution or async/mapM/bindM submission, while pure joins retain\ntheir original Task operations and create no build-body span. Preserve a\nbindM returned child's actual references and the incoming dependencies.\nThe returned mapM/bindM Job carries its own stable continuation identity\nallocated before scheduling, not only copied input references.\nAssociate late registration with work which may already have finished.\nObserve each actual racing fetchOrCreate attempt separately and attach the\nauthoritative BuildKey result to the store winner; memoized reuse does not\nrepeat its execution. Observe original terminal results before display\nfiltering, preserving raw result and native monitor disposition separately.\nPreserve Module.collectImportsAux's exact raw Task fold through existing\nJob composition or explicit reference propagation, retaining its callback,\nsync flags, order and custom bad-import/log behavior. Add one internal\neffectful consumer-association operation at each exact native wait/value\nsite in research before unchanged extraction, including error/None/cancel.\nCover snapshot and memoized Jobs, extraDep's deliberately blocking await,\nPackage/Library pure returns, dynamic bindM children, ensureJob and root/\nquery handoffs. Do not change the public wait APIs or infer references from\ngetTrace. The same optional context begins at the CLI invocation before\nCliM.run/findInstall?, then reaches mkLoadConfig root resolution and\nEnv.compute. Library callers supply it before their corresponding setup.\nIt flows through LoadConfig, Workspace.Raw and dependency configs to\nBuildContext and checkNoBuild's internally constructed configuration.\nDo not poll/drain the monitor queue or replace scheduling.\n**After**: T001 and the complete T011 source policy. **Acceptance**: N01/N03/N06/N08 identify every actual selected\noriginal producer once per observation kind, preserving both linkObjs and\nlinkLibs families, repeated input roles, renewal, late registration, dynamic\nchildren and actual racing attempts/winner; native outputs/results remain\nequal with the observer disabled and enabled. The source-fixed transitive/\nprecompile-import, snapshot, extraDep and package/library controls preserve\nactual consumer roles on cold/memoized/failed/canceled paths, with no duplicate\nexecution or changed blocking behavior. A real initial-load library client\nproves context propagation into later build/checkNoBuild; T003/T004 retain\ntheir own complete lifecycle/cache acceptance.\n**Focused command**: `LAKE=\"$NATIVE_LAKE\" bash tests/lake/run_test.sh tests/buildObservationFocusJoin`.\nAdd that one-case fixture at the existing native test owner. One requested\ntarget combines prepared native pure input values2 and5 and performs one\nactual action producing7. Require its real input-producer identities and\nassociation, value7 and one entered body/result; pure joins have no invented\nexecution spans. All fixture/compiler/library preparation is outside this\ncommand. The complete buildObservations/logLevel matrices remain milestones.\n**Private checkpoint/publication**: run the one prepared working check at\nordinary checkpoints with unchanged hooks. Full required source builds and\nevery acceptance control remain the complete unit's milestone before\npublication and required native review."
    acceptance = "The complete requirement in the description and the stated acceptance of its unit."

#### T003 implementation responsibility

- [ ] T003 id = "T003"
    order = 3
    prerequisites = ["T001","T011","T002"]
    requirements = []
    evidence = {"pending":"Workflow-owned result of this task's focused check and complete stated acceptance at its commit."}
    goals = []
    description = "[US1] Observe real native producer/body/action start and finally\noutcome using T002's identities at the existing execution boundaries:\nsynchronous action entry, actual async/mapM/bindM body entry, ensureJob's\nselected FetchM producer before registration, and buildAction. Observe actual\nCLI installation discovery, root/environment computation and configuration\nresolution/import/elaboration/evaluation/write and selected\ndependency-materialization bodies before BuildContext with T002's context.\nAt importConfigFile's exact shared/exclusive trace-lock calls, measure actual\nacquisition including contention; separately observe the nonblocking\nconfiguration try-lock's true/false/error result. Preserve the existing\nunlock/acquire order, cleanup and native failure/interruption; an interrupted\nacquisition has no fabricated acquired endpoint. Add no lock, retry or\nscheduling change. Preserve native errors and artifact writes. Keep dynamic\nchild linkage, pure-join dependency families and pre-registration completion;\na registration timestamp never substitutes for execution start. Preserve\nactual raw JobResult plus the monitor's\n`failLv`, optional and cancellation disposition: a fail-level log can fail a\nraw-ok result, optional error does not automatically fail the whole build,\nand genuine failure takes precedence over cancellation. A continuation\ncanceled before entry has no body start. Preserve no-build refusal and its\nexit 3; external termination preserves every actual process terminal and\nleaves only a genuinely missing semantic endpoint unmatched, rather than\nfabricating a JobResult or duration. **Implementation inputs**: T002 within this same complete unit; no preceding child-release claim.\n**Acceptance**: N03–N06/N09 pass with original fixtures' actual statuses/files,\nincluding fail-fast's completed slowA and suppressed slowB/slowC/Slow bodies,\nsync/async completion before registration, actual ensureJob failure, and both\npure-join dependency families without fabricated join-body timings. N13's\nreal cold/invalid/interrupted library configuration bodies and acquisitions\nhave actual starts/outcomes. Its fixed holder/release controls require the\nactual /proc/locks blocked FLOCK request matched by native PID, mode and trace\ndevice/inode before holder release or interruption. Pre-call starts alone\ncannot qualify contention. Preserve shared/exclusive wait, immediate native\ntry-lock refusal/error, cold acquisition and actual interrupted outcomes,\nwithout changing cache/lock/file behavior or adding a production handshake\nor timing threshold.\nT004 adds cache choices and T005 the public CLI route.\n**Focused command**: `LAKE=\"$NATIVE_LAKE\" bash tests/lake/run_test.sh tests/buildObservationFocusBody`.\nIts one requested native action produces the literal7. Require that actual\nvalue, one real monotonic body start and raw-ok terminal, the unchanged\nsuccessful monitor disposition and the current run's real producer identity.\nNo scenario event or aggregate matrix is used. Full buildObservations,\nfailFast/logLevel/noBuild and all N03–N06/N09/N13 controls remain milestones.\n**Private checkpoint/publication**: the one prepared working case precedes\nordinary checkpoints. Complete source build and the entire acceptance\nmatrix remain mandatory at the unit milestone; unchanged hooks/native review\nprecede publication."
    acceptance = "The complete requirement in the description and the stated acceptance of its unit."

#### T004 implementation responsibility

- [ ] T004 id = "T004"
    order = 4
    prerequisites = ["T001","T011","T003"]
    requirements = []
    evidence = {"pending":"Workflow-owned result of this task's focused check and complete stated acceptance at its commit."}
    goals = []
    description = "[US1] Add native observations at actual cache lookup, trace\nreuse/replay, download, archive unpack and restore boundaries. In particular,\nretain unpack work outside `buildAction` and distinguish a failed reuse\nattempt from subsequent actual source work. Include actual config-olean\nreuse versus fresh elaboration/write and same-process header-environment\ncache hits/misses; warm import/evaluation is still real work. Preserve trace\noptions, source hashes, force-reconfigure and original lock/cache states. Extend the existing offline\ncache/cacheTransfer/ltar controls without external-service requirements.\n**Implementation inputs**: T003 within this same complete unit; no preceding child-release claim. **Acceptance**: N01/N02/N07 pass: unchanged targets perform no\nfresh body; changed dependency produces its fixed new result; corrupted\non-demand transfer reports `hash mismatch`; cached transfer is not repeated;\nrequired unpack restores actual artifacts without stale hash retention.\nN13's warm/changed/reconfigure and same-process cache controls also pass.\nTimings always belong to this run, never to a replayed log.\n**Focused command**: `LAKE=\"$NATIVE_LAKE\" bash tests/lake/run_test.sh tests/buildObservationFocusReuse`.\nExplicit preparation has already produced the fixed7 artifact and its valid\nnative trace. One requested unchanged target returns that actual artifact7\nwith native lookup/reuse observations and no fresh action body. Do not run\nthe earlier cold build or start a transfer server inside this working case.\nFull trace/rebuild/cache/cacheTransfer/ltar and N13 matrices remain mandatory\nmilestones. A skipped required transfer fixture does not satisfy this task.\n**Private checkpoint/publication**: the one prepared working case is the\ncheckpoint selector. All named full suites and source builds remain mandatory\nmilestone acceptance; preserve configured hooks and required native review."
    acceptance = "The complete requirement in the description and the stated acceptance of its unit."

#### T005 implementation responsibility

- [ ] T005 id = "T005"
    order = 5
    prerequisites = ["T001","T011","T004"]
    requirements = []
    evidence = {"pending":"Workflow-owned result of this task's focused check and complete stated acceptance at its commit."}
    goals = []
    description = "[US1] Expose the same optional native observation contract through\nexisting public library configuration and native CLI export from the\ninvocation before CliM.run/findInstall? and mkLoadConfig/Env.compute,\nincluding workspace-free env, configured build/env, loadPackage and\ncheckNoBuild. A late build-only observer does not claim earlier setup. Preserve native\nnormal diagnostics, arguments, artifacts and exit results. Emit unfiltered\nidentities, actual outcome distinctions and unrounded monotonic observations;\nexpose a sink/export failure separately without changing a native mathematical\nresult or silently satisfying full-history acceptance. Document the exact\nsupported caller and export invocation at its real public owner. QC remains\nresponsible for normalized storage and publication.\nConsume the separately complete T011 reserved-tag source policy in this\ncandidate. T005 retains its full FR009 policy obligation through that exact\nchild output and its complete trigger controls; it does not duplicate the\nindependent ci.yml edit inside CLI/library integration. The final joint\nproducer contains both, before T006 qualifies its exact source. T007 does\nnot first edit that policy after qualification.\n**Implementation inputs**: T004 within this same complete unit; no preceding child-release claim.\n**Acceptance**: N08–N10 run a real library client and CLI against the same\nfixture; their event semantics agree, concurrent contexts remain disjoint,\nand actual interruption/sink failure remains visible. N13's full configured\nCLI/library cases, root/local dependency and TOML/system-config choices pass\nwith the exact native outputs/errors, trace/olean state and lock behavior.\nWorkspace-free env still records actual installation/root/environment\nselection; literal LAKE_PKG_URL_MAP=`{` produces its native invalid-JSON\nsetup failure before child spawn, with no invented Lean or case execution.\nExtend source-derived relevant-input selection and inherited context through\nEnv/InstallPath. CLI.env and ordinary external helpers retain their actual\nspawn/wait calls; QC011 observes those children. Existing native initial\nsetup and declared-case hooks supply semantic facts absent from the process\nstream. Use the env fixture's equal-argv/cwd, distinct LEAN_CC printenv cases,\nincluding unset/empty. One inherited observer preserves native spawn errors,\nshell statuses and output without redundant command wrappers or retracing.\n**Focused command**: `LAKE=\"$NATIVE_LAKE\" bash tests/lake/run_test.sh tests/buildObservationFocusCLI`.\nAdd the one-case fixture at the existing native owner. One configured native\nCLI request runs the fixed7-producing action. Require actual initial\ninstallation/root/environment/configuration observations before the job,\nthe current run association and unchanged result7. The separately prepared\nclient/environment are not rebuilt by this check. The complete library/CLI,\nconfigured/workspace-free/TOML and N08–N10/N13 matrices remain milestones.\n**Private checkpoint/publication**: documented source build and those controls\npass before ordinary commit; configured hooks and required review precede push."
    acceptance = "The complete requirement in the description and the stated acceptance of its unit."

### Unit 4: T006

Paths: CMakeLists.txt, CMakePresets.json, src/CMakeLists.txt, src/cadical.mk, src/stdlib.make.in, src/lean.mk.in, src/lake/**, tests/**, src/Lean/Server/Test/Runner.lean, script/benchReelabRss.lean, doc/examples/compiler/**, doc/make/**, .github/workflows/ci.yml, doc/dev/**, :(glob)records/timing/**

- [ ] T006 id = "T006"
    order = 6
    prerequisites = ["T002","T003","T004","T005"]
    requirements = []
    evidence = {"pending":"Workflow-owned result of this task's focused check and complete stated acceptance at its commit."}
    goals = []
    description = "[US1] Complete the native regression/conformance run for N01–N11 and N13,\nrepair each defect at its existing owner and pass the full relevant Lake and\nupstream mandatory build/test gates. Compare observer absent/present native\nresults, files, cache decisions, cancellation and fail-level semantics; the\nobservation feature may not change them. Required interrupted/optional/cache\ncases actually execute, rather than being skipped or inferred from other\ncases. After the complete T002–T005 unit, run both the actual registered\ntests/lake/tests/toml/test.sh case and unchanged prepared-LAKE focused\nwrapper, retaining their distinct initial setup/load and declared-case\nobservations, including invalid setup before spawn. This is the first\ncomplete registered-suite execution after the producer is available:\npreserve every original pkg/misc_dir/Lake build path,\nhelper bypass, declared case and benchmark/fixture owner in the source census.\nInclude pkg/builtin_attr's real build, every pkg/rebuild edit/build/no-build\npair, user_plugin, path-with-spaces, a direct Lake example/generated binary,\nand actual Markdown/docparse/server/native benchmark cases. Compare the\nunchanged source-defined outcomes as well as complete lifecycle records;\nT001's non-Lake entry qualification never substitutes for this full run.\nWhen selected by its native route, qualify the existing Lake build benchmark\nwith the research's fresh ordinary\nON Makefiles configuration and STAGE1_PREV_STAGE set to the complete observed\nOFF-stage1; prepare stage2, then let the original benchmark configure/build\nstage3 with real Lake/LAKE_EXTRA_ARGS. Preserve actual compiler inputs,\nwrappers, targets, metrics and native optionality. An OFF leanmake body or\nglobal ON reconfiguration of the old stage0 tree does not establish it.\n**After**: the complete T002–T005 unit. **Acceptance**: every fixed case and original relevant\nassertion passes on the exact built source tuple with complete canonical\nrecords; no source-only review or mock event stream substitutes for it.\nFor the initial Linux archive, prepare and fully qualify the supported ON\nstage2 through `STAGE1_PREV_STAGE=<qualified complete OFF stage1>` even when\nthe optional existing benchmark is not selected. Run the complete registered\nnative suite and N01–N11/N13 controls on that exact final source/stage tuple;\npreserve every existing mandatory test and benchmark obligation. Record its\ngenerated CMake caches, real previous-stage/compiler/library identities and\nresults for T007's actual install input. This exact source includes T005's\nrelease policy. Before the separate ON root is configured, use T001's\nrecorded materialization/reuse and verification of its own pinned\n`mimalloc/src/mimalloc`, rebind the FetchContent override there, and preserve\nthe other verified dependency/compiler inputs. Exercise the actual cold,\nreused, wrong/missing and interrupted-input controls; never configure a new\nroot relying only on the OFF-root mimalloc path or an unobserved acquisition.\n**Focused command**: `LAKE=\"$NATIVE_LAKE\" bash tests/lake/run_test.sh tests/buildObservationFocusBody` on the already prepared exact\ncandidate, with the single actual7 result/body/outcome assertions above.\n**Complete milestone commands**: all required T002–T005 native matrices from\nthe complete Unit3 candidate;\nthe documented clean\n`make -C build/release` source build and upstream `make -C build/release test`\nroute with its actual configured parallelism/output settings. For the\ndelivered ON tuple, use its native `make -C <qualified ON root> stage2` and\nthe build template's `ctest --preset release --test-dir <qualified ON root>/stage2`\nwith the same actual selected native test options and configured parallelism.\nThe OFF tree's test results do not qualify a different ON stage2.\n**Private checkpoint/publication**: retain real command outcomes and native\nevidence, then ordinary commit and push with configured hooks and required\nreview. This completes native conformance, not yet portable release T007."
    acceptance = "The complete requirement in the description and the stated acceptance of its unit."

## Milestone L2 — Initial Linux producer archive

### Unit 5: T007

Paths: src/lake/README.md, doc/dev/**, tests/lake/tests/buildObservations/**, :(glob)tests/lake/tests/buildObservationFocus*/**, :(glob)records/timing/**

- [ ] T007 id = "T007"
    order = 7
    prerequisites = ["T006"]
    requirements = []
    evidence = {"pending":"Workflow-owned result of this task's focused check and complete stated acceptance at its commit."}
    goals = []
    description = "[US2] Publish the complete compatible initial Linux x86-64 producer\nfrom the exact T006-qualified OFF-to-ON stage2. Use its existing install rules:\n`cmake --install <qualified ON>/stage2 --prefix <empty install destination>`;\npackage the complete installation with the existing tar/zstd format and\nrecord its actual source/options/previous-stage/compiler/library/install\ntuple, native Linux ABI/prerequisites and asset digest. Root install forwards\nto stage1 and is not the selected command. The actual final release source,\nincluding its publication policy, passes the full native suite before\npackaging; a changed source/configuration or separate release build repeats\nthe affected complete recorded preparation/build/acceptance before delivery.\nConsume T005's already qualified `.github/workflows/ci.yml` namespace\npolicy; verify its unchanged ordinary selectors and the actual all-workflow\ntrigger inventory against T006's final source. Use an exact-source\n`cas-native-build-<full commit>` tag and ordinary\n`gh release create --verify-tag --latest=false --notes-file` with explicit\narchive/checksum assets; verify remote tag target and downloaded digest.\nIf platform immutable-release protection was already enabled, use it and\nrecord that fact; otherwise its absence is not a release blocker. No repository-\nwide setting change is required. Exact tag/asset identity, downloaded digests,\nno replacement and complete qualification remain unconditional. No disabled\nworkflow, token trick, unqualified\nstock multi-platform/Cargo tag build, tag retarget or asset replacement is a\nsubstitute for this complete native release.\nFirst qualify fork Lake and its matching libraries with\n`LAKE_OVERRIDE_LEAN=true` and `LEAN_SYSROOT` selecting the unchanged original\n4.37.0-rc2 compiler and original Mathlib artifacts for source\n`9f5e3ee2890d150b4b0cd169c90365256c03287b`, from\n`lean-categories@a1cee9e`'s complete manifest. In a fresh consumer outside\nthe producing checkout, verify actual hashes and native dependency resolution,\nimport the observation API and original Mathlib, and execute N10 plus the\nentire N13 acceptance matrix as part of N12 on this fresh installed tuple.\nInclude every cold/warm/changed/reconfigure, same-process header reuse,\ninvalid-configuration, lock-contention/interruption, root/local-dependency\nand TOML/system/configured/workspace-free library/CLI control. T006's earlier\nproducer suite cannot discharge any of these independent installed-consumer\nchecks. Public\nleanc must compile/link with its real configured compiler/flags, LEAN_CC unset,\nand all private recorder/build paths absent. Do not copy a standalone Lake\nbuild, override hashes or assume ABI compatibility. If this profile fails,\nqualify the complete affected compiler/dependency tuple and explicitly supply\nevery rebuild/adoption input to separate QC T006 and CAS001 T160 implementers\nbefore use, through the same observed native construction/release route.\n**After**: T006. **Acceptance**: N12 includes the complete final-source\nconstruction records/native suite, exact Linux install/archive tuple,\npreserved ordinary-workflow behavior, exact published source tag/assets\nwith no retargeting or replacement, downloaded-byte verification and\nsuccessful independent fresh-client N10 and complete N13 controls. Platform\nimmutability is used only when already enabled and is not a release gate.\nWrong source/tuple, missing or altered assets, unresolved private paths,\nabsent native acceptance or incomplete construction history rejects delivery.\nA later archive test cannot repair unobserved earlier construction.\n**Focused command**: `LAKE=\"$NATIVE_LAKE\" bash tests/lake/run_test.sh tests/buildObservationFocusInstalled`, from a prepared separate test\ncheckout and precompiled matching public library client. Its one real native\nbuild action produces7, with one actual start/raw-ok terminal and unchanged\nmonitor success tied to this run/installed tuple. No build, installation,\ncompiler/harness preparation or full matrix occurs inside this command.\nAdd that small fixture at the existing native owner; the runner executes its\nentire one-case test.sh and accepts no invented subcase argument. Full N12,\nall N10/N13 installed cases, public leanc, complete asset/source identity and\ndedicated/ordinary trigger controls remain mandatory release milestones.\n**Supplies**: QC000 T006, then QC000 T009 selected core readiness.\nUpstream merge is unnecessary.\n**Private checkpoint/publication**: complete native gates and outside-checkout\nconsumer checks precede ordinary reviewed commit/tag/release publication with\nthe configured hooks. Record source, full required native outcomes, exact\nasset identities and canonical timing publication in release notes; these\nare actual native-format outputs, not local linked paths or source-only\npromises."
    acceptance = "The complete requirement in the description and the stated acceptance of its unit."

## Milestone L3 — Additional actual notebook callers

### Unit 6: T009

Paths: CMakeLists.txt, CMakePresets.json, src/CMakeLists.txt, src/cadical.mk, src/stdlib.make.in, src/lean.mk.in, src/lake/**, src/runtime/io.cpp, tests/**, src/Lean/Server/Test/Runner.lean, script/benchReelabRss.lean, doc/examples/compiler/**, doc/make/**, .github/workflows/ci.yml, doc/dev/**, specs/001-native-build-observations/historical-qualification.md, :(glob)records/timing/**

- [ ] T009 id = "T009"
    order = 8
    prerequisites = ["T007"]
    requirements = []
    evidence = {"pending":"Workflow-owned result of this task's focused check and complete stated acceptance at its commit."}
    goals = []
    description = "Complete the actual4.32 native source port, observed bootstrap,\nqualification and publication at Lean\n`8c9756b28d64dab099da31a4c09229a9e6a2ef35`.\nImplement the same complete public observation contract at this pin's\nactual native owners, preserving its scheduler/log/configuration semantics.\nConsume the entire fixed [4.32 N01–N13 matrix](historical-qualification.md),\nexact mimalloc2.2.3/leantar0.1.19/cadical-binary inputs, original compiler and\nMathlib81a5d257c8e410db227a6665ed08f64fea08e997 complete manifest.\nAdd the specified real offline cache transfer control where this source\nlacks a cacheTransfer fixture; do not omit its existing capability.\nPreserve the source-absent failFast/repeatedly distinction exactly as the\nfixed matrix states, without backporting a scheduler or weakening any\nexisting native test. Port the complete reserved-tag policy before the\nfinal-source build. Fully qualify its supported OFF→ON stage2, entire\nregistered native suite, all required N controls and Linux install/archive.\nIn a separate fresh installed consumer, import the public observation API\nand original Mathlib and execute all N10/N13 controls, real public leanc\nand the exact immutable c1e8375/4c6feda worker/consumer route in the matrix.\nUse only the actually qualified compiler/Lake/library/manifest tuple.\n**After**: T007, CAS T172, and the actual published QC T002/T011 interface.\nNo Notebook T003 completion prerequisite is introduced.\n**Focused command**: `LAKE=\"$NATIVE_LAKE\" bash tests/lake/run_test.sh tests/buildObservationFocusInstalled` on the separately prepared\nexact-pin test tree/client, with one actual7 result and real native\nstart/raw-ok/monitor-success association. The full build, cache, lock,\nfailure, interruption and installed-consumer matrices remain separate\nmandatory milestone work; no subcase argument selects part of a test.sh.\n**Complete acceptance/publication**: every fixed4.32 matrix row and original\nsource-selected native gate passes, observed construction is complete, and\nthe downloaded exact-source archive plus whole compatible tuple is verified.\nPreserve original compiler/Mathlib only after actual qualification; otherwise\nexplicitly qualify and publish the complete affected tuple for its separate\nconsumer owner. No cross-version binary or rewritten reported hash is allowed.\n**Supplies**: Notebook001 T003's retained archive regression before its first\nuse; then T010 and the complete T008 aggregate. Native publication does not\nclaim completion of that Notebook task."
    acceptance = "The complete requirement in the description and the stated acceptance of its unit."

### Unit 7: T010

Paths: CMakeLists.txt, CMakePresets.json, src/CMakeLists.txt, src/cadical.mk, src/stdlib.make.in, src/lean.mk.in, src/lake/**, src/runtime/io.cpp, tests/**, src/Lean/Server/Test/Runner.lean, script/benchReelabRss.lean, doc/examples/compiler/**, doc/make/**, .github/workflows/ci.yml, doc/dev/**, specs/001-native-build-observations/historical-qualification.md, :(glob)records/timing/**

- [ ] T010 id = "T010"
    order = 9
    prerequisites = ["T009"]
    requirements = []
    evidence = {"pending":"Workflow-owned result of this task's focused check and complete stated acceptance at its commit."}
    goals = []
    description = "Complete the actual4.36.0-rc2 native source port, observed bootstrap,\nqualification and publication at Lean\n`b35cb10cf2ced51a2fd1880cfdbf75c71ab7a35a`.\nImplement the whole public observer at this source's native owners, using\nthe complete fixed [4.36 N01–N13 matrix](historical-qualification.md),\nmimalloc3.4.5/leantar0.1.20/cadical executable+library+header inputs and\noriginal Mathlib5d0d3c0c77dbf2374216ade5470667f31eaa8786 complete manifest.\nPreserve actual failFast, cacheTransfer, trace recovery/flush, repetition,\noptionality and all other native semantics. Do not copy the4.32 refusal\nbehavior or silently migrate the historical Notebook requirement.\nPort the full reserved-tag source policy, qualify the supported OFF→ON\nstage2 and entire native suite/all fixed N cases, then install/package/\npublish the exact qualified Linux tuple. A separate fresh public API/\nMathlib consumer executes all N10/N13 and real leanc/tuple checks; it does\nnot merely import the observation module or run one successful action.\n**After**: T009, T007, CAS T172 and published QC T002/T011. T009's actual\nrelease precedes this distinct port; it is not an all-Notebook closure gate.\n**Focused command**: `LAKE=\"$NATIVE_LAKE\" bash tests/lake/run_test.sh tests/buildObservationFocusInstalled` on the separately prepared\nexact-pin test tree/client with the same fixed one-action7 result and\ntrue current-run body/result observations. Full native and installed\nmatrices remain milestones outside this working command.\n**Complete acceptance/publication**: every4.36 row, original native gate,\nfull construction history and fresh installed compatibility check passes\nat the exact source/compiler/Lake/library/manifest/archive tuple. Qualify\nany actually changed complete dependency tuple before supplying it.\n**Supplies**: Notebook001 T004's first historical4.36 source port and\nqualification; its actual output then feeds full T012/T014. Those future\nworker/consumer revisions are outputs of their own complete receiving\ntasks, not invented already-qualified SHAs or prerequisites of this producer."
    acceptance = "The complete requirement in the description and the stated acceptance of its unit."

### Unit 8: T008

Paths: src/lake/README.md, doc/dev/**, specs/001-native-build-observations/historical-qualification.md, :(glob)tests/lake/tests/buildObservationFocusInstalled/**, :(glob)records/timing/**

- [ ] T008 id = "T008"
    order = 10
    prerequisites = ["T009","T010"]
    requirements = []
    evidence = {"pending":"Workflow-owned result of this task's focused check and complete stated acceptance at its commit."}
    goals = []
    description = "Preserve and complete the full original additional-caller release\nobligation through its separate T009 and T010 children. Require both actual\nfully qualified historical source ports, their entire fixed N01–N13/native/\ninstalled-consumer results and published compatible tuples; no single import,\nsuccessful process or metadata record closes this parent. Publish the exact\ncomplete historical compatibility instructions and native gate results for\nthe original receiving owners. Do not repeat implementation or claim their\napplication-level acceptance as native completion.\n**After**: complete T009 and T010. **Focused command**:\n`LAKE=\"$NATIVE_LAKE\" bash tests/lake/run_test.sh tests/buildObservationFocusInstalled`,\none real native action/returned7/current-run observation on the prepared\ninstalled tuple. Both full child matrices remain the aggregate acceptance.\n**Supplies**: the complete preserved historical capability:4.32 before\nNotebook001 T003,4.36 before T004 then T012/T014. The current Notebook002\nT008 instead uses T007's initial CAS-T172 tuple before CAS T173/installed002\nT001. T008/009/010 do not precede initial QC006/009 or CAS T172.\n**Private checkpoint/publication**: ordinary unchanged hooks and native\nreview gates apply; record complete actual published revisions/results.\nThese task definitions perform no source build, implementation or test."
    acceptance = "The complete requirement in the description and the stated acceptance of its unit."
<!-- itree-task-document:v1:end -->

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
| FR-009 | T011 complete release-policy source consumed by T005's unchanged complete obligation; T006 exact-final-source qualification; T007 archive/publication and fresh consumer |
| FR-010 | T0094.32 then T0104.36 complete source port/qualification/publication; T008 full historical aggregate |
