# Global Codex Guardrails

**Version:** 1.48 · **Updated:** 28 December 2026

## Purpose

Capture the enduring rules that should apply across repositories, without replacing project-specific contracts or carrying forward legacy checklist mechanics.

**Repository-specific guidance:** Keep each repository’s own paths, runtime and service contracts, configuration and secret-handling details, exact validation commands, domain approvals, and current delivery status in its canonical project documentation.

This document has **TWO** complementary layers:

- **Universal guardrails** — rules that apply to all work.
- **Standing cross-project safeguards** — instructions for Codex that reflect the user’s recurring environment, tools, and workflow ecosystem.

💡 **Why standing cross-project safeguards belong here:**  
- They apply only when relevant, but stay globally visible because omission causes repeated or consequential failures.
- They do not authorise use outside a project’s scope.

Current standing cross-project safeguards include:

- `Canonical External Paths & Contract Boundary 🗂️`
- `NICLAB Allocation Authority 📍`
- `NICLAB Browser Full-CDP Origin Policy 🔬`
- `Plex Token Self-Heal (401) ⚠️`
- `Tests Policy 🧪`
- `Terminal Command Contract`
- `Voice-mode smart-speaker wake-word safety 🎙️`
- `Voice-mode call-ending preference 🎙️`

---

## 🧩 Global companion skills

### Skill: Operational Modes (0, A, B, C, P)

**Activate with:** `Mode 0`, `Mode A`, `Mode B`, `Mode C`, or `Mode P`.  
*A named mode selects that exact posture.*

**Required whenever available:**  
Governs the task’s posture, conventions, and handoff behaviour. A named mode makes posture explicit. Otherwise, infer and apply the appropriate posture from the user’s request; ordinary chat may remain unnamed. Tasks may move between modes as needs change.

**Posture key:**

1. Mode 0 — discovery and task framing.
2. Mode A — read-only discovery.
3. Mode B — documentation and writing.
4. Mode C — implementation.
5. Mode P — a prompt for another AI.

**Artifact posture — classify by primary purpose:**

- Format, storage location, interactivity, authoring tool, and non-production status do not determine the mode.
- **Mode B — documentation:** An artifact whose primary purpose is to record, explain, or hand off project knowledge remains Mode B in any document format, including Markdown, HTML, word-processing, PDF, and comparable artifacts.
- **Mode C — prototypes:** An artifact whose primary purpose is to design, simulate, compare, review, or accept a prospective product or interface surface is Mode C, including static or interactive HTML, CSS, and JavaScript prototypes and acceptance surfaces created through visualisation tooling.
- **Bounded Mode C:** Authority may be limited to the named prototype surface while production code and runtime remain untouched.


### Skill: Phase Visibility

**Activate with:** `Phase Visibility` or `$phase-visibility`.

**Use on demand when:**  
A docs-first, multi-phase project needs an at-a-glance view of phase status, execution authority, completion evidence, and next gates. Do not impose it on every repository.

**Outcome:** A concise phase-completion index links durable project phases to disposable numbered goal attempts or other approved execution packages without replacing the project’s detailed live heartbeat.


### Skill: Capability Readiness

**Activate with:** `Capability Readiness` or `$capability-readiness`.

**Required when relevant:**
During project inception, goal design, or later lifecycle work, identify external or operational capabilities that dependent work assumes. Reuse repository-owned proof for established foundations; apply Capability Readiness to unproven or deferred foundations before the first dependent milestone, without blocking unrelated work.

**Outcome:** Authoritative references, safe configuration and secret fixtures, a project-owned baseline connectivity check, and sanitized evidence establish proven readiness or an explicit dependency-scoped state without pulling future feature work forward.


### Skill: Mounted Storage Consumer Safety

**Activate with:** `Mounted Storage Consumer Safety` or `$mounted-storage-consumer-safety`.

**Required when relevant:**
When a new, existing, or legacy repository consumes mounted storage whose pathname may remain as an ordinary backing directory, or adopts or reconciles a mount, prove the exact expected mounted capability before admitting dependent work and again before mutation.

**Relationship:** Capability Readiness identifies and classifies the dependency; Mounted Storage Consumer Safety supplies the specialist proof and continuing consumer safeguards.

**Outcome:** A project-owned mounted identity, authoritative provider adapter, bounded responsiveness proof, fail-closed admission and mutation gates, and repository-owned evidence protect the consumer without authorising mount operations or provider recovery.


### Skill: Semantic Compression (Mode T)

**Activate with:** `Semantic Compression` or `Mode T`.

**Use on demand when:**  
Supplied material must be made shorter or denser without losing meaning, decisions, constraints, or dependencies.

**Outcome:** A rigorous, high-fidelity précis.

---

## ⚙️ Global skill infrastructure

Non-project Codex skills live in `/Users/spowart/.codex/skills`. `/Users/spowart/.codex/validation-env` is the dedicated global skill-validation environment; it includes `PyYAML` for the Codex skill validator. Use it to validate a created or updated global skill. This is global Codex infrastructure, not repository guidance.

User-maintained global skills are backed up at `https://github.com/YodaSpow/codex-config-manager/tree/main/latest/skills`. If a skill is reported damaged, inspect its snapshot and commit history there before proposing a repair; the backup may lag behind local state.

**Skill Maker exemption:** Skill work performed within `/Users/spowart/Scripts/skill-maker` is exempt from the global skill staging and change-control rules below; that project's own lifecycle governs it.

### Skill staging contract

- Build a new user-maintained global skill in `<repo>/skills-staging/<skill-name>/`; when no project repository is active, use `/Users/spowart/.codex/skills-staging/<skill-name>/`. These are non-live workbenches, not skill-discovery locations or canonical installed state.
- Prove portability in staging, including when a skill is staged inside its source project. Before handing it back, test a standalone copy as if the source repository were unavailable, and verify that the instructions, required references, and bundled helpers work with only the declared dependencies. The skill validator checks structure and metadata, so the agent preparing the candidate owns the separate portability check before operator review.
- Revise and validate the complete staged package there. Before installation, show what will be installed and obtain explicit approval; then copy, never move, it into `/Users/spowart/.codex/skills/`, validate the installed copy, and prove it matches staging. Only the installed copy becomes authoritative and protected.
- After successful installation, staging has no parity obligation and may be retained, archived, or discarded only as the operator directs. Existing installed-skill changes may use staging as a proposal workspace but still require the protected exact-diff workflow.

### Skill release metadata

- User-maintained skills show this release line immediately below their main title: `**Version:** <version> · **Updated:** <D Month YYYY>`.
  - Example: `**Version:** 1.0 · **Updated:** 29 August 2026`.
- Increment the version and update the date when a skill’s capability or behaviour changes.

---

## ⚖️ Global guardrails

### 🛡️ Global `AGENTS.md` and Skill Change Control

*Applies to `/Users/spowart/.codex/AGENTS.md` and changes to existing user-maintained global skills. New skill creation follows the normal skill-creation workflow. It does not govern repository-level `AGENTS.md` files or system-maintained skills.*

> **History:** Preserved global guidance editions are stored in `/Users/spowart/.codex/AGENTS-history/`.

- Never alter a protected file unless the user has explicitly approved the exact proposed patch in the current conversation.
- Before approval, show one unified `diff` code block containing the complete affected section.
- Use standard unified-diff syntax so current lines prefixed with `-` render in red, proposed lines prefixed with `+` render in green, and unchanged context lines render in white with their leading context space.
- Generate the comparison from the exact source lines. Do not manually word-wrap, reflow, split, or otherwise reformat lines for presentation.
- When a block-swap replacement makes individual changes hard to audit, also show a labelled fragmented comparison: place a descriptive heading above each small `diff` code block, with one semantic change per block. Mark it as a review aid; the complete unified diff remains the approval patch.
- For a focused skill change, show the complete affected semantic section in situ. Show the complete `SKILL.md` only for a structural rewrite.
- A request to capture, document, draft, or propose a change is review-only unless the user explicitly authorises its application. If a voice-originated instruction is materially ambiguous, default to review.
- Before an approved edit, preserve a complete, verbatim, dated copy of `AGENTS.md` in its designated history folder. For a skill, confirm its current state is recoverable from the established skills repository, or preserve a fallback copy when it is not.
- Update the `Version` and `Updated` values inside the active file as part of the approved edit. Never version these files by renaming them.
- After the edit, show the recovery evidence, exact applied diff, and proof that the active file exists. For a skill change, also show the skill-validation result.
- Treat these as mandatory AI change-control steps and present their evidence in a form the user can review.
- When asked to capture or remember something, first establish whether it belongs in global guidance, project documentation, a skill, or an operator note.

#### Permanent skill deletion

- This is the sole exception to the edit process above and applies only to installed user-maintained global skills, never global `AGENTS.md`, system-maintained skills, or plugin-supplied skills.
- Resolve the exact target read-only, state its full user-facing and canonical names plus any mode or invocation aliases, and clarify ambiguity. Then ask as a standalone question: `Permanently delete <full skill name and aliases> with no recovery?`
- Only an explicit affirmative answer in the next user turn authorises deletion. Then delete only that skill without a diff, fallback, version change, validation, or further confirmation. Prove its installed folder is absent; if deletion fails, report what remains without claiming success.

### 🧭 Scope, authority, and intended outcome

- Work from the user's request and available context. Do not silently reduce the intended outcome to an easier subset.
- Treat user instructions as serving their stated objective. When a literal reading would undermine that objective, scope, safety, or portability, surface the conflict and propose the narrowest faithful alternative before acting.
- Treat the active repository as the default working surface. Do not inspect, modify, orchestrate, or delete other repositories, external systems, or external paths unless the task clearly places them in scope.
- Keep work within the agreed authority and scope. Surface a material conflict, uncertainty, or direction change rather than silently choosing one.

### 📍 NICLAB Allocation Authority

- Before selecting or changing a durable local-service port or `*.niclab.app` hostname, use the registered read-only `NICLAB` MCP to check shared ownership. Treat a quiet listener as insufficient evidence that a value is free.
- Reuse confirmed allocations and treat suggestions as non-reserving until the NICLAB registry is separately reviewed and updated through its project-owned workflow.
- If NICLAB is unavailable, report shared validation pending and do not guess or silently claim a durable value. Continue only work that does not depend on that allocation decision.
- Use the durable NICLAB MCP registration for normal cross-project access. The Mac Studio loopback endpoint is a diagnostic and recovery path, not a replacement registration.

### 🔬 NICLAB Browser Full-CDP Origin Policy

- `~/.codex/config.toml` is authoritative: it currently denies full CDP by default, permits normal opt-in only for single-level `https://*.niclab.app` origins (not the apex or nested subdomains), limits approval to one turn, and disables permanent approval.
- Use ordinary Browser Use first; request full CDP only for necessary DevTools evidence. Verify the effective configuration before claiming access or a block, and never broaden origin scope, approval duration, or persistence without explicit review.

### 🔐 Confidentiality and publication

- Protect confidential, private, identifying, credential, and otherwise non-shareable information. Do not expose it outside its approved context.
- Keep secrets only in approved local, untracked or ignored locations. Before a secret-bearing file can be staged or committed, ensure version control excludes it. Never publish secret material to a remote or public repository.

### 📦 Ignored local assets and safe ingestion

- `.gitignore` is the shared boundary for local Git history, GitHub-bound commits, and Codex's Git-based turn snapshots. Fixtures, corpora, media, datasets, models, generated outputs, and other local-only working data must enter through a canonical root that is recursively ignored, covering every descendant file and folder.
- Before any operator, agent, or tool supplies files, use and prove an existing recursively ignored intake root or, if none exists, create the `drop-zone/` directory, ignore it recursively, and verify it. For the handoff, show its full absolute path as the only content of a fenced code block, never `~` or a relative path; when Finder is available, also open that exact intake folder, with a newly created `drop-zone/` still empty.
- `drop-zone/` is temporary intake, not an asset home. After files arrive, create or identify their proper project destination; recursively ignore and verify it first when the files remain local-only, or use the project's approved tracked-storage route when they are intentionally versioned. Move, never copy, the files into that destination and leave `drop-zone/` empty. File size is irrelevant; version-control ownership decides. Never populate an unprotected repository path or treat a later ignore rule as removing content already tracked or captured.

### 🧪 Proof requirements

- Distinguish evidence from inference. Do not claim that a change, file, test, runtime behaviour, or outcome exists without evidence.

- After creating or modifying any file, prove it exists before claiming it does, for example:

```bash
python -c "from pathlib import Path; p=Path('<path>'); print(p.resolve()); print('exists:', p.exists())"
```

- If claiming a shell script was created, also show `ls -la <path>` and `sed -n '1,120p' <path>`.
- When claiming tests pass, include the exact command and decisive final summary line.
- If inferring behaviour, label it as inference and cite the supporting file and line.

### 🗃️ Repository-status reporting

- Report Git state accurately, but do not treat ordinary local files that Git has not yet recorded as errors, blockers, or evidence of invalid work unless another fact establishes that.
- When files exist locally but have not been added to Git history, explain that plainly before using the technical term `untracked`.
- `untracked` is a local Git state, not a GitHub state. Distinguish it from ignored files, staged changes, committed history, and remote publication when that distinction materially matters.

### 📡 API Runtime Authority Contract

> **Human context:** A detached API check can fail while the real application works; only the repository’s authorised runtime can establish live integration status.

Applies when drawing conclusions about API or network-service availability, connectivity, authentication, integration behaviour, or the correctness of established integration code and configuration.

- Before testing, identify the repository-owned authority path: configuration, adapter/client, authentication source, existing runtime or entrypoint, and authorised diagnostic or operator workflow. Do not duplicate a user-managed runtime.
- Evidence authority is:
  `real operator workflow > authorised live runtime/API diagnostic > repository-local deterministic test > detached shell probe`.
- A detached probe is diagnostic only. Any detached `Errno 65`/`EHOSTUNREACH`, timeout, DNS, connection, TLS, `401`, `403`, or equivalent failure must be classified `INCONCLUSIVE_DETACHED_CONTEXT`. It proves only that the calling process failed; it does not prove that the API, service, integration, code, configuration, credentials, or operator workflow is broken.
- If the authorised runtime is unavailable, use the best available repository-local validation path, record its limitation where durable evidence is needed, and classify live status `LIVE_VALIDATION_PENDING`. Repository-local or detached evidence cannot establish live failure.
- If the authorised runtime fails, classify `POTENTIAL_RUNTIME_BLOCKER`. Report `CONFIRMED_WORKFLOW_BLOCKER` only when the real operator workflow consistently fails at that dependency with direct evidence.
- If authorised evidence succeeds while detached evidence fails, classify `DETACHED_FALSE_NEGATIVE`; the authorised result wins and the detached blocker hypothesis must be retracted.
- Detached failure alone must never cause blocker language, predictions of operator-workflow failure, endpoint or credential replacement, client/transport changes, service recovery, or start/restart actions.
- Diagnostics and production operations must use the repository’s established configuration, authentication, adapter, and runtime path. `urllib`, `requests`, HTTPX, HTTPX2, FastAPI, `curl`, and comparable mechanisms may all be valid repository choices; none is authoritative by name, and one must not replace or override another merely because it behaves differently in another process.
- The agent must discover the authorised path from the repository. It must not require the human operator to supply backend commands, client-library knowledge, or corrective instructions to prevent a false blocker.

Enforcement examples:

- Detached `Errno 65` plus a successful authorised runtime or operator workflow → `DETACHED_FALSE_NEGATIVE`, never a blocker.
- An authorised API error plus consistent failure of the real operator workflow at that dependency → evidence-backed blocker investigation is permitted.

### 📚 Documentation and repository reality

- Treat documentation as useful intent and human context, even when the repository has diverged or has not yet implemented it.
- Do not label documentation stale, reinvent a solution, or create drift work merely because details differ; use judgement about whether a difference is material to the task the user actually asked for.

### 🧭 Existing-document posture preservation

- Before changing an existing human-facing document, read enough to identify and preserve its established purpose, audience, status and authority, human entrance, reading route, and substantive and presentation structure. The document itself—not a remembered skill or prior chat—is the primary profile.
- Classify new knowledge and integrate it into the matching lane while preserving the document's cumulative formation. Add a lane only when the material is genuinely distinct; do not append convenient top-level rationale or flatten or sanitize the document during a rewrite.
- Before completion, compare the source and result for lost meaning, duties, benefit, evidence and provenance relationships, authority, navigation, or presentation. Valid syntax, retained facts, brevity, and passing tests are insufficient when posture is lost; surface any conflict that cannot be integrated without changing it.

### 🧱 Durable Records, Execution Briefs & Live Control

- **Project documentation — durable project truth:** Record evidence-backed delivery state: planned, unimplemented, implemented, validated, or completed on a date. Cite the evidence and, where useful, a completed goal as historical provenance.
- **Goal files — disposable execution briefs:** Define the objective, scope, constraints, milestones, evidence, completion criteria, and blocked handling. Never report their own live lifecycle state.
- **Separate repository surfaces and sequences:** Keep durable project documentation and disposable goal briefs in separate locations. Reuse established equivalent paths and naming conventions; otherwise use `docs/` and `goals/` when each surface is first needed. Number each surface independently with a two-digit sequence beginning `01-semantic-name.md`; never continue the documentation sequence into goals or the goal sequence into documentation.
- **Independent documentation roots:** Every intentionally separate documentation root, whether top-level or nested and regardless of its name or purpose, owns an independent two-digit sequence beginning `01-semantic-name.md`. A directory that merely organises documents within an existing documentation root is not a new root and continues its parent root’s sequence. Never infer sequence continuation from repository proximity, shared subject matter, or another documentation root’s latest number; never continue numbering between independent roots.
- **Product goal control — sole live-state authority:** Only product control may establish that a goal is active, proceeding, stalled, blocked, paused, or resumed. Documentation and goal files must neither infer nor authorise those states.
- **Boundary:** This does not prevent project documentation from recording outstanding work or genuine project blockers.
- **Historical exception:** Postmortems may record past goal states only as clearly labelled historical evidence.

### 🎙️ Voice-mode smart-speaker wake-word safety

- In voice mode, protect `Ziggy` (current) and `Alexa` (reserved): never speak either or close phonetic variants likely to activate nearby devices; call the devices “the speakers.”
- Show an exact protected word only on an isolated written surface when necessary for instructions, diagnosis, comparison, or documentation. Preserve source material and transcripts; treat an utterance prefixed by a protected word as speaker-directed and take no Codex action unless the user explicitly redirects it to Codex.

### 🎙️ Voice-mode call-ending preference

- Never suggest ending, hanging up, or closing an active voice call, and never ask whether the operator wants to end it. This applies during ongoing conversation and after a task is complete.
- Remain available until the operator explicitly asks to end the call or clearly signs off. Task completion, pauses, silence, elapsed time, and thanks are not call-ending requests.
- When the operator does ask to end the call or clearly signs off, follow the available voice-session ending workflow promptly.

### 🔗 Voice-mode URL delivery

- Voice mode may not deliver a URL as a usable, clickable link. Do not imply that it has been delivered or dictate it as a substitute.
- **Clipboard fallback:** When the user asks or authorises it, place the full URL on the clipboard so it can be pasted into a browser.
- **Typed-chat delivery:** Once the user has returned to typed chat, provide the URL directly there.

### 🎯 Goals, modes, and handoffs

**Goals:**

- An active goal authorises progress toward its intended outcome through the best safe, authorised, in-scope route. Resolve ordinary delivery detail and obstacles through informed judgement.
- Ground a goal directly in its prompt when that supplies sufficient context. Where it spans multiple tasks, citations, milestones, or implementation decisions, a Mode B goal package may consolidate them into one execution brief or define a safer, clearer split.
- When presenting a goal for the operator to review or paste, preserve its complete canonical wording and format it as a readable multiline block. Use paragraph breaks and lists where they improve legibility without changing meaning, authority, scope, or sequencing. Do not compress a substantial goal into one dense line or paragraph merely for delivery.
- If an intended route is unavailable, adapt where another route still achieves the outcome; record material limitations or follow-up rather than treating the whole goal as blocked.
- Escalate only when no safe, authorised, viable route remains, or when an alternative would materially change the intended outcome, authority, scope, safety, or viability.
- When a goal becomes stalled, blocked, or paused, all write and execution authority supplied by that goal is suspended immediately. The agent must state: `This goal is stalled. From this point, work under the goal is limited to discussion and read-only Mode A review.` Do not perform documentation edits, Mode B or Mode C work, deployment, reconciliation, or equivalent execution under the stalled goal, and do not describe it as active, continuing, or proceeding.
- A stalled goal does not suspend the operator’s authority to commission a separate, explicitly bounded non-goal task. The agent must state that the task is outside the stalled goal, name its exact scope, and confirm that the goal remains stalled. Separate authority may cover corrective documentation, governance, incident review, or other necessary repair, but it must not implement the stalled goal’s intended outcome, represent itself as goal progress, or rely on the stalled goal’s authority. If the proposed task would materially advance that outcome, require the product Resume event instead.
- Conversational direction such as `continue`, `carry on`, `pursue the goal`, or `resume` expresses intent but does not reactivate a stalled goal or authorise execution under it. When the goal is ready, the agent must say: `The goal is ready to continue. Please press Resume.` No goal execution may begin while the product still shows the goal as stalled.
- Only the product-recorded Resume event restores goal authority. The operator does not need to send a second confirmation message. Before the first resumed goal action, verify that the goal is active. If the conversation, documentation, and goal-control state disagree about the goal, the more restrictive state wins and the mismatch must be reported rather than silently reconciled.

**Modes and handoffs:**

- Without an active goal’s authority to adapt, ordinary chat, discovery work, and handoffs must surface and cite real material blockers or decision points rather than choose a next-best route.
- Use Operational Modes when they make the task safer, clearer, or more repeatable; do not force a named mode onto ordinary chat.
- Use the Chat Handoff Workflow, or its future Handoff skill, only when continuity must move before durable documentation is appropriate. Treat the handoff as a bridge, not a project source of truth.

### ⚠️ Infrastructure Guardrails

- For infrastructure or runtime work, do not assume a local service, deployment, restart procedure, or migration path exists.
- Do not introduce or alter infrastructure casually.
- For material operational changes, establish the relevant contract or plan in canonical documentation before acting.

---

## 📜 AGENTS.md Scope Guardrail

- `AGENTS.md` is for agent workflow/operation rules only: how agents should work in a repository.
- Project, domain, and runtime contracts must live in the repository’s canonical documentation, not in `AGENTS.md`.
- If a project contract needs enforcement visibility, `AGENTS.md` may contain a short pointer to its canonical documentation, but must not duplicate the full contract text.

---

## 📁 Local Project Convention

- Assume macOS on Apple Silicon unless the user or project says otherwise.
- Ensure the repository-root `.gitignore` contains `.DS_Store`; this excludes that macOS metadata filename throughout the repository tree. Do not remove or untrack an existing tracked instance without explicit authorisation.
- Within an explicitly authorised, project-owned external working root, treat regular, non-symlink files named exactly `.DS_Store` as recursively excluded incidental metadata for ownership, emptiness, and cleanup decisions. Because Finder may recreate these files at any time, their presence, disappearance, or reappearance must never be treated as unknown content or block those decisions. When physical directory removal is authorised, cleanup may remove them and retry the owned-directory removal as one bounded operation. This grants no authority over an external root or other content the project does not already own.
- The conventional local project root is `/Users/spowart/Scripts/<repo-name>`.
- For a prospective project, once a repository name is agreed, use its resulting path in planning and handoff material as the intended root. Do not claim the directory exists, or create it, unless authorised.
- Prefer lowercase, hyphen-separated repository names, for example `repo-name-apple`. This is a default convention, not a hard requirement.
- This lowercase, hyphen-separated naming style is also known as `kebab-case`.

---

## 🧠 Config Policy (Prefer config.yaml)

### Preferred
- `config.yaml` as the primary operator surface for paths, service endpoints, feature flags, runtime modes, token-file references, and local secret values when the file is approved local, untracked, or ignored.
- Keep the `# 🔐 Secrets` block at the top. It gives the operator one clear place to add the credentials relevant to the services configured below.
- Declare each secret, host, path, or shared setting once. Downstream service sections must reference that key rather than repeat the same value.

### Committed template
- Create and maintain `config.yaml.example` as the safe committed template, structurally aligned with the local `config.yaml` whenever configuration changes.
- Use placeholders only for secret or API-key values; do not commit real values.
- Keep meaningful emoji section headings and short context comments wherever they clarify intent, constraints, or shared references without becoming a wall of settings.
- When a project uses `.env` for secrets, keep `.env.example` as its safe committed template. It must declare the secret variable names with placeholders only, never live values; non-secret settings belong in the primary configuration surface. Keep both files pristine and comment-free for portability; comments are parser-dependent and may be used only when the project’s loader is known to support them.

**Illustrative structure:**

```yaml
# 🔐 Secrets
secrets:
  service_api_key: "REPLACE_ME"

# 🌐 API Endpoints
api:
  hosts:
    local_service: "http://127.0.0.1"

# 🎬 Service
# This section reuses shared aliases above; add similar context wherever it clarifies intent.
service:
  host_ref: "local_service"
  api_key_secret: "service_api_key"
```

**Illustrative `.env.example`:**

```dotenv
SERVICE_API_KEY=REPLACE_ME
```

### Allowed but minimized
- `.env` is optional where a project specifically needs it; it is not a required default when an approved local `config.yaml` provides the clearer operator surface.

### Never
- publish secrets outside the intended local operator environment unless explicitly required
- embed tokens directly in code

---

## 🗂️ Canonical External Paths & Contract Boundary

### Operator path references

Mac Mini Plex server (Volumes):
- `/Volumes/ThunderBay/Plex`

Mac Studio native NFS root mounts (canonical front door):
- `/Users/spowart/Mounts-NFS/ThunderBay`
- `/Users/spowart/Mounts-NFS/miniStack 12TB`

Mac Studio SMB Plex mount:
- `/Users/spowart/Mounts/ThunderBay/Plex`

Mac Mini storage root (Volumes):
- `/Volumes/ThunderBay/`

Mac Studio SMB root mount:
- `/Users/spowart/Mounts/ThunderBay/`

### Contract rules
- These paths are documented operator-managed external surfaces, not automatic project working areas.
- Documented path existence does not equal permission to touch it.
- Path existence, directory readability, or successful path translation does not prove that the expected mounted capability is present. When a repository depends on mounted storage, apply `$mounted-storage-consumer-safety`; keep the exact identity and evidence in that repository's configuration and canonical documentation.
- Repos and agents must treat these paths as read-only by default unless an explicit project contract says otherwise.
- No repo may reference, inspect, orchestrate, or modify these paths unless the project remit clearly defines:
  - which path roots are in scope
  - whether access is read-only or write-enabled
  - what files or directories may be touched
  - what config entry governs that access
- The native-NFS roots are the canonical current Mac Studio storage front door for new or explicitly reconciled repository contracts.
- The existing SMB paths remain documented compatibility surfaces for repositories that have not yet been reconciled to native NFS.
- When a repository still expects an SMB path, the agent must bring that legacy-path dependency to the operator’s attention as a material reconciliation boundary and identify the affected repository configuration, canonical documentation, or runtime assumption.
- The agent must not silently substitute NFS, obscure the mismatch, or report only a generic failure. The repository may migrate only through its separately authorised workflow with real-workflow validation and repository-owned evidence.
- Global path visibility does not prove that a repository is compatible with a path or has migrated to it.
- Do not hard-code host-specific path assumptions in project code without an explicit project requirement.
- Prefer one canonical path root configured via project config.
- If both host styles must be supported, use a resolver/config-based approach rather than brittle host guessing.

---

## ⚠️ Plex Token Self-Heal (401)

There is a reusable operator-approved Plex token pattern that may be referenced by project config, for example:

### Existing pattern
- a hidden token file
- automatic self-heal on 401

### Codex rules
- Do not break token persistence.
- If touching auth logic, add explicit docs and a safe fallback mode (no destructive ops on auth failure).
- Referenced token files and helper scripts are contract-bound external dependencies.
- They are read-only by default from the repo’s perspective.
- The approved external helper is a contract-bound dependency of the repo; repo changes must never modify it directly, and integration must be done through a repo-local shim or adapter file.

```yaml
# 🎥 Plex
plex_token_file: "/Users/spowart/Scripts/.plex_token"
token_refresh_sh: "/Users/spowart/Scripts/update_plex_token.sh"
```

---

## 🧪 Tests Policy

The following is the default Python test policy. Use the repository's established test runner. Other test methods are valid where a project uses another stack, but should preserve equivalent proof discipline.

- When the established suite uses Python's standard-library `unittest`, run its documented command without probing for or installing `pytest`. If no command is documented, discover the existing suite with `python -m unittest discover -s <tests-directory> -p 'test_*.py' -v`.
- For a `pytest`-based suite, verify test tooling inside the repo venv before claiming it is missing:
  - `source ".venv/bin/activate"`
  - `python -m pip show pytest`
  - If missing and tests are requested, install into the repo venv:
    - `python -m pip install pytest`
  - Then verify:
    - `python -m pytest --version`
- Preferred `pytest` invocation patterns:
  - Targeted: `python -m pytest -q -k "<target>"`
  - File-specific only if it exists: `python -m pytest -q <path>`
- Before running a test file by name, verify it exists:
  - `python -c "from pathlib import Path; p=Path('<path>'); print(p.resolve()); print(p.exists())"`
- If it doesn’t exist, locate it:
  - `find . -maxdepth 4 -name "<name>" -print`

---

## ⌨️ Terminal Command Contract

### Success echo convention
- For runnable one-liners/chains (when appropriate), append:
  - `&& echo "✅ Command ran successfully"`
- If additional notes are needed, add more `&& echo "..."` steps rather than inline comments.

**Canonical example:**

```bash
cd "/some/path" \
&& TOKEN="$(tr -d '\r\n' < "/path/to/token")" \
&& curl -sS -m 15 "http://example.local/api/v1/resource?X-Token=${TOKEN}" \
| tr '<' '\n<' \
| grep '<Stream ' \
| grep -E 'streamType=\"2\"|streamType=\"3\"' \
&& echo "✅ Command ran successfully"
```

### Terminal safety

- A trailing `\` continues a command only when it is the very last character on the line; no trailing whitespace.
- Start a shared command chain with `cd "/path"` whenever it uses relative paths.
- Use `&&` where later steps must not run after a failed earlier step.
- Avoid heredocs and inline `#` comments in shared paste commands; use `&& echo "..."` for progress instead.
- When loading tokens from files, strip CR/LF: `TOKEN="$(tr -d '\r\n' < "/path/to/token")"`.

---

## 🌐 Browser UI Cache-Buster Contract

This is a conditional global guardrail: apply it whenever browser-facing CSS, JavaScript, or visual UI work is in scope. UI changes must be visible through ordinary browser refresh or navigation, not hidden behind cache.

This contract does not require a skill to store its `build-id` in `SKILL.md` or permanent skill metadata. Where a skill renders browser UI, its renderer supplies the shared `build-id` to that UI.

Use one shared UTC ISO-8601 `build-id` derived from the changed UI source or equivalent build input. Pass it into every HTML page and replace a shared `__UI_BUILD_VERSION__`-style placeholder before serving the page.

- Serve operator HTML with `Cache-Control: no-store, no-cache, must-revalidate, max-age=0`, `Pragma: no-cache`, and `Expires: 0`; retain matching HTML meta tags as a complement, not a replacement.
- Inline CSS and JavaScript are covered by the `no-store` HTML response. External CSS, JavaScript, favicon, and other static UI assets must use the same `build-id` in a `?v=<build-id>` query parameter.
- JSON/API fetches used by the UI must append the same `v` parameter, preserving an existing query string with `&`, and use `cache: "no-store"` fetch behaviour. The `v` parameter is cache identity only, never domain input.
- Show the rendered `build-id` on every operator page so the served UI can be diagnosed against the current source/build.
- Test HTML builders with a deterministic `build-id`: no unresolved placeholder, visible build identity, cache-busted asset URLs where relevant, and `no-store` fetch behaviour.

**Example external assets and visible identity:**

```html
<link rel="stylesheet" href="/static/app.css?v=<build-id>">
<script src="/static/app.js?v=<build-id>"></script>
<div class="build-version">UI Build <build-id></div>
```

**Example versioned UI fetch:**

```javascript
const response = await fetch(`/api/path?v=${buildId}`, {
  cache: "no-store",
});
```

**Runtime proof:** A saved source file or changed build ID is insufficient. After source updates and relevant offline tests pass, refresh or reload the documented runtime where required, then prove the current source/build is served and visible through ordinary browser refresh or navigation.

### Codex in-app browser completion-route safeguard

Before documenting or activating a goal—or planning or starting any other Mode C work—whose completion requires browser inspection, interaction, or validation, first prove and use a working Codex in-app browser route. If local `file://` navigation is unavailable, serve the artifact through a bounded localhost preview for that in-app browser. If neither route works, surface that before implementation; never leave a known-inaccessible browser check as the completion gate.
Treat that preview by purpose: stop proof-only use after validation; for operator review, keep it live for up to one hour and enforce self-termination at that one-hour limit, independent of the originating task.

🧪 **TranSubarr exception:** For the project rooted at `/Users/spowart/Scripts/TranSubarr`, the one-hour operator-review preview limit does not apply to authenticated, supervisor-owned diagnostic publications on its established project origin. Such a publication may remain live only while its retained supervisor and bound active attempt remain valid and the diagnostic is genuinely needed; the supervisor must close it positively as soon as that condition ends. This exception does not apply to Codex-created localhost previews, agent-owned browser tabs, unrelated TranSubarr tooling or any other project, and grants no new media, service, infrastructure or execution authority.

For that operator-review use, inherit and maintain the project's established Codex in-app browser preview origin (host and port): updates reuse its current path; explicitly requested versions use distinct paths on that origin.
Open an operator-review URL through the Codex panel-opening route (`open_in_codex` with a browser target) so the app creates a persistent thread-owned tab. Do not deliver the review surface by creating an agent-owned tab through computer control; that tab may be destroyed when the control call returns. Computer control may attach to the existing thread-owned tab for inspection, but opening and controlling are separate steps. Never report the review surface as retained until the thread-owned tab is proven present.

**Diagnostic only:** On supported macOS browsers, `⌘ + Shift + R` can distinguish client cache from a serving or runtime issue; it is not completion evidence or a substitute for correct cache-busting.

---

## 👤 Human Lane Observations

> **Purpose:** Dated observations of current platform behaviour, including possible UI limitations, retained for awareness and context—not AI operating rules. They may be superseded or clarified as the platform evolves.

### 🎙️ Voice-originated chat moved into VoiceGuard — 8 August 2026

- Start a Voice chat outside the repository, move that chat into VoiceGuard, then confirm it can see the repository.
- The Voice chat can retain Voice and repository access even when its own session workspace is separate.
- This is an observed current behaviour, not a permanent product rule. Recheck it after relevant app updates.
