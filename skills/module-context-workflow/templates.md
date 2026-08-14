# Context file templates

Create these on day one. Keep them the single source of truth. Paths are repo-root relative.

```
context/
  product.md     # product + architecture (living spec)
  modules.md     # implementation plan + each module
```

Do not put secrets in either file.

---

## `context/product.md`

```markdown
# Application Context — Product & Architecture

> Living spec. Implementation order lives in [modules.md](./modules.md).

---

## 1. Product overview

{one paragraph: who it is for, what job it does}

### Core user goals

| Goal | Primary surface |
|------|-----------------|
| {job} | `{route or screen}` |

### Locked decisions

| Topic | Decision |
|-------|----------|
| {topic} | {decision} |

---

## 2. Identity (optional)

| Field | Value |
|-------|-------|
| **App name** | |
| **Tagline** | |
| **Voice** | |

---

## 3. Tech stack

| Layer | Choice |
|-------|--------|
| Runtime / framework | {from this repo or Init answers} |
| Database / persistence | |
| Auth | |
| UI | |
| Validation | |
| Data fetching | |

### Data / request flow

```
{client or caller}
  → {service / SDK / hook}
      → {HTTP or RPC}
          → {handler}
              → {store}
```

### Conventions

- {auth wrapper, error shape, pagination, naming}
- Historical / cache rules if any

---

## 4. Folder structure

```
{tree — keep this updated when a module adds files}
```

---

## 5. Access & routing

### Public

- `{path}` — {why public}

### Authenticated / role-gated

- `{path}` — {role}

### Guard rules

1. {unauthenticated → …}
2. {API without session → …}

---

## 6. Shell & visual design

{layout, nav, tokens. If none yet, say “placeholder until M0”.}

---

## 7. Screen / page specifications

### 7.{n} `{path or screen name}`

| Section | Behavior |
|---------|----------|
| | |

---

## 8. Shared building blocks

| Name | Role |
|------|------|
| | |

---

## 9. API / interface reference

### `{METHOD} {path}`

Auth: {public | session | role}

```json
{example payload or response}
```

---

## 10. Client query / SDK map (if any)

| Hook or client | Calls |
|----------------|-------|
| | |

---

## 11. Data model (summary)

| Entity | Purpose |
|--------|---------|
| | |

### Schema change (Module {n})

```
{model / table / types — only what this module adds}
```

---

## 12. Milestones (summary)

| Phase | Modules | Outcome | Status |
|-------|---------|---------|--------|
| Foundation | M0 | | Pending |

---

## 13. Deferred / later

- {explicitly out of v1}

---

## 14. Open items

| Item | Status |
|------|--------|
| | TBD |
```

When adding a module, patch **every section the feature touches**. Do not leave the folder tree, API list, or locked-decisions table stale.

---

## `context/modules.md`

```markdown
# Implementation Plan

Independently executable modules. Spec in a planning chat; build in a **new** chat.

### How to use

1. Execute modules in dependency order.
2. Check off tasks as they complete.
3. Run Verification before the next module.
4. Build prompt: *Implement Module X from context/modules.md*

### Implementation progress

| Module | Status | Completed |
|--------|--------|-----------|
| **M0** {name} | Pending | — |

### Plan preferences (locked)

| Preference | Choice |
|------------|--------|
| Module size | Medium (~half-day). Tiny work still gets a module. |
| Order | Foundation first, then vertical slices |
| Detail level | Full — goal, files, interfaces, UI, verification |
| Spec vs build | Separate chats |

### Module dependency graph

```
M0 Foundation
 └── M1 {name}
```

---

### Module 0 — Foundation

| | |
|---|---|
| **Goal** | |
| **Prerequisites** | None |
| **Est. effort** | |
| **Status** | **Pending** |

#### Locked decisions (from product review)

| Topic | Choice |
|-------|--------|
| | |

#### Files to create / edit

| File | Action |
|------|--------|
| | Create / Edit |

#### Tasks

- [ ] {task}

#### Interfaces / APIs

| Method | Path | Auth | Status |
|--------|------|------|--------|
| | | | Pending |

#### Verification

- [ ] {observable check}
- [ ] Project build / tests pass

#### Deliverable

{one sentence}

---

### Module summary table

| Module | Name | Status | Depends on | Interfaces | Surfaces |
|--------|------|--------|------------|------------|----------|
| **M0** | | Pending | — | | |

### Suggested execution prompts

```
Implement Module 0 from context/modules.md — Foundation
```
```

---

## New module spec (append this)

Copy into `modules.md` after the last module, **before** the summary table. Then update the summary table and progress table.

```markdown
### Module {N} — {Name}

| | |
|---|---|
| **Goal** | {user-visible outcome} |
| **Prerequisites** | Module {x} |
| **Est. effort** | ~{hours} |
| **Status** | **Pending** |

#### Locked decisions (from product review)

| Topic | Choice |
|-------|--------|
| {UX / data / auth / scope} | **{user’s answer}** |

#### UI / surfaces

{ascii layout or screen table}

| Screen | Content |
|--------|---------|
| | |

#### Data / schema (if any)

See product.md §11. {migration or type note}

#### Files to create / edit

| File | Action |
|------|--------|
| | |

#### Dependencies to add (if any)

```
{package manager command, or “none”}
```

#### Tasks

- [ ] {data}
- [ ] {interface}
- [ ] {UI}
- [ ] {wire into existing shell / nav}

#### Interfaces / APIs

| Method | Path | Auth | Status |
|--------|------|------|--------|
| | | | Pending |

#### Verification

- [ ] {happy path}
- [ ] {auth / permission}
- [ ] {empty / error}
- [ ] Build / tests pass

#### Deliverable

{one sentence}

#### Deferred (post–M{N})

- {explicitly not in this module}
```

### After Build (checklist for the agent)

In `modules.md`:

- Status → **Done**
- Tasks, APIs, verification → `[x]`
- Progress table “Completed” column filled
- Summary table status
- Suggested prompt struck through (`~~…~~ ✅`)

In `product.md`:

- Milestone row status
- Any “Pending” API/schema notes for this module
