# TypeScript Fundamentals

> **Scope:** `interface` vs `type`, generics, structural typing, utility types, discriminated unions, `unknown` vs `any`, type narrowing, declaration merging, and the senior-level patterns (conditional types/`infer`, `satisfies`, branded types, template literal types) that 2026 interviews have shifted toward. Format: Short Answer → Deep Explanation → Follow-up/Cross Questions (inline short answers).
>
> **Sourcing note:** Grounded in live web research this session — specifically [GreatFrontEnd's "TypeScript Interview Questions for Senior Developers (2026)"](https://www.greatfrontend.com/blog/typescript-interview-questions-for-senior-frontend-developers) and Tomas Listiak's ["The 45 TypeScript interview questions" cheat sheet](https://listiak.dev/blog/the-45-typescript-interview-questions-interview-cheat-sheet-i-wish-i-had) (both current 2026 posts), to make sure the topic list matches what's actually being asked right now rather than a generic textbook list. All code examples and explanations below are written fresh for this repo, not copied from those sources — see the note at the very bottom on how the two differ.

---

## 1. `interface` vs `type` — what's the actual difference, and when does it matter?

**Short Answer:** Both describe object shapes and largely overlap. `interface` supports declaration merging and `extends`-based inheritance and is the conventional choice for public object/class shapes; `type` is strictly more general — it can alias unions, intersections, tuples, primitives, and mapped/conditional types, none of which `interface` can express.

**Deep Explanation:**
For a plain object shape, `interface User { id: string; name: string }` and `type User = { id: string; name: string }` behave almost identically, including in error messages and structural compatibility. The differences that matter in practice: `interface` can be declared multiple times and TypeScript merges the declarations into one (see Q9); `type` cannot be redeclared. `interface` can `extends` another interface (or `implements` in a class); `type` uses `&` intersection to achieve a similar effect, but under different rules (conflicting property types produce `never` in an intersection rather than an error at declaration site).

Where `type` pulls ahead: `type Status = 'idle' | 'loading' | 'success' | 'error'` (unions), `type Pair = [string, number]` (tuples), `type Handler<T> = (arg: T) => void` (function types with generics baked in more naturally), and any mapped/conditional type — none of these are expressible as an `interface`. The common team convention: `interface` for object/class shapes that might need extension, `type` for everything else (unions, utility-type compositions, function signatures) — but this is a style preference, not a strict rule the compiler enforces.

**Follow-up/Cross Questions:**
- Can two `type` aliases with the same name coexist like interfaces can?
  *Short answer:* No — declaring `type Foo = ...` twice in the same scope is a compile error; only `interface` supports declaration merging.
- If you have an object shape that will never need declaration merging, does the choice matter for compiled output?
  *Short answer:* No — both `interface` and `type` are fully erased at compile time; there's zero runtime difference either way.

---

## 2. `unknown` vs `any` — why does `unknown` exist when `any` already does the same job of "accept anything"?

**Short Answer:** `any` accepts any value **and** lets you do anything with it with zero checking — it fully opts out of type safety. `unknown` accepts any value **but** forces you to narrow or assert its type before you can do anything with it, preserving safety at the boundary where untrusted data enters your program (API responses, `JSON.parse`, `localStorage`, third-party libraries).

**Deep Explanation:**
`let x: any = fetchData(); x.whatever.deeply.nested()` compiles with zero errors even if `whatever` doesn't exist — `any` is contagious and silently disables checking for everything it touches, which is exactly the failure mode strict TypeScript is meant to prevent. `let x: unknown = fetchData(); x.whatever` is a compile error — you're forced to prove what `x` actually is first, via a `typeof`/`instanceof` check, a user-defined type guard (`function isUser(v: unknown): v is User`), or a schema validator (Zod, io-ts) before TypeScript will let you access any property.

This is the single most common "senior-level" boundary question: where does untrusted data enter your app (network responses, deep-linked params, AsyncStorage reads, native module bridge results in RN), and do you type those entry points as `unknown` and narrow, or as `any` and hope? The GreatFrontEnd source above frames this precisely as a 2026 interview pattern — "we parse JSON from local storage, type it safely" — and the expected senior answer pairs `unknown` with an explicit narrowing function, not a blind assertion.

**Follow-up/Cross Questions:**
- Why is `any` described as "contagious"?
  *Short answer:* Once a value is typed `any`, every expression derived from it (property access, function calls, arithmetic) also becomes `any` by default, silently spreading the loss of type safety through anything that touches it.
- Does `unknown` provide any runtime safety on its own?
  *Short answer:* No — `unknown` is purely a compile-time discipline that forces you to write a narrowing check; if that check is wrong or missing, the runtime behavior is exactly as unsafe as `any` would have been.

---

## 3. What is structural typing, and how is it different from the nominal typing used in languages like Java or Swift?

**Short Answer:** TypeScript's type system is structural ("duck typing" at compile time) — two types are compatible if their shapes match, regardless of name or declared inheritance. Nominal typing (Java, Swift) requires an explicit declared relationship (implements/extends) for compatibility, even if the shapes are identical.

**Deep Explanation:**
`interface Point { x: number; y: number }` and `interface Vector { x: number; y: number }` are fully interchangeable in TypeScript — a function expecting `Point` happily accepts a `Vector` value, because TypeScript only checks "does this value have the required properties with compatible types," not "was this value declared as a `Point`." This is fundamentally different from Java, where a `Vector` object couldn't be passed where `Point` is expected unless `Vector implements Point` explicitly, regardless of matching fields.

Structural typing has real consequences worth knowing cold: excess properties are usually fine on existing variables (`const v: Point = someVectorValue` compiles even if `someVectorValue` has extra fields) but object *literals* get "excess property checking" (`const v: Point = { x: 1, y: 2, z: 3 }` errors on the literal specifically, because a fresh literal with an unexpected extra field is far more likely to be a typo than an intentional structural match). This distinction — literal checks are stricter than variable checks — is a frequent "gotcha" interview question in its own right.

**Follow-up/Cross Questions:**
- Why does TypeScript error on excess properties in object literals but not on existing variables assigned to the same type?
  *Short answer:* A literal is almost always freshly authored at that call site, so an unexpected extra property is far more likely a typo the compiler should flag; an existing variable might legitimately carry extra fields for other valid uses elsewhere, so TypeScript is more permissive there.
- Give an example of where structural typing can hide a real bug that nominal typing would have caught.
  *Short answer:* Two conceptually distinct ID types both declared as `type UserId = string` and `type OrderId = string` are structurally identical and freely interchangeable, so passing an order ID where a user ID is expected compiles with no error — solved via "branded types" (Q13).

---

## 4. What are generics, and what does `<T extends keyof U>` actually constrain?

**Short Answer:** Generics let a function, type, or class be parameterized over a type the same way a function is parameterized over a value — `function identity<T>(x: T): T` works for any `T` while keeping the input and output types linked. `<T extends U>` constrains the generic to only accept types compatible with `U`, and `keyof U` specifically produces a union of `U`'s property-name literals, so `<K extends keyof U>` means "K must be one of U's actual keys."

**Deep Explanation:**
Without generics, a reusable "get a property safely" helper would either be typed with `any` (losing all safety) or need to be duplicated per type. `function getProp<T, K extends keyof T>(obj: T, key: K): T[K] { return obj[key]; }` preserves full type information end to end: TypeScript infers `T` from the passed object, constrains `K` to only the keys that actually exist on `T` (so `getProp(user, 'nonExistentField')` is a compile error, not a runtime `undefined`), and the return type `T[K]` (an indexed access type) is exactly the type of that specific property — not a generic `unknown` or a union of all possible property types.

This pattern — `<T, K extends keyof T>` — is one of the most commonly tested generic constraints in interviews specifically because it demonstrates three concepts at once: generic type parameters, the `keyof` operator, and indexed access types (`T[K]`), combined to build something that would otherwise require unsafe casting.

**Follow-up/Cross Questions:**
- What happens if you write `function getProp<T>(obj: T, key: string): any` instead of constraining `K extends keyof T`?
  *Short answer:* You lose all safety at both ends — `key` could be any string including one that doesn't exist on `obj`, and the return type is `any`, so a typo'd property name would only fail at runtime instead of being caught at compile time.
- Can a generic type parameter have a default, and why would you use one?
  *Short answer:* Yes — `interface ApiResponse<T = unknown> { data: T; status: number }` lets callers omit the type argument and get a safe `unknown` fallback for `data`, rather than being forced to specify a type argument on every single usage.

---

## 5. Explain discriminated unions and why they're considered the single most important pattern for modeling UI/app state.

**Short Answer:** A discriminated union is a union of object types that all share one common "discriminant" property with distinct literal values (often `type`, `status`, or `kind`), letting TypeScript narrow the exact variant inside a `switch`/`if` purely from that one field. They matter because they make invalid state combinations structurally unrepresentable, instead of merely "shouldn't happen but technically could."

**Deep Explanation:**
Compare two ways to model an async data-fetch state. The naive version — `{ isLoading: boolean; error: Error | null; data: T | null }` — allows nonsensical combinations the type system can't rule out: `isLoading: true` with non-null `data` simultaneously, or `error` and `data` both set. The discriminated-union version — `{ status: 'idle' } | { status: 'loading' } | { status: 'success'; data: T } | { status: 'error'; error: Error }` — makes it *impossible* to construct a `success` variant without `data`, or an `error` variant without `error`, because each variant is its own distinct object type in the union.

Once you `switch (state.status)`, TypeScript automatically narrows `state` inside each `case` block to exactly that variant — inside `case 'success':`, `state.data` is accessible and correctly typed with no cast needed, and inside `case 'loading':`, trying to access `state.data` is a compile error because that variant doesn't have it. Pairing this with a `default: return assertNever(state)` helper (a function typed to accept only `never`) turns "someone added a new variant and forgot to handle it somewhere" from a silent runtime gap into a compile-time error the moment the union is extended — this exhaustiveness-checking pattern is exactly what the GreatFrontEnd source above flags as the top 2026 senior-level TypeScript interview question.

**Follow-up/Cross Questions:**
- How does the `assertNever` exhaustiveness-check pattern actually work mechanically?
  *Short answer:* `function assertNever(x: never): never { throw new Error(...) }` only type-checks if its argument is provably `never` — once every union variant is handled by earlier `case`s, the remaining type in the `default` branch narrows to `never`; adding an unhandled variant later makes that remaining type something other than `never`, which fails to satisfy the parameter and breaks the build.
- Why does the discriminant property need to be a literal type (not just `string`) for narrowing to work?
  *Short answer:* Narrowing works by TypeScript comparing the literal value checked in the branch (e.g., `'success'`) against each union member's specific literal discriminant value — if the property were typed as plain `string` on each variant, TypeScript couldn't distinguish which variant a given string value corresponds to.

---

## 6. What is type narrowing, and what are the different mechanisms TypeScript recognizes for it?

**Short Answer:** Type narrowing is TypeScript refining a variable's type within a specific code branch based on a runtime check you perform — `typeof`, `instanceof`, `in`, equality checks, array/`Array.isArray` checks, discriminant property checks, and custom user-defined type guard functions (`value is Type`) are all mechanisms the compiler recognizes and narrows on automatically.

**Deep Explanation:**
`function process(x: string | number) { if (typeof x === 'string') { x.toUpperCase() } }` — inside the `if` block, TypeScript narrows `x` from `string | number` down to just `string`, because `typeof x === 'string'` is a check the compiler specifically understands as a narrowing guard (part of what's called "control flow analysis"). The same applies to `instanceof` for class instances, the `in` operator for checking property presence on object unions, and direct equality checks against literal values.

For cases the built-in guards can't express, you write a **user-defined type guard**: `function isUser(value: unknown): value is User { return typeof value === 'object' && value !== null && 'id' in value && 'name' in value; }`. The `value is User` return-type annotation is what tells TypeScript "if this function returns `true`, narrow the argument to `User` in the calling branch" — the function body's actual logic isn't verified against the claim, so a badly-written type guard can lie to the compiler and produce a false sense of safety (worth mentioning explicitly in an interview as a real footgun).

**Follow-up/Cross Questions:**
- What happens if a user-defined type guard's runtime check doesn't actually match its `value is X` claim?
  *Short answer:* TypeScript trusts the annotation, not the logic — a mismatched guard compiles fine and narrows incorrectly, producing type-safe-looking code that can still crash at runtime, since the compiler never verifies the guard's internal correctness.
- Does narrowing survive being passed into a callback (e.g., inside a `.filter()` or a nested function)?
  *Short answer:* Not always — narrowing performed in an outer scope isn't guaranteed to persist inside a separate function/closure unless TypeScript can prove the narrowed variable can't have been reassigned in between, since closures could theoretically run after the value changed.

---

## 7. What are the built-in utility types every senior candidate is expected to know, and what does each one actually do under the hood?

**Short Answer:** `Partial<T>` (all properties optional), `Required<T>` (all properties required), `Readonly<T>` (all properties readonly), `Pick<T, K>` (keep only keys `K`), `Omit<T, K>` (remove keys `K`), `Record<K, V>` (build an object type with keys `K` all mapped to value type `V`), `ReturnType<T>` (extract a function's return type), `Parameters<T>` (extract a function's parameter tuple), and `Awaited<T>` (unwrap a `Promise`'s resolved type, including nested promises). All of them are just mapped or conditional types defined in TypeScript's own standard library — nothing magic, and you're expected to be able to reimplement any of them from scratch.

**Deep Explanation:**
`Partial<T>` is literally `type Partial<T> = { [K in keyof T]?: T[K] }` — a mapped type that iterates every key of `T` and adds `?`. `Pick<T, K extends keyof T>` is `{ [P in K]: T[P] }`. `Omit<T, K>` is defined in terms of `Pick` and `Exclude`: `Pick<T, Exclude<keyof T, K>>`. Knowing these definitions cold is exactly what separates "I've memorized what `Partial` does" from "I understand mapped types," because interviewers frequently ask you to implement one from scratch as a generics/`keyof` exercise (see Q4).

The realistic senior-level usage the GreatFrontEnd source highlights: combining `Pick` and `Partial` to model an API PATCH payload — `type UpdatePayload = Partial<Pick<User, 'name' | 'email' | 'timezone'>>` explicitly allows only those three fields to be optionally updated, while `id`, `role`, and `createdAt` remain structurally impossible to include, which is a stronger guarantee than a runtime "just don't send those fields" convention. `ReturnType`/`Parameters`/`Awaited` matter most when deriving types from existing implementation rather than hand-duplicating them — `type CurrentUser = Awaited<ReturnType<typeof getCurrentUser>>` keeps a derived type automatically in sync if the underlying function's shape changes, instead of a manually maintained duplicate type silently drifting out of sync.

**Follow-up/Cross Questions:**
- Why is `Partial<User>` for a PATCH payload considered a weaker answer than `Partial<Pick<User, 'name' | 'email'>>`?
  *Short answer:* Plain `Partial<User>` makes every field optional, including ones that should never be client-editable (like `id` or `role`) — combining `Pick` first restricts the payload to only the intended editable fields before making them optional.
- What's the difference between `Awaited<ReturnType<typeof fn>>` and just annotating the return type manually?
  *Short answer:* The derived version stays automatically correct if `fn`'s implementation changes, since it's computed from the actual function signature; a manually written duplicate type has no structural link to `fn` and can silently drift out of sync as the function evolves.

---

## 8. What are mapped types and conditional types, and how does `infer` fit into conditional types?

**Short Answer:** A mapped type transforms every property of an existing type according to a rule (`{ [K in keyof T]: SomeTransform<T[K]> }`) — it's the mechanism behind `Partial`, `Readonly`, etc. A conditional type (`T extends U ? X : Y`) picks between two types based on a type-level relationship, and `infer` — usable only inside the `extends` clause of a conditional type — captures part of the matched type into a new type variable you can use in the result.

**Deep Explanation:**
`type Nullable<T> = { [K in keyof T]: T[K] | null }` maps over every key of `T` and unions each property's type with `null` — a mapped type. Mapped types can also add/remove modifiers with `-`/`+` prefixes: `{ -readonly [K in keyof T]-?: T[K] }` strips both `readonly` and optional modifiers from every property, which is how `Required`'s and a "deep mutable" utility are typically implemented.

Conditional types operate at the type level the way a ternary operates at the value level: `type IsArray<T> = T extends any[] ? true : false`. Where this gets genuinely powerful is combining it with `infer` to *extract* a piece of a matched type rather than just branching: `type UnwrapPromise<T> = T extends Promise<infer U> ? U : T` says "if T matches the shape `Promise<something>`, capture that `something` as `U` and return it; otherwise return T unchanged." This exact pattern is how TypeScript's built-in `Awaited<T>` works (recursively, to handle nested/chained promises), and `ReturnType<T>`'s definition is `T extends (...args: any[]) => infer R ? R : any` — same mechanism, extracting the return position instead of a promise's resolved value.

**Follow-up/Cross Questions:**
- Can `infer` be used outside a conditional type's `extends` clause?
  *Short answer:* No — `infer` is only valid syntax within the `extends` clause of a conditional type; it has no meaning as a standalone type-level operator anywhere else.
- What's the practical difference between writing a custom `infer`-based unwrap type and just using TypeScript's built-in `Awaited<T>`?
  *Short answer:* For simple cases they're equivalent, but `Awaited<T>` is specifically built to handle nested/thenable-chained promises correctly (recursively unwrapping `Promise<Promise<T>>` down to `T`), which a naive single-level custom version wouldn't handle without adding the same recursion yourself.

---

## 9. What is declaration merging, and where does it actually get used in real codebases (vs just being interview trivia)?

**Short Answer:** Declaration merging is TypeScript combining multiple declarations of the same name (interfaces, namespaces, or an interface + a class/function/enum sharing that name) into a single, unified declaration. In real codebases, its most common legitimate use is **augmenting third-party library types** — extending an existing library's interface (like Express's `Request`, or React Navigation's param list types) without modifying that library's source.

**Deep Explanation:**
`interface Config { debug: boolean } interface Config { logLevel: string }` merges into a single `Config` type requiring both `debug` and `logLevel` — this works specifically for `interface` (not `type`, which errors on redeclaration). The "toy example" version of this question (declare the same interface twice, watch it merge) is genuinely interview trivia, but the pattern underlies a real, common need: extending a library's ambient types.

Concretely, in an Express app: `declare global { namespace Express { interface Request { user?: AuthenticatedUser } } }` in a `.d.ts` file adds a `user` field to Express's own `Request` interface everywhere in your codebase, without forking or patching Express's actual type definitions — TypeScript merges your declaration with the library's. React Native/React Navigation projects do the equivalent for typed route params: augmenting a global `ReactNavigation.RootParamList` interface so every `useNavigation()`/`useRoute()` call in the app is fully typed against your actual navigation structure, again without touching the library's source.

**Follow-up/Cross Questions:**
- Why doesn't `type` support declaration merging the way `interface` does?
  *Short answer:* `type` aliases are meant to bind a name to one specific type definition once — allowing silent merging on redeclaration would make it far too easy to accidentally and invisibly alter a type's meaning elsewhere in a large codebase, so TypeScript treats a duplicate `type` name as an error instead.
- What's a realistic risk of relying heavily on global declaration merging for library augmentation?
  *Short answer:* Because the augmentation applies globally and implicitly, it can be hard to discover where a merged property actually comes from when reading code that uses it, and colliding augmentations from two different files/packages can silently produce confusing composite types.

---

## 10. What is the `satisfies` operator, and how is it different from just annotating a variable's type directly?

**Short Answer:** `satisfies T` checks that a value is compatible with type `T` — exactly like a type annotation would — but *without* widening the value's inferred type to `T`. The variable keeps its own most specific inferred type (literal types, exact key set), so you get both the validation of an annotation and the precision of inference at the same time.

**Deep Explanation:**
`const theme: Record<string, string> = { primary: 'blue' }` validates that the object matches the `Record` shape, but it also widens `theme.primary`'s type to plain `string` — you lose the fact that it's specifically `'blue'`, and autocomplete/downstream literal-dependent logic degrades accordingly. `const theme = { primary: 'blue' } satisfies Record<string, string>` performs the same validation (still errors if the object doesn't match the shape) but leaves `theme`'s inferred type as `{ primary: string }` with `primary` still narrowed to the literal `'blue'` where TypeScript's control-flow analysis can use it — the best of both a type annotation and no annotation at all.

This is most valuable for configuration objects, design-system variant maps, and route/theme tables where you want the compiler to catch missing/invalid keys (the annotation's job) while still preserving literal-level precision for consumers of that object (the inference's job) — exactly the "button variant map" pattern the GreatFrontEnd source calls out as a concrete senior-level `satisfies` question.

**Follow-up/Cross Questions:**
- If `satisfies` doesn't widen the type, what actually stops someone from adding an invalid extra key to the object?
  *Short answer:* `satisfies` still performs full structural validation against the given type at the point of declaration — an object missing a required key, or (for object literals specifically) with an unexpected extra key, still fails to compile, exactly as a type annotation would.
- `satisfies` was added in TypeScript 4.9 — what did people do to get similar behavior before it existed?
  *Short answer:* The common workaround was a small identity helper function with a generic constraint (`function asType<T>(value: T) { return value }` called with an explicit type argument) to validate shape while preserving literal inference — functional, but noticeably more awkward than the dedicated `satisfies` syntax.

---

## 11. What are template literal types, and what's a realistic use case beyond "party trick"?

**Short Answer:** Template literal types build new string-literal union types by combining existing string literal types the same way template strings combine runtime values — `` `on${Capitalize<Key>}Changed` `` computed over a union of keys, for example. Realistic uses include deriving event-handler names, CSS class-name unions, and API route/URL types directly from an existing type, so they can never drift out of sync with it.

**Deep Explanation:**
Given `type Settings = { theme: 'light' | 'dark'; pageSize: number }`, a mapped type combined with a template literal type can programmatically derive `{ onThemeChanged: (v: 'light' | 'dark') => void; onPageSizeChanged: (v: number) => void }` directly from `Settings`'s own keys — using `[K in keyof T as \`on${Capitalize<string & K>}Changed\`]: (value: T[K]) => void`. If a new field is added to `Settings`, the corresponding handler type appears automatically; nobody has to remember to hand-write a matching `onXChanged` type alongside it.

This category of type — combining mapped types, key remapping (the `as` clause inside a mapped type), and template literal types — is exactly the kind of "derive an API surface from another type instead of duplicating it by hand" pattern the GreatFrontEnd source flags as a strong senior signal, precisely because it eliminates an entire class of "the types drifted out of sync with the data model" bugs. The honest caveat worth raising in an interview: this is genuinely powerful but can also be overkill/unreadable for a single one-off component — knowing when *not* to reach for it is part of a senior-level answer.

**Follow-up/Cross Questions:**
- What does the `as` clause inside a mapped type (`[K in keyof T as NewKeyExpr]`) actually do?
  *Short answer:* It lets a mapped type remap each original key to a computed new key name (often via a template literal type) instead of keeping the original key name, which is what enables deriving differently-named properties (like `onXChanged`) from an existing type's keys.
- What's a legitimate reason to avoid this pattern even when it would technically work?
  *Short answer:* The type-level transformation can become hard for other engineers to read and debug (errors surface as expanded, unreadable literal unions), so for a small, stable, one-off API it's often more maintainable to just hand-write the handler types directly.

---

## 12. What's the difference between `never` and `void`, and how does `never` power exhaustiveness checking?

**Short Answer:** `void` means "this function doesn't return a meaningful value" (it may still return, just nothing useful) — used for callbacks/handlers. `never` means "this function never successfully returns at all" (it always throws, loops forever, or is otherwise unreachable) — or, for a type rather than a function, "no value can ever have this type." `never`'s "no possible value" meaning is exactly what makes it useful for compile-time exhaustiveness checks on unions (see Q5).

**Deep Explanation:**
`function log(msg: string): void { console.log(msg) }` returns (implicitly `undefined`), it just has no useful return value the caller should rely on. `function fail(msg: string): never { throw new Error(msg) }` never returns control to the caller at all — this distinction matters for control-flow analysis: TypeScript knows code after a call to a `never`-returning function is unreachable, and will correctly narrow types in branches that call such a function (e.g., `if (!isValid) fail('bad input'); /* x is narrowed here, since the fail() branch never falls through */`).

As a *type* (rather than a function's return annotation), `never` represents the empty set — no value satisfies it. This is exactly why the exhaustiveness-check pattern from Q5 works: after a `switch` handles every member of a union, the "remaining" type in an unreached `default` branch is `never` (there's nothing left it could be) — passing that remaining value to a function typed to accept only `never` compiles fine; if a new union member is added and a `case` is missing, the remaining type is no longer `never`, and the compiler now rejects passing it, surfacing the gap immediately.

**Follow-up/Cross Questions:**
- Can a function that returns `void` still technically have a `return;` statement with no value?
  *Short answer:* Yes — `return;` (or falling off the end of the function) is exactly what a `void`-returning function is expected to do; `void` just signals callers shouldn't use the returned value for anything.
- Why can't `void` be used for the exhaustiveness-check pattern instead of `never`?
  *Short answer:* `void` still represents a real, producible value (`undefined`), so it doesn't express "this branch is provably unreachable" — only `never`'s "no value can exist here" meaning causes the compiler to flag a mismatch when a new, unhandled union variant appears.

---

## 13. What are branded (nominal-ish) types, and what real problem do they solve given TypeScript is structurally typed?

**Short Answer:** A branded type attaches a fake/"phantom" marker property to an otherwise plain type (e.g., `type UserId = string & { readonly __brand: 'UserId' }`) purely at the type level, to make two structurally-identical types (two different kinds of ID that are both just `string`) incompatible with each other despite structural typing normally treating them as interchangeable.

**Deep Explanation:**
As covered in Q3, `type UserId = string` and `type OrderId = string` are fully interchangeable under structural typing — a function expecting a `UserId` happily accepts any `string`, including one that's semantically an `OrderId`, and TypeScript has no way to catch that mistake since both types are literally identical (`string`) at the structural level. Branding fixes this by adding a property that doesn't exist at runtime but does exist at the type level: `type UserId = string & { readonly __brand: 'UserId' }`. A plain `string` is no longer assignable to `UserId` (it's missing `__brand`), so you're forced to go through an explicit "smart constructor" function (`function toUserId(id: string): UserId { return id as UserId }`) that performs the cast once, at a controlled boundary — after that, `UserId` and `OrderId` values can never be accidentally mixed up even though both are, underneath, just strings.

The `__brand` property never actually exists on the runtime value — it's purely a type-system fiction created via an intersection with an object type that's never truly constructed, then bridged with a single, deliberate `as` cast at the boundary. This is a targeted way to recover some of nominal typing's safety (see Q3) in specific high-risk spots — ID types, currency/unit types (cents vs dollars, meters vs feet) — without giving up structural typing everywhere else in the codebase.

**Follow-up/Cross Questions:**
- Does the `__brand` property exist on the actual JS value at runtime?
  *Short answer:* No — it's purely a compile-time fiction created via a type intersection; the underlying value is just a plain string (or number, etc.) with nothing extra attached at runtime.
- Why is a dedicated "smart constructor" function considered good practice for creating branded values, instead of casting with `as` at every call site?
  *Short answer:* Centralizing the cast in one function means validation logic (if any) only needs to live in one place, and it prevents every part of the codebase from needing to know about or repeat the branding mechanism directly.

---

## 14. How does the strict/gradual nature of TypeScript's typing show up in `strictNullChecks`, and what changes when it's off vs on?

**Short Answer:** With `strictNullChecks` off (or without `strict: true`, which enables it), `null` and `undefined` are silently assignable to every type, so `let name: string = null` compiles fine and a huge class of null-reference errors goes undetected. With it on, `null`/`undefined` are only assignable to a type that explicitly includes them (`string | null`), forcing every "this might be absent" case to be handled explicitly at compile time.

**Deep Explanation:**
`strictNullChecks` is one of the flags bundled into `strict: true` (which most codebases should enable, and interviewers generally expect you to know is the recommended baseline). Without it, TypeScript's type system essentially treats `null`/`undefined` as universal values assignable anywhere, which defeats a large part of the actual value of static typing — a `string` parameter could secretly be `null` at runtime with zero compiler warning anywhere along the way. With it on, a function parameter typed `user: User` genuinely guarantees a non-null `User` at every call site (barring an explicit `as`/`!` override), and any place that can legitimately be absent must say so explicitly via a union with `null`/`undefined`, which then forces callers to narrow (Q6) before using the value.

The `!` non-null assertion operator (`value!`) exists specifically as an escape hatch for cases where you, the developer, know something the type checker can't prove (e.g., a DOM query you know will succeed) — but it's a common interview follow-up to note that `!` performs zero runtime check; if you're wrong, it fails with a runtime error exactly like `any` would have let happen, just deferred to a very specific line instead of hidden throughout the code.

**Follow-up/Cross Questions:**
- Is `strictNullChecks` part of `strict: true`, or a separate flag you have to enable independently?
  *Short answer:* It's one of the several flags bundled into `strict: true` (along with `noImplicitAny`, `strictFunctionTypes`, and others) — enabling `strict` turns it on automatically, though it can also be toggled independently if needed.
- What's the practical risk of using `!` (non-null assertion) frequently throughout a codebase?
  *Short answer:* Each `!` is an unchecked promise to the compiler that silently fails at runtime (with a generic "cannot read property of undefined" error) if the assumption turns out wrong, and overuse effectively re-introduces the same class of null-reference bugs `strictNullChecks` was meant to eliminate.

---

## 15. Function overloads — when do you need them instead of a single union-typed signature?

**Short Answer:** Function overloads let a single function have multiple distinct, precise signatures for different call shapes, so the *return type* (or parameter shape) can depend on which overload matched, rather than being a single, less precise union type for every call. Reach for them when a plain union parameter type would force every caller to narrow the return value themselves, even when the specific overload used already made the correct type obvious at the call site.

**Deep Explanation:**
`function convert(input: string | number): string | number { ... }` technically works, but every caller gets back a `string | number` union regardless of what they passed in — even though logically, passing a `string` always yields a `number` back and vice versa. Overloads express that relationship precisely: declare `function convert(input: string): number;` and `function convert(input: number): string;` as separate signatures, followed by one broader implementation signature that's never itself exposed to callers. Now `convert('42')` is known to return `number` directly, with no narrowing needed downstream.

This shows up in real RN/React codebases in API client wrappers and utility functions where the input shape determines the output shape in a way a single generic or union can't cleanly express. It's worth being able to explain the tradeoff honestly in an interview: overloads add real complexity (multiple signatures to maintain in sync with one implementation), so they're worth it only when callers genuinely benefit from the tighter per-call-shape return type — for straightforward cases, a well-designed generic function is usually simpler and just as safe.

**Follow-up/Cross Questions:**
- Is the final, broader signature in an overload set visible to code calling the function?
  *Short answer:* No — only the individual overload signatures declared before the implementation are visible to callers; the implementation signature exists purely to satisfy the function body's own type-checking and is never itself a valid call shape from the outside.
- When would a generic function be a better choice than overloads for the same problem?
  *Short answer:* When the relationship between input and output can be expressed as one parameterized type relationship (e.g., `function identity<T>(x: T): T`) rather than a small fixed set of distinct shapes, a generic avoids duplicating logic across multiple overload signatures.

---

## Where this file's sourcing differs from the two research sources

Both source articles are current (2026) and reputable, but I didn't lift code or explanations from either directly — every example above (the API PATCH payload pattern, `assertNever`, the branded ID example, `satisfies` theme example, etc.) is written independently for this repo, informed by the same underlying TypeScript concepts both articles identify as commonly tested. If you want to see the source framing side by side, both are worth reading directly:
- [GreatFrontEnd — TypeScript Interview Questions for Senior Developers (2026)](https://www.greatfrontend.com/blog/typescript-interview-questions-for-senior-frontend-developers)
- [Tomas Listiak — The 45 TypeScript interview questions](https://listiak.dev/blog/the-45-typescript-interview-questions-interview-cheat-sheet-i-wish-i-had)
