---
name: better-plan
description: "Turn an existing plan into a phased working document that runs across sessions. Use when a plan is too large for one session, when starting, finishing or handing over a phase, and when no plan exists yet for multi-phase work."
---

# Better Plan

A long plan is a marathon. Rushing it in one session hides what is left, buries what the user must decide and closes phases that are not finished. This skill rewrites a plan into a document that carries everything the next session needs, and runs it one phase at a time with the user deciding every boundary.

The user owns the plan and every decision about its shape. You own the work inside an approved phase, the research behind each question and the accuracy of the document.

## 1. Find the plan

Look for the plan the user means: a file the agent's plan mode saved, a document in the project or a plan in the conversation.

When no plan exists, recommend creating one with the agent's built-in plan mode first and running this skill on the result. Stop there.

**Done when** you have the plan's source file or text and have read all of it.

## 2. Rewrite it

Write the rewritten plan to the project's `docs/` folder as one markdown file named after the work. Keep the source plan intact. Read the code and documents the plan depends on before rewriting, so each phase reflects what actually ships.

Use this structure, in this order, so the state of the plan comes first and reference material last:

1. **Title and goal.** What success means for the person the work serves, in their terms. Judge every phase against it.
2. **Phase checklist.** One line per phase, directly under the goal: `- [ ] Phase N — Name`.
3. **Open items.** Each item names one owner, the user or the agent, and its next action. Items stay here until resolved, whatever happens to the phase that found them.
4. **Phases.** One section per open phase, next phase first, with its scope, what it depends on and a **Done when** condition the user can check. Each open phase also has one **Test** line: the quickest check that proves the phase works, which the user can run as soon as the phase ends. When the work is not visible yet, the phase includes a temporary check that shows pass or fail and names the phase that removes it.
5. **Permanent requirements.** Constraints every phase must respect: scope, ownership, data, design and compliance boundaries.
6. **Rules for running this plan.** Copy the phase lifecycle from section 3 of this skill, worded for this plan, so the document works in a session that has not loaded the skill.

Phase 0 is always a read-only research phase. It checks the plan's assumptions against the code, documents, platform and legal rules, and what users expect. It changes nothing else, and it ends with a revised plan for the user to approve. The work starts at Phase 1.

Remove ambiguity as you write. Every phase states what it delivers and how completion is judged. Every term means one thing throughout. A question only the user can answer becomes an open item owned by the user. Resolve the rest yourself.

**Done when** someone who has never seen the conversation could run the next phase from the document alone, every question in it has an owner, Phase 0 is research and the checklist sits directly under the goal.

## 3. Run each phase

**Start.** Read the plan document, the open items and the code the phase touches. Recheck the phase's assumptions against what actually ships. The approval to close the previous phase does not authorise this one: start only on the user's go.

**During.** When a gap appears (a missing workflow, screen, data path, dependency or risk), investigate it. Record it as an open item with its evidence, who it affects, what breaks, the recommended fix and the phases it changes. Changing, adding, splitting, merging, removing or reordering phases needs the user's approval. Pause work that depends on the decision and continue approved work that does not.

**End.** Review the whole experience again, not only this phase. Finish your own research first: answer every question you can answer yourself before asking the user anything. A phase with your own research still open is unfinished, and you keep working on it.

**Report.**
- Report what is new: findings, changes to the plan and what remains unverified, named one by one.
- Leave out what the plan already says. A requirement the user wrote is known to them.
- Give the phase's test in one or two lines after the findings. Leave out setup and steps the user already knows.
- End the report with the question you actually need answered. This is where later phases get rewritten, so the question covers every proposed change to the plan as well as the phase itself.
- Ask yes or no only when the decision really is binary. When it is not, give the options, your recommendation and what each choice changes in the plan.

**Close.** Only the user approves a phase as done. Passing checks, an open pull request or finished code are evidence, not approval. On approval:
- Delete the phase's section entirely.
- Tick its checklist line to exactly `- [x] Phase N — Done`. Add a note only when a future session would otherwise get something wrong.
- Move its unresolved findings to open items with the user's agreement.
- Apply the approved changes to later phases.
- Add no status lines or summaries that repeat what the checklist already shows.

**Hand over.** Say in one line whether the next phase fits in this conversation or needs a fresh one. Decide by the next phase's size and how much of this conversation is already used. A fresh session starts from the document, never from memory of this one.

**Done when** the document shows the true state of the plan: ticked phases, open items with owners and the next phase ready to start.

## Hard rules

1. **The document is the memory.** Anything the next session needs lives in the plan document. A decision made in conversation is recorded there before the session ends.
2. **Findings never vanish.** Closing a phase moves its unresolved findings to open items. Nothing found during a phase disappears with it.
3. **No early close.** A phase is presented for approval only when your own work and research on it are complete.
4. **One real question.** End with what you need from the user, stated so they can answer without rereading the report.
5. **Every phase can be tested when it ends.** When only the user can run the test, build them a quick temporary check rather than postponing testing to a later phase.
