# Copy-paste prompts

Use these verbatim. Swap `{…}` placeholders.

Spec and Build are **different chats**.

---

## Init — new application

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

---

## Spec — plan a feature / add a module

```
Follow the module-context-workflow skill.

Plan this feature. Ask me questions, lock decisions, then add a new module
to context/modules.md and patch context/product.md.

Do not implement. Do not write application code.

Feature:
{what you want, who it’s for, where it should appear}
```

---

## Spec — small change (still a module)

```
Follow the module-context-workflow skill.

This is a small change. Still create a numbered module so the log stays complete.

Ask me questions, lock decisions, write the module spec, update product.md.
Do not implement.

Change:
{what to tweak, which screen / API}
```

---

## Build — implement one module (new chat)

```
Implement Module {N} from context/modules.md — {Name}.

Follow the module-context-workflow skill.
Match existing project patterns. Do not change locked decisions.
After completion: mark the module done in context/product.md and
context/modules.md, then give a conventional commit message for this session.
Do not commit unless I ask.
```

---

## Resume / next module

```
Read context/modules.md. What is the next pending module and its prerequisites?
Do not implement. Give me the copy-paste Build prompt for a new chat.
```
