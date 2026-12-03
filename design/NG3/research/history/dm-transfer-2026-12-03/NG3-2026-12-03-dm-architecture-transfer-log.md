# NG3 DM architecture transfer log

**Status:** completed historical transfer ledger, nonnormative  
**Date:** 2026-12-03  
**Source architecture:** `ng3-device-manager-main-integration-20261128@8bc85a5e0abdc457512e15b08b205a0ed7f0c6e4`  
**Historical target sequence:** `ng3-dm-refactor-20261202` -> `ng3-dm-transfer-20261203`  
**Target pre-DM architecture baseline:** `37c0880086d19b4d85bb3c0fe22fedb680bbcd4b`  
**Final transfer tip:** `ef48e71e882eedf79ef4654682452e8f5bc96bc5`  
**Snapshot in `main-new`:** `34418ea15dcd03c98092dc8fd567c8cf59e790ec`

## Purpose

This ledger records the controlled transfer of architecture changes from the implemented
Device Manager branch into the current working architecture.

The DM branch is used as a source of already implemented and reviewed architecture changes,
not as an authority over the current requirement tree. Requirement links copied from the DM
branch are not retained mechanically. Each transferred architecture responsibility or
decision must be checked against the current requirements and linked to the current
Requirement/Constraint IDs.

An item is marked **transferred** only after its target changes are present in the working
branch. Analysis, mapping or a proposed destination alone does not count as transfer.

Each transfer entry records:

1. the exact source architecture area;
2. the target architecture area;
3. what was transferred;
4. what was deliberately changed, omitted or reinterpreted during transfer;
5. the current requirement basis used in the target architecture;
6. the commit that materialized the transfer.

## T-001 — requirement-trace and evidence methodology

**Status:** transferred  
**Source:** `design/NG3/architecture-ng.md` §§2.9, 2.9.1 in
`ng3-device-manager-main-integration-20261128@8bc85a5e0abdc457512e15b08b205a0ed7f0c6e4`  
**Target:** `design/NG3/architecture-ng.md` §§2.9, 2.9.1 in
`ng3-dm-refactor-20261202`  
**Target commit:** `1174912a63bb8a3592dc452d2b402565fa538f22`

### Transferred

1. The canonical component-to-requirement relation is only `Implements`.
   The older forms `Implements / supports` and `Supports implementation of` are no
   longer treated as canonical requirement edges.

2. `[full]` is explicitly defined as completeness of the **local component
   responsibility on that edge**, not closure of the Requirement as a whole.
   A Requirement may therefore remain `open` while one or more component edges are
   `[full]`.

3. Component-local `Evidence:` is explicitly optional.
   Its absence does not imply absence of accepted evidence and does not by itself change
   `full|partial|none`. If the field is present, it contains only registered
   `EV-xxxxx` identifiers.

### Adaptations

None. This transfer was mechanical and did not change product architecture or requirement
coverage.

### Requirement basis

No product Requirement/Constraint link is introduced by this methodology transfer.

### Deliberately not included in T-001

The following differences visible nearby in the DM architecture were not treated as
methodology and were not transferred in this entry:

- product-specific changes in §2.10 coverage;
- removal or replacement of concrete `Covers:` requirement links;
- `Runtime service privilege boundary`;
- any DM, lifecycle or WireGuard component responsibility.

The same commit also removed `design/architecture-model.md` as separate working-branch
cleanup after the decision not to extract the architecture methodology into a new standalone
document. That deletion is not a transfer from the DM architecture and is therefore not a
transfer item in this ledger.

## T-002 — managed Device demand/lifecycle core

**Status:** transferred

### Source areas

- STACK Space additions for managed Device lifecycle ownership;
- `A.013 ManagedDeviceDemandCalculator`;
- `A.012 ManagedDeviceManager`;
- `D.001 ManagedVPNAdapter`;
- `D.002 WireGuardPeerManager`;
- `D.003 WireGuardPeerOwnershipEnforcer`;
- the managed-lifecycle-related delta of `C.004 VPNPathAdapter`;
- the corresponding `VPN external ends` ownership/API/Artifact/Interaction changes.

All source areas are from
`ng3-device-manager-main-integration-20261128@8bc85a5e0abdc457512e15b08b205a0ed7f0c6e4`.

### Transferred so far

- `A.013 ManagedDeviceDemandCalculator` -> target commit
  `7894774347d9b03d007dbbaadb5a69f57ef66597`.
- `A.012 ManagedDeviceManager` -> target commits
  `e66ff782328c62eab6366e20988d8664a0b0b47a` and
  `dd050ddefacfe4fbeee2270413c8d1f9f956c609`.
- `D.001 ManagedVPNAdapter` -> target commit
  `140ad8bc1208271bf6b35f7c85de7e1aa70be575`.
- `D.002 WireGuardPeerManager` -> target commit
  `eb6a85de46804fb545b815a5ac6c496cf4ca2129`.
- `D.003 WireGuardPeerOwnershipEnforcer` -> target commit
  `5edf5219eae5dc5856506f623aa6df924da53f14`.
- STACK managed lifecycle integration, `VPN external ends` dual-ownership integration and
  the managed-lifecycle delta of `C.004 VPNPathAdapter` -> target commit
  `00ccd3d3611cc4eb0dddddabeb641e4ab2cd0a3f`.
- `A.004 PayloadTrafficManager` managed-lifecycle / D.002 dependent integration -> target
  commit `eb925803088c40320ae438fa1aa20c69b9f5297f`.
- `A.007 AvailabilityProbeAgent` D.002-generation/currentness integration -> target commit
  `a6dc7f97dd4866b83416dd88d42a40841a075a18`.
- `C.001 NetworkPolicyAdapter` + `C.008 ActiveProbeDriver` + Private-network peer-probe
  interactions -> target commits `1eb95a515d9b41ef4ef8fa03dda22175b513fe32` and
  `c4a3c53be49c30ec0fe7e059c7355a2490772f8c`.
- `A.008 RuntimeStatusAgent` managed lifecycle / D.002 status integration -> target commit
  `2af45849e0dbf28c7774195a15983c85a3ffd32a`.
- `A.001 ProductLifecycleControl` normal reconciliation / guarded retirement / F2
  reconvergence composition -> target commit
  `3d6151a4376c9464c7d855bb30e71007b72939d4`.
- Component architecture text was preserved as implemented; adaptations are limited to
  current requirement trace/materialization references plus explicit notes for requirement
  gaps introduced after the implemented DM revision.

### Completed target placement

A source→target audit after the first T-002 closure found that several dependent integration
decisions had not yet been transferred. Therefore T-002 was reopened rather than treating the
component/Space placement alone as complete.

- `A.004 PayloadTrafficManager` now restores confirmed-current-use projection, separate
  binding/managed-WireGuard realization generations, D.002 readiness dependency and the
  boundary that payload/availability state does not create managed-Device presence demand.
- STACK now contains `@ManagedDeviceManager`, `ManagedDeviceDemandCalculator`,
  managed Device lifecycle state and the required lifecycle/realization interactions.
- `VPN external ends` now represents explicit external vs managed ownership, exposes
  D.001/D.002/D.003 residents/APIs/artifacts and their cross-Space interactions.
- `C.004 VPNPathAdapter` remains observation-only while allowing fresh endpoint-presence
  observation to feed managed lifecycle demand before and after D.001 mutation.
- The final integration was materialized by
  `00ccd3d3611cc4eb0dddddabeb641e4ab2cd0a3f`.

### T-002 audit completion

The follow-up source→target audit is complete. The initially missed dependent integration in
A.004, A.007, C.001, C.008, A.008 and A.001 has been transferred and recorded above. No
additional T-002 architecture delta is currently identified.

### Current requirement mapping identified so far

#### A.004 payload current-use / managed-WireGuard realization integration

The transferred requirement basis is:

- `VPNG-U001-R1.R3.R1.R2.R2.R7` — [`full`];
- `VPNG-U001-R1.R5.R2.R1` — [`full`];
- `VPNG-U001-R1.R5.R4.R1` — [`full`];
- `VPNG-U003-R5` — [`partial`];
- `VPNG-U003-R5.R3` — [`full`].

A.004 restores the implemented confirmed-current-use projection consumed by A.012, while
keeping structural lifecycle demand separate from traffic/availability. The old strict-policy
current-use preference is retained as implemented detail but is not claimed as coverage of
current `VPNG-U001-R1.R5.R4.R2`. D.002 realization generation remains a dependency of
current payload/effective-state admission without turning individual peers into logical paths.

#### A.007 availability evidence currentness

The transferred source behavior keeps applicable confirmed D.002 realization generation as
part of A.007 observation-context identity and requires D.002 confirmation before accepting
dependent fresh availability evidence. This preserves the rule that evidence from a superseded
WireGuard realization is not current even when LogicalPathId, interface name and ifindex are
unchanged.

The old source wording refers to a Profile-derived recoverable group. After D.002 refactor the
dependency must bind to the new exact-subnet realization semantics. A.007 itself does not choose
probe granularity. Current `VPNG-U003-R5.R11.C1` is recorded only as the presently accepted
scope boundary (one Device probe point pending a separate product decision), not as an
architectural prohibition of future per-subnet probing.

#### C.001 / C.008 peer-probe lower boundary

The transferred requirement basis is:

- `VPNG-U003-R5` — local lower contribution [`partial`];
- `VPNG-U003-R5.R1` — [`full`].

C.001 restores a distinct WireGuard peer technical probe owner over the shared physical probe
plane and owner-scoped readiness from the full accepted owner union. C.008 restores reuse of
the exact bounded one-attempt probe contract for D.002 peer checks. The corresponding
Private-network interactions from `WireGuardPeerManager` to C.001/C.008 are restored.

The old `WireGuardGroupProbeOwner(profile_id, device_id)` and optional group-endpoint probe
mechanics are preserved as implemented-history. They are not treated as the current
Profile-derived contract: any finer network/subnet-specific probing must be remapped to the
current exact-subnet model. Neither C.001 nor C.008 fixes that granularity. Current
`VPNG-U003-R5.R11.C1` is therefore recorded as the presently accepted scope boundary, not
as an architectural prohibition of future finer-grained probing.

#### A.008 managed lifecycle status composition

A.008 keeps its current `VPNG-M001-R2.R1*` coverage as [`full`] and restores the implemented
DM-specific status inputs: A.012 managed realization state, A.013 structural demand projection,
release/reclaim diagnostics and D.002 realization generation/problem projection. These remain
independent authoritative facts; status composition does not infer lifecycle demand or release
authorization.

The source D.002 status shape used Profile-derived group owners. That shape is retained only as
implemented-history: after D.002 refactor the same status boundary must describe the current
exact-subnet realization model without making the old groups part of current product semantics.

#### A.001 lifecycle reconciliation composition

A.001 remains a procedural coordinator rather than a lifecycle/reclaim policy owner. The
transferred runtime composition orders managed presence/release-plan preparation, normal
binding/payload/probe convergence, D.002/A.007 confirmation, guarded exact retirement and
mandatory fresh nonrecursive F2 reconvergence after lower-state mutation. Startup, periodic
audit and protective-mode normal-release use the same normal reconciliation boundary.

The source wording's old D.002 peer/group terminology is treated as implementation history;
after D.002 refactor the orchestration point binds to the current realization model without
defining its internal exact-subnet structure. Evidence: `EV-00000`, `EV-00240`,
`EV-00300`, `EV-00310`.

#### A.013 structural demand

The transferred requirement basis is:

- `VPNG-U001-R1.R3.R1.R2.R2`;
- `VPNG-U001-R1.R3.R1.R2.R2.R1`;
- `VPNG-U001-R1.R3.R1.R2.R2.R2`;
- `VPNG-U001-R1.R3.R1.R2.R2.R3`;
- `VPNG-U001-R1.R3.R1.R2.R2.R4`;
- `VPNG-U001-R1.R3.R1.R2.R2.R6`;
- `VPNG-U001-R1.R3.R1.R2.R2.R7`;
- `VPNG-U001-R1.R5.R3`;
- `VPNG-U001-R1.R5.R3.R3`;
- `VPNG-U001-R1.R5.R3.R4`;
- `VPNG-U001-R1.R5.R4`.

The path-level subtree owns `warm_paths` semantics and structural demand. The lifecycle
edges cover aggregation/deterministic managed-Device demand and the boundary that reclaim
policy must not redefine start demand. These replace the old DM-branch
`VPNG-U001-R1.R3.R7.R3*` basis.

#### A.012 managed lifecycle/reclaim

The transferred requirement basis is:

- `VPNG-U001-R1.R5`;
- `VPNG-U001-R1.R5.R1`;
- `VPNG-U001-R1.R5.R2`;
- `VPNG-U001-R1.R5.R2.R1`;
- `VPNG-U001-R1.R5.R3` — local A.012 edge is currently [`partial`];
- `VPNG-U001-R1.R5.R3.R3`;
- `VPNG-U001-R1.R5.R3.R4`;
- `VPNG-U001-R1.R5.R4`;
- `VPNG-U001-R1.R5.R4.R1`;
- `VPNG-U001-R1.R5.R4.R2`;
- `VPNG-U001-R1.R5.R5`;
- `VPNG-U001-R1.R3.R1.R2.R2.R3`;
- `VPNG-U001-R1.R3.R1.R2.R2.R6`;
- `VPNG-U001-R1.R3.R1.R2.R2.R7`.

The old DM requirement IDs under `VPNG-U001-R1.R3.R7*` were replaced by the current
path-demand and lifecycle trees. The only known A.012 requirement remainder at transfer time
is the later-added `keep_present` source of lifecycle demand under
`VPNG-U001-R1.R5.R3`; the implemented DM revision does not consume it.

#### D.001 managed VPN realization boundary

The transferred requirement basis is:

- `VPNG-U001-R1.R5`;
- `VPNG-U001-R1.R5.R1`;
- `VPNG-U001-R1.R5.R2`;
- `VPNG-U001-R1.R5.R2.R1`;
- `VPNG-U001-R1.R5.R5`;
- `VPNG-U001-R1.R5.R6` — local D.001 edge is currently [`partial`];
- `VPNG-U001-R1.R5.R6.R1`;
- `VPNG-U001-R1.R5.R6.R2` — local D.001 edge is currently [`partial`].

The implemented managed-WireGuard configuration contract requires an explicit transport
`endpoint` for every peer. Therefore the transferred implementation does not yet cover the
later server-side/incoming-peer requirement where a peer may have no predefined remote
transport endpoint; this is the known remainder for `VPNG-U001-R1.R5.R6` /
`VPNG-U001-R1.R5.R6.R2`. WireGuard peer-selection/balancing architecture remains a separate
transfer under the current `VPNG-U003-R5*` tree.

#### D.002 WireGuard peer selection / ownership policy

The transferred requirement basis is:

- `VPNG-U003-R5` — local D.002 edge is currently [`partial`];
- `VPNG-U003-R5.R1` — [`full`];
- `VPNG-U003-R5.R2` — [`partial`];
- `VPNG-U003-R5.R3` — [`partial`];
- `VPNG-U003-R5.R4` — [`partial`];
- `VPNG-U003-R5.R5` — [`partial`];
- `VPNG-U003-R5.R7` — [`partial`];
- `VPNG-U003-R5.R8` — [`partial`];
- `VPNG-U003-R5.R9` — [`partial`];
- `VPNG-U003-R5.R11` — [`partial`].

The source D.002 semantic model is preserved as implemented-history rather than silently
rewritten. It derives a recoverable group from `(Profile, managed WireGuard Device membership)`,
with group-local peer order/reserve and optional per-group probing. The current requirement
model instead derives alternatives from duplicate exact subnets inside the Device, keeps peer
selection internal to the Device, uses Device-level peer order/reserve, and under
`VPNG-U003-R5.R11.C1` currently permits only one probe point per Device. These mismatches are
explicit refactor gaps. Current `VPNG-U003-R5.R6` and `VPNG-U003-R5.R10` are not covered
by the transferred D.002 implementation.

#### D.003 WireGuard AllowedIPs ownership enforcement

The transferred requirement basis is:

- `VPNG-U003-R5` — local D.003 edge is currently [`partial`];
- `VPNG-U003-R5.R2` — [`partial`];
- `VPNG-U003-R5.R3` — [`full`];
- `VPNG-U003-R5.R4` — [`full`];
- `VPNG-U003-R5.R5` — [`full`].

D.003 remains a lower complete-state Enforcer: it consumes an already computed
`peer -> AllowedIPs` desired projection, applies it, and fresh-confirms the exact result.
It does not choose peers, interpret Profile policy, own reserve/order semantics, or decide
availability. Therefore the old recoverable-group model is not embedded in its API contract;
the current subnet-derived D.002 replacement can reuse this mechanism. The `R5.R2` edge is
[`partial`] because D.003 materializes ownership of a supplied exact prefix but does not
itself infer alternatives from duplicate exact subnets.

### Required adaptations from the DM architecture

1. Do not carry forward the old `R7*` requirement links.
2. Preserve the implemented D.002 Profile-derived recoverable-group model as historical
   architecture, but do not treat it as compliant with the current subnet-derived model:
   group-local peer order/reserve and per-group probing are explicit refactor gaps.
3. Do not make reclaim/set-cover implementation mechanics into product semantics unless the
   current requirement tree requires them.
4. Preserve the separation:
   `A.013 structural demand -> A.012 lifecycle/reclaim -> D.001 VPN realization -> C.004 fresh path binding`.
5. Keep C.004 independent from VPN provisioning: successful D.001 realization does not by
   itself prove a current `PathBinding`.
6. Preserve source decision A.013/9 as implemented-history, but mark its statement that A.002
   rejects an impossible numeric `warm_paths` target as a refactor gap against the current
   requirement model; do not silently rewrite the historical implementation into compliance.
7. Preserve A.012 reclaim/lifecycle decisions as implemented. Record `VPNG-U001-R1.R5.R3`
   as [`partial`] because `keep_present` was added to the requirement model after that
   implementation and is not yet a lifecycle-demand input.
8. Preserve D.001 decisions as implemented. Record `VPNG-U001-R1.R5.R6` and
   `VPNG-U001-R1.R5.R6.R2` as [`partial`] because server-side/incoming WireGuard peers
   without a predefined remote transport endpoint were required only after the implemented
   DM revision.
9. Preserve D.002 decisions as implemented-history. Map them to current `VPNG-U003-R5*`
   only to the degree actually covered; keep the old Profile-derived group semantics visible
   and mark the subnet-model, Device-level order/reserve, single-probe and missing cooldown /
   independent outer failover differences as refactor gaps.
10. Preserve D.003 as the generic exact `AllowedIPs` complete-state Enforcer. Remap its old
    R8/R7 trace to current `VPNG-U003-R5*` without importing D.002 selection policy into it;
    no separate D.003 refactor gap is currently identified.
11. Preserve C.004 as observation-only. Provisioning belongs either to external VPN integration
    or D.001 for an explicitly managed Device; C.004 only supplies fresh endpoint facts and
    re-verifies normal binding after lifecycle mutation.
12. Preserve A.004 confirmed-current-use and D.002-generation dependency as implemented.
    Remap old R7 reclaim coverage to current default-release uncertainty/use requirements;
    do not claim current-use as required coverage of strict policy `VPNG-U001-R1.R5.R4.R2`.
13. Preserve A.007 D.002-generation currentness and sequencing as implemented-history.
    Remap the old recoverable-group dependency to the future exact-subnet realization context;
    do not turn the current one-probe-per-Device scope into an architectural ban on finer
    probing granularity.
14. Preserve the shared C.001/C.008 physical probe machinery and separate peer technical owner.
    Keep old group-probe materialization visible as implemented-history, but require remap to
    current exact-subnet semantics before treating finer network/subnet probing as current
    product architecture.
15. Preserve A.008 truthful managed lifecycle and D.002 realization status composition.
    Keep current M001 status coverage; remap old group-owner status payload to the future
    exact-subnet realization shape rather than reviving Profile-derived groups.
16. Preserve A.001 as procedural orchestration only. Restore the implemented normal
    reconciliation / guarded retirement / F2 recovery order, but keep structural demand and
    release authorization owned by A.013/A.012 and keep D.002 realization structure outside
    A.001.

### Explicitly outside T-002

The managed-Device configuration-normalization delta in `A.002 ConfigurationAdapter`
(decisions 8–12 in the source DM architecture) is not part of T-002. It remains a separate
transfer item because its old Profile-derived WireGuard group, numeric `warm_paths` rejection
and reclaim-policy semantics require independent remapping to the current requirement/config
model.

### Coverage finding resolved before A.013 transfer

The duplicate lifecycle-side Device-count formulation of `warm_paths` was removed before
transfer. The current boundary is now explicit:

- `VPNG-U001-R1.R3.R1.R2.R2*` owns path-based `warm_paths` semantics and computes the
  resulting need for enabled managed Devices;
- `VPNG-U001-R1.R5.R3*` owns lifecycle aggregation/execution of that need together with
  other lifecycle causes.

Accordingly the removed `VPNG-U001-R1.R5.R3.R1` and
`VPNG-U001-R1.R5.R3.R5` are not transfer targets, and the removed
`VPNG-U001-R1.R3.R1.R2.R2.R5` is not part of the A.013 mapping.


## T-003 — A.002 ConfigurationAdapter managed-Device configuration normalization

**Status:** transferred  
**Source:** `design/NG3/architecture-ng.md`, A.002 decisions 8–12 in
`ng3-device-manager-main-integration-20261128@8bc85a5e0abdc457512e15b08b205a0ed7f0c6e4`  
**Target:** `design/NG3/architecture-ng.md`, A.002 in
`ng3-dm-refactor-20261202`  
**Target architecture commit:** `909bbf0df5b2732317ad4447be7f5503d73eed86`

### Transferred

1. A.002/8 preserves the implemented explicit managed-Device boundary in which the presence
   of `[device.<id>.managed_vpn]` creates managed intent, derives the exact interface and
   keeps external ownership when the table is absent.

2. A.002/9 preserves the implemented WireGuard current-surface normalization: transport
   permission derived from peer endpoints, permanent technical peer `probe_target /32`,
   Profile-derived recoverable groups, optional group-local `peer_order`, group-local
   `:reserve`, and optional reuse of a qualifying Profile availability description.

3. A.002/10 preserves the secret-reference boundary: A.002 validates canonical absolute
   references but does not read secret values; D.001 owns fresh file/property/content
   validation immediately before base-realization mutation.

4. A.002/11 preserves the implemented `warm_paths = 0 | positive N | "all"` normalization,
   default `"all"`, ordinary-only capacity semantics and the historical pre-runtime rejection
   of a numeric target above configured ordinary capacity.

5. A.002/12 preserves the implemented domain-level
   `managed_reclaim = "careful" | "strict"` normalization, default `careful`, rejection of
   local overrides, and the ownership boundary in which A.012 consumes release policy while
   A.013 does not.

6. The source materialization shape is retained explicitly as implemented history:
   `CurrentConfig.managed_vpns`, `CurrentConfig.wireguard_groups`,
   `CurrentConfig.warm_paths` and `CurrentConfig.managed_reclaim`, including the old
   `(profile_id, device_id)` WireGuard group identity and group membership derivation.

### Current requirement mapping and refactor gaps

The source architecture is preserved rather than silently rewritten to the current model.

- `VPNG-U001-R4.R4.R7` — A.002 local edge [`partial`]. The old configuration has an
  explicit opt-in ownership boundary, but current configuration requires the separate boolean
  `managed` with default `false`.
- `VPNG-U001-R4.R4.R8` — [`none`]. The implemented source normalization has no
  `keep_present` field.
- `VPNG-U001-R4.R4.R9` — [`partial`]. The basic `warm_paths` grammar/default exists, but
  rejecting a positive target solely because configured capacity is smaller conflicts with the
  current requirement model; runtime must be able to retain that target as a deficit.
- `VPNG-U001-R4.R4.R10` — [`partial`]. A domain-wide release-policy input exists, but its
  current external contract is `device_release_policy = gentle|strict`, default `gentle`,
  rather than the implemented `managed_reclaim = careful|strict`.
- `VPNG-U001-R4.R4.R11` — [`none`]. The historical implementation has no Device-level
  `peer_balancing` switch.
- `VPNG-U001-R4.R4.R12` — [`partial`]. The historical model can mark a peer membership
  `:reserve` inside a Profile-derived group; the current requirement makes `reserve` a
  peer property of the managed WireGuard Device.
- `VPNG-U001-R4.R4.R13` — [`partial`]. A separate WireGuard-specific configuration group
  and secret-reference boundary exist, but the old `managed_vpn` shape also acts as the
  ownership opt-in and therefore is not treated as the final current VPN-specific grammar.

The old A.002/9 Profile-derived recoverable-group semantics are also not treated as current
coverage of `VPNG-U003-R5*`. Current peer balancing derives alternatives from duplicate exact
subnets inside the Device, keeps peer selection invisible to Profile policy, and uses
Device-level peer order plus peer-level reserve semantics. The old group model remains visible
because the implementation to be transferred in the next phase actually uses it.

### Evidence / implementation boundary

The source DM line has implementation and accepted evidence for these decisions, including
source `EV-00140` for Profile-derived WireGuard group normalization and the accepted
current-surface implementation in `release1_config.py`. Those code/evidence artifacts are
**not** declared transferred by T-003. Their clean-history transfer and corrected
implementation-to-requirement trace belong to Phase 2 of
`NG3-2026-12-03-dm-transfer-plan.md`.

### Audit result after T-003

A mechanical comparison of architectural decision titles across all 32 component specs found
exactly five source-only decisions before this transfer: A.002/8–12. After T-003 no
source-only component decision title remains.

This is a strong completeness check for component decisions, but it is not used as a substitute
for the final whole-source semantic architecture audit required by the transfer plan. That final
audit must still check non-decision Space/API/Artifact/Interaction/coverage deltas before
Phase 1 is declared complete.

### Separate current-contract finding

The target `design/NG3/config-model.md` currently does not yet describe the new
`managed`, `keep_present`, `warm_paths`, `device_release_policy` and
`peer_balancing` configuration surface. This is not a missing DM-source architecture transfer
and is therefore not changed by T-003; it remains a current-contract consistency/refactor
finding for later work.


## Transfer closure

This ledger is closed.

The final whole-source and side-branch audits found no remaining untransferred DM source file
or known architecture-transfer item. Later cleanup restored the still-applicable process
methodology and historical research/review artifacts discovered on adjacent branches.

The completed transfer tree is
`ng3-dm-transfer-20261203@ef48e71e882eedf79ef4654682452e8f5bc96bc5`.
It was snapshotted unchanged into
`main-new@34418ea15dcd03c98092dc8fd567c8cf59e790ec`.
Post-snapshot source-tag and temporary-branch operations are recorded in
`REF-HYGIENE.tsv` at
`main-new@7893a2862346d5dba37a31061b8a46eacbd82402`.

Any remaining current-contract gaps documented above belong to subsequent development and
refactoring, not to an incomplete transfer.
