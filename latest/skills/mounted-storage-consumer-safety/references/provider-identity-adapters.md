# Provider identity adapters

An identity adapter converts provider- or platform-specific observation into
the consumer's common readiness result. It is read-only. It never mounts,
unmounts, repairs, or changes the provider.

## Classify the edge before selecting an adapter

Select an adapter only for an operation that consumes a mounted target at that
specific edge. Do not infer applicability from repository, host, process, or
server labels.

A layered filesystem can require one adapter as an upstream mounted-storage
consumer while acting as the downstream provider of another capability. Keep
the edges separate: each consumer edge owns its declared identity, adapter,
authority boundary, readiness evidence, and active route. A downstream
consumer validates the capability promised by its immediate provider and does
not reach through that provider to inspect or administer the upstream capability.

Provider-only capability operations need no consumer adapter from this skill.
Likewise, a component that speaks directly to a provider protocol is
not consuming a mounted target at that edge; its project must define the
appropriate protocol capability contract separately.

Exactly one target/provider/identity route is active for a consumer edge.
Direct and layered provider routes are not implicit parallel routes to the
same physical data. Observe and match the declared immediate provider; fail
closed on the wrong provider or an undeclared parallel route.

## Resolve provider evidence before adapter status

After classifying the edge, identify the immediate capability provider and
read its current authoritative identity contract. Import its proven provider
kind, ordered stable identity fields, authoritative observation route, and
bounded responsiveness evidence into the consumer declaration and adapter
design.

Provider facts come from that authoritative contract; the consumer owns its
local declaration, implementation, gates, and evidence. A missing consumer
declaration does not make the provider identity unknown. If a consumer draft
conflicts with the provider contract, correct the draft rather than overriding
the provider facts. Never ask the operator to rediscover or restate provider
facts already established by authoritative evidence.

Classify the adapter as `ADAPTER_UNPROVEN` only when the provider contract is
absent, incomplete, conflicting within itself, stale, or genuinely
insufficient to establish the required adapter evidence. Importing the
contract neither grants provider-administration authority nor creates a
runtime dependency on provider tooling.

The common model has two layers:

```text
mounted identity = exact target + provider kind + ordered stable identity fields
readiness = mounted identity matches + bounded, read-only responsiveness probe passes
```

The adapter observes mounted identity through an authoritative operating-system
or provider surface and fingerprints only that stable identity. Responsiveness
is transient evidence: keep it out of the fingerprint and prove it freshly at
the relevant admission and just-in-time mutation boundaries.

## Adapter contract

Conceptually:

```text
observe(expected_contract, bounded_timeout) → readiness_result
```

The adapter should:

1. resolve the exact configured target without substituting another route;
2. use an authoritative operating-system or provider observation surface;
3. match every stable identity field declared by the project;
4. perform one bounded, read-only responsiveness probe appropriate to the
   provider;
5. normalize stable observed identity deterministically for fingerprinting;
6. return transient probe evidence separately from that fingerprint; and
7. fail closed on timeout, parse failure, missing evidence, or ambiguity.

Keep command execution and probes bounded. Avoid a same-process directory read
that can hang the application indefinitely; use an API timeout, subprocess
timeout, or another platform-native cancellation boundary whose limitations
are documented.

## Select and prove a provider adapter

Select identity fields from the immediate provider's authoritative contract,
not from convenient path naming, a consumer draft, or another provider's
semantics. The selected provider's current authoritative contract must
establish:

- its ordered stable identity fields;
- the authoritative operating-system or provider surface that observes the
  exact target, declared provider kind, and those fields; and
- bounded, read-only responsiveness evidence.

Document why the proven fields distinguish the expected capability, how the
adapter observes them, and how the probe is bounded. Test its parser or API
mapping against fixtures captured from the selected authoritative surface;
do not assume one platform or provider's representation is universal. If the
provider contract is absent, incomplete, conflicting, stale, or genuinely
insufficient, classify the adapter as `ADAPTER_UNPROVEN`. If the available
surface proves only that a directory is readable, the identity adapter is not
ready.

FSKit is one possible future provider candidate; this does not select an
architecture, prescribe an implementation, or establish its identity
mechanics.

## Fingerprint rules

Build the fingerprint from a canonical serialization of:

```text
exact target + provider kind + ordered stable identity fields
```

Exclude responsiveness, probe success, probe latency, volatile status text,
and timestamps. Include stable fields whose change would make previously
admitted work unsafe. Compare fingerprints only between results produced by
the same versioned normalization contract; when the adapter contract changes,
invalidate or version prior fingerprints.

A matching fingerprint does not remove the need for a fresh bounded health
probe when responsiveness is part of readiness.
