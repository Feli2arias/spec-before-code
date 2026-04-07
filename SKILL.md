---
name: spec-before-code
description: Use when starting any implementation task to ensure requirements are defined before any code is written.
---

# Spec Before Code

**Core rule:** no code without a written spec. No exceptions.

---

## The Spec (Minimum Viable)

Before writing a single line of code, answer these:

1. **What does it do?** — one sentence
2. **Inputs** — types, constraints, edge cases
3. **Outputs** — shape, success and error cases
4. **Edge cases** — empty, null, invalid, boundary values

Write this as comments at the top of the file or in a brief doc.

## Rules

- No code until spec is confirmed by the user
- If requirements are ambiguous, ask one clarifying question
- Spec changes require explicit user approval — no unilateral pivots
- The spec is the source of truth — implementation serves it
- Discovered requirements mid-implementation → pause, update spec, confirm

---

## Anti-Patterns

| Pattern | Why It's Harmful |
|---------|----------------|
| "I'll figure it out as I go" | Requirements discovered mid-build cause rewrites |
| Coding to understand the problem | Use pseudocode or comments instead |
| Skipping spec for "simple" tasks | Simple tasks have the most unexamined assumptions |
| Treating the first implementation as the spec | Reverses cause and effect |

---

## What Stays the Same

Implementation quality and code correctness are never compromised.

---

## Manual Activation

Invoke with `/spec-before-code` before any implementation task.
