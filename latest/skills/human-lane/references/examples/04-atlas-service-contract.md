# Doc 33 — ThunderMount Atlas — Durable documentation service

**Version:** 0.1 · **Updated:** 4 December 2026

**Established:** 4 December 2026  
**Status:** Implemented and live-proven on 4 December 2026  
**Service identity:** `thundermount-atlas`  
**Human-facing name:** ThunderMount Atlas  
**NICLAB allocation:** `127.0.0.1:4003` and `thundermount-atlas.niclab.app` are reserved; external onboarding remains deferred

## Purpose

ThunderMount Atlas is the durable, human-facing reading surface for ThunderMount canonical Markdown and the Doc 29 FSKit visual front door. It is a capability inside the existing ThunderMount project, not a separate project and not part of the storage runtime.

## Service contract

- Listen only on `127.0.0.1:4003`.
- Present the established Doc 29 visual companion at `/`.
- Present the live canonical Markdown index at `/docs/`.
- Parse the current Markdown on each document request and return server-rendered HTML without creating a generated document copy.
- Keep document, Back, Front Door and Documentation Index navigation in the same browser tab.
- Return a bounded readiness response from `/healthz` identifying `thundermount-atlas` and the current UI build.
- Send no-store cache headers so ordinary refresh shows current source.
- Run as the signed-in Mac Studio user through a LaunchAgent with no administrator authority.
- Start at login and restart after an unexpected exit.
- Keep logs in `~/Library/Logs/ThunderMount/`.

## Isolation boundary

Atlas may read only this repository's documentation and visual companion. It has no authority over NFS, ThunderBay, miniStack, ThunderBlaze, ThunderMount Server, the sealed mount launcher, Plex, DNS, Caddy or AdGuard. Its loopback listener is the only implementation authorised here.

The reserved NICLAB hostname is identity only until NICLAB Gateway separately onboards and validates the live route. ThunderMount must first prove the real loopback listener and readiness contract.

## Installation and rollback

The repository owns Atlas as the visible root-level `thundermount-atlas/` component. Its server, LaunchAgent definition and bounded lifecycle utilities live together there:

- `thundermount-atlas/server.py`
- `thundermount-atlas/com.yodaspow.thundermount-atlas.plist`
- `thundermount-atlas/install.zsh`
- `thundermount-atlas/uninstall.zsh`

Installation copies the reviewed definition into the user's LaunchAgents directory, loads it and starts the service. Uninstallation unloads the service and removes only that installed LaunchAgent definition. Logs are retained for diagnosis.

## Acceptance

Completion requires:

1. repository tests and plist validation pass;
2. launchd reports the exact label active;
3. TCP port 4003 listens only on loopback;
4. `/healthz` returns the accepted service identity and current build;
5. `/` serves the Doc 29 visual front door;
6. `/docs/` serves the live canonical-document index;
7. an unexpected process termination is followed by automatic restart; and
8. the ordinary browser route renders and navigates correctly.

DNS, HTTPS, Caddy, dashboard and AdGuard acceptance are later NICLAB-owned onboarding evidence, not part of this installation.

## Accepted implementation evidence — 4 December 2026

- All six Atlas server tests passed, with Python compilation, shell syntax, plist lint and Git diff checks also clean.
- launchd reported `com.yodaspow.thundermount-atlas` running from `thundermount-atlas/server.py` with `RunAtLoad` and `KeepAlive` active.
- `lsof` showed the listener bound only to `127.0.0.1:4003`.
- `/healthz` returned HTTP 200 with `status: ok`, service identity `thundermount-atlas`, the current UI build, `/` as the front door and `/docs/` as the documentation index.
- A deliberate termination replaced the worker with a different process and restored readiness automatically.
- The live front door and canonical-document routes remained available after that replacement.

This proves the durable local Atlas service. NICLAB Gateway still owns the separate hostname, HTTPS, routing, dashboard and AdGuard onboarding evidence.
