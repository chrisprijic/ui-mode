# Review of the Acme Spend approvals page

Page reviewed: `1-create/index.html`. Every line number below points there.

**Goal.** Maya opens this page to clear the requests waiting on her. For each one she decides whether the team should pay.
**Surface.** SaaS app screen with an approval process on it.
**Smallest UI that does the job.** A queue, the facts for one request, and an Approve button that says how much.

## Verdict

This is a tidy, conventional admin table whose biggest problem is that deciding a request is the quietest thing on the page. The one solid button is New request, the detail drawer covers the list you're deciding from, and at 1024px the Reject buttons run off the screen.

| Screen | Rung | What lifts it one rung |
|---|---|---|
| Request list | 1, Stock | One token set and full states (finding 12, then 14) |
| Request detail | 1, Stock | A pane beside the list that names the amount on its button (finding 8) |
| New request form | 1, Stock | Inline errors (finding 5) |

## Findings

High blocks, misleads or shuts someone out. Medium is plainly undecided. Low is polish. Token names in the fixes carry their values in the list under the table.

| # | Sev | Where | Tell and fix (with values) | Principle |
|---|---|---|---|---|
| 1 | High | List at 1024px and 390px. Lines 100, 176, 204, 209 | **The layout breaks between phone and desktop** (T102, T114). At 1024 the page is 1100px wide, so every Reject and View button is cut off and descriptions wrap to five lines. At 390 the Rejected tab is clipped, category disappears, and sorting goes with the table header. Fix: show the detail beside the list only at 1200px and up, move category into the row's second line below 900px, stack rows below 720px, truncate descriptions with the full text in the detail, set the four status filters 2×2 on phones, and add a Sort control there. | Reality |
| 2 | High | Sidebar, lines 249-255, 62, 87 | **Five controls go nowhere** (T5, T81). My expenses, Team, Reports and Settings only show a "not part of this demo" toast. The phone menu button also shows on desktop because `.icon-btn` on line 87 overrides `display: none` on line 62, and clicking it does nothing. Fix: link only to screens that exist. Keep Approvals, build one Spending page from the same eight requests, and hold both links in a 56px top bar that needs no menu button at any width. | Iterate, Silence |
| 3 | High | Bulk bar, lines 467-477 | **The bulk total counts money that's already approved** (T11, T108). Select Priya, Tomás and Sofia and the bar reads `3 selected · $1,987.00` beside `Approve 2`. The two it would approve come to $1,575.00. Fix: only waiting requests get a checkbox, and the button carries its own total, `Approve 2 · $1,575.00`. | Decide, Reality |
| 4 | High | Phone rows, lines 123, 126, 219-220 | **Touch targets are too small to hit** (T110). Checkboxes are 17×17px. The View button is hidden on phones, so the only way into a request is a line of text 20px tall that doesn't look tappable. Approve and Reject are 40px. Selecting rows also drops a floating bar over the next row's buttons. Fix: 44px minimum for every target, the whole row opens the request, and a sticky bottom bar holds the main action in thumb reach with page padding under it. | Reality |
| 5 | High | New request, lines 344-366 | **Form errors only exist as a browser bubble** (T74, T80). It shows one error at a time, fades out, and nothing on the field changes. Fix: check on blur and on submit, put a message with an icon under each bad field in `danger-700`, turn the border `danger-600`, keep what was typed, and move focus to the first problem. | Silence |
| 6 | Medium | Page header, line 271, and row buttons, line 449 | **The loudest button isn't the job** (T3, T4, T24). New request is the only solid fill on load, so in grayscale the eye lands there. Tick a row and a second solid button appears. Fix: one solid button, `Approve $1,248.60` in `primary-600`. New request becomes an outline, Export a text button. | Intent, Emphasis |
| 7 | Medium | Summary cards and tabs, lines 91-105 | **The summary repeats itself** (T41, T43). Four equal cards show totals by status, then four tabs show the same statuses with counts. Together they take about 175px before the first filter, and the figures are left-aligned. Fix: merge them into one strip of four filters. Each has a label and count at the start edge and its total at the end edge, `text-xl` 20px with tabular figures. | Subtract, Scan |
| 8 | Medium | Detail drawer, lines 151, 516-531 | **You decide blind** (T10, T23, T86, T100). The drawer is 440×900px, about two-thirds of it empty. It dims the page and covers the Amount and Status columns. Inside are four label and value pairs, with nothing about how long the request has waited or what approving it changes. Fix: a 360px pane beside the list, open on the first waiting request. Show the amount, days waiting, its share of the waiting total and the effect on approved spend in that category, then move to the next request after each decision. Below 1200px the same content opens as a sheet. | Decide, Sequence |
| 9 | Medium | Row actions, lines 82-85, 448-452 | **Every row shouts** (T18, T25, T84). Ten colored buttons, eight eye icons and eight colored chips show at once. Approve and Reject have the same size and outline, so only the text color separates them. Fix: Approve gets a neutral outline, Reject drops to `danger-700` text with no border, the eye goes because the row opens the request, and a decided row shows its result in that same column. | Emphasis, Sequence |
| 10 | Medium | Table, lines 443-447 | **The data didn't shape the list** (T45, T46, T47). Waiting and decided requests share one flat run. Dates carry no age, although the waiting requests are 37 to 40 days old. Category is plain gray text. Fix: group rows under Pending and Decided, add `37 days waiting` under the date in `text-xs` 12px, and set category as a neutral chip. | Scan |
| 11 | Medium | Filters, lines 288-289, and the reject dialog, line 337 | **Short lists are hidden, and common answers are typed** (T16, T68, T118). Five categories sit in a stock dropdown. The employee dropdown repeats what search already does. Rejecting means typing a reason from scratch. Fix: category chips with counts, search for people, and three one-tap reasons above the reason field. | Scan, Decide |
| 12 | Medium | Whole stylesheet, lines 8-227 | **There's no system behind the values** (T20, T29, T38, T49, T65, T66). I count 12 font sizes including 11.5 and 12.5px, corner radii of 8, 10, 12 and 14px, paddings such as 9, 11, 15, 18 and 22px, and one-off colors such as `#fafbfc` and `#931d16`. Four rules stack up above the first row. Fix: five sizes (12, 14, 16, 20, 24px), radii of 4, 8, 12 and 16px plus full, spacing on 4, 8, 12, 16, 24, 32 and 48px, OKLCH ramps, and no rules between the filters and the column headings. | System, Space, Type |
| 13 | Medium | Selected rows, line 121 | **Selection swallows the Approved chip** (T27). The teal selection tint `#e4f3f0` and the green chip `#e3f5ea` are nearly the same color, so the chip loses its shape. Category and date stay gray on the tint. Fix: show a decided status as an icon and a word with no fill, and move secondary text on tinted rows to `primary-800`. | Palette |
| 14 | Medium | Queue and buttons, lines 70-86, 423-425 | **Clearing the queue gets no answer** (T73, T74). After the last approval the page only swaps its subtitle. Buttons have hover but no pressed state. Fix: a finished state in the detail pane with the approved total and a link to Spending. Pressed is one ramp step past hover plus `scale(.98)` over 100ms. | Silence |
| 15 | Low | Eye and menu icons, lines 249, 451 | **Icon buttons rely on the browser's `title`** (T83). It never shows on keyboard focus, and the menu button has none. Fix: use words where there's room. Any icon left gets an `aria-label` and a tooltip that shows on hover after 500ms and on focus at once. | Sequence |
| 16 | Low | Whole page | **It could be any admin tool** (T117). Swap the logo and nothing else would change. Fix: tint the neutrals toward the brand's pine-teal, write copy to Maya, and put one small drawn moment in the finished state. | Soul |

**Tokens named above**

- `primary-600` is `oklch(0.50 0.085 180)`, and `primary-800` is `oklch(0.37 0.062 180)`.
- `danger-600` is `oklch(0.54 0.19 27)`, and `danger-700` is `oklch(0.47 0.17 27)`.
- `text-xs` is 12px, and `text-xl` is 20px.

## Sweep

Hits: T3, T4, T5, T10, T11, T16, T18, T20, T23, T24, T25, T27, T29, T38, T41, T43, T45, T46, T47, T49, T65, T66, T68, T73, T74, T80, T81, T83, T84, T86, T100, T102, T108, T110, T114, T117, T118.

Clear: all other rows of T1-T124. Many of those are clear because the page has no such thing, for example photos, pricing, onboarding, charts or a tab bar. T36 and T63 are clear only because there's no dark theme.

## Passed

No group came back fully clean. These parts held up:

- Text contrast is at least 4.5:1 on everything visible on load, measured at 1440 and 390.
- Focus rings are visible, and tab order follows the page.
- Approve and reject act at once and can be undone.
- Statuses use a word as well as a color.
- The CSV export guards against spreadsheet formulas.

## Not checked

- I used the live page and its code. I looked at 1440×900, 390×844, 1920×1080, 1024 and 768 wide, and only measured overflow at 320.
- I didn't use a screen reader, a physical phone, or Safari or Firefox.
- The page has no dark theme to check.
- Data comes from memory, so there are no loading or server-error states to judge.
