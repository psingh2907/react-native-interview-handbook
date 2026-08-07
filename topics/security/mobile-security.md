# Mobile Security

## Metadata

- Difficulty: Intermediate to Advanced
- Experience Level: 3–8 years
- Last Updated: 2026-08-07
- Source: Web-researched (React Native official security docs, 2026 RN security guides, OWASP Mobile Top 10) + practical knowledge. Full citations: `resources/curated-resources.md`.

---

## Q1. Where should sensitive data live, and why is AsyncStorage disqualified?

### Short Answer

Keychain (iOS) / Keystore (Android) via `react-native-keychain` or `expo-secure-store` — hardware-backed encrypted storage. AsyncStorage is unencrypted; a rooted device, physical access, or an unencrypted backup exposes it in plain text.

### Deep Explanation

- AsyncStorage historically wrote to a plain, unencrypted store readable with device/root access or from an extracted backup.
- Keychain/Keystore are secure-enclave-backed, support biometric gating, and resist extraction even on a compromised device.
- Practical rule: bad-if-leaked (tokens, credentials, API keys) → Keychain/Keystore. Merely-inconvenient-if-leaked (theme preference, non-sensitive cache) → AsyncStorage is fine.

### Follow-up / Cross Questions

- Real exposure scenario beyond "a hacker roots the phone"?
  *Short answer:* An unencrypted device backup extracted onto a computer exposes AsyncStorage contents without ever compromising the device.
- Does Keychain protect a token if the app itself is compromised?
  *Short answer:* Not fully — it stops other apps and device-level extraction, but code running inside your own app can call the same retrieval APIs, which is why supply-chain security matters separately.

---

## Q2. What is certificate pinning, and is it always worth it?

### Short Answer

Embedding a specific trusted certificate/public key so the app rejects any other cert — even one a valid CA signed — defeating MITM via a rogue or compromised CA. Genuinely valuable for banking/healthcare; the rotation risk and lockout potential make it not automatically worth it everywhere.

### Deep Explanation

- Without pinning, the app trusts any cert in the OS trust store — exploitable by a malicious hotspot or compromised CA presenting a technically valid cert.
- The cost: pinned certs expire/rotate, and shipped binaries don't update themselves. A missed rotation locks every user out of network access until a store release ships — this has taken down real production apps.
- Mitigations: pin the public *key* (survives routine renewal), pin multiple keys as backup, and keep a remote kill switch to disable enforcement in an emergency.

### Follow-up / Cross Questions

- Why pin the public key rather than the full certificate?
  *Short answer:* The key usually stays the same across a routine cert renewal, so key-pinning survives rotation without requiring an app update.
- Worst-case failure and mitigation?
  *Short answer:* Total network lockout for all users when the pin becomes invalid — mitigated by backup pins, expiry monitoring, and a remote kill switch.

---

## Q3. What does OWASP Mobile Top 10 flag, and what's RN-specific about it?

### Short Answer

Insecure data storage, insufficient transport layer security, and improper authentication top the list. RN-specific instances: JS bundle extraction and hardcoded API keys inside that bundle — a JS bundle is far easier to extract and inspect than compiled native code.

### Deep Explanation

- Insecure storage tops it because it's both the most common mistake (Q1) and the most consequential — a leaked token often grants direct account access.
- Transport security covers missing pinning (situational) *and* basic mistakes like leaving cleartext HTTP enabled — enforce via App Transport Security (iOS) and Network Security Config (Android).
- RN angle: an attacker with the `.apk`/`.ipa` can pull the bundle and grep for keys, endpoints, and business logic.
- Hermes bytecode is *not* a security boundary — decompilation tooling exists. Don't ship secrets in the bundle at all.

### Follow-up / Cross Questions

- Why isn't Hermes bytecode adequate protection?
  *Short answer:* It's harder to casually read than plain JS but not encryption — dedicated decompilers exist, so treat anything in the bundle as extractable.
- Correct architecture for a secret third-party API key?
  *Short answer:* Proxy through your own backend — the app calls your authenticated endpoint, and the backend holds the third-party key server-side.

---

## Q4. Why has mobile auth converged on OAuth 2.0 with PKCE?

### Short Answer

PKCE closes the authorization-code interception hole on mobile, where the redirect arrives via a custom scheme or universal link that another app could potentially intercept.

### Deep Explanation

- Plain auth-code flow: an intercepted code can be exchanged for a token by whoever grabbed it.
- PKCE: the app generates a random verifier, sends only its hash (challenge) upfront, and must present the original verifier at exchange time — an intercepted code alone is useless.
- Companion pattern: short-lived access tokens (~15 min) + longer-lived refresh token (~30 days), with the refresh token in Keychain/Keystore.
- That split bounds the damage of a leaked access token while protecting the higher-value credential.

### Follow-up / Cross Questions

- Why send only the hashed challenge initially?
  *Short answer:* Anyone intercepting that request (including server logs) never sees the actual verifier — only the app that generated it can complete the exchange.
- Why not just use the refresh token for every API call?
  *Short answer:* A short-lived access token bounds leak damage automatically; a long-lived refresh token used constantly would be a far higher-value interception target.

---

## Q5. What is jailbreak/root detection actually worth?

### Short Answer

Heuristic checks for jailbreak/root artifacts, used to restrict high-risk functionality — useful for raising the bar against casual abuse, but not an absolute guarantee, since detection code runs inside the very environment it's trying to assess.

### Deep Explanation

- Jailbreak/root removes the OS sandboxing that much of the rest of mobile security depends on.
- Detection looks for known files/packages, out-of-sandbox write ability, unusual syscall behavior, or known bypass-tool signatures.
- It's an arms race — jailbreak tools actively hide from these checks, and a capable attacker can patch the detection logic itself.
- Realistic use: reduce opportunistic abuse, paired with server-side risk signals and step-up auth for sensitive actions.

### Follow-up / Cross Questions

- Why can't detection be reliable in principle?
  *Short answer:* It executes within the compromised environment — an attacker with root can intercept, patch, or spoof its results.
- Better complement for a banking app?
  *Short answer:* Server-side risk scoring (transaction patterns, device fingerprint inconsistencies, geo anomalies) plus step-up auth, which don't rely on the client self-reporting its own compromise.

---

## Q6. How do you keep secrets out of the app, and what about `.env` files?

### Short Answer

`react-native-config`/`.env` files are build-time *configuration*, not secrets — their values end up in the shipped bundle or native config and are extractable. Anything genuinely secret belongs server-side, with the app calling your authenticated backend.

### Deep Explanation

- A very common misconception: putting an API key in `.env` does not hide it — it's compiled into the artifact you ship.
- `.env` is right for non-secret environment differences: API base URLs, feature flags, environment names, public keys.
- Never commit `.env` files containing anything sensitive; use build flavors (Android) and schemes (iOS) for per-environment configuration.
- Runtime secrets that must vary should come from an authenticated config service after login, not be baked in.

### Follow-up / Cross Questions

- Does `react-native-config` encrypt values?
  *Short answer:* No — values are injected at build time into the bundle/native config and are fully extractable from the shipped artifact.
- What legitimately belongs in `.env`?
  *Short answer:* Non-secret per-environment config — API base URLs, environment names, feature flags, public identifiers.

---

## Q7. How do you evaluate the security risk of a third-party dependency?

### Short Answer

Check maintenance status, what native permissions/capabilities it requests, whether it phones home, its transitive dependency count, and whether you could replace it if abandoned — then actually read the source of anything handling credentials or network traffic.

### Deep Explanation

- Supply-chain risk is real for RN specifically: a compromised package runs with your app's full permissions, including access to whatever your Keychain calls retrieve (Q1's follow-up).
- Signals: last commit date, open-issue response time, download count, number of maintainers, presence of postinstall scripts.
- Native dependencies deserve more scrutiny than JS-only ones — they can do things JS can't.
- Lock versions and review lockfile diffs; an unexpected transitive bump is worth investigating.

### Follow-up / Cross Questions

- Why is a compromised RN dependency especially dangerous?
  *Short answer:* It runs inside your app with your app's permissions and can call the same secure-storage APIs your legitimate code uses.
- What's a cheap ongoing safeguard?
  *Short answer:* Pinned versions plus reviewing lockfile diffs on every dependency change — unexpected transitive bumps are the common vector.
