<p align="center">
  <img src="assets/salmon-brooks-falls.jpg" alt="A salmon in mid-air, leaping up a waterfall" width="720">
</p>

<h1 align="center">Salmon</h1>

<p align="center">
  <strong>Salmon return upstream. So should your open-source fix.</strong>
</p>

<p align="center">
  A pack of agent skills that makes it easy to take a finding to an open-source project — a defect, a feature, documentation, tests, performance or any other change, or a security report — in a form its maintainers will accept.
</p>

## The skills

| Skill | |
|---|---|
| [`contribute-to-oss`](skills/contribute-to-oss/SKILL.md) | Turn a finding into an issue and a pull request: proven, tested, and filed when you approve. |
| [`shepherd-oss-contributions`](skills/shepherd-oss-contributions/SKILL.md) | Keep your open issues and pull requests moving: comments answered, failing checks fixed, the branch kept current. |
| [`record-oss-finding`](skills/record-oss-finding/SKILL.md) | Save a finding you can't file yet, before a workaround buries it. |
| [`report-oss-vulnerability`](skills/report-oss-vulnerability/SKILL.md) | Prove a vulnerability and get the private report ready to send, the way the project's security policy asks. |

## Install

Pick the skills you need. Each one works on its own.

```bash
npx skills add retz8/salmon --skill contribute-to-oss
npx skills add retz8/salmon --skill shepherd-oss-contributions
npx skills add retz8/salmon --skill record-oss-finding
npx skills add retz8/salmon --skill report-oss-vulnerability
```

The [skills CLI](https://github.com/vercel-labs/skills) finds the agents on your machine and asks where to install. Add `-a <agent>` to name one of the [agents it supports](https://github.com/vercel-labs/skills/blob/main/docs/agents.md), or `-g` to install for all your projects instead of the current one.

For an agent the CLI does not know, copy the skill's folder from [`skills/`](skills/) into that agent's skills directory.

## Nothing goes out without you

Maintainers are [buried in unverified, AI-made pull requests](SPEC.md#evidence). Salmon is built not to add to the pile.

- **You approve everything.** Nothing is posted, pushed or sent under your name until you say so.
- **It runs what it claims.** Every claim about a finding comes with the proof's output, run on your machine.
- **The project's rules come first.** Its CONTRIBUTING file, templates, CI checks and AI policy win over Salmon's defaults.

## What it supports

Open-source projects on GitHub. Every skill but `record-oss-finding` needs `git` and the GitHub command-line tool, `gh`, logged in.

## More

- [`SPEC.md`](SPEC.md): the design behind the skills.
- [`CONTRIBUTING.md`](CONTRIBUTING.md): changing a skill.
- [`SECURITY.md`](SECURITY.md): reporting a security problem in Salmon itself.

## License

[Apache License 2.0](LICENSE).

The photograph is ["Jumping Salmon, Brooks Falls, Katmai National Park"](https://www.flickr.com/photos/christoph_straessler/10106410603/) by Christoph Strässler, scaled down, used under [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/). It keeps that licence and is not covered by the repository's.
