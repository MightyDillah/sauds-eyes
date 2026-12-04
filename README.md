# Saud's Eyes

A UI/UX skill for AI agents that stands in for sight. It is plain Markdown, so any agent that reads skills or instruction files can use it.

An agent cannot see a screen or feel what using it is like, and it sounds equally sure whether it knows or is guessing. Left alone, it reads the code, infers what a feature should do, and buries the real problem in a long list of nitpicks. Saud's Eyes replaces that with checks the agent must complete in writing, before building UI and again before presenting it.

## What it makes the agent do

1. **Understand**: state what the feature is for, quoting the user or a doc about that feature (no source means asking first), and what the user lost.
2. **Gather**: see the real screen in every state and transition (or stop and ask), then find references: how established apps in the category solve each job, the app's own reference screen, and ready components in the packages the app already uses, checked in their current docs.
3. **Look**: fill the walk, elements, space and hard-rules tables.
4. **Alerts**: run the slop alert (work that looks done but breaks the pattern or logic) and the bolt alert (changes made only because they were asked for) on every find, looping until a pass turns up nothing new.
5. **Fix and rank**: take fixes from what exists (app patterns, then installed packages, then the category standard, a new build last) and lead with what breaks the purpose.

**Hard rules** on every screen: tappable items contrast in every state, hints differ from typed text, looks match behaviour, content works the way the category's apps work, one shell, and one action, one target.

## Install

Clone into your agent's skills folder. For Claude Code:

```sh
git clone https://github.com/MightyDillah/sauds-eyes.git ~/.claude/skills/sauds-eyes
```

Claude Code loads it on its own for UI work and critiques; type `/sauds-eyes` to load it on demand. Other agents: point them at `SKILL.md`.

## Updating

```sh
git -C ~/.claude/skills/sauds-eyes pull
```

The current version is in [`VERSION`](VERSION); changes are listed in [`CHANGELOG.md`](CHANGELOG.md).
