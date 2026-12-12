# Saud's Eyes

A UI/UX skill for AI agents that stands in for sight. It is plain Markdown, so any agent that reads skills or instruction files can use it.

An agent cannot see a screen or feel what using it is like, and it sounds equally sure whether it knows or is guessing. Left alone, it reads the code, infers what a feature should do, and buries the real problem in a long list of nitpicks. Saud's Eyes replaces that with checks the agent must complete in writing, before building UI and again before presenting it.

## What it makes the agent do

An agent anchors on the existing screen and patches it. Saud's Eyes guides it with the questions a designer asks instead, answered in writing:

1. **Purpose**: the whole job behind the reported concern, what the user wants (quoted, or ask first), what they lose today, and what they do right before and after it.
2. **Blind design**: before seeing the screen, a written benchmark for each interaction based on what popular apps do here, how it should behave with continued use, and how the one thing the user came for stays whole, zone by zone and state by state.
3. **Look**: for each element, whether anyone would miss it, the space it takes, what a tap or hold does, and whether it is slop or bolt; then what is missing and what the user will want to change. Compare each expectation with observed behaviour, including unchanged behaviour. Justify each difference or report it.
4. **Build from what exists**: the sibling feature and its whole life, the app's standard shell (every header and input variant, the best one and why), its other patterns, its UI packages' current docs, whether to revamp, refactor or add, and every other screen that would benefit.
5. **Redesign and recheck**: a redesign buildable without questions, checked against the original benchmark, hard rules and opinions. Each applicable rule needs evidence. Missing evidence leaves the review incomplete.

**Saud's design opinions** set the defaults (the popular pattern first, rebuild over patch, gestures on content, content never covered), and eight **hard rules** hold on every screen: contrast in every state, text differs from entry, everything tappable has an ideal destination, content copies on tap, one family, one action one target, the keyboard covers nothing, build from what ships.

Reviews include independently discovered issues alongside the reported concern, ranked by user impact within each heading.

## Install

**Any agent, with [skills.sh](https://skills.sh):**

```sh
npx skills add MightyDillah/sauds-eyes
```

Add `-a <agent>` to choose the agent and `-g` to install for your user rather than the current project.

**Claude Code:**

```sh
git clone https://github.com/MightyDillah/sauds-eyes.git ~/.claude/skills/sauds-eyes
```

Claude Code loads it on its own for UI work and critiques; type `/sauds-eyes` to load it on demand.

**Codex CLI:**

```sh
npx skills add MightyDillah/sauds-eyes -a codex -g -y
```

or clone it into Codex's user skills folder:

```sh
git clone https://github.com/MightyDillah/sauds-eyes.git ~/.agents/skills/sauds-eyes
```

Codex picks it up on its own; type `$sauds-eyes` to load it on demand.

Other agents: point them at `SKILL.md`.

## Updating

Pull in the folder you installed to, for example:

```sh
git -C ~/.claude/skills/sauds-eyes pull
```

The current version is in [`VERSION`](VERSION); changes are listed in [`CHANGELOG.md`](CHANGELOG.md).
