# Summary: What TDD Taught Us

## The Journey

```
Step 1: "Cancel policy, get refund"
        → Simple method

Step 2: "Grace period matters"
        → Date parameters added

Step 3: "Pro-rata after grace period"
        → Calculation logic

Step 4: "Claims block refunds"
        → Eligibility concept, Claim entity

Step 5: "Different policy types"
        → Strategy pattern
```

---

## What We Did NOT Do

- Did not design a framework before writing code
- Did not anticipate the Strategy pattern in step 1
- Did not create abstractions until we had concrete cases

---

## What TDD Gave Us

1. **Confidence to refactor** — tests catch regressions immediately
2. **Just-in-time design** — complexity added only when needed
3. **Documentation through tests** — every business rule is explicit

---

## The Core Principle

> "Make it work, make it right, make it fast." — Kent Beck

1. **Red** — Write a failing test
2. **Green** — Make it pass (hard-code if needed)
3. **Refactor** — Remove duplication, improve design

---

## Emergent Design

The Strategy pattern didn't appear on day one. It **emerged** from:

1. A third variation in behavior
2. Code that became hard to read
3. A refactoring opportunity between green tests

**Design decisions made at the last responsible moment, with full knowledge of actual requirements.**
