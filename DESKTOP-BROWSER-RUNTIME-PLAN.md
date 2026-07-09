# Ouroboros Desktop + Browser Runtime — Full Plan

**Audience:** product + engineering  
**Status:** architecture proposal (v0)  
**Companion:** [LOCAL-SQL-ENCRYPTION-MIGRATION.md](./LOCAL-SQL-ENCRYPTION-MIGRATION.md), `lib/member_db/`  
**Pattern references:** VS Code (local server + web UI), Obsidian (local files), JupyterLab, Ollama, ComfyUI

---

## 0. One-line thesis

**ouroboros.health is always the UI.** On desktop, a small **Ouroboros Runtime** on the device owns SQLCipher, AI, device APIs, and file I/O. The browser is a thin client that talks to `localhost` when the runtime is present; otherwise it routes the user to install, launch, or re-pair.

---

## 1. Goals and non-goals

| Goal | How |
|------|-----|
| Local-first member health data | SQLCipher `member.db` stays on device ([LOCAL-SQL doc](./LOCAL-SQL-ENCRYPTION-MIGRATION.md)) |
| User picks any browser | Static shell at `https://ouroboros.health` — no Electron webview lock-in |
| Same product URL always | No separate “desktop URL”; mode is detected at runtime |
| Strong security | mTLS-ish localhost trust, pairing tokens, origin allowlist, no DB over internet |
| Graceful degradation | No runtime → clear install / launch / re-pair UX (not a broken app) |

| Non-goal (v1) | Reason |
|---------------|--------|
| Cloud sync of plaintext member DB | Out of scope per SQL migration guide |
| Running full AI stack in browser tab alone | Models + PHI belong on device runtime |
| Replacing Firebase Auth | Auth stays Firebase; runtime validates Firebase ID tokens |
| Mobile browser → localhost | iOS/Android use native app; browser shell is desktop-first |

---

## 2. High-level architecture

```mermaid
flowchart TB
  subgraph internet["Internet"]
    WEB["https://ouroboros.health<br/>(static web shell)"]
    FB["Firebase Auth"]
    CDN["Release CDN<br/>(desktop installers)"]
  end

  subgraph device["User device"]
    BROWSER["Browser of choice<br/>Chrome / Edge / Firefox"]
    RT["Ouroboros Desktop Runtime<br/>localhost:43822"]
    subgraph local["Local stack"]
      DB[(SQLCipher member.db)]
      AI[Local AI / biomarker / vision]
      DEV[Bluetooth / HealthKit / FS]
      CRYPTO[MemberCryptoService]
    end
  end

  WEB -->|"1. load shell JS"| BROWSER
  BROWSER -->|"2. probe + API"| RT
  BROWSER -->|"3. sign-in (OAuth popup)"| FB
  RT --> DB
  RT --> AI
  RT --> DEV
  RT --> CRYPTO
  BROWSER -->|"install link if missing"| CDN
  RT -->|"validate ID token"| FB
```

**Separation of concerns**

| Layer | Responsibility |
|-------|----------------|
| **Web shell** (`ouroboros.health`) | Routing, auth UI, layout, charts, coach chat *display*, pairing wizard |
| **Desktop runtime** | DB, repositories, AI inference, device bridges, background jobs |
| **Firebase** | Identity only (+ optional feature flags, non-PHI config) |

The browser never holds the DEK or opens SQLCipher directly on desktop.

---

## 3. User journeys

### 3.1 First visit (no runtime)

```
User → ouroboros.health
Shell → probe localhost:43822/ping (timeout 300ms)
     → fail
Shell → "Desktop Mode" gate screen:
        [Download Ouroboros for Windows/macOS/Linux]
        [I already installed — Launch runtime]
        [Continue in cloud preview] (optional, read-only / marketing)
```

### 3.2 After install, first launch

```
User installs Ouroboros Desktop
Runtime → auto-start on login (optional toggle)
Runtime → bind 127.0.0.1:43822 (HTTPS)
Runtime → create install_secret + SQLCipher DB if missing
Runtime → register OS "URL handler" ouroboros:// (optional deep link)

User → ouroboros.health
Shell → /ping OK
Shell → /pair/start (see §5)
User → completes Firebase sign-in in browser
Shell → sends ID token to runtime /auth/session
Runtime → ensureLocalMember(uid), bootstrap SQL rows
Shell → "Desktop Mode" — full app UI loads against localhost API
```

### 3.3 Return visit (runtime running, already paired)

```
User → ouroboros.health
Shell → /ping OK + session cookie / device token valid
Shell → skip pairing, load app shell
All reads/writes → localhost REST + WebSocket
```

### 3.4 Runtime not running (was paired before)

```
Shell → /ping fail
Shell → "Ouroboros isn't running on this device"
        [Open Ouroboros Desktop]  (custom protocol ouroboros://open)
        [Sign in again to re-pair] (clears stale pairing, new token)
```

### 3.5 Wrong device / stale pairing

```
Shell → /ping OK but device token rejected (401)
Shell → "This browser was paired to another install"
        [Sign in again to sync with this device]
Runtime → revoke old pairing on explicit user action
```

### 3.6 Mobile / tablet

Native Flutter app (existing) — **no localhost probe**. Same repositories, same SQL, no browser shell requirement.

---

## 4. Components to build

### 4.1 Ouroboros Desktop Runtime (new binary)

| Piece | Notes |
|-------|-------|
| **Host process** | Flutter desktop (`windows` / `macos` / `linux`) or minimal Dart VM + `shelf` |
| **Local HTTP server** | `127.0.0.1:43822` only — never `0.0.0.0` |
| **Member DB layer** | Reuse `lib/member_db/` — same migrations, crypto, repositories |
| **API router** | REST + WebSocket (coach stream, live biomarker updates) |
| **Auth middleware** | Verify Firebase ID token OR short-lived **device session token** |
| **Tray / menu bar** | Status: Running · Paired · uid · version; Quit |
| **Auto-update** | Poll CDN for runtime semver; optional delta updates |
| **Installer** | MSIX / DMG / AppImage; registers auto-start + `ouroboros://` handler |

**Default port:** `43822` (configurable in `%AppData%/Ouroboros/config.json` if busy).

### 4.2 Web shell at ouroboros.health (evolve current Flutter Web)

| Piece | Notes |
|-------|-------|
| **Runtime detector** | `LocalRuntimeClient.probe()` on every cold load |
| **Mode state machine** | `unknown → probing → desktop \| install \| cloud_preview` |
| **API client switch** | `DesktopApiClient(base: http://127.0.0.1:43822)` vs legacy Firestore paths |
| **Pairing UI** | 2-step: install check → auth → token handoff |
| **CORS-safe fetch** | Shell origin `https://ouroboros.health` on runtime allowlist |

Two implementation options (pick one in Phase 1):

| Option | Pros | Cons |
|--------|------|------|
| **A. Same Flutter codebase** | Reuse widgets; `kIsWeb` + `DesktopMode` flag | Larger web bundle |
| **B. Thin React/Vue shell** | Small static site, fast load | Duplicate UI unless shared design tokens |

**Recommendation:** Option A short-term (already Flutter Web on :8080); extract shared `packages/ouroboros_ui` later if needed.

### 4.3 Shared protocol package

`packages/ouroboros_local_protocol/` — Dart + generated TS types:

- OpenAPI / JSON Schema for REST
- Event schemas for WebSocket
- Shared error codes (`RUNTIME_OFFLINE`, `PAIRING_REQUIRED`, `TOKEN_EXPIRED`)

---

## 5. Security model

### 5.1 Threat model

| Threat | Mitigation |
|--------|------------|
| Random website calls your localhost | Runtime accepts only `Origin: https://ouroboros.health` (+ dev localhost) |
| MITM on localhost | TLS with **locally generated cert** pinned on first pair; or `127.0.0.1` HTTP + **pairing secret** (v1 pragmatic) |
| Stolen browser session | Short-lived JWT (15 min) + refresh via Firebase re-auth |
| Malware scraping DB file | SQLCipher + OS keystore (existing plan) |
| User copies DB to another machine | DEK tied to `install_secret` on original device — file useless elsewhere |

### 5.2 Pairing flow (v1)

```mermaid
sequenceDiagram
  participant Browser as ouroboros.health
  participant RT as Desktop Runtime
  participant FB as Firebase Auth

  Browser->>RT: GET /v1/ping
  RT-->>Browser: { running, version, pairing_required }
  Browser->>FB: signInWithPopup / redirect
  FB-->>Browser: ID token
  Browser->>RT: POST /v1/pair { id_token, nonce }
  RT->>FB: verifyIdToken
  RT->>RT: ensureLocalMember(uid)
  RT-->>Browser: { device_token, expires_at } + Set-Cookie (HttpOnly, Secure, SameSite=Strict)
  Note over Browser,RT: device_token is bound to this install_secret
```

**Rules**

- `device_token` never stored in `localStorage` — **HttpOnly cookie** scoped to `ouroboros.health` + sent to runtime via `Authorization` header on API calls (browser handles cookie; runtime validates).
- Alternative for cross-origin: **pairing code** shown in tray (6 digits, 60s TTL) user types in web — useful when third-party cookie rules bite.

### 5.3 Localhost binding

```yaml
listen: 127.0.0.1
port: 43822
allowed_origins:
  - https://ouroboros.health
  - https://www.ouroboros.health
  - http://localhost:8080   # dev only
```

### 5.4 Probe from HTTPS page (Private Network Access)

Modern browsers require **Private Network Access** preflight for `https:// → http://127.0.0.1`.

Runtime must respond:

```
Access-Control-Allow-Origin: https://ouroboros.health
Access-Control-Allow-Private-Network: true
```

Fallback: custom protocol `ouroboros://ping` handled by runtime (no CORS) → runtime writes “last seen” file shell polls via `fetch('/api/runtime-status')` on same origin… **prefer fixing PNA headers first**.

---

## 6. API contract (v1 sketch)

### 6.1 Discovery

| Method | Path | Response |
|--------|------|----------|
| GET | `/v1/ping` | `{ "running": true, "version": "1.0.0", "paired": true, "uid": "…" \| null }` |
| GET | `/v1/health` | DB ok, migration version, disk space |

### 6.2 Auth / pairing

| Method | Path | Body |
|--------|------|------|
| POST | `/v1/pair` | `{ "id_token": "…", "nonce": "…" }` → device session |
| POST | `/v1/session/refresh` | `{ "id_token": "…" }` |
| POST | `/v1/unpair` | revoke local session |

### 6.3 Member data (repositories over HTTP)

Mirror repository methods — not raw SQL:

| Method | Path | Maps to |
|--------|------|---------|
| GET | `/v1/records/me` | `RecordsRepository.getRecord` |
| GET | `/v1/program/days?from=&to=` | program_days + items |
| POST | `/v1/food/entries` | food log write |
| GET | `/v1/biomarkers/days/:date` | health_marker_days |
| WS | `/v1/coach/stream` | coach chat tokens |

**Pagination:** cursor-based JSON; PHI fields returned already decrypted by runtime (never ciphertext on wire to browser).

### 6.4 Errors

```json
{
  "error": "PAIRING_REQUIRED",
  "message": "Sign in again to connect this browser to Ouroboros Desktop."
}
```

Shell maps error codes → UX from §3.

---

## 7. Sync semantics (what “sync” means)

There is **no cloud master copy** of member SQL in v1. “Sync” means:

| Direction | Meaning |
|-----------|---------|
| **Browser ↔ Runtime** | Live API over localhost — browser cache is ephemeral |
| **Runtime ↔ Firebase** | Auth tokens, feature flags, coach cloud endpoints (non-member-DB), optional encrypted backup **future phase** |
| **Runtime ↔ Device** | HealthKit, Bluetooth scale, filesystem imports |

When user says “sign in again to sync with the app”:

1. Re-verify Firebase identity  
2. Re-issue `device_token` bound to this install  
3. `ensureLocalMember(uid)` — SQL rows match signed-in uid  
4. If uid changed → prompt: “Switch account or create new local profile?”

---

## 8. Mapping to existing codebase

| Existing | Desktop runtime role |
|----------|---------------------|
| `lib/member_db/` | **Canonical** data layer inside runtime |
| `MemberDbService.ensureLocalMember` | Called from `/v1/pair` after Firebase verify |
| `MemberCryptoService` | Stays inside runtime process only |
| Firestore member reads (4000+ audit lines) | Web shell calls runtime API instead — phased per [FIRESTORE-CODE-AUDIT.md](./FIRESTORE-CODE-AUDIT.md) |
| Flutter Web `:8080` dev | Shell + probe against local runtime |
| `PhiEncryptionService` | Cloud PHI paths only; local PHI uses member crypto |

**Web shell rule:** when `DesktopMode.active`, **disable direct Firestore** for in-scope member collections.

---

## 9. UI state machine (web shell)

```mermaid
stateDiagram-v2
  [*] --> Probing
  Probing --> DesktopReady: ping OK + paired
  Probing --> NeedsPairing: ping OK + !paired
  Probing --> RuntimeMissing: ping fail
  RuntimeMissing --> Probing: user clicked Launch
  NeedsPairing --> DesktopReady: pair OK
  DesktopReady --> RuntimeMissing: ping fail mid-session
  DesktopReady --> NeedsPairing: 401 TOKEN_EXPIRED
  RuntimeMissing --> InstallPrompt: first visit
```

**Gate screen copy (RuntimeMissing)**

> **Connect to Ouroboros on this device**  
> Your health data stays on this computer. Open the Ouroboros Desktop app, then refresh — or download it below.  
> [Launch Ouroboros] [Download for Windows] [Sign in to re-pair]

---

## 10. Packaging and distribution

| Platform | Artifact | Auto-start |
|----------|----------|------------|
| Windows | MSIX / signed EXE | Task Scheduler / Startup folder |
| macOS | Notarized DMG | Login Items |
| Linux | AppImage + systemd user unit | optional |

**Version coupling**

- Shell reads `X-Ouroboros-Min-Runtime: 1.0.0` from ping  
- If runtime too old → “Update Ouroboros Desktop” banner + link to CDN

**Download page:** `ouroboros.health/download` — same detectors, direct CDN links.

---

## 11. Phased delivery

### Phase 0 — Proof (2–3 weeks)

- [ ] Dart `shelf` server in new `ouroboros_runtime/` target  
- [ ] `GET /v1/ping`, `POST /v1/pair` with Firebase Admin / REST verify  
- [ ] Wire `MemberDbService` — return `records/me`  
- [ ] Web: probe + gate screen only (no full app)  
- [ ] Smoke: Playwright opens ouroboros.health → sees Desktop Mode when runtime up  

### Phase 1 — MVP Desktop Mode (6–8 weeks)

- [ ] Tray app + installer (Windows first)  
- [ ] Pairing + session refresh + PNA CORS  
- [ ] REST for top 5 domains: records, program_days, food_entries, biomarkers, coach_messages  
- [ ] Web shell routes member reads to localhost when paired  
- [ ] Sign-out / unpair / account switch  

### Phase 2 — Parity (ongoing)

- [ ] Remaining repositories per SQL docs 01–23  
- [ ] WebSocket coach streaming  
- [ ] Local AI endpoints (`/v1/ai/...`) on runtime  
- [ ] Bluetooth / device importers on runtime only  

### Phase 3 — Hardening

- [ ] TLS localhost + cert pinning  
- [ ] Pairing code fallback  
- [ ] Optional encrypted cloud backup (user opt-in, separate from this plan)  
- [ ] macOS + Linux installers  

---

## 12. Open decisions (need product sign-off)

| # | Question | Recommendation |
|---|----------|----------------|
| 1 | HTTP vs HTTPS on localhost v1 | HTTP + signed device_token (ship faster); HTTPS in Phase 3 |
| 2 | Same Flutter binary vs runtime-only daemon | **Daemon** (headless) + any browser — matches “browser of choice” |
| 3 | Cloud preview when no runtime | Marketing/demo only; no real PHI |
| 4 | Multiple browsers paired simultaneously | Allow — same device_token family, revoke all on unpair |
| 5 | Port 43822 fixed? | Default yes; auto-increment + write `%AppData%/Ouroboros/port` |

---

## 13. Success metrics

| Metric | Target |
|--------|--------|
| Probe → DesktopReady p95 | < 500 ms |
| Pair flow completion | > 85% |
| Member API calls hitting localhost (desktop) | > 95% for in-scope collections |
| Zero member PHI in Firebase after cutover | per collection audit = 0 |

---

## 14. File / repo structure (proposed)

```
ouroboros-flutterflow/
  lib/member_db/              # SQLite layer (shared mobile + runtime)
  lib/runtime/                # Desktop localhost server + browser client
  lib/desktop_mode/           # Web shell state + gate UI
  bin/ouroboros_runtime.dart  # `dart run` entry for desktop runtime
  scripts/run_runtime_local.ps1
  test/runtime_smoke_test.dart
  test/member_db_smoke_test.dart
```

### Implemented file map (track data here)

| Path | Purpose |
|------|---------|
| **`lib/runtime/runtime_paths.dart`** | **Canonical disk paths** — read this first |
| `%LOCALAPPDATA%/Ouroboros/member/member.db` (Win) | **Desktop runtime SQLite file** |
| `~/Library/Application Support/Ouroboros/member/member.db` (macOS) | Same |
| `~/.local/share/ouroboros/member/member.db` (Linux) | Same |
| `{appDocuments}/member_local.db` | **Flutter mobile app** (not runtime) |
| `lib/runtime/runtime_server.dart` | shelf HTTP on `127.0.0.1:43822` |
| `lib/runtime/local_runtime_client.dart` | Browser probe → `/v1/ping` |
| `lib/member_db/member_db_service.dart` | Opens DB, `ensureLocalMemberProfile` |
| `lib/member_db/repositories/records_repository.dart` | `records` table read/write |
| `lib/desktop_mode/desktop_mode_service.dart` | Web: runtime missing / paired state |

**Env overrides:** `OUROBOROS_DATA_DIR`, `OUROBOROS_RUNTIME_PORT`, `OUROBOROS_RUNTIME_TEST=1`

**Run runtime:** `dart run bin/ouroboros_runtime.dart` or `.\scripts\run_runtime_local.ps1`

**Smoke tests:** `flutter test test/runtime_smoke_test.dart test/member_db_smoke_test.dart`

---

## 15. Summary

**ouroboros.health** stays the front door. **Ouroboros Desktop Runtime** is the brain and vault on the user’s machine. The browser discovers it via **`localhost:43822/v1/ping`**, pairs through **Firebase Auth + device token**, and then renders the full app against **local REST/WebSocket** — reusing **`lib/member_db/`** and the SQL migration docs already in flight. If the runtime isn’t there, the site always knows which way to point: **download**, **launch**, or **sign in again to re-pair** — never a dead end.
