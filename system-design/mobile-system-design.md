# Mobile System Design

## Metadata

- Difficulty: Advanced
- Experience Level: 5–8 years
- Last Updated: 2026-08-07
- Source: Web-researched (2026 mobile system design interview guides) + practical knowledge. Builds on `topics/networking/`, `topics/node/`, `topics/performance/`. Full citations: `resources/curated-resources.md`.

---

## Q0. How do you structure *any* mobile system design answer?

### Short Answer

Clarify requirements and user journey → estimate scale and connectivity conditions → sketch client + backend architecture → deep-dive wherever the prompt actually stresses (offline/sync, state, push, security, performance). Narrate reasoning out loud throughout.

### Deep Explanation

- Mobile layers real client-side complexity onto normal system design: switching networks, device memory/battery limits, OS background execution limits, platform divergence.
- Open by clarifying: which platforms, offline required, real-time needed, push critical — designing before clarifying risks an elaborate answer to the wrong problem.
- A rough estimate (DAU × sessions × calls) justifies later decisions out loud: "10x spike during live events → sync needs backoff and graceful degradation."
- Standard sketch: **client** (UI, networking, local cache, sync engine, push handler) + **backend** (API gateway/BFF, CDN, auth, DB, notification service).

### Follow-up / Cross Questions

- Why do clarifying questions matter more here than generically?
  *Short answer:* Mobile-specific requirements (offline, real-time, platform) change the correct architecture enough that skipping them risks solving the wrong problem entirely.
- Example of a scale estimate justifying a decision?
  *Short answer:* 5% of 50M DAU uploading images (2.5M/day) with 10x event spikes justifies async queue-based upload processing over synchronous direct-to-DB handling.

---

## Q1. Design an offline-first architecture (e.g., a notes/task app that must fully work offline).

### Short Answer

Local DB is the source of truth the UI always reads from; every action writes locally and optimistically while a write-ahead queue records pending ops; a sync engine replays them on reconnect with backoff, version-based conflict detection, and explicit UI sync states.

### Deep Explanation

- Concrete walkthrough: user creates a task offline → written to SQLite/WatermelonDB immediately with a client temp ID → a "create task" op appended to the queue.
- On reconnect (NetInfo, with the reachability caveats from `topics/networking/` Q4): drain the queue, swap temp IDs for server IDs, mark ops complete only on confirmed response, retry transient failures with exponential backoff.
- Conflict resolution: last-write-wins for single-owner data; field-level version comparison with merge + manual prompt for genuine collisions.
- Platform wrinkle worth raising unprompted: iOS Background App Refresh limits and Android Doze restrict background sync — you need a "sync on foreground" path as fallback.

### Follow-up / Cross Questions

- Why a client-generated temp ID rather than waiting for the server's?
  *Short answer:* Waiting defeats the "works offline" promise — the temp ID makes the record immediately real and interactive, swapped transparently on sync.
- How would you extend this for collaborative editing?
  *Short answer:* Move to operational transforms or CRDTs that merge concurrent edits — a much larger investment, justified only for genuine multi-user concurrent editing.

---

## Q2. Design a real-time chat feature.

### Short Answer

WebSocket in a long-lived service layer for delivery, a durable server-side message store plus a local DB for offline history, optimistic sends with temp IDs reconciled on ack, and offline delivery via server-side per-recipient queuing plus a "since last seen" resync on reconnect.

### Deep Explanation

- Components: **WebSocket server** (persistent connections), **message queue** (decouples sender from possibly-offline recipient), **message store** (durable, makes history reconstructable), **presence service** (who's connected — an offline recipient needs a different path plus a push).
- Client: optimistic append with temp ID + "sending" status → swap on server ack → "delivered"/"read" from receipts.
- Easily forgotten: a reconnected socket has no memory of what was missed — request explicitly using a last-seen message ID or timestamp.
- Observability: track delivery latency, sync failures, offline-queue depth.

### Follow-up / Cross Questions

- Why a durable message store in addition to WebSocket delivery?
  *Short answer:* Socket delivery is ephemeral — without independent storage, a message to an offline recipient is simply lost, and history can't be reconstructed at all.
- How do you support read receipts without per-message state per recipient?
  *Short answer:* Track a per-conversation "last read message ID" per user and derive read status by comparing timestamps, instead of a read flag per message per recipient.

---

## Q3. Design an image feed with caching for fast loads and offline viewing.

### Short Answer

Layered memory cache (instant re-scroll, volatile) + disk cache (survives restarts, enables offline viewing), bounded pre-fetching ahead of scroll position, adaptive format/resolution per device, and a CDN in front of image storage.

### Deep Explanation

- Memory cache makes scrolling back up instant but is lost on background/kill — only disk cache delivers "view previously loaded content offline."
- Pre-fetch the next few items based on scroll position, bounded — don't pre-fetch the whole feed and waste bandwidth on content never reached.
- Serve WebP/AVIF and correctly-sized variants per device rather than scaling a 4K source client-side (wastes bandwidth, memory, decode time).
- CDN reduces latency via edge delivery and absorbs load that would otherwise hit origin storage per request.

### Follow-up / Cross Questions

- Why is memory caching alone insufficient for offline viewing?
  *Short answer:* It's lost whenever the OS reclaims the backgrounded app or the user force-quits — routine on mobile, so only disk cache survives to the next launch.
- Risk of unbounded pre-fetching?
  *Short answer:* Wasted bandwidth and battery on content the user scrolls past, plus competition with in-viewport loads — bound it to a small window ahead of scroll position.

---

## Q4. Design a push notification pipeline.

### Short Answer

A backend notification service formats and queues messages through APNs (iOS) / FCM (Android); device tokens are tracked through their full lifecycle; large broadcasts fan out via pub-sub rather than a synchronous loop; and because push is best-effort, critical content needs an in-app fallback.

### Deep Explanation

- Token lifecycle separates surface answers from experienced ones: tokens get reissued (reinstall, rotation), expire, or become invalid (permission revoked, uninstall). Delivery failures must prune dead tokens — repeatedly hitting them wastes resources and hurts sender reputation.
- Fan-out: looping synchronously over millions of tokens in the triggering request doesn't scale — route through Kafka/pub-sub so workers deliver asynchronously at a controlled rate.
- Client handling branches three ways: **foreground** (OS suppresses its banner — render in-app), **background** (handle the tap deep link), **killed** (cold launch reading the payload to know where to route).
- Push delivery is not guaranteed — battery optimization or network conditions can silently defer it. Critical items need polling/badge fallback.

### Follow-up / Cross Questions

- Why doesn't synchronous fan-out scale?
  *Short answer:* The triggering request would block until every token's delivery attempt completes and is fragile to any individual failure — a queue decouples the trigger from the much larger delivery work.
- Foreground vs. killed handling difference?
  *Short answer:* Foreground requires manually rendering an in-app alert since the OS suppresses its own; killed triggers a cold launch where startup logic must read the payload to route correctly.

---

## Q5. Design an infinite-scroll feed for React Native.

### Short Answer

Cursor-based pagination (not offset) → a data layer managing page state (`useInfiniteQuery` or equivalent) → `FlatList` virtualization → `onEndReached` with a lead threshold so the next page arrives before the user hits the bottom.

### Deep Explanation

- **Cursor over offset** is the detail to explain: offset pagination breaks when new items are inserted at the top mid-scroll — "page 2" shifts, producing duplicates or skips. Cursors point to "everything after this item," staying stable.
- `FlatList` virtualization bounds memory regardless of how many pages have accumulated in the underlying array (`topics/performance/flatlist-performance.md`).
- `onEndReachedThreshold` tuning: too early triggers wasted fetches on brief scroll gestures, too late shows a visible loading gap.
- Image loading per row ties into Q3's cache — rows scrolling into view should hit the same memory/disk cache, not re-fetch.

### Follow-up / Cross Questions

- Why does offset pagination break for a live feed?
  *Short answer:* It defines pages by position, so an insertion at the top shifts every item — "page 2" then repeats an already-shown item or skips one.
- Tradeoff of a high vs. low `onEndReachedThreshold`?
  *Short answer:* High triggers fetches on gestures that don't represent real intent to keep scrolling (wasted requests); low risks the user reaching the end before the next page arrives.

---

## Q6. Design the app architecture for a large-scale RN app with many teams.

### Short Answer

Feature-based modules with enforced boundaries: each feature exposes a public API (a navigator, hooks, maybe a provider) and hides everything else; the navigation graph is defined centrally but features register their own screens; cross-feature state flows through a thin shared layer, never direct imports.

### Deep Explanation

- Everyone says "feature folders" — interviewers want to hear how you *enforce* it: ESLint import restrictions, monorepo module boundaries, or codeowner-backed review.
- The test of a good boundary: you can delete an entire feature folder and only break its navigation registration.
- Shared layer options: an event bus, a global store slice, or context — chosen deliberately, not by accident of who imported whom first.
- At sufficient scale this is where microfrontends/Module Federation enters (`topics/microfrontends/`) — but only with a measured independent-deployment need, not by default.

### Follow-up / Cross Questions

- How do you actually enforce module boundaries rather than just documenting them?
  *Short answer:* ESLint import-restriction rules or monorepo package boundaries that make a cross-feature internal import a build failure, not a review comment.
- What's the concrete test of a well-bounded feature?
  *Short answer:* Deleting the feature folder breaks only its navigation registration — nothing else reached into its internals.

---

## Q7. How would you design for observability in a production mobile app?

### Short Answer

Crash reporting with symbolication (Sentry/Crashlytics), performance monitoring for cold start / TTI / dropped frames / slow API calls, custom event logging for silent failures, and trace IDs correlating client logs with backend logs — segmented by device, OS, and app version.

### Deep Explanation

- Measure *user-perceived* latency, not just backend response time — a fast API behind a slow render is still slow to the user.
- Segmentation is what makes data actionable: "cold start regressed" is noise; "cold start regressed on Android 11 mid-range devices in v4.2" is a bug report.
- Remote config / feature flags are part of observability tooling — they let you disable a broken feature without a store release.
- ANR rate (Android) and hang rate (iOS) deserve explicit tracking alongside crash rate; they're often worse for retention than crashes.

### Follow-up / Cross Questions

- Why track ANR/hang rate separately from crashes?
  *Short answer:* A frozen app often hurts retention more than a clean crash, and it won't appear in crash reporting at all.
- What makes a metric actionable rather than noise?
  *Short answer:* Segmentation by device class, OS version, and app version — an aggregate regression tells you nothing about where to look.
