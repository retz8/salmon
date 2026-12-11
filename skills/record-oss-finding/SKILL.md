---
name: record-oss-finding
description: Records a finding for an open-source project that is not yet filed — a defect, a feature, documentation, tests, performance and the like — from what the session already holds, lists the recorded findings, and changes a record when the user says so. Works on local files only, for an upstream on any host. Use when the user asks to record, note, list or update a finding for an upstream project; also offer it once, in one line, when the session shows a defect in a dependency, or the user works around one or says something is upstream's fault.
license: Apache-2.0
compatibility: Needs only the local file system; makes no network call. Supports upstreams on any host.
---

# Record a finding for upstream

Three things: recording a finding, the list, and a change to a record. Every record is read and written per `finding-format.md`.

## Rules

- Write only under `~/.salmon/`. Never write into the user's project.
- No network: no upstream checkout, no search of upstream, no check of a linked item on its host.
- Record only what the session holds. The record claims what was seen in the user's project, not that it holds on the upstream's default branch.
- Delete or move a record only on the user's word.
- Speak to the user in the user's language, with no record keys or status codes.
- **Security.** A finding that looks like a security vulnerability is recorded with `security: true`. The security warning: it looks like a vulnerability, must not be filed in public, and goes through the upstream's security policy; the skill `report-oss-vulnerability` prepares the private report.

## References

- [`references/finding-format.md`](references/finding-format.md) — the finding record. Every read and write.

## The offer

Reached when the session shows a defect in a dependency, or the user works around one or says something is upstream's fault, without asking to record it: offer to record it, in one line. Record only on yes. Do not offer again for the same finding.

## Recording

Before writing, ask only for an upstream that cannot be settled, a version or commit the machine does not know, and a likeness to an existing record.

1. **Upstream.** The one the user names. Otherwise from the machine: the installed package's own metadata, a submodule's or vendored clone's remote (`git -C <dir> remote -v`), or the current directory's remotes when the finding is in the user's own repository. Nothing, or more than one candidate → ask. Still not settled → say so and stop; nothing is recorded.
2. **Where it was seen.** `seen_at`, from what the machine holds: the package's installed version from its metadata or the lock file; the commit a dependency is pinned to, from the lock file, or for a submodule or a clone `git -C <dir> rev-parse HEAD`; in the user's own repository, its `HEAD`. None → ask the user once; write the answer as given, under `version` or `commit` by what it is. The user does not know → no `seen_at`.
3. **Records already there.** Read the frontmatter of the upstream's records, per "Before reading a record". One looks like the same finding:
   - recorded, in review, waiting on a security contact or handed over → the user chooses: add this sighting to it, per "A second sighting", record it as new, or leave it;
   - merged or closed → say how it ended, with its links and reason; the user chooses: record it as new, or leave it.
4. **Write** the record, `status: recorded`. The title, the kind and the package come from the session, not asked. `project` is `git rev-parse --show-toplevel`, or the working directory outside a repository. Each piece of evidence is marked `run` or `described`; the guess, the user's or the session's, goes under its line, or `none`.
5. **Report:** the path; the upstream taken, and from where; the title and the kind; each piece of evidence, as run in the session or described by the user; the guess; a version or commit the user gave, said as the user's, or that it is not known. With `security: true`, the security warning, per Rules. The upstream's `findings/` folder new in this run → one line: findings for this upstream are kept there, outside the user's project.

The user corrects anything by saying so; see "A change".

## The list

The upstream the user names, or else every upstream under `~/.salmon/` with a `findings/` folder. Frontmatter only, per "Before reading a record".

1. A table per upstream, headed `<owner>/<repo>`, with the host when it is not `github.com`. One row per record that is not merged or closed, oldest first:
   - a number, running on across tables;
   - the title, marked as a security matter where `security` is `true`;
   - the status, in plain words: for `waiting on a security contact`, that it waits on one; for `handed over`, the `handed_over` day and either the `answered` day or that the maintainers have not answered yet; with `public_by`, that the security policy or a maintainer put it in public. The channel and the advisory's link are not shown;
   - its age since `recorded`;
   - where it was seen: the package and version, a short commit, or not known.
2. Under each table, one line: how many merged and closed, which the user can still name by their words. Neither → no line. An upstream with no record that is not merged or closed keeps its heading and this line.
3. No records at all → one line saying so, and where they would be kept.

## A change

The user names a record by its words, merged and closed ones included, or by its number in the last list. More than one matches → show them; the user picks.

- **More detail** → into the body; new evidence is appended under Evidence, without **Seen**. A corrected title changes `title` only.
- **A link for something filed by hand** → per "Links", under `issue` or `pull_request`; a recorded record moves to in review. On a record with `security: true` and no `public_by`, say plainly that a finding marked as a security matter was filed in public, that the upstream's security policy is still the route, and that `report-oss-vulnerability` prepares a short private note pointing to the public item.
- **Merged** or **dropped** → per "The moves". Dropped sets `closed_reason: the user dropped it`; a security record can be dropped at any time.
- **Back** → a closed record returns per "The moves". Any other → one line: only a closed record moves back, and a merged one stays merged. A wrong link is replaced by giving the right one.
- **Marked or unmarked as a security matter** → `security` set to `true` or `false`, per "Marking a record". A record waiting on a security contact or handed over stays marked: say its private report is under way or went out, and that a maintainer's word clears it for public, per "A security record".
- **A wrong upstream** → move it, per "Deleting and moving a record".
- **Delete** → only when the user asks for deletion in so many words.

Report each change in one line, with the path.

### A security record

On the user's word, for an upstream on any host, the moves that need nothing prepared, per "A security matter". No record is moved into `waiting on a security contact`, except a closed record that returns to it, per "The moves": a user who asks for a security contact by hand keeps the record `recorded` until the report is sent.

| The user says | The record | An entry under `After the hand-over` |
|---|---|---|
| It was reported privately, by hand | Ask for the day it was sent, where it went, and the link where the channel gave one. `handed over`, per "Sent by hand"; `security: true` in the same write where it was not yet marked | No |
| The maintainers answered | `answered`, the first time | Yes |
| They fixed it | `closed`, `the maintainers fixed it`, with the advisory, release or commit the user gives in `closed_link` | Yes |
| They said it is not a vulnerability, or not a security matter | Ask: drop it, or keep it to file in public. Dropped → `closed`, `the maintainers said it is not a vulnerability`, with what they said in `closed_note`. Kept → as the next row | Yes |
| A maintainer said it may be filed in public | `public_by: a maintainer`, and `public_note` with what the user said they said, per "Cleared for public" | Yes |
| They said it was already reported | `closed`, `the maintainers said it was already reported`, with what they said in `closed_note` | Yes |
| Dropped, or a closed record moved back | Per "The moves" | No |

The first time the user says what the maintainers said, `answered` is written too. An entry is dated today and holds **Told** alone, per "An entry after the hand-over". `public_by: the security policy` is never written.
