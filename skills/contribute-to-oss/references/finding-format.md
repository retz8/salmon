# The finding record

Format version `2`.

A record keeps one finding for one upstream repository: what it is, how it was shown, where it was seen, its status and its links. A record marked as a security matter also keeps where its private report stands.

## Path

`~/.salmon/<host>/<owner>/<repo>/findings/<date>-<slug>.md` — next to the repository's profile; for GitHub, `~/.salmon/github.com/<owner>/<repo>/findings/`. `<owner>` is the repository's whole namespace: on a host that nests namespaces, one folder per level, as in `~/.salmon/gitlab.com/<group>/<subgroup>/<repo>/`; `upstream` takes the same path. One file per finding. Nothing is written into the user's project.

### The file's name

- `<date>` is the `recorded` day, `YYYY-MM-DD`, in the machine's local time.
- `<slug>` is three to five words from the title, lowercase, `a`–`z` and `0`–`9` only, joined by `-`. For a title not in Latin letters, the slug is those words in English; the title stays as the user's language has it.
- When the name is taken, the slug takes more words from the title until it differs. Once the title's words are used up, `-2`, `-3` and on are appended.
- The name is fixed once written. Correcting the title changes `title` and leaves the name alone.

### The files beside a record

A security record can have a folder of its own name beside it: `findings/<date>-<slug>/`, next to `findings/<date>-<slug>.md`. The folder is made only when there is something to keep. It holds:

- `report.md` — the report word for word as it was last handed over, overwritten when the report is handed over again. While the record is `waiting on a security contact`, it holds the draft.
- The patch, as one file.

A record whose report the user sent by hand has no folder.

## Frontmatter

YAML, in this order:

| Key | Holds | Written |
|---|---|---|
| `format` | `2` | Always |
| `upstream` | `<host>/<owner>/<repo>` | Always |
| `title` | The finding, in one line | Always |
| `kind` | The finding's kind (see "The kind") | Always |
| `status` | `recorded`, `in review`, `merged` or `closed`; for a security matter also `waiting on a security contact` or `handed over` | Always |
| `recorded` | The day the finding was recorded, `YYYY-MM-DD` | Always |
| `project` | The root of the project the finding was met in, on this machine: its git root, or the working directory when there is no repository; `~` when it is the home folder itself, any other path written whole | Always |
| `seen_at` | Where it was seen, in three sub-keys: `package`, the package's name; `version`, its installed version; `commit`, the full SHA where the dependency is pinned to a commit, or of the user's own repository | When known, with at least one of `version` or `commit` |
| `security` | `true` when the finding looks like a security vulnerability, else `false` | Always |
| `issue` | The issue's link | When there is one |
| `pull_request` | The pull request's link | When there is one |
| `contact_request` | The link of the public request for a security contact | When the user gives it |
| `handed_over` | The day the report was first handed over, `YYYY-MM-DD` | At the hand-over |
| `channel` | Where the report goes: one line in plain words, with the address or link in it | At the hand-over |
| `advisory` | The advisory's link, or the report's page on a bounty platform, given by the user after sending | When the channel gives one and the user gives it |
| `answered` | The day the user first said the maintainers replied, `YYYY-MM-DD` | When the user says so |
| `public_by` | `the security policy` or `a maintainer` | When the finding is cleared for public |
| `public_note` | One line: for the policy, the file and the passage's first words; for a maintainer, what the user said the maintainer said, or a comment's link and its first words, read on the item | With `public_by` |
| `closed_reason` | One of the ten reasons (see "Closed") | When `status` is `closed` |
| `closed_link` | The other item's link, where the reason has one | When there is one |
| `closed_note` | One line for what the reason cannot hold, such as what the maintainer said when closing, or that the issue is still open while the pull request closed | When there is one |

- A key or a `seen_at` sub-key with nothing to write is left out.
- `seen_at` holds only what the machine already knows, or what the user gives when it does not. No lookup is made, and no commit is guessed from a version. Where neither knows, `seen_at` is left out, and a reader says where it was seen is not known.
- A record follows at most one issue and one pull request. On a host where a pull request goes by another name, the user says which key a link filed by hand goes under.
- `recorded` is the day of recording; `handed_over` and `answered` are named for what they date.
- A value is quoted where YAML needs it. `version` is always quoted, so that a version such as `1.10` is read as written.

The list of records and the check for a likeness between findings read the frontmatter alone. The body is read when a record is the one being worked.

### The kind

The expected values: `defect`, `feature`, `documentation`, `tests`, `performance`, `refactoring`, `dependency`, `build, CI or tooling`, `compatibility`, `accessibility`, `translation`, `example`, `types`. A kind outside the list is written in plain words. A reader that does not know a value treats the kind as unnamed and names it itself. A security matter is marked by `security`, never by `kind`.

### A record made by the skill that prepares private reports

`project` and `seen_at` are always present.

- `project` keeps its rule: the git root of where the run started, or the working directory.
- Where the session's project holds the dependency, `seen_at` is written as above.
- Where it does not, `seen_at.commit` is the commit of the upstream's default branch that the run's checkout stood at.

## Body

Markdown. Three level-two headings, always present, in this order. A security record takes a fourth, `After the hand-over`, once something follows the hand-over. Nothing else — no title heading:

| Heading | Holds |
|---|---|
| The finding | What was expected and what happened instead, in the user's project or in the upstream's own code, in a few sentences |
| Evidence | Each piece of evidence, as its own entry |
| Guess at the cause | The guess, the user's or the session's, under the line `Not shown — a guess, not evidence.`; with no guess, `none` alone |
| After the hand-over | Each return of the user after the hand-over, as its own entry; in a security record only |

### A piece of evidence

A level-three heading of a few words naming what the entry shows, then labelled parts:

- **Marked** — `run` or `described`.
- For `run`: **Command**, the command as run, and **Output**. For a file the session read without a command, **Read** in place of **Command**: the file's path from `project` and the lines read; **Output** holds those lines. A command run in a folder other than `project` names that folder first, as a path from `project`: `(in packages/core)`. The command is written whole, as run: never shortened, summarised or stood in for by a description. A script the session wrote and ran is written whole in one more labelled part, **Script**, under the name the command calls it by.
- For `described`: **Described**, what the user said, in the user's words.
- For a proof run on the upstream's own code: **Ran on**, the upstream's branch or release tag, and the full commit. An entry without **Ran on** is something seen in the user's project.

An entry is `run` only when its command was run in the session; a command the user ran and pasted the output of is `described`. Something read in a file in the session is `run`, with the command that printed it, or with **Read**. Output is trimmed, never reworded: long output keeps the lines that show the finding, with a line saying how many were left out. An entry carries no date. A proof run again after the hand-over carries **Ran on** like any other proof entry, and takes its day from the `After the hand-over` entry that names it. No workaround is recorded.

### A second sighting

A second sighting of a recorded finding appends its evidence under Evidence. Each appended entry carries one more labelled part, **Seen**: the day, the project and the version or commit. An entry without **Seen** belongs to the first sighting. The frontmatter keeps describing the first sighting and is not changed: a sighting changes neither the status nor the file's name.

### An entry after the hand-over

Each time the user returns after the hand-over, one entry: a level-three heading, the day, `YYYY-MM-DD`, then two labelled parts:

- **Told** — what the user said the maintainers answered, in the user's words.
- **Handed over** — what the skill prepared in return: a reply's text in full; or that `report.md` or the patch was changed; or the name of the evidence entry added.

**Handed over** is left out when nothing was prepared. A reminder after no answer is an entry too. The section holds what the skill was told, never what it read from the channel.

## Skeleton

````
---
format: 2
upstream: <host>/<owner>/<repo>
title: <the finding, in one line>
kind: <kind>
status: <recorded | in review | merged | closed | waiting on a security contact | handed over>
recorded: <YYYY-MM-DD>
project: <the project's root, whole; ~ when it is the home folder itself>
seen_at:
  package: <the package's name>
  version: "<its installed version>"
  commit: <full SHA>
security: <true | false>
issue: <link>
pull_request: <link>
contact_request: <link>
handed_over: <YYYY-MM-DD>
channel: <where the report goes, with the address or link>
advisory: <link>
answered: <YYYY-MM-DD>
public_by: <the security policy | a maintainer>
public_note: <one line>
closed_reason: <one of the ten reasons>
closed_link: <link>
closed_note: <one line>
---

## The finding

<what was expected and what happened instead, in the user's project or in the upstream's own code>

## Evidence

### <what it shows>

- **Marked:** run
- **Ran on:** <the upstream's branch or release tag>, <full commit>, for a proof run on the upstream's own code
- **Command:** (in `<the folder, from project>`, when not `project`) `<the command as run>`
- **Read:** `<the file, from project>`, lines <first>–<last>, in place of **Command** for a file read without one
- **Script:** `<its name>`, when the session wrote it

  ```
  <the script, whole>
  ```

- **Output:**

  ```
  <the output, trimmed>
  ```

### <what it shows>

- **Marked:** described
- **Described:** <what the user said, in the user's words>

### <what it shows, from a later sighting>

- **Seen:** <YYYY-MM-DD>, <the project>, <the version or commit>
- **Marked:** <run | described>
- …

## Guess at the cause

Not shown — a guess, not evidence.

<the guess>

## After the hand-over

### <YYYY-MM-DD>

- **Told:** <what the user said the maintainers answered, in the user's words>
- **Handed over:** <the reply's text in full; or that report.md or the patch was changed; or the name of the evidence entry added>, when something was prepared
````

## Links

A link is the item's own page on the host, with no query, no fragment and no trailing slash. A link the user gives by hand is brought to that form before it is written.

A skill that checks a filed item on its host matches the item to a record when its issue link equals the record's `issue`, or its pull request link equals the record's `pull_request`: from filing on, by the links alone. Recording a new finding looks for a likeness instead, by the frontmatter.

## Status

| Status | Means |
|---|---|
| `recorded` | Not yet filed; for a security matter, no report handed over yet |
| `in review` | Filed, with at least one link, and not yet ended |
| `merged` | The pull request in `pull_request` merged |
| `waiting on a security contact` | The public request for a security contact is with the user to post, and the run is paused |
| `handed over` | The report was handed to the user to send |
| `closed` | Ended without a merge, ended before filing, or a private report ended; always with `closed_reason` |

### Which link sets the status

When a record has a `pull_request`, only the pull request's state sets the status, and the issue's state is written in `closed_note` when the record closes. The issue sets the status only when there is no `pull_request`.

### Closed

`closed_reason` is one of these, written as here:

| `closed_reason` | `closed_link` |
|---|---|
| `upstream already covers it` | The item that covers the finding |
| `it is not there on the default branch` | — |
| `the user dropped it` | — |
| `the pull request was closed without merging` | — |
| `the issue was closed as a duplicate` | The item the issue duplicates |
| `the issue was closed as not planned` | — |
| `the issue was closed as completed` | The pull request that closed the issue, where the host shows one |
| `the maintainers fixed it` | The advisory, release or commit, where the user gives one |
| `the maintainers said it is not a vulnerability` | — |
| `the maintainers said it was already reported` | — |

The first three are ends before filing; the user can also drop a record in review. `the user dropped it` applies to a security record at any time. The last three are set after the hand-over, on the user's word, and what the maintainers said goes in `closed_note`.

A finding gone from the default branch closes as `upstream already covers it` when an upstream item explains it, such as the merged pull request that removed it, with that item in `closed_link`. `it is not there on the default branch` is for a finding gone with no item that explains it.

Before the hand-over, a published advisory or a fixed release that covers a security matter closes the record as `upstream already covers it`, with the advisory or the release in `closed_link`.

### The moves

| Move | When | Writes |
|---|---|---|
| `recorded` → `in review` | The finding is filed; or the user gives a link for something filed by hand | `issue`, `pull_request` or both |
| `recorded` → `closed` | A run that started from the record stops before filing because upstream already covers the finding, or because it is not there on the default branch; or the user drops it | `closed_reason`; `closed_link` when upstream already covers it |
| `in review` → `merged` | The pull request in `pull_request` merged | The status alone |
| `in review` → `closed` | The pull request closed unmerged; or, with no `pull_request`, the issue closed; or the user drops it | `closed_reason`, and `closed_link` and `closed_note` where there is one |

- Merged needs a pull request link. When the user says a finding merged and the record has no `pull_request`, ask for the link and write it with the status.
- Dropping a record in review does nothing to the item on the host.

A closed record returns, on the user's word, to the status its keys point to, and its three `closed_` keys are removed:

| The closed record has | It returns to |
|---|---|
| `public_by` | `in review` when it has links, else `recorded` |
| No `public_by`, and `handed_over` | `handed over`, even when it has links |
| Neither, and `contact_request` | `waiting on a security contact` |
| None of the three | `in review` when it has links, else `recorded` |

Only the user's word moves a record back; no skill does it on its own. `merged` is never left.

## A security matter

### Marking a record

Any skill sets `security: true` when it reads a recorded finding as a vulnerability, and changes nothing else in the record. `security` goes from `true` back to `false` only on the user's word, never by a skill on its own.

A skill that files findings in public stops on a record with `security: true` unless the record has `public_by`.

### Its statuses

A record marked as a security matter is `recorded`, `waiting on a security contact`, `handed over` or `closed`; or `in review`, when it was filed before it became one, until the hand-over, or once cleared for public with links.

- **Waiting on a security contact.** The record turns `waiting on a security contact` when the skill hands the request for a security contact to the user. `contact_request` is written, as every link is, when the user gives the request's link; it is not `issue`. The record holds no day for the wait. When the contact arrives and the report is handed over, `contact_request` stays and `channel` takes the contact.
- **Handed over.** The record turns `handed over`, and `handed_over` and `channel` are written, when the skill first shows the finished report. Later hand-overs for the same record, such as a reply to a question or a changed patch, do not move the day.
- **Answered.** That the maintainers answered is not a status. The record stays `handed over` until it ends, and `answered` is written, with no change of status, the first time the user says the maintainers replied. A report handed over and not yet answered is a record that is `handed over` with no `answered` key.
- **Sent by hand.** On the user's word that a recorded security matter was reported privately without the skill that prepares private reports, the record turns `handed over`: `handed_over` is the day the user says it was sent, `channel` is what the user says, and `advisory` is written where the user gives one.

### A record in review that becomes a security matter

Until the hand-over, the record stays `in review` with `security: true`, and its public item still sets it `merged` or `closed`. At the hand-over of the private note, `status` becomes `handed over`, and `issue` and `pull_request` are kept as they are. It ends on the user's word like any handed-over report; when the public pull request is what fixed it, it closes as `the maintainers fixed it`, with the pull request in `closed_link`.

`status` follows the leg that is live. From `waiting on a security contact` or `handed over` on, a public item's state on the host never moves a record; only the user's word does.

### Cleared for public

When the security policy's own text or a maintainer puts the finding in public, the record stays one file. `security` stays `true`, `status` returns to `in review` when the record has links, else `recorded`, and the hand-over keys and the files beside the record stay as they are. `public_by` and `public_note` are written together, and removed only on the user's word. A `recorded` record cleared before any hand-over stays `recorded` and takes `public_by` and `public_note`.

### The moves of a security record

| Move | When | Writes |
|---|---|---|
| `recorded` → `waiting on a security contact` | The request for a security contact is handed to the user | `contact_request`, when the user gives the link |
| `recorded`, `waiting on a security contact` or `in review` → `handed over` | The report or the private note is first handed over; or the user says a report was sent by hand | `handed_over`, `channel`; `advisory` when the user gives it |
| `waiting on a security contact` or `handed over` → `in review` when the record has links, else `recorded` | The security policy's text or a maintainer puts the finding in public | `public_by`, `public_note` |
| `recorded`, `waiting on a security contact` or `handed over` → `closed` | Upstream already covers it; the user drops it; or, after the hand-over, the user says how the maintainers ended it | `closed_reason`, and `closed_link` and `closed_note` where there is one |

## Deleting and moving a record

- A record's file is deleted only when the user asks for deletion in so many words. Dropping a finding sets `closed`. No skill deletes a record on its own, whatever its status or age.
- A wrong upstream is a correction: the file moves to the right upstream's `findings/` folder, keeping its name, and `upstream` changes. This is the one case where a record's path changes.
- The folder beside a record moves with it when a wrong upstream is corrected, and is deleted with it when the user asks for deletion.
- Only the skill that records findings deletes or moves a record, and only on the user's word. Filing a finding or following a filed one never does.

## Before reading a record

Read a file's `format` key first.

- **`format` is `1` or `2`** → use the record. A record with `format: 1` is used as it is.
- **`format` is anything else**, or the file has no frontmatter or no `format` key → read no further and change nothing in it. Leave it out of every list, likeness check and check against the host. Tell the user once per run, in one line: how many records are in a format this skill does not know, and that updating the skill lets it use them.

A new record is written with `format: 2`. A skill that writes anything to a record with `format: 1` sets `format: 2` in the same write, and changes nothing else for the version's sake. Reading alone never changes a file.
