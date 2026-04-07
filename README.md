# spec-before-code

> A Claude Code skill that blocks implementation until requirements are written down.

![Claude Code](https://img.shields.io/badge/Claude_Code-skill-blue)
![License](https://img.shields.io/badge/license-MIT-green)

---

## The Problem

Claude starts coding before anyone agreed on what it's building.

Requirements get discovered mid-implementation. The first version becomes the spec. Rewrites happen. Time is wasted on code that solves the wrong problem.

---

## Before / After

**Without spec-before-code**
```
You: Add a search feature to the user list

Claude: [writes SearchBar component, adds debounce, filters by name, 120 lines]

You: Oh, I meant server-side search — it needs to query the API

Claude: [rewrites everything]
```

**With spec-before-code**
```
You: Add a search feature to the user list

Claude: Before coding — confirming the spec:
- Server-side search via GET /users?q=[term]
- Debounce 300ms before firing request
- Loading state during fetch, clear button when non-empty

Confirmed?
```

---

## Install

```bash
mkdir -p ~/.claude/skills/spec-before-code
curl -o ~/.claude/skills/spec-before-code/SKILL.md \
  https://raw.githubusercontent.com/Feli2arias/spec-before-code/main/SKILL.md
/spec-before-code
```

---

## What It Enforces

| Rule | Why |
|------|-----|
| Write what it does, inputs, outputs, and edge cases first | Surfaces assumptions early |
| No code until spec is confirmed | Hard gate — no exceptions |
| Ambiguous requirements → one clarifying question | No assumptions |
| Spec changes require explicit approval | No unilateral pivots |
| Mid-build discoveries → pause, update spec, confirm | Keeps spec as source of truth |

---

## What It Doesn't Change

Implementation quality and code correctness are never compromised.

---

## License

MIT
