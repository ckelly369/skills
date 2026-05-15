# skills

A growing collection of Claude Code skills. Drop any skill into your project's `.claude/skills/` folder to use it in that project, or into `~/.claude/skills/` to use it across all your projects.

---

## Productivity

| Skill | Description |
|---|---|
| [check-claude-updates](skills/productivity/check-claude-updates/SKILL.md) | Checks the Claude Code changelog for new releases and prints a digest filtered for relevance to your project. |

---

## Installation

```bash
mkdir -p .claude/skills/check-claude-updates
curl -o .claude/skills/check-claude-updates/SKILL.md \
  https://raw.githubusercontent.com/ckelly369/skills/main/skills/productivity/check-claude-updates/SKILL.md
```

Then run it inside Claude Code:

```
/check-claude-updates
```

---

## How `check-claude-updates` works

The skill reads your `CLAUDE.md` before looking at the changelog, so the relevance reasoning is grounded in your actual project — your stack, your CI/CD setup, your current build phase — rather than being a generic summary of every release.

A `docs/` folder isn't required, but if you have one the skill will read it too. Architecture docs, ADRs, deployment guides, and integration notes all give it more signal to work with. The more context it has, the more useful the filtering becomes.

The output goes to stdout. You decide what to do with it — read it in the terminal, pipe it to a script, or forward it to wherever your team communicates. Common setups include posting to a Slack or MS Teams channel via an incoming webhook, or running the skill on a schedule in a CI/CD pipeline (GitHub Actions, GitLab CI, or a cron job) so the digest lands automatically each morning without anyone having to think about it.

A `.claude/changelog-state.json` file is maintained automatically to track the last seen version, so the skill never re-reports something you've already seen.

---

## License

MIT
