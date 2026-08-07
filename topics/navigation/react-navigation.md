# React Native Navigation

## Metadata

- Difficulty: Intermediate
- Experience Level: 3–6 years
- Last Updated: 2026-08-07
- Source: Web-researched (2026 RN interview guides, LogRocket navigation comparison, Callstack's React Navigation posts) + practical knowledge. Full citations: `resources/curated-resources.md`.

---

## Q1. React Navigation vs. Wix's react-native-navigation — architectural difference?

### Short Answer

React Navigation implements navigation *in JavaScript* — screens and transitions are RN components. Wix's implements it *natively* — each screen is a real native view controller/fragment. React Navigation is the default; native-first only earns its complexity with a measured, specific need.

### Deep Explanation

- React Navigation: JS-rendered means far easier deep customization (custom transitions, custom tab bars) — you're just writing more RN components.
- Wix's: delegates to `UINavigationController`/Fragment APIs — native-level transition smoothness for free, lower JS-thread overhead at scale, but constrained customization and steeper setup.
- Modern React Navigation drives transitions through the native driver/Reanimated, so the animation runs on the UI thread even though navigation *state* is JS-managed — this closes most of the perceptible gap.

### Follow-up / Cross Questions

- If transitions are JS-rendered, why don't they look janky?
  *Short answer:* The animation itself runs on the UI thread via the native driver/Reanimated — only navigation state and screen composition stay in JS.
- What measured pain point would justify switching to native-first?
  *Short answer:* Consistently dropped frames during transitions traced specifically to JS-thread contention during navigation, after ruling out easier fixes like reducing what renders mid-transition.

---

## Q2. How does deep linking work, and what must be configured manually?

### Short Answer

Maps external URLs (custom scheme `myapp://`, or Universal Links/App Links) to screens and params. React Navigation needs an explicit `linking` config on `NavigationContainer` — a manual URL-pattern-to-screen mapping you maintain by hand as the nav structure changes.

### Deep Explanation

- `linking = { prefixes: ['myapp://'], config: { screens: { Profile: 'user/:id' } } }` — `myapp://user/42` navigates to `Profile` with `{id:'42'}`.
- Maintenance cost is real: rename a screen or add a nested navigator and the config silently drifts, with no compile-time warning.
- Cold start vs. running app are different code paths — `Linking.getInitialURL()` vs. an event listener.
- This drift problem is exactly what file-based routing (Expo Router, Q6) eliminates.

### Follow-up / Cross Questions

- Custom scheme vs. Universal/App Links?
  *Short answer:* A custom scheme only works if the app is installed and the link is triggered from a scheme-aware context; Universal/App Links use real `https://` URLs that fall back to a web page, and require domain verification files.
- Deep link while running vs. cold start from killed?
  *Short answer:* Running → an event listener fires and you navigate from current state; cold start → read the *initial* URL and construct the navigation state the app mounts into.

---

## Q3. Stack, tab, and drawer — what's the actual reasoning for each?

### Short Answer

Stack models a push/pop sequence (detail views, wizards) — every app needs one somewhere. Tabs model parallel top-level sections with no "back" relationship. Drawer is for secondary, infrequently-accessed destinations — usually nested inside a stack/tabs, rarely the sole top-level navigator.

### Deep Explanation

- Real apps nest them: tabs at the root, each tab containing its own stack, possibly a drawer wrapping everything.
- Getting nesting wrong is a common real mistake — one flat stack loses persistent per-tab state users expect.
- UX principle: match the mental model. Same task, different depth → stack. Different top-level modes → tabs. Rare escape hatch → drawer (or a modal/menu, since drawers have low discoverability).

### Follow-up / Cross Questions

- Why nest a stack inside each tab instead of one flat stack under the tabs?
  *Short answer:* Preserves each tab's independent history — switching away from a 3-deep Home tab and back returns to that same depth instead of resetting.
- When is a drawer the wrong choice even for "occasional" destinations?
  *Short answer:* When they need to be one tap from anywhere — a drawer buried behind a hamburger/swipe has measurably lower discoverability than a tab or header button.

---

## Q4. How do you type navigation so `navigate()` calls and params are checked?

### Short Answer

Define a `RootParamList` mapping route names to param types, then either pass it as a generic per screen, or (better for large apps) use declaration merging to augment `ReactNavigation.RootParamList` globally so every `useNavigation()`/`useRoute()` is typed automatically.

### Deep Explanation

- `type RootStackParamList = { Home: undefined; Profile: { userId: string } }`.
- Per-screen: `StackNavigationProp<RootStackParamList, 'Profile'>` / `RouteProp<...>`.
- Global: `declare global { namespace ReactNavigation { interface RootParamList extends RootStackParamList {} } }` — no per-call-site generic needed anywhere.
- React Navigation 8's typed hooks improved this further: passing a screen name to `useRoute`/`useNavigation` yields more specific types with fewer unsafe casts or bulky composite types.

### Follow-up / Cross Questions

- What error do you get calling `navigate('Profile')` without the required param?
  *Short answer:* A compile error for the missing required argument, instead of a runtime crash when `route.params.userId` turns out `undefined`.
- Why is global declaration merging better than per-screen generics in a large app?
  *Short answer:* Centralizes the param list in one place and types every hook call automatically — no repetition, and no screen accidentally typed against a stale generic.

---

## Q5. `navigate()` vs. `push()` vs. `replace()`?

### Short Answer

`navigate()` goes to a screen if not already on top (updates params if it is) — won't duplicate. `push()` always adds a new instance. `replace()` swaps the current screen without adding history — the replaced screen isn't reachable via back.

### Deep Explanation

- `navigate()`'s no-duplicate behavior is wrong when you genuinely need stacked instances — e.g., drilling into nested comment threads, where `navigate()` would just refocus the existing screen.
- `replace()` after login is the canonical use: back from home shouldn't return to the login screen.
- `goBack()`, `popToTop()`, and `reset()` round out the set — `reset()` for wholesale state replacement (post-logout, deep-link entry).

### Follow-up / Cross Questions

- Why is `replace()` after login security-adjacent, not just UX?
  *Short answer:* A reachable post-auth login screen can expose stale form state or let someone navigate back into a pre-auth state that misrepresents the session.
- What if you used `push()` for everything?
  *Short answer:* The stack grows unboundedly with duplicate instances, bloating memory and forcing the user through a needlessly deep back-stack.

---

## Q6. What is Expo Router, and how does it change the config story?

### Short Answer

File-based routing built on React Navigation — the file structure under `app/` *is* both your navigation structure and your URL structure. Eliminates the manually-maintained `linking` config from Q2 entirely.

### Deep Explanation

- `app/user/[id].tsx` is simultaneously the screen *and* the `user/:id` deep link route — no separate config to drift.
- Nested navigators come from `_layout.tsx` files rather than explicit navigator component trees.
- Also gives web parity (RN Web) from the same file tree.
- Tradeoff: a different mental model, tighter coupling to Expo tooling — teams with a large existing React Navigation codebase reasonably stay put.

### Follow-up / Cross Questions

- Does Expo Router mean giving up stack/tab/drawer navigators?
  *Short answer:* No — it's built on React Navigation's navigators; you configure them via file structure and `_layout.tsx` instead of component trees.
- When would a team still choose plain React Navigation in 2026?
  *Short answer:* A large existing app where migrating to file-based routing is a low-value rewrite, or a team with tooling built around code-based route definitions.

---

## Q7. How do you pass data between screens, and what shouldn't go in route params?

### Short Answer

`navigate('Screen', { id })` for small serializable values. Don't put large objects, functions, or non-serializable values in params — pass an ID and read the full object from your store/cache on the destination screen.

### Deep Explanation

- Params are held in navigation state, which can be serialized for state persistence and deep linking — non-serializable values break both and trigger a dev warning.
- Passing a function as a param (a callback for the child to call) is a common anti-pattern — use a store, context, or `navigation.setParams`/an event instead.
- Large objects in params bloat navigation state and duplicate the source of truth.

### Follow-up / Cross Questions

- Why does React Navigation warn about non-serializable params?
  *Short answer:* They break state persistence and deep-link reconstruction, both of which require navigation state to be serializable.
- How should a detail screen return a result to the screen that opened it?
  *Short answer:* Update shared state (store/context) that the previous screen reads, or use `navigation.navigate` back with params — not by passing a callback function down as a param.

---

## Q8. What is the navigation lifecycle, and how does it differ from React's mount/unmount?

### Short Answer

A screen navigated *away* from typically stays mounted in the stack — so `useEffect` cleanup doesn't fire. Use `useFocusEffect` / the `focus` and `blur` events when you need "screen became visible / stopped being visible" behavior.

### Deep Explanation

- Pushing screen B over A does *not* unmount A — A's effects, timers, and subscriptions keep running.
- This is a real bug source: a polling interval started in `useEffect(..., [])` keeps polling while the user is three screens deep.
- `useFocusEffect(useCallback(() => { start(); return () => stop(); }, []))` ties the work to focus, not mount.
- `useIsFocused()` is the boolean equivalent when you need conditional rendering rather than an effect.

### Follow-up / Cross Questions

- Why doesn't `useEffect`'s cleanup fire when you navigate away?
  *Short answer:* The screen remains mounted in the navigator's stack — React never unmounts it, so cleanup doesn't run until it's actually popped.
- Concrete bug this causes?
  *Short answer:* A polling interval or video player started on mount keeps running (burning battery/data) while the user is on a completely different screen.

---

## Q9. How would you handle an auth flow's navigation structure?

### Short Answer

Conditionally render entirely different navigators based on auth state — an auth stack (Login/Signup) when logged out, the main app navigator when logged in — rather than navigating between them imperatively.

### Deep Explanation

- `{ isLoggedIn ? <AppStack /> : <AuthStack /> }` inside the `NavigationContainer`.
- Switching the rendered navigator resets the stack automatically — no `replace()` gymnastics, and no chance of navigating "back" into the wrong flow.
- A third state usually matters: a loading/splash state while restoring a persisted token, so you don't flash the login screen for an already-authenticated user.
- Deep links arriving while logged out need to be held and replayed post-login.

### Follow-up / Cross Questions

- Why is conditionally rendering navigators better than `navigate()`ing between auth and app screens?
  *Short answer:* Swapping the navigator discards the old stack entirely — no leftover history to accidentally go back into, and no manual reset logic.
- What's the third state people forget?
  *Short answer:* "Restoring session" — without it you flash the login screen before the persisted token is read, which looks broken.
