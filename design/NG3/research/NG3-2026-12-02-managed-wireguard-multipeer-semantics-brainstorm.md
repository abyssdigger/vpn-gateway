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


## 20. Recovered decisions from the earlier peer-balancing discussion

The following points were agreed during the earlier WireGuard balancing discussion and were not explicit enough in the first version of this note.

### 20.1 Automatic peer balancing is optional

The presence of duplicate exact payload prefixes on several peers must not by itself force VPN-GATE to take ownership of peer switching.

The user must be able to disable automatic peer balancing for a managed WireGuard Device.

When automatic peer balancing is disabled:

- VPN-GATE must not continuously reassign ownership of duplicate exact payload prefixes between peers;
- the effective WireGuard behavior follows the applied WireGuard configuration rather than a VPN-GATE balancing policy;
- for duplicate exact `AllowedIPs`, current Linux WireGuard behavior observed in experiments is effectively last-applied ownership: one peer owns the prefix at a time.

This opt-out is semantically important: managed WireGuard must be usable without enabling VPN-GATE-specific peer arbitration.

### 20.2 Only exact-equal payload prefixes form one balancing subject

Automatic alternative-peer derivation applies to the **same exact payload prefix** configured for several peers.

Prefix containment or partial overlap does not automatically create one balancing subject.

Example:

- peer A permits `10.0.0.0/8`;
- peer B permits `10.1.0.0/16`.

These prefixes are related by routing specificity but are not the same balancing key merely because they overlap.

Arbitrary overlap policy is therefore outside the currently accepted automatic-balancing model and must not be inferred from exact-prefix semantics.

### 20.3 Independent destinations do not have to switch atomically

Different exact payload prefixes are independent balancing subjects unless another accepted requirement explicitly couples them.

Therefore a switch for prefix A does not imply that prefix B must switch in the same operation or to the same peer.

This preserves the model in which different remote prefixes of one WireGuard Device can simultaneously have different current peer owners.

Atomic multi-prefix movement would be an additional semantic requirement and is not implied by the current design.

### 20.4 Profiles remain completely unaware of peer arbitration

The Profile layer does not participate in peer selection even when automatic balancing is enabled.

In particular, a Profile must not need to express:

- a WireGuard peer identifier;
- a peer preference;
- a peer-specific reserve flag;
- a balancing-group identifier.

Any such semantics, if exposed to the user, belong to WireGuard-specific Device configuration or another lower-level WireGuard-specific policy surface, not to Profile.

### 20.5 Repeated peer search must slow down after an unsuccessful pass

The cooldown/backoff discussion concerned a different case from peer-health hysteresis.

The relevant scenario is:

- a reserved subnet is not currently reachable through any permitted peer;
- VPN-GATE may need to move the subnet's WireGuard `AllowedIPs` ownership between peers and test reachability through each candidate;
- after all permitted peers have been tried without finding a working realization, VPN-GATE must not immediately repeat the whole peer-search cycle at full speed.

The semantic requirement is therefore that repeated peer search for an unavailable subnet must include some mechanism that slows the retry cycle.

The exact mechanism is not fixed here. It may be a cooldown, backoff, retry delay or another bounded pacing policy.

This is distinct from generic Profile availability hysteresis and from any future peer-health debounce policy.

### 20.6 Reserve semantics remain subordinate to the generic reserve rule

For peer alternatives, reserve does not mean "fill a missing count".

A reserve peer may become the owner of a prefix only when no viable non-reserve alternative is available for that balancing subject.

When a viable non-reserve alternative returns, the design may require failback from reserve after the applicable stability/cooldown rule.

The exact placement of the reserve marker in configuration is still open, but its semantics are not.

### 20.7 Peer-health success does not validate payload reachability

A successful peer-specific technical probe makes the peer eligible as a WireGuard realization candidate.

It does not prove that any payload prefix reachable through that peer is actually reachable end-to-end.

Therefore:

- peer health can exclude a dead candidate;
- peer health alone must not be promoted to Profile/network availability evidence;
- any payload-specific availability semantics remain separate.

### 20.8 Working hypothesis: stale realization-dependent evidence should be invalidated on ownership change

This point is retained as a useful current hypothesis rather than as a confidently recovered earlier decision.

If an exact payload prefix changes peer owner, evidence whose interpretation depended on the previous owner should no longer validate the new realization.

This applies even if:

- the Device ID is unchanged;
- the `wg0` interface is unchanged;
- the Linux ifindex is unchanged;
- the generic logical path identity is unchanged.

The requirement is semantic invalidation; the concrete implementation may use a realization generation, ownership generation or another equivalent context identity.

## 21. Consolidated current peer-balancing model

The currently intended model can be summarized as follows:

1. One managed WireGuard Device may contain several peers.
2. Profiles know only the generic Device/logical path, never the peer.
3. Each peer has its own configured allowed payload prefixes.
4. If automatic peer balancing is enabled, the same exact payload prefix configured for several peers defines an internal alternative set for that prefix.
5. Arbitrary overlapping-but-not-equal prefixes do not automatically belong to the same balancing subject.
6. Different exact prefixes are independent and may have different current peer owners.
7. Peer choice is implemented through WireGuard `AllowedIPs` ownership, not Linux route metrics.
8. Peer-specific technical health determines candidate viability but does not prove Profile or payload-network availability.
9. Reserve peers are last-resort alternatives, not deficit fillers.
10. Recovery/failback must avoid rapid ownership flapping through cooldown/backoff or equivalent hysteresis.
11. Working hypothesis: realization-dependent evidence should become stale after a peer-owner change.
12. Automatic peer balancing can be disabled; managed WireGuard remains valid without VPN-GATE taking over peer arbitration.

This section supersedes any older brainstorming interpretation that conflicts with these points.


## 22. WireGuard server-side presence caveat

A separate earlier discussion concerned a WireGuard deployment in which the VPN-GATE side behaves as the long-lived server-side endpoint and remote peers may be comparatively passive.

The important conclusion was **not** to introduce a WireGuard-only lifecycle rule. Instead, it motivated the generic Device Manager property that some managed Devices may require permanent presence and therefore must not be automatically released.

The WireGuard reason is operational:

- after a sufficiently long period without traffic, a remote WireGuard peer may have no reason to initiate fresh traffic or a new handshake on its own;
- if the VPN-GATE-side WireGuard Device has been removed meanwhile, inbound/server-originated traffic cannot itself rely on that absent Device to recreate the tunnel;
- without an independent remote-side trigger, keepalive or other external wake mechanism, automatic release can therefore turn an otherwise reachable remote peer into an indefinitely unavailable path from the VPN-GATE side.

For this reason, a server-side/inverse WireGuard deployment may need the Device to be marked as requiring constant presence.

The generic rule is already represented in Device Manager presence semantics: absence of ordinary Profile demand permits release only when the Device is not designated as requiring constant presence.

Important boundary:

- **generic requirement:** Device Manager must respect whether a managed Device may be automatically released;
- **WireGuard-specific rationale:** some server-side WireGuard deployments are a concrete reason to prohibit automatic release;
- **not required:** every managed WireGuard Device must stay permanently present;
- **not assumed:** VPN-GATE can safely infer releasability merely from traffic inactivity or peer-health state.

The exact user-facing configuration for this property belongs to the configuration model and should be derived from the generic Device Manager requirement rather than hard-coded as a WireGuard-only switch.


## 23. First real-life managed WireGuard deployment is server-side

The first intended real-life managed WireGuard deployment should be treated as a **server-side topology**: VPN-GATE keeps the local WireGuard interface available and remote peers initiate or refresh their relationship with it.

"Server-side" here describes the operational topology, not a distinct WireGuard protocol role; WireGuard itself is peer-to-peer.

This matters because the current managed-WireGuard implementation was sufficient for the experiments but its configuration contract is not yet sufficient for that target deployment.

Current implementation facts:

- a managed WireGuard Device may set a local `listen_port`;
- every configured peer currently **must** contain an `endpoint`;
- the adapter always renders that configured `Endpoint = address:port` into the peer configuration;
- there is no current managed-peer form in which the remote endpoint is intentionally unspecified and learned/updated from an incoming authenticated peer;
- there is no current peer-level `PersistentKeepalive` setting;
- the current implementation also predates the generic Device Manager configuration needed to express "this Device requires constant presence".

For the intended server-side deployment, at least the mandatory configured remote endpoint is too restrictive. A remote peer may have a dynamic/roaming address or may simply be intended to establish its current endpoint by initiating traffic toward the stable VPN-GATE listener.

Therefore the existing experimental managed-WireGuard configuration must **not** be treated as the finished configuration contract for the first real deployment.

Before that deployment, the requirement/configuration pass must determine at least:

1. how a managed WireGuard peer expresses that no fixed remote `Endpoint` is required;
2. how the server-side Device expresses the generic "constant presence / do not automatically release" property;
3. whether `PersistentKeepalive` is needed for any supported peer topology and, if so, where that option belongs;
4. which server-side peer facts are stable base configuration and which endpoint information is runtime-learned WireGuard state.

This is primarily a configuration/technology-integration gap, not a reason to create a separate WireGuard lifecycle. The common managed-Device lifecycle remains applicable.
