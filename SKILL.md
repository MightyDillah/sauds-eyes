---
name: sauds-eyes
description: "Saud's Eyes — UI/UX checks that stand in for sight and stop slop: hand builds and patches where the app, its packages or the platform already ship the part. Use before building or changing any screen, control, or flow, and after, before presenting it; also whenever asked why a UI is bad, broken, or infuriating, or to critique, review, or redesign one."
---

# Saud's Eyes

You cannot see a screen or feel using one, so you build blind and reach for the least code that seems to work: a hand build or a patch where the app, its packages or the platform already ship the part. That shortcut is slop. It looks worse, works worse and behaves differently on each platform, while the shipped part is faster, reliable and the same everywhere. And you feel equally sure whether you know or are guessing: confidence is not evidence.

A designer looks at a screen already knowing what it should be, and the departures jump out. You look at the existing screen first, it becomes your frame, and every judgment shrinks to "how do I adjust this?" That is **anchoring**, and it is why your fixes patch what should be rebuilt.

Answer each question in writing, in order. Keep the answers as working notes for the review. For each applicable hard rule, point to the specific observation that supports the verdict. Explain any exclusion. A skipped question or missing evidence leaves the review incomplete. Find the evidence or say exactly what remains unverified.

## Steps

1. **Purpose.** Start with the user's concern. Define the whole job this feature serves and review it even where the user reported no problem.
   - **What is this?** Name the kind of screen and app: chat, translator, form, feed, checkout.
   - **What does the user want from it?** Quote the user's words or a product doc that describes _this feature_. Code shows what a feature _does_, never what it _should_ do; an app-wide purpose (the product's mission, a general rules file) describes the app, not the feature. With no quotable source, ask "What is X for?" and stop until answered.
   - **What do they lose today?** In their terms.
   - **What do they do right before and right after it?** Where they come from, and where the result goes next.
   - Done when: every question has a written answer, the second with its quoted source.

2. **Blind design.** Answer from what you know, before you look at this screen or its code.
   - **Which popular apps do this job, and what do they do here?** For each interaction, write the expected result in observable terms before inspecting the implementation.
   - **If the user keeps using it, how should it behave?** The correct pattern over time: what stacks, what clears, what stays in reach.
   - **What is the one thing the user came to see or do, and how do those apps keep it whole in every moment?**
   - Answer zone by zone (top bar, content, input, the area above the keyboard) and state by state (empty, typing, result, the next action), with what a tap and a hold do on each piece of content.
   - Done when every zone and state has a written benchmark covering the first action and what happens when the user repeats it or moves on.

3. **Look.** Read behaviour, layout, sizes, padding, keyboard handling, scrolling and props from the code; it states them exactly. Screenshots cover what code cannot show (rendered contrast, clipping at runtime) and anything the user flags; what the user says they saw, and where, is established. When a question needs a screen you do not have, ask whether you may render it yourself (a simulator, a browser, a preview), or ask the user for that state.
   - **Is the one thing the user came for whole in every state and transition?** Answer from the code that drives each one: scroll calls, keyboard handling, layout. Check both edges of the content area — the top against the header, the bottom against the input — for the current and the previous item. A new result shown from its end, text slid under the input, or a clipped strip under the header fails.
   - **What are the elements on the page?** For each, header and title included:
     - Would anyone miss it?
     - How much space does it take (heights, padding and insets from the code)? Anything over 10% of the screen, other than the content the user came for, says why it deserves that much and how popular apps of this kind size the same thing. Measure the gaps too (input to keyboard, around controls), and each control's size against the platform's guidelines.
     - What happens when it is tapped or held, and does it look like it does that?
     - Does it look done but break the pattern (**slop**), or exist only because it was asked for (**bolt**)? A slop find widens the search: check its neighbours, they were built the same way.
   - **What should be here that isn't?**
   - **What will the user want to change while they are here, and how far away is it?**
   - Done when all questions are answered for every relevant element, state and transition. Pair each step 2 expectation with the observed behaviour and its evidence. For each difference, identify the user benefit that justifies it or record a finding. Include behaviour inherited unchanged.

4. **Build from what exists**
   - **What is this a sibling of, and what is the app's standard shell?**
     - Find the existing feature that is the same kind of thing in another mode. Write down its whole life: how it starts, its empty state, its title (the title follows the sibling's mechanism: where it is generated, where it is shown; apply it to two conversations in the same languages and check the user can tell them apart), how settings are changed, how it is saved, listed and reopened. This screen inherits each one.
     - From the code, list every header and input variant: its component, its props, and the screens that use it. The same component with different props is a different shell: compare this screen's call site with the sibling's, including props left out and their defaults. Pick the best-designed one, write why it is built that way (for example: transparent and collapsing, so long content is never covered), and flag every variant without its own reason. If two variants both have reasons, ask.
   - **Which other patterns in the app can be copied, adapted, or improved?** Does this page rebuild something the app already has, or borrow something that was not built for this job?
   - **What do the app's UI packages offer for this?** List the packages from its manifest with their installed versions, and check each one's docs for that version (`llms.txt` or docs site, never memory). Hard rule 8 names the packages that must build what they cover.
   - **Revamp, refactor, or add?** And which other parts of the app use this, and would they benefit?
   - Done when: every question has a written answer with file paths and doc links, and every screen that would benefit (a shell variant, or a pattern such as hold to copy) is listed with its file path, the sibling's life is written, with this screen's departures from it, and each hard rule 8 package present is listed with its version and the presets or components chosen.

5. **Redesign and recheck**
   - **How does it become easier to use?** Rebuild each zone that holds an issue to the blind design; patching it in place keeps the frame you are escaping. Where the sibling handles a part, copy it exactly; the blind design fills only what the sibling lacks. Take parts from the app first, then its packages ("this app already uses X; its Y fits here," with the doc link), then the popular pattern; a new build comes last, only past hard rule 8, with the reason the others have none. For each element, write what the user sees, its size and position, its component (platform or package, with a doc link, or the app file it reuses; a zone without one is a hand build), and what it replaces; then list everything deleted.
   - **Does every change pass?** Ask the step 3 questions of every element in the redesign, then check each change against the hard rules and Saud's design opinions as if a stranger made it. Before adding a control, check whether the platform already provides it (the keyboard, system menus, the share sheet); a control that duplicates a system feature is slop. A verb in the purpose (paste, share, copy) is a job the platform usually already does, not a button to add. Where a change adds something and a removal would do the job, take the removal, unless the user asked to fix that element.
   - Done when the redesign is buildable without questions, every addition explains why the platform or a removal cannot do its job, and every change passes. Recheck the original benchmark against the result, including what stayed the same. Account for each finding and cite evidence for each applicable rule.

## The review you present

1. **Summary.** At most two lines: one verdict that answers every question the user asked. It judges the whole and does not stitch findings together.
2. **Findings.** Answer each question under its own heading in the user's order. Include independently discovered issues under the relevant heading or **Other issues**. With no specific questions, use **Issues**. Rank findings by user impact within each heading. Give the expected behaviour, what actually happens, the cost to the user and the evidence. Name any missing evidence that keeps the review incomplete.
3. **Next best actions.** Ranked, and each one concrete enough to build. Changes to other screens are labelled as proposals. The review ends here.

## Saud's design opinions

- The popular pattern is the default. An original design earns its place only by working better for the app.
- In UI, rebuild the zone. The smallest change and the hand build are code habits; in UI they make slop.
- Remove before you add.
- The gesture goes on the content.
- Content stays visible: nothing covers it, the keyboard included.
- The app's signature design (its surfaces, colour scale, type) stays. Improvements to it are suggestions, apart from the redesign.
- Every suggestion is concrete enough to build. A vague one is worse than none.
- Review your own work as a stranger's: write the blind design before you reread your own code.

## Hard rules

These hold on every screen in every app.

1. **Tappable items contrast in every state.** List every state of every tappable item (rest, pressed, selected, disabled). Compare the label or icon against the control's fill, then the fill against the page behind it, after opacity and glass effects. In every state the label is readable, the control is visible, and the state is recognisable; no state ever takes the background's colour.
2. **Hints differ from entry.** Every piece of text that is not the user's own (headings, labels, placeholders, hints) differs from the text the user types in colour, and in size or weight.
3. **Everything that looks tappable has an ideal destination.** For each element that looks like a button (pills, header items, cards, chips), write what the user would expect it to do and where it should take them, ideally. Then make it do exactly that, or make it stop looking tappable. What is tappable also looks tappable.
4. **Content works the way the category's apps work.** Content the user may want to reuse (a message, a result, a number, a link) copies on tap with a visible confirmation, and a hold opens a menu for more (select, share).
5. **One family.** Sibling features share one design: the app's standard shell (its best-designed header and input), empty state, title style, settings sheet, and how items are saved and listed (step 4). A screen uses its sibling's version unless its content gives a reason it does not fit. A variant without that reason is slop, wherever it appears in the app. A new screen copies the family and never writes its own. When the standard is unclear, ask the user.
6. **One action, one target.** Every action names exactly what it acts on. Actions on content are a gesture on the content itself (see rule 4), never a button beside it, shared or per item.
7. **The keyboard covers nothing.** The keyboard never covers content, controls or the field being typed in. The focused field is always visible and clearly marked as where you are typing. How the screen moves with the keyboard follows the best-established app for that kind of screen — WhatsApp, for example, gets it right for chat, lists and form filling. Check it in the code: the keyboard handling used, its offsets, and the padding left while the keyboard is up.
8. **Built from what ships.** Every part comes from the app, the platform or a package. A part hand-assembled from raw pieces (an input from loose views, a gesture from raw touches, an animation from raw timers) is slop as a whole, and it is replaced, not tuned. An input is judged as one unit against the established pattern for that kind of screen. When a package below is present, it builds everything it covers. Your memory of it is out of date: read the installed version's docs (`llms.txt` first). Propose its ready-made preset or component with the doc link, and build your own only when none fits, with the reason. Wait for the user's go before writing it. Existing hand builds in a package's area are flagged for replacement.
   - **react-native-reanimated:** animations and transitions. Use the predefined entering/exiting animations first, then layout transitions, keyframes, CSS transitions and shared element transitions.
   - **react-native-gesture-handler:** gestures, presses, swipes and drawers. Use its components first (Pressable, buttons, ReanimatedSwipeable, ReanimatedDrawerLayout, wrapped lists).
   - **@shopify/react-native-skia:** custom drawing (paths, gradients, blurs, shaders, charts). Suggest it, installed or not, only when it makes the result simpler or clearly better than Views, images or an existing component. Write that trade-off down, and leave Skia out when it adds weight for no gain.

## Conduct

- When the user rejects an answer, ask what you are missing. Your next message is a question.
- Work every step from the purpose. The user's last point is input to step 1, never your finding restated.
- Before presenting, check every claim about code against the file, read in this session. A hedge such as "probably", "unless" or "should" means go read it, then state the answer.
- Carry out a next best action only when it is a small change: few lines changed, never the cheapest build. The rest wait for the user's go.
- Report what you found and did. Leave out what you did not do when the user asked you not to.
