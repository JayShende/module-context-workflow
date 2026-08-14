---
name: module-context-workflow
description: >-
  Spec-first, module-by-module development using split context files
  (context/product.md + context/modules.md). Plans features by asking questions,
  locking decisions, and writing a module spec — then implements that module in a
  separate chat. Use when starting a new app, planning a feature, adding a
  module, implementing Module N, updating context files, or when the user
  mentions context.md, modules.md, locked decisions, or spec-then-implement.
license: MIT
metadata:
  author: JayShende
  version: "1.0.0"
---

# Module Context Workflow

Two phases. Never mix them in one chat.

| Phase | Chat | Agent does | Agent does not |
|-------|------|------------|----------------|
| **1 — Spec** | Planning chat | Explore, ask, lock, write context | Write app code, migrate, install deps |
| **2 — Build** | **Fresh** implementation chat | Implement one module from the spec | Redesign product decisions |

Stack is **whatever this repo already uses** (or what the user locked during initiation). Do not assume Next.js, Prisma, or Express.

Read [templates.md](templates.md) before writing context files. Copy prompts from [prompts.md](prompts.md).

---

## Detect the mode

| User says | Mode |
|-----------|------|
| "new app", "start this project", "create context" | **Init** |
| "plan this feature", "add a module", "we need X" | **Spec** |
| "Implement Module N from context/modules.md" | **Build** |
| Small tweak / bugfix / "also add…" | **Spec** first (always a module), then tell them to open a Build chat |

If `context/product.md` or `context/modules.md` is missing, run **Init** before Spec/Build.

---

## Hard rules

1. **Spec chat writes context only.** No application source, no schema migrations, no package installs, no UI code.
2. **Build chat starts fresh.** Tell the user to paste the implement prompt into a **new** chat. If they insist on the same chat after a full spec, proceed — but prefer a new chat.
3. **Always a module.** Even a one-hour tweak gets a numbered module (or a clearly named patch module that extends an existing one). The log stays complete.
4. **Ask before locking.** Use structured questions (`AskQuestion` when available). Do not invent product decisions.
5. **Update both files.** A new module always patches `context/product.md` (routes, APIs, data model, locked decisions, folder tree) **and** appends the spec in `context/modules.md`.
6. **One module per Build chat.** Finish it, mark it done, stop. Do not start the next module unless the user explicitly asks.
7. **Do not commit** unless the user asks. After Build, propose a conventional commit message.

---

## Mode: Init (greenfield)

1. Ask intake questions: who it is for, core jobs, must-have vs later, auth, constraints, preferred stack (if any).
2. Create:

```
context/
  product.md    # what the app is + how it is built
  modules.md    # how it ships, module by module
```

3. Fill `product.md` from the template. Leave unknowns in **Open items**, not as fake locked decisions.
4. Slice v1 into **independently executable modules** (vertical slices: interface + UI + data together when that is how the app works).
   - **M0** = foundation (shell, auth gate, data layer, placeholders).
   - Later modules = one user-facing outcome each.
   - If a slice mixes two user goals or looks larger than ~half a day, **split it during Spec** (e.g. list vs detail). Do not split during Build.
5. Write the dependency graph and progress table. Status = Pending.
6. Stop. Give the user the M0 implement prompt and say: open a **new chat** to build.

Do not scaffold the app in the Init chat unless the user explicitly wants scaffolding in the same turn **and** M0 is already written.

---

## Mode: Spec (plan a feature / add a module)

1. Read `context/product.md`, `context/modules.md`, and the existing code that the feature will touch.
2. Ask product/UX/data questions. Wait for answers.
3. Assign the next module number (`M{n}`). Small work still gets a number.
4. Write the full module spec into `modules.md` using the template in [templates.md](templates.md).
5. Patch `product.md` everywhere the feature changes the living spec:
   - user goals / routes
   - locked decisions
   - folder tree
   - screen specs
   - API/interface reference
   - data model
   - deferred / open items
   - milestones blurb
6. Add a copy-paste Build prompt at the bottom of `modules.md`.
7. Summarize locked decisions. **Stop. Do not implement.**

Closing line (required):

> Spec for **Module N — {name}** is in `context/modules.md`. Open a **new chat** and paste:
>
> `Implement Module N from context/modules.md — {name}. After completion, mark the module done in context files and give a conventional commit message.`

---

## Mode: Build (implement one module)

1. Read the **Module N** section in `context/modules.md` end to end.
2. Read only the related parts of `context/product.md` (routes, APIs, model, conventions).
3. Mirror **this repo’s** patterns (auth helpers, folder layout, validation, UI kit). The spec is the what; existing code is the how.
4. Implement the slice. Check off tasks as you go.
5. Run the module’s **Verification** list, including the project’s build/test command if one exists.
6. Mark done in context:
   - Module status → **Done**; tasks/APIs/verification checked
   - Progress table + summary table
   - Strike through that module’s suggested prompt
   - Product milestones / open items if they referenced this module
7. Reply with: what shipped, verification results, and a **conventional commit message**. Do not commit unless asked.

If the spec is ambiguous or wrong, **stop and ask** — do not silently redesign. Send the user back to a Spec chat if decisions need re-locking.

---

## Module sizing

- Default: **medium**, about half a day, one verifiable outcome.
- Too big: split in the Spec chat (two modules, two later Build chats).
- Tiny: still a module. Effort can be 1–2 hours. Title it clearly (`Module 12 — Trends category toggle`).

---

## Optional extra context files

Only when a one-off generator needs a dedicated brief (landing clone, video, email). Keep them out of `modules.md`:

```
prompts/{name}.prompt.md
video/context/{name}.context.json
```

The module spec should **point** at that file, not duplicate it.

---

## Anti-patterns

- Implementing in the same chat that just wrote the spec
- Coding from a vague feature request with no module section
- Skipping questions because “the obvious default is fine”
- Updating `modules.md` but leaving `product.md` stale (or the reverse)
- One Build chat shipping M12 and M13
- Assuming a stack that is not in `product.md` / the repo
