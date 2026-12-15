---
name: fix-bug
description: How to fix a bug — find the root cause, add a regression test that fails first, make the smallest readable fix, and stop to ask before any fix that changes related behavior. Use only when fixing a bug, error, crash, regression or wrong result ("fix this bug", "this is broken", "doesn't work", "error when…"). Not for new features, refactors or design changes.
---

# Fix bug

## Uses

None — root skill.

> **Root cause, not symptom. The test fails first, then passes. Nothing else changes — or ask first.**

## Steps

1. **Reproduce** — find the input that breaks and the line that causes it. Read the code; don't guess.
2. **Guard** — write a test for that case at the lowest level that shows it, next to the existing tests, named after the behavior (`returns 0 when cart is empty`). Run it: it must fail for the bug's reason.
   No test can reach it → the next best automated guard (type, validation, schema, lint rule) and say why. Never skip silently.
3. **Impact** — before editing, find everything that uses the code you'll change: callers, shared code, API, DB, config, other screens.
4. **Fix** — the smallest change, at the root cause (see **Readable fix**).
5. **Verify** — the new test passes; the existing tests of the changed code and its callers pass; typecheck and lint pass.
6. **Report** — template below.

## Ask first — every time

Stop before editing and ask when the fix would:
- change a result, signature or shape another caller, screen or service relies on
- change shared code (helper, base class, shared component, library)
- touch DB schema or data, an API contract, config or env
- change an existing test's expected result (unless that test encoded the bug)

Say what changes, who is affected, and the other options. An earlier "yes" never covers the next fix.

## Readable fix

- Fix where it's wrong; don't patch the symptom downstream.
- A condition that needs thought → a named variable or small function.
- Early return over nested `if`.
- No unrelated refactor, rename or formatting in the same change.
- Same bug pattern elsewhere → list it in the report; don't fix it.

## Report

```
**Bug** — <what broke, for which input>
**Cause** — <file:line — why>
**Fix** — <what changed>
**Guard** — <test name or other guard> — failed before, passes now
**Impact checked** — <callers, tests run> — nothing else changed
**Same pattern** — <file:line, …> / none
```
