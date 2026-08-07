# Testing React Native Apps

> **Scope:** Jest for unit/component tests, React Native Testing Library, Detox vs Maestro for E2E, snapshot testing's real value and limits, and how to structure a testing strategy across the pyramid.
>
> **Sourcing note:** Grounded in live web research this session on the current (2026) RN testing landscape — specifically the shift where Maestro has become a mainstream alternative to Detox-only E2E stacks, which wasn't the consensus a couple of years ago. Explanations and examples below are written fresh for this repo.

---

## 1. What does the testing pyramid actually look like for a React Native app, and why that proportion?

**Short Answer:** Roughly 70% unit tests (Jest, testing pure logic — reducers, utility functions, hooks in isolation), 20% integration/component tests (React Native Testing Library, testing components render and behave correctly together), and 10% end-to-end tests (Detox or Maestro, testing real user flows on a real/simulated device). The proportion follows cost and speed: unit tests are cheapest and fastest to write and run, E2E tests are the most expensive, slowest, and most brittle, so you want the many-cheap-tests-catch-most-bugs base with just enough expensive E2E coverage for the flows that actually matter.

**Deep Explanation:**
A unit test (`expect(formatCurrency(1050)).toBe('$10.50')`) runs in milliseconds with zero device/simulator overhead and pinpoints exactly what broke when it fails — cheap to write, cheap to run in CI on every commit, and the right tool for business logic, data transformations, and hooks that don't need real rendering to verify. A component test (rendering a `<LoginForm />` with React Native Testing Library and asserting that typing invalid credentials shows an error message) verifies multiple units working together correctly, at meaningfully higher cost (rendering overhead, more setup) but still runs in Node without a real device. An E2E test (Detox/Maestro driving an actual app build through a full login-to-checkout flow on a simulator/device) verifies the entire real system — navigation, native modules, actual rendering — at the highest cost: slow (seconds to minutes per test), flaky by nature (real timing, real animations, real network), and expensive to maintain as the app's UI evolves.

The 70/20/10 shape isn't a rigid law, but the underlying principle is: push verification as far down the pyramid as it can correctly live. A bug in a currency-formatting function should be caught by a millisecond unit test, not discovered because an E2E test asserting on displayed cart totals happened to fail three minutes into a CI run — that's both slower feedback and a much less specific signal about what actually broke.

**Follow-up/Cross Questions:**
- Why is an E2E test failure typically a less specific signal about the root cause than a unit test failure?
  *Short answer:* An E2E test exercises many layers (navigation, rendering, native modules, network) at once, so a failure only tells you "something in this multi-step flow broke," requiring further investigation to isolate the actual cause — a unit test failure points directly at the one function/module under test.
- What's a category of bug that unit and component tests structurally cannot catch, justifying the E2E layer's existence at all?
  *Short answer:* Real integration issues across the actual native boundary — a native module that behaves differently on a real device than its JS mock, a navigation transition that's visually broken, or a genuine cross-screen user flow regression — none of which a Node-based unit/component test environment can observe since it never runs the real native app.

---

## 2. What's the difference between a unit test and a React Native Testing Library component test, and why does RNTL push you toward testing "behavior, not implementation"?

**Short Answer:** A unit test calls a function/hook directly and asserts on its return value. An RNTL test renders an actual component tree (in a simulated environment, not a real device) and asserts on what a user would actually perceive — visible text, whether a button is pressable, what happens after a simulated tap — deliberately avoiding assertions on internal implementation details like component state or which specific sub-component rendered.

**Deep Explanation:**
RNTL's API is intentionally built around querying the rendered output the way a user would perceive it — `getByText('Submit')`, `getByRole('button')` — rather than reaching into a component's internal state or props directly. This is a deliberate design philosophy (RNTL is a React Native-specific implementation of the same principles as React Testing Library on web): tests that assert on internal implementation details (a specific piece of internal state, a particular prop passed to a child) break every time you refactor *how* a component works internally, even when *what it does* from a user's perspective hasn't changed at all — exactly the kind of brittle, low-value test churn that erodes trust in a test suite over time.

A concrete comparison: testing a counter component by asserting `wrapper.state('count') === 1` after a simulated click is implementation-coupled — refactoring the counter to use `useReducer` instead of `useState` breaks the test even though the counter still works correctly. Testing by asserting `getByText('1')` is visible after firing the button's press event tests the same underlying behavior in a way that survives that internal refactor completely unchanged, because it only cares about what the user actually sees.

**Follow-up/Cross Questions:**
- Give a concrete example of an RNTL query that's testing behavior vs one that would be testing implementation instead.
  *Short answer:* `getByText('Item added to cart')` after simulating an "Add to Cart" press tests behavior (what the user perceives); directly checking that a specific Redux action object was dispatched with exact internal shape tests implementation — the former survives internal refactors, the latter breaks on them even when user-facing behavior is unchanged.
- Why does testing "behavior, not implementation" matter more for long-term test suite maintenance than it might initially seem?
  *Short answer:* Implementation-coupled tests require updating every time you refactor internals for unrelated reasons (performance, code organization), creating maintenance friction that eventually leads teams to distrust or disable tests rather than fix them — behavior-focused tests only need updating when actual user-facing behavior genuinely changes.

---

## 3. Detox vs Maestro for E2E testing — what's the real architectural difference, and how did the 2026 recommendation shift from a couple of years ago?

**Short Answer:** Detox is a "gray-box" E2E framework — it synchronizes directly with your app's internal activity (network requests, animations, the JS thread's idle state) to know precisely when the app has settled and it's safe to proceed to the next test step, which requires meaningful setup but produces very stable, fast tests. Maestro is a "black-box" framework — tests are written in simple declarative YAML, it drives the app purely through the accessibility tree the way a real user would, with minimal setup and no special app instrumentation required, trading some of Detox's fine-grained synchronization precision for dramatically lower setup cost and cross-framework portability (works on Flutter/native apps too, not just RN).

**Deep Explanation:**
A few years ago, the RN testing consensus was narrower: Jest for units, Detox for E2E, full stop — Detox's deep integration with the app's internals (it literally waits for the JS thread, network requests, and animations to genuinely settle before proceeding) made it the only framework stable enough to trust for CI-gate-worthy E2E tests, at the cost of a real setup investment (instrumenting the app, configuring test builds) that only larger, dedicated teams typically had bandwidth for. Maestro's rise changed this trade-off: its YAML-based, declarative test format (`- tapOn: "Login"` / `- assertVisible: "Welcome"`) requires close to zero app-side setup, works across React Native, Flutter, and fully native apps identically, and is dramatically faster to get a team's first E2E tests running — at the cost of relying on built-in retry/wait heuristics rather than Detox's precise internal synchronization, which can occasionally still show flakiness Detox's deeper integration avoids.

The current, pragmatic 2026 answer most sources converge on: Maestro for straightforward E2E coverage and teams wanting fast, low-maintenance tests without native-side instrumentation work; Detox for teams that need its finer-grained control and stability guarantees for performance-sensitive or highly complex flows, and are willing to invest the setup cost. Neither has fully displaced the other — the honest senior answer acknowledges both are legitimate current choices depending on team size, existing investment, and how much E2E stability precision actually matters for the specific app.

**Follow-up/Cross Questions:**
- What does "gray-box" vs "black-box" actually mean in terms of what each framework can see about the app under test?
  *Short answer:* Detox ("gray-box") has instrumented visibility into the app's internal state (network idle, JS thread idle, ongoing animations) to know precisely when it's safe to proceed; Maestro ("black-box") only observes what's externally visible via the accessibility tree, the same information a real user's screen would present, with no special internal insight.
- Why does Maestro's cross-framework portability (RN, Flutter, native) matter as a practical selection factor, beyond the RN-specific comparison?
  *Short answer:* A company running a mixed stack (some native screens, some RN, or a Flutter app alongside an RN app) can standardize E2E tooling and team knowledge across all of them with Maestro, rather than needing separate, framework-specific E2E tooling and expertise per codebase.

---

## 4. What is snapshot testing, what's it actually good for, and why is it commonly over-relied on?

**Short Answer:** A Jest snapshot test renders a component, serializes its output to a text representation, and saves that as a "snapshot" file — subsequent test runs compare the current render output against the saved snapshot and fail if they differ, requiring an explicit review-and-update step. It's genuinely good at catching *unintended* UI changes (a refactor that accidentally altered unrelated markup), but it says nothing about whether the app actually works correctly from a user's perspective — a snapshot can "pass" a broken feature just as easily as a working one, as long as the broken output matches whatever was previously saved.

**Deep Explanation:**
The core limitation is structural, not incidental: a snapshot test has no concept of "correct" — it only has a concept of "changed." If a component was already broken when the snapshot was first captured, the snapshot test will happily keep "passing" forever, because it's only checking for *drift* from that (broken) baseline, not verifying actual correctness against any independent standard. Worse, in practice, developers under time pressure often reflexively run `jest --updateSnapshot` on a failing snapshot test without carefully reviewing what actually changed and whether that change was intended — at which point the snapshot test has degraded into pure ceremony, no longer providing any real safety net.

The realistic, senior-level framing: snapshot tests are a reasonable, low-effort addition for catching accidental visual/structural regressions in components with genuinely stable, rarely-changing output (a design-system primitive, a rarely-touched layout component) — but they're a poor substitute for RNTL-style behavioral assertions (Q2) for anything with meaningful logic or frequent legitimate changes, where the constant need to review and re-approve snapshot diffs becomes noise that trains developers to stop actually reading them.

**Follow-up/Cross Questions:**
- Why doesn't a passing snapshot test guarantee a component is actually correct?
  *Short answer:* Snapshot tests only detect *change* from a previously saved baseline, not correctness against any independent standard — if the baseline itself captured broken or unintended output, the test will keep passing indefinitely as long as nothing changes further.
- What's a realistic failure mode of a team's snapshot-testing discipline in practice?
  *Short answer:* Developers reflexively approving snapshot diffs (`--updateSnapshot`) without carefully reviewing what changed, especially under deadline pressure, which silently converts the snapshot suite from a real safety net into a rubber-stamping ritual that no longer catches genuine regressions.

---

## 5. How do you test a custom hook or a component that depends on native modules, navigation, or global state — what has to be mocked, and why?

**Short Answer:** Anything that isn't available or safely runnable in the Node-based Jest test environment — real native module calls, a real navigation container, a real global store's actual persistence layer — needs to be mocked or wrapped in the relevant testing utility's provider so the component under test can render and behave correctly without those real dependencies actually executing. Custom hooks specifically are tested via `@testing-library/react-hooks`-style render helpers that let you call the hook and interact with its returned state/functions without needing a full component.

**Deep Explanation:**
A component that calls `useNavigation()` will throw outside a `NavigationContainer` context — testing it requires wrapping the render in a test `NavigationContainer` (or mocking the hook's return value directly if navigation behavior itself isn't what's under test). A component that calls a native module (say, a Bluetooth scan function) needs that native module mocked at the JS boundary — Jest's manual mocks (`jest.mock('react-native-ble-manager', () => ({...}))`) substitute a fake implementation, since the real native code simply doesn't exist in the Node test environment at all (there's no device, no OS, no native binary to call into). A component reading from a global Zustand/Redux store typically gets tested either by wrapping it in a test-specific store instance seeded with known state, or by mocking the store hook's return value directly, depending on whether the test cares about the store's actual update logic or just the component's rendering given some state.

The underlying principle tying all of this together: a unit/component test's entire value depends on it being fast, deterministic, and isolated — any dependency that would make it slow (a real network call), non-deterministic (real device timing), or environment-dependent (a real native module that doesn't exist outside a real device) has to be mocked out, precisely so the test can focus on verifying the one thing it's actually meant to verify.

**Follow-up/Cross Questions:**
- Why can't a native module's real implementation simply run inside a Jest test the way JS-only code can?
  *Short answer:* Native modules are compiled platform code (Swift/Kotlin/Objective-C) that only exists once built into a real app binary running on a device or simulator — the Node.js environment Jest runs in has no access to that compiled native layer at all, so it must be substituted with a JS-side mock that stands in for whatever the native code would have returned.
- What's the tradeoff of mocking a global store's hook return value directly vs wrapping the test in a real (test-instance) store?
  *Short answer:* Mocking the hook return value is simpler and faster for tests focused purely on rendering given a known state, but it doesn't verify the store's actual update/selector logic works correctly — a real test-instance store catches integration bugs between the component and the store's actual behavior, at the cost of more test setup.
