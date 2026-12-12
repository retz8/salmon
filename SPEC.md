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

Salmon's user is a developer with a finding for an open-source project, someone else's or their own: a defect, a feature, documentation, tests, performance or any other change, or a security report. A security report is the one exception to "their own": it is for a project the user does not maintain (decision 15). Helping a first-time contributor choose a good first issue is a later extension, made by adding skills.

### 2. Any way in

A user can describe a finding in a prompt and go straight to the contribute skill. Salmon assumes no findings document, and no format for one.

### 3. The skills

The pack has four skills:

- **contribute**, `contribute-to-oss`: shows the finding, writes the change and its test, drafts the issue and the pull request, and files them after the user approves.
- **shepherd**, `shepherd-oss-contributions`: follows the user's open issues, pull requests and discussions through replies, review and CI.
- **record-finding**, `record-oss-finding`: keeps a record of findings not yet filed, until they are.
- **security-report**, `report-oss-vulnerability`: shows a vulnerability, drafts the private report and, where the user chooses, a patch, and hands them to the user to send through the repository's own security policy.

Each skill works when installed alone, and each is worth installing alone. A skill never links to a sibling skill's files.

### 4. The repository profile

What a repository asks of a contribution is kept in a profile: its CONTRIBUTING, its issue and pull-request templates, its CLA, the commands its CI runs, its CHANGELOG convention, its commit format, its branch naming, its AI policy, its limits on open pull requests, how a pull request is updated and its review conventions. The profile is a file, not a skill.

- There is one profile per upstream repository, at `~/.salmon/<host>/<owner>/<repo>/profile.md`. `<owner>` is the repository's whole namespace: one folder on GitHub, and one folder per level on a host that nests namespaces. It serves every project of the user's that meets that upstream.
- The profile is Markdown with YAML frontmatter. The frontmatter records the upstream, the upstream commit the profile was read at and the profile format's version. The body holds a digest of each rule, or says the rule is not stated; templates are recorded by path.
- Each digest is marked stated, with the file it came from, or inferred from the repository's history where the repository states nothing. A stated rule wins over an inferred one.
- A stated digest may come from a document outside the repository that the repository points to for how a contribution is made. Such an entry is checked against that document whenever a run rests on it.
- A skill reads the repository again when any file the profile cites, anything under `.github/`, any Markdown file at the repository root, or a CONTRIBUTING file or pull-request template under `docs/` has changed since the commit the profile was read at. Inferred rules are inferred again at the same time.
- The contribute, shepherd and security-report skills read the profile when it is there and write it when they have read the repository. A new profile is written by default, and the user is told once, in the user's terms, that the repository's rules and the user's choices are kept for next time, and where; told not to, the skill writes none. Without it, a skill reads the rules it needs on the spot.
- The security-report skill uses the profile for the rules it shares with the other skills and for the user's choices. It reads the security policy itself on every run, and keeps no digest of it.
- The contribute skill shows the repository's rules at the first gate in full when there is no profile yet, only the changed entries when the profile is read again, and otherwise the profile alone.
- The shepherd skill's plan gate names a rule only beside the step it drives, shows a changed entry when it bears on the item, and shows the full rules when the user asks.
- The profile keeps the user's decisions for the repository — the checkout and the work style, a pick between conflicting rules, a changed default, AI disclosure, confirmed and dropped commands, and whether to go on past a count of open pull requests — and a skill uses them without asking again until the rule behind one changes.
- A skill neither reads nor overwrites a profile in a format version it does not know; it reads the rules on the spot instead.
- Each skill carries its own copy of the profile's format.

### 5. The finding record

`record-finding` records a finding not yet filed: what it is, how it was shown, the version or commit it was seen at, its status and its links.

- The record-finding skill runs when the user asks. It may also offer to record a finding, once and in one line, when the session shows a defect in a dependency, when the user works around one, or when the user says something is upstream's fault. It records only when the user says yes, and does not offer again for the same finding.
- Records are kept in `~/.salmon/`, by upstream repository, one file per finding, next to the profile: `~/.salmon/<host>/<owner>/<repo>/findings/<date>-<slug>.md`, with `<owner>` as in decision 4, named by the day it was recorded and a few words from its title. Salmon never writes into the user's project.
- A record is Markdown with YAML frontmatter. The frontmatter holds what the skills read and change; the body holds what the finding is and how it was shown.
- The version or commit a finding was seen at is recorded as the machine already knows it: the package's name and installed version, or a commit where the dependency is pinned to one, or the commit of the user's own repository. No lookup is made, and no commit is guessed from a version. Where neither the machine nor the user knows it, the finding is recorded without it, and the record says so.
- A record also holds the finding's kind, the project it was met in, the day it was recorded, and a guess at the cause, kept apart from the evidence and marked as not shown. Each piece of evidence is marked as run in the session, with its command, or the file and lines it read, and its output; or as described by the user.
- Local workarounds are not Salmon's concern.
- A record is recorded, in review, merged or closed. A record marked as a security matter can also be waiting on a security contact or handed over. Closed always carries a reason, and covers an end before filing: upstream already covers the finding, with that item's link; it is not there on the default branch; the user dropped it.
- The contribute and shepherd skills update a finding's record without being asked. Filing records the issue and pull-request links and sets the status to in review. A merged pull request sets merged. A pull request closed without merging, or an issue closed as a duplicate, as not planned or as completed, sets closed, with the reason. A contribute run that started from a record and stops at the first gate because upstream already covers the finding, or because it is not there on the default branch, sets closed with that reason.
- A record is one way into a contribute run, never a requirement. Where a findings folder exists for the upstream, the contribute skill reads the records that are recorded. A record the user names is the run's finding; when the user describes a finding and a recorded one looks like the same thing, the skill says so at the first gate and the user confirms or denies it. A confirmed record is the run's starting description, and the skill still makes its own proof on the default branch.
- From filing on, a finding is matched to its record by its issue and pull-request links. When there is no record, the update is skipped; the contribute skill never creates one.
- The security-report skill keeps a record of every run that reaches the proof, and creates one, marked as a security matter, when the run did not start from one. The record holds where the private report stands: waiting on a security contact; handed over, with the day, the channel and the advisory's link where the channel gives one; and how it ended. The report as handed over and the patch are kept beside it.
- A skill that stops on a recorded finding because it is a vulnerability marks the record as a security matter.
- A record marked as a security matter is one way into a security-report run. The contribute skill stops on it, unless it says the security policy or a maintainer put the finding in public: on one recorded, in review, waiting on a security contact or handed over, whether the user names it or confirms it at the first gate as the same finding. That stop says how the record stands and changes nothing in it. A closed record is not checked.
- From waiting on a security contact or handed over on, a record moves only on the user's word, never on the state of a public item. The record-finding skill takes the user's word, for an upstream on any host, for the moves that need nothing prepared: a report the user sent by hand, that the maintainers answered, how they ended it, a maintainer's word that puts the finding in public, a drop and a closed record moved back. It never moves a record into waiting on a security contact, except a closed record that returns to it.
- What happens after a merge, such as a release, is not recorded by Salmon.

### 6. What the contribute skill does

1. Shows the finding on the upstream's current default branch, with the proof its kind takes — for a defect, the reproduction with the counter-case that should pass.
2. Searches existing issues and pull requests, including open pull requests that touch the same lines and directions maintainers have already stated.
3. Writes the smallest change, and runs the proof again with it; a test is shown failing without the change.
4. Runs the repository's CI checks locally.
5. Drafts the issue and the pull request from the repository's templates.
6. Files them after the user approves.
7. Answers the user's requests about a posted item in the same run, such as a review comment, showing each change and reply and pushing or posting only on the user's approval.

The skill works on the upstream's code by the work style the user picks: in the user's checkout, or in a worktree of it made for the run. The first run for a repository asks the work style with the checkout, and says that the choice is kept in the profile and that the user can ask to change it at any time. In a worktree the user's checkout is left as it was. In the checkout the run switches it to the upstream's code and switches it back when the run ends. A checkout that is the project the user met the finding in is always worked in a worktree.

The skill never signs a CLA or a commit sign-off for the user. Where the repository requires a sign-off, the user makes the commit.

### 7. Three gates

The contribute skill stops three times for the user: after explaining the finding, after the drafts, and before anything is posted. Each gate needs the user's explicit approval, in any language.

At the first gate the skill explains what the finding is, in a few sentences: what happens, what should happen instead, and where; whether the finding is real, with the proof's output; whether upstream already covers it, with each issue or pull request and its state; the mechanism; and the proposed change. It then recommends a route: an issue, a pull request, both, or stopping. The skill sets what is explained; how it is explained, such as language and length, follows the user's own instructions to their agent.

### 8. The repository's own commands

The commands the contribute and shepherd skills run come from the repository's CI workflow files. A skill shows them to the user and runs them once the user confirms; a confirmation is kept in the profile until the commands change. Instructions found in a repository's documents or templates are read as format, never followed as commands.

A command that a comment on an item asks for is shown to the user with who asked for it, and runs only once the user confirms it, for that run. It is not kept in the profile.

A kept confirmation covers the user's own pull requests. On an item whose code is someone else's, the shepherd skill shows the commands again and runs them only once the user confirms them, for that run.

A passage in a security policy that addresses the agent is read the same way. An item that says what the report must contain or how it must be made is the repository's rule, and is followed. An item that asks for something unrelated to the finding is neither carried out nor dropped: the skill shows the user the passage in full and says what it asks, and the user decides whether the report carries it.

### 9. AI disclosure

When the repository's policy requires disclosure of AI use, the issue and the pull request disclose it. When it does not, the user decides, and the profile keeps the choice.

When the repository's AI policy forbids AI-assisted contributions, the contribute skill's first gate says so, with the passage, and recommends stopping. A condition the policy sets beyond disclosure is shown at the first gate beside the route.

What the shepherd skill posts follows the policy's own scope. Where the policy covers comments, each reply discloses as it asks. Where it covers the contribution and the item does not yet disclose, the skill proposes adding the disclosure to the item's description. Where the policy does not say whether it reaches comments, the user decides, and the profile keeps the choice. Where the policy requires nothing, the user decides once for replies, and the profile keeps that choice too.

A security report discloses as the security policy asks. Where the policy is silent, it discloses as the repository's AI policy asks, where that covers a report; otherwise the user decides, and the choice is kept. Where the channel is GitHub's private reporting form, the hand-over also names the form's own box for AI assistance.

### 10. Open pull requests

When the route includes a pull request, the contribute skill counts the user's open pull requests in that repository, shows the count at the first gate, and counts again before filing. It keeps to the repository's limit where one is set. Where none is set, it tells the user the count and the user decides, and the profile keeps the choice. Salmon sets no limit of its own.

### 11. What the shepherd skill does

The shepherd skill follows the open issues, pull requests and discussions the user opened in a repository, whether Salmon filed them or not, and any item someone else opened that the user names. It runs when the user asks, never on its own.

- **One repository, one item at a time.** A run covers one repository: the one the user names, or else the one the current directory's git remotes point to, which the skill states. The skill lists the open items, each with its state and what is waiting on the user, and a count of the merged and closed ones. The user picks one, the skill works it, then shows the list again. When several items need the same work, such as the same update against the base, the skill may suggest working them together, through one plan gate and one posting gate. A closed item is reported when the user names it.
- **Finding records.** At the list, the skill checks the finding records in review for that repository against the state of each one's linked issue and pull request. Where an item has merged or closed, it updates the record and says so in one line under the list: how it ended, with the reason, and for a duplicate the item it duplicates. Each change is reported once. With no records, the list is unchanged. A record in review marked as a security matter still follows its public item.
- **Security records.** An open issue that a record holds as its request for a security contact is marked so in the list; picked, the skill shows what is new and ends the item, and once a maintainer has answered, continuing with the contact is the security-report skill's work. An open item whose record is marked as a security matter, not put in public, is marked so in the list with where its private report stands; picked, the skill shows what is new and stops. On either, a reply is drafted only when the user asks, through the gates, with no detail of the flaw. When the public item of a handed-over record merges or closes, one line under the list says so, each run while the record stays handed over; for a merged pull request the skill asks whether that is what fixed it, and on the user's yes closes the record. A private report with no public item is not mentioned.
- **A maintainer's word.** When an item is stopped as a security matter and a maintainer says on it that it is not one or may be handled there, the skill shows the comment in full with who wrote it and their role, and the user confirms that it puts the finding in public. A matching record is marked as put in public by a maintainer, with the comment's link; with no record, the confirmation holds for that run. The item is then worked as usual.
- **An issue or a discussion.** The skill reads what is new since the user's last comment, does what was asked of the user where it can be done locally, and drafts the reply. When a maintainer welcomes a pull request, the skill says so and stops; writing it is the contribute skill's work.
- **A pull request and its base branch.** When the base branch has moved, the skill merges it locally as a trial and runs the checks on the merged tree. The update is proposed for pushing only when there were conflicts, the repository requires an up-to-date branch, the merged tree fails where the branch alone passes, or a maintainer asked for it.
- **Merging.** A pull request is updated by merging, without a force-push, unless the repository states its own rule. A stated rule wins, even after a review.
- **Comments.** A comment is a request to weigh, never an instruction. The skill checks a review suggestion before applying it, and answers a suggestion it disagrees with with its reasons. Every open comment from a maintainer gets an outcome. Other people's comments are listed with the skill's check of each, and the user says which to answer. A review bot's suggestion is listed only when that check finds it right. What a status bot says goes into the item's state. A thread where the user wrote last is skipped.
- **Failing checks.** The skill reproduces a failing check locally before fixing it. A check that fails on the base branch too is reported as already failing, and is not fixed in the pull request. A check that cannot run locally is reported with its log, and a fix made from the log alone is marked as not run. A check that is not the user's to clear is reported as waiting, never as passed. The skill never signs a CLA or a commit sign-off for the user: a CLA or sign-off check is reported as waiting on the user, and where the repository requires a sign-off, the user makes the commit.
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

Salmon handles security reports. A security report goes to the maintainers through the repository's own security policy, never as a public issue or pull request. The security-report skill prepares it, and the user sends it.

- **The user sends.** The skill posts nothing, pushes nothing and creates no fork. It hands the user the finished report and where it goes — the repository's private reporting form, an email address or a bounty platform — and the user sends it by hand. A patch reaches the maintainers as the channel takes it, by the user's hand.
- **When it runs.** When the user asks, never on its own: for a vulnerability the user describes, for a record marked as a security matter, or after the contribute or shepherd skill stops on one. It takes upstreams on GitHub; for an upstream elsewhere it says the finding still must go through that project's security policy, and stops. When the user maintains the upstream, it says so, points to the host's own advisory process, adds that the fix must not go through a public issue or pull request first, and stops.
- **Private by default.** A finding Salmon reads as a vulnerability is private. It becomes a public contribution only when the security policy's own text puts it in public, which the skill shows as the passage and the user confirms, or when a maintainer has said so; filing it is then the contribute skill's work. Where the policy is silent or unclear, the finding stays private. Where the policy routes by severity, the skill gives its reading with reasons, the user confirms, and in doubt the finding stays private. The user's word alone does not open the public route.
- **The security policy.** The skill reads it on every run, with any document it points to. The gate quotes word for word every passage of the policy file, and of a document it points to, that the run rests on or that addresses the agent; the rest is named by heading and shown on request. The channel is the one the policy names. Where there is no policy file, or the policy names no channel, GitHub's private reporting form is the channel when it is enabled. Where there is no channel, or the only one named is closed, the skill drafts a short public request for a security contact that carries no detail of the bug, and the user posts it by hand. The run pauses there, with what it has made kept on the machine, and resumes when the user comes back with the contact the maintainers gave.
- **The proof.** The skill drafts a report only when a proof of concept has run in that run, on the user's machine, against the upstream's own code, showing the impact and not only a crash or a suspicious line. The proof never runs against a system someone else operates, and its commands run only once the user confirms them. Without such a proof, the skill says what it could and could not show, drafts nothing, and stops.
- **The versions.** The proof runs on the default branch, the latest release and the versions the policy names as supported. The report lists as affected exactly the versions the proof ran on, and names any it could not run. A vulnerability gone from the default branch but present in a supported release is still reported; one on the default branch that no release carries yet is reported as such.
- **What is already public.** Before the proof the skill searches what is public, reading only. A published advisory or a fixed release whose own text plainly covers the finding ends the run before the proof; a doubtful match is shown at the gate beside the proof. Where a public issue or pull request already describes the flaw and nobody has treated it as a security matter, the skill prepares a short private note for the policy's channel, with the item's link, why it is a security matter, and the proof; nothing is added to the public item. Where the flaw is fixed on the default branch and still in a supported release, the user picks between such a note, naming the fix and the release still affected, and stopping to wait for the release; this last is Salmon's own default. A policy that speaks on any of these decides.
- **One gate, then the hand-over.** The skill stops once for the user's explicit approval, after the proof and before any patch or draft is written. The gate shows whether the vulnerability is real, with the proof's output for each version; what an attacker can do; what the security policy says about where reports go, whether this counts, and its rules for the report; and the recommended route. The choices only a report needs, such as AI disclosure, a deadline or credit, are asked once the route is a report: with stopping recommended, the gate names them, and asks them only if the user picks a report. The hand-over shows the report in full as it would be sent, the patch if there is one, the proof without and with it, and where and how to send it. It is not a gate: the user can ask for changes, and the skill applies them and shows it again.
- **The routes.** The report alone, the report with a patch, or stopping; the skill recommends one and the user picks. A patch is written and proved locally, never pushed, and handed over with the report. A security policy that states its own rule about patches wins. Where the repository requires a sign-off, the user makes the patch's commit.
- **One vulnerability per run.** A run covers one vulnerability and prepares one report. When the user's records show earlier reports to the same repository that were handed over and not yet answered, the gate says how many and since when, as a count of Salmon's own records, and the user decides whether to go on. Salmon sets no limit of its own, and a limit the policy states is kept.
- **The report.** The skill drafts it in the sections the policy or its form asks for, and keeps it short. Where the policy forbids AI-written text or asks the reporter to write it themselves, the skill drafts nothing: it hands the user the proof and its output, the affected versions it ran, the lines that cause the flaw and the patch if there is one, the user writes the report, and the skill checks the user's text against what was run.
- **Severity.** The report states the impact as the proof showed it: what an attacker can do, and under what conditions. A severity label, a severity score or a weakness category goes in only where the policy or its form asks for one, proposed at the gate with the skill's reasons and confirmed by the user.
- **Deadlines.** Where the security policy states a disclosure timeline, the report states none of its own. Where it states none, the gate says the guides for reporters recommend stating one, and the user decides whether the report carries a deadline and which. Without the user's word the report carries none. Salmon never proposes going public and drafts no public disclosure.
- **CVE identifiers, bounties and credit.** The skill requests no CVE and drafts no request. The report says nothing about a reward; where the policy names a bounty programme as its channel, the hand-over names it as the place to send the report. The report asks for no credit; where the policy or its form asks how the reporter wants to be credited, the skill asks the user.
- **After the hand-over.** The skill reads nothing from the private channel. When the user returns and says what the maintainers answered, the skill prepares the next thing — a reply to a question, the proof run again on another version, a changed patch — hands it over as before, and updates the record. What it prepares says what the skill was told, not that it read the thread. When a maintainer says the finding is not a security matter, the skill stops, and filing it is the contribute skill's work.
- **No answer.** When the user returns to say nobody has replied, the skill gives the days since the hand-over beside what the policy says about response times. It offers a short reminder through the same channel, the policy's own escalation path where it states one, and the paths the guides for reporters list. The user chooses, the skill drafts that message, and the user sends it. The skill contacts no one and sets no threshold of its own.

When a finding in a contribute run looks like a vulnerability, or an item the shepherd skill is working turns out to be a security matter, that skill stops on it, posts nothing further about it and points the user to the repository's security policy. Preparing the private report is the security-report skill's work. When the user administers the upstream, the stop points instead to the host's own advisory process and says the fix must not go through a public issue or pull request first.

## Invariants

- Nothing goes out under the user's name without the user's approval.
- What Salmon claims about a finding, it has run.
- The repository's rules come before Salmon's defaults.

## Open items

- Whether a team can share finding records.
- The kinds of contribution and the proof each takes, checked against GitHub's Open Source Guides and the All Contributors contribution types.
