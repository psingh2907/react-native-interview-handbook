# Mobile Security

> **Scope:** Secure storage (Keychain/Keystore vs AsyncStorage), SSL/certificate pinning, jailbreak/root detection, auth token handling, and the OWASP Mobile Top 10 as it applies specifically to a React Native app.
>
> **Sourcing note:** Grounded in live web research this session — findings synthesized from multiple current 2026 sources on React Native security practices, OWASP Mobile Top 10 relevance, and mobile threat trends (RN apps specifically noted as targets for JS bundle extraction and API key harvesting from decompiled bundles). Explanations and examples below are written fresh for this repo, and connect to platform-specific detail already covered in `topics/ios-native/ios-native-internals.md` (Keychain/cert pinning) and `topics/android-native/android-native-internals.md`.

---

## 1. Where should sensitive data actually live in a React Native app, and why is AsyncStorage disqualified?

**Short Answer:** Sensitive data (auth tokens, credentials, PII) belongs in the platform's hardware-backed secure storage — the iOS Keychain and Android Keystore, accessed via a library like `react-native-keychain` or `expo-secure-store` — never in AsyncStorage, which is an unencrypted key-value store with no protection against a compromised, rooted, or backed-up device exposing its contents in plain text.

**Deep Explanation:**
This is the same distinction already covered generally in `topics/fundamentals/react-native-fundamentals.md` Q4, worth restating here with the security framing front and center: AsyncStorage's underlying storage historically wasn't encrypted at rest on either platform, meaning anyone with physical device access, a rooted/jailbroken device, or access to an unencrypted device backup can read its contents directly as plain text or a trivially parseable database file. The Keychain (iOS) and Keystore (Android) are fundamentally different — hardware-backed secure enclaves designed specifically to protect small, sensitive values, supporting biometric-gated access, and resistant to extraction even on a compromised device in ways a plain file on disk isn't.

The practical rule worth stating plainly in an interview: anything that would be genuinely bad if leaked (auth tokens, refresh tokens, API keys used for authenticated requests, any credential) goes in Keychain/Keystore; anything that's merely inconvenient if leaked (a UI preference, a non-sensitive cache) is fine in AsyncStorage. This repo's `topics/behavioral-resume-qna/resume-deep-dive.md` flags exactly this tradeoff as relevant to Gojoko's fintech context — a good example of where this distinction has real consequences, not just interview trivia.

**Follow-up/Cross Questions:**
- What's a concrete real-world scenario where AsyncStorage's lack of encryption becomes exploitable, beyond "a hacker roots the phone"?
  *Short answer:* An unencrypted local device backup (a common default on many Android devices, and iOS backups without encryption enabled) can be extracted and inspected on a separate computer entirely, exposing AsyncStorage's contents without ever needing to compromise the device itself.
- Does storing a token in Keychain/Keystore protect it if the app itself is compromised (e.g., a malicious dependency running arbitrary JS)?
  *Short answer:* Not necessarily — Keychain/Keystore protects against extraction by other apps or a device-level compromise, but code running *inside* your own app's JS context can still call the same Keychain APIs your app uses to retrieve the token, which is why supply-chain security (Q5) matters as a separate, additional layer of defense.

---

## 2. What is SSL/certificate pinning, and is it worth the operational overhead for every app?

**Short Answer:** Certificate pinning embeds a specific trusted certificate (or its public key hash) into the app at build time, so the app only accepts TLS connections presenting exactly that certificate — rejecting connections even if a different, otherwise-valid certificate is presented (as would happen in a man-in-the-middle attack using a rogue or compromised CA). It's a genuinely valuable defense-in-depth measure for high-sensitivity apps (banking, healthcare), but the operational cost — certificate rotation requiring an app update, and the real risk of locking out all users if a pin is misconfigured or a certificate expires unexpectedly — means it's not automatically worth it for every app.

**Deep Explanation:**
Without pinning, an app trusts any certificate signed by a CA in the device's trust store — which is normally fine, but becomes a vulnerability specifically in a man-in-the-middle scenario where an attacker (a malicious Wi-Fi hotspot, a compromised network, or in rare cases a compromised or coerced CA) can present a *technically valid* certificate for your domain that the device's OS-level trust store accepts, silently intercepting traffic the user believes is secure. Pinning closes this gap by having the app itself check the certificate against a specific, pre-embedded expectation, independent of the OS trust store's broader (and therefore more attackable) trust model.

The real cost, worth being honest about in an interview: pinned certificates eventually expire or get rotated for operational reasons, and the pin embedded in already-shipped app binaries doesn't update itself — if a pin isn't refreshed before the old certificate expires, and there's no fallback, the app can lock every user out of network access entirely until a new app store release ships (a real, painful failure mode that has taken down production apps). Mitigations include pinning to a public key rather than the full certificate (survives certificate renewal as long as the key stays the same), pinning to multiple certificates/keys as a backup, and building in a remote kill-switch to disable pinning enforcement if something goes wrong — none of which eliminate the operational overhead, just manage it. This is why the honest, senior-level answer is "it depends on the sensitivity of the app and the team's ability to maintain it," not a blanket "always pin."

**Follow-up/Cross Questions:**
- Why is pinning to a public key generally preferred over pinning to the full certificate?
  *Short answer:* A certificate's public key typically stays the same across a routine certificate renewal (same key, new expiration/signature), so key-pinning survives normal certificate rotation without requiring an app update, whereas full-certificate pinning breaks on every renewal.
- What's the worst-case failure mode of certificate pinning gone wrong, and how would you mitigate it?
  *Short answer:* Every user of the app is locked out of network connectivity entirely once the pinned certificate/key becomes invalid with no fallback — mitigated by pinning multiple certificates (current plus a backup/future one), monitoring certificate expiration well ahead of time, and ideally having a remote-config kill switch to disable pinning enforcement in an emergency.

---

## 3. What does the OWASP Mobile Top 10 flag as the most common React Native-specific risks, and why is "insecure data storage" consistently at the top?

**Short Answer:** Insecure data storage, insufficient transport layer security, and improper authentication/authorization are consistently the most exploited categories across mobile apps generally — and for React Native specifically, JS bundle extraction (an attacker unpacking the shipped JS bundle) and hardcoded secrets/API keys baked directly into that bundle are a recurring, RN-specific instance of these same categories, since a JS bundle is fundamentally easier to extract and inspect than compiled native binary code.

**Deep Explanation:**
"Insecure data storage" tops the list because it's simultaneously the most common mistake (Q1's AsyncStorage-for-tokens error is a textbook example) and the most consequential when it happens — a leaked token or credential often grants direct account access, unlike many other vulnerability classes that require more sophisticated exploitation. "Insufficient transport layer security" covers both the absence of pinning (Q2, situational) and more basic mistakes like allowing cleartext HTTP traffic at all — both iOS (App Transport Security) and Android (Network Security Config) have OS-level settings to enforce HTTPS-only traffic that should be enabled rather than disabled for convenience during development and accidentally shipped that way.

The React Native-specific angle worth raising explicitly: the shipped JS bundle, even after Hermes bytecode compilation, is meaningfully easier to extract and at least partially inspect than compiled Swift/Kotlin/native code would be — an attacker with the `.apk`/`.ipa` can pull the bundle and search it for hardcoded API keys, endpoint URLs, or business logic that reveals more about your backend than intended. The mitigation isn't "obfuscation" (Hermes bytecode is harder to casually read, but dedicated tools can still decompile it, and relying on that as your actual security boundary is a mistake) — it's simply never shipping secrets in the JS payload at all: API keys that must remain confidential belong on your backend, with the app calling your own authenticated backend endpoint rather than a third-party API directly with an embedded key.

**Follow-up/Cross Questions:**
- Why is relying on Hermes bytecode compilation as your "protection" against reverse engineering considered a mistake?
  *Short answer:* Bytecode is harder to casually read than plain JavaScript text, but it's not encryption or genuine obfuscation — dedicated decompilation tools exist specifically for Hermes bytecode, so anything security-sensitive embedded in the bundle should be treated as effectively extractable by a sufficiently motivated attacker.
- What's the correct architecture for calling a third-party API that requires a secret API key, if the key can't live in the JS bundle?
  *Short answer:* Proxy the call through your own backend — the app calls your authenticated backend endpoint, and your backend (which the attacker can't extract) holds and uses the third-party API key server-side, never exposing it to the client at all.

---

## 4. What's the current recommended approach to mobile authentication, and why has it converged on OAuth 2.0 with PKCE?

**Short Answer:** OAuth 2.0 with PKCE (Proof Key for Code Exchange) is the current industry-standard pattern for mobile app authentication, specifically because it closes the "authorization code interception" vulnerability that plain OAuth authorization-code flow has on mobile, where the redirect back to the app happens via a custom URL scheme or universal link that another malicious app could potentially intercept.

**Deep Explanation:**
In the classic OAuth authorization-code flow, after the user authenticates, the auth server redirects back to the app with an authorization code, which the app then exchanges for an access token. On mobile, that redirect happens via a deep link (custom scheme or universal link), and — without PKCE — a malicious app registered for the same custom URL scheme could potentially intercept that redirect and steal the authorization code before the legitimate app receives it, then exchange it for a valid access token itself. PKCE closes this: the app generates a random secret ("code verifier") before starting the auth flow, sends only a hashed version ("code challenge") to the auth server initially, and must present the original, unhashed verifier when exchanging the code for a token — an attacker who intercepts just the authorization code can't complete the exchange without also having the original verifier, which never left the legitimate app.

The accompanying token-handling pattern worth knowing: short-lived access tokens (commonly ~15 minutes) paired with a longer-lived refresh token (commonly ~30 days), with the refresh token stored in Keychain/Keystore (Q1) rather than the access token being treated as long-lived itself — this limits the exposure window if an access token is somehow leaked, since it expires quickly regardless, while the more sensitive refresh token gets the stronger storage protection.

**Follow-up/Cross Questions:**
- Why does PKCE only need the *hashed* code challenge to be sent to the auth server initially, rather than the raw verifier?
  *Short answer:* Sending only the hash means anyone intercepting that initial request (including the auth server's own logs) never sees the actual verifier value — only the legitimate app, which generated the verifier itself and kept it locally, can later prove possession of it during the token exchange step.
- Why use a short-lived access token at all instead of just using the refresh token directly for every API call?
  *Short answer:* A short-lived access token limits the damage window if it's ever leaked or intercepted (it expires quickly regardless of what happens to it), whereas using a long-lived refresh token for every request would mean any leak of that token grants extended, high-value access — refresh tokens are meant to stay in secure storage and rarely transmitted, specifically to minimize their exposure.

---

## 5. What is jailbreak/root detection, and what's the honest limit of what it actually protects against?

**Short Answer:** Jailbreak/root detection is a set of heuristic checks (looking for known jailbreak/root artifacts, unusual filesystem permissions, presence of specific packages/files common to jailbroken/rooted devices) an app can run to flag that it's running on a device with compromised OS-level security boundaries — used to selectively restrict high-risk functionality (like disabling a banking app's transfer feature) rather than as a hard security guarantee, since detection is fundamentally a heuristic arms race that a sufficiently motivated attacker can often work around.

**Deep Explanation:**
Jailbreaking (iOS) and rooting (Android) remove the OS-level sandboxing and permission restrictions that much of the rest of mobile security (Keychain protections, app sandboxing, code signing enforcement) depends on — a jailbroken/rooted device fundamentally can't offer the same security guarantees, since the user (or an attacker with physical access) has elevated privileges the OS was designed to prevent. Detection libraries check for telltale signs: specific files/packages known to accompany common jailbreak/root tools, the ability to write outside the normal app sandbox, unusual system call behavior, or known jailbreak-detection-bypass tooling's own signatures.

The honest caveat, worth stating explicitly rather than overselling detection's value in an interview: this is inherently a cat-and-mouse game — jailbreak/root tools actively work to hide their presence from exactly these checks, and a sufficiently motivated, technically capable attacker can often bypass detection specifically because the detection logic itself runs in the same compromised environment it's trying to detect. The realistic use case is raising the bar and reducing casual/opportunistic abuse (most attackers aren't sophisticated enough to bypass detection), not providing an absolute guarantee — which is why high-sensitivity apps pair detection with other layers (server-side risk scoring, transaction limits, additional auth steps for sensitive actions) rather than relying on client-side detection alone as the security boundary.

**Follow-up/Cross Questions:**
- Why can't jailbreak/root detection be a completely reliable security guarantee, in principle?
  *Short answer:* The detection code itself executes within the same compromised environment it's trying to identify, so a sufficiently capable attacker with root/jailbreak-level access can in principle intercept, patch, or spoof the detection logic's own results — it's fundamentally checking from inside the house it's supposed to be securing.
- What's a more robust complement to client-side jailbreak detection for a high-sensitivity app like a banking app?
  *Short answer:* Server-side risk signals and behavioral analysis (unusual transaction patterns, device fingerprinting inconsistencies, geographic anomalies) that don't rely solely on the client self-reporting its own compromised state, combined with step-up authentication for high-risk actions regardless of what the client-side check reports.
