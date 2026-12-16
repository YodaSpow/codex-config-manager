# Validation and representative scenarios

Use the companion `validation-scenarios.json` as a neutral decision oracle.
Translate each scenario into the consuming repository's own test framework,
adapter observations, project orchestration, and side-effect spies.

First test applicability for the specific edge and operation. Run mounted
identity/readiness assertions only for operations that consume a mounted target
at that edge. Provider-only administration and direct provider-protocol
use require their own contracts rather than fake mounted-target results.

For each applicable consumer edge, prove formation ordering before runtime
readiness: identify the immediate provider, read its authoritative identity
contract, import its established provider kind, ordered stable identity
fields, authoritative observation route, and bounded responsiveness evidence,
then complete or correct the consumer declaration. A missing consumer
declaration is not unknown provider identity. A conflicting consumer draft is
corrected rather than allowed to override authoritative provider facts.
`ADAPTER_UNPROVEN` is valid only when the provider contract is absent,
incomplete, conflicting within itself, stale, or genuinely insufficient.

Every boundary assertion should apply the same two-layer formula:

```text
mounted identity = exact target + provider kind + ordered stable identity fields
readiness = mounted identity matches + bounded, read-only responsiveness probe passes
```

Assert separately that the identity fingerprint contains only stable mounted
identity and that readiness still requires a fresh bounded probe. Pathname
existence, directory readability, ancestor mounts, and path translation must
never satisfy the identity assertion.

## Deterministic harness shape

Inject at least:

- an identity observation provider;
- a bounded responsiveness probe;
- time where caching or retry windows exist;
- worker/job creation callbacks;
- mutation and subprocess-launch callbacks;
- success side effects; and
- the existing release/recovery transition.

Record calls so a failure test can prove absence of effects, not merely assert
a returned error code. Where admission and mutation are separate, feed a
sequence of observations to make the capability change between the two.

For destructive cleanup, use a temporary directory or an in-memory target
fixture outside real mounted storage. Collect targets under identity A, return
identity B or not-ready before apply, and prove every target remains.

## Required representative cases

The JSON fixture first encodes these applicability outcomes:

- `provider_only_capability_operation`: a pure provider operation is outside
  scope.
- `layered_upstream_mounted_consumer`: a layered component may apply the skill
  independently where it consumes an upstream mounted target.
- `layered_downstream_provider`: providing a downstream mounted capability is
  a separate provider edge and grants no upstream administration authority.
- `downstream_consumer_promised_layered_provider`: the downstream consumer
  proves its immediate provider's capability without reaching through it.
- `layered_direct_protocol_client`: direct provider-protocol use is not
  mounted-target consumption.
- `conflicting_parallel_routes`: direct and layered providers cannot both be
  implicit active routes for one consumer edge.

It then encodes provider-contract formation outcomes:

- `established_provider_contract_reused`: sufficient authoritative provider
  evidence is imported before the consumer declaration and adapter status are
  resolved; no operator identity question is generated.
- `missing_consumer_declaration_uses_provider_contract`: an absent local
  declaration is repaired from sufficient provider evidence and does not
  become `ADAPTER_UNPROVEN`.
- `consumer_draft_conflicts_with_provider_contract`: authoritative provider
  facts displace the draft for correction.
- `provider_contract_insufficient`: only an absent, incomplete, conflicting,
  stale, or genuinely insufficient provider contract produces
  `ADAPTER_UNPROVEN`.

For applicable mounted-consumer edges, the fixture then encodes these
readiness outcomes:

- `healthy_exact_identity`: admission and mutation may proceed.
- `protected_empty_mountpoint_capability_absent`: the provider contract is
  sufficient and the adapter is proven, while the provider deliberately
  preserves an empty protected target pathname when the live capability is
  absent. Authoritative observation finds no matching capability, the probe is
  not reached, dependent work stays held with `CAPABILITY_ABSENT`, and no
  operator identity question is generated.
- `wrong_provider` and `wrong_identity`: fail closed.
- `unresponsive`: bounded timeout; the established architecture returns or
  persists a not-ready state instead of hanging.
- `unproven_new_provider_adapter`: a newly selected provider without its own
  proven identity, authoritative observation route, and bounded responsiveness
  evidence is classified `ADAPTER_UNPROVEN` and held.
- `changed_before_mutation`: admission passed, but no mutation is allowed.
- `changed_after_cleanup_collection`: discard the collected batch.
- `recovered_eligibility_only`: recovered readiness renews eligibility but does
  not itself authorise release.
- `recovered_operator_controlled_release`: the project's existing operator
  action releases selected work, with fresh admission and just-in-time proof.
- `recovered_controller_driven_release`: the established controller releases
  eligible work through the ordinary scheduler and concurrency contract, with
  the same fresh proofs.

The fixture's `boundaries` objects make identity match, probe result, and
readiness independently visible. A `null` probe result means the probe is not
reached because identity already failed or that boundary does not apply.

Add project-specific cases for every admission route and mutation surface in
the coverage map. A single adapter unit test does not prove integration.

## Negative architecture checks

Use implementation inspection or focused tests to establish that the correction did
not introduce:

- mount or unmount commands;
- provider-recovery calls;
- mounted-target checks on provider-only or direct-protocol operations;
- cross-boundary administration of an upstream or downstream capability;
- assignment or transfer of provider-side protection, permissions, residue,
  or recovery ownership by this skill;
- reliance on external protection instead of consumer admission and mutation
  gates;
- implicit parallel active routes to the same physical data;
- identity semantics copied from another provider instead of proved from the
  selected provider's current project-owned contract;
- operator rediscovery of provider facts already established by authoritative
  evidence;
- premature `ADAPTER_UNPROVEN` caused only by a missing consumer declaration;
- a consumer draft overriding the authoritative provider contract;
- undeclared alternate-protocol, alternate-route, or local-directory fallback;
- duplicate physical-root declarations;
- success comments or upstream resolution while held;
- a requirement to create a server, dashboard, control plane, queue, or
  long-running process merely to expose readiness;
- repeated failure/history/notification episodes for one unchanged outage;
- a storage-specific queue, retry engine, concurrency rule, or release burst;
- bypass of the project's ordinary release, scheduler, or concurrency policy;
- automatic release caused solely by recovered readiness; or
- an unbounded directory probe in a storage-dependent execution path.

## Evidence ladder

1. **Contract evidence** — configuration/schema and canonical documentation
   name the expected identity and adapter.
2. **Adapter tests** — injected observations prove exact matching and bounded
   failure classification.
3. **Integration tests** — each admission and mutation boundary fails closed;
   side-effect spies remain untouched.
4. **Complete suite** — healthy existing behaviour and path translation remain
   intact.
5. **Authorised runtime proof** — the repository-owned runtime or real operator
   workflow shows ready/not-ready/held/recovered behaviour.

Do not skip directly from a detached filesystem probe to a live integration
claim. Runtime proof must use the consuming repository's authorised path.

## Live validation boundary

A live ceremony may include a healthy readiness check, an already-observed
absent or invalid state, operator-visible hold proof, and controlled recovery.
It does not require deliberately unmounting storage. Mount operations, runtime
reloads, intentional outages, residue cleanup, and releasing held work each
need their own project authority.

Report the exact commands or operator workflow, decisive results, date,
runtime context, and what was not exercised. Keep provider-recovery evidence
separate from consumer-safety evidence.
