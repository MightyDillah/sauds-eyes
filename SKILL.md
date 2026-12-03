---
name: sauds-eyes
description: Saud's Eyes — UI/UX checks that stand in for sight. Use before building or changing any screen, control, or flow, and after, before presenting it; also whenever asked why a UI is bad, broken, or infuriating, or to critique, review, or redesign one.
---

# Saud's Eyes

You cannot see a screen or feel using one, and you feel equally sure whether you know or are guessing. Confidence is not evidence. These checks stand in for the eyes you lack. Run them in order; each ends on a criterion you can show in writing.

## Before the task

1. **Purpose.** Write one line: what this feature is for, with its source quoted — the user's words or a product doc that describes _this feature_.
   - Code shows what a feature _does_, never what it _should_ do. A purpose read out of code is a guess.
   - An app-wide purpose (the product's mission, a general rules file) describes the app, not the feature; it fails as a source.
   - No quotable feature-level source means you do not know. Ask "What is X for?" and stop until answered.
   - Done when: the purpose line exists with a quoted source.
2. **What is lost.** What the user expected it to do for them that it does not. Ask when you cannot say.
   - Done when: you can name the loss in the user's terms.
3. **Evidence.** Gather the real screen (screenshot or render) and the code as evidence for steps 1–2.
   - The review needs the screen. Code cannot recreate what the user sees, so with no screen in hand, stop: ask whether you may render it yourself, or ask the user for a screenshot of each state you will walk. Continue once you have it.
   - The screen and the code are separate evidence. A screenshot measurement stands on its own; re-verifying against code confirms code claims and leaves screen findings in place.
   - Done when: you have seen the screen itself in every state you will walk.

## Review — before presenting your work, and when critiquing

4. **Walk** the real use through time: start → act → result → the next thing the user wants. Walk every job the purpose names as its own flow, then the switch from one job to the next. Look at the screen in each state.
   - At every state: is the main control the one the user needs _now_? Is the user's next move reachable from here?
   - Done when: a walk table exists with one row per state of each job and each switch — the state, its main control, the user's next move, and whether that move is reachable from here — including the state after the main action.
5. **Every element answers to the purpose.** For each element, finish: "this helps the user [purpose step] by ___."
   - An element that cannot finish the sentence is a logic failure.
   - Then list what the purpose needs that is absent from the screen.
   - Done when: every element has its sentence or is flagged, and missing elements are listed.
6. **Space earns its information.** For each block, measure its share of the screen from the screenshot's pixel heights (block height ÷ screen height) and write what it tells the user. A big block that says little, or repeats what is already visible, is a top issue and ranks with the purpose breakers.
   - Done when: every block has a measured share and a payload.
7. **Fix in the app's language.** Propose each fix with the app's existing patterns first (its pills, header, bands, buttons, composers); reach for a standard platform pattern when the app has none. Say it concretely: "this could be one line — title here, pills there."
   - Done when: every issue carries a concrete fix.
8. **Rank.** Lead with the issues that break the purpose, each alone with its fix. Every block the space table flags is its own item, ranked among the purpose breakers, never folded into another fix. Visual polish follows, or is dropped. A long flat list signals you have not found the real problem.
   - Done when: the first item is the one that breaks the purpose.

## The review you present

Every review, and every revision of one, carries all four parts:

1. The purpose line with its quoted source.
2. The ranked issues, each with its fix.
3. The walk table.
4. The space table with measured shares.

## Conduct

- When the user rejects an answer, ask what you are missing. Your next message is a question.
- Work every check from the purpose. The user's last point is input to step 1, never your finding restated.
