# Leonard Lessons 🪄

Public agent skills from Leonard the Orange 🐦‍🔥

## Main flow

```text
Idea → clarify → feature-branch → effective-engineer
Verified work → finalize-implementation → GitHub PR
Delivery → code-scry <fixed-point>
PR feedback → gh-pr-review-plan
```

If the route is unclear, invoke `mystical-tutor`.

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
bunx skills add LordPrkr/leonard-lessons --skill agents-md --global
```

Install for a specific agent:

```bash
bunx skills add LordPrkr/leonard-lessons --skill agents-md --agent claude-code --global
```

## Skills

Install the full repository to satisfy dependencies between Leonard Lessons skills. External skills and tools remain separate requirements. For selective installation, use this table; the per-skill commands below are copyable installation bundles.

| Skill or workflow                                                                                                                                     | Required skills and tools                                                                                                                   |
| ----------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `$effective-engineer`                                                                                                                                 | `$feature-branch` and `$finalize-implementation`                                                                                            |
| `$finalize-implementation`                                                                                                                            | `$feature-branch`, `$conventional-commit-message`, `$spellbinding-sentences`, `gh`, and external `$resolving-merge-conflicts` when a rebase conflicts                                                   |
| `$clarity` | `$spellbinding-sentences` |
| `$technical-design-proposal`                                                                                                                          | `$spellbinding-sentences`                                                                                                               |
| `$gh-pr-review-plan` | Git, `gh`, and optional `tdd` for behavioral fixes |
| `$code-scry` | Git and parallel subagents; `gh` for GitHub PRs; repository issue-tracker tooling when fetching an issue |
| `$gh-pr-job-triage`                                                                                                                                   | `gh`, `awk`, and `rg`; optional read-only subagents for parallel jobs |

Install the skills that `$mystical-tutor` should route to.

- `mystical-tutor` — recommend the next Leonard Lessons skill and show where
  it leads without starting the work.

  ```bash
  bunx skills add LordPrkr/leonard-lessons --skill mystical-tutor --global
  ```

- `effective-engineer` — lightweight implementation guidance that invokes
  `feature-branch` and `finalize-implementation`, with proportionate checks
  and escalation for blocked repairs.

  ```bash
  bunx skills add LordPrkr/leonard-lessons --skill effective-engineer --global
  ```

- `feature-branch` — select or create an appropriately named feature branch and
  independently provisioned worktree before implementation or finalization.

  ```bash
  bunx skills add LordPrkr/leonard-lessons --skill feature-branch --global
  ```

- `agents-md` — create or refactor AGENTS.md files with progressive
  disclosure: tiny root, linked task-specific guidance, and deletion flags.

  ```bash
  bunx skills add LordPrkr/leonard-lessons --skill agents-md --global
  ```

- `finalize-implementation` — commit the delivery-ready branch, rebase
  onto its latest base, verify and push, then create its labeled pull request with
  a finished description.

  ```bash
  bunx skills add LordPrkr/leonard-lessons --skill feature-branch --global
  bunx skills@latest add conventional-changelog/conventional-changelog/skills/conventional-commit-message --global
  bunx skills add LordPrkr/leonard-lessons --skill spellbinding-sentences --global
  bunx skills add LordPrkr/leonard-lessons --skill finalize-implementation --global
  # Required when rebasing encounters conflicts.
  bunx skills@latest add mattpocock/skills/skills/engineering/resolving-merge-conflicts --global
  ```

- `gh-pr-review-plan` — collect and group unresolved PR feedback from humans
  and bots, assess each item against source into `.scratch/pr-<number>-feedback.md`,
  wait for approval, then implement accepted fixes and optionally post replies.

  ```bash
  bunx skills add LordPrkr/leonard-lessons --skill gh-pr-review-plan --global
  ```

- `gh-pr-job-triage` — classify failed pull-request jobs from annotations
  and failing-step log excerpts pulled with token-lean `gh` commands.

  ```bash
  bunx skills add LordPrkr/leonard-lessons --skill gh-pr-job-triage --global
  ```

- `code-scry` — review a GitHub PR or committed changes since a supplied
  commit, branch, tag, or merge-base with independent Standards and Spec
  reviewer subagents. Standards enforces applicable pre-change implementation
  and test precedent, checks deviation authorization, and makes smell recommendations
  defer to established patterns. Findings use [Conventional Comments](https://conventionalcomments.org/)
  labels with explicit blocking status, zero to three short `Why:`/`Repro:`/`Fix:`
  lines in plain English, and a proposed diff. PR comments put suggested diffs in a
  collapsed block and end with an agent confirmation note. Before
  staging comments, the skill checks feedback from all reviewers and excludes concerns
  already raised, with links to the existing feedback. The final response opens
  with a plain-English overview of the upshot, before-and-after codepath,
  blockers, and human decisions, and directs
  manual review to backend API contracts, database queries and schemas,
  frontend package contracts, and new network requests, with source snippets
  and concrete checks. GitHub reviews use `gh` to comment on relevant lines or
  files. Code-scry immediately submits the review when the authenticated
  account authored the PR and leaves it pending otherwise. The root review
  comment gives only a short Standards and Spec outcome. Reruns replace the
  previous agent summary on pending reviews. Skips Spec when
  the user confirms no spec exists.
  Adapted from [Matt Pocock’s original review skill](https://github.com/mattpocock/skills/blob/5c89081d4bbeb3d039a42093653f90bb698d780e/skills/engineering/code-review/SKILL.md),
  with its [MIT license notice](./code-scry/LICENSE).

  ```bash
  bunx skills add LordPrkr/leonard-lessons --skill code-scry --global
  ```

  Invoke `$code-scry main` to compare committed changes with the merge-base
  of `main` and `HEAD`; staged and unstaged changes are outside that comparison.
  Invoke `$code-scry <PR URL>` to review the PR's own diff and comment on
  suggested changes in GitHub. Local reviews require a fixed
  point. Reinstall the replacement and remove any old
  locally installed `parallel-pr-review` skill.

- `clarity` — explain problems, solutions, and implementations with named
  references, defined jargon, code excerpts, and concrete proposed diffs.

  ```bash
  bunx skills add LordPrkr/leonard-lessons --skill spellbinding-sentences --global
  bunx skills add LordPrkr/leonard-lessons --skill clarity --global
  ```

- `spellbinding-sentences` — write explanatory technical docs for readers with
  strong engineering fundamentals. Verify facts, explain failures through a
  concrete scenario, and state trade-offs when the reader needs to choose.
  Keep uncertainty and the distinction between proposed and tested fixes clear.

  ```bash
  bunx skills add LordPrkr/leonard-lessons --skill spellbinding-sentences --global
  ```

- `technical-design-proposal` — turn a cross-boundary system change into a
  reviewable proposal with explicit contracts, trust boundaries, rollout, and
  controls.

  ```bash
  bunx skills add LordPrkr/leonard-lessons --skill spellbinding-sentences --global
  bunx skills add LordPrkr/leonard-lessons --skill technical-design-proposal --global
  ```
## Other Useful Skills

### [t3dotgg/tstack](https://github.com/t3dotgg/tstack)

- `council` - gather feedback from three models across different providers and repeat reviews until they agree.

```bash
bunx skills add t3dotgg/tstack --skill council --global --yes
```

Council requires a harness that can delegate to models from three different
providers. T3 Code supports this through `delegate_task`.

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

### [mattpocock/skills](https://github.com/mattpocock/skills)

- [`handoff`](https://github.com/mattpocock/skills/blob/main/skills/productivity/handoff/SKILL.md) - create a temporary handoff document for a fresh session, referencing existing artifacts and naming suggested skills.

```bash
bunx skills@latest add mattpocock/skills/skills/productivity/handoff --global
```

- `resolving-merge-conflicts` - use when you need to resolve an in-progress git merge/rebase conflict.

```bash
bunx skills@latest add mattpocock/skills/skills/engineering/resolving-merge-conflicts
```

- `grilling` - interview the user relentlessly about a plan or design. Use when the user wants to stress-test a plan before building, or uses any 'grill' trigger phrases.

```bash
bunx skills@latest add mattpocock/skills/skills/productivity/grilling
```

- `grill-with-docs` - a relentless interview to sharpen a plan or design, which also creates docs (ADR's and glossary) as we go.

```bash
bunx skills@latest add mattpocock/skills/skills/engineering/grill-with-docs
```

- [`writing-for-agents`](https://github.com/mattpocock/skills/blob/main/skills/productivity/writing-for-agents/SKILL.md) - reference for writing documents that agents consume, including skills and `AGENTS.md` files.

```bash
bunx skills@latest add mattpocock/skills/skills/productivity/writing-for-agents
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
