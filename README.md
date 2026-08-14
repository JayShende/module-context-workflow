# module-context-workflow

Spec-first, module-by-module development for any stack. The agent **plans a module** (questions → locked decisions → context files), then **implements that module in a separate chat**.

Install from [skills.sh](https://skills.sh):

```bash
npx skills add JayShende/module-context-workflow
```

Cursor, globally:

```bash
npx skills add JayShende/module-context-workflow -a cursor -g -y
```

After install: [skills.sh/JayShende/module-context-workflow](https://skills.sh/JayShende/module-context-workflow)

## What it does

| Phase | Chat | Result |
|-------|------|--------|
| **Init** | Planning | `context/product.md` + `context/modules.md` |
| **Spec** | Planning | New numbered module spec. No app code. |
| **Build** | Fresh chat | Implement Module N, mark it done |

Stack-agnostic. Small changes still get a module so the log stays complete.

## Files

```
skills/module-context-workflow/
  SKILL.md       # workflow rules
  templates.md   # context file + module spec templates
  prompts.md     # copy-paste Init / Spec / Build prompts
```

## License

MIT
