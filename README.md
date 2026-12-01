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
| contribute ([`contribute-upstream-oss`](skills/contribute-upstream-oss/SKILL.md), working name) | Shows the finding, writes the change and its test, runs the repository's CI checks, drafts the issue and the pull request, and files them after the user approves at three gates | Built for GitHub; run on real findings with every run stopped before anything was posted |
| shepherd | Follows the user's open issues, pull requests and discussions through replies, review and CI | Not built |
| record-finding | Keeps a record of findings not yet filed | Not built |

Security reports, sent through the repository's own security policy, are not handled yet; the contribute skill stops when a finding looks like a vulnerability.

There are no install steps until the release. The design is in [`SPEC.md`](SPEC.md).

## License

[Apache License 2.0](LICENSE)
