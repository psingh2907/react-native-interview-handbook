# Testing React Native Apps

## Metadata

- Difficulty: Intermediate
- Experience Level: 3–6 years
- Last Updated: 2026-08-07
- Source: Web-researched (2026 RN testing landscape — Jest/Detox/Maestro comparisons) + practical knowledge. Full citations: `resources/curated-resources.md`.

---

## Q1. What does the testing pyramid look like for React Native, and why that shape?

### Short Answer

Roughly 70% unit (Jest — pure logic, reducers, hooks), 20% component/integration (React Native Testing Library), 10% E2E (Detox or Maestro). The proportion follows cost and speed — cheap fast tests catch most bugs; expensive slow ones cover only what matters most.

### Deep Explanation

- Unit: milliseconds, no device, pinpoints exactly what broke — right for business logic and data transformation.
- Component (RNTL): renders a tree in Node, verifies behavior across multiple units — higher cost, still no device.
- E2E: drives a real build on a simulator/device — slow (seconds to minutes), inherently flaky (real timing, animations, network), expensive to maintain.
- Principle: push verification as far *down* the pyramid as it can correctly live.

### Follow-up / Cross Questions

- Why is an E2E failure a less specific signal?
  *Short answer:* It exercises many layers at once, so it only tells you "something in this flow broke" — a unit failure points directly at one function.
- What can only E2E catch?
  *Short answer:* Real integration across the native boundary — a native module behaving differently than its mock, a visually broken transition, a genuine cross-screen regression.

---

## Q2. Unit test vs. RNTL component test — and why "behavior, not implementation"?

### Short Answer

A unit test calls a function directly. An RNTL test renders a component and asserts on what a *user* would perceive — visible text, a press's effect — deliberately avoiding internal state or structure, so refactors don't break tests that still describe correct behavior.

### Deep Explanation

- RNTL queries mirror user perception: `getByText('Submit')`, `getByRole`, not internal state inspection.
- Implementation-coupled example: asserting `state.count === 1` breaks if you refactor `useState` → `useReducer`, even though the counter still works.
- Behavior-focused example: asserting `getByText('1')` is visible after a press survives that refactor unchanged.
- The long-term payoff is trust — brittle tests get disabled or rubber-stamped instead of maintained.

### Follow-up / Cross Questions

- A concrete behavior vs. implementation assertion pair?
  *Short answer:* `getByText('Item added to cart')` after a press (behavior) vs. asserting an exact Redux action object was dispatched (implementation) — the first survives refactors.
- Why does this matter for maintenance specifically?
  *Short answer:* Implementation-coupled tests need updating on every unrelated refactor, which erodes trust until teams stop fixing them properly.

---

## Q3. Detox vs. Maestro — architectural difference, and how did 2026 shift?

### Short Answer

Detox is gray-box — it synchronizes with the app's internals (network idle, JS idle, animations) to know exactly when to proceed, giving very stable tests for real setup cost. Maestro is black-box — YAML tests driving the accessibility tree, near-zero setup, cross-framework, at the cost of relying on retry heuristics instead of precise synchronization.

### Deep Explanation

- A few years ago the consensus was Jest + Detox, full stop — Detox's deep integration made it the only one stable enough for CI gating, at a setup cost only larger teams absorbed.
- Maestro changed the tradeoff: `- tapOn: "Login"` / `- assertVisible: "Welcome"` needs no app instrumentation and works identically on RN, Flutter, and native.
- Current pragmatic answer: Maestro for straightforward coverage and fast setup; Detox where finer control and stability guarantees justify the investment. Both are legitimate.

### Follow-up / Cross Questions

- What does gray-box vs. black-box mean concretely?
  *Short answer:* Detox has instrumented visibility into internal state (network/JS idle, animations) to know when it's safe to proceed; Maestro only sees the accessibility tree, like a real user's screen.
- Why does Maestro's cross-framework support matter practically?
  *Short answer:* A company with mixed RN/native/Flutter apps can standardize one E2E tool and one body of team knowledge across all of them.

---

## Q4. Snapshot testing — what's it good for, and why is it over-relied on?

### Short Answer

It catches *unintended* changes by diffing rendered output against a saved baseline. It says nothing about correctness — a snapshot happily "passes" a broken component forever, as long as the brokenness doesn't change.

### Deep Explanation

- Structural limitation: snapshots detect *change*, not *correctness*. A baseline captured while broken keeps passing indefinitely.
- Practical failure mode: reflexively running `--updateSnapshot` on failures without reading the diff, especially under deadline — the suite becomes ceremony.
- Reasonable use: stable, rarely-changing components (design-system primitives). Poor substitute for behavioral assertions anywhere with real logic or frequent legitimate changes.

### Follow-up / Cross Questions

- Why doesn't a passing snapshot mean the component is correct?
  *Short answer:* It only compares against a previously saved baseline — if that baseline captured broken output, it keeps passing.
- The realistic discipline failure?
  *Short answer:* Approving snapshot diffs without reading them, converting the suite from a safety net into a rubber stamp.

---

## Q5. How do you test hooks and components depending on native modules, navigation, or global state?

### Short Answer

Mock anything unavailable in Node — native modules via `jest.mock`, navigation by wrapping in a test `NavigationContainer` (or mocking the hook), global state via a test store instance or a mocked hook return. Custom hooks are tested with a render helper rather than a full component.

### Deep Explanation

- Native modules are compiled platform code that simply doesn't exist in the Node test environment — a JS mock stands in for what native would return.
- A component calling `useNavigation()` throws outside a `NavigationContainer` — wrap it, or mock the hook if navigation isn't what's under test.
- Store: a seeded test-instance store verifies real store logic; mocking the hook return is simpler but skips that verification.
- Underlying principle: tests must be fast, deterministic, and isolated — anything slow, non-deterministic, or environment-dependent gets mocked.

### Follow-up / Cross Questions

- Why can't a native module's real implementation run in Jest?
  *Short answer:* It's compiled platform code that only exists inside a built app on a device/simulator — Node has no access to it.
- Mocking the store hook vs. using a test store instance?
  *Short answer:* Mocking is simpler and faster for pure rendering tests; a real test store also verifies selector/update logic, at more setup cost.

---

## Q6. What should you actually write tests for in an RN app, given limited time?

### Short Answer

Business logic and data transformation (cheapest, highest value), critical user flows end-to-end (login, checkout, whatever generates revenue), and any bug you've already fixed once — a regression test is the highest-ROI test you can write.

### Deep Explanation

- Pure logic — pricing, validation, date handling, reducers, sync/conflict resolution — is where correctness bugs are both most likely and cheapest to catch.
- E2E is expensive, so spend it only on flows where breakage is unacceptable, not on broad coverage.
- Every production bug is proof that a case was untested — writing the test as part of the fix prevents the same regression twice.
- Low-value: testing that a component renders without crashing, or testing framework behavior rather than your own.

### Follow-up / Cross Questions

- Why is a regression test the highest-ROI test?
  *Short answer:* The bug already proved that path is both reachable and easy to break — you have direct evidence the test is worth having.
- What's a genuinely low-value test?
  *Short answer:* Asserting a component "renders without crashing," or testing framework behavior rather than your own logic.

---

## Q7. How do you keep E2E tests from becoming flaky and getting disabled?

### Short Answer

Test IDs instead of text/position selectors, explicit waits on conditions instead of fixed sleeps, isolated deterministic test data, and disabling animations in the test build. A flaky suite gets ignored, which is worse than no suite.

### Deep Explanation

- Selecting by visible text breaks on copy changes and localization — `testID` is stable and intentional.
- `sleep(2000)` is the top flakiness source: too short on a slow CI machine, wasted time when fast. Wait for a condition instead.
- Shared mutable test data means tests interfere depending on run order — seed and reset per test.
- Animations cause timing races; disabling them in test builds removes a whole class of intermittent failures.
- Track flake rate as a real metric — a consistently flaky test should be fixed or deleted, not retried indefinitely.

### Follow-up / Cross Questions

- Why is a fixed sleep worse than waiting on a condition?
  *Short answer:* It's simultaneously too short on slow CI (flaky) and too long when things are fast (wasted time) — a condition wait adapts to actual state.
- What's the cost of tolerating a flaky suite?
  *Short answer:* People stop trusting failures and start re-running until green, which means real regressions get dismissed as flakes.
