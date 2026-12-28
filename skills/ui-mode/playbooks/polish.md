# Polish

Take a UI that already works and remove what competes with the work. When you finish, fewer things ask for attention, each area leads with what matters, and the spacing fits what's left.

Restyle, reword, regroup, and move things freely. Every feature, control, and fact stays reachable. If the screen would be better without one, suggest that in the reply and leave it in.

1. **Capture** (**Reality**). Screenshot every screen and state in scope at the **Reality** viewports, in the themes the UI has, with typical, sparse, and long content, and in each mode that changes what's shown (signed out, read-only, sections switched off). Step the width from widest to narrowest too, because faults hide between the standard sizes. At every width, and again after scrolling, check that the main action or answer is on screen. Use the main controls too, because a screenshot won't show a save that fails and loses what was typed. Then sort what's broken:
   - The main flow can't be finished in some mode or at some width: run `playbooks/review.md` and fix that first.
   - Any other fault in scope: fix it and carry on.
   - A fault in a shared component or elsewhere out of scope: list it with its owner.

   *Done when* you hold before shots of every screen, state, and mode, and every fault is fixed or listed with its owner.
2. **Inventory** (**Emphasis**). Count what repeats in each area (nav, hero, toolbar, list, panel): boxes, lines, chips, bars, tints, colored text, icons, bold text, helper text, blanks, facts shown twice, and labels said again for every item. Skip the controls people came to use; an Add to cart button on every product is the work. For each repeated device, write its **job**: what the user would get wrong or lose without it. `git log` often names one, but "so it all matches" is about looks and isn't a job.
   *Done when* every repeated device has a count, and a job or "none".
3. **Content** (**Decide**, **Sequence**, **Scan**). For each area, write down its **focus**, the one thing the user should notice first, and what they compare to decide, if anything. Get the facts right before you touch how they look. Skip a step below when the area has nothing for it to act on. A form or a page about one thing also follows `references/components.md` (Forms, Input choice, Detail pages).
   1. **Title.** Name the thing the way the user would ("Kitchen remodel"), not by an internal ID.
   2. **Order.** Put what serves the focus first. Content that loads late goes below what's already there, or has its space held.
   3. **Comparison.** Give facts people compare the same position in every item, so a price never sits where the last item had a rating. When the items share the same fields and people compare them, show them as rows and say each label once, as a column header. If the columns don't fit on a phone, keep the ones people compare and stack the rest under the title.
   4. **Duplicates.** Pick one place for each repeated fact, and make it one that always shows, in every state and for every role. Keep a second copy only when it does something the first can't, like a price in the sticky buy bar or a total that a chart starts from.
   5. **Values.** Join the parts of one fact (a start and an end time make a range). Write every value of one kind the same way: one date format, one way to show money.
   6. **Truth.** Check that what's drawn matches what it says. A bar's length fits its number, green means good, a label names what's counted, and a control that does nothing yet says so.

   *Done when* each area opens with its focus, compared facts line up, and every fact that was reachable before still is.
4. **Cut** (**Subtract**). Start with the boxes, because every edge and gap depends on them. A page, panel, or dialog is already a box, so its sections need a heading and space, not a border of their own. Take every box off except the ones people type in, look, and put one back only where two groups now run together, as side-by-side panels often do, or where people pick up, select, or open the thing as a unit. Then take each other repeated device and stop at the first move that works:
   1. Delete it, if a heading, a value, or the layout already says it.
   2. Say it once, in the group heading or column header.
   3. Set it as plain text in `fg-2`.

   Swapping one repeated device for another isn't a cut, and neither is rewording it: blue names that become underlined names still mark every row. Keep a device that marks an exception, is itself the control, or has a job nothing else does. If the design system or the platform calls for one (grouped settings on a phone), keep it and suggest the cut. You can reverse a choice someone made on purpose, as long as the reply says so.

   Drop helper text that repeats its label. Then run the **alone test**: look at one item by itself, as a search result or a screen reader would give it. If it has a status or opens something, that still has to be clear without a mark.
   *Done when* every device left marks an exception or has a job, and every kind of item passes the alone test.
5. **Layout** (**Space**, **Scan**). Every cut leaves a gap sized for something that's gone, so lay the screen out again. Measure what's drawn to find each **near miss**: two edges that should line up but don't, even by 1 px. For an icon, measure the visible shape. Ignore an edge that lands there only because of how long its text is. Work from the outside in:
   1. **Regions.** Fit each width to what the region now holds, and close the holes the cuts left. Regions side by side share a top edge.
   2. **Edges.** List the start and end x of every heading, text block, number, and control in the area. Give the area one start edge that its headings and content share exactly. An icon or arrow in front of a heading doesn't push its text off that edge; hang it outside or put it after the text. Buttons without a fill align by their label or icon, not their invisible box.
   3. **Headings.** A heading is at least as strong as every heading inside it. Sections of the same rank get the same heading style.
   4. **Groups.** Set the gaps by the **Space** rule: 2× between groups, three gap sizes at most. Count the padding built into a row as part of the gap. Where a gap now separates the groups, remove the line or fill that used to.
   5. **Items.** Items of one kind have the same padding at both ends and the same height, unless an exception adds a line.

   Values: the repo's own scale, measured at its real base size, or `references/layout.md` (Spacing, Width, Separation) if it has none.
   *Done when*, at every viewport, no near misses are left, every gap is a token, and nothing in the long content clips, overlaps, or breaks mid-word where it could break elsewhere.
6. **Compare** (**Reality**). Capture the same shots again. Then look for what fresh screenshots miss: step through the widths again, switch tabs and modes in place, scroll with any floating bar showing, and work the changed controls with a pointer and a keyboard. Check that the loading skeleton lands where the content does.

   Put the before and after side by side and name the weakest thing left in the after. Fix it and look again. Stop when what you'd name is out of scope or a matter of taste.
   *Done when* each area's focus is what you see first, nothing covers or hides a control at any width, everything reachable before still is, and you can say what the weakest thing left is and why you left it.

**Reply:**
- the focus of each area
- before/after shots, paired by viewport and theme
- what changed in the content
- what you cut: a table of the device, its count before and after, and what carries the meaning now
- choices you reversed: the commit, the job it had, and what does that job now
- what moved, as old and new px
- faults out of scope, each with its owner, and sibling pages that no longer match
- suggestions: anything else you'd remove, each with a reason
- the weakest thing left, and what you didn't check
