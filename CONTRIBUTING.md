# Contributing to Salmon

Salmon is four agent skills, written in Markdown. There is nothing to build.

## Before you open a pull request

- **A change to what a skill does** starts with an issue. [`SPEC.md`](SPEC.md) is the design authority: the behaviour is decided there first, then written into the skill.
- **A fix to wording, a broken step or a typo** can go straight to a pull request.
- **A security problem** does not go in an issue or a pull request. See [`SECURITY.md`](SECURITY.md).

## In the pull request

- Say what you ran the skill on and what it did, before and after your change.
- `finding-format.md` and `profile-format.md` are copied into each skill that uses them, and the copies are identical. A change to one goes into every copy.
- Keep the skills vendor-neutral: no model names and no tool names of one assistant.
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/).

## AI-assisted contributions

Welcome. Say in the pull request that an assistant was used, and open it only if you have read the change and can answer for it.

## Replies

Salmon is maintained by one person in spare time. A reply can take a while.

## License

Contributions are made under the [Apache License 2.0](LICENSE).
