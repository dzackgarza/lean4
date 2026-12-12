# Lean4 maintained contribution Constitution

## Core Principles

### I. One native execution owner

Extend the existing Lean/Lake source owners and their public interfaces. The
native scheduler, jobs, cache, cancellation and result rules remain authoritative.
An optional observer may report what actually happened; it must not replace
execution, infer new mathematics or manufacture successful outcomes. Shared
normalization, correlation and durable history remain with `ai-review-ci`.

### II. Complete native acceptance

Read the real owner and tests before implementation. Write meaningful native
controls first, preserving all existing assertions. Completion requires the
documented clean source build and relevant tests through the existing native
runner, plus the complete feature acceptance. A source review, generated event
stream, skipped required case or unpublished local artifact is insufficient.

### III. Exact source and dependency tuples

Record and qualify the actual source, compiler, libraries and dependent
artifacts. Do not assume cross-version binary compatibility, alter reported
hashes, silently replace a compiler or discard a dependency rebuild obligation.
Publish the complete compatible contribution through the user's maintained
fork and its supported build/release path; upstream merge is not a prerequisite.

### IV. Feedback history from the first run

The sole repository feedback specification is
[specs/000-feedback-loop/spec.md](../../specs/000-feedback-loop/spec.md).
Every actual setup, test, build and declared public/nested feedback computation
uses the shared recorder and ordinary revision-correlated publication from its
first invocation. Raw temporary native reports and normalized durable history
are distinct. Do not introduce another recorder, public completion ledger or
performance gate. Preserve incomplete observations and actual native outcomes.

### V. Explicit cross-repository implementation

Each dependency names the actual receiving owner task and compatible release.
The coordinator dispatches a separate implementer rooted in that repository;
the native implementer does not claim another owner's work. Completion of a
parent requires every original obligation and its actual dependency acceptance.
No task is complete because its specification or task list was written.

## Existing build and source rules

Follow [AGENTS.md](../../AGENTS.md), its actual linked `.claude/CLAUDE.md`,
[CONTRIBUTING.md](../../CONTRIBUTING.md) and the upstream development/build
guides. Preserve the supported Makefiles generator and native build/test routes.
Do not manually edit stage0 or delete build directories. Preserve configured
hooks, shared heavy-work locks, parallelism controls and actual feedback budgets.
Planning documents assert no source build or implementation completion.

## Development workflow

Use the authorized native shared Spec Kit workflow in the actual source checkout.
Preserve original acceptance, allocated tasks, stage order and independent review.
Commit through the configured hooks and publish the maintained contribution
through its authorized fork branch and release path. Planning changes only its
assigned documentation; implementation begins under its own separately dispatched
task. Keep run evidence in the existing private workflow files and canonical
timing history, without a second completion registry.

## Governance

This constitution records the existing upstream and shared workflow obligations
for the maintained contribution; it grants no exception to them. User
instructions remain authoritative. The feature's task files own
allocation and completion; no duplicate registry is introduced.

Amendments document the affected requirements and obtain the normal independent
specification review. A backward-incompatible principle change increments the
major version; an added or materially expanded principle increments the minor
version; a clarification increments the patch version. Review every planning or
implementation contribution against the constitution and the governing upstream
rules, preserving the complete original acceptance.

**Version**: 1.0.0 | **Ratified**: 2026-12-12 | **Last Amended**: 2026-12-12
