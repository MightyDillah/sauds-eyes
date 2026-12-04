# Saud's Eyes

A UI/UX skill for AI agents that stands in for sight. It is plain Markdown, so any agent that reads skills or instruction files can use it.

An agent cannot see a screen or feel what using it is like, and it sounds equally sure whether it knows or is guessing. Left alone, it reads the code, infers what a feature should do, and buries the real problem in a long list of nitpicks. Saud's Eyes replaces that with checks the agent must complete in writing, before building UI and again before presenting it.

## What it makes the agent do

An agent anchors on the existing screen and patches it. Saud's Eyes gives it a designer's order instead: picture the right screen first, then compare.

1. **Purpose**: what the feature is for, quoting the user or a doc about that feature (no source means asking first), and what the user loses today.
2. **Blind design**: before seeing the screen, describe what popular apps in the category would build, zone by zone and state by state, with the app's own reference screen as the shell and the parts its packages offer.
3. **Look**: the real screen in every state and transition, screenshots before code. Missing evidence means stopping to ask.
4. **Diff**: every departure from the blind design needs a reason that serves the app, or it is an issue, tagged slop or bolt.
5. **Redesign**: rebuild each zone with an issue from the app's parts, its packages, then the popular pattern, specified well enough to build without questions.
6. **Recheck**: every proposed change goes back through the diff; a removal beats an addition.

**Saud's design opinions** set the defaults (the popular pattern first, rebuild over patch, gestures on content, content never covered), and six **hard rules** hold on every screen: contrast in every state, hints differ from entry, looks match behaviour, category gestures on content, one shell, one action one target.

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
