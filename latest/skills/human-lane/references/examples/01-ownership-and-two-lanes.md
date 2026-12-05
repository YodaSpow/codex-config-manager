# Example 1 — Ownership and two lanes

**Source:** ThunderMount `AGENTS.md` · accepted 5 December 2026

## 📡 Thunder Relay MCP reading contract

> **Read-only lane:** ThunderMount owns its local documentation. ThunderMount Server owns its canonical documentation and retained evidence. Thunder Relay MCP is the read-only route to Server-owned material; reading through it never creates a local copy or grants Server mutation authority.

Thunder Relay provides visibility into Server-owned material without transferring its sovereignty. ThunderMount agents may read and independently review that material, but Relay access never authorises mutation, commissioning or local adoption.

### 🛤️ Two read-only lanes

| Lane | Front door | Current state |
|---|---|---|
| **Documentation** | Discover and read ThunderMount Server's canonical Markdown through Thunder Relay MCP. | **Live.** The recursive documentation catalogue is available now. |
| **On-demand logs and evidence** | Discover and read retained ThunderMount Server logs and Flight Recorder evidence through Thunder Relay MCP. | **Defined, not yet implemented.** Preserve this as the intended front door without claiming that the evidence capability exists. |

The two lanes share the context and completion rules below. Until the logs and evidence lane is implemented, report that exact capability as unavailable; do not silently substitute local shell access, detached diagnostics or a Server commission for an MCP read.

### 🧭 Establish the owner

| Conversation context | Required interpretation |
|---|---|
| A cold ThunderMount chat asks for an unqualified document, such as `Doc 23` | Read the local ThunderMount document. Do not silently substitute a Server document. |
| A cold chat names `Thunder Relay MCP`, `ThunderMount Server` or another clear Server referent | Use Thunder Relay MCP for the requested Server-owned material. |
| The conversation has already established ThunderMount Server as the subject | Short references such as `its Doc 23`, `their latest document` or `read Doc 23` inherit that Server context and use Thunder Relay MCP. |

The MCP name is a cold-chat signpost, not permanent operator ceremony. Once the Server referent is established, preserve it until the conversation clearly changes owner.

## Learn

- Put the authority boundary before the capability description.
- Give materially different lanes separate names and honest states.
- Use a decision table when the same words mean different things under different conversation ownership.
- Remove repeated naming ceremony after context is established.
