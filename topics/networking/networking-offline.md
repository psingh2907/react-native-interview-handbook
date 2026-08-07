# Networking & Offline-First Architecture

> **Scope:** fetch/axios, request lifecycle management, websockets, caching/retry strategies, and offline-first sync — including the conflict-resolution question that's become a standard senior-level RN interview probe.
>
> **Sourcing note:** Grounded in live web research this session — [Vincent Asscher's 2026 RN interview questions guide](https://dev.to/asscher/56-react-native-interview-questions-junior-to-senior-2026-234e) covers offline-first and networking directly and in detail; explanations and examples below are written fresh for this repo, informed by that research plus this repo's existing React scenario-question patterns (`topics/react/react-scenario-questions.md` Q3, Q18 cover the base fetch/AbortController mechanics this file builds on).

---

## 1. `fetch` vs `axios` in a React Native app — what's the real decision, beyond "axios has more features"?

**Short Answer:** `fetch` is built in, spec-compliant, and sufficient for straightforward request/response needs. `axios` adds request/response interceptors, automatic JSON transformation, built-in request cancellation via a simpler API (historically — `fetch` now has `AbortController` too), and — critically for RN specifically — more consistent timeout handling, since `fetch` has no native timeout option at all and requires manually racing it against a timer or `AbortController`.

**Deep Explanation:**
The single most concrete RN-specific gap: `fetch` provides no built-in request timeout — a hung request just hangs indefinitely unless you wire up `AbortController` with a `setTimeout` yourself (see the pattern in `topics/react/react-scenario-questions.md` Q18, which does exactly this for cancellation, extendable to timeouts). `axios` exposes a `timeout` config option directly. Interceptors are the other frequently-cited reason teams reach for axios in larger apps: a single `axios.interceptors.request.use(...)` can attach an auth header to every outgoing request app-wide, and a response interceptor can centrally catch 401s and trigger a token refresh — without that centralization, the same logic has to be duplicated at every individual call site using raw `fetch`.

The honest tradeoff: for a small app or a team that wants zero extra dependencies, `fetch` plus a small wrapper function (handling timeout, JSON parsing, and error normalization once) covers most of what axios buys you, at the cost of building that wrapper yourself. For anything with meaningful API surface, centralized auth handling, or a need for request/response interceptors, `axios` (or a fetch-based client library like `ky`) removes real boilerplate.

**Follow-up/Cross Questions:**
- How would you implement a request timeout using plain `fetch` without axios?
  *Short answer:* Create an `AbortController`, pass its `signal` to `fetch`, and call `controller.abort()` from a `setTimeout` scheduled for the timeout duration — clearing that timeout if the request resolves first, exactly like the cancellation pattern in `topics/react/react-scenario-questions.md` Q18 but triggered by a timer instead of a dependency change.
- What's a concrete failure mode of duplicating auth-header logic at every `fetch` call site instead of centralizing it via an interceptor?
  *Short answer:* A new API call added by a teammate who forgets to attach the auth header fails silently with a 401 that's easy to misdiagnose as a backend bug, whereas a single interceptor guarantees every request gets the header with no per-call-site discipline required.

---

## 2. What does "offline-first" actually mean architecturally, and how is it different from just "handling network errors gracefully"?

**Short Answer:** Offline-first means local storage is the primary source of truth the UI always reads from — the app is fully functional (reading and, ideally, writing) with zero network connectivity, and syncing with the server is a background concern layered on top, not a precondition for the UI to work at all. "Handling network errors gracefully" (retry buttons, error toasts) is a much weaker property — the app is still fundamentally *online-first*, just with better error UX when the network fails.

**Deep Explanation:**
In an online-first app, a failed request means the user sees an error state and has to retry once connectivity returns — the UI's data is only ever as fresh as the last successful request, and offline periods are genuinely degraded experiences. In an offline-first app, data is cached locally (SQLite, WatermelonDB, or MMKV for simpler key-value needs), the UI reads from that local store unconditionally, writes are applied optimistically to the local store immediately and queued for sync, and a background process reconciles the local queue against the server whenever connectivity is available (detected via `NetInfo`). The user can keep working — reading cached data, making edits that queue up — through an entire offline period with no degraded experience until sync actually needs to happen.

This is a meaningfully bigger architectural commitment, not just an error-handling pattern: it requires a real local database, a sync queue, conflict resolution (Q3), and UI states that clearly communicate sync status (synced / syncing / offline with N pending changes) so users aren't confused about whether their actions "really" happened yet.

**Follow-up/Cross Questions:**
- Why is a local database (SQLite/WatermelonDB) usually necessary for genuine offline-first, rather than AsyncStorage?
  *Short answer:* Offline-first apps typically need to query, filter, and paginate cached data the same way they would from a server, which requires real indexing and query capability that AsyncStorage's flat key-value model doesn't provide — see `topics/fundamentals/react-native-fundamentals.md` Q4 for the broader AsyncStorage-vs-database tradeoff.
- What UI signal should distinguish "this write succeeded" from "this write is queued but not yet synced" in an offline-first app?
  *Short answer:* A visible sync-status indicator (per-item or global) — e.g., a small pending/clock icon on unsynced items, or a banner showing "N changes pending sync" — so users aren't misled into thinking a locally-applied optimistic update has actually reached the server.

---

## 3. How do you handle conflict resolution when syncing offline changes back to the server — what are the actual strategies, and which is realistic for most mobile apps?

**Short Answer:** Last-write-wins is the simplest strategy (whichever change reaches the server last overwrites the other) but silently loses data when two devices edited the same record while both offline. Operational transforms (the technique behind Google Docs-style real-time collaborative editing) preserve intent precisely but are genuinely complex to implement correctly. For most mobile apps, the practical middle ground is: version each record server-side, detect conflicts on sync by comparing versions, auto-merge non-overlapping field changes where possible, and surface genuine conflicts to the user for manual resolution when auto-merge can't safely decide.

**Deep Explanation:**
Last-write-wins is tempting because it requires no extra infrastructure — the server just accepts whatever arrives last — but it means if a user edits a record offline on their phone, and edits the *same* record from a different device before reconnecting, one of those edits is silently discarded with no warning to either party. That's an acceptable risk for low-stakes data (a UI preference) and an unacceptable one for anything a user would consider "their work" (a form submission, an edited document).

The versioned/field-level-merge middle ground: each record carries a version number or timestamp; on sync, the server compares the incoming change's base version against its current version. If they match, no conflict — apply cleanly and bump the version. If they don't match, the server (or client) attempts a field-level merge: if the offline edit and the server's current state touched different fields, merge both changes non-destructively; if they touched the *same* field, that's a genuine conflict requiring either a resolution policy (e.g., "server wins for this field type") or a UI prompt showing the user both versions and letting them choose. A critical, easy-to-miss detail: the sync queue itself needs to be idempotent — a retried sync request (after a dropped connection mid-sync, for example) must not apply the same change twice and create duplicates, which usually means the client attaches a unique operation ID the server can deduplicate against.

**Follow-up/Cross Questions:**
- Why does the sync queue specifically need to be idempotent, and what breaks if it isn't?
  *Short answer:* A sync operation can be retried after a network drop without the client knowing whether the server actually received and applied it the first time — without a unique operation ID for the server to deduplicate against, a retried "add item to cart" or "increment counter" operation could silently apply twice.
- When would you choose to surface a conflict to the user directly rather than attempting an automatic merge?
  *Short answer:* When two edits touch the exact same field (not just the same record) with genuinely different values, where an automatic pick would silently discard one user's intended change — that's the case where a manual "keep mine / keep theirs / merge" prompt is safer than guessing.

---

## 4. How do you detect and react to connectivity changes in React Native, and what's the pitfall of relying on it too literally?

**Short Answer:** `@react-native-community/netinfo`'s `NetInfo.addEventListener` and `NetInfo.fetch()` report connection type and reachability. The pitfall: `isConnected` reflects whether the device has a network *interface* active (Wi-Fi/cellular radio on), which is not the same guarantee as "requests to your specific API will actually succeed" — captive portals, VPN misconfigurations, or your backend being down all produce a "connected" device that still can't reach your server.

**Deep Explanation:**
`NetInfo` is the right tool for the UI-level decision "should we show an offline banner and switch to reading from local cache" — it's fast, doesn't require a real network round trip, and is the standard library for this in RN. But treating `isConnected: true` as "the sync request will succeed" leads to a real, common bug class: attempting a sync the moment `NetInfo` reports connectivity, having it fail anyway (captive Wi-Fi portal requiring login, DNS issues, backend outage), and either surfacing a confusing error or — worse — silently failing without retry.

The more robust pattern layers both signals: use `NetInfo` for the fast, cheap "should we even attempt this" gate, but treat actual request success/failure as the real source of truth for whether sync worked, with retry/backoff logic driven by request outcomes rather than solely by `NetInfo` state changes. `NetInfo`'s `isInternetReachable` field (distinct from `isConnected`) attempts to address this gap by actually pinging a reachability endpoint, but it's inherently a best-effort heuristic, not a guarantee.

**Follow-up/Cross Questions:**
- What's the difference between `NetInfo`'s `isConnected` and `isInternetReachable` fields specifically?
  *Short answer:* `isConnected` reflects whether a network interface is active (Wi-Fi/cellular radio on) with no guarantee of actual internet access; `isInternetReachable` attempts an active reachability check to determine if the internet is genuinely accessible, but is inherently a heuristic that can still be wrong (e.g., a reachable-but-different endpoint than your actual API).
- Why is request-outcome-driven retry logic considered more robust than purely `NetInfo`-event-driven sync triggering?
  *Short answer:* It reacts to what actually happened (a request genuinely succeeded or failed) rather than an interface-level proxy signal that can be true while requests still fail or false while requests would actually succeed, avoiding both false-positive sync attempts and missed opportunities to retry.

---

## 5. How would you implement a real-time feature (like chat) on top of a websocket connection in RN, architecturally?

**Short Answer:** Manage the websocket connection in a dedicated service layer, not tied to any individual component's lifecycle, so it survives navigation and component unmounts. Persist incoming messages to a local database for offline access and history, apply optimistic UI updates for sent messages (show immediately, reconcile with server confirmation), and handle reconnection with an automatic backoff strategy plus a way to resync any messages missed while disconnected.

**Deep Explanation:**
A websocket connection tied to a single screen component's `useEffect` gets torn down and recreated every time that screen mounts/unmounts, which is both wasteful and drops messages during the gap. The more robust architecture keeps the connection alive in a singleton service (or a context provider mounted near the app root) that components subscribe to for updates, independent of their own mount/unmount cycles — the same "extract shared logic out of component lifecycle" principle behind custom hooks (`topics/react/react-core-concepts.md` Q15), just applied to a longer-lived connection instead of per-component state.

For the chat-specific pattern: send a message by immediately appending it to local state/database with a "sending" status (optimistic update) and a client-generated temporary ID, transmit it over the socket, and reconcile — replacing the temporary entry with the server-confirmed version (including the real server-assigned ID) once an acknowledgment arrives, or marking it failed with a retry option if it doesn't. Reconnection needs exponential backoff (don't hammer the server with immediate retries on every drop) and, critically, a way to catch up on messages sent by others while disconnected — typically a "since last seen message ID/timestamp" resync request issued on reconnect, since a plain websocket has no memory of what was missed while it was down.

**Follow-up/Cross Questions:**
- Why does message reconciliation need a client-generated temporary ID rather than just waiting for the server's response before showing anything?
  *Short answer:* Waiting for server confirmation before showing the message defeats the "optimistic update" responsiveness the pattern is meant to provide — showing it immediately under a temporary ID lets the UI feel instant while still giving you a stable key to swap in the real server-assigned data once it arrives.
- What's the risk of retrying a dropped websocket connection without exponential backoff?
  *Short answer:* Immediate, repeated reconnection attempts during a server outage or degraded network condition add load exactly when the system is least able to handle it, and can contribute to connection storms across many clients reconnecting simultaneously — backoff spreads and reduces that retry pressure over time.

---

## 6. What's the role of a library like React Query / TanStack Query in this picture, and how does it relate to the offline-first architecture above?

**Short Answer:** React Query manages *server state* specifically — caching, background refetching, request deduplication, retry logic, and stale-data invalidation for data that originates from and is owned by a server. It's a complementary layer to (not a replacement for) an offline-first local database: React Query's cache is typically in-memory and query-key based, whereas true offline-first persistence and conflict resolution (Q2, Q3) usually still needs a dedicated local database for data that must survive app restarts and support genuine offline writes.

**Deep Explanation:**
Without React Query, the custom `useFetch` pattern from `topics/react/react-scenario-questions.md` Q16 covers the basics (loading/error/data state, cancellation) but leaves out things React Query provides by default: automatic deduplication of identical simultaneous requests across components, background refetching on window/app focus or reconnect, configurable staleness/cache-time windows, and built-in retry with backoff — exactly the gaps that scenario file's own follow-up answer calls out as "what's missing for production-grade."

For a fully offline-first app, React Query's default in-memory cache alone isn't enough — it can be paired with a persistence plugin to survive app restarts, but genuine offline *writes* (queuing a mutation while offline and syncing later with conflict resolution) is a different, more involved problem than React Query solves out of the box; that's still the local-database-plus-sync-queue architecture from Q2/Q3. The realistic division of labor in a mature RN app: React Query (or SWR) for "read-heavy server data with smart caching," a dedicated local database plus sync queue for "must work fully offline, including writes."

**Follow-up/Cross Questions:**
- Does React Query's request deduplication mean two components calling the same query simultaneously trigger two network requests?
  *Short answer:* No — React Query recognizes identical in-flight queries by their query key and shares a single underlying request across all subscribing components, resolving all of them from that one response instead of firing duplicate network calls.
- Why isn't React Query's cache alone sufficient for the "app fully works with zero connectivity, including making edits" requirement from Q2?
  *Short answer:* Its cache is designed around server state being the source of truth that gets refetched/invalidated, not around durable, conflict-aware local writes that need to queue and later reconcile with the server — that's a fundamentally different persistence and sync model than a request-caching library is built to provide.
