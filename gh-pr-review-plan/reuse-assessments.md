# Reuse prior assessments

Recollect current feedback on every run. New replies, edits, deletions, and resolution changes can occur at the same PR head.

At collection, record a fingerprint for each group's supporting feedback and relevant GitHub state: source IDs and URLs, authors, bodies, each relevant thread's full set of comments, file and line anchors, and `isResolved` / `isOutdated` flags. Use a deterministic hash of those fields in stable ID and field order. Save the fingerprint beside each group in `.scratch/pr-<number>-feedback.md`, and update the saved assessment and its fingerprint together after verification.

Reuse a completed assessment only when the PR, base, head, merge base, source membership, and fingerprint all match, and no new feedback elsewhere affects its evidence or conclusion. Reassess groups with missing fingerprints, changed context, or incomplete evidence. Drop prior groups absent from the current inventory when rewriting the plan.

Done when every reused assessment matches current evidence and every other current group is queued for assessment.
