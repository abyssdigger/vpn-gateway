# NG3 — managed WireGuard multi-peer semantics brainstorm

**Date:** 2026-12-02  
**Status:** working research note; non-normative  
**Scope:** preserve the conclusions of the Device Manager / WireGuard multi-peer brainstorming before they are decomposed into requirements and architecture.

## 1. Why this note exists

The earlier managed-WireGuard requirement branch mixed several different concerns:

- the ability of one WireGuard interface to contain multiple peers;
- Device Manager lifecycle ownership;
- Profile routing and availability;
- peer-level technical health;
- user-visible failover policy;
- concrete WireGuard `AllowedIPs` realization details.

During the Device Manager refactor these concerns were separated. This note records the current semantic model so later requirement work does not accidentally restore the older, more coupled design.

## 2. Device Manager boundary

Managed WireGuard is still a managed Device and therefore follows the common Device Manager rules:

- explicit opt-in ownership;
- desired state versus confirmed actual state;
- presence demand derived from configuration and Profiles;
- common reclaim policy;
- one common VPN-independent managed-Device lifecycle.

The common lifecycle is intentionally minimal: it must be able to converge the managed VPN instance to required **presence** or **absence**. Retry, recovery, shutdown cleanup and other general operational guarantees remain governed by the existing product lifecycle requirements rather than by a new WireGuard-specific state machine.

Technology-specific behavior belongs under the Device Manager only when managed operation must preserve a capability or semantic property that would otherwise be lost.

## 3. Native WireGuard multi-peer capability must be preserved

A managed WireGuard Device must retain WireGuard's native model in which one VPN instance / interface can contain multiple peers.

A peer is therefore **not** a Device merely because it is independently addressable inside WireGuard.

This is the current intent of:

- `VPNG-U001-R1.R5.R6` — account for significant properties of supported VPN technologies;
- `VPNG-U001-R1.R5.R6.R1` — preserve native WireGuard multi-peer operation for a managed Device.

The design goal is not to make managed WireGuard weaker than an externally managed WireGuard configuration.

## 4. Profiles must not know about WireGuard peers

The Profile model must remain VPN-technology independent.

A Profile refers to Devices / logical VPN paths. It does **not** select, name or identify a WireGuard peer.

WireGuard peers are an internal realization detail beneath one managed WireGuard Device.

Consequences:

- peers do not become separate generic `LogicalPathId` values;
- Profile configuration must not contain WireGuard peer IDs merely to obtain failover;
- peer switching must not require a synthetic new generic path identity;
- Profile availability and policy remain expressed against generic product entities, not against WireGuard peers.

This separation is deliberate even when one logical WireGuard Device can internally use several peers for the same remote network.

## 5. `AllowedIPs` is the key WireGuard-specific ownership mechanism

WireGuard chooses the peer for outbound traffic by prefix ownership expressed through peer `AllowedIPs`.

Therefore internal peer failover for the same remote network is not fundamentally a Linux route-metric operation. It is a change in which peer currently owns the relevant WireGuard `AllowedIPs` prefix.

For managed WireGuard the model should distinguish at least conceptually:

- peer-specific stable facts that belong to the base managed WireGuard configuration;
- payload prefixes whose current peer ownership may change at runtime.

The exact architecture of this split is not yet normative in this note.

## 6. Alternative peers should be derived from configuration, not declared as separate balancing groups

The earlier design introduced explicit recoverable groups and Profile-visible peer ordering. That is no longer the preferred model.

Current direction:

- each peer has its own configured set of allowed payload prefixes;
- if the same **exact payload prefix** is permitted through multiple peers of the same managed WireGuard Device, those peers form the internal alternative set for that prefix;
- no separate user-declared "balancing group" is required merely to express that relationship;
- the effective alternative set is derived from the configured prefix-to-peer relation.

In other words, the balancing/failover subject emerges from duplicate permission for the same exact prefix across peers.

This avoids making the user restate information already present in the WireGuard-specific configuration.

## 7. Prefix groups are an internal derived concept

A useful internal abstraction may still be:

> exact payload prefix + set of peers through which that prefix is allowed

But this is not currently intended as a user-visible configuration entity.

The term "group" should therefore be treated carefully:

- **acceptable internally:** a derived runtime/architecture grouping used to reason about one prefix and its alternative peers;
- **not currently intended:** an explicit Profile-level or user-declared balancing-group object.

The old requirement that the user explicitly groups payload prefixes and assigns an ordered peer set should not be carried forward unchanged.

## 8. Different prefixes may have different current peer owners

One WireGuard Device can contain multiple peers and multiple payload prefixes.

Different prefixes may legitimately be owned by different peers at the same time.

Therefore there is not necessarily one global "current peer of the Device".

This is one reason peer selection must stay below the generic Profile / logical-path abstraction.

## 9. Duplicate exact prefixes imply alternatives; arbitrary overlap is a separate problem

The current brainstorming result is strongest for the case where the **same exact payload prefix** appears as permitted through multiple peers.

More complex overlapping-prefix cases are not yet fully specified.

Examples that still require deliberate treatment:

- `10.0.0.0/8` through peer A and `10.1.0.0/16` through peer B;
- partially overlapping independently switchable prefix sets;
- multiple prefixes that should move together for semantic rather than purely routing reasons.

Do not silently generalize the exact-prefix model into arbitrary prefix-overlap policy.

## 10. Peer technical health is separate from Profile availability

When automatic peer switching is enabled, VPN-GATE needs a peer-specific technical criterion to decide whether a peer is currently a viable WireGuard realization candidate.

That criterion:

- belongs to the peer;
- may use a stable in-tunnel target specific to that peer;
- proves only the relevant technical property of that peer;
- does **not** prove that a Profile destination or remote payload network is reachable.

This distinction is already reflected in the current `U003-R5.R1` direction.

Profile availability remains a separate, generic product concept.

## 11. Peer switching must not leak stale evidence upward

A peer switch can change the actual WireGuard realization while:

- the Device stays the same;
- the WireGuard interface stays the same;
- the generic logical path identity may stay the same.

Therefore evidence whose meaning depends on the previous peer realization must not remain valid merely because the generic path identity did not change.

The exact mechanism — generation, context token, realization identity, or another architecture device — remains an implementation/architecture question unless a stronger product requirement is needed.

The semantic requirement is simply that stale evidence from the previous peer realization must not be treated as evidence for the new one.

## 12. Switching should operate on `AllowedIPs` ownership, not restart the whole Device unless necessary

WireGuard supports changing peer `AllowedIPs` while the interface remains present.

Therefore ordinary internal peer failover should not inherently require destroying and recreating the managed WireGuard Device.

This is a WireGuard-specific capability worth preserving.

Whether this becomes a separate normative requirement or remains an architectural consequence of the broader "do not lose native VPN capability" rule is still open.

## 13. Reserve semantics must follow the new generic model

The older design used reserve peers to fill an ordinary-path deficit.

That interpretation is obsolete.

The current generic reserve semantics are:

> a reserve path is used only when no available non-reserve path can serve the need.

Any WireGuard-specific peer-selection logic must inherit that meaning rather than recreate the old "reserve fills remaining deficit" behavior.

Whether reserve is expressed per Device, per prefix-to-peer membership, or through another configuration surface remains to be derived from the final generic configuration model.

## 14. Preference and stickiness must be reconsidered under the new model

The old model contained explicit per-group peer order, ordinary stickiness and reserve failback.

Because explicit user-defined groups are being removed, these semantics must be re-derived rather than copied.

Still useful product questions include:

- if several non-reserve peers are viable for the same exact prefix, how is the initial owner chosen?
- if the current non-reserve owner remains viable, should recovery of a more preferred peer cause failback?
- if a reserve peer is current and a viable non-reserve alternative returns, must ownership move back?
- where is preference configured if Profiles are intentionally unaware of peers?

No answer in the old R8 branch should be treated as automatically preserved.

## 15. Relationship to U003

The current conceptual boundary is:

### Device Manager / `U001-R1.R5.R6`

Owns technology-specific capabilities that managed mode must preserve, for example:

- one managed WireGuard Device may contain multiple peers;
- future OpenConnect-specific native properties, if any, may be captured similarly.

### U003

Owns routing / alternative-use semantics once several viable realizations exist, for example:

- using multiple WireGuard peers as alternatives for the same remote prefix;
- peer-specific technical viability needed for automatic switching;
- preference, stickiness, reserve/failback behavior if these are product-visible requirements;
- safe change of the active internal realization.

The exact split must be checked requirement by requirement; not every mention of WireGuard belongs under Device Manager.

## 16. What is intentionally rejected from the older model

Do not restore the following without a new explicit decision:

1. Profile-visible WireGuard peer selection.
2. Synthetic generic logical paths for each peer behind one `wg0`.
3. Mandatory user-declared recoverable/balancing groups when the relation can be derived from exact-prefix membership.
4. Treating peer technical health as proof of Profile or payload-network availability.
5. The old reserve rule where reserve candidates merely fill an ordinary-path count deficit.
6. A single global "current peer" assumption for the whole WireGuard Device.
7. Copying old `R8.*` requirements mechanically into the new tree.

## 17. Current normative anchors already created

At the time of this note the working requirement tree contains:

- `VPNG-U001-R1.R5.R5` — common VPN-independent managed Device lifecycle converging to required presence or absence;
- `VPNG-U001-R1.R5.R6` — technology-specific properties that materially affect fulfillment of common product requirements;
- `VPNG-U001-R1.R5.R6.R1` — preserve native WireGuard multi-peer operation inside one managed VPN instance;
- `VPNG-U003-R5` — WireGuard multi-peer alternative-path use for the same remote network;
- `VPNG-U003-R5.R1` — peer-specific technical viability criterion, explicitly distinct from Profile/network availability.

The U003 nodes above were created earlier and must be reviewed against this note before further decomposition.

## 18. Next requirement-design questions

The next WG-specific requirement pass should answer, in order:

1. Is "same exact payload prefix configured for multiple peers" the normative definition of an internal alternative set, or only an architectural derivation?
2. What user-visible configuration expresses peer preference, if any, without making Profiles peer-aware?
3. How should reserve semantics attach to peer alternatives under the new generic reserve rule?
4. What exact product guarantee is required when ownership of an `AllowedIPs` prefix moves between peers?
5. Which evidence must be invalidated after a peer change, and is the invalidation mechanism itself normative or architectural?
6. Are arbitrary overlapping prefixes supported, forbidden, or postponed?
7. Does runtime `AllowedIPs` reassignment need an explicit requirement that the common `wg0` instance stay present, or is that sufficiently implied by preserving native WireGuard capabilities?
8. Which parts of the old `R8` branch become obsolete rather than migrated?

## 19. Working summary

The intended high-level model is:

> A managed WireGuard Device remains one generic Device / logical VPN path from the point of view of Profiles.  
> Internally it may contain several peers.  
> Peer-specific allowed payload prefixes describe which peers are permitted realizations for which remote prefixes.  
> Repeated permission for the same exact prefix creates an internal alternative set without requiring a separate user-declared balancing group.  
> VPN-GATE may switch the WireGuard `AllowedIPs` ownership of that prefix between viable peers while keeping peer identity and peer-health semantics below the Profile abstraction.  
> Generic Profile availability remains independent, and stale evidence must not survive a change of the actual peer realization.

This note is intentionally descriptive rather than normative. Its purpose is to preserve the current design reasoning before the remaining requirements are rewritten.
