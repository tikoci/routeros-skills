# Bun Runtime Gotchas for quickchr

## Contents

- Bug 1 — `req.destroy()` Doesn't Emit `error` Event
- Bug 2 — `fetch()` Connection Pool (Stale Responses)
- Bug 3 — `Bun.secrets.get()` Keychain Dialog
- Bug 4 — Test Runner Event Loop Sharing
- HTTP Client Decision Matrix
- Future Actions

A reference for Bun-specific issues met while building quickchr, a Bun tool that drives RouterOS CHR over REST. Each item was investigated: some are confirmed bugs, some were disproved and are kept here as a record. The current text lives in quickchr's [`bun-http.instructions.md`](https://github.com/tikoci/quickchr/blob/092d1eef6c690087902abb4b39dd3a48db3b6732/.github/instructions/bun-http.instructions.md), last re-tested on 2026-12-06 in [tikoci/quickchr#402](https://github.com/tikoci/quickchr/issues/402). quickchr numbers Bugs 1 and 2 the other way round: its Bug 1 is the connection pool and its Bug 2 is `req.destroy()`.

## Bug 1 — `req.destroy()` Doesn't Emit `error` Event

**Status: FIXED in Bun 1.4.0** (present on 1.3.11–1.3.14, the oldest versions re-tested)

On those versions, Bun's `node:http` `ClientRequest.destroy()` emitted `close` but never `error` when no response had arrived yet (while connecting, or waiting on a silent server). Node emits `error` (`ECONNRESET`, or the error passed in) and then `close`. A promise settled only by `error` hung forever, and so did `req.setTimeout(ms, () => req.destroy())`. A bisect over Bun 1.3.11–1.4.5 and 1.4.6-canary.1 found the event sequence matching Node from 1.4.0: before connect, during connect, on a silent server and mid-body.

**Still present on 1.4.4 and 1.4.5:** the `timeout` option of `http.request` never fires while the TCP connect is in progress ([oven-sh/bun#41133](https://github.com/oven-sh/bun/issues/41133), a 1.4.0 regression fixed in canary). Even in Node, `req.setTimeout()` does not cover the connect phase.

**Pattern (still used in `rest.ts`):** arm your own timer when the request starts, and on expiry set a `done` flag, call `req.destroy()` and reject directly. This covers the connect phase on every Bun version and does not depend on `destroy()` emitting anything:

```typescript
let done = false;
const timer = setTimeout(() => {
  if (!done) { done = true; req.destroy(); reject(new Error("timeout")); }
}, timeoutMs);
// ... in response callbacks:
if (!done) { done = true; clearTimeout(timer); resolve(...); }
```

**Where it matters:** `/system/device-mode/update` (blocks until a power cycle) and `/system/license/renew` (blocks while RouterOS contacts the license server) both need a timeout that always fires.

**Rule (quickchr):** do not write this pattern inline; go through `rest.ts`, which handles it in one place.

## Bug 2 — `fetch()` Connection Pool (Stale Responses)

**Status: NOT REPRODUCED** (Bun 1.3.11, 1.4.4, 1.4.5, 1.4.6-canary.1)

The original claim: Bun's `fetch()` pools TCP connections by `host:port` and ignores `Connection: close`. When a CHR instance is stopped and a new one starts on the same port, the pooled connection returns stale responses from the dead instance.

**Lab results:** the 9 tests in quickchr's `test/lab/bun-pool/` (real CHR, Bun 1.3.11) passed with both `fetch()` and `node:http`, and after a stop and restart the uptime and identity were correct. The 2026-12-06 re-test used local stub servers on Linux x64, 5 runs per case: a restart on the same port (keep-alive and `Connection: close` servers, SIGKILL and SIGTERM, 0 ms and 2 s gaps) and an aborted request followed by pool reuse. Every response came from the right server for the right request. No Bun version is known to have the bug.

**Detail worth knowing:** a `Connection: close` *response* header makes `fetch()` open one connection per request. A `Connection: close` *request* header may still go out on an idle pooled socket. To force a fresh socket per request, pass `keepalive: false`.

**Why `rest.ts` still uses `node:http`** with `agent: false` and `Connection: close`: one connection per request, and no state shared between machines that reuse a port. That removes a confound; it is not a fix for a proven bug.

**History:** the early pool reports (quickchr sessions 008–017) were most likely caused by:

- older Bun versions;
- `device-mode/update` dropping connections, misattributed to the pool;
- a post-boot REST race (RouterOS briefly returns wrong data after boot).

## Bug 3 — `Bun.secrets.get()` Keychain Dialog

**Status: CONFIRMED** (macOS Keychain; a Linux keyring unlock prompt behaves the same)

`Bun.secrets.get(key)` can trigger an OS authorization or unlock dialog. In a non-interactive context (CI, a background process, an agent) the call blocks indefinitely, and nothing can bound or cancel the native wait.

**Impact:** anything that reads MikroTik.com credentials (for a CHR license renewal) through `Bun.secrets` can hang without a visible prompt.

**quickchr's answer (0.9.0):** it stopped using `Bun.secrets` altogether. Credentials come from flags, `MIKROTIK_WEB_ACCOUNT` / `MIKROTIK_WEB_PASSWORD` (or their `_FILE` forms), then a 0600 file under `~/.config/quickchr/`, and a unit test fails on any `Bun.secrets` reference in its source ([tikoci/quickchr#410](https://github.com/tikoci/quickchr/issues/410); quickchr DESIGN.md, "MikroTik.com credentials: no OS keychain"). quickchr chose this over gating the call: a timeout wrapper doesn't cancel the native call or close the dialog, and a TTY check or opt-in can't be tested per OS from unit tests or hosted CI.

## Bug 4 — Test Runner Event Loop Sharing

**Status: CONFIRMED** (Bun 1.3.11)

Bun's test runner shares a single event loop across all test files in the same process. When one test file makes a blocking HTTP request (e.g., `device-mode/update` blocks for 5 minutes), it starves the event loop and prevents other test files' HTTP requests from completing.

**Impact:** Running multiple lab test files together (`bun test test/lab/`) hangs. This is NOT a connection pool issue — it affects both `fetch()` and `node:http`.

**Fix:** Run lab test files individually:

```bash
# CORRECT
QUICKCHR_INTEGRATION=1 bun test test/lab/device-mode/device-mode.test.ts

# WRONG — will hang
QUICKCHR_INTEGRATION=1 bun test test/lab/
```

**Note:** This does NOT affect unit tests or integration tests, which don't make blocking HTTP calls lasting minutes. It's specific to lab tests that exercise long-blocking RouterOS endpoints.

## HTTP Client Decision Matrix

| Scenario | Client | Why |
|----------|--------|-----|
| CHR REST calls (`rest.ts`) | `node:http` + `agent: false` | Own timer covers the connect phase (Bug 1); one connection per request |
| External URLs (versions.ts, images.ts, packages.ts) | `fetch()` | No timeout/destroy concerns |
| Integration test REST helpers | `node:http` + `agent: false` | Consistency with rest.ts |
| Unit test mocks for CHR REST | `node:http` `createServer` on port 0 | Must match rest.ts transport |
| Unit test mocks for external URLs | `globalThis.fetch = ...` | Matches fetch() in source |

**The rule:** keep one client per destination. `node:http` is a normal choice under Bun. For a request that must time out reliably, arm your own timer as in Bug 1 rather than relying on `timeout:` or `req.setTimeout()`.

## Future Actions

- **Connect-phase timeout:** once a Bun release ships the oven-sh/bun#41133 fix, `http.request`'s `timeout` option covers the connect phase again. The own-timer pattern stays correct either way.
- **Periodic re-test:** re-run `test/lab/bun-pool/` on major Bun releases.

> **Source:**
>
> - Instruction: quickchr `.github/instructions/bun-http.instructions.md` — all four bugs, re-tested 2026-12-06 (tikoci/quickchr#402)
> - Lab: `test/lab/bun-pool/REPORT.md` — 9 tests across 2 files, Bug 2 not reproduced; Bug 4 found during that work
> - Code: `quickchr/src/lib/rest.ts` — the `done` flag pattern
> - Decision: quickchr DESIGN.md "MikroTik.com credentials: no OS keychain" (tikoci/quickchr#410) — Bug 3
> - History: quickchr sessions 008–017 — the pool bug was "found and fixed" 7 times independently
