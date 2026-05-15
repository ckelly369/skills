---
name: check-claude-updates
description: Checks the Claude Code changelog for new releases since the last run and prints a curated digest, filtered for relevance to this project. Use when you want to catch up on what's new in Claude Code.
allowed-tools: Bash, Read, Write, Edit
---

# Check Claude Code Updates

## Step 1 — Read the project context

Read `CLAUDE.md` at the project root. Then run:

```bash
find docs/ -name "*.md" 2>/dev/null | sort
```

Read every file returned, prioritising anything that suggests architecture, infrastructure, CI/CD, testing, or integrations. Skim or skip user-facing content.

Build a mental model before continuing. You need to be able to answer:
- What does this project do and what is its current build phase?
- How is Claude Code being used — autonomous runs, CI, MCP servers, hooks?
- What are the active pain points or upcoming phases where new features could help?
- What is clearly out of scope so you can filter noise?

The quality of the relevance reasoning in Step 3 depends entirely on this step.

## Step 2 — Load state and fetch changelog

Read `.claude/changelog-state.json`:

```json
{ "last_seen_version": "2.0.70", "last_checked": "2025-05-13T08:00:00Z" }
```

If the file does not exist, create it with `last_seen_version: null` and today's date.

Fetch the changelog:

```bash
curl -fsSL "https://raw.githubusercontent.com/anthropics/claude-code/refs/heads/main/CHANGELOG.md"
```

Each release is a heading like `## 2.0.71` followed by bullet points. Extract all version sections and identify every version newer than `last_seen_version` using semantic version comparison — not string comparison.

- If `last_seen_version` is null, take the 5 most recent versions only.
- If there are no new versions, print `No new Claude Code updates since [version].` and exit without updating state.

## Step 3 — Evaluate for relevance

For each new changelog item, categorise against your project model from Step 1:

- 🔴 **High** — directly applicable right now, or addresses a known pain point or upcoming phase
- 🟡 **Medium** — potentially useful, worth knowing about
- ⚪ **Low** — discard silently

For every High or Medium item write one sentence of reasoning grounded in something specific from the project. Never write vague statements like "could be useful for automation" — reference actual patterns, tools, or phases you found in Step 1.

## Step 4 — Print the digest

```
🤖 Claude Code Update Digest — [date]
[N] new version(s) since [last_seen_version]: [versions]

🔴 HIGH RELEVANCE
━━━━━━━━━━━━━━━━━━━━━━━
[version] · [feature name]
[One sentence: what it does.]
Why it matters: [One sentence grounded in this project specifically.]

[repeat per item]

🟡 WORTH KNOWING
━━━━━━━━━━━━━━━━━━━━━━━
· [version] · [feature] — [brief description]

[repeat per item]

📋 https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
```

Keep total output under 1,500 characters. If there are many medium items, list them briefly without individual explanations.

## Step 5 — Update state

Update `.claude/changelog-state.json` with the highest new version and current timestamp. Commit:

```bash
git add .claude/changelog-state.json
git commit -m "chore: update Claude Code changelog state to [version]"
```

If the commit fails, print a warning — the digest has already been printed.
