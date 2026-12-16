---
name: mounted-storage-consumer-safety
description: Make operations that consume mounted storage identify the immediate provider, import its established identity contract, prove the configured mounted capability before admitting dependent work, and revalidate it before mutation or destructive cleanup. Apply per capability edge only when the operation reads from or mutates through a mounted target supplied across that boundary. Do not use for provider-only capability administration, direct provider-protocol clients, mount operations, provider repair, or storage-specific orchestration.
---

# Mounted Storage Consumer Safety

**Version:** 1.7 · **Updated:** 16 December 2026

Protect a storage consumer from treating a pathname as proof that its expected
mounted capability is present. Identify the immediate provider, import its
established identity contract into the consumer declaration, prove the
capability before dependent work is admitted, and prove it again immediately
before mutation. Keep provider recovery and consumer safety separate.

## 🧭 Classify the capability edge first

> **Scope in one sentence:** This skill governs consumer operations that read from or mutate through a mounted capability. It does not govern provider operations that create, export, mount, repair, protect, or administer that capability—even when both roles exist in the same project.

Provider operations commonly live in storage services, mount managers, and layered filesystems, but project names and “server” labels do not determine scope.

Classify the role for the specific storage edge and operation, not by
repository name, host, process name, or whether a component is called a
server. Apply this skill only when the operation depends on reading from or
mutating through a mounted target supplied across that boundary. Do not apply
it to provider operations that create, supply, mount, unmount, repair,
protect, or administer that capability.

A layered filesystem may be a consumer at its upstream edge and a provider at
its downstream edge. Give each edge its own declared identity, provider
adapter, authority boundary, readiness evidence, and active route. Apply this
skill independently to each consumer edge; it grants no authority to cross a
provider boundary to administer an upstream or downstream capability.

| Operation at this edge | Decision |
|---|---|
| A pure provider service creates or administers its capability | Provider-only; this skill does not apply. |
| A layered provider reads through an upstream mounted target | Consumer upstream; this skill may apply to that mounted edge. |
| The same component provides a different mounted capability downstream | Provider downstream; its consumers prove the immediate capability they were promised and do not administer the upstream provider. |
| A layered component talks directly to a provider protocol | Not a mounted-target consumer at that edge; define the appropriate upstream capability contract separately. |

For one consumer edge, declare exactly one active target, provider, and
identity contract. Direct and layered provider routes must not become implicit
parallel routes to the same physical data. A wrong provider or undeclared
parallel route fails closed.

## 📜 Resolve the provider contract first

Immediately after classifying a consumer edge, identify the provider that
supplies the mounted capability at that edge. Locate and read its current
authoritative identity contract before treating any consumer configuration gap
as an unknown capability.

Import the provider contract's proven provider kind, ordered stable identity
fields, authoritative observation route, and bounded responsiveness evidence
into the consumer's declaration and adapter design. Do not ask the operator to
rediscover or restate provider facts already established by authoritative
evidence. A missing consumer declaration is not an unknown provider identity.

If a consumer draft conflicts with the authoritative provider contract,
surface the consumer draft for correction; it does not override the provider
facts. Use `ADAPTER_UNPROVEN` only when the provider contract is absent,
incomplete, conflicting within itself, stale, or genuinely insufficient to
establish the required adapter evidence. Importing the contract grants no
authority to modify or administer the provider.

## 🔎 Concrete example — exact NFS identity

A consuming project might declare:

```yaml
expected_mount:
  target: "/mounts/example-media"
  provider: "nfs"
  identity:
    source: "192.0.2.10:/Volumes/example-media"
  responsiveness_timeout_seconds: 2
```

The authoritative mount record must resolve to the complete identity:

```text
192.0.2.10:/Volumes/example-media
    mounted on /mounts/example-media
    as nfs

Identity matches + bounded probe passes = READY
```

These all fail closed:

```text
/mounts/example-media exists, but has no exact mount record
→ NOT READY

192.0.2.10:/Volumes mounted on /mounts/example-media
→ NOT READY: wrong source identity

192.0.2.10:/Volumes/example-media mounted on another target
→ NOT READY: wrong target

Correct identity, but the bounded read-only probe times out
→ NOT READY: unresponsive
```

The authoritative identity comparison detects a missing or wrong export path.
The bounded probe separately proves that the correctly identified mount is
responsive. The probe does not discover a missing export suffix; the identity
match does.

> This NFS example illustrates the method; it is not the universal identity shape. Other mount providers supply their own authoritative stable identity fields and bounded responsiveness evidence, then use the same mounted-capability check.

## ✅ The mounted-capability check

At admission and immediately before mutation:

1. **Observe** the exact target through the authoritative operating-system or provider surface.
2. **Match** its provider kind and stable identity fields to the project’s declared identity.
3. **Probe** it with a bounded, read-only responsiveness check.
4. **Continue only if both pass**; otherwise fail closed.

> Path existence, readability, path translation, or an ancestor mount never passes this check.

## 🛡️ Invariant

> A configured path is usable only when a trustworthy provider adapter proves
> that the exact target is backed by the expected, responsive mounted
> capability.

`exists()`, `is_dir()`, lexical allowlisting, successful path translation, and
an ancestor mount are not mounted-capability proof. An exposed ordinary backing
directory at the expected target must fail closed.

---

## ⚖️ Authority and ownership

Work within the consuming repository's current mode and authority. This skill
does not itself authorise code changes, live outage tests, service reloads,
storage operations, cleanup, or retry release.

The consumer repository owns:

- its consumer declaration, provider-adapter implementation and selection;
- admission, mutation, deletion, and cleanup integration points;
- hold semantics, operator status, established release/recovery policy, and
  evidence.

The immediate provider's authoritative contract owns the provider facts and
semantics the consumer imports: provider kind, ordered stable identity fields,
authoritative observation route, and bounded responsiveness evidence. The
consumer does not rediscover those facts or let an incomplete local draft
override them. Importing them is formation evidence, not a runtime dependency
on provider tooling.

Protection, permissions, residue handling, recovery, and other provider-side
responsibilities remain with whichever project or authority already owns them
under the capability's established contract. This skill neither assigns nor
transfers those responsibilities and grants no authority to perform them.
Consumer-side proof must never rely on external protection as a substitute for
admission and mutation gates or call an external owner as a hidden fallback.

## 🧾 Establish the consumer contract

Before changing code, inventory every path by which storage-dependent work can
be admitted and every filesystem mutation or deletion it can reach. Include
workers, jobs, request handlers, scheduled work, subprocess outputs, temporary
files, backup-before-overwrite, moves, replacements, partial-file cleanup, and
operator cleanup tools.

After resolving the immediate provider and reading its authoritative contract,
locate or create the project's single consumer declaration. Do not scatter
target, provider, or stable identity values across call sites. A missing
consumer declaration is a local formation gap, not evidence that the provider
identity is unknown. The contract should identify:

- the exact target used by this consumer;
- the provider kind and ordered stable identity fields imported from the
  provider contract;
- the provider contract's authoritative observation route and bounded,
  read-only responsiveness evidence, adapted to the consumer's platform and
  timeout;
- the selected adapter and its evidence authority; and
- which already-established bounded project mechanism holds and later
  reconsiders dependent work: operator-controlled release or the project's
  ordinary controller under its scheduler and concurrency contract.

Use the repository's established configuration surface. Preserve its existing
path translation and semantic references; do not add an alternate protocol,
a second mount, or another route unless the project separately declares that
as intended behaviour.

Read [Consumer adoption workflow](references/consumer-adoption-workflow.md)
when mapping or implementing a repository.

## 🔌 Select a trustworthy identity adapter

Use the already-resolved provider contract to select or define an adapter that
observes the operating system or provider through its authoritative, read-only
route. Do not infer `ADAPTER_UNPROVEN` merely because the consumer declaration
is absent or incomplete; import proven provider facts first and repair the
consumer declaration.

The adapter must distinguish:

- no mounted capability at the exact target;
- the wrong provider kind;
- the right provider with mismatched ordered stable identity fields;
- an unresponsive or unreadable mounted capability; and
- a capability whose identity changed after earlier admission.

Return a structured result with expected and safely observed identity,
`ready`/`not_ready`, a stable reason code, check time, and a fingerprint derived
only from normalized stable identity fields. Track the fresh bounded probe
result separately. Fail closed when observation, parsing, or the bounded probe
fails.

Read [Provider identity adapters](references/provider-identity-adapters.md)
for the adapter contract and the evidence gate for selected providers. Do not
assume one provider's identity semantics apply to another. Classify an adapter
as `ADAPTER_UNPROVEN` only when the selected provider's current authoritative
contract is absent, incomplete, conflicting, stale, or genuinely insufficient
to establish its stable identity, authoritative observation route, and bounded
responsiveness evidence.

---

## 🚧 Install both safety gates

### 🚪 Admission gate

Refresh readiness before starting a worker, job, success side effect, or other
storage-dependent execution. Apply the same result to every intake route. A
direct storage-dependent entrypoint still needs a defensive preflight.

When not ready:

- hold or deny the work before storage-dependent execution begins;
- where an independent control or operator surface exists, keep it available
  and expose one concise truthful not-ready reason there;
- otherwise return or persist the project's truthful bounded not-ready or held
  outcome through its established architecture;
- do not require a new server, dashboard, control plane, queue, or long-running
  process; and
- avoid repeated failure rows, comments, notifications, or retry storms for an
  unchanged outage.

### ✍️ Just-in-time mutation gate

Re-observe readiness immediately before the first filesystem mutation and
before each later independently destructive boundary. Where admission and
mutation are separated in time, compare the fresh identity with the admitted
fingerprint or equivalent normalized identity.

For cleanup batches:

1. prove readiness before collecting targets;
2. collect and scope the target set without mutation;
3. re-observe identity immediately before apply; and
4. invalidate the entire collected set if identity is absent, invalid,
   unresponsive, or changed.

Do not partially apply a target set after its storage identity becomes
untrustworthy. Continue ordinary path containment, extension/name guards,
backup rules, and dry-run behaviour; mount identity complements rather than
replaces them.

## 🔄 Hold and recover without inventing orchestration

Report ready, not-ready, reason, last check, and recovered state through the
project's established architecture. Where an independent control or operator
surface exists, use it and keep it available; otherwise return or persist the
truthful bounded outcome through the project's existing call, task, or record
flow. Do not create a server, dashboard, control plane, queue, or long-running
process merely to expose storage readiness. Keep messages concise and
actionable without exposing sensitive provider data unnecessarily.

Storage recovery renews eligibility; it does not itself release work, and this
skill does not choose the consuming project's release policy. Preserve whichever
bounded shape the project already established:

- **Operator-controlled release:** the project's existing operator action
  selects or authorises held work.
- **Controller-driven release:** the project's established controller
  reconsiders held work through its ordinary scheduler and concurrency
  contract.

In either shape, refresh admission proof before worker or job creation and
refresh the just-in-time proof immediately before mutation. Do not introduce a
storage-specific queue, retry engine, concurrency rule, release burst, or
bypass of ordinary project policy merely because the mount recovered.

## 🧪 Prove the correction offline first

Make observations and responsiveness probes injectable. Deterministic tests
must cover at least:

- provider-only and direct-protocol operations remaining outside this skill;
- immediate-provider identification and authoritative-contract import before
  consumer declaration or adapter classification;
- established provider facts being reused without an operator rediscovery
  question;
- a missing consumer declaration being repaired from sufficient provider
  evidence rather than classified as `ADAPTER_UNPROVEN`;
- a conflicting consumer draft being displaced for correction by the
  authoritative provider contract;
- layered upstream consumer and downstream provider roles staying separate;
- downstream consumers proving only their promised immediate capability;
- wrong-provider and undeclared parallel routes failing closed;
- exact identity and bounded responsiveness pass;
- absent capability while a provider deliberately preserves an empty,
  protected target pathname: adapter proven, probe not reached,
  `CAPABILITY_ABSENT`, dependent work held, and no operator identity question;
- missing target, wrong provider/type, wrong identity, observation failure,
  read failure, and timeout;
- identity change between admission and mutation;
- invalidation after cleanup target collection;
- all admission routes holding before worker or job creation;
- no mutation, success side effect, fallback, or retry storm while held;
- recovery renewing eligibility without selecting release policy;
- both established release shapes re-running admission and just-in-time proof
  before work proceeds;
- no storage-specific queue, retry engine, concurrency rule, release burst, or
  ordinary-policy bypass; and
- unchanged healthy path translation and ordinary workflow behaviour.

Use injected observations and side-effect spies before considering a live
reload or outage ceremony. Assert that mutation callbacks and subprocess
launches were never reached in failure cases. Run the focused tests, then the
repository's established complete suite.

Read [Validation and representative scenarios](references/validation-and-representative-scenarios.md)
and adapt the machine-readable
[`validation-scenarios.json`](references/validation-scenarios.json) to the
consumer's own test harness. The fixture is a decision oracle, not executable
mount-management code.

---

## 📦 Evidence and handoff

Record separately:

- the immediate provider and authoritative contract imported into the
  consumer declaration;
- the declared identity and adapter authority;
- offline deterministic proof and its limits;
- authorised live runtime or operator-workflow proof, if performed; and
- any provider-recovery or outage work still gated elsewhere.

Do not turn saved configuration or passing unit tests into a live claim. Do
not require a deliberate outage when deterministic injection establishes the
failure paths and the operator has not separately authorised live disruption.

Stop at consumer safety. Do not mount or unmount storage, purge residue, change
permissions, modify provider tooling, or install this skill without separate
authority.
