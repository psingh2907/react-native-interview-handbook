# Build & Deployment

## Metadata

- Difficulty: Intermediate to Advanced
- Experience Level: 3–8 years
- Last Updated: 2026-08-07
- Source: Web-researched (2026 OTA/CI-CD guides) + practical knowledge. **Dated fact worth knowing: Microsoft App Center, which hosted CodePush, retired March 2025** — older material gets this wrong. Full citations: `resources/curated-resources.md`.

---

## Q1. What are OTA updates, and what's the hard boundary on what they can ship?

### Short Answer

They deliver a new JS bundle and assets to installed apps without store review. Hard limit: JS/assets only — anything touching native code (a new native module, a changed TurboModule/Fabric spec) needs a full binary release.

### Deep Explanation

- New Architecture rule: if the change touches a TurboModule or Fabric component spec (anything requiring Codegen to regenerate native interfaces), it needs a store release. Pure JS/UI/asset changes are OTA-eligible.
- Common mistake: OTA-shipping something coupled to a native change you didn't realize — the update silently fails or crashes on devices that got JS without the matching native side.
- Value: ship a critical JS-only fix in hours instead of days of review.
- Both stores' guidelines restrict OTA to roughly this same boundary — it's not a review bypass.

### Follow-up / Cross Questions

- A change that looks JS-only but needs a native release?
  *Short answer:* Adding a prop to a Fabric component — it originates in a `.ts` spec but regenerates a native interface, so it can't ship OTA-only.
- Why do the stores restrict OTA scope at all?
  *Short answer:* Unrestricted updates would let functionality diverge arbitrarily from what was reviewed, defeating review as a safety/policy gate.

---

## Q2. What happened to CodePush, and what's the current OTA approach?

### Short Answer

Microsoft App Center — CodePush's host — retired in **March 2025**, so CodePush in its original form isn't viable for new projects. EAS Update is the current standard alternative, with Hermes bytecode diffing and built-in phased rollouts.

### Deep Explanation

- This is exactly the kind of fact where older training data or stale blog posts give a wrong 2026 answer — CodePush was the default for years.
- EAS Update works from bare RN too, not just Expo-managed projects.
- Bytecode diffing ships only the changed bytecode, keeping updates small — matters for users on slow/metered connections actually receiving the fix promptly.
- Phased rollout (small % first, monitor crashes, then expand) is a real safety improvement over an all-at-once push.

### Follow-up / Cross Questions

- Why does update size matter beyond "smaller is better"?
  *Short answer:* Users on slow or metered connections are likelier to actually receive and apply a small update promptly, shrinking the window they run a buggy version.
- How does phased rollout actually protect you?
  *Short answer:* A bad bundle only reaches an initial cohort; crash telemetry surfaces the problem and the rollout can be halted before hitting everyone.

---

## Q3. What's a pragmatic CI/CD setup, and what's each tool's job?

### Short Answer

GitHub Actions for fast PR checks (typecheck, lint, unit tests). EAS Build for producing signed binaries without local Xcode/Android Studio infra. EAS Submit for store submission. EAS Update for OTA. Fastlane where a team needs mature native-side automation (screenshots, complex signing, track promotion).

### Deep Explanation

- These solve different problems, not overlapping ones — using Fastlane for what EAS Build already handles adds redundant complexity, and vice versa.
- iOS builds require a Mac with Xcode; a cloud build service removes that hardware requirement from every developer and CI runner.
- Typical pipeline: PR → Actions checks; merge to release branch → EAS Build; → EAS Submit to a store track; approved → EAS Update handles subsequent JS-only patches without repeating the binary pipeline.

### Follow-up / Cross Questions

- Why does iOS benefit from cloud build more than Android?
  *Short answer:* Apple's toolchain only runs on macOS, so cloud builds remove a real hardware constraint that Gradle's cross-platform toolchain doesn't impose.
- Why would a team still use Fastlane for submission?
  *Short answer:* Custom track-promotion logic, complex multi-target signing, or existing internal tooling built on Fastlane's plugin ecosystem.

---

## Q4. Walk through the real app store release process and its gotchas.

### Short Answer

Build a signed release binary (provisioning on iOS, signed AAB on Android), submit with metadata (screenshots, description, privacy labels, age rating), then review — Apple's is manual with variable timing and can reject; Google's is more automated. Both support staged rollout.

### Deep Explanation

- The gotchas aren't the submit button — they're metadata and policy compliance.
- Apple's App Privacy labels and Google's Data Safety section must stay accurate *as the app evolves*; a label accurate at launch becomes non-compliant once a new feature collects undeclared data.
- Store-level staged rollout (distinct from OTA phased rollout) is the safety net for native releases that can't go OTA.
- Apple review ranges from same-day to several days depending on volume and manual-review flags — build buffer into any release plan requiring a native update.

### Follow-up / Cross Questions

- Why is an inaccurate privacy label an *ongoing* risk?
  *Short answer:* It must stay in sync as features change — a label accurate at submission drifts out of compliance when a later feature collects undeclared data.
- Planning implication of variable review timing?
  *Short answer:* Native-release hotfixes need buffer time you don't control; a "ship today" plan is fragile against a slower review cycle.

---

## Q5. What are the levers for reducing app size, and why does it matter?

### Short Answer

Hermes (compact bytecode), ProGuard/R8 (strip unused Android code), Android App Bundles (Play Store serves per-device variants), dependency auditing, and image optimization. Size directly affects install conversion — users on metered data or limited storage abandon large installs.

### Deep Explanation

- AAB is the highest-leverage no-code-change lever: instead of one universal APK containing every density and CPU architecture, the Play Store generates a per-device variant at install time.
- Dependency auditing surfaces the real culprits — multiple libraries each bundling large native binaries, overlapping icon/font sets, unused polyfills. Use bundle analysis rather than guessing.
- Size and startup overlap (Hermes helps both) but aren't identical: smaller bundle = faster download; bytecode precompilation = faster parse at runtime.

### Follow-up / Cross Questions

- Why does AAB reduce size "with zero code changes"?
  *Short answer:* The reduction comes from the store's device-targeted delivery generating an optimized variant per device — the built artifact is unchanged, just split and served selectively.
- How does size affect business metrics concretely?
  *Short answer:* Size is visible before download, and users on limited data or storage measurably abandon installs above certain thresholds, reducing listing-to-install conversion.

---

## Q6. How do you handle versioning and forced updates?

### Short Answer

Semantic versioning plus a server-driven minimum-version check: the app asks the backend what version is required, force-blocking below a hard minimum (breaking API changes) and soft-prompting below a recommended one.

### Deep Explanation

- Server-driven, not hardcoded — you can't ship a new hardcoded minimum to old clients that are exactly the problem.
- Force-update is for genuinely breaking changes (an API contract the old client can't speak, a security fix); soft-prompt for everything else, since forced updates are hostile UX.
- Track which versions are actually in the wild — that's what tells you when it's safe to drop backward compatibility.
- Native `versionCode`/`buildNumber` must increment per store upload independently of the user-facing version string.

### Follow-up / Cross Questions

- Why must the minimum version come from the server?
  *Short answer:* A hardcoded minimum can't be updated on the old clients that need blocking — the check must come from somewhere you control at runtime.
- Difference between the version string and `versionCode`/`buildNumber`?
  *Short answer:* The string is user-facing marketing version; the code/build number is the store's monotonically-increasing upload identifier and must increment per submission.

---

## Q7. How do you manage environments (dev/staging/prod) in a React Native app?

### Short Answer

Build flavors (Android) and schemes (iOS) producing separate installable apps with distinct bundle IDs, so dev/staging/prod can coexist on one device — with `.env` files supplying non-secret per-environment config.

### Deep Explanation

- Distinct bundle IDs/application IDs matter practically: testers can hold staging and production side by side without uninstalling.
- Also lets each environment have its own icon/name so nobody reports a "bug" from the wrong build.
- `.env` values are build-time config, not secrets — see `topics/security/mobile-security.md` Q6.
- CI should build the right flavor/scheme per branch or tag rather than relying on someone remembering to switch locally.

### Follow-up / Cross Questions

- Why give each environment its own bundle ID?
  *Short answer:* So staging and production can be installed simultaneously on one device, avoiding uninstall churn and confusion about which build a bug came from.
- Why should CI own environment selection?
  *Short answer:* Manual local switching eventually ships the wrong config — deriving the flavor/scheme from branch or tag makes it deterministic.
