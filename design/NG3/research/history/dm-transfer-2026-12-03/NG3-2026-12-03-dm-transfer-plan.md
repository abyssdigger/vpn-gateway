# NG3 Device Manager transfer plan

**Status:** completed historical transfer record, nonnormative  
**Date:** 2026-12-03  
**Source:** implemented Device Manager line `ng3-device-manager-main-integration-20261128@8bc85a5e0abdc457512e15b08b205a0ed7f0c6e4`  
**Historical working branches:** `ng3-dm-refactor-20261202`, then `ng3-dm-transfer-20261203`  
**Final transfer tip:** `ef48e71e882eedf79ef4654682452e8f5bc96bc5`  
**Snapshot in `main-new`:** `34418ea15dcd03c98092dc8fd567c8cf59e790ec`  
**Post-snapshot ref-hygiene record:** `7893a2862346d5dba37a31061b8a46eacbd82402`

## Purpose

The transfer is intended to move the complete accumulated Device Manager work into the
working branch with clean history and the reworked current requirement tree, without losing
implemented architecture or code merely because some of it no longer matches current
requirements.

The transfer phase is therefore distinct from the later refactoring phase.

Its success criterion is:

> nothing implemented is lost, provenance and traceability are restored, and every mismatch
> with the current requirement model is stated explicitly rather than hidden by rewriting
> historical implementation into apparent compliance.

## Phase 0 — restore the complete methodological baseline

Before declaring the transfer baseline trustworthy, compare the implemented DM source line with the
clean-history target for the complete methodology/process layer and restore any still-applicable
rules lost during reconstruction.

The audit must cover all methodology artifacts that govern requirements, architecture,
traceability, documentation/release handling, component semantics, and repository execution,
including at least `AGENTS.md`, `PROJECT-CONVENTIONS.md`,
`design/requirements-model.md`, `design/component-model.md`, and any other governing
methodology documents relevant to the transferred DM work.

Do not blindly replace newer target methodology with older source text. Preserve valid newer
rules, distinguish intentional supersession from accidental omission, and restore source rules
whose semantics remain applicable. Record any unresolved conflict explicitly.

Phase 1 must not be declared complete until this whole-methodology source-to-target audit has
been performed, because architecture/code completeness and traceability can only be judged
against the restored governing model.

Current Phase 0 findings already restored include the cross-contract component methodology from the implemented DM line: semantic composition of component contracts and failure semantics for partially completed state-changing transitions (`design/component-model.md` §§16.5–16.6).

## Phase 1 — transfer the complete DM architecture

Transfer all architecture work from the implemented DM source and perform a complete
source-to-target audit.

For every transferred architectural decision, determine which of the following applies:

1. it still conforms to the current requirements;
2. it remains useful implemented architecture but covers a current requirement only partially;
3. it is implemented history that no longer has a valid current requirement edge, or directly
   conflicts with the current requirement model.

Cases 2 and 3 are still transferred. They must be marked honestly as partial coverage,
implemented history, refactor gap, or equivalent explicit status. They must not receive a
false current `Implements` edge merely to make the transferred architecture look current.

Do not discard old decisions just because the new requirement model supersedes them. Those
decisions describe the behavior of the code that must be transferred in Phase 2 and therefore
form part of the provenance required for later refactoring.

Before declaring Phase 1 complete, perform a final whole-source architecture audit rather than
relying only on the list of previously known transfer items.

## Phase 2 — transfer the complete DM implementation and repair traceability

Transfer all new DM code as the implementation that was actually built and accepted before the
requirement rework.

Restore and verify both directions of traceability:

- architecture -> implementation;
- implementation -> current Requirement/Constraint basis where such a basis still exists.

Historical code must not be assigned a false current requirement edge. If code implements an
old semantic model, only partially contributes to a current requirement, is temporarily
unowned by the current requirement tree, or is known to require refactoring, that state must be
explicit in the trace.

The goal of this phase is faithful transfer and truthful traceability, not premature conversion
of old code to the new semantics.

## Phase 3 — reproduce the accepted DM behavior

After architecture and code transfer, verify that the transferred system still behaves as the
implemented DM line was intended to behave.

Re-run the applicable unit, integration, kernel/operational, and other accepted evidence needed
to establish equivalence of the transferred implementation.

Known differences between the historical implementation and the current requirements are not
transfer failures by themselves when they are explicitly recorded as requirement/refactor
gaps. The transfer fails when implemented behavior or evidence is lost, changed accidentally,
or can no longer be reproduced without an explained reason.

The result of this phase should be a stable baseline whose behavior and known requirement gaps
are both understood.

## Phase 4 — development and refactoring against the current requirements

Only after the complete transfer and behavioral baseline are established should ordinary
development/refactoring begin.

Each refactoring unit should start from:

- a known transferred implementation state;
- the current Requirement/Constraint that requires the change;
- the explicit architecture/code gap identified during transfer;
- evidence that distinguishes the old behavior from the required new behavior.

This keeps historical transfer separate from semantic redesign and makes each later change
reviewable as a concrete delta rather than an implicit reconstruction of missing history.

## Working rule

During Phases 1–3, do not use current requirements as a reason to silently omit or rewrite
implemented DM work.

Use current requirements to classify that work truthfully.

During Phase 4, use the resulting explicit gaps as the development/refactoring backlog.


## Closure

Phases 0–3 are complete.

Final closure checks established that:

- the complete source-tree sweep against
  `ng3-device-manager-main-integration-20261128@8bc85a5e0abdc457512e15b08b205a0ed7f0c6e4`
  found no source file missing from the final transfer tree;
- the DM-adjacent side-branch sweep was completed and the identified still-applicable
  methodology plus orphaned research/review artifacts were restored before snapshot;
- implementation, architecture, traceability, documentation and accepted evidence were
  transferred without hiding known differences from the current requirement model;
- the final transfer tip was
  `ng3-dm-transfer-20261203@ef48e71e882eedf79ef4654682452e8f5bc96bc5`;
- the normal snapshot published that exact tree to
  `main-new@34418ea15dcd03c98092dc8fd567c8cf59e790ec`;
- required source-tag / temporary-branch cleanup operations were recorded in
  `REF-HYGIENE.tsv` by
  `main-new@7893a2862346d5dba37a31061b8a46eacbd82402`.

The transfer is therefore closed. Phase 4 is not part of this transfer record: remaining
differences between the transferred implementation and current requirements are ordinary
development/refactoring backlog.
