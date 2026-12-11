# GitHub steps

`<owner>/<repo>` is the upstream, `<login>` the user's GitHub login, `<n>` an issue, pull-request or discussion number, `<remote>` the checkout's remote for the upstream and `<branch>` the local branch of the pull request being worked.

## Before the run

```
gh auth status
gh api user --jq .login
```

The first fails → stop and tell the user. The second is `<login>`.

## The repository

1. The prompt names a repository or an item's URL → `<owner>/<repo>` is that repository.
2. Otherwise, the current directory's remotes:

   ```
   git remote -v
   ```

   For each GitHub repository they point to:

   ```
   gh repo view <owner>/<repo> --json isFork,parent --jq 'if .isFork then .parent.owner.login + "/" + .parent.name else empty end'
   ```

   A fork resolves to the repository it prints. Tell the user which repository was taken.
3. The remotes give no single repository → ask.

Then:

```
gh repo view <owner>/<repo> --json defaultBranchRef,hasDiscussionsEnabled,mergeCommitAllowed,squashMergeAllowed,rebaseMergeAllowed,viewerPermission
```

gives `<default-branch>`, whether discussions are on, the merge methods the repository allows, and the user's permission: `ADMIN`, `MAINTAIN` or `WRITE` is write access.

## The list

Open items the user opened:

```
gh issue list --repo <owner>/<repo> --author @me --state open --limit 1000 --json number,title,url,labels,updatedAt
gh pr list --repo <owner>/<repo> --author @me --state open --limit 1000 --json number,title,url,isDraft,headRefOid,reviewDecision,mergeable,mergeStateStatus,statusCheckRollup,labels,updatedAt,closingIssuesReferences
```

A pull request's checks are its `statusCheckRollup` and its workflows waiting for a maintainer's approval, as in "Checks", `<head-sha>` its `headRefOid`.

Discussions, when they are on:

```
gh api graphql -f query='query($q: String!) { search(type: DISCUSSION, query: $q, first: 100) { nodes { ... on Discussion { number title url updatedAt answer { id } } } } }' -f q='repo:<owner>/<repo> author:<login> is:open'
```

The line of merged and closed items:

```
gh api -X GET search/issues -f q='repo:<owner>/<repo> author:<login> is:pr is:merged' --jq .total_count
gh api -X GET search/issues -f q='repo:<owner>/<repo> author:<login> is:pr is:closed is:unmerged' --jq .total_count
gh api -X GET search/issues -f q='repo:<owner>/<repo> author:<login> is:issue is:closed' --jq .total_count
gh api graphql -f query='query($q: String!) { search(type: DISCUSSION, query: $q, first: 1) { discussionCount } }' -f q='repo:<owner>/<repo> author:<login> is:closed'
```

An item the user names that someone else opened is read as below, by its number.

## A finding record's items

For each link in a record — its `issue`, its `pull_request` — by the link itself:

```
gh api graphql -f query='query($u: URI!) { resource(url: $u) { __typename ... on PullRequest { url state } ... on Issue { url state stateReason timelineItems(itemTypes: [CLOSED_EVENT, MARKED_AS_DUPLICATE_EVENT], last: 10) { nodes { __typename ... on ClosedEvent { actor { login } createdAt closer { __typename ... on PullRequest { url } } } ... on MarkedAsDuplicateEvent { canonical { ... on Issue { url } ... on PullRequest { url } } } } } } } }' -f u=<link>
```

- **A pull request:** `state` is `OPEN`, `MERGED` or `CLOSED`.
- **An issue:** `state` is `OPEN` or `CLOSED`. A closed issue's `stateReason` is `COMPLETED`, `NOT_PLANNED` or `DUPLICATE`. For `DUPLICATE`, the item it duplicates is the `canonical` of the latest `MarkedAsDuplicateEvent`. With no `MarkedAsDuplicateEvent`, read the issue's comments (`gh issue view <n> --repo <owner>/<repo> --json comments`): the comment the latest `ClosedEvent`'s `actor` posted last before its `createdAt` is what they said at the close; quote its words about the duplicate, short, in `closed_note`, as `<login> at close: "<their words>"`, and leave `closed_link` out. With no such comment, both are left out. For `COMPLETED`, the pull request that closed it is the `closer` of the latest `ClosedEvent`, when that is a `PullRequest`.
- **The item cannot be read** when `resource` is `null`, the command fails, or the `url` it gives is not the link — the item was deleted, moved or made private. Keep what was answered: not found, the error, or the other URL.

## Reading an item

### Who wrote it

- **A bot:** the author's `__typename` is `Bot` in GraphQL, or `user.type` is `Bot` in REST. A bot's inline review comment, or its review with a suggestion on the code, is a review bot's; a bot's top-level comment is a status bot's.
- **A maintainer:** `authorAssociation` is `OWNER`, `MEMBER` or `COLLABORATOR`.
- **The user:** the author's login is `<login>`.
- Anyone else is another person.

### What is new since the user's last comment

An issue or a pull request:

```
gh api repos/<owner>/<repo>/issues/<n>/timeline --paginate --jq '.[] | {event, by: (.user.login // .actor.login), type: (.user.type // .actor.type), association: .author_association, at: (.created_at // .submitted_at // .committer.date), state, body, comments: [.comments[]? | {by: .user.login, association: .author_association, at: .created_at, body}], source: (.source.issue // null | if . then {number, url: .html_url, by: .user.login, pull_request: (.pull_request != null), state} else null end)}'
```

A discussion: its query in "A discussion"; the user's last comment is their latest comment or reply there.

The user's last comment is the latest of: a `commented` or `reviewed` entry by `<login>`, a `line-commented` entry holding a comment by `<login>`, and, on a pull request, a comment by `<login>` in its review threads (below). What is new is every entry after it — comments, reviews, `labeled`, `unlabeled`, `closed`, `reopened`, `committed` and the rest — and every review-thread comment after it. The latest entry or review-thread comment by a maintainer gives how long the maintainers have been silent. The pull request someone else opened for an issue is a `cross-referenced` entry anywhere in the timeline whose `source` is an open pull request by another login.

Step 1 uses what the list fetched for the item; an item named in the prompt is fetched here.

### An issue

```
gh issue view <n> --repo <owner>/<repo> --json title,body,state,stateReason,author,labels,url
```

### A pull request

```
gh pr view <n> --repo <owner>/<repo> --json title,body,state,isDraft,author,baseRefName,headRefName,headRefOid,headRepository,headRepositoryOwner,isCrossRepository,maintainerCanModify,mergeable,mergeStateStatus,reviewDecision,labels,files,closingIssuesReferences,url
```

`<base>` is `baseRefName`, `<head-sha>` is `headRefOid`, and the head repository is `headRepository.nameWithOwner`. `maintainerCanModify` says whether someone with write access to the upstream may push to the head branch.

Its review threads:

```
gh api graphql -f query='query($o: String!, $r: String!, $n: Int!) { repository(owner: $o, name: $r) { pullRequest(number: $n) { reviewThreads(first: 100) { nodes { id isResolved isOutdated path line comments(first: 100) { nodes { databaseId author { __typename login } authorAssociation createdAt body url } } } } } } }' -f o=<owner> -f r=<repo> -F n=<n>
```

A thread whose last comment is by `<login>` is already handled.

### A discussion

```
gh api graphql -f query='query($o: String!, $r: String!, $n: Int!) { repository(owner: $o, name: $r) { discussion(number: $n) { id title body url closed stateReason author { __typename login } authorAssociation answer { id } comments(first: 100) { nodes { id author { __typename login } authorAssociation createdAt body replies(first: 100) { nodes { id author { __typename login } authorAssociation createdAt body } } } } } } }' -f o=<owner> -f r=<repo> -F n=<n>
```

A reply goes under a top-level comment; replies are one level deep.

### A closed item the user names

```
gh pr view <n> --repo <owner>/<repo> --json state,mergedAt,mergedBy,closedAt,closingIssuesReferences
gh issue view <n> --repo <owner>/<repo> --json state,stateReason,closedAt
```

Who closed it, and for a duplicate the item it duplicates — with no `MarkedAsDuplicateEvent`, what the person who closed it said at the close, read as in "A finding record's items":

```
gh api graphql -f query='query($o: String!, $r: String!, $n: Int!) { repository(owner: $o, name: $r) { issueOrPullRequest(number: $n) { ... on Issue { timelineItems(itemTypes: [CLOSED_EVENT, MARKED_AS_DUPLICATE_EVENT], last: 10) { nodes { __typename ... on ClosedEvent { actor { login } stateReason createdAt } ... on MarkedAsDuplicateEvent { canonical { ... on Issue { number url } ... on PullRequest { number url } } } } } } ... on PullRequest { timelineItems(itemTypes: [CLOSED_EVENT, MERGED_EVENT], last: 10) { nodes { __typename ... on ClosedEvent { actor { login } createdAt } ... on MergedEvent { actor { login } createdAt } } } } } } }' -f o=<owner> -f r=<repo> -F n=<n>
```

For a merged pull request, the state of each issue in `closingIssuesReferences`:

```
gh issue view <issue> --repo <owner>/<repo> --json state,stateReason
```

A closed discussion: `closed` and `stateReason` from the discussion's query above.

## The repository's settings

Read on each run; never kept in the profile.

- **An up-to-date branch is required** when either holds, and the plan gate says which:
  - a ruleset requires it:

    ```
    gh api repos/<owner>/<repo>/rules/branches/<base> --jq '.[] | select(.type == "required_status_checks") | .parameters.strict_required_status_checks_policy'
    ```

    prints `true`;
  - the pull request's `mergeStateStatus` is `BEHIND`.
- **The merge methods allowed:** `mergeCommitAllowed`, `squashMergeAllowed` and `rebaseMergeAllowed` from the repository's query above.

## The rules when an item needs no checkout

The default branch's head commit, `<head>`:

```
gh api repos/<owner>/<repo>/commits/<default-branch> --jq .sha
```

With a profile, the files changed since its `read_at`, `<old>`:

```
gh api repos/<owner>/<repo>/compare/<old>...<head> --jq '[.files[].filename]'
```

Read the repository again when it lists 300 files, the list cut short, or any file `profile-format.md`, "Before using a profile", names; otherwise use the profile as it is, `read_at` unchanged. No profile → read the repository.

Reading it, the files under `.github/`, the Markdown files at the root, and a CONTRIBUTING file or pull-request template under `docs/`:

```
gh api 'repos/<owner>/<repo>/git/trees/<head>?recursive=1' --jq '[.tree[] | select(.type == "blob") | .path | select(startswith(".github/") or ((contains("/") | not) and endswith(".md")) or (ascii_downcase | test("^docs/(contributing|pull_request_template)")))]'
```

A file's text:

```
gh api -H 'Accept: application/vnd.github.raw' 'repos/<owner>/<repo>/contents/<path>?ref=<head>'
```

The last 100 commit subjects of the default branch, merges left out, for Commit format:

```
gh api 'repos/<owner>/<repo>/commits?sha=<default-branch>&per_page=100' --jq '[.[] | select(.parents | length == 1) | .commit.message | split("\n")[0]]'
```

Branch naming: "Branch naming from history". The profile then records `<head>`.

## Branch naming from history

The head branches of merged pull requests opened from forks:

```
gh pr list --repo <owner>/<repo> --state merged --limit 100 --json headRefName,isCrossRepository --jq '[.[] | select(.isCrossRepository) | .headRefName]'
```

The entry's Source records how many of the 100 were opened from forks.

## The pull request's code

### The head

```
git fetch <remote> pull/<n>/head
```

`git rev-parse FETCH_HEAD` is `<head-sha>`; otherwise the head moved: read the pull request again. `<branch>` is `headRefName`, or `pr-<n>` when `headRefName` is `<default-branch>` or the head is not the user's.

```
git rev-parse --verify --quiet refs/heads/<branch>
```

- **Prints nothing, no local branch:** `git switch -c <branch> <head-sha>`.
- **Otherwise:**

  ```
  git log --oneline <head-sha>..<branch>
  ```

  - **Prints nothing, behind or equal:** `git switch <branch>`, then `git merge --ff-only <head-sha>`.
  - **Prints commits, local commits not on the head:** show them, in step 2's question. The user chooses:
    - keep them on top of the head: `git switch <branch>`, then `git rebase <head-sha>`;
    - set them aside: `git branch -m <branch> <branch>-set-aside`, then `git switch -c <branch> <head-sha>`.

    Never delete them.

### The base

```
git fetch <remote> <base>
```

The base is `<remote>/<base>`.

## A change offered as commits

A pull request against the user's branch, `<m>` in `<fork>`, the repository it was opened in. With the head in the user's fork, step 1 lists them:

```
gh pr list --repo <fork> --base <headRefName> --state open --json number,title,author,url
```

Then:

```
gh pr view <m> --repo <fork> --json state,baseRefName,headRepository,headRefName,headRefOid,commits
git fetch https://github.com/<its head repository>.git <its headRefName>
```

`git rev-parse FETCH_HEAD` is its `headRefOid`, the commit that was checked; otherwise it moved: read it again. Then `git merge --ff-only FETCH_HEAD`. When the fast-forward fails, `git merge --no-ff FETCH_HEAD`. Once the branch is pushed, GitHub marks that pull request merged; the posting gate says so.

## Checks

```
gh pr checks <n> --repo <owner>/<repo> --json name,state,bucket,link,workflow,description,event
```

A check whose `bucket` is `fail`:

- **A GitHub Actions job:** its `link` is `https://github.com/<owner>/<repo>/actions/runs/<run-id>/job/<job-id>`. Its failing lines:

  ```
  gh run view --repo <owner>/<repo> --job <job-id> --log-failed
  ```

  Its commands are in the workflow file named by `workflow`.

- **Run outside GitHub Actions** (any other `link`): reported in the "cannot run locally" group with `state`, `description` and `link`, and no log. Nothing is fetched from the link.
- **A CLA or sign-off check:** reported as the user's to clear by hand, with how it is signed.

Workflows waiting for a maintainer's approval:

```
gh run list --repo <owner>/<repo> --commit <head-sha> --json workflowName,status,conclusion,url --jq '.[] | select(.conclusion == "action_required")'
```

They are reported as waiting.

## The security policy

```
gh api graphql -f query='query($o: String!, $r: String!) { repository(owner: $o, name: $r) { securityPolicyUrl isSecurityPolicyEnabled } }' -f o=<owner> -f r=<repo>
gh api repos/<owner>/<repo>/private-vulnerability-reporting --jq .enabled
```

The first gives the policy's link; the second whether a private report can be made from the repository's Security tab.

## Posting

Only the items of the list approved at the posting gate, in its order. Pushing the branch comes first. Titles, bodies and replies are the approved text, word for word; a title goes in single quotes, each `'` in it written as `'\''`; bodies and replies go in on standard input.

On an item someone else opened, the user can push to the head when the head repository is the user's own fork (`headRepositoryOwner.login` is `<login>`), or when `maintainerCanModify` is true and the user has write access; can edit its title or description when its author is `<login>` or the user has write access.

- **Pushing the branch** to the head repository. `<head-remote>` is the checkout's remote for it in `git remote -v`; when there is none, `git remote add head <URL>`, `<URL>` in the protocol of `<remote>`'s — `https://github.com/<head-repository>.git` or `git@github.com:<head-repository>.git` — and `<head-remote>` is `head`.

  ```
  git push <head-remote> <branch>:<headRefName>
  ```

  A branch rewritten by a stated rule or the user's request, and listed as a force-push, is pushed with a lease on the head that was fetched:

  ```
  git push --force-with-lease=<headRefName>:<head-sha> <head-remote> <branch>:<headRefName>
  ```

  Never with force otherwise, and never with a plain force.
- **A reply on a review thread**, to the thread's first comment, `<comment-id>` its `databaseId`:

  ```
  gh api repos/<owner>/<repo>/pulls/<n>/comments/<comment-id>/replies -F body=@-
  ```

- **A top-level comment, or a nudge**, on an issue or a pull request; on a discussion, as a reply below with no `c`:

  ```
  gh issue comment <n> --repo <owner>/<repo> --body-file -
  gh pr comment <n> --repo <owner>/<repo> --body-file -
  ```

- **A reply on a discussion**, `<discussion-id>` the discussion's `id`, `<comment-node-id>` the `id` of the top-level comment it answers (left out for a new top-level comment):

  ```
  gh api graphql -f query='mutation($d: ID!, $c: ID, $b: String!) { addDiscussionComment(input: { discussionId: $d, replyToId: $c, body: $b }) { comment { url } } }' -f d=<discussion-id> -f c=<comment-node-id> -F b=@-
  ```

- **Editing a pull request's title or description, or an issue's description.** The approved text is the whole new title or description:

  ```
  gh pr edit <n> --repo <owner>/<repo> --title '<approved title>'
  gh pr edit <n> --repo <owner>/<repo> --body-file -
  gh issue edit <n> --repo <owner>/<repo> --body-file -
  ```

- **Resolving a review thread**, `<thread-id>` the thread's `id`:

  ```
  gh api graphql -f query='mutation($t: ID!) { resolveReviewThread(input: { threadId: $t }) { thread { isResolved } } }' -f t=<thread-id>
  ```

- **Re-requesting review:**

  ```
  gh pr edit <n> --repo <owner>/<repo> --add-reviewer <reviewer>
  ```

- **Marking a draft as ready:** `gh pr ready <n> --repo <owner>/<repo>`.
- **Marking a reply as the answer** on the user's own discussion, `<comment-node-id>` the reply's `id`:

  ```
  gh api graphql -f query='mutation($c: ID!) { markDiscussionCommentAsAnswer(input: { id: $c }) { discussion { answer { id } } } }' -f c=<comment-node-id>
  ```

- **Closing the user's own item:**

  ```
  gh issue close <n> --repo <owner>/<repo>
  gh pr close <n> --repo <owner>/<repo>
  gh api graphql -f query='mutation($d: ID!) { closeDiscussion(input: { discussionId: $d }) { discussion { closed } } }' -f d=<discussion-id>
  ```

## When a step fails

Stop at the first failure. Tell the user what was posted, with links; what failed, with the error; and what was not done. A rejected push is such a failure; never push again with force. Going on needs a new approval.
