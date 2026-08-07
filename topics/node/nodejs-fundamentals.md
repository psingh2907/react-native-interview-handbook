# Node.js for React Native Developers

## Metadata

- Difficulty: Intermediate
- Experience Level: 3–8 years
- Last Updated: 2026-08-07
- Source: Web-researched (2026 Node.js interview guides + a production BFF-pattern guide) & practical knowledge. Full citations: `resources/curated-resources.md`.

---

## Q1. Why is Node.js "non-blocking" and "event-driven," and what does the event loop do?

### Short Answer

JS runs on a single main thread, but I/O is delegated to the OS or libuv's thread pool so that thread is never blocked waiting. The event loop picks up completed callbacks once the stack is empty, cycling through phases: timers, pending callbacks, poll, check, close.

### Deep Explanation

- Same model as the browser event loop (`topics/javascript/javascript-fundamentals.md` Q2), applied to a server runtime.
- `fs.readFile(path, cb)` hands the read off and returns immediately — the loop keeps serving other requests until the callback is queued.
- Phase detail that gets tested: **poll** handles most I/O callbacks; **check** runs `setImmediate`; **timers** runs elapsed `setTimeout`/`setInterval`.
- Gotcha: `setTimeout(fn,0)` vs. `setImmediate(fn)` ordering is unspecified from the main module, but *inside an I/O callback* `setImmediate` always wins — poll proceeds to check before cycling back to timers.

### Follow-up / Cross Questions

- Why does file I/O need the thread pool but network I/O usually doesn't?
  *Short answer:* Most OSes provide genuinely async network socket APIs libuv uses directly, but filesystem APIs are often blocking at the OS level, so libuv simulates async with background threads.
- Why is `setImmediate` guaranteed before `setTimeout(fn,0)` inside an I/O callback?
  *Short answer:* The I/O callback runs in the poll phase, and the loop proceeds poll → check (`setImmediate`) before cycling back to timers — pure phase ordering, not priority.

---

## Q2. What are streams, what is backpressure, and how do you handle it?

### Short Answer

Streams process data in chunks instead of loading it all into memory. Backpressure is a writable destination that can't keep up with the readable source — unhandled, data buffers unboundedly and can crash the process. Fix: `.pipe()` or `stream.pipeline()`, which coordinate pause/resume automatically.

### Deep Explanation

- `fs.readFile` on a multi-GB file holds the whole thing in memory; `createReadStream` emits manageable chunks.
- `writable.write()` returns `false` when its internal buffer exceeds a threshold; the writable later emits `'drain'` when ready for more.
- Wiring `pause()`/`resume()` around that manually is real, easy-to-get-wrong bookkeeping.
- `pipeline()` is preferred over plain `.pipe()` — it propagates errors and cleans up every stream in the chain, which `.pipe()` historically handled poorly.

### Follow-up / Cross Questions

- Failure mode of ignoring backpressure?
  *Short answer:* Unconsumed data accumulates in the writable's internal buffer faster than it flushes, growing memory without bound until an out-of-memory crash.
- Why `pipeline()` over `.pipe()`?
  *Short answer:* It propagates errors and ensures all streams are properly destroyed on failure, avoiding the resource leaks and unhandled errors plain `.pipe()` chains are prone to.

---

## Q3. Express vs. Fastify vs. NestJS — decision framework?

### Short Answer

Express: minimal, huge ecosystem, fine for small services or existing codebases. Fastify: highest throughput, schema-driven validation — right when the server itself is the bottleneck. NestJS: opinionated structure, DI, TypeScript-first — the default for larger product teams, at some throughput cost that rarely matters.

### Deep Explanation

- Not "which is best" — which tradeoff matches this team and workload.
- NestJS's enforced modules/DI pay off with many engineers rotating through a long-lived codebase (navigability, mockable providers for testing); a small stable team moves faster without that ceremony.
- Fastify matters for high fan-in workloads doing cheap per-request work, where framework overhead is a real proportion of latency.
- For most services — BFFs especially — downstream latency dominates, so raw framework throughput isn't the bottleneck.

### Follow-up / Cross Questions

- Why does NestJS's structure matter more for a large team?
  *Short answer:* Consistent enforced patterns (where logic lives, how dependencies wire, how to mock for tests) reduce onboarding friction and architectural drift that a small team doesn't suffer from.
- When does framework throughput actually become the bottleneck?
  *Short answer:* Very high request volume doing cheap per-request work (warm-cache reads), where per-request framework overhead is a large share of total latency.

---

## Q4. How does JWT auth work, and what's the standard token pattern?

### Short Answer

A signed token carrying claims (user ID, roles, expiry) that any server with the key can verify without a DB lookup. Standard pattern: short-lived access tokens plus a longer-lived refresh token stored more securely (httpOnly cookie on web, Keychain/Keystore on mobile).

### Deep Explanation

- Value: statelessness — any horizontally-scaled instance verifies the signature locally, no shared session store.
- Cost: a valid token stays valid until expiry — no cheap immediate server-side revocation, which is exactly why short expiry windows matter.
- RBAC claims (`roles`/`permissions`) let a server authorize without a permissions lookup, but embedded permissions go stale until the token expires.
- Revocation options if you need it: a denylist (reintroduces stateful lookup) or accepting the staleness window.

### Follow-up / Cross Questions

- Why can't a JWT be cheaply revoked like a session?
  *Short answer:* Validity comes from the signature and expiry claim, verified independently — there's no central record to delete, so revocation needs a denylist or waiting out expiry.
- Why is the refresh token stored more securely than the access token?
  *Short answer:* It's longer-lived and higher-value — compromising it mints fresh access tokens over a long window, while a leaked access token expires quickly on its own.

---

## Q5. REST vs. GraphQL — what's the mobile-specific tradeoff?

### Short Answer

REST's fixed response shapes cause over-fetching (unused fields) and under-fetching (multiple round trips). GraphQL lets the client request exactly what it renders in one query — valuable on mobile where payload size and round-trip count both directly hurt perceived performance. Cost: backend complexity and less straightforward caching.

### Deep Explanation

- Over-fetching: a header component hitting `GET /users/:id` receives a full profile object it doesn't use.
- Under-fetching: a dashboard needing profile + orders + notifications means three round trips, each with real cellular latency.
- GraphQL collapses both, but: REST's `GET` responses cache trivially in CDNs/proxies by URL, while GraphQL's single-endpoint POST model needs a custom caching strategy.
- Backend cost: resolver design and avoiding N+1 queries (typically via DataLoader batching).

### Follow-up / Cross Questions

- Why does round-trip reduction matter more on mobile?
  *Short answer:* Cellular per-request latency is higher and more variable than broadband, so collapsing several calls saves proportionally more perceived load time.
- What's the N+1 problem in a resolver?
  *Short answer:* Resolving a list of N items where each item's resolver independently queries related data produces 1 + N queries — solved by batching those lookups (e.g., DataLoader).

---

## Q6. What is the BFF pattern, and why is it relevant to an RN career specifically?

### Short Answer

A thin, client-specific backend — one per client surface — that aggregates, shapes, and authenticates calls to downstream microservices so the client makes one call and gets exactly what it renders. Relevant because the current standard has the *client team* owning its own BFF, in the app's monorepo.

### Deep Explanation

- Without it, a mobile dashboard needing profile + orders + featured items + billing calls four or five services directly, each with its own auth and error handling, over a cellular link where every round trip is expensive.
- With it: one endpoint fans out server-side (fast internal hops), shapes the result to exactly the fields the screen renders. Real production numbers show ~482 KB collapsing to ~54 KB purely from shaping.
- Ownership model matters for your career: the mobile team writes and owns the Mobile BFF (typically Node/TS, sharing the app's language) — so senior RN roles increasingly expect real backend competence here.

### Follow-up / Cross Questions

- Why is "the BFF calculates a discount" an anti-pattern?
  *Short answer:* Domain logic needs one canonical home — implementing it in the BFF means each client's BFF may reimplement it differently, exactly the drift the pattern prevents.
- Why is "one BFF for web and mobile" a known failure mode?
  *Short answer:* Their rendering needs, payload sensitivities, and release cadences differ — a shared BFF accumulates optional params and conditional shaping until it degenerates into a bloated generic gateway.

---

## Q7. How should a BFF handle authentication?

### Short Answer

Validate the inbound user token once at the BFF edge, then exchange it for a short-lived internal service token for downstream calls — never proxy the raw user token deep into the service mesh.

### Deep Explanation

- Proxying the raw token multiplies the places that credential exists and could leak or be misused.
- Edge exchange bounds both the token's lifetime and its blast radius if any single downstream service is compromised.
- The BFF is also the natural place for per-user rate limiting and response caching, because it's the one layer that knows both *who* the user is and *what* this specific client needs.
- Gateway-level rate limits are too coarse — they shed by IP and miss the abusive authenticated client.

### Follow-up / Cross Questions

- Why exchange rather than forward the user token?
  *Short answer:* It limits the sensitive credential's lifetime and scope, so a compromised downstream service can't reuse a long-lived user token elsewhere.
- Why rate limit at the BFF rather than the gateway?
  *Short answer:* Only the BFF knows the authenticated user — gateway limits shed by IP and miss an abusive authenticated client entirely.

---

## Q8. What are the common ways a Node service leaks memory or degrades under load?

### Short Answer

Unbounded caches, event listeners never removed, closures capturing large objects, and blocking the event loop with synchronous CPU work — the last one degrades every concurrent request, not just the offending one.

### Deep Explanation

- Blocking the loop is the uniquely Node-shaped failure: one synchronous JSON parse of a huge payload, or a sync crypto call, stalls *all* in-flight requests since there's one thread serving them.
- Unbounded in-memory caches grow forever without an eviction policy — add LRU bounds (see `coding-questions/build-from-scratch.md` Q8).
- Listeners on long-lived emitters accumulate if never removed; Node's `MaxListenersExceededWarning` is the early signal.
- Offload genuine CPU work to worker threads or a separate service rather than doing it inline.

### Follow-up / Cross Questions

- Why is blocking the event loop worse in Node than in a thread-per-request server?
  *Short answer:* One thread serves all concurrent requests, so a single synchronous operation stalls every in-flight request rather than just its own.
- Where should genuine CPU-heavy work go?
  *Short answer:* Worker threads or a separate service — anything keeping it off the main event loop so request handling stays responsive.
