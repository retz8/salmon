# GitHub steps

The contribute skill's steps that talk to GitHub, through the `gh` command-line tool and `git`. In the commands below, `<owner>/<repo>` is the upstream, `<login>` is the user's GitHub login and `<n>` is an issue, pull-request or discussion number.

## Before the run

- Check that `gh` is installed and logged in: `gh auth status`. When it is not, stop and tell the user.
- Find the user's login: `gh api user --jq .login`.
- Find the upstream's default branch: `gh repo view <owner>/<repo> --json defaultBranchRef --jq .defaultBranchRef.name`.

## Searching for existing work

Search issues and pull requests, open and closed, several times, with terms built from the defect — its error message, its function or symbol names, its file paths:

```
gh search issues --repo <owner>/<repo> --include-prs --json number,title,state,isPullRequest,url "<terms>"
```

For each item found, read its state and, for an issue closed, its reason, with the comments:

```
gh issue view <n> --repo <owner>/<repo> --json title,state,stateReason,body,comments,url
gh pr view <n> --repo <owner>/<repo> --json title,state,mergedAt,body,comments,reviews,files,url
```

List the open pull requests with their changed files, and compare each one's files with the files the fix touches:

```
gh pr list --repo <owner>/<repo> --state open --limit 1000 --json number,title,author,files,url
```

Where the repository has Discussions turned on — `gh repo view <owner>/<repo> --json hasDiscussionsEnabled` — search them with the same terms:

```
gh api graphql -f query='query($q: String!) { search(type: DISCUSSION, query: $q, first: 100) { nodes { ... on Discussion { number title url closed comments(first: 100) { nodes { author { login } authorAssociation body } } } } } }' -f q='repo:<owner>/<repo> <terms>'
```

On every item found, the comments and reviews whose `authorAssociation` is `OWNER`, `MEMBER` or `COLLABORATOR` are the maintainers' stated directions.

## Branch naming from history

When the profile's Branch naming entry is inferred, read the head branches of merged pull requests opened from forks, and keep those whose `isCrossRepository` is `true`:

```
gh pr list --repo <owner>/<repo> --state merged --limit <count> --json number,headRefName,isCrossRepository
```

`<count>` is the number of pull requests read; the entry's Source records it.

## Counting the user's open pull requests

```
gh pr list --repo <owner>/<repo> --state open --author @me --json number,title,isDraft,url
```

Tell the user the count and how many of them are drafts. Compare it with the profile's open-pull-request limit as the repository words it: drafts are left out of the count only where the repository's text leaves them out.

## The fork

The branch is always pushed to the user's fork, whether or not the user has write access to the upstream. Find an existing fork by its parent, whatever its name:

```
gh repo list <login> --fork --limit 1000 --json nameWithOwner,parent --jq '.[] | select(.parent.owner.login == "<owner>" and .parent.name == "<repo>") | .nameWithOwner'
```

When there is none, creating one is an item on the third gate's list. From the upstream checkout:

```
gh repo fork --remote --remote-name <fork-remote>
```

When the fork exists but the checkout has no remote for it, add one: `git remote add <fork-remote> https://github.com/<fork-owner>/<fork-name>.git`.

## Filing

These steps run only as items of the list the user approved at the third gate, in that list's order. The title and body passed are the approved text, word for word; the body goes in on standard input.

1. Push the branch to the fork: `git push <fork-remote> <branch>`.
2. Open the issue:

   ```
   gh issue create --repo <owner>/<repo> --title "<approved title>" --body-file -
   ```

   Its output is the issue's URL, which ends in its number.
3. When an issue and a pull request are filed together, the approved pull-request draft holds one placeholder, `{issue-number}`, shown as such at the second and third gates. Replace it with the number of the issue just opened. Nothing else in the text changes. The reference's form follows the repository's pull-request template or CONTRIBUTING; where they say nothing, it is a closing keyword, as in `Fixes #<n>`.
4. Open the pull request:

   ```
   gh pr create --repo <owner>/<repo> --base <default-branch> --head <fork-owner>:<branch> --title "<approved title>" --body-file -
   ```

## When a step fails

At the first failure, stop. Tell the user what was posted, with its links; what failed, with the error; and what was not done. Carrying on, even with the remaining items unchanged, needs a new approval.
