# Saud's Eyes

A UI/UX skill for AI agents that stands in for sight. It is plain Markdown, so any agent that reads skills or instruction files can use it.

An agent cannot see a screen or feel what using it is like, and it sounds equally sure whether it knows or is guessing. Left alone, it reads the code, infers what a feature should do, and buries the real problem in a long list of nitpicks. Saud's Eyes replaces that with checks the agent must complete in writing, before building UI and again before presenting it.

## What it makes the agent do

**Before the task**
1. **Purpose**: state what the feature is for, quoting the user or a doc about that feature. No source means asking first.
2. **What is lost**: what the user expected that the screen does not give.
3. **Evidence**: look at the real screen. With no screen, stop and ask to render it or for a screenshot.

**Review**
4. **Walk** every job through time in a written table, including the screen after the main action.
5. **Every element answers to the purpose**, and anything the purpose needs but the screen lacks is listed.
6. **Space earns its information**, measured from the screenshot's pixel heights.
7. **Fix in the app's language**: reuse its patterns before reaching for standard ones.
8. **Rank**: what breaks the purpose comes first, each with its fix.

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
