# Leonard Lessons 🪄

Public agent skills from Leonard the Orange 🐦‍🔥 — focused delivery, PR, and technical-writing complements to Matt Pocock’s skill suite.

## Start with [mattpocock/skills](https://github.com/mattpocock/skills)

Start by installing Matt Pocock’s skill suite globally — it provides the core engineering and productivity foundation (`grill-with-docs`, `to-spec`, `to-tickets`, `implement`, `tdd`, `code-review`, `handoff`, `writing-for-agents`, `retro`, and more) that the skills here complement:

```bash
bunx skills@latest add mattpocock/skills --global
```

Run `/setup-matt-pocock-skills` once in each repository to configure its issue tracker, triage labels, and domain docs, or invoke `/ask-matt` whenever you aren’t sure which skill fits.

## Main flow

```text
Worktree setup  → setup-feature-branch
Build & review  → mattpocock/skills (implement → tdd → code-review)
Ship PR         → finalize-implementation → GitHub PR
PR feedback     → address-pr-feedback
Failing checks  → triage-pr-checks
```

## Install

List available skills:

```bash
bunx skills add LordPrkr/leonard-lessons --list
```

Install all skills interactively:

```bash
bunx skills add LordPrkr/leonard-lessons
```

Install one skill globally:

```bash
bunx skills add LordPrkr/leonard-lessons --skill address-pr-feedback --global
```

Install for a specific agent:

```bash
bunx skills add LordPrkr/leonard-lessons --skill address-pr-feedback --agent claude-code --global
```

## Skills

Install the full repository to satisfy dependencies between Leonard Lessons skills. External skills and tools remain separate requirements. For selective installation, use this table; the per-skill commands below are copyable installation bundles.

| Skill | Required skills and tools |
| --- | --- |
| `$setup-feature-branch` | Git worktrees and repo package manager |
| `$finalize-implementation` | `$setup-feature-branch`, `$conventional-commit-message`, `$write-technical-docs`, and `gh` |
| `$address-pr-feedback` | Git, `gh`, and optional `tdd` for behavioral fixes |
| `$triage-pr-checks` | `gh`, `awk`, and `rg`; optional read-only subagents for parallel jobs |
| `$write-technical-docs` | None |

- `setup-feature-branch` — select or create an appropriately named feature branch and independently provisioned worktree before implementation or finalization.

  ```bash
  bunx skills add LordPrkr/leonard-lessons --skill setup-feature-branch --global
  ```

- `finalize-implementation` — commit the delivery-ready branch, rebase onto its latest base, verify and push, then create its labeled pull request with a finished description.

  ```bash
  bunx skills add LordPrkr/leonard-lessons --skill setup-feature-branch --global
  bunx skills@latest add conventional-changelog/conventional-changelog/skills/conventional-commit-message --global
  bunx skills add LordPrkr/leonard-lessons --skill write-technical-docs --global
  bunx skills add LordPrkr/leonard-lessons --skill finalize-implementation --global
  ```

- `address-pr-feedback` — collect and group unresolved PR feedback from humans and bots, assess each item against source into `.scratch/pr-<number>-feedback.md`, wait for approval, then implement accepted fixes and optionally post replies.

  ```bash
  bunx skills add LordPrkr/leonard-lessons --skill address-pr-feedback --global
  ```

- `triage-pr-checks` — classify failed pull-request jobs from annotations and failing-step log excerpts pulled with token-lean `gh` commands.

  ```bash
  bunx skills add LordPrkr/leonard-lessons --skill triage-pr-checks --global
  ```

- `write-technical-docs` — write explanatory technical docs for readers with strong engineering fundamentals. Verify facts, explain failures through a concrete scenario, and state trade-offs when the reader needs to choose. Keep uncertainty and the distinction between proposed and tested fixes clear.

  ```bash
  bunx skills add LordPrkr/leonard-lessons --skill write-technical-docs --global
  ```

## Other Useful Skills

### [t3dotgg/tstack](https://github.com/t3dotgg/tstack)

- `council` - gather feedback from three models across different providers and repeat reviews until they agree.

```bash
bunx skills add t3dotgg/tstack --skill council --global --yes
```

Council requires a harness that can delegate to models from three different providers. T3 Code supports this through `delegate_task`.

### [humanlayer/skills](https://github.com/humanlayer/skills)

- `show-me` - explain the current topic visually with concise diagrams, code-shape sketches, and focused HTML artifacts.

```bash
bunx skills add humanlayer/skills --skill show-me --global --yes
```

### [modem-dev/hunk](https://github.com/modem-dev/hunk)

- `hunk-review` - walk through a changeset or review code using Hunk.

```bash
bunx skills@latest add modem-dev/hunk/skills/hunk-review
```

### [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills)

- `vercel-react-best-practices` - optimize React and Next.js performance.

```bash
bunx skills@latest add vercel-labs/agent-skills/skills/react-best-practices
```

- `vercel-composition-patterns` - design scalable React component APIs.

```bash
bunx skills@latest add vercel-labs/agent-skills/skills/composition-patterns
```

- `web-design-guidelines` - review UI accessibility, design, and UX.

```bash
bunx skills@latest add vercel-labs/agent-skills/skills/web-design-guidelines
```

### [cmux](https://cmux.com/docs/skills)

```bash
bunx skills add manaflow-ai/cmux -g -y
```

### [conventional-changelog/skills](https://github.com/conventional-changelog/skills)

- `conventional-commit-message` - generate high-quality Conventional Commit messages.

```bash
bunx skills@latest add conventional-changelog/conventional-changelog/skills/conventional-commit-message
```
