# Consumer adoption workflow

Use this reference when mapping, implementing, or reviewing a consuming
repository. Adapt its surfaces to the project; do not create a parallel runtime
or configuration system merely to match the headings.

## 0. Classify each capability edge

Classify the specific operation at each storage boundary before applying the
mounted-capability proof. Repository, host, process, and "server" labels do not
decide the role.

- Apply this skill when the operation reads from or mutates through a mounted
  target supplied across that edge.
- Do not apply it to provider operations that create, supply, mount, unmount,
  repair, protect, or administer the capability.
- Treat a layered component independently at each edge: it may consume an
  upstream mounted target while providing a different mounted capability
  downstream.
- If the component talks directly to a provider protocol, define that
  upstream capability contract separately; do not disguise it as mounted-target
  consumption.

For every consumer edge, record its own identity, adapter, authority boundary,
readiness evidence, and one active route. A downstream consumer proves the
capability promised at its immediate edge and must not reach through a provider
layer to administer upstream storage.

Keep the two proof layers distinct throughout adoption:

```text
mounted identity = exact target + provider kind + ordered stable identity fields
readiness = mounted identity matches + bounded, read-only responsiveness probe passes
```

Observe mounted identity through an authoritative operating-system or provider
surface. Fingerprint only that stable identity. Prove responsiveness freshly
and boundedly at the relevant admission and just-in-time mutation boundaries;
do not fold transient probe state into the identity fingerprint.

## 1. Build the coverage map

Trace from every intake route to every possible filesystem side effect.

| Surface | Questions to resolve |
|---|---|
| Edge role | For this operation, is the component consuming a mounted target, providing/administering a capability, or using a direct protocol? |
| Admission | Which webhooks, API actions, pollers, schedulers, queues, CLIs, or direct worker calls can create storage-dependent work? |
| First mutation | What is the earliest `mkdir`, open-for-write, subprocess output, copy, move, replace, or unlink? |
| Later mutation | Which output, backup, finalisation, partial-cleanup, stale-cleanup, and failure-cleanup paths mutate independently? |
| Destructive batch | Which tools collect targets before deleting or replacing them? |
| Success effects | Which comments, status changes, resolutions, refreshes, or notifications would falsely imply completion while storage is held? |
| Recovery | Which existing bounded release shape already owns held work: operator control, or an established controller using the ordinary scheduler and concurrency contract? |

Search code and tests for filesystem APIs, shell deletion tools, subprocess
output paths, storage-root references, queue creation, worker launch, and
success finalisation. Do not assume a central worker is the only mutation
surface.

## 2. Capture one project-owned contract

Record the smallest contract the project needs in its established
configuration and canonical documentation:

```yaml
storage:
  active_route:
    use: "primary"
  routes:
    primary:
      enabled: true
      target: "<project-declared-exact-target>"
      mounted_capability:
        required: true
        provider: "<provider-kind>"
        identity:
          <stable-field>: "<expected-value>"
        probe_timeout_seconds: <bounded-timeout>
```

This shape is illustrative. Preserve the repository's real schema. Declare
each identity value once, keep secret values in the project's approved secret
surface, and align any committed example configuration without real secrets.

The contract should answer:

- Which specific consumer edge and operation does this contract govern?
- What exact target does this consumer use?
- What stable facts distinguish the expected mounted capability from an
  ordinary directory and from other mounts?
- Which adapter can observe those facts authoritatively on this platform?
- What bounded probe establishes responsiveness without mutation?
- What reason codes and operator state does the project expose?
- Which already-established project policy decides when eligible held work is
  released?
- Which single route is active, and how do wrong-provider or undeclared
  parallel routes fail closed?

Configuration validation proves declaration shape. It must not require the
live capability merely to construct or start project behaviour that is
independent of that consumer edge.

Do not transfer identity semantics from one provider to another. For a newly
selected provider, require its current project-owned contract to establish
stable identity, an authoritative observation route, and bounded
responsiveness evidence. Until all three are proven, classify the adapter as
`ADAPTER_UNPROVEN` and hold only the work that depends on that consumer edge.

## 3. Define structured readiness

Use a project-native type or mapping with fields equivalent to:

```text
component
route
target
provider
expected_identity
observed_identity
ready
state
failure_code
message
checked_at
probe_timeout_seconds
fingerprint
```

Keep failure codes stable enough for tests and hold classification. Suggested
semantic classes are `CAPABILITY_ABSENT`, `PROVIDER_MISMATCH`,
`IDENTITY_MISMATCH`, `CAPABILITY_UNRESPONSIVE`, `OBSERVATION_FAILED`, and
`IDENTITY_CHANGED`. Projects may use their established names.

The fingerprint should cover the normalized exact target, provider kind, and
ordered stable identity fields whose change would invalidate admission. It is
evidence for comparison, not a secret or a substitute for fresh observation.
Do not include probe success, latency, timestamps, or other transient
responsiveness state in it.

## 4. Place gates at real boundaries

Admission ordering:

```text
normalize request
  → refresh storage readiness
    → invalid: truthful bounded not-ready/held outcome, no dependent execution
    → valid: existing project policy and orchestration
      → defensive preflight at the first storage-dependent entrypoint
```

Mutation ordering:

```text
plan paths and validate lexical scope
  → refresh and compare mounted identity
    → invalid/changed: structured denial, no mutation
    → valid: first mutation
```

Cleanup ordering:

```text
observe identity A
  → collect scoped targets
  → observe identity B immediately before apply
    → A != B or B invalid: discard entire set
    → same valid identity: apply existing guarded deletion
```

Do not cache readiness across a mutation boundary merely because a UI snapshot
is still fresh. A cache may reduce operator-status probes, but mutation must
make the freshness decision required by the risk.

## 5. Preserve truthful outcomes

While held, distinguish "accepted for later consideration" from "completed."
Do not create a failed worker merely to rediscover an already-known outage.
Do not post success, resolve upstream work, refresh downstream state as
successful, or silently route elsewhere.

Where an independent control or operator surface exists, keep it available and
show the truthful not-ready or held state there. Otherwise return or persist a
bounded truthful outcome through the project's established call, task, or
record flow. Do not require or invent a server, dashboard, control plane,
queue, or long-running process to expose readiness.

When readiness recovers, update status and renew eligibility; do not let the
storage check choose release policy. Preserve the project's already-established
bounded shape:

- operator-controlled release through its existing action or approval; or
- controller-driven release through its established controller, ordinary
  scheduler, and concurrency contract.

For either shape, re-run admission proof before worker or job creation and the
just-in-time proof before mutation. Reuse existing compare-and-set transitions,
idempotency keys, or equivalent controls. Do not add a storage-specific queue,
retry engine, concurrency rule, release burst, or bypass of ordinary project
policy. A recovered mount makes held work eligible for project-owned
reconsideration; it does not make the entire backlog safe to burst-run.

## 6. Review the separation of responsibility

Protection, permissions, residue handling, recovery, and related provider-side
responsibilities remain with the project or authority that already owns them
under the capability's established contract. This workflow neither assigns nor
transfers that ownership, grants no authority to perform those operations, and
does not let external protection replace consumer admission or mutation gates.

Reject an adoption if the consumer change would:

- apply mounted-target checks to a provider-only capability operation or a
  direct provider-protocol client;
- reach through a downstream provider boundary to administer upstream storage;
- make direct and layered provider routes implicit parallel active routes to
  the same physical data;
- call an external capability owner to repair or recover during ordinary
  admission;
- hide a provider failure behind an undeclared alternate protocol, route, or
  local storage;
- perform or reassign protection, permissions, residue handling, recovery, or
  another provider-side responsibility without authority under its established
  capability contract;
- make a provider daemon or another repository a runtime dependency without a
  separately accepted project contract; or
- claim absolute atomicity against forced unmount during an already executing
  filesystem syscall.

The safety target is a bounded fail-closed decision before admission and at
each material mutation boundary. Stronger operating-system lease semantics are
a separate design problem when a project genuinely requires them.
