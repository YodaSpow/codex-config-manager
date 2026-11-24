# Doc 21 — Architecture — Managed Publication Repository Isolation

**Status:** Implemented and live-validated on 24 November 2026

**Owner:** Mac Studio publisher lane

**Related contracts:** [Doc 5](05-implementation-discovery-deterministic-managed-state-publication-history.md), [Doc 10](10-implementation-architecture-and-operations.md), and [Doc 16](16-repository-agent-workflow-and-publication-guardrails.md)

## Current status

- ✅ The incident mechanism is established from the real Mac Studio checkout,
  publisher state, service logs and source.
- ✅ The selected repair isolates unattended publication from the ordinary
  development checkout without broadening the managed transaction.
- ✅ The full automated suite passes, including local-only history isolation,
  exact pending-recovery refusal and blocked-status coverage.
- ✅ The real LaunchAgent published Document Signposting 0.5 through the
  isolated clone as managed commit `dd2f5a2586133511fd5b2332bf89db08ab41cf40`.
- ✅ Unrelated development commit `9b933d1` remained local and is absent from
  the managed publication history.
- ✅ The implementation and documentation are delivered through a scoped normal
  development commit based on the published remote branch, separately from the
  earlier local-only development commit and from managed-state publication.

## Incident state

The ordinary development checkout is clean but contains one deliberately local
development commit:

```text
main...origin/main [ahead 1]
9b933d1 docs: add YODA registration routing receipt
```

The publisher observes the managed source as settled and eligible, then uses the
same checkout and stops at its independent Git gate:

```text
last_result='settled and eligible'
pending_publication=None
ERROR: repository is ahead or diverged without a recognized pending publication
```

The safety gate is correct for a publication checkout: unmanaged local history
must never be included in an unattended managed commit. The architectural fault
is sharing that checkout with a development lane that is expressly allowed to
remain local. Eligibility is also only source timing; it is not actual
publication readiness or outcome.

## Selected architecture

The existing project checkout remains the **development and runtime-code
checkout**. It continues to own:

- source code, tests and canonical project documentation;
- the repository-owned Python environment and console commands;
- the ignored local configuration;
- LaunchAgent templates and operator commands.

The publisher receives a separate **managed-publication repository** at this
deterministic private path:

```text
<runtime_state_root>/publication-repository
```

That repository is a normal single-branch clone of the configured remote and
branch. It owns only the unattended publisher's Git worktree and index. The
publisher creates it when absent, validates its configured remote identity and
branch on every publication attempt, safely fast-forwards it when behind, and
refuses dirty, ahead or diverged state except through the existing exact pending
publication recovery.

The private candidate remains temporary. After candidate validation, all
`latest/`, `upload-ready/`, bounded README, staging, commit, retry and push work
occurs in the managed-publication repository. The development checkout is never
staged, committed, pushed, stashed, reset or otherwise mutated by this lane.

```text
live ~/.codex managed source
        ↓ settlement and private candidate validation
publisher-owned publication repository
        ↓ exact managed projection and allowlisted staging
managed-state commit and normal push
        ↓
origin/main

ordinary development checkout
        remains independent and may contain local-only history
```

## Safety and recovery contract

- Clone bootstrap uses the configured Git repository identity and branch; it
  does not infer a destination or remote.
- The publication repository must be a real, non-symlink directory below the
  configured runtime-state root and must not overlap the live Codex root or the
  development checkout.
- Existing exact-path staging, managed component derivation, deterministic
  commit messages and forbidden-path rejection remain unchanged in meaning.
- A missing publication repository may be bootstrapped only when no pending
  publication receipt exists. A pending receipt is bound to its original Git
  base, tree and possible commit; silently recreating its repository could lose
  the recoverable transaction and is therefore refused.
- Once a transaction starts in the isolated repository, the existing pending
  publication receipt continues to bind its base, tree, commit and push retry.
- Remote overlap, dirty isolated state, unknown local history or a mismatched
  repository identity remains a hard stop. No force, stash, reset or unrelated
  staging route is introduced.
- The local-only development commit is neither a publication dependency nor
  managed content. The unattended publisher must not push it.

## Status and failure contract

Source settlement and scheduling state remain distinct from Git publication
state. When a settled attempt fails at clone, Git, projection, commit or push,
the publisher must atomically record a safe operator-facing blocked result in
the existing state receipt before returning the error:

```text
publication_status: blocked
last_result: publication blocked: <safe reason>
blocked_reason: <safe reason>
```

The read-only status command must expose that result and both repository paths,
so an operator can distinguish the development checkout from the actual
publication checkout. A later successful observation or publication replaces
the blocked status with the new proven outcome. Launchd stderr and rotating
project logs remain the detailed diagnostic surfaces; this repair adds no
external notification service.

## Validation and completion gates

Implementation is complete only when all of the following are proved:

1. Configuration and status deterministically expose separate development and
   publication repository paths without adding a new operator setting.
2. An ordinary development checkout that is locally ahead does not block an
   isolated managed publication.
3. The local-only development commit is absent from the remote publication
   history and the development checkout is not mutated.
4. Exact managed allowlisting, dirty-state refusal and pending-publication retry
   tests continue to pass.
5. A failing eligible attempt records `publication_status: blocked` and its safe
   reason rather than leaving `settled and eligible` as the latest state.
6. The full established test suite passes.
7. The real Mac Studio publisher route produces and pushes the expected managed
   state; the installed Document Signposting 0.5 package is then present in
   canonical `latest/` and its deterministic distribution ZIP with exact
   content evidence.
8. Local `HEAD`, its tracking ref and the remote branch are reported separately
   after publication; success is not inferred from eligibility or a detached
   network probe.

## Cross-project publication evidence contract

Another authorised project may treat a managed skill as published only when
Codex Config Manager can provide all of these facts:

- the successful managed publication commit SHA;
- normal push success through the authorised publisher runtime;
- the remote branch resolving to that SHA;
- the expected skill files in that commit's `latest/skills/<skill-name>/` tree;
- the corresponding deterministic `upload-ready/skills/<skill-name>.zip` in
  the same commit;
- any required package digest or file-digest comparison against the installed
  source.

Installation, settlement, eligibility, local projection and a locally created
commit are insufficient individually and must not be described as GitHub
publication.

## Implementation and live evidence

The implementation derives the publication repository path without adding a
new operator setting. Publisher Git helpers, projection roots, pending retry and
status now use that isolated repository; the LaunchAgent executable and
environment remain rooted in the development checkout. A failed eligible run
records `publication_status`, `blocked_reason`, `blocked_at` and a blocked
`last_result` before the CLI returns its existing error.

The complete automated suite passed after the repair:

```text
104 passed in 4.22s
```

The live publisher status then reported a clean aligned publication repository:

```text
publication repository HEAD: dd2f5a2586133511fd5b2332bf89db08ab41cf40
publication repository origin/main: dd2f5a2586133511fd5b2332bf89db08ab41cf40
dirty: false
ahead: 0
behind: 0
publication_status: current
blocked_reason: null
```

The authorised Git remote directly resolved `refs/heads/main` to the same SHA:

```text
dd2f5a2586133511fd5b2332bf89db08ab41cf40  refs/heads/main
```

That commit contains only the bounded managed projection for Document
Signposting plus the generated README entry:

```text
README.md
latest/skills/document-signposting/SKILL.md
latest/skills/document-signposting/agents/openai.yaml
latest/skills/document-signposting/references/what-good-looks-like.md
upload-ready/skills/document-signposting.zip
```

The three canonical published files and the same three ZIP members match the
installed package byte-for-byte. Their SHA-256 values are:

```text
SKILL.md
20ab2d69df1a5dfb4c7d0daa73dcfa9547db0ded378f62bdcb9940593f8eb832

agents/openai.yaml
48f77caf5627462c2b347f4d4d06617bfbda13a3956245c8d2d8e58f5479ea76

references/what-good-looks-like.md
380178b0e9aae561aa8b94b23c2d87a375eab6bfd933e529507f34e5247100d5
```

The sorted compact manifest of relative path, SHA-256 and four-digit mode
reproduced the approved package identity:

```text
b5291b507f01227850beb6f734440004e6227d7b6d5742d7ed4646fe2ba4e9b8
```

The package contains exactly three regular files, 14,634 bytes, all mode
`0644`. No installed global-skill file was changed by this repair.
