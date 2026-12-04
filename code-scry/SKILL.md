---
name: code-scry
description: "Use when reviewing a GitHub PR, a branch, or committed changes since a commit, tag, or merge-base. Enforces applicable precedent through independent Standards and Spec reviews, proposes diffs, and delivers inline comments for GitHub PRs through gh."
---

# Code Scry

Review a change on two independent axes, each run in its own subagent so one cannot mask the other: **Standards** (does it follow documented rules and applicable precedent?) and **Spec** (does it implement what was asked?).

**Follow precedent:** existing code and tests with the same responsibility, trust boundary, and lifecycle are enforceable standards, and a departure needs a requirement the pattern cannot meet plus authorization from the task or an approved decision.

## 1. Pin the scope

For a PR, follow [Pin the PR](github-pr-review.md#pin-the-pr). Otherwise diff `git diff <fixed-point>...HEAD` at recorded SHAs, asking for a fixed point when none is given.

**Complete when:** a non-empty diff and commit list are pinned to SHAs.

## 2. Gather sources

Find the spec from the PR description, linked issues, commit references, or a user-supplied path, and ask the user when none exists. Collect documented standards and the closest pre-change implementations and tests; code added by the change cannot be its own precedent.

**Complete when:** the spec (or confirmed absence) and precedent sources with paths and symbols are listed.

## 3. Review in parallel

Launch both subagents at once with the pinned diff, the Follow precedent rule, and the finding format below. Standards gets the precedent sources and also flags Fowler smells as non-blocking judgement calls that yield to precedent; Spec reports missing, wrong, and unrequested behavior, quoting the spec.

**Complete when:** each axis has reported, failed explicitly, or been skipped for lack of a spec.

## 4. Aggregate

Trim each finding to the finding format below, complete any missing proposed diff, and keep the two axes as separate, unranked reports. Check the diff for the manual review priorities below, recording each as changed, unchanged, or unverified.

**Complete when:** every actionable finding meets the finding format and every priority category has a status.

## 5. Deliver PR comments

Follow [Deliver PR comments](github-pr-review.md#deliver-pr-comments) for GitHub reviews.

**Complete when:** every finding is in a verified submitted or pending review, linked as already raised, kept in chat, or reported as a delivery failure.

## 6. Respond

Open with the overview below. Then give a manual review guide for each changed priority area with a source link, a short real excerpt, its consequence, and a concrete check. End with the separate Standards and Spec reports, their counts, and the review link and status when available.

**Complete when:** the user has the overview (matching the overview format), manual review guide, both reports, and delivery status.

## Finding format

- Open with a [Conventional Comment](https://conventionalcomments.org/) line, `<label> (blocking|non-blocking): <concrete subject>`, where blocking requires a demonstrated defect, unmet requirement, or precedent breach.
- Below the opening line and above the diff, include zero to three short plain-English lines, omitting any that add nothing. Use everyday wording and let the suggested diff carry code details (line numbers, values, symbols, and snippets):
  - `Why:` brief supporting evidence for the standard, pre-change precedent path, or spec requirement.
  - `Repro:` for a code defect, a brief plain-English description of how the bug occurs.
  - `Fix:` one short plain-English line summarizing the suggested diff.
- Give the actionable fix as a complete unified diff with `--- a/` and `+++ b/` headers inside `<details><summary>Suggested diff</summary>`.

Example:

```markdown
issue (non-blocking): Add JSDoc to newly exported normalizeOneTimeData and public AgentNavigationService methods

Why: Extension conventions require JSDoc on exported functions and public methods (apps/extension/AGENTS.md, apps/extension/docs/coding-best-practices.md §3).

Fix: Add short JSDoc comments to all three.
```

## Manual review priorities

Order these by how hard the change is to reverse:

- **Backend:** API contracts, database queries, and schema changes.
- **Frontend:** package export contracts and new network requests.

## Overview format

Write the overview in plain English for a reader who does not know this codebase's internal names. Name components by their role (for example, "the feature-flag service" or "a 5-minute per-user cache") and explain emergent behavior; leave internal symbols, file paths, and diffs for the manual review guide and axis reports below.

- **The upshot:** one or two sentences stating the emergent behavior the change aims for and whether it is ready to merge.
- **How it works (before and after):** a high-level walkthrough of the codepath before the change and after it, focusing on what requests, data, or users actually experience.
- **Why it is blocked** *(only when blocking findings exist)*: plain-English bullets grouping the real impact (broken builds, failing tests, leaks, regressions).
- **Decisions for a human** *(only when tradeoffs or judgment calls remain)*: each non-obvious behavioral tradeoff and what the reviewer needs to decide.
