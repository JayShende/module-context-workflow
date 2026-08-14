# module-context-workflow

Spec-first, module-by-module development for any stack. The agent **plans a module** (questions → locked decisions → context files), then **implements that module in a separate chat**.

```bash
npx skills add JayShende/module-context-workflow
```

[skills.sh listing](https://skills.sh/JayShende/module-context-workflow) · [GitHub](https://github.com/JayShende/module-context-workflow)

---

## Contents

- [What this is](#what-this-is)
- [Who it is for](#who-it-is-for)
- [How it works](#how-it-works)
- [Install](#install)
- [How to invoke the skill](#how-to-invoke-the-skill)
- [Features](#features)
- [Context files](#context-files)
- [Module spec](#module-spec)
- [Copy-paste prompts](#copy-paste-prompts)
- [Worked example](#worked-example)
- [Rules the agent must follow](#rules-the-agent-must-follow)
- [Update, remove, troubleshoot](#update-remove-troubleshoot)
- [Repository layout](#repository-layout)
- [License](#license)

---

## What this is

This is an **agent skill**: a `SKILL.md` plus templates and prompts. After you install it, Cursor, Claude Code, Codex, GitHub Copilot, and other agents that speak the [Agent Skills](https://agentskills.io/specification) format can load it when you start an app, plan a feature, or implement a numbered module.

It does **not** generate a whole product in one shot. It forces a two-chat loop:

1. **Spec** — ask you questions, lock decisions, write `context/product.md` and `context/modules.md`.
2. **Build** — in a **new** chat, implement one module from that spec, then mark it done.

The stack is whatever the target repo already uses (or whatever you lock during Init). Nothing here assumes Next.js, Prisma, Express, or any other framework.

---

## Who it is for

- You, reusing this workflow on every new app.
- Anyone who installs the skill from skills.sh / GitHub and wants the same discipline: spec first, one vertical slice at a time.

If you want the agent to “just build the feature” in the same chat you described it, this skill is the wrong tool. Use it when you want a durable written spec and independently shippable modules.

---

## How it works

```
You describe a product or feature
        │
        ▼
┌───────────────────┐     context/product.md
│  SPEC CHAT        │     context/modules.md
│  Init or Spec     │     (no application code)
│  Ask → lock → write
└─────────┬─────────┘
          │  copy-paste Build prompt
          ▼
┌───────────────────┐
│  BUILD CHAT       │     implement Module N only
│  (fresh chat)     │     verify → mark Done
└───────────────────┘
```

| Mode | When | Chat | Output |
|------|------|------|--------|
| **Init** | Brand-new app, no context files yet | Spec chat | `context/product.md` + `context/modules.md`, sliced into M0, M1, … |
| **Spec** | New feature or even a small tweak | Spec chat | Next numbered module in `modules.md`; product spec patched |
| **Build** | You are ready to code Module N | **New** chat | Working slice + checkboxes marked Done + conventional commit message (commit only if you ask) |

---

## Install

### Any agent (skills.sh)

```bash
npx skills add JayShende/module-context-workflow
```

The CLI detects agents on your machine and installs into their skill directories. Preview first:

```bash
npx skills add JayShende/module-context-workflow --list
```

### Cursor

Global (every project):

```bash
npx skills add JayShende/module-context-workflow -a cursor -g -y
```

This project only (commit with the repo so teammates get it):

```bash
npx skills add JayShende/module-context-workflow -a cursor -y
```

Typical install paths:

| Scope | Path |
|-------|------|
| Global | `~/.cursor/skills/module-context-workflow/` |
| Project | `.agents/skills/module-context-workflow/` or `.cursor/skills/module-context-workflow/` |

In Cursor, `@module-context-workflow` or a prompt that starts with `Follow the module-context-workflow skill.` will load it. If a chat ignores it, paste that line at the top.

### Claude Code

```bash
npx skills add JayShende/module-context-workflow -a claude-code -g -y
```

| Scope | Path |
|-------|------|
| Global | `~/.claude/skills/module-context-workflow/` |
| Project | `.claude/skills/module-context-workflow/` |

Then mention the skill by name, or start with `Follow the module-context-workflow skill.`

### Codex

```bash
npx skills add JayShende/module-context-workflow -a codex -g -y
```

| Scope | Path |
|-------|------|
| Global | `~/.codex/skills/module-context-workflow/` |
| Project | `.agents/skills/module-context-workflow/` |

### GitHub Copilot

```bash
npx skills add JayShende/module-context-workflow -a github-copilot -g -y
```

| Scope | Path |
|-------|------|
| Global | `~/.copilot/skills/module-context-workflow/` |
| Project | `.agents/skills/module-context-workflow/` |

### Several agents at once

```bash
npx skills add JayShende/module-context-workflow -a cursor -a claude-code -a codex -a github-copilot -g -y
```

All detected agents:

```bash
npx skills add JayShende/module-context-workflow --all
```

### Manual clone (no CLI)

```bash
git clone https://github.com/JayShende/module-context-workflow.git
```

Copy `skills/module-context-workflow/` into your agent’s skills folder (see tables above). The folder name must stay `module-context-workflow` so it matches the `name` field in `SKILL.md`.

### Pin a version

```bash
npx skills add JayShende/module-context-workflow@main
```

Replace `main` with a tag or commit SHA when you want a frozen copy.

---

## How to invoke the skill

The agent loads this skill when your message matches the description: new app, plan a feature, add a module, implement Module N, `context.md` / `modules.md`, locked decisions, spec-then-implement.

**Reliable ways to force it:**

1. `@module-context-workflow` (Cursor) then your request.
2. First line: `Follow the module-context-workflow skill.`
3. Paste one of the [copy-paste prompts](#copy-paste-prompts).

Use a **Spec chat** for Init and Spec. Open a **new chat** for Build. Do not implement in the same chat that just wrote the spec.

---

## Features

### Init — start a new application

Use when the repo has no `context/` files yet (or you want them created from scratch).

The agent:

1. Asks intake questions (users, jobs, must-haves vs later, auth, constraints, stack if you have one).
2. Creates `context/product.md` and `context/modules.md` from [templates.md](skills/module-context-workflow/templates.md).
3. Locks only what you answered. Unknowns go in **Open items**.
4. Slices v1 into independently executable modules. **M0** is foundation (shell, auth gate, data layer, placeholders). Later modules are one user-facing outcome each.
5. Stops and gives you the Module 0 Build prompt for a **new** chat.

It does **not** scaffold application code in the Init chat unless you explicitly ask **and** M0 is already written.

### Spec — plan a feature / add a module

Use when you want a new capability, including a small tweak.

The agent:

1. Reads existing context files and the code the feature will touch.
2. Asks product / UX / data questions. Waits.
3. Assigns the next module number (`M{n}`). Small work still gets a number.
4. Appends a full module spec to `context/modules.md`.
5. Patches `context/product.md` (routes, APIs, data model, locked decisions, folder tree, screens).
6. Adds a copy-paste Build prompt. **Stops. No application code.**

### Build — implement one module

Paste the Build prompt into a **fresh** chat.

The agent:

1. Reads Module N in `context/modules.md` and the related parts of `context/product.md`.
2. Mirrors **this repo’s** patterns (the spec is the what; existing code is the how).
3. Implements the slice (interface + UI + data together when that is how the app works).
4. Runs the module’s verification list, including the project’s build/test command if one exists.
5. Marks the module **Done** in both context files.
6. Gives a conventional commit message. **Does not commit unless you ask.**

One Build chat = one module. Do not start M{n+1} unless you explicitly ask.

### Small changes still get a module

A one-hour toggle still becomes `Module 12 — Trends category toggle` (or similar). The log stays complete. Same two chats: Spec, then Build.

### Splitting large work

If a slice mixes two user goals or looks larger than about half a day, **split it during Spec** (for example list vs detail). Do not split mid-Build. Each half is its own module and its own Build chat.

### Optional extra context files

For a one-off generator (landing clone, video, email), keep a dedicated brief **out of** `modules.md`:

```
prompts/{name}.prompt.md
video/context/{name}.context.json
```

The module spec should **point** at that file, not duplicate it.

---

## Context files

Created on day one. Living spec. No secrets.

```
context/
  product.md    # what the app is + how it is built
  modules.md    # how it ships, module by module
```

### `context/product.md`

Update this whenever a module changes the living spec. Stale product.md is a bug.

| Section | Holds |
|---------|--------|
| Product overview | Who it is for, jobs, routes/screens |
| Locked decisions | Product choices you already made |
| Identity | Name, tagline, voice (optional) |
| Tech stack | Runtime, store, auth, UI — from this repo or Init |
| Folder structure | Tree; keep it current |
| Access & routing | Public vs authenticated vs role-gated |
| Shell & visual design | Layout, nav, tokens |
| Screen specs | Per-page behavior |
| Shared building blocks | Reusable UI/helpers |
| API / interface reference | Methods, paths, auth, example payloads |
| Client query / SDK map | Hooks or clients |
| Data model | Entities + per-module schema notes |
| Milestones | Phase → modules → status |
| Deferred / later | Explicitly out of v1 |
| Open items | Not yet locked |

### `context/modules.md`

| Section | Holds |
|---------|--------|
| How to use | Spec vs Build, execute in dependency order |
| Progress table | Module, status, what shipped |
| Plan preferences | Size, order, separate chats |
| Dependency graph | What may start only after what |
| Module N sections | Full specs (see below) |
| Summary table | One-line index |
| Suggested execution prompts | Copy-paste Build lines; strike through when done |

Full blank templates: [templates.md](skills/module-context-workflow/templates.md).

---

## Module spec

Every module in `modules.md` should include:

| Block | Purpose |
|-------|---------|
| Goal / prerequisites / effort / status | Header |
| Locked decisions | From the Spec-chat answers |
| UI / surfaces | Screens or ascii layout |
| Data / schema | If anything persists |
| Files to create / edit | Concrete paths |
| Dependencies to add | Or “none” |
| Tasks | Unchecked at Spec time |
| Interfaces / APIs | Method, path, auth, status |
| Verification | Observable checks + build/tests |
| Deliverable | One sentence |
| Deferred | Explicitly not in this module |

After Build: status → **Done**, tasks/APIs/verification checked, progress + summary updated, that Build prompt struck through (`~~…~~ ✅`).

---

## Copy-paste prompts

Swap `{…}`. Spec and Build are **different chats**. Canonical copies also live in [prompts.md](skills/module-context-workflow/prompts.md).

### Init — new application

```
Follow the module-context-workflow skill.

This is a new application. Do not write app code yet.

1. Ask me intake questions (users, jobs, must-haves vs later, auth, constraints, stack if I have one).
2. Create context/product.md and context/modules.md from the skill templates.
3. Lock decisions only from my answers. Unknowns go in Open items.
4. Slice v1 into independently executable modules (M0 foundation first).
5. Stop and give me the Module 0 implement prompt for a new chat.

Product idea:
{describe the app}
```

### Spec — plan a feature

```
Follow the module-context-workflow skill.

Plan this feature. Ask me questions, lock decisions, then add a new module
to context/modules.md and patch context/product.md.

Do not implement. Do not write application code.

Feature:
{what you want, who it’s for, where it should appear}
```

### Spec — small change (still a module)

```
Follow the module-context-workflow skill.

This is a small change. Still create a numbered module so the log stays complete.

Ask me questions, lock decisions, write the module spec, update product.md.
Do not implement.

Change:
{what to tweak, which screen / API}
```

### Build — implement one module (new chat)

```
Implement Module {N} from context/modules.md — {Name}.

Follow the module-context-workflow skill.
Match existing project patterns. Do not change locked decisions.
After completion: mark the module done in context/product.md and
context/modules.md, then give a conventional commit message for this session.
Do not commit unless I ask.
```

### Resume — what is next?

```
Follow the module-context-workflow skill.

Read context/modules.md. What is the next pending module and its prerequisites?
Do not implement. Give me the copy-paste Build prompt for a new chat.
```

---

## Worked example

Fictional app: **CampShift**, a volunteer shift board for a food bank. Stack is whatever you already use.

### Day 0 — Init (Spec chat)

You paste the Init prompt and describe CampShift. The agent asks about login, public vs staff views, whether volunteers can pick their own shifts, and so on. After you answer, the repo has:

```
context/product.md
context/modules.md
```

Example slice (yours will differ):

| Module | Outcome |
|--------|---------|
| **M0** | App shell, auth gate, placeholders |
| **M1** | Shift list (filter by day / site) |
| **M2** | Shift detail + sign-up |
| **M3** | Staff: create / cancel shifts |

The agent **does not** write application code. It hands you:

```
Implement Module 0 from context/modules.md — Foundation
```

### Day 0 — Build M0 (new chat)

You paste that line. The agent implements the shell only, checks verification, marks M0 **Done**, and proposes a commit message.

### Later — Spec a bulletin board (Spec chat)

You want staff to post notices on the volunteer home screen. New Spec chat, Spec prompt. The agent asks how notices appear, who can publish, whether they expire. It adds **Module 4 — Staff bulletins** to `modules.md` and patches routes/APIs/schema in `product.md`. Still no feature code.

### Later — Build M4 (new chat)

```
Implement Module 4 from context/modules.md — Staff bulletins.
```

The agent ships that slice only, marks it Done, and stops.

---

## Rules the agent must follow

1. Spec chat writes **context only** — no app source, migrations, package installs, or UI code.
2. Build chat starts **fresh**. Prefer a new chat even if you could continue.
3. **Always a module**, including tiny tweaks.
4. **Ask before locking.** Do not invent product decisions.
5. A new module always updates **both** `product.md` and `modules.md`.
6. **One module per Build chat.**
7. **Do not commit** unless you ask. After Build, propose a conventional commit message.
8. If the spec is wrong or ambiguous during Build, **stop and ask** — do not silently redesign.

---

## Update, remove, troubleshoot

### Update

```bash
npx skills update
```

Or re-add:

```bash
npx skills add JayShende/module-context-workflow -g -y
```

### See what is installed

```bash
npx skills list
npx skills ls -g
npx skills ls -a cursor
```

### Remove

```bash
npx skills remove module-context-workflow
```

Or delete the skill folder from the paths in [Install](#install).

### The agent implements in the Spec chat

Stop it. Restate: `Do not implement. Write context files only.` Open a new chat for Build.

### The agent never loads the skill

Start the message with `Follow the module-context-workflow skill.` In Cursor, `@module-context-workflow`. Confirm the folder exists in the install path for that agent. Restart the agent session if needed.

### `context/` is missing

Run **Init** before Spec or Build.

### Spec and product files drifted

The next Spec or Build should patch both. If you notice it first, tell the agent: `Reconcile context/product.md with context/modules.md. Do not write application code.`

### skills.sh search does not show this package

Homepage search ranks by installs. Use the direct URL: [skills.sh/JayShende/module-context-workflow](https://skills.sh/JayShende/module-context-workflow).

---

## Repository layout

```
.
├── README.md
├── LICENSE
└── skills/
    └── module-context-workflow/
        ├── SKILL.md       # agent instructions (loaded on demand)
        ├── templates.md   # product.md + modules.md + module spec blanks
        └── prompts.md     # Init / Spec / Build / Resume prompts
```

Humans read this README. Agents read `SKILL.md`, then `templates.md` / `prompts.md` when a mode needs them.

---

## License

MIT. See [LICENSE](LICENSE).
