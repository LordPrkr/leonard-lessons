# GitHub API Reference

Use `gh api graphql` for complete, paginated reads and targeted thread replies.

## Fetch all PR feedback

Resolve `owner` and `name` with `gh repo view --json owner,name --jq '"\(.owner.login) \(.name)"'`, then fetch the first page of all three connections in one request:

```bash
gh api graphql \
  -F owner="$OWNER" \
  -F name="$REPO" \
  -F number="$PR_NUMBER" \
  -f query='
query($owner: String!, $name: String!, $number: Int!, $threadsAfter: String, $reviewsAfter: String, $commentsAfter: String) {
  repository(owner: $owner, name: $name) {
    pullRequest(number: $number) {
      reviewThreads(first: 100, after: $threadsAfter) {
        pageInfo { hasNextPage endCursor }
        nodes {
          id
          isResolved
          isOutdated
          path
          line
          originalLine
          comments(first: 100) {
            pageInfo { hasNextPage endCursor }
            nodes {
              id
              databaseId
              url
              author { login __typename }
              body
              createdAt
              updatedAt
            }
          }
        }
      }
      reviews(first: 100, after: $reviewsAfter) {
        pageInfo { hasNextPage endCursor }
        nodes {
          id
          url
          state
          author { login __typename }
          body
          submittedAt
        }
      }
      comments(first: 100, after: $commentsAfter) {
        pageInfo { hasNextPage endCursor }
        nodes {
          id
          url
          author { login __typename }
          body
          createdAt
          updatedAt
        }
      }
    }
  }
}'
```

Follow `endCursor` on any connection where `hasNextPage` is `true`—including nested `reviewThreads.nodes[].comments` (query the individual thread via `node(id: $threadId) { ... on PullRequestReviewThread { comments(first: 100, after: $after) { ... } } }`).

## Post approved replies

Reply to an inline review thread using the root comment's `databaseId` (REST) or the thread's `id` (GraphQL):

```bash
gh api graphql \
  -F threadId="$THREAD_ID" \
  -F body="$REPLY_BODY" \
  -f query='
mutation($threadId: ID!, $body: String!) {
  addPullRequestReviewThreadReply(input: { pullRequestReviewThreadId: $threadId, body: $body }) {
    comment { url }
  }
}'
```

Reply to a top-level PR comment or review summary:

```bash
gh pr comment "$PR_NUMBER" --body "$REPLY_BODY"
```

Resolve a thread (only when explicitly requested by the user):

```bash
gh api graphql \
  -F threadId="$THREAD_ID" \
  -f query='
mutation($threadId: ID!) {
  resolveReviewThread(input: { threadId: $threadId }) {
    thread { id isResolved }
  }
}'
```
