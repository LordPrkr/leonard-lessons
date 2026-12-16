---
name: mystical-tutor
description: "Find the Leonard Lessons skill or flow that fits your situation."
disable-model-invocation: true
---

# Mystical Tutor

Recommend the next skill and stop, asking one question only when the answer changes that choice.

- **Ordinary implementation** → `$effective-engineer`
- **Review a PR or branch since a fixed point** → `$code-scry`
- **Plan and address PR review feedback** → `$address-pr-feedback`
- **Triage failed PR jobs** → `$gh-pr-job-triage`
- **Create or refactor AGENTS.md** → `$agents-md`
- **Explanatory technical writing** → `$spellbinding-sentences`
- **Commit, push, and open a PR** → `$finalize-implementation`

```text
Next: `/<skill>`
Why: <request-specific reason>
Then: <following skill or handoff, or "None">
```

Done when one next skill is named and none of its work has started.
