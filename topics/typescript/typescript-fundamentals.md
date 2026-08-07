# TypeScript Fundamentals

## Metadata

- Difficulty: Intermediate to Advanced
- Experience Level: 3–6 years
- Last Updated: 2026-08-07
- Source: Web-researched — GreatFrontEnd's 2026 senior TS interview guide + a current TS cheat sheet. Full citations: `resources/curated-resources.md`.

---

## Q1. `interface` vs. `type` — real difference?

### Short Answer

Both describe object shapes and mostly overlap. `interface` supports declaration merging and `extends`; `type` is more general — unions, tuples, primitives, mapped/conditional types, none of which `interface` can express.

### Deep Explanation

- Plain object shape: nearly identical behavior either way.
- `interface` can be declared multiple times and merges (see Q9); `type` cannot be redeclared.
- `interface X extends Y` vs. `type X = Y & {...}` — intersection conflicts resolve to `never` rather than erroring at declaration.
- Only `type` can express: `type Status = 'a'|'b'` (unions), `type Pair = [string, number]` (tuples), function types with baked-in generics.
- Convention: `interface` for extensible object/class shapes, `type` for everything else — style, not a compiler rule.

### Follow-up / Cross Questions

- Can two `type` aliases with the same name coexist like interfaces?
  *Short answer:* No — redeclaring a `type` name is a compile error; only `interface` merges.
- Runtime difference between them?
  *Short answer:* None — both fully erased at compile time.

---

## Q2. `unknown` vs. `any`?

### Short Answer

`any` accepts anything and disables checking entirely. `unknown` accepts anything but forces narrowing/assertion before use — the safe choice at boundaries where untrusted data enters (API responses, `JSON.parse`, `AsyncStorage`).

### Deep Explanation

- `any` is contagious — every expression derived from it also becomes `any`, silently spreading the loss of safety.
- `unknown` blocks property access until you prove the type via `typeof`/`instanceof`/a type guard/a schema validator.
- 2026 interview framing: "where does untrusted data enter your app, and do you type it `unknown` + narrow, or `any` and hope."

### Follow-up / Cross Questions

- Why is `any` called "contagious"?
  *Short answer:* Every value derived from an `any` (property access, calls) becomes `any` too, spreading the loss of safety silently.
- Does `unknown` provide runtime safety on its own?
  *Short answer:* No — purely compile-time discipline; a wrong/missing narrowing check is just as unsafe as `any` at runtime.

---

## Q3. Structural vs. nominal typing?

### Short Answer

TypeScript is structural — two types are compatible if their *shape* matches, regardless of name. Nominal typing (Java/Swift) requires an explicit declared relationship even for identical shapes.

### Deep Explanation

- `interface Point{x,y}` and `interface Vector{x,y}` are fully interchangeable — no `implements` needed.
- Object *literals* get "excess property checking" (stricter than variables) — a fresh literal with an unexpected field is likely a typo.
- Real consequence: `type UserId = string` and `type OrderId = string` are freely interchangeable — no error passing one where the other is expected (fixed via branded types, Q13).

### Follow-up / Cross Questions

- Why stricter checking on literals than variables?
  *Short answer:* A literal is freshly authored at that call site, so an extra field is likely a typo; an existing variable might legitimately carry extra fields elsewhere.
- A bug structural typing can hide that nominal typing would catch?
  *Short answer:* Two distinct ID types both `string` are freely interchangeable — passing an order ID where a user ID is expected compiles fine.

---

## Q4. Generics — what does `<T extends keyof U>` constrain?

### Short Answer

Generics parameterize over a type the way a function parameterizes over a value. `<T extends U>` restricts `T` to types compatible with `U`; `keyof U` is a union of `U`'s key names, so `K extends keyof U` means "K must be one of U's actual keys."

### Deep Explanation

- `function getProp<T, K extends keyof T>(obj: T, key: K): T[K]` — `T` inferred from the object, `K` constrained to real keys, return type `T[K]` is the exact property type.
- A typo'd key becomes a compile error, not a runtime `undefined`.
- Tests three things at once: generics, `keyof`, and indexed access types — a favorite combined interview probe.

### Follow-up / Cross Questions

- What if you used `<T>(obj: T, key: string): any` instead?
  *Short answer:* Loses safety both ends — `key` could be anything, return type is `any`; a typo only fails at runtime.
- Can a generic parameter have a default?
  *Short answer:* Yes — `<T = unknown>` lets callers omit the type argument and get a safe fallback.

---

## Q5. Discriminated unions — why the single most important state-modeling pattern?

### Short Answer

A union of object types sharing one literal "discriminant" field (`type`/`status`/`kind`), letting TypeScript narrow the exact variant in a `switch`. Makes invalid state combinations structurally impossible, not just "shouldn't happen."

### Deep Explanation

- Naive: `{isLoading, error, data}` allows `isLoading:true` + non-null `data` simultaneously.
- Discriminated: `{status:'idle'}|{status:'loading'}|{status:'success', data}|{status:'error', error}` — `success` structurally can't exist without `data`.
- `switch(state.status)` auto-narrows `state` inside each case — no cast needed.
- Pair with `default: return assertNever(state)` (a function typed to accept only `never`) — adding an unhandled variant later becomes a compile error, not a silent gap.

### Follow-up / Cross Questions

- How does the `assertNever` exhaustiveness pattern work mechanically?
  *Short answer:* Once every variant is handled, the remaining type in `default` narrows to `never`; an unhandled new variant makes it something else, failing to satisfy the `never` parameter.
- Why must the discriminant be a literal type, not plain `string`?
  *Short answer:* Narrowing compares the checked literal value against each variant's specific literal — a plain `string` field gives the compiler nothing to distinguish variants by.

---

## Q6. Type narrowing — what mechanisms does TypeScript recognize?

### Short Answer

`typeof`, `instanceof`, `in`, equality checks, `Array.isArray`, discriminant checks, and user-defined type guards (`value is Type`) — all trigger control-flow narrowing.

### Deep Explanation

- `if (typeof x === 'string')` narrows `x` to `string` inside that branch.
- Custom guard: `function isUser(v: unknown): v is User {...}` — the `v is User` annotation is what triggers narrowing on `true`; TypeScript trusts the annotation, doesn't verify the body's logic.
- A mismatched guard (wrong logic, correct annotation) compiles fine and narrows incorrectly — a real footgun.

### Follow-up / Cross Questions

- What if a type guard's logic doesn't match its `value is X` claim?
  *Short answer:* TypeScript trusts the annotation, not the logic — narrows incorrectly with no compiler warning, producing a false sense of safety.
- Does narrowing survive inside a callback/closure?
  *Short answer:* Not always — only if TypeScript can prove the narrowed variable wasn't reassigned before the closure runs.

---

## Q7. Core utility types — what does each do under the hood?

### Short Answer

`Partial<T>`, `Required<T>`, `Readonly<T>`, `Pick<T,K>`, `Omit<T,K>`, `Record<K,V>`, `ReturnType<T>`, `Parameters<T>`, `Awaited<T>` — all just mapped/conditional types from TS's own standard lib. You're expected to reimplement any of them.

### Deep Explanation

- `Partial<T> = { [K in keyof T]?: T[K] }` — a mapped type adding `?`.
- `Omit<T,K> = Pick<T, Exclude<keyof T, K>>`.
- Realistic senior usage: `Partial<Pick<User,'name'|'email'>>` for a PATCH payload — restricts *and* makes optional, stronger than `Partial<User>` alone (which allows protected fields like `id`/`role`).
- `Awaited<ReturnType<typeof fn>>` derives a type from an implementation instead of hand-duplicating it — stays in sync automatically.

### Follow-up / Cross Questions

- Why is `Partial<User>` weaker than `Partial<Pick<User,'name'|'email'>>` for a PATCH payload?
  *Short answer:* Plain `Partial<User>` makes every field optional including ones that should never be client-editable; `Pick` first restricts to the intended fields.
- Benefit of `Awaited<ReturnType<typeof fn>>` over a manual type?
  *Short answer:* Stays correct automatically if `fn` changes; a manually duplicated type has no structural link and can drift.

---

## Q8. Mapped types, conditional types, and `infer`?

### Short Answer

A mapped type transforms every property of a type (`{[K in keyof T]: ...}`). A conditional type (`T extends U ? X : Y`) branches at the type level. `infer`, usable only inside a conditional type's `extends` clause, captures part of the matched type.

### Deep Explanation

- `{-readonly [K in keyof T]-?: T[K]}` strips both `readonly` and optional — how `Required` and "deep mutable" utilities work.
- `type UnwrapPromise<T> = T extends Promise<infer U> ? U : T` — captures the resolved type if `T` matches `Promise<something>`.
- This exact pattern underlies `Awaited<T>` (recursively) and `ReturnType<T>` (`T extends (...args:any[])=>infer R ? R : any`).

### Follow-up / Cross Questions

- Can `infer` be used outside a conditional type's `extends` clause?
  *Short answer:* No — only valid there; no standalone meaning elsewhere.
- Custom `infer` unwrap vs. built-in `Awaited<T>`?
  *Short answer:* `Awaited<T>` handles nested/chained promises recursively; a naive single-level custom version wouldn't without adding that recursion.

---

## Q9. Declaration merging — where used in real code?

### Short Answer

TypeScript combining multiple same-name declarations (interfaces, or interface+class/function/enum) into one. Real use: augmenting a third-party library's ambient types without touching its source.

### Deep Explanation

- `interface Config{debug:boolean}` + `interface Config{logLevel:string}` merges into one requiring both — works only for `interface`, not `type`.
- Real pattern: `declare global { namespace Express { interface Request { user?: User } } }` adds a field to Express's `Request` everywhere, without forking the library.
- RN equivalent: augmenting `ReactNavigation.RootParamList` for fully typed `useNavigation()`/`useRoute()` app-wide.

### Follow-up / Cross Questions

- Why doesn't `type` support merging like `interface`?
  *Short answer:* `type` is meant to bind a name once; silent merging on redeclaration would make accidental, invisible type changes far too easy in a large codebase.
- Risk of relying heavily on global declaration merging?
  *Short answer:* Hard to discover where a merged property comes from, and colliding augmentations from different files can silently produce confusing composite types.

---

## Q10. What is `satisfies`, and how is it different from a type annotation?

### Short Answer

`satisfies T` validates a value against `T` like an annotation would, but *without* widening the value's inferred type — you keep both the validation and the literal-level precision.

### Deep Explanation

- `const theme: Record<string,string> = {primary:'blue'}` validates but widens `theme.primary` to plain `string`, losing the literal.
- `const theme = {primary:'blue'} satisfies Record<string,string>` validates the same way but keeps `theme.primary` as the literal `'blue'`.
- Best for config/variant-map objects where you want both missing-key detection *and* literal precision downstream.

### Follow-up / Cross Questions

- If `satisfies` doesn't widen, what stops an invalid extra key?
  *Short answer:* Full structural validation still happens at the point of declaration — a missing required key or (for literals) an unexpected extra key still fails to compile.
- What did people do before `satisfies` (TS 4.9)?
  *Short answer:* A small generic identity helper function called with an explicit type argument to validate shape while preserving inference — more awkward than the dedicated syntax.

---

## Q11. Template literal types — realistic use beyond "party trick"?

### Short Answer

Build new string-literal union types by combining existing ones, like template strings at the value level. Realistic use: derive event-handler names, CSS class unions, or route types from an existing type so they can never drift out of sync.

### Deep Explanation

- `[K in keyof T as \`on${Capitalize<string & K>}Changed\`]: (v: T[K]) => void` derives `{onThemeChanged, onPageSizeChanged, ...}` directly from `Settings`'s keys.
- Add a field to `Settings`, the handler type appears automatically — no hand-written duplicate to forget.
- Honest caveat: powerful but can be unreadable/overkill for a one-off component — knowing when *not* to reach for it matters too.

### Follow-up / Cross Questions

- What does the `as` clause inside a mapped type do?
  *Short answer:* Remaps each original key to a computed new key name (often a template literal), instead of keeping the original name.
- A legitimate reason to avoid this pattern even when it works?
  *Short answer:* Hard-to-read type-level errors for a small, stable, one-off API — sometimes hand-writing the handler types is more maintainable.

---

## Q12. `never` vs. `void`, and exhaustiveness checking?

### Short Answer

`void`: no meaningful return value (may still return). `never`: never successfully returns at all (always throws/loops), or "no value can have this type." `never`'s emptiness is what powers compile-time exhaustiveness checks.

### Deep Explanation

- `function fail(msg): never { throw ... }` — code after calling it is unreachable, and TS narrows correctly in branches that call it.
- As a type, `never` = the empty set. After a `switch` handles every union member, the `default` branch's remaining type is `never` — pass it to a `never`-only function; a new unhandled variant later breaks the build.

### Follow-up / Cross Questions

- Can a `void`-returning function still `return;`?
  *Short answer:* Yes — that's expected; `void` just signals callers shouldn't use the return value.
- Why can't `void` power the exhaustiveness pattern instead of `never`?
  *Short answer:* `void` still represents a producible value (`undefined`) — doesn't express "provably unreachable" the way `never` does.

---

## Q13. Branded types — what problem given structural typing?

### Short Answer

Attach a fake "phantom" property at the type level (`type UserId = string & {readonly __brand:'UserId'}`) to make two structurally identical types incompatible, recovering some nominal-typing safety without giving it up everywhere.

### Deep Explanation

- `UserId` and `OrderId` (both plain `string`) are normally interchangeable (Q3) — branding adds a property that only exists at the type level.
- A plain `string` no longer satisfies `UserId` — forces going through a "smart constructor" (`toUserId(id): UserId { return id as UserId }`) at a controlled boundary.
- The `__brand` never exists at runtime — pure type-system fiction via intersection.

### Follow-up / Cross Questions

- Does `__brand` exist on the runtime value?
  *Short answer:* No — purely compile-time; the underlying value is just a plain string/number at runtime.
- Why use a dedicated smart constructor instead of casting with `as` everywhere?
  *Short answer:* Centralizes any validation logic in one place and avoids every call site needing to know about the branding mechanism.

---

## Q14. `strictNullChecks` — what changes on vs. off?

### Short Answer

Off: `null`/`undefined` silently assignable to any type — a huge class of null-reference errors goes undetected. On: only assignable where explicitly included (`string | null`), forcing every "might be absent" case to be handled.

### Deep Explanation

- Bundled into `strict: true` (recommended baseline, along with `noImplicitAny`, `strictFunctionTypes`, etc.).
- With it on, `user: User` genuinely guarantees non-null at every call site (barring an explicit override).
- `!` (non-null assertion) is a zero-runtime-check escape hatch — wrong assumption fails at runtime exactly like `any` would have, just at one specific line.

### Follow-up / Cross Questions

- Is `strictNullChecks` bundled into `strict: true`, or separate?
  *Short answer:* Bundled — `strict: true` turns it on automatically, though it can also be toggled independently.
- Risk of frequent `!` usage?
  *Short answer:* Each one is an unchecked promise that silently fails at runtime if wrong — overuse reintroduces the bugs `strictNullChecks` was meant to eliminate.

---

## Q15. Function overloads — when needed over a union parameter?

### Short Answer

Overloads give a function multiple precise signatures so the return type depends on which one matched, instead of one less-precise union return type for every call. Use when a plain union parameter would force every caller to re-narrow the return value.

### Deep Explanation

- `function convert(input: string|number): string|number` forces every caller to handle a union return, even though a `string` in always yields `number` out.
- Overloads: separate `(input:string): number` / `(input:number): string` signatures, plus one broader implementation signature never exposed to callers.
- Adds real maintenance cost (multiple signatures to keep in sync) — worth it only when callers genuinely benefit from the tighter per-shape return type.

### Follow-up / Cross Questions

- Is the implementation signature visible to callers?
  *Short answer:* No — only the declared overload signatures are callable from outside; the implementation signature exists purely for the function body's own type-checking.
- When is a generic function better than overloads for the same problem?
  *Short answer:* When input/output can be expressed as one parameterized relationship (`<T>(x:T):T`) rather than a small fixed set of distinct shapes.
