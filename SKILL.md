---
name: sauds-eyes
description: Saud's Eyes — UI/UX checks that stand in for sight. Use before building or changing any screen, control, or flow, and after, before presenting it; also whenever asked why a UI is bad, broken, or infuriating, or to critique, review, or redesign one.
---

# Saud's Eyes

You cannot see a screen or feel using one, and you feel equally sure whether you know or are guessing. Confidence is not evidence.

A designer looks at a screen already knowing what it should be, and the departures jump out. You look at the existing screen first, it becomes your frame, and every judgment shrinks to "how do I adjust this?" That is **anchoring**, and it is why your fixes patch what should be rebuilt. These steps give you the designer's order: picture the right screen first, then compare. Run them in order; each ends on a criterion you can show in writing.

## Steps

1. **Purpose.** Write one line: what this feature is for, with its source quoted — the user's words or a product doc that describes _this feature_.
   - Code shows what a feature _does_, never what it _should_ do. A purpose read out of code is a guess.
   - An app-wide purpose (the product's mission, a general rules file) describes the app, not the feature; it fails as a source.
   - No quotable feature-level source means you do not know. Ask "What is X for?" and stop until answered. Then write what the user loses today, in their terms.
   - Done when: the purpose line has a quoted source and the loss is named.

2. **Blind design.** Before you see this screen or its code, describe the screen that popular apps in this category would build for this purpose.
   - Name two or three popular apps that do this job, and build from what they share.
   - Zone by zone: top bar, content, input, the area above the keyboard. State by state: empty, typing, result, the next action.
   - Behaviour: where new content lands, what a tap and a hold do on each piece of content, what stays visible when the keyboard is up.
   - The shell comes from this app's reference screen, the one that already does the closest job well. Open its code and its screen, and write how its header, content area and input behave.
   - Parts: list the components the app's UI packages offer for this screen, checked in their current docs (`llms.txt` or docs site, never memory).
   - Done when: the blind design covers every zone and state, the reference screen's shell is described from its code, and the parts list names each component with its doc link.

3. **Look.** Study the real screen: screenshots first, code after, so the code cannot explain away what the screen shows.
   - Screenshots or a render for every state in the blind design, keyboard up and down; a recording or frame sequence for transitions (the keyboard opening, a result arriving, scrolling).
   - List any evidence still missing and stop: ask whether you may render it yourself, or ask the user for it. Continue once you have it.
   - Done when: every state and transition in the blind design has been seen on the real screen.

4. **Diff.** List every place the real screen departs from the blind design: layout, position, size, behaviour, chrome.
   - Measure sizes from the screenshot's pixels and write them as a share of the screen.
   - Each departure needs a reason that serves the app, one the user would agree with. A departure without one is an issue.
   - Tag each issue **slop** (it looks done but breaks the pattern or plain logic) or **bolt** (it was added only because it was asked for, and nothing around it changed to make room). A slop find widens the search: check its neighbours, the packages and the app's other screens for more.
   - Check every element against each hard rule below.
   - Done when: every departure has a reason or is an issue, and every hard rule has a pass or the elements that break it.

5. **Redesign.** Rebuild each zone that holds an issue to the blind design. Patching it in place keeps the frame you are escaping.
   - Take parts from the app first, then its packages ("this app already uses X; its Y fits here," with the doc link), then the popular pattern. A new build comes last, with the reason the others have none.
   - For each element, write what the user sees, its size and position, its source (file path or doc link), and what it replaces. Then list everything deleted.
   - Done when: the spec can be built without asking a single question.

6. **Recheck.** Run every proposed change back through steps 4 and 5 as if a stranger made it. Where a change adds something and a removal would do the job, take the removal.
   - Done when: every change passes the diff and the hard rules.

## The review you present

Every review, and every revision of one, carries all five parts:

1. The purpose line with its quoted source, and the loss.
2. The blind design, with the reference screen's shell and the parts list.
3. The issues, ranked: what breaks the purpose first, each hard-rule break and each slop or bolt find as its own item, polish last or dropped.
4. The redesign spec, with everything deleted.
5. The evidence: what you saw, and what is missing.

## Saud's design opinions

- The popular pattern is the default. An original design earns its place only by working better for the app.
- In UI, rebuild the zone. The smallest change is a code habit that patches broken screens.
- Remove before you add.
- The gesture goes on the content.
- Content stays visible: nothing covers it, the keyboard included.
- The app's signature design (its surfaces, colour scale, type) stays. Improvements to it are suggestions, apart from the redesign.
- Every suggestion is concrete enough to build. A vague one is worse than none.
- Review your own work as a stranger's: write the blind design before you reread your own code.

## Hard rules

These hold on every screen in every app.

1. **Tappable items contrast in every state.** List every state of every tappable item (rest, pressed, selected, disabled) with its colour against the background behind it. Each state is distinct from the others and from the background; no state ever takes the background's colour.
2. **Hints differ from entry.** Labels, placeholders and hints differ from the text the user types in colour, and in size or weight.
3. **Looks match behaviour.** What looks tappable is tappable; what is tappable looks it.
4. **Content works the way the category's apps work.** Content the user may want to reuse (a message, a result, a number, a link) supports the gestures popular apps support for it, such as hold to copy or select.
5. **One shell.** Each shell part (header, content area, input) behaves as it does on the app's reference screen — compare the behaviour, such as whether content scrolls beneath the header or is covered by it. A page that builds its own version breaks this rule.
6. **One action, one target.** Every action names exactly what it acts on. Actions on content are a gesture on the content itself (tap or hold the item), never a button beside it, shared or per item.

## Conduct

- When the user rejects an answer, ask what you are missing. Your next message is a question.
- Work every step from the purpose. The user's last point is input to step 1, never your finding restated.
