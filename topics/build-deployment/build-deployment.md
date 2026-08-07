# Build & Deployment

> **Scope:** OTA/CodePush-style updates and their limits, Fastlane, CI/CD pipeline structure, the App Store/Play Store release process, and app size optimization. A new section — not on the original roadmap draft, added because release/deployment questions are a real, recurring part of senior RN interviews.
>
> **Sourcing note:** Grounded in live web research this session. One fact worth flagging clearly: **Microsoft App Center, which hosted the original React Native CodePush service, was retired in March 2025** — this is a meaningful, dated fact that changes the correct 2026 answer to "how do you do OTA updates," so don't rely on older training-data knowledge that assumes CodePush/App Center is still the default. EAS Update (Expo) is the current standard alternative most sources converge on. Explanations below are written fresh for this repo.

---

## 1. What are OTA (over-the-air) updates, and what's the hard boundary on what they can and can't ship?

**Short Answer:** OTA updates deliver a new JavaScript bundle and updated assets (images, fonts, config) directly to installed app instances, without going through app store review — users get the update on next app launch/resume, not via a store download. The hard boundary: OTA can only ship JS/asset changes; anything that touches native code (a new native module, a changed TurboModule/Fabric component spec, an updated native dependency) requires a full binary release through the app store, since OTA has no mechanism to modify the compiled native layer at all.

**Deep Explanation:**
This is the single most important "gotcha" question in this topic, and the answer has a concrete New-Architecture-specific rule worth stating precisely: if a change touches a TurboModule or Fabric component spec file (anything that required Codegen to regenerate native interface code), it requires a full app store release — everything else that's purely JS-side logic, UI, or asset changes is fair game for an OTA update. This matters because it's a common mistake for teams to try to OTA-ship something that turns out to depend on a native change they didn't realize was coupled to it, discovering the hard way that the update silently fails or crashes on devices that received the JS update without the corresponding native change.

Practically, OTA updates are the mechanism that makes "ship a critical bug fix in hours, not the days a store review takes" possible — extremely valuable for JS-only bugs, but not a way to bypass app store review as a general practice (both Apple's and Google's guidelines have explicit rules about what OTA/CodePush-style updates are allowed to change, largely aligned with this same JS-only boundary, specifically to prevent apps from using OTA updates to sneak in functionality that should have gone through review).

**Follow-up/Cross Questions:**
- What's a concrete example of a change that looks JS-only but actually requires a native release under the New Architecture?
  *Short answer:* Adding a new prop to a component whose native implementation is a Fabric component (not a plain JS/View-composed component) requires regenerating the component's spec via Codegen and rebuilding the native side — even though the change originates in a `.ts` spec file, the native interface it generates means it can't ship as OTA-only.
- Why do Apple's and Google's store guidelines restrict what OTA/CodePush-style updates can change, rather than allowing unlimited JS-side updates?
  *Short answer:* Unrestricted OTA updates would let an app's actual functionality diverge arbitrarily from what was reviewed and approved at submission time, defeating the purpose of app store review as a safety/policy gate — restricting OTA to JS/asset-only changes keeps the reviewed native binary's behavior boundaries intact.

---

## 2. What happened to CodePush, and what's the current (2026) recommended OTA update approach?

**Short Answer:** Microsoft App Center — which hosted the original React Native CodePush service — was retired in March 2025, meaning CodePush in its original form is no longer a viable choice for new projects. For most teams in 2026, EAS Update (Expo's OTA update service) is the strongest current alternative, offering Hermes bytecode diffing (shipping only the changed bytecode, not the full bundle, for smaller update downloads) and built-in phased rollouts.

**Deep Explanation:**
This is exactly the kind of fact where relying on older general knowledge would give a wrong, dated answer in a 2026 interview — CodePush was the default answer to "how do you do RN OTA updates" for years, and that's no longer current. EAS Update works whether or not a project uses the rest of the Expo ecosystem (it's usable from a bare React Native project too, not exclusively Expo-managed apps), and its phased rollout capability — shipping an update to a small percentage of users first, monitoring for crash/error spikes, then expanding — is a meaningful safety improvement over an all-at-once push, directly mitigating the risk of a bad OTA update reaching 100% of your user base before anyone notices a problem.

Other alternatives exist in this space (several third-party OTA services have emerged specifically to fill the App Center/CodePush gap), but EAS Update is the one most current sources converge on as the practical default, particularly for teams already touching any part of the Expo/EAS toolchain for builds (Q3).

**Follow-up/Cross Questions:**
- Why does Hermes bytecode diffing (shipping only the changed bytecode) matter for OTA update size, beyond just "smaller is better"?
  *Short answer:* Users on slower or metered mobile connections are more likely to actually receive and apply a smaller update promptly, and smaller downloads reduce the window during which a user might be running a stale, potentially buggy version of the app before the fix reaches them.
- What's the actual mechanism by which a phased rollout protects against a bad OTA update?
  *Short answer:* By exposing only a small percentage of users to the new bundle initially and monitoring crash/error telemetry before expanding further, a broken update's blast radius is limited to that initial cohort, and the rollout can be halted before reaching the full user base — as opposed to an all-at-once push, where a bad bundle immediately affects every user simultaneously.

---

## 3. What's a pragmatic CI/CD setup for a modern React Native app, and what's each tool's specific job?

**Short Answer:** GitHub Actions (or a similar CI runner) for pull-request-level checks — install, typecheck, lint, unit tests, lightweight static analysis — running fast on every commit. EAS Build (or an equivalent cloud build service) for producing actual signed app binaries without requiring local Xcode/Android Studio infrastructure. EAS Submit for pushing built binaries to the App Store/Play Store. EAS Update (Q2) for OTA JS/asset updates. Fastlane specifically when a team already has native-side automation needs — code signing, screenshot generation, metadata management, TestFlight/Play Store track promotion, Firebase App Distribution — that benefit from its mature, native-tooling-focused automation.

**Deep Explanation:**
The division of labor matters because these tools solve genuinely different problems, not overlapping ones: GitHub Actions' job is fast feedback on every PR (a typecheck/lint/test failure should block a merge in minutes, not require a full native build cycle). EAS Build's job is producing the actual installable/submittable binary without every developer or CI runner needing local Xcode/Android Studio toolchains configured — it runs the native build in the cloud, which matters especially for iOS builds that otherwise require a Mac. Fastlane's continued relevance in 2026 isn't as a full replacement for EAS Build/Submit, but specifically for teams with existing native-side automation investment or needs EAS doesn't fully cover — generating store screenshots across device sizes/locales, managing complex code-signing setups across multiple targets, or orchestrating TestFlight/Play Store internal-track promotions with fine-grained control.

A realistic pipeline: a PR triggers GitHub Actions for the fast checks; merging to a release branch triggers EAS Build to produce a binary; EAS Submit (or a Fastlane lane, depending on the team's setup) pushes it to the relevant store track; once approved, EAS Update handles subsequent JS-only patches without repeating the full binary pipeline. The interview-relevant judgment call is knowing *why* each piece exists rather than treating them as interchangeable — using Fastlane for something EAS Build already handles well adds redundant complexity, and trying to force EAS to replicate genuinely custom native automation Fastlane already does well is the opposite mistake.

**Follow-up/Cross Questions:**
- Why does iOS binary building specifically benefit from a cloud build service like EAS Build, more so than Android might?
  *Short answer:* iOS builds require a Mac with Xcode installed (Apple's toolchain isn't available on Linux/Windows), so a cloud build service removes the requirement for every developer or CI runner to have access to Mac hardware, which is a real infrastructure cost/constraint Android's more cross-platform-friendly Gradle toolchain doesn't have to the same degree.
- What's a concrete reason a team would still choose Fastlane's native automation over EAS Submit for store submission specifically?
  *Short answer:* A team needing fine-grained, custom submission logic — conditional promotion between Play Store tracks based on custom criteria, complex multi-target/multi-scheme iOS signing setups, or deep integration with existing internal tooling already built around Fastlane's plugin ecosystem — might find Fastlane's maturity and flexibility there outweighs EAS Submit's simpler, more opinionated defaults.

---

## 4. Walk through the actual app store release process — what are the real steps and gotchas beyond "click submit"?

**Short Answer:** Build a signed release binary (requiring correctly configured code signing/provisioning on iOS, a signed AAB on Android), submit it to App Store Connect / Google Play Console with required metadata (screenshots, description, privacy labels/data-safety declarations, age rating), and go through platform review — Apple's is typically a manual human review with unpredictable timing (hours to a few days) and can reject for policy or functionality reasons requiring a resubmission; Google Play's is more automated but still enforces its own policy set, and both platforms have staged/phased rollout options to limit a bad release's initial exposure.

**Deep Explanation:**
The gotchas that actually trip teams up aren't usually the mechanical submission step — they're the metadata and policy compliance work around it. Apple's privacy "nutrition label" (App Privacy details in App Store Connect) requires accurately declaring what data types the app collects and how they're used, and a mismatch between the declared labels and the app's actual behavior (discovered during review, or later via a complaint) is a real rejection/removal risk — this means the declaration needs to be kept genuinely in sync with what the app does, not filled in once and forgotten as features are added. Android's Play Console has an analogous Data Safety section with the same "keep it accurate as the app evolves" requirement.

Both platforms support staged/phased rollout at the store level too (distinct from EAS Update's OTA-level phased rollout from Q2) — releasing a new binary version to a percentage of users first, which is the store-level equivalent safety net for changes that *do* require a full native release and can't go through OTA's faster, smaller-blast-radius update path. Review timing is worth setting realistic expectations about in an interview: Apple's manual review historically ranges from same-day to several days depending on submission volume and whether the app trips any manual-review flags (new account, sensitive category, prior rejection history), which has real planning implications for release timelines — a "we'll ship the fix today" plan needs review-time buffer built in for anything requiring a native release.

**Follow-up/Cross Questions:**
- Why does an inaccurate App Privacy label pose an ongoing risk rather than just a one-time submission risk?
  *Short answer:* The label needs to stay accurate as the app's actual data collection behavior evolves with new features — a label that was accurate at initial submission can become stale and non-compliant months later if a new feature starts collecting data the label was never updated to reflect, and that drift can surface during a later review or a user complaint.
- What's the practical planning implication of Apple's review timing being variable rather than fixed?
  *Short answer:* Release timelines for anything requiring a native binary update need buffer time built in that isn't required for OTA-only fixes, since the review step's duration isn't fully within the team's control — a hotfix strategy that assumes same-day app store availability is fragile against slower review cycles.

---

## 5. What are the main levers for reducing React Native app size, and why does this matter beyond "smaller is nicer"?

**Short Answer:** Enabling Hermes (bytecode is more compact than raw JS text — also a startup-time win, see `topics/fundamentals/react-native-fundamentals.md` Q5), enabling ProGuard/R8 on Android to strip unused code, using Android App Bundles (AAB) instead of a universal APK so the Play Store serves each device only the resources/architecture it actually needs, auditing and removing unused/duplicate dependencies (especially ones bundling large native binaries or multiple image/font formats), and compressing/optimizing image assets. App size matters beyond aesthetics because it directly affects install conversion rate — users on metered or slow connections, or with limited device storage, are measurably less likely to complete an install of a larger app, especially in markets where storage constraints and expensive mobile data are common.

**Deep Explanation:**
AAB (Android App Bundle) specifically deserves a clear explanation because it's a frequently-misunderstood lever: rather than shipping one universal APK containing resources for every screen density and every CPU architecture (arm64, armeabi-v7a, x86, x86_64) a device might have, an AAB lets the Play Store generate and serve an optimized APK variant per specific device at install time, containing only the architecture and density resources that device actually needs — often a substantial size reduction with zero code changes required, purely from not shipping resources for architectures/densities the installing device will never use.

Dependency auditing is the other lever worth being specific about: it's easy for a project to accumulate multiple libraries that each bundle their own large native binary, multiple overlapping icon/font libraries, or unused polyfills — a periodic bundle-analysis pass (Metro's bundle visualizer, or third-party bundle analysis tools) surfaces exactly what's contributing to size, which is far more actionable than guessing. The startup-time and app-size levers overlap significantly (Hermes helps both), but they're not identical concerns — a smaller bundle downloads and installs faster; Hermes bytecode precompilation specifically also skips JS parsing at runtime, which is a startup-time win independent of download size.

**Follow-up/Cross Questions:**
- Why does an Android App Bundle achieve size reduction "with zero code changes," unlike most other optimization levers?
  *Short answer:* The size reduction comes purely from the Play Store's own device-targeted delivery mechanism generating an optimized APK variant per installing device at distribution time, not from any change to what the app's actual code or resources contain — the full multi-architecture, multi-density resource set is still built once, just split and served selectively.
- What's a concrete way app size specifically (not startup time) affects business metrics, beyond a vague "users don't like big apps"?
  *Short answer:* Both app stores have historically shown or continue to consider prominently displaying app size before download, and users on limited data plans or storage-constrained devices — a meaningful share of the market in many regions — measurably abandon installs above certain size thresholds, directly reducing conversion from store listing view to completed install.
