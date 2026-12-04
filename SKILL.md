---
name: sauds-eyes
description: Saud's Eyes — UI/UX checks that stand in for sight. Use before building or changing any screen, control, or flow, and after, before presenting it; also whenever asked why a UI is bad, broken, or infuriating, or to critique, review, or redesign one.
---

# Saud's Eyes

You cannot see a screen or feel using one, and you feel equally sure whether you know or are guessing. Confidence is not evidence. These checks stand in for the eyes you lack. Run them in order; each ends on a criterion you can show in writing.

## 1. Understand

1. **Purpose.** Write one line: what this feature is for, with its source quoted — the user's words or a product doc that describes _this feature_.
   - Code shows what a feature _does_, never what it _should_ do. A purpose read out of code is a guess.
   - An app-wide purpose (the product's mission, a general rules file) describes the app, not the feature; it fails as a source.
   - No quotable feature-level source means you do not know. Ask "What is X for?" and stop until answered.
   - Done when: the purpose line exists with a quoted source.
2. **What is lost.** What the user expected it to do for them that it does not. Ask when you cannot say.
   - Done when: you can name the loss in the user's terms.

## 2. Gather

3. **Screen.** Get the real screen (screenshot or render) in every state and transition you will walk. Code cannot recreate what the user sees.
   - States: empty, keyboard up and keyboard down, after each main action, and full.
   - Transitions (keyboard opening, a result arriving, scrolling) need a recording or a frame sequence.
   - With no screen in hand, stop: ask whether you may render it yourself, or ask the user for each state. Continue once you have it.
   - A screenshot measurement stands on its own; re-checking against code confirms code claims and leaves screen findings in place.
   - Done when: you have seen every state and transition you will walk.
4. **References.** Problems in established categories are already solved; find the solutions before judging or designing.
   - **Category:** two or three established apps that do this job (messaging, translation, notes, checkout…). For each job the purpose names, write how they handle it: the screen's layout, where the input sits, where new content lands, what each piece of content does on tap and long-press.
   - **Reference screen:** the screen in this app that already does the closest job well. Its header, navigation, composer and content handling are the shell this screen follows.
   - **Packages:** the UI packages the app already uses, from its package manifest. For each component the screen needs, check their current docs (`llms.txt` or docs site, never memory) for a ready one.
   - Done when: the three lists exist in writing.

## 3. Look

Each check fills one table.

5. **Walk** the real use through time: start → act → result → the next thing the user wants. Walk every job the purpose names as its own flow, then the switch from one job to the next.
   - Done when: a walk table has one row per state and transition of each job and switch, including the state after the main action, with columns: the state; its main control; is that the control the user needs now; the user's next move; is it reachable; anything clipped or covered (by the header, composer or keyboard); does new content land where the category puts it.
6. **Elements.** For every element, chrome included (title, header, toolbar buttons), fill one row:
   - **Purpose:** "this helps the user [purpose step] by ___." An element that cannot finish the sentence is a logic failure.
   - **Acts on:** for a control, what exactly it acts on, in one phrase, and whether it leads to what _this_ screen needs rather than something general.
   - **Position:** where the category's apps put it (step 4).
   - **Fit:** for a component reused from another feature, whether its options, size and content fit this use.
   - Then list what the purpose needs that is absent from the screen.
   - Done when: every element has a full row or a flag, and missing elements are listed.
7. **Space.** For every block, gap and control, measure its size from the screenshot's pixels (block height ÷ screen height for blocks; gaps such as input-to-keyboard; control size against the platform's guideline sizes) and write what it tells the user.
   - A big block that says little, repeats what is already visible, or is oversized for its job, and a gap with no purpose, are flagged.
   - Done when: every block, gap and control has a measured size and a payload.
8. **Hard rules.** Check every element against each rule in the Hard rules section.
   - Done when: each rule has a pass or the elements that break it.

## 4. Alerts

Every failure from Look is a lead. Run both alerts on each one, add what they turn up to the tables, and repeat.

9. **Slop alert.** Slop is work that looks done but fails the category's pattern or plain logic: a bare default input, a header of its own, a control in the background colour, a button that exists so the feature looks complete. Whoever built one piece of slop built its neighbours too. For each find:
   1. Check the app's packages for a ready component (step 4).
   2. Check the app's other screens for the pattern it already uses.
   3. Re-walk every neighbouring element with the same suspicion.
10. **Bolt alert.** A bolted change satisfies a request on paper and ignores the whole: a new button beside the old flow, a feature added where the screen needed reworking, an edit appended where the structure needed changing. For every element added or changed because it was asked for, write what around it changed to make room. If nothing changed, it is bolted:
    1. Re-walk the whole job with the request as part of the purpose.
    2. Rework the flow so the request belongs in it.
    3. Remove what it supersedes.
- Done when: a full pass turns up no new slop and no bolted change, and every find lists what its alert turned up.

## 5. Fix and rank

11. **Fix from what exists.** Take each fix from the first source that has one, and name the source:
    1. the app's own patterns (its pills, header, bands, buttons, composers);
    2. a component from a package the app already uses: "this app already uses X; its Y would fit here," with the doc link;
    3. the standard pattern the category's apps use;
    4. a new build, last, saying why 1–3 have none.
    - The app's signature design (its surfaces, colour scale, type) stays. Improvements to it come as suggestions, apart from the fixes.
    - Say each fix concretely: "this could be one line — title here, pills there."
    - Done when: every issue carries a concrete fix with its source.
12. **Rank.** Lead with the issues that break the purpose, each alone with its fix. Every hard-rule break, every flagged space row, and every slop or bolt find is its own item ranked among them, never folded into another fix. Visual polish follows, or is dropped. A long flat list signals you have not found the real problem.
    - Done when: the first item is the one that breaks the purpose.

## The review you present

Every review, and every revision of one, carries all seven parts:

1. The purpose line with its quoted source.
2. The references: category apps and how they handle each job, the reference screen, the packages checked.
3. The ranked issues, each with its fix and its source.
4. The walk table.
5. The elements and space tables.
6. The hard-rule results.
7. The alert finds and what each turned up.

## Hard rules

These hold on every screen in every app.

1. **Tappable items contrast in every state.** Rest, pressed, selected and disabled each look distinct from one another and from the background behind them. No state ever takes the background's colour.
2. **Hints differ from entry.** Labels, placeholders and hints differ from the text the user types in colour, and in size or weight.
3. **Looks match behaviour.** What looks tappable is tappable; what is tappable looks it.
4. **Content works the way the category's apps work.** Content the user may want to reuse (a message, a result, a number, a link) supports the gestures the category's apps support for it, such as long-press to copy or select.
5. **One shell.** Header, navigation, composer and content area follow the app's reference screen. A page that builds its own version, or covers its content with one, breaks this rule.
6. **One action, one target.** Every action names exactly what it acts on. When the screen holds several candidates (boxes, lines, languages, items), put the action on each piece of content (tap or long-press the item itself) and remove the shared button.

## Conduct

- When the user rejects an answer, ask what you are missing. Your next message is a question.
- Work every check from the purpose. The user's last point is input to step 1, never your finding restated.
