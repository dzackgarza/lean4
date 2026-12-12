# Feature: Feedback for the maintained Lean/Lake contribution

This is the single feedback-loop specification for this repository's own
development. The public native observation producer is
[feature001](../001-native-build-observations/spec.md), whose implementation
belongs in [its task file](../001-native-build-observations/tasks.md).
No duplicate task checkboxes or recorder are introduced here.

At initial design, the numbered assignments below refer to the complete pending
feature001 task draft. Its actual task-bearing source must be published and
verified through the subsequent native stages before final planning delivery or
implementation dispatch. The [design](../001-native-build-observations/research.md)
records the fixed existing timing authority and source evidence.

## Requirements

- **FR-001**: Before the first actual setup, source build or check, consume the
  separately published [AI000 T001 contract][ai] and [QC000 T002 base][qc].
  That base supplies the common run-owned recorder, native report ingestion,
  actual process outcome and ordinary durable record publication. The bootstrap
  is an input to QC T006/T009; those later tasks are not its prerequisites.
- **FR-002**: Capture all actual setup/build/test and instrumented public/nested
  feedback work at the boundaries owned by the selected route. The initial
  producer uses the documented CMake/Make release path and the released QC
  command-lifecycle interface at actual first-configure compiler, generated-rule
  and nested leanmake tool boundaries described in
  [feature001 research](../001-native-build-observations/research.md).
  Preserve compiler-ID and try-compile attempts/results, archive/link work,
  jobserver semantics and actual signals/exits. Do not call an outer elapsed
  timer complete constituent coverage.
- **FR-003**: Use the native focused Lake fixture selector while editing and
  the complete mandatory source/build/test gates before release. Retain the
  actual governing feedback tiers and configured budgets. Explicit dependency
  preparation stays outside the focused edit loop; do not install toolchains
  or dependencies implicitly inside a hook or raise a timeout to claim success.
- **FR-004**: Reuse the shared normalized history and reader. Records are durable,
  correlated with the actual repository revision/command and shipped with the
  repository through normal authorized publication into `records/timing/`.
  The required records do not depend on temporary CMake diagnostics or automatic
  snippet callbacks. Actual starts are durably accepted before execution; failed
  recording/ingestion/publication cannot be hidden by a successful native
  command. No CI-only artifact, ignored local log or fixed-retention deletion
  substitutes for that history. Publication does not autonomously commit
  unrelated user work.
- **FR-005**: Preserve observed interruptions, unmatched starts and actual
  process outcomes. Do not invent a terminal native result or completed duration.
  Once feature001's native producer is available, its actual library/CLI events
  feed the same QC route; they do not introduce a second storage system.

## Implementation and acceptance owner

Feature001 T001 owns complete initial adoption and actual first-build records.
T002–T006 preserve that route while implementing and checking the native
producer; T007/T008 publish and qualify its actual release tuples. The separate
QC implementer owns shared normalization, reader and publication behavior.
The [dependency graph](../001-native-build-observations/dependencies.dot) is
acyclic and keeps QC T009 out of its own producer bootstrap.

Acceptance uses real native commands and the shared reader on a fresh checkout
after normal publication: original outcomes, current constituents, interrupted
work and revision association remain inspectable. Writing this specification
establishes none of that implementation evidence.

[ai]: https://github.com/dzackgarza/ai/blob/main/specs/000-feedback-loop/tasks.md
[qc]: https://github.com/dzackgarza/ai-review-ci/blob/main/specs/000-feedback-loop/tasks.md
