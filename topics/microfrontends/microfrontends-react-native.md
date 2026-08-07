# Microfrontends for React Native (Module Federation / Super Apps)

## Metadata

- Difficulty: Advanced
- Experience Level: 5–8 years
- Last Updated: 2026-08-07
- Source: Re.Pack documentation, Callstack engineering blog (Module Federation 2 / Re.Pack 5), applied to a React Native context

## Why this section exists

This is a newer, more architecture-and-org-design-flavored topic than most of this repo — expect it in senior/staff-leaning interviews, especially at companies running "super apps" or large product platforms with multiple feature teams shipping into one mobile binary. You listed Callstack tooling on your resume, so an interviewer may reasonably probe whether you understand Module Federation conceptually even if you haven't shipped it yet.

---

## Q1. What does "microfrontends" / Module Federation actually mean in a React Native context, and how is it different from the web version of the same idea?

### Short Answer

A **host** app (the one shipped through the App Store/Play Store) dynamically loads **remotes** — separately built JavaScript modules owned by other teams — at runtime. The key difference from web: mobile has a hard native-binary boundary that web federation doesn't have. A remote can only use native capabilities the host binary already ships with; it cannot add new native code without a full app-store release.

### Deep Explanation

- **Host**: owns the native shell, app startup, navigation frame, authentication state, shared providers, analytics, crash reporting, native dependencies, and the runtime contract remotes must conform to.
- **Remote**: a separately built JS module exposing a feature, screen, navigator, or product area (e.g., a checkout remote owned by the commerce team, a rewards remote owned by the loyalty team).
- After install, a remote can rely only on JavaScript/Hermes bytecode plus native capabilities that already exist in the host binary — it cannot dynamically add native code. Web Module Federation has no equivalent constraint, since a browser can load arbitrary new JS with full DOM access at any time.
- The user still opens one app; the organization gets smaller, independently releasable delivery units inside it.

### Follow-up / Cross Questions

- Why can't a remote introduce a brand-new native module without a store release, even though it can ship new JS anytime?
  *Short answer:* Native code must be compiled into the app binary at build time and go through app-store review/signing — there's no mechanism for a remote to inject new compiled native code into an already-installed app.
- What does this constraint imply about how far ahead the host team needs to think about native capabilities remotes might eventually need?
  *Short answer:* The platform team needs to anticipate and ship native capabilities remotes might need in advance, or maintain a reasonably fast host release cadence for adding new native modules — remote teams can't unilaterally add native functionality on their own timeline.

---

## Q2. Your resume shows you shipped OTA updates via CodePush at two companies. How is Module Federation different from CodePush, and when would you reach for one over the other?

### Short Answer

CodePush/OTA ships a new version of the **entire JS bundle** for the whole app, still as one release unit — every user eventually gets the same new bundle. Module Federation gives **independent, per-module** release units: the commerce team can ship a checkout change without touching or redeploying the rewards team's remote at all.

### Deep Explanation

- CodePush solves "how do we ship a JS-only fix without an app-store review cycle" — but it's still a single coordinated release for the whole app; if two teams both need to ship JS changes, they still typically flow through the same OTA release process and bundle.
- Module Federation solves a different, org-level problem: "how do multiple teams with different roadmaps and release cadences ship independently, without waiting on each other, and without one team's bug blocking another team's release."
- They're not mutually exclusive — a federated architecture can still use OTA-style delivery for the host shell itself, while each remote has its own independent publish pipeline.
- A good interview answer distinguishes the *problem* each tool solves rather than treating them as competing options: CodePush is a release-velocity tool for JS-only fixes; Module Federation is an org-design/ownership tool for independent runtime delivery. Conflating them is a common mistake that signals surface-level understanding.

### Follow-up / Cross Questions

- Could a team misuse Module Federation to solve a problem CodePush already solves? What would that look like, and why would it be over-engineering?
  *Short answer:* If the real need is just “ship a JS fix without app-store review” for a single-team app, adopting full runtime federation (with its versioning, monitoring, and rollback overhead) is over-engineering — CodePush-style OTA alone solves that more simply.
- If your host app itself needs a hotfix, does that still require a full store release, or can the host shell also be OTA-updated?
  *Short answer:* The host shell's JS can still be updated via OTA/CodePush-style delivery for JS-only fixes; only new native capabilities in the host require a full store release.

---

## Q3. What is Re.Pack, and why would a team replace Metro with it to enable this architecture?

### Short Answer

Re.Pack is a React Native bundler (built on Rspack, drawing on the Webpack ecosystem) that acts as a drop-in-ish replacement for Metro, adding support for real code splitting and Module Federation 2 (via `ModuleFederationPluginV2`) — capabilities Metro's single-bundle-per-release model doesn't provide.

### Deep Explanation

- Metro release builds produce **one JavaScript bundle**; even `import()`-style dynamic imports in Metro are closer to lazy *evaluation* of code already in that single bundle, not true separately-loadable chunks.
- Re.Pack, being Webpack/Rspack-based, supports genuine code splitting (separate chunks fetched on demand) and Module Federation (separately built remotes resolved and loaded at runtime) — the actual mechanism federation depends on.
- Re.Pack handles React-Native-specific concerns Webpack alone wouldn't know about: RN-specific module resolution (platform-specific file extensions like `.ios.js`/`.android.js`), RN runtime plugins, and shared React/React Native dependency configuration between host and remotes.
- As of Re.Pack 5, it's built on Rspack rather than plain Webpack, which the maintainers report as a substantial build-performance improvement over the earlier Webpack-based versions.

### Follow-up / Cross Questions

- What would break if a team tried to bring standard Webpack Module Federation configs (written for a web app) directly into a React Native project without a tool like Re.Pack?
  *Short answer:* Metro doesn't support Module Federation's runtime chunk loading at all, and even raw Webpack would miss RN-specific module resolution (platform-specific file extensions like `.ios.js`/`.android.js`) and RN runtime integration that Re.Pack specifically provides.
- Why does bundler choice matter this much for an architecture decision — isn't this "just tooling"?
  *Short answer:* The entire federation mechanism (separately built, runtime-loadable JS chunks resolved dynamically) depends on bundler-level support — Metro's single-bundle model makes true runtime composition impossible without switching bundlers.

---

## Q4. A team says "we want Module Federation because our codebase is too big and multiple teams keep blocking each other." Is that the right diagnosis? What questions would you ask before agreeing?

### Short Answer

Not necessarily — "codebase too big" and "teams block each other in one release cycle" are different problems with different fixes. A large-but-well-owned codebase with clean boundaries and good CI might just need better package/ownership discipline, not runtime federation. Module Federation specifically addresses *release coupling* — independently owned product areas being forced through the same release cadence — not code size by itself.

### Deep Explanation

Three distinct tools solve three distinct problems, and conflating them is the most common mistake:

| Need | Right tool | Why |
|---|---|---|
| Reuse: shared UI components, design tokens, API clients, utility functions across teams | Shared packages / workspaces (Nx, Turborepo, Yarn/PNPM workspaces) | Build-time sharing — a team bumps a package version, the consuming app rebuilds and ships it through its normal release |
| Performance: defer non-critical JS, reduce startup work inside one app | Code splitting (real chunks with Re.Pack, or lazy evaluation with Metro) | The goal is faster startup within one release unit, not independent ownership |
| Independent runtime ownership: teams need to ship JS changes to their product area without waiting on unrelated teams | Module Federation | The problem is release *coupling*, not code reuse or startup performance |

If the actual complaint is "our codebase feels too big," the fix is usually better ownership boundaries, package structure, CI, and release discipline — adding runtime federation on top of unclear ownership doesn't create clean boundaries, it just adds runtime failure modes on top of an already-unclear problem.

### Follow-up / Cross Questions

- Give an example of a team that adopted Module Federation and shouldn't have. What would you expect to go wrong for them?
  *Short answer:* A small team with one clear codebase and no genuine multi-team release coupling problem — they'd see added operational complexity (monitoring, versioning, rollback) without a corresponding release-velocity benefit.
- How would you tell, in a real org, whether the actual bottleneck is release coupling vs. something else (bad CI, unclear code ownership, too few reviewers)?
  *Short answer:* Look at whether teams are specifically blocked waiting for unrelated teams' code to be ready in the same release, vs. general complaints about codebase size, CI speed, or review bottlenecks — the former points to release coupling, the latter to different root causes.

---

## Q5. What new failure modes does a federated architecture introduce that a normal monolithic RN app doesn't have to think about?

### Short Answer

A remote can be unavailable, slow, version-incompatible with the host, or broken independently of the host app's own health — these become real product concerns (fallback UI, retry, rollback, monitoring), not edge cases, because a remote failing doesn't necessarily mean the host app crashed.

### Deep Explanation

Teams adopting this pattern need to explicitly own:

- **Fallback UI** when a remote fails to load (network failure, incompatible version, server-side federation config error).
- **Retry behavior and cache policy** for remote resolution — is a failed remote retried immediately, backed off, or does it fall back permanently for that session?
- **Compatibility checks** between host and remote versions — an old, un-updated host app in the wild trying to load a newer remote that assumes a contract the old host doesn't provide.
- **Rollback paths** for a bad remote release — since remotes ship independently, a broken remote release needs its own rollback mechanism, separate from the host app's release process.
- **Monitoring**: load time, crash rate, and error rate need to be trackable per-remote, not just app-wide, so a team can tell whether a regression is theirs or another team's.
- **Native dependency governance**: if a remote assumes a native module the currently-installed host version doesn't have (because the user hasn't updated), that's a runtime failure specific to federation, not something a monolithic app has to reason about at all.

### Follow-up / Cross Questions

- A user is on an old host app version (hasn't updated in 6 months) and a remote ships assuming a newer native capability. What actually happens, and whose responsibility is it to prevent a crash?
  *Short answer:* The remote's call into a native module the old host doesn't have fails at runtime; it's the remote team's responsibility to version-gate against declared supported host versions, and the platform team's responsibility to expose a way for remotes to check host capabilities before calling them.
- How would you design a fallback UI strategy that doesn't just show a generic error for every possible remote failure mode?
  *Short answer:* Design fallback states per failure category (network unavailable, version incompatible, remote crashed) with contextually appropriate messaging/retry actions for each, rather than one catch-all error screen.

---

## Q6. Walk through what "version alignment" means in this architecture and why it's stricter than a typical monorepo dependency-sharing problem.

### Short Answer

React, React Native itself, and any native dependency versions must stay aligned across the host and every remote it loads — unlike web Module Federation, mismatched React versions between host and remote isn't just a "might cause subtle bugs" risk, it can break the RN runtime the remote is executing inside of, since remotes don't bring their own React Native runtime — they run inside the host's.

### Deep Explanation

- A remote doesn't ship its own copy of React Native's native runtime; it executes inside whatever runtime the currently-installed host binary provides. If a remote was built against a React version incompatible with what the host shares, you get runtime errors, not just type mismatches.
- Shared dependencies (React, React Native, navigation library, design system) typically need to be configured as "shared singletons" in the Module Federation config, similar to how web Module Federation handles shared React instances — but the mobile stakes are higher because there's no page reload to recover from a mismatch; the whole app session is affected.
- This is also why the native-dependency constraint from Q1 matters so much here: even if JS-level version alignment is handled correctly, a remote assuming a native module that isn't in the currently-installed host binary is a failure mode version alignment tooling alone doesn't catch — it requires explicit compatibility/contract checks against the host's actual shipped capabilities.

### Follow-up / Cross Questions

- How would you detect, before a remote ships, that it's about to be published against an incompatible host contract?
  *Short answer:* Automated contract tests run in CI against a mocked or versioned host API surface, failing the build if a remote's assumptions no longer match the declared host contract.
- What's a "contract test" in this context, and why do teams need it in addition to normal unit/integration tests?
  *Short answer:* A test that specifically verifies the shape/behavior of the interface between host and remote (navigation API, auth context shape) stays consistent — unit and integration tests validate a remote in isolation or in one combination, but neither systematically guards the boundary contract itself across versions.

---

## Q7. When is Module Federation actually a good fit for a React Native app, and when should a team avoid it?

### Short Answer

Good fit: multiple teams own genuinely distinct product areas inside one app, need separate release cadences, and full app releases are demonstrably delaying JS-only changes (super apps, large enterprise platforms, marketplaces, financial apps with distinct business units). Avoid it: small teams shipping comfortably, unclear product boundaries, no ability to own production monitoring/rollback per remote, or — a common anti-pattern — trying to use it to dodge app-store review for *native* changes (it doesn't help with that; new native capabilities still require a host release).

### Deep Explanation

Strong signals it's worth evaluating:
- Multiple teams already own distinct product areas and are blocked by shared release cycles.
- Product domains can be expressed as stable, well-understood module boundaries (not aspirational ones).
- A platform team exists and is willing to own host architecture, shared contracts, and native dependency policy long-term.
- The org is ready to treat runtime delivery as production infrastructure — meaning monitoring, rollback, and incident response for remotes, not just for the host app.

Signals to avoid it:
- The real complaint is codebase size, not release coupling (see Q4).
- Product boundaries are still unclear or actively being figured out.
- No team is positioned to own remote-level production quality (monitoring, on-call, rollback).
- The stated goal is working around app-store review — this doesn't work for native code, only JS.

### Follow-up / Cross Questions

- Your CTO asks "can we use this to skip App Store review on a risky native feature"? What's your answer, and why?
  *Short answer:* No — Module Federation only enables dynamic JS delivery; any new native capability still requires the host binary to be rebuilt and resubmitted through normal app-store review.
- What's the minimum organizational maturity (not technical maturity) a team needs before this is worth the operational cost?
  *Short answer:* Clear, stable product-area ownership boundaries, a platform team willing to own host/shared-contract governance long-term, and each remote-owning team ready to handle production monitoring/rollback for their own module.

---

## Q8. Describe a realistic rollout plan for a team piloting Module Federation for the first time. What would you validate before scaling past one remote?

### Short Answer

Start with a single, low-blast-radius remote owned by a team with clear boundaries and minimal native dependency needs. Define and validate the host↔remote contract (navigation, auth/user context, analytics, design system, shared native capabilities, fallback/retry/rollback behavior) before adding a second remote — because problems in the contract multiply, they don't stay constant, as more remotes are added.

### Deep Explanation

What to validate with the first remote, concretely:
- Navigation contract — how does the host hand off to/from the remote's screens?
- Authentication and user context propagation into the remote.
- Analytics and crash reporting continuity (does a crash inside a remote get attributed correctly, not just logged as a generic host crash?).
- Shared design system/theme behavior.
- Which host versions the remote supports, and what happens on unsupported/old hosts.
- Native dependency requirements the remote assumes.
- Remote loading, caching, and retry behavior under real network conditions.
- Fallback UI for an unavailable remote.
- A concrete rollback process if a remote release is bad.

Then measure under real conditions before scaling: app startup time impact, remote load time, memory impact, crash rate, error rate, offline behavior, and compatibility with older host versions still in the wild. If a single remote can't be operated safely against these criteria, adding more remotes multiplies the same problems rather than average them out.

### Follow-up / Cross Questions

- Why is "average them out" the wrong mental model for scaling from one remote to several?
  *Short answer:* Failure modes and contract violations compound across remotes rather than average — one badly-behaved remote can degrade the whole app experience regardless of how well-behaved the others are.
- What's a realistic way to attribute a crash to "the host" vs "a specific remote" in your crash reporting setup?
  *Short answer:* Tag every crash report with remote identifier/version metadata at the point of remote load/execution, so crash aggregation tools can filter/group by remote rather than lumping everything under the host app's crash bucket.

---

## Q9. What's a real-world example of this working at scale, and what did it actually change operationally (not just technically)?

### Short Answer

Callstack's work with Teamworks reworked mobile delivery around seven mini-apps using Re.Pack and Module Federation, cutting change lead time from roughly 1–2 days down to about 10 minutes for JS-only changes to a given mini-app.

### Deep Explanation

The meaningful shift in a case like this isn't just "faster deploys" as a vanity metric — it's that lead time dropping from days to minutes changes what kinds of changes a team is willing to ship at all (smaller, more frequent, lower-risk changes become viable when the cost of shipping one drops that much), and it removes the coordination tax of getting a JS-only fix bundled into the next scheduled app-wide release. This is the actual business case an interviewer is testing for when they ask "why would a company bother with this complexity" — the answer isn't "it's a cooler architecture," it's a measurable change in how fast a specific team can operate independently.

### Follow-up / Cross Questions

- If lead time drops from days to minutes, what new problems does *that* create (e.g., release volume, monitoring load, rollback frequency)?
  *Short answer:* Higher release volume/frequency to monitor, increased need for automated rollback and canary/staged rollout mechanisms since manual oversight of every tiny release doesn't scale, and potentially more frequent but smaller-blast-radius incidents.
- How would you measure whether the added operational complexity of federation was actually worth this gain, in a real cost-benefit sense?
  *Short answer:* Compare the cost of operational overhead (extra tooling, monitoring, on-call burden) against measurable business outcomes (release frequency, time-to-fix, reduced cross-team coordination) over a defined period.

---

## Q10. How does this connect to the "super app" pattern (WeChat-style mini-programs), and is a React Native Module Federation setup the same thing?

### Short Answer

Conceptually related but not identical. Super apps (WeChat, Alipay-style) run many independently-developed mini-programs inside one host app, often with their own sandboxed runtime and plugin/permission model. React Native Module Federation gives you a comparable outcome — one installed app, multiple independently-releasable product areas — but the remotes share the host's React Native runtime directly rather than running in a separately sandboxed mini-program VM, which is a meaningfully different isolation/security model.

### Deep Explanation

- True mini-program platforms (WeChat) typically run third-party mini-programs in a more sandboxed environment with an explicit permission/capability API surface, partly because they're hosting *external* developers' code, not just internal teams.
- A Re.Pack-based federated RN app is closer to "one company's own teams, splitting one app into independently-releasable internal modules" — the trust model is different (internal teams, not arbitrary third parties), so the isolation requirements are typically lighter, though not zero (a broken remote can still degrade the whole app experience).
- Worth knowing this distinction exists if a super-app-flavored question comes up — conflating "we use Module Federation" with "we built a WeChat-style mini-program platform" overstates the isolation guarantees actually in place.

### Follow-up / Cross Questions

- If your company wanted to let *external* third-party developers ship code into your app (not just internal teams), what would need to change about this architecture?
  *Short answer:* You'd need a genuinely sandboxed/isolated runtime (separate from the host's direct React Native instance) with an explicit, restricted capability/permission API, rather than remotes sharing the host's runtime directly.
- What's the security implication of remotes sharing the host's runtime directly rather than running sandboxed?
  *Short answer:* A broken or malicious remote has the same runtime access as any other JS code in the app (same JS thread, same ability to call any exposed native module) — no isolation boundary prevents it from affecting the host or other remotes.

---

## Q11. How would you test a federated React Native architecture? What's different from testing a normal monolithic app?

### Short Answer

Unit tests and local previews aren't enough — you additionally need contract tests between host and remote, integration tests against real (or realistic) remote builds, a version-matrix check (does this remote work against every host version still meaningfully in production), and production observability that can distinguish a host issue from a specific remote's issue.

### Deep Explanation

- **Contract tests**: verify a remote's assumptions about what the host provides (navigation API shape, auth context shape, available native modules) stay valid — catch breakage before it reaches production, not after.
- **Version-matrix testing**: since old host app versions persist in the wild (not everyone updates immediately), a remote realistically needs testing against the range of host versions it claims to support, not just the latest one.
- **Debugging/observability**: logs, source maps, version metadata, and clear ownership signals need to be part of the system from day one — when something breaks in production, you need to quickly tell whether it's the host, a specific remote, or a version mismatch between them, which requires deliberate tagging/attribution, not just a shared crash log.

### Follow-up / Cross Questions

- How would you design your crash reporting/analytics tagging so an on-call engineer can immediately tell which team's remote is responsible for a given crash?
  *Short answer:* Tag every remote-originated crash/event with a remote id + version at load time, and propagate that context through your crash reporting SDK's custom metadata/breadcrumb API.
- What would a version-matrix CI setup look like in practice — testing every remote against every supported host version is combinatorially expensive; how would you scope it down sensibly?
  *Short answer:* Test against a defined, limited support window (e.g., latest 3 host versions, or versions with meaningful active usage per analytics) rather than every historical version, prioritizing the most-used combinations first.

---

## Cross-reference

Pair this with `topics/architecture/react-native-new-architecture.md` for the JSI/TurboModules layer remotes ultimately depend on (a remote can only use native modules the host already has — understanding TurboModule registration explains *why* that constraint exists), and `topics/build-deployment/` (once built) for how OTA/CodePush and Module Federation coexist rather than compete, per Q2.
