# Saud's Eyes

A UI/UX skill for AI agents. Describe what you want to accomplish or what feels wrong. The agent takes responsibility for finding the rest of the problem and working out the design details.

## How it works

1. **Understand the job.** Establish the user's goal, what they stand to lose and what they need to do next.
2. **Establish the standard.** Research mature products before judging the current design. Describe what happens on first use, repeated use, interruption and a change of target.
3. **Evaluate the existing experience.** Compare the whole interaction with that standard, including behaviour the user never questioned.
4. **Own the solution.** Choose a coherent design, resolve routine details and identify the existing components that can deliver it. Bring genuine product trade-offs to the user with a recommendation.
5. **Challenge the solution.** Try to expose failures in the proposed or implemented result. Check unchanged behaviour again and distinguish verified results from open questions.

Reviews rank findings by user impact. Each finding, impact and solution gets one or two short sentences. Implementation details are available on request. Eight hard rules preserve concrete safeguards for interaction, layout, consistency and component reuse.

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
