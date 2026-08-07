# Networking & Offline-First Architecture

## Metadata

- Difficulty: Intermediate to Advanced
- Experience Level: 3–6 years
- Last Updated: 2026-08-07
- Source: Web-researched (2026 RN interview guides on offline-first and networking) + practical knowledge. Full citations: `resources/curated-resources.md`.

---

## Q1. `fetch` vs. `axios` in React Native?

### Short Answer

`fetch` is built in and fine for straightforward needs. `axios` adds interceptors, automatic JSON handling, and — critically for RN — a real `timeout` option, which `fetch` doesn't have at all.

### Deep Explanation

- `fetch` has no built-in timeout — a hung request hangs forever unless you wire `AbortController` + `setTimeout` yourself.
- Interceptors are the other big reason: one `axios.interceptors.request.use()` attaches auth headers app-wide; a response interceptor centrally handles 401 → token refresh.
- Without that centralization, the same logic is duplicated at every `fetch` call site — and a teammate forgetting it produces a confusing 401.
- Middle ground: a small `fetch` wrapper handling timeout/JSON/error normalization once.

### Follow-up / Cross Questions

- How do you implement a timeout with plain `fetch`?
  *Short answer:* `AbortController` + a `setTimeout` that calls `controller.abort()`, cleared if the request resolves first.
- Failure mode of duplicating auth headers per call site?
  *Short answer:* A newly added call that forgets the header fails with a 401 that's easy to misdiagnose as a backend bug.

---

## Q2. What does "offline-first" actually mean architecturally?

### Short Answer

Local storage is the primary source of truth the UI always reads from — the app fully works (read *and* write) with zero connectivity, and syncing is a background concern. That's much stronger than "handling network errors gracefully," which is still online-first with better error UX.

### Deep Explanation

- Online-first: a failed request → error state, retry when back. Data is only as fresh as the last successful request.
- Offline-first: data cached locally (SQLite/WatermelonDB/MMKV), UI reads from it unconditionally, writes apply optimistically and queue for sync, a background process reconciles on reconnect.
- Requires: a real local DB, a sync queue, conflict resolution (Q3), and explicit UI states (synced / syncing / offline with N pending).
- It's an architectural commitment, not an error-handling pattern.

### Follow-up / Cross Questions

- Why does offline-first need a real DB rather than AsyncStorage?
  *Short answer:* You need to query, filter, and paginate cached data like you would from a server — AsyncStorage's flat key-value model can't.
- What UI signal distinguishes "saved" from "queued but not synced"?
  *Short answer:* A visible per-item or global sync indicator (pending icon, "N changes pending") so users aren't misled that a local optimistic update already reached the server.

---

## Q3. How do you handle conflict resolution when syncing offline changes?

### Short Answer

Last-write-wins is simplest but silently loses data. Operational transforms preserve intent but are complex. Practical middle ground: version each record, detect conflicts on sync, auto-merge non-overlapping field changes, prompt the user for genuine same-field conflicts.

### Deep Explanation

- Last-write-wins is fine for low-stakes data (a UI preference), unacceptable for anything a user considers "their work."
- Versioned approach: each record carries a version; server compares the incoming change's base version to current. Match → apply cleanly. Mismatch → attempt field-level merge; same-field collision → resolution policy or user prompt.
- The sync queue must be **idempotent** — a retried request after a mid-sync drop must not apply twice. Attach a unique operation ID the server dedupes against.

### Follow-up / Cross Questions

- Why must the sync queue be idempotent?
  *Short answer:* A retry after a network drop can't know whether the server already applied the change — without a dedupe ID, "add to cart" could apply twice.
- When do you surface a conflict rather than auto-merging?
  *Short answer:* When two edits touch the exact same field with different values — auto-picking would silently discard someone's intended change.

---

## Q4. How do you detect connectivity, and what's the pitfall?

### Short Answer

`@react-native-community/netinfo` reports connection type and reachability. The pitfall: `isConnected` means a network interface is active, not that *your API* is reachable — captive portals, VPN issues, or a backend outage all produce "connected" but failing.

### Deep Explanation

- NetInfo is the right tool for the UI-level "show an offline banner" decision — fast, no round trip.
- Treating `isConnected: true` as "sync will succeed" is a real bug class: attempting sync the moment connectivity returns, failing anyway, then either confusing the user or silently not retrying.
- Better: NetInfo as a cheap gate, but actual request success/failure as the source of truth driving retry/backoff.
- `isInternetReachable` attempts a real reachability check but is still best-effort heuristic.

### Follow-up / Cross Questions

- `isConnected` vs. `isInternetReachable`?
  *Short answer:* The former means a radio/interface is active with no guarantee of internet; the latter actively checks reachability but is still a heuristic that can disagree with your specific API.
- Why is request-outcome-driven retry more robust than NetInfo-event-driven?
  *Short answer:* It reacts to what actually happened rather than an interface-level proxy that can be true while requests fail, or false while they'd succeed.

---

## Q5. How would you architect a real-time feature like chat?

### Short Answer

WebSocket connection in a long-lived service layer (not tied to a screen's lifecycle), messages persisted locally for offline history, optimistic UI for sent messages, and reconnection with exponential backoff plus a "resync since last seen" step.

### Deep Explanation

- A socket in a screen's `useEffect` gets torn down on every navigation — wasteful and drops messages. Keep it in a singleton service or a root-level provider components subscribe to.
- Sending: append locally with a client-generated temp ID and "sending" status → transmit → replace with server-confirmed version (real ID) on ack, or mark failed with retry.
- Reconnection needs backoff (don't hammer a struggling server) *and* a catch-up request — a plain socket has no memory of what was missed while down.

### Follow-up / Cross Questions

- Why a client-generated temp ID rather than waiting for the server's?
  *Short answer:* Waiting defeats the optimistic-update responsiveness — the temp ID gives the UI a stable key immediately, swapped on confirmation.
- Risk of reconnecting without exponential backoff?
  *Short answer:* Immediate repeated retries during an outage add load exactly when the system can least handle it, and cause connection storms across many clients.

---

## Q6. What's React Query's role alongside offline-first?

### Short Answer

React Query manages *server state* — caching, background refetching, request deduplication, retry, staleness. It complements but doesn't replace an offline-first local database, which handles durable offline *writes* and conflict resolution.

### Deep Explanation

- Over a hand-rolled `useFetch`, it adds: dedup of identical in-flight queries across components, refetch on focus/reconnect, configurable stale/cache windows, built-in retry with backoff.
- Its cache is in-memory by default (persistable via a plugin), designed around server-as-truth with invalidation — not around durable, conflict-aware local writes.
- Mature division of labor: React Query for read-heavy server data, a local DB + sync queue for "must work fully offline including writes."

### Follow-up / Cross Questions

- Do two components calling the same query fire two requests?
  *Short answer:* No — React Query recognizes identical in-flight queries by key and shares one underlying request across all subscribers.
- Why isn't its cache enough for full offline writes?
  *Short answer:* It's built around refetch/invalidate server state, not durable queued mutations needing conflict-aware reconciliation later.

---

## Q7. How do you handle authentication token refresh cleanly?

### Short Answer

A response interceptor catches 401s, pauses outgoing requests, refreshes the token once, then replays the queued requests with the new token — critically, refreshing *once* even if several requests 401 simultaneously.

### Deep Explanation

- The naive version fires a refresh per failed request — several concurrent 401s trigger several refreshes, which can invalidate each other (with rotating refresh tokens) and log the user out.
- Correct: a module-level "refresh in flight" promise; concurrent 401s await the same promise rather than starting their own refresh.
- If refresh itself fails → clear the session and route to login (the auth navigator swap from `topics/navigation/react-navigation.md` Q9).
- Refresh token stored in Keychain/Keystore, never AsyncStorage.

### Follow-up / Cross Questions

- What breaks if three requests 401 at once and each triggers its own refresh?
  *Short answer:* With rotating refresh tokens, each refresh invalidates the previous one — the later ones fail and the user gets logged out despite having a valid session.
- Where should the refresh token live?
  *Short answer:* Keychain/Keystore — it's the longer-lived, higher-value credential (see `topics/security/mobile-security.md`).

---

## Q8. How do you handle request retries without making things worse?

### Short Answer

Exponential backoff with jitter, a bounded retry count, and — most importantly — only retrying *idempotent* operations. Blindly retrying a POST can double-charge a payment.

### Deep Explanation

- Backoff: 1s, 2s, 4s… so a struggling server isn't hammered. Jitter (randomized offset) prevents all clients retrying in lockstep after an outage.
- Retry GETs freely; retry POST/PATCH only with an idempotency key the server dedupes against (same principle as the sync queue in Q3).
- Don't retry 4xx client errors — a 400 or 403 won't succeed on retry; only 5xx and network-level failures are worth retrying.
- Surface failure to the user after bounded attempts rather than retrying silently forever.

### Follow-up / Cross Questions

- Why add jitter rather than plain exponential backoff?
  *Short answer:* Without it, every client that failed at the same moment retries at the same moments, re-creating the load spike that caused the outage.
- Which status codes are worth retrying?
  *Short answer:* 5xx and network-level failures; 4xx client errors (400/401/403/404) won't succeed on retry and should surface immediately.
