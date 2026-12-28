# What Maya needs to see

Maya has five requests worth $4,112.93 to review. The first question is which expense she is looking at. The next is how much she would authorize. I kept the desktop list and decision panel together and kept the phone detail sheet.

## Three passes

1. **Create** put eight people in a table. The three illustrated cards and the tabs both showed status counts. Each pending row had its own approve, reject and more buttons.
2. **Review and fix** opened on the five pending expenses and put one decision beside the list. Maya could see the combined amount before acting on a group. The new version kept the totals, counts, row initials, arrows and a status on every row in All requests.
3. **Polish** uses the space those repeated marks occupied to line up the dates and dollars. The group tells Maya which requests she has open. Only a change in state or a decision needs extra emphasis.

## Attention inventory and focus

I counted all records in each list, including rows below the fold. The opening queue has five rows. The All requests view has eight. I used the second view to check status because the opening queue has a single status.

| Area | Repeated in review | Exception or control in review | Focus for polish |
|---|---|---|---|
| Navigation and page title | Account initial and first name identify Maya twice on desktop. Two page actions have icons. | One purple mark, one active label and underline, one title, one outlined create action, one account menu. | Find Approvals and return to it. Keep the two page actions secondary. |
| Summary | Four count pills, four bold totals, three internal seams, one outer border and shadow. The count repeats in the list. | One purple fill, underline and bold label indicate the current set. | Which set is open and what it totals. |
| Search and sort | One search border, one outlined filter with shadow, one shaded header between two rules, one sort prompt and three sort labels. | One direction arrow, one select-all checkbox. | Find an expense or sort the field under the pointer. |
| Queue | Five pairs of bold names and amounts, five initials, five arrows, four row rules, a border and a shadow. All requests adds eight status chips, each with its own icon and fill. | Five selectable boxes. One open row has a purple bar, tint, avatar and colored text. In All requests there are three disabled boxes. | Match the employee and expense to one amount. In a mixed list, find the exception. |
| Decision | One repeated name, initial, amount, category, description and date. One duplicate Pending chip, two rules, border, shadow and a heading that names the panel. | One step counter with two controls, the exact submission time, the reviewer, one red action, one solid decision, one undo note. | The amount Maya would authorize and who requested it. |
| Phone | Four status cells over two lines. The mixed list uses a separate line for every chip. | One menu, one account initial, a full-row target and a bottom sheet. | Read the date and amount before opening the sheet. |
| Selection and rejection | Two selected rows get two bars and two tints. The same two expenses appear again in the review list. | Two checked boxes, one group total, individual removal controls, a clear action and one optional reason. | Which people and how much the decision covers. |
| Filters and new request | Seven filter options or six category options, one icon and outline apiece. Two dates or two entry fields. | One selected filter, live result count or cost, cancel and one commit. | How many rows will match, or what Maya will submit. |
| Reports and Overview | Eight employee bars or five category bars with a value and share each. | One total, one scale, one scope note. | Compare contributions to requested dollars. The bar lengths encode the data. |
| Empty views | Zero list rows. One receipt icon, explanation and recovery action per view. | One way forward, either a new expense or a reset. | Recover the list or start the first request. |

## What I cut

| Device | Review → polish | What carries the meaning |
|---|---|---|
| Status chips in All requests | 8 → 0 | Every row has its own submitted date. Pending is plain text. A quiet check marks each positive decision. Hannah's rejection is the only red status. |
| Visible "Approved" labels in All requests, including the filter | 3 → 0 | The filter says Accepted. The original value stays in the record, accessible name and CSV. A single search result still identifies its status. |
| Repeated status text in the pending list | 0 → 0 | The tab already names this set. I also removed the 1 redundant chip in the decision panel. |
| Count pills, summary seams and simultaneous totals | 4 → 0, 3 → 0, 4 → 1 | Plain counts stay visible. The current set's sum shares the amount edge. Switching sets reveals the other sums. Desktop hover or keyboard focus also previews them. |
| Initials, trailing arrows and internal rules in the eight desktop rows | 8 → 0, 8 → 0, 7 → 0 | Names and purposes share a column. Every row opens. Hover and keyboard focus underline the name. |
| Bold row names and amounts in the five-row desktop queue | 10 → 2 | Only the open employee and amount use weight 600. Other names and amounts use 500. |
| Row accent bars in a two-person selection | 2 → 0 | Checkboxes and a neutral background identify the group. A single lavender wash marks the open expense when nothing is checked. |
| Disabled checkboxes in the mixed list | 3 → 0 | Only the five actionable requests offer selection. All names keep the same left edge. |
| Outlined, shadowed regions in the queue | 3 → 0 | The page is white. A pale surface sets the decision apart. One rule separates the desktop headings and records. |
| Category tile outlines and icons | 7 → 0 in filters, 6 → 0 on the form | Labeled radio controls keep the choices and keyboard behavior. The selected option takes the accent. |
| Purple bars at rest | 5 → 0 in Overview, 8 → 0 in Reports | Length, share and exact dollars carry the comparison. The targeted bar changes color on hover or focus. |

## Spacing and alignment

I measured the controls and text in Chrome after each layout pass. The first pass left Name 3 px to the right of its values because its button centered a short word. The invisible padding on Reject also mattered. Its box had lined up but its label missed the amount by 12 px.

| Measurement in CSS px | Review | Polish |
|---|---:|---:|
| Maximum work area | 1280 | 1248 |
| Queue / gap / decision width | 856 / 24 / 400 | 816 / 48 / 384 |
| Desktop top padding / title gap | 32 / 24 | 24 / 16 |
| Both regions' top edge | 251 | 145 |
| Desktop first row top | 370 | 298 |
| Desktop row height, Pending | 88–89 | 72 |
| Desktop row height, All requests | 100–101 | 72 |
| Bottom of the eighth desktop row | 1176.9 | 874 |
| Desktop panel height for Priya | 426 | 357.6 |
| Name header / employee left edge at 1440 | 704.5 / 181 | 140 / 140 |
| Amount header / amount right edge at 1440 | 911 / 889 | 912 / 912 |
| Panel amount / Reject label left edge at 1440 | 985 / 997 | 984 / 984 |
| Phone navigation height | 64 | 56 |
| Phone status controls height | 147.4 | 44 |
| Phone first row top | 427.4 | 289 |
| Phone row height, All requests | 141.2–164.6 | 96 |
| Phone name / amount edges | 61 / 361 | 48 / 374 |
| Phone detail sheet height for Priya | 415 | 365.6 |

The region widths leave 48 px between the list and decision, twice the 24 px panel inset. The panel groups sit 24 px apart with 8 px between related facts. Rows pair name and purpose with 4 px inside the pair and at least 12 px padding above and below. On phones the 18 px checkbox still has a 44 px target. Long entries can grow vertically.

| Viewport, light | List edges | Heading and value edges | Decision edges |
|---|---|---|---|
| 1440 × 900 | 96–912 px | Name 140 px, category 544 px, date 672 px, amount ends at 912 px | 960–1344 px, content 984–1320 px |
| 1920 × 1080 | 336–1152 px | Name 380 px, category 784 px, date 912 px, amount ends at 1152 px | 1200–1584 px, content 1224–1560 px |
| 390 × 844 | 16–374 px | Name, description and category start at 48 px. Amount and date end at 374 px. | Sheet 0–390 px, content 16–374 px |

## Checks and limits

I checked the opening view, all eight rows, a single match, two selected requests, details, filters, rejection, submission, empty results, personal requests and both reports. At small scale the colored action in the decision panel stands out first. The phone keeps five pending rows visible before the first scroll.

I used pointer input for sort, status, selection and approval. I used Tab, Enter, Escape and Space to open and close filters and select a row. I checked the $1,575.00 group, rejection with a reason, undo, filtered CSV contents, failed saves, retry, a new personal request and reload. A seven-digit amount and 180 unbroken characters stayed inside the page. I read Sofia's single result in Chrome's accessibility tree at all three widths. It includes her description, category, amount, date and the original status.

The app remains a light-only, local demo. I didn't use a physical phone or a screen reader. The accessibility tree check covers the accessible name, not spoken behavior.

I would remove the second My requests link in the desktop account popover because the same destination sits in the top navigation. I kept it available in this pass.
