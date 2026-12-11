# GitHub steps

`<owner>/<repo>` is the upstream, `<login>` the user's GitHub login, `<n>` an issue, pull-request or discussion number, `<remote>` the checkout's remote for the upstream and `<branch>` the working branch.

## Before the run

```
gh auth status
gh api user --jq .login
gh repo view <owner>/<repo> --json defaultBranchRef --jq .defaultBranchRef.name
```

The first fails → stop and tell the user. The second is `<login>`, the third `<default-branch>`.

## The user's role

```
gh repo view <owner>/<repo> --json viewerPermission --jq .viewerPermission
```

`ADMIN` → the user administers the upstream.

## Searching for existing work

1. Search once per term — the error message, each function or symbol name, each file path — open and closed:

   ```
   gh search issues --repo <owner>/<repo> --include-prs --json number,title,state,isPullRequest,url "<term>"
   ```

2. Read each item found:

   ```
   gh issue view <n> --repo <owner>/<repo> --json title,state,stateReason,body,comments,url
   gh pr view <n> --repo <owner>/<repo> --json title,state,mergedAt,body,comments,reviews,files,url
   ```

3. Discussions, when this prints `true`:

   ```
   gh repo view <owner>/<repo> --json hasDiscussionsEnabled --jq .hasDiscussionsEnabled
   ```

   search them with the same terms:

   ```
   gh api graphql -f query='query($q: String!) { search(type: DISCUSSION, query: $q, first: 100) { nodes { ... on Discussion { number title url closed comments(first: 100) { nodes { author { login } authorAssociation body } } } } } }' -f q='repo:<owner>/<repo> <term>'
   ```

4. Maintainers' stated directions: on every item, the comments and reviews whose `authorAssociation` is `OWNER`, `MEMBER` or `COLLABORATOR`.
5. Open pull requests' files, to compare with the change's files:

   ```
   gh pr list --repo <owner>/<repo> --state open --limit 1000 --json number,title,url,files --jq '.[] | {number, title, url, files: [.files[].path]}'
   ```

## The pull request of a commit

```
gh api repos/<owner>/<repo>/commits/<sha>/pulls --jq '.[] | {number, title, state, merged_at, html_url}'
```

Nothing printed → the commit came with no pull request.

## Branch naming from history

The head branches of merged pull requests opened from forks:

```
gh pr list --repo <owner>/<repo> --state merged --limit 100 --json headRefName,isCrossRepository --jq '[.[] | select(.isCrossRepository) | .headRefName]'
```

The entry's Source records how many of the 100 were opened from forks.

## Counting the user's open pull requests

```
gh pr list --repo <owner>/<repo> --state open --author @me --limit 1000 --json isDraft --jq '{open: length, drafts: map(select(.isDraft)) | length}'
```

Tell the user both numbers. Against the limit, drafts are left out only where the repository's text leaves them out.

## The fork

1. `gh repo view <owner>/<repo> --json owner --jq .owner.login`. When it is `<login>`, the branch is pushed to the upstream: `<push-remote>` is `<remote>`, `<head>` is `<branch>`. Stop here.
2. Otherwise the branch is pushed to the user's fork, found by its parent:

   ```
   gh repo list <login> --fork --limit 1000 --json nameWithOwner,parent --jq '.[] | select(.parent.owner.login == "<owner>" and .parent.name == "<repo>") | .nameWithOwner'
   ```

   `<head>` is `<login>:<branch>`.
3. A fork found: `<push-remote>` is the checkout's remote for it in `git remote -v`; when there is none, `git remote add fork https://github.com/<fork>.git`, and `<push-remote>` is `fork`.
4. No fork: creating it is an item on the third gate's list. In the checkout:

   ```
   gh repo fork --remote --remote-name fork
   ```

   `<push-remote>` is `fork`.

## Filing

Only the items of the list approved at the third gate, in its order. Titles and bodies are the approved text, word for word; bodies go in on standard input.

1. `git push <push-remote> <branch>`
2. The issue:

   ```
   gh issue create --repo <owner>/<repo> --title "<approved title>" --body-file -
   ```

   It prints the issue's URL; the number is its last part.
3. In the pull-request body, replace `{issue-number}` with that number. Nothing else changes. Its form follows the pull-request template or CONTRIBUTING; where they say nothing, `Fixes #{issue-number}`.
4. The pull request:

   ```
   gh pr create --repo <owner>/<repo> --base <default-branch> --head <head> --title "<approved title>" --body-file -
   ```

   It prints the pull request's URL; the number is its last part.
5. When the CHANGELOG entry holds `{pull-request-number}`: replace it with that number, nothing else, then `git commit -a -F -` with the message per Commit format, and `git push <push-remote> <branch>`.

## When a step fails

Stop at the first failure. Tell the user what was posted, with links; what failed, with the error; and what was not done. Going on needs a new approval.
