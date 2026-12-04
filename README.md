<p align="center">
  <img src="assets/salmon.svg" alt="Salmon" width="200">
</p>

<h1 align="center">Salmon</h1>

<p align="center">
  A pack of agent skills that makes it easy to take a finding to an open-source project — a defect, a feature, documentation, tests, performance or any other change, or a security report — in a form its maintainers will accept.
</p>

## Status

Early, and not released.

| Skill | What it does | Status |
|---|---|---|
| contribute ([`contribute-upstream-oss`](skills/contribute-upstream-oss/SKILL.md), working name) | Shows the finding, writes the change and its test, runs the repository's CI checks, drafts the issue and the pull request, and files them after the user approves at three gates; starts from a finding the user describes or from a recorded one, and keeps that record up to date | Built for GitHub; filed for real on a throwaway repository of the author's own, and run on real findings with every run stopped before anything was posted |
| shepherd ([`shepherd-upstream-oss`](skills/shepherd-upstream-oss/SKILL.md), working name) | Follows the user's open issues, pull requests and discussions in a repository: lists what waits on the user, brings a pull request up to date with its base, weighs review comments, reproduces failing checks, drafts every reply, and pushes and posts after the user approves at two gates; items that need the same work can be worked together; keeps a filed finding's record up to date when its item merges or closes | Built for GitHub; run on real open items in four upstreams with every run stopped before anything was posted, and on a throwaway repository of the author's own whose items were merged and closed |
| record-finding ([`record-upstream-oss-finding`](skills/record-upstream-oss-finding/SKILL.md), working name) | Records a finding not yet filed from what the session already holds, lists the recorded findings, and changes a record when the user says so; offers once, in one line, when the user works around a defect in a dependency or says it is upstream's fault. Works on local files only, for an upstream on any host | Built; run on real findings for a GitHub upstream, met in two projects |

Security reports, sent through the repository's own security policy, are not handled yet; the contribute skill stops when a finding looks like a vulnerability, and the shepherd skill when an item turns out to be one.

There are no install steps until the release. The design is in [`SPEC.md`](SPEC.md).

## License

[Apache License 2.0](LICENSE)
