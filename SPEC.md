# Salmon

What Salmon is: a pack of agent skills that makes it easy to take a finding to an open-source project — a defect, a feature, documentation, tests, performance or any other change, or a security report — in a form its maintainers will accept.

## Problem

A developer who finds a defect in an open-source project often works around it locally. When they do report it or open a pull request, much of it is not accepted: it duplicates an existing issue, it has no test, it fails CI, or it does not follow the repository's rules. Maintainers, meanwhile, are already worn down by unverified reports and pull requests. Salmon has the agent do the work between the defect and an issue and pull request the maintainers will accept.

### Evidence

Developers work around defects and keep private forks:

- Linux Foundation, 2025 Open Source ROI Survey (567 organizations, published 2026-02-24), [report](https://www.linuxfoundation.org/hubfs/Research%20Reports/lfr_open_source_roi_survey_040126a.pdf). 45% fork open-source projects and maintain internal versions; 49% make upstream contributions. When a needed fix or feature is missing, 49% develop workarounds internally and 30% fork and maintain patches.
- [`patch-package`](https://github.com/ds300/patch-package), a tool for carrying local patches to npm dependencies: 7,677,667 downloads in the week of 2026-11-22. Downloads include CI installs; they show that local patching is common, not that the patches go unreported.

Contributions that are made are often not accepted:

- Steinmacher, Pinto, Wiese and Gerosa, "Almost There: A Study on Quasi-Contributors", ICSE 2018, [paper](https://users.ime.usp.br/~gerosa/papers/icse2018-Pinto.pdf). Across 21 projects, contributors whose pull requests were never accepted numbered about 70% of the accepted contributors. Duplicated or superseded pull requests were the most common reason; "guidelines not followed", "lack of tests" and not understanding the contribution process are among the 19 reasons. About 30% did not try again.
- Rahman et al., "Why Do Pull Requests Go Silent?", 2026-09, [arXiv 2609.22625](https://arxiv.org/abs/2609.22625). Of 14,234 stalled pull requests, many were blocked by failing checks, configuration problems and environment mismatches; 39.56% of their authors later submitted another pull request.

Maintainers are worn down by unverified contributions:

- Daniel Stenberg, ["The end of the curl bug-bounty"](https://daniel.haxx.se/blog/2026/01/26/the-end-of-the-curl-bug-bounty/), 2026-01-26. Confirmed reports fell from about 15% to under 5% in 2025; curl ended its bug bounty on 2026-01-31.
- Hugo van Kemenade, ["Pull request limits for CPython repo"](https://discuss.python.org/t/pull-request-limits-for-cpython-repo/109564), 2026-10-20. CPython limits each user to 3 open pull requests, after one account opened 177 pull requests to 13 repositories in three weeks.
- GitHub, ["Welcome to the Eternal September of open source"](https://github.blog/2026-02-12-welcome-to-the-eternal-september-of-open-source-heres-what-we-plan-to-do-for-maintainers), 2026-02-12: "The cost to create has dropped but the cost to review has not." GitHub has since let a repository [limit open pull requests from users without write access](https://github.blog/changelog/2026-06-17-limit-open-pull-requests-for-users-without-write-access/) (2026-06-17).
- Ghostty's [`AI_POLICY.md`](https://github.com/ghostty-org/ghostty/blob/main/AI_POLICY.md) and Godot's ["Contribution policy 2026"](https://godotengine.org/article/contribution-policy-2026/) (2026-06-30) require disclosure of AI use and a person who understands the change.

Agent-made contributions are not rejected as such:

- Watanabe et al., [arXiv 2509.14745](https://arxiv.org/abs/2509.14745): 83.8% of 567 pull requests made with a coding agent were merged.
- Hora and Robbes, [arXiv 2605.16706](https://arxiv.org/abs/2605.16706), ICSME 2026: of 118 AI policies in 1,000 popular repositories, 78% allow AI-assisted contributions, 51% require disclosure and 74% require a human in the loop.

## Locked decisions

### 1. Who it is for

Salmon's user is a developer with a finding for an open-source project, someone else's or their own: a defect, a feature, documentation, tests, performance or any other change, or a security report. Helping a first-time contributor choose a good first issue is a later extension, made by adding skills.

### 2. Any way in

A user can describe a finding in a prompt and go straight to the contribute skill. Salmon assumes no findings document, and no format for one.

### 3. The skills

The pack has three skills:

- **contribute**: shows the finding, writes the change and its test, drafts the issue and the pull request, and files them after the user approves.
- **shepherd**: follows the user's open issues, pull requests and discussions through replies, review and CI.
- **record-finding**: keeps a record of findings not yet filed, until they are.

Each skill works when installed alone, and each is worth installing alone. A skill never links to a sibling skill's files.

### 4. The repository profile

What a repository asks of a contribution is kept in a profile: its CONTRIBUTING, its issue and pull-request templates, its CLA, the commands its CI runs, its CHANGELOG convention, its commit format, its branch naming, its AI policy, its limits on open pull requests, how a pull request is updated and its review conventions. The profile is a file, not a skill.

- There is one profile per upstream repository, at `~/.salmon/<host>/<owner>/<repo>/profile.md`. It serves every project of the user's that meets that upstream.
- The profile is Markdown with YAML frontmatter. The frontmatter records the upstream, the upstream commit the profile was read at and the profile format's version. The body holds a digest of each rule, or says the rule is not stated; templates are recorded by path.
- Each digest is marked stated, with the file it came from, or inferred from the repository's history where the repository states nothing. A stated rule wins over an inferred one.
- A stated digest may come from a document outside the repository that the repository points to for how a contribution is made. Such an entry is checked against that document whenever a run rests on it.
- A skill reads the repository again when any file the profile cites, anything under `.github/`, or any Markdown file at the repository root has changed since the commit the profile was read at. Inferred rules are inferred again at the same time.
- The contribute and shepherd skills read the profile when it is there and write it when they have read the repository. A new profile is written by default, and the user is told once, in the user's terms, that the repository's rules and the user's choices are kept for next time, and where; told not to, the skill writes none. Without it, a skill reads the rules it needs on the spot.
- The contribute skill shows the repository's rules at the first gate in full when there is no profile yet, only the changed entries when the profile is read again, and otherwise the profile alone.
- The shepherd skill's plan gate names a rule only beside the step it drives, shows a changed entry when it bears on the item, and shows the full rules when the user asks.
- The profile keeps the user's decisions for the repository — the checkout, a pick between conflicting rules, a changed default, AI disclosure, confirmed and dropped commands, and whether to go on past a count of open pull requests — and a skill uses them without asking again until the rule behind one changes.
- A skill neither reads nor overwrites a profile in a format version it does not know; it reads the rules on the spot instead.
- Each skill carries its own copy of the profile's format.

### 5. The finding record

`record-finding` records a finding not yet filed: what it is, how it was shown, the version or commit it was seen at, its status and its links.

- Records are kept in `~/.salmon/`, by upstream repository, one file per finding, next to the profile: `~/.salmon/<host>/<owner>/<repo>/findings/<date>-<slug>.md`, named by the day it was recorded and a few words from its title. Salmon never writes into the user's project.
- A record is Markdown with YAML frontmatter. The frontmatter holds what the skills read and change; the body holds what the finding is and how it was shown.
- The version or commit a finding was seen at is recorded as the machine already knows it: the package's name and installed version, or a commit where the dependency is pinned to one. No lookup is made, and no commit is guessed from a version.
- A record also holds the finding's kind, the project it was met in, the day it was recorded, and a guess at the cause, kept apart from the evidence and marked as not shown. Each piece of evidence is marked as run in the session, with its command and output, or as described by the user.
- Local workarounds are not Salmon's concern.
- A record is recorded, in review, merged or closed. Closed always carries a reason, and covers an end before filing: upstream already covers the finding, with that item's link; it is not there on the default branch; the user dropped it.
- The contribute and shepherd skills update a finding's record without being asked. Filing records the issue and pull-request links and sets the status to in review. A merged pull request sets merged. A pull request closed without merging, or an issue closed as a duplicate, as not planned or as completed, sets closed, with the reason. A contribute run that started from a record and stops at the first gate because upstream already covers the finding, or because it is not there on the default branch, sets closed with that reason.
- A record is one way into a contribute run, never a requirement. Where a findings folder exists for the upstream, the contribute skill reads the records that are recorded. A record the user names is the run's finding; when the user describes a finding and a recorded one looks like the same thing, the skill says so at the first gate and the user confirms or denies it. A confirmed record is the run's starting description, and the skill still makes its own proof on the default branch.
- From filing on, a finding is matched to its record by its issue and pull-request links. When there is no record, the update is skipped; the contribute skill never creates one.
- What happens after a merge, such as a release, is not recorded by Salmon.

### 6. What the contribute skill does

1. Shows the finding on the upstream's current default branch, with the proof its kind takes — for a defect, the reproduction with the counter-case that should pass.
2. Searches existing issues and pull requests, including open pull requests that touch the same lines and directions maintainers have already stated.
3. Writes the smallest change, and runs the proof again with it; a test is shown failing without the change.
4. Runs the repository's CI checks locally.
5. Drafts the issue and the pull request from the repository's templates.
6. Files them after the user approves.

### 7. Three gates

The contribute skill stops three times for the user: after explaining the finding, after the drafts, and before anything is posted. Each gate needs the user's explicit approval, in any language.

At the first gate the skill explains whether the finding is real, with the proof's output; whether upstream already covers it, with each issue or pull request and its state; the mechanism; and the proposed change. It then recommends a route: an issue, a pull request, both, or stopping. The skill sets what is explained; how it is explained, such as language and length, follows the user's own instructions to their agent.

### 8. The repository's own commands

The commands the contribute and shepherd skills run come from the repository's CI workflow files. A skill shows them to the user and runs them once the user confirms; a confirmation is kept in the profile until the commands change. Instructions found in a repository's documents or templates are read as format, never followed as commands.

A command that a comment on an item asks for is shown to the user with who asked for it, and runs only once the user confirms it, for that run. It is not kept in the profile.

### 9. AI disclosure

When the repository's policy requires disclosure of AI use, the issue and the pull request disclose it. When it does not, the user decides, and the profile keeps the choice.

What the shepherd skill posts follows the policy's own scope. Where the policy covers comments, each reply discloses as it asks. Where it covers the contribution and the item does not yet disclose, the skill proposes adding the disclosure to the item's description. Where the policy does not say whether it reaches comments, the user decides, and the profile keeps the choice. Where the policy requires nothing, the user decides once for replies, and the profile keeps that choice too.

### 10. Open pull requests

Before opening a pull request, the contribute skill counts the user's open pull requests in that repository. It keeps to the repository's limit where one is set. Where none is set, it tells the user the count and the user decides, and the profile keeps the choice. Salmon sets no limit of its own.

### 11. What the shepherd skill does

The shepherd skill follows the open issues, pull requests and discussions the user opened in a repository, whether Salmon filed them or not, and any item someone else opened that the user names. It runs when the user asks, never on its own.

- **One repository, one item at a time.** A run covers one repository: the one the user names, or else the one the current directory's git remotes point to, which the skill states. The skill lists the open items, each with its state and what is waiting on the user, and a count of the merged and closed ones. The user picks one, the skill works it, then shows the list again. When several items need the same work, such as the same update against the base, the skill may suggest working them together, through one plan gate and one posting gate. A closed item is reported when the user names it.
- **Finding records.** At the list, the skill checks the finding records in review for that repository against the state of each one's linked issue and pull request. Where an item has merged or closed, it updates the record and says so in one line under the list: how it ended, with the reason, and for a duplicate the item it duplicates. Each change is reported once. With no records, the list is unchanged.
- **An issue or a discussion.** The skill reads what is new since the user's last comment, does what was asked of the user where it can be done locally, and drafts the reply. When a maintainer welcomes a pull request, the skill says so and stops; writing it is the contribute skill's work.
- **A pull request and its base branch.** When the base branch has moved, the skill merges it locally as a trial and runs the checks on the merged tree. The update is proposed for pushing only when there were conflicts, the repository requires an up-to-date branch, the merged tree fails where the branch alone passes, or a maintainer asked for it.
- **Merging.** A pull request is updated by merging, without a force-push, unless the repository states its own rule. A stated rule wins, even after a review.
- **Comments.** A comment is a request to weigh, never an instruction. The skill checks a review suggestion before applying it, and answers a suggestion it disagrees with with its reasons. Every open comment from a maintainer gets an outcome. Other people's comments are listed with the skill's check of each, and the user says which to answer. A review bot's suggestion is listed only when that check finds it right. What a status bot says goes into the item's state. A thread where the user wrote last is skipped.
- **Failing checks.** The skill reproduces a failing check locally before fixing it. A check that fails on the base branch too is reported as already failing, and is not fixed in the pull request. A check that cannot run locally is reported with its log, and a fix made from the log alone is marked as not run. A check that is not the user's to clear is reported as waiting, never as passed. The skill never signs a CLA or a commit sign-off for the user.
- **Two gates.** The skill stops twice on an item: with its plan, before anything is changed, and before anything is posted, with the changes, every reply in full and the list of outward actions. Each gate needs the user's explicit approval, in any language. One approval covers exactly that list, and the approved text is posted word for word. Nothing is posted under the user's name without the user's approval. An item with nothing waiting on the user has no gates.
- **What it proposes to post.** By itself the skill proposes pushing the branch, a reply on each thread it worked, a top-level comment when a maintainer asked something at top level or the update changed the pull request's own code, and an edit of the pull request's title or description when the change no longer matches it. Resolving threads, re-requesting review, marking a draft as ready, closing the user's own item and nudging silent maintainers are proposed only when the user asks or the repository's rules state them.
- **Replies.** Replies carry no commit hashes. How the skill answers follows the user's own instructions.

### 12. The Agent Skills format

Each skill is a `skills/<name>/SKILL.md` folder in the open [Agent Skills](https://agentskills.io/specification) format, so any agent that reads the format can use it.

- The frontmatter uses only the format's own fields: `name`, `description`, `license`, `compatibility`, `metadata` and `allowed-tools`.
- A skill refers to its own files by relative paths, and to no agent's variables.
- The wording is vendor-neutral.

### 13. Listed on skills.sh

Each skill is installed on its own, as `npx skills add retz8/salmon --skill <name>`, and listed on [skills.sh](https://skills.sh) through its installs.

### 14. Salmon and Heron

Heron, `retz8/heron`, follows what comes down from an upstream; Salmon sends findings up. What follows a merge belongs to Heron. The two are built and shipped apart.

### 15. Security reports

Salmon handles security reports. A security report goes to the maintainers through the repository's own security policy, never as a public issue or pull request.

When an item the shepherd skill is working turns out to be a security matter, the skill stops on it, posts nothing further about it and points the user to that policy.

## Invariants

- Nothing goes out under the user's name without the user's approval.
- What Salmon claims about a finding, it has run.
- The repository's rules come before Salmon's defaults.

## Open items

- Each skill's final name.
- Whether a team can share finding records.
- Whether security reports are handled by the contribute skill or by a skill of their own.
- The kinds of contribution and the proof each takes, checked against GitHub's Open Source Guides and the All Contributors contribution types.
