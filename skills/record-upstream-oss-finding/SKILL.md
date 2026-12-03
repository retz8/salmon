---
name: record-upstream-oss-finding
description: Records a finding for an open-source project that is not yet filed — a defect, a feature, documentation, tests, performance and the like — from what the session already holds, lists the recorded findings, and changes a record when the user says so. Works on local files only, for an upstream on any host. Use when the user asks to record, note, list or update a finding for an upstream project; also offer it once, in one line, when the user works around a defect in a dependency or says something is upstream's fault.
license: Apache-2.0
compatibility: Needs only the local file system; makes no network call. Supports upstreams on any host.
---

# Record a finding for upstream

Three things: recording a finding, the list, and a change to a record. Every record is read and written per `finding-format.md`.

## Rules

- Write only under `~/.salmon/`. Never write into the user's project.
- No network: no upstream checkout, no search of upstream, no check of a linked item on its host.
- Record only what the session holds. The record claims what was seen in the user's project, not that it holds on the upstream's default branch.
- Before writing, ask only for an upstream that cannot be settled, a version or commit the machine does not know, and a likeness to an existing record.
- Delete or move a record only on the user's word.
- Speak to the user in the user's terms.
- **Security.** A finding that looks like a security vulnerability is recorded with `security: true`. Tell the user it looks like a vulnerability, must not be filed in public, and goes through the upstream's security policy.

## References

- [`references/finding-format.md`](references/finding-format.md) — the finding record. Every read and write.

## The offer

Reached when the user works around a defect in a dependency, or says something is upstream's fault, without asking to record it: offer to record it, in one line. Record only on yes. Do not offer again for the same finding, nor for one that already has a record.

## Recording

1. **Upstream.** The one the user names. Otherwise from the machine: the installed package's own metadata, a submodule's or vendored clone's remote (`git -C <dir> remote -v`), or the current directory's remotes when the finding is in the user's own repository. Say which was taken. Nothing, or more than one candidate → ask. Still not settled → say so and stop; nothing is recorded.
2. **Where it was seen.** `seen_at`, from what the machine holds: the package's installed version from its metadata or the lock file, or the commit a submodule or pinned dependency is at (`git -C <dir> rev-parse HEAD`). Neither → ask the user once; write the answer as given, under `version` or `commit` by what it is.
3. **Records already there.** Read the frontmatter of the upstream's records, per "Before reading a record". One looks like the same finding:
   - recorded or in review → the user chooses: add this sighting to it, per "A second sighting", or record it as new;
   - merged or closed → say how it ended, with its links and reason; the user chooses: record it as new, or leave it.
4. **Write** the record, `status: recorded`. `project` is `git rev-parse --show-toplevel`, or the working directory outside a repository. Each piece of evidence is marked `run` or `described`; the guess goes under its line, or `none`.
5. **Report:** the path; the upstream taken; the finding in one line; each piece of evidence and its mark; the guess; a version or commit the user gave, said as the user's. The upstream's `findings/` folder new in this run → one line: findings for this upstream are kept there, outside the user's project.

The user corrects anything by saying so; see "A change".

## The list

The upstream the user names, or else every upstream under `~/.salmon/` with a `findings/` folder. Frontmatter only, per "Before reading a record".

1. A table per upstream, headed `<owner>/<repo>`, with the host when it is not `github.com`. One row per record recorded or in review, oldest first:
   - a number, running on across tables;
   - the title, marked as a security matter where `security` is `true`;
   - the status, in plain words;
   - its age since `recorded`;
   - where it was seen: the package and version, or a short commit.
2. Under each table, one line: how many merged and closed. Neither → no line. An upstream with none recorded or in review keeps its heading and this line.
3. No records at all → one line saying so, and where they would be kept.

## A change

The user names a record by its words or its number in the last list. More than one matches → show them; the user picks.

- **More detail** → into the body; new evidence is appended under Evidence, without **Seen**. A corrected title changes `title` only.
- **A link for something filed by hand** → per "Links", under `issue` or `pull_request`; a recorded record moves to in review.
- **Merged**, **dropped**, or **back** to an earlier status → per "The moves". Dropped sets `closed_reason: the user dropped it`.
- **A wrong upstream** → move it, per "Deleting and moving a record".
- **Delete** → only when the user asks for deletion in so many words.

Report each change in one line, with the path.
