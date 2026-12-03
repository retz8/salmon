# The finding record

Format version `1`.

A record keeps one finding for one upstream repository: what it is, how it was shown, where it was seen, its status and its links.

## Path

`~/.salmon/<host>/<owner>/<repo>/findings/<date>-<slug>.md` — next to the repository's profile; for GitHub, `~/.salmon/github.com/<owner>/<repo>/findings/`. One file per finding. Nothing is written into the user's project.

### The file's name

- `<date>` is the `recorded` day, `YYYY-MM-DD`, in the machine's local time.
- `<slug>` is three to five words from the title, lowercase, `a`–`z` and `0`–`9` only, joined by `-`. For a title not in Latin letters, the slug is those words in English; the title stays as the user's language has it.
- When the name is taken, the slug takes more words from the title until it differs. No counter is appended.
- The name is fixed once written. Correcting the title changes `title` and leaves the name alone.

## Frontmatter

YAML, in this order:

| Key | Holds | Written |
|---|---|---|
| `format` | `1` | Always |
| `upstream` | `<host>/<owner>/<repo>` | Always |
| `title` | The finding, in one line | Always |
| `kind` | The finding's kind (see "The kind") | Always |
| `status` | `recorded`, `in review`, `merged` or `closed` | Always |
| `recorded` | The day the finding was recorded, `YYYY-MM-DD`; the record's only date | Always |
| `project` | The root of the project the finding was met in, on this machine: its git root, or the working directory when there is no repository; `~` for the home folder | Always |
| `seen_at` | Where it was seen, in three sub-keys: `package`, the package's name; `version`, its installed version; `commit`, the full SHA where the dependency is pinned to a commit | Always, with at least one of `version` or `commit` |
| `security` | `true` when the finding looks like a security vulnerability, else `false` | Always |
| `issue` | The issue's link | When there is one |
| `pull_request` | The pull request's link | When there is one |
| `closed_reason` | One of the seven reasons (see "Closed") | When `status` is `closed` |
| `closed_link` | The other item's link, where the reason has one | When there is one |
| `closed_note` | One line for what the reason cannot hold, such as what the maintainer said when closing, or that the issue is still open while the pull request closed | When there is one |

- A key or a `seen_at` sub-key with nothing to write is left out.
- `seen_at` holds only what the machine already knows. No lookup is made, and no commit is guessed from a version.
- A record follows at most one issue and one pull request. On a host where a pull request goes by another name, the user says which key a link filed by hand goes under.
- A value is quoted where YAML needs it. `version` is always quoted, so that a version such as `1.10` is read as written.

The list of records and the check for a likeness between findings read the frontmatter alone. The body is read when a record is the one being worked.

### The kind

The expected values: `defect`, `feature`, `documentation`, `tests`, `performance`, `refactoring`, `dependency`, `build, CI or tooling`, `compatibility`, `accessibility`, `translation`, `example`, `types`. A kind outside the list is written in plain words. A reader that does not know a value treats the kind as unnamed and names it itself. A security matter is marked by `security`, never by `kind`.

## Body

Markdown. Three level-two headings, always present, in this order, and nothing else — no title heading:

| Heading | Holds |
|---|---|
| The finding | What was expected and what happened instead, in the user's project, in a few sentences |
| Evidence | Each piece of evidence, as its own entry |
| Guess at the cause | The guess, under the line `Not shown — a guess, not evidence.`; or `none` |

### A piece of evidence

A level-three heading of a few words naming what the entry shows, then labelled parts:

- **Marked** — `run` or `described`.
- For `run`: **Command**, the command as run, and **Output**. A command run in a folder other than `project` names that folder first, as a path from `project`: `(in packages/core)`. The command is written whole, as run: never shortened, summarised or stood in for by a description. A script the session wrote and ran is written whole in one more labelled part, **Script**, under the name the command calls it by.
- For `described`: **Described**, what the user said, in the user's words.

An entry is `run` only when its command was run in the session; a command the user ran and pasted the output of is `described`. Something read in a file is `run`, with the command that printed it; when nothing printed it, it is `described`. Output is trimmed, never reworded: long output keeps the lines that show the finding, with a line saying how many were left out. An entry carries no date. No workaround is recorded.

### A second sighting

A second sighting of a recorded finding appends its evidence under Evidence. Each appended entry carries one more labelled part, **Seen**: the day, the project and the version or commit. An entry without **Seen** belongs to the first sighting. The frontmatter keeps describing the first sighting and is not changed: a sighting changes neither the status nor the file's name.

## Skeleton

````
---
format: 1
upstream: <host>/<owner>/<repo>
title: <the finding, in one line>
kind: <kind>
status: <recorded | in review | merged | closed>
recorded: <YYYY-MM-DD>
project: <the project's root, ~ for the home folder>
seen_at:
  package: <the package's name>
  version: "<its installed version>"
  commit: <full SHA>
security: <true | false>
issue: <link>
pull_request: <link>
closed_reason: <one of the seven reasons>
closed_link: <link>
closed_note: <one line>
---

## The finding

<what was expected and what happened instead, in the user's project>

## Evidence

### <what it shows>

- **Marked:** run
- **Command:** (in `<the folder, from project>`, when not `project`) `<the command as run>`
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
````

## Links

A link is the item's own page on the host, with no query, no fragment and no trailing slash. A link the user gives by hand is brought to that form before it is written.

A finding matches a record when its issue link equals the record's `issue`, or its pull request link equals the record's `pull_request`. From filing on, a finding is matched to its record by its links alone.

## Status

| Status | Means |
|---|---|
| `recorded` | Not yet filed |
| `in review` | Filed, with at least one link, and not yet ended |
| `merged` | The pull request in `pull_request` merged |
| `closed` | Ended without a merge, or ended before filing; always with `closed_reason` |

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

The first three are ends before filing; the user can also drop a record in review.

A finding gone from the default branch closes as `upstream already covers it` when an upstream item explains it, such as the merged pull request that removed it, with that item in `closed_link`. `it is not there on the default branch` is for a finding gone with no item that explains it.

### The moves

| Move | When | Writes |
|---|---|---|
| `recorded` → `in review` | The finding is filed; or the user gives a link for something filed by hand | `issue`, `pull_request` or both |
| `recorded` → `closed` | A run that started from the record stops before filing because upstream already covers the finding, or because it is not there on the default branch; or the user drops it | `closed_reason`; `closed_link` when upstream already covers it |
| `in review` → `merged` | The pull request in `pull_request` merged | The status alone |
| `in review` → `closed` | The pull request closed unmerged; or, with no `pull_request`, the issue closed; or the user drops it | `closed_reason`, and `closed_link` and `closed_note` where there is one |

- Merged needs a pull request link. When the user says a finding merged and the record has no `pull_request`, ask for the link and write it with the status.
- Dropping a record in review does nothing to the item on the host.
- A record moves back only on the user's word. A closed record returns to `recorded`, or to `in review` when it has links, and its three `closed_` keys are removed. No skill moves a record back on its own. `merged` is never left.

## Deleting and moving a record

- A record's file is deleted only when the user asks for deletion in so many words. Dropping a finding sets `closed`. No skill deletes a record on its own, whatever its status or age.
- A wrong upstream is a correction: the file moves to the right upstream's `findings/` folder, keeping its name, and `upstream` changes. This is the one case where a record's path changes.
- Only the skill that records findings deletes or moves a record, and only on the user's word. Filing a finding or following a filed one never does.

## Before reading a record

Read a file's `format` key first.

- **`format` is `1`** → use the record.
- **`format` is anything else**, or the file has no frontmatter or no `format` key → read no further and change nothing in it. Leave it out of every list, likeness check and check against the host. Tell the user once per run, in one line: how many records are in a format this skill does not know, and that updating the skill lets it use them.
