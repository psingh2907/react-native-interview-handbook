# React Native Navigation

> **Scope:** React Navigation vs Wix's react-native-navigation, deep linking, stack/tab/drawer tradeoffs, typed navigation, and where Expo Router fits into the 2026 landscape.
>
> **Sourcing note:** Grounded in live web research this session — [Vincent Asscher's 2026 RN interview questions guide](https://dev.to/asscher/56-react-native-interview-questions-junior-to-senior-2026-234e), [LogRocket's React Navigation vs React Native Navigation comparison](https://blog.logrocket.com/react-navigation-vs-react-native-navigation/), and current (2026) Expo Router vs React Navigation writeups. Explanations and examples below are written fresh for this repo.

---

## 1. React Navigation vs Wix's react-native-navigation — what's the actual architectural difference, not just "which is more popular"?

**Short Answer:** React Navigation implements navigation *in JavaScript* — screens, transitions, and the navigation stack all live in the JS layer, rendered as regular RN components. react-native-navigation (Wix) implements navigation *natively* — each screen is a genuine native view controller/fragment managed by the OS's own navigation primitives, with JS only describing what to show. React Navigation is the default choice for most apps; a native-first alternative like Wix's only earns its complexity once a product has a measured, specific requirement that a pure-JS navigator can't satisfy.

**Deep Explanation:**
Because React Navigation's stack/tab/drawer are JS-rendered, transitions run through the same rendering pipeline as the rest of your app — which is exactly why performance tuning here overlaps heavily with general RN performance work (avoiding heavy screens blocking a transition, using `useNativeDriver`/Reanimated for the transition animations themselves). It's also why React Navigation is dramatically easier to customize deeply (fully custom transitions, fully custom tab bars) — you're just writing more RN components.

Wix's react-native-navigation delegates to `UINavigationController` on iOS and the Fragment/Activity navigation APIs on Android, so screen transitions get native-level smoothness essentially "for free" and for large apps with many screens, native navigation state management can reduce JS-thread overhead — but customization is inherently more constrained (you're working within what the native navigation primitive allows) and the library has historically had a steeper setup/maintenance cost. In 2026 the practical answer most teams land on: default to React Navigation (or Expo Router, see Q6) unless you have a specific, measured pain point — dropped frames during transitions on lower-end devices, or a product requirement for pixel-perfect native transition behavior — that a native-first navigator specifically solves.

**Follow-up/Cross Questions:**
- If React Navigation's transitions are JS-rendered, why don't they typically look janky compared to native navigation?
  *Short answer:* Modern React Navigation versions drive transitions through the native driver / Reanimated so the actual animation runs on the UI thread rather than the JS thread, closing most of the perceptible gap even though the navigation *state* and screen composition are still JS-managed.
- What's a concrete "measured pain point" that would justify switching to a native-first navigation library?
  *Short answer:* Consistently dropped frames during screen transitions specifically traced to JS-thread contention during navigation (not general app slowness) on your actual target devices, after ruling out easier fixes like reducing what renders during the transition itself.

---

## 2. How does deep linking work in React Navigation, and what has to be configured manually?

**Short Answer:** Deep linking maps external URLs (custom scheme like `myapp://`, or Universal Links/App Links for real `https://` URLs) to specific screens and params inside your navigation tree. React Navigation requires an explicit `linking` config object on `NavigationContainer` — a manual mapping from URL path patterns to screen names — that has to be kept in sync by hand as your navigation structure evolves; there's no automatic derivation from your screen structure the way file-based routing provides.

**Deep Explanation:**
The `linking` prop takes a `prefixes` array (the URL schemes/domains your app responds to) and a `config` object mapping route names to path patterns: `{ screens: { Profile: 'user/:id', Settings: 'settings' } }`. When the OS hands your app a URL (via a deep link tap, a Universal Link, or a cold launch from a link), React Navigation parses it against this config and dispatches the equivalent `navigate()` call with extracted params — `myapp://user/42` becomes navigating to the `Profile` screen with `{ id: '42' }`.

The "manual and has to be maintained" caveat matters in an interview because it's a real, recurring maintenance cost: add a new nested navigator or rename a screen, and the `linking` config needs a matching update, or that route silently stops deep-linking correctly with no compile-time warning. This is precisely the gap file-based routers (Expo Router) are designed to close — there, the URL structure *is* the file structure, so there's no separate config to drift out of sync.

**Follow-up/Cross Questions:**
- What's the difference between a custom URL scheme (`myapp://`) and a Universal Link/App Link for deep linking purposes?
  *Short answer:* A custom scheme only works if the app is already installed and the link is triggered from a context that understands custom schemes (another app, a QR code); Universal Links (iOS) / App Links (Android) use real `https://` URLs that work in any browser, falling back to a web page if the app isn't installed, and require domain verification (an `apple-app-site-association` / `assetlinks.json` file) to register.
- What happens if the app receives a deep link while it's already running vs a cold start from a killed state?
  *Short answer:* A running app receives the link via an event listener (`Linking.addEventListener`) and can navigate immediately from current state; a cold start requires reading the *initial* URL (`Linking.getInitialURL()`) and using it to construct the navigation state the app should mount into, which is a meaningfully different code path React Navigation's `linking` config handles for you but is worth understanding explicitly.

---

## 3. Stack, tab, and drawer navigators — what's the actual UX/architecture reasoning for choosing between them, not just "how do I configure one"?

**Short Answer:** Stack navigators model a sequence of screens you can push/pop (detail views, wizards, drill-downs) and are the backbone almost every app needs somewhere. Tab navigators model parallel, persistent top-level sections a user jumps between without a "back" relationship (Home/Search/Profile). Drawer navigators are for secondary, less-frequently-accessed destinations that don't deserve permanent screen real estate (settings, account switching, legal pages) — and they're usually nested *inside* a stack or alongside tabs, not used as the sole top-level navigator.

**Deep Explanation:**
The interview-relevant nuance is that these aren't mutually exclusive — real apps nest them: a tab navigator at the root (Home/Search/Profile), each tab containing its own stack navigator (so pushing into a detail screen from Home doesn't affect the Search tab's stack), with a drawer possibly wrapping the whole thing for account-level actions. Getting this nesting wrong is a common real mistake: putting every screen in one flat stack loses the "persistent tab state" behavior users expect (switching tabs and coming back should preserve where you were, not reset), while over-nesting stacks inside stacks inside drawers adds needless complexity and back-button confusion.

The UX principle worth stating explicitly in an interview: navigator choice should follow the mental model, not convenience — if two screens are "different views of the same task," that's a stack (back makes sense). If they're "different top-level modes of the app," that's tabs (switching isn't "going back"). If it's "an occasional escape hatch a user rarely needs," that's a drawer (or even simpler, a modal/menu, since drawers themselves have fallen out of favor for anything beyond a handful of rarely-used items).

**Follow-up/Cross Questions:**
- Why does nesting a stack navigator inside each tab (rather than one flat stack under the tabs) matter for user experience specifically?
  *Short answer:* It preserves each tab's own navigation history independently — switching from a Home tab three screens deep to the Search tab and back returns you to that same three-screens-deep Home state, rather than resetting or bleeding navigation state across unrelated tabs.
- When would a drawer navigator genuinely be the wrong choice even for "occasional" destinations?
  *Short answer:* When those destinations need to be reachable in one tap from anywhere (not buried behind a swipe/hamburger gesture many users don't discover), a persistent tab or a header button is usually a better-tested UX pattern than a drawer, which has measurably lower discoverability in mobile UX research.

---

## 4. How do you type navigation with TypeScript so `navigate()` calls and route params are checked at compile time?

**Short Answer:** Define a `RootParamList` type mapping every route name to its expected params type (or `undefined` for no params), then either pass it as a generic to your navigator's screen options or — for the New Architecture-era recommended approach — use declaration merging to augment React Navigation's own `ReactNavigation.RootParamList` global interface, which makes every `useNavigation()`/`useRoute()` call in the app automatically typed without repeating the generic everywhere.

**Deep Explanation:**
`type RootStackParamList = { Home: undefined; Profile: { userId: string }; Settings: undefined };` describes the whole stack's shape. Passing this as `StackNavigationProp<RootStackParamList, 'Profile'>` or `RouteProp<RootStackParamList, 'Profile'>` types a specific screen's navigation prop and route params — `navigation.navigate('Profile', { userId: '42' })` is now checked: a typo'd route name, a missing required param, or a wrong param type all become compile errors instead of runtime `undefined` surprises deep in a `route.params.userId`.

The declaration-merging approach (covered generally in `topics/typescript/typescript-fundamentals.md` Q9) is the more ergonomic version for larger apps: `declare global { namespace ReactNavigation { interface RootParamList extends RootStackParamList {} } }` in one file means every subsequent `useNavigation()` call anywhere in the codebase is automatically typed against `RootStackParamList` without needing to pass the generic explicitly at every call site — exactly the "augment a library's ambient types without touching its source" pattern that TypeScript file covers.

**Follow-up/Cross Questions:**
- What compile-time error do you get if you call `navigate('Profile')` without the required `userId` param, with proper typing set up?
  *Short answer:* TypeScript flags it as missing the required argument for that route's params — `navigate('Profile', { userId: string })` is required by the `RootStackParamList` type, so omitting the second argument (or passing the wrong shape) fails to compile rather than crashing at runtime when `route.params.userId` turns out to be `undefined`.
- Why is the global declaration-merging approach considered better for large apps than passing the generic parameter everywhere?
  *Short answer:* It centralizes the param-list type in one place and makes every hook call automatically correctly typed without any per-call-site boilerplate, avoiding both repetition and the risk of a screen accidentally being typed against a stale or wrong param list generic.

---

## 5. Explain the practical difference between `navigation.navigate()`, `navigation.push()`, and `navigation.replace()`.

**Short Answer:** `navigate()` goes to a screen if it's not already the top of the stack (or updates its params if it is) — it won't create a duplicate. `push()` always adds a new instance of the screen to the stack, even if one's already there (useful for the same screen type appearing multiple times, like drilling into nested comments). `replace()` swaps the current screen out for a new one without adding to the stack's history — the replaced screen isn't reachable via back.

**Deep Explanation:**
This distinction trips people up because `navigate()`'s "smart" behavior (don't duplicate, just update) is usually what you want for typical "go to this screen" actions, but it's the wrong choice the moment you genuinely need multiple stacked instances of the same screen type — a classic case is a comment thread where tapping a reply pushes another instance of the same `CommentDetail` screen, and `navigate()` would just re-focus the existing one instead of drilling deeper. `push()` is the explicit "I want a new instance regardless" tool for exactly that case.

`replace()` matters for flows where "back" shouldn't return to the screen you're leaving — the canonical example is a login screen: after successful auth, you `replace()` into the authenticated app's home screen rather than `navigate()`, so pressing back from home doesn't return the user to the login screen they just left (which would be a confusing, broken-feeling UX, and a real security consideration if the login screen shouldn't be re-reachable post-auth).

**Follow-up/Cross Questions:**
- Why is using `replace()` after a successful login considered a security-adjacent decision, not just a UX nicety?
  *Short answer:* Leaving the login screen reachable via back after authenticating can expose stale form state, allow re-triggering an auth flow unexpectedly, or in the worst case let someone navigate back into a pre-auth state that doesn't correctly reflect the user's now-authenticated session.
- What would happen if you used `push()` for every navigation action app-wide instead of the default `navigate()` behavior?
  *Short answer:* The stack would grow unboundedly with duplicate screen instances every time a user revisits already-open screens, bloating memory usage and producing an unnaturally deep back-stack the user has to repeatedly press back through to actually leave a section of the app.

---

## 6. What is Expo Router, and how does it change the deep-linking/navigation config story compared to React Navigation directly?

**Short Answer:** Expo Router is a file-based routing layer built on top of React Navigation — your file structure under an `app/` directory *is* your navigation structure and your URL structure simultaneously, similar to Next.js's app router on the web. This eliminates the separate, manually-maintained `linking` config from Q2 entirely: deep linking, universal links, and even web routing (RN Web) are derived automatically from the same file tree that defines your screens.

**Deep Explanation:**
A file at `app/user/[id].tsx` automatically becomes both the `Profile`-equivalent screen *and* the route pattern `user/:id` for deep linking — there's no separate `linking` config object to keep in sync, because the routing configuration and the screen definition are the same artifact. This directly solves the maintenance-drift problem from Q2 (add a new nested route, and it's automatically deep-linkable, because the file's location *is* the deep link path).

The tradeoff worth being honest about in an interview: file-based routing is a different mental model that not every team wants to adopt (it changes how you think about organizing screens and layouts, via `_layout.tsx` files for nested navigators), and it ties you more tightly to Expo's tooling and conventions. Current guidance for most new React Native projects — especially Expo-based ones — leans toward starting with Expo Router specifically for this automatic deep-linking/web-parity benefit and reduced boilerplate, while projects with an existing large React Navigation codebase, or teams with a strong preference for explicit, code-based route configuration, reasonably stick with plain React Navigation.

**Follow-up/Cross Questions:**
- Does adopting Expo Router mean giving up React Navigation's underlying navigators (stack/tabs/drawer)?
  *Short answer:* No — Expo Router is built directly on top of React Navigation's navigators; you're still getting stack/tab/drawer behavior underneath, just configured through file structure and `_layout.tsx` files instead of explicit navigator component trees.
- What's a concrete case where a team would still choose plain React Navigation over Expo Router in 2026?
  *Short answer:* A large existing app already built on explicit React Navigation configuration, where migrating to file-based routing would be a significant, low-value rewrite, or a team with strong conventions/tooling already built around code-based route definitions that a filesystem-driven model would disrupt.
