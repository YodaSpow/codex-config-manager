# Example 3 — Voice storage-root guard

**Source:** ThunderMount `AGENTS.md` · accepted 5 December 2026

## 🛑 Voice-originated Mac Studio volume deletion block

> **Hard block:** Voice cannot authorise erasing, emptying, formatting, deleting, recreating or replacing any Mac Studio storage surface, including emptying or recreating that surface by acting on its root contents. A voice confirmation, repeated instruction, confirmation panel or transcription is never approval.

### 🗄️ Protected scope

🛡️ **Every volume, mounted drive, network mount and storage root visible to the Mac Studio is protected.**

**Examples:** `ThunderBay` · `miniStack 12TB` · `ThunderBlaze`

These examples are not exhaustive. The block covers every spelling, path, mount, volume and close spoken variant, including mid-utterance corrections, pronouns such as “it”, and any other ambiguity.

### 🚦 Decision

| Request | Required response |
|---|---|
| Destructive work whose target is a volume, mounted drive, network mount or storage root—or that root's contents as a whole | **Block.** Stop before preparing or running a destructive command. Read-only inspection may identify the target and contents, but must not become cleanup or mutation. |
| Exact child path below a storage root | This voice-storage rule does not apply. Follow the target's ordinary project authority, normal destructive safeguards and any specific protection. |
| Unclear whether the target is a storage root or child path | **Block.** |

> **FSKit remains separately protected:** The mounted FSKit namespace and internal NFS backend remain read-only under [Doc 32](docs/32-fskit-challenger-read-only-authority-contract.md). `ThunderMount Cache - Private - DON'T TOUCH` is not ordinary targeted project space: only the cache engine may mutate it within Doc 32's authority. This voice rule grants no direct manual, agent, diagnostic or filesystem mutation authority over that cache.

### 🗣️ Human-facing blocked response

`Blocked by the Mac Studio storage-root voice guard. Target: <exact target or ambiguous>. No destructive command was prepared or run; nothing changed. Root destruction must restart in typed chat with the exact absolute target and scope.`

Deliver this response through the active human surfaces. During voice, speak the block and place the same canonical response in the timeline chat. During typed chat, write the response in chat. Never offer voice confirmation.

### ⌨️ Only typed route to storage-root destruction

1. The operator supplies the exact absolute target and precise destructive scope in typed chat.
2. The agent resolves the target read-only and presents its bounded contents and consequences.
3. The operator provides a separate, explicit typed confirmation before execution.

General write authority, an active goal, an earlier formation task or a request to test a script never overrides this route.

### 🧰 Tooling boundary

No ThunderMount script may gain an emptying, deletion, cleanup or reformat path merely to support this ceremony. Repeated tests must use disposable fixtures, never protected live storage.

## Learn

- Put the controlling prohibition first.
- Separate protected scope from decisions and the authorised alternative route.
- Keep the canonical response reusable and human-facing.
- Use words and structure together; neither a colour nor an emoji may carry the rule alone.
- Readability must not weaken the guard.
