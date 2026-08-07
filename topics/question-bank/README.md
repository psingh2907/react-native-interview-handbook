# Question Bank

A breadth-first section covering ~245 questions across JavaScript and React — the counterpart to the rest of this repo's depth-first topic files.

## What this section is for

The other `topics/` files go deep on 5–25 questions each: full explanations, tradeoffs, cross-references. That's what you want when you're *learning* a topic or preparing for a senior round that will drill into one area.

This section is the opposite mode: **short answers, wide coverage, fast revision.** It's what you skim the night before, or use to find the gaps in what you actually know.

| File | Count | Covers |
|---|---|---|
| [`javascript-theory.md`](javascript-theory.md) | 68 | Data types, scoping, closures, event loop, `this`, prototypes, array/object methods, promises, async, storage, modules, tooling |
| [`javascript-output.md`](javascript-output.md) | 52 | Predict-the-output snippets: coercion, hoisting, closures, microtask ordering, `this` binding, array/object gotchas |
| [`javascript-problems.md`](javascript-problems.md) | 32 | Live-coding warm-ups with solutions and complexity notes |
| [`react-theory.md`](react-theory.md) | 53 | Core concepts, all the hooks, lifecycle, patterns, performance, routing, React 18 |
| [`react-scenarios.md`](react-scenarios.md) | 45 | "Build this component now" — data flow, forms, effects, custom hooks, portals, infinite scroll |

## How to use it

**Finding gaps:** read only the questions, not the answers. Anything you can't answer in one sentence is a gap — go read the corresponding deep-dive file.

**Night-before revision:** read the bolded short answers only. The bullets are there if something doesn't land.

**Mock interviewing:** hand these to someone and have them fire questions at you out of order.

## Relationship to the deep-dive files

Overlap is intentional. When a question here has a fuller treatment elsewhere, it's cross-referenced:

- `javascript-theory.md` → `topics/javascript/javascript-fundamentals.md`
- `javascript-output.md` → `topics/javascript/js-output-based-questions.md`
- `javascript-problems.md` → `topics/javascript/js-coding-problems.md` and `coding-questions/build-from-scratch.md`
- `react-theory.md` → `topics/react/react-core-concepts.md`
- `react-scenarios.md` → `topics/react/react-scenario-questions.md`

Use this section to find what you don't know; use those to actually learn it.

## A note on sourcing

These files were written for this repo. The topic list and section structure follow a question set Praveen was working from — the questions were re-derived and the answers written fresh rather than reproduced, so the coverage matches while the content is original. Anything version-specific is worth checking against the official docs linked in `resources/curated-resources.md`.
