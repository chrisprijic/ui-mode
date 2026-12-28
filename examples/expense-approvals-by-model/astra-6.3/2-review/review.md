# Expense approvals review

Maya can approve a request she filed herself, and she has to add up the amounts before she can tell how much a bulk approval covers.

I reviewed the working HTML in Chrome. The queue, request details, bulk decisions, filters, new request, My requests, Overview and Reports each start at rung 1 (Stock). The page has custom artwork, strong alignment and real interactions. Rung 2 requires consistent controls, visible outcomes and complete states on each screen. The first applicable row below gives the priority change for each screen.

## Findings by payoff

Line numbers refer to [the original HTML](../1-create/index.html).

| # | Sev | Where | Tell and fix | Principle |
|---|---|---|---|---|
| 1 | High | Approvals, My requests, details and bulk, lines 70, 85, 99–105, 119–131 | T108. A new expense belongs to Maya, yet every pending row gets decision controls. Assume team leads review other people's expenses. Give Maya's requests 0 decision controls and check ownership again when saving a decision. Keep her submissions in My requests. | Reality |
| 2 | High | Bulk bar, details, rejection and new request, lines 101, 104, 119–131 | T8, T11, T15, T95, T100. Select Priya and Tomás. Approval commits immediately with only "2 selected" visible. Rejection shows $1,575.00 but drops both names. Keep each name and amount beside the total. Put $1,575.00 on the approval button. State the 8 s undo window in advance. Record who decided and when for new decisions. Show the entered amount on submission. | Flow, Decide, Nudge, Silence |
| 3 | High | Search, status, checkboxes and forms, lines 11–16 | T29, T66. The search hint reads at 3.26:1 against white. Approved and Rejected read at 4.42:1 and 4.38:1 on their tints. Empty checkbox edges reach 1.57:1. Use tinted neutral text at OKLCH lightness 0.52, status text at 0.39 on 0.94 and outlines at 0.60 on white. Check 4.5:1 for text and 3:1 for controls. | Palette, System |
| 4 | High | Search, status totals, filters and CSV, lines 71, 89–95, 102, 133–142 | T10, T86. Search for ZZZ. The table empties while All requests still says 8. The dialog obscures the results and Export can produce a header alone. Recompute all 4 counts and totals with each query, show the matching count as filters change, name the CSV scope and disable export at 0. | Decide, Sequence |
| 5 | High | Queue keyboard path, undo and storage, lines 65, 98–108, 117–122, 143–147 | T73, T74, T75, T77. Replacing the rows discards focus. Reading saved data can silently fall back to the sample, and a failed undo save looks successful. Restore focus by request ID, draw a 2 px ring at a 2 px offset, announce changes and give failed writes a persistent retry. Pause the 8 s undo timer on focus. | Silence |
| 6 | High | Phone queue, forms and bulk, lines 14–21, 103–107 | T102, T110, T113. The checkbox is 16 px and the adjacent decision buttons are 34 × 30 px. Long totals compete with fixed artwork and nowrap controls. Give each target at least 44 × 44 CSS px. Let text wrap and pin the decision to the bottom of a sheet. Check a 7-digit amount and 40% longer text. | Reality |
| 7 | Medium | Header, summary, list and personal empty state, lines 10–15, 74–95, 102–107 | T1, T3, T18, T24, T25, T38, T41, T43, T76, T84. New request wins the page. The bell, tabs and illustrated cards repeat the queue. Rows offer equally weighted yes and no icons. Merge totals and filters into 1 status strip with end-aligned amounts. Start with 5 pending items. Give the selected request 1 solid approval button and a separate red text action. Hide all 3 zero cards and unused tools on first use. | Opinion, Intent, Emphasis, Subtract, Scan, Silence, Sequence |
| 8 | Medium | Reports and Overview, lines 16, 90–93 | T107. The bars end in curves and have no scale. The $5,277.90 includes a rejected lunch. Label the total as requested, add a zero baseline and ticks at 25% intervals, use square bar ends and open the contributing rows from each group. | Reality, Flow |
| 9 | Medium | Queue, account and forms, lines 16, 80, 104, 112, 129–136, 159–161 | T68, T83, T86. A menu icon opens details. The account button opens a blocking dialog. Six categories hide in a select. Give requests a visible way to open, use a popover for the account, show the 6 choices and give icons names and hints on focus or after 500 ms. Validate beside each field. | Scan, Sequence, Silence |
| 10 | Medium | Shared styles, lines 8–21 | T20, T49, T61, T65, T66. Type moves in half-pixel steps, spacing includes 19 px and 29 px, and similar controls use unrelated shadows and corners. Use 12/14/16/20/24 px text, a 4 px spacing unit, 8 px control corners and 5 levels of shadow cast downwards. | Type, Space, Depth, System |

## Sweep

I checked each row in order. IDs absent from a group's hit list passed or describe a surface outside this app.

| Pass | Hits |
|---|---|
| Think | T1, T3, T8, T10, T11, T15 |
| See | T18, T20, T24, T25, T29, T38, T41, T43, T49, T61, T65, T66, T68 |
| Behave | T73, T74, T75, T76, T77, T83, T84, T86, T95, T100 |
| Ground | T102, T107, T108, T110, T113 |

Clear for all other rows of T1–T124. Each group had at least one hit. The original already keeps exact cents, pairs status color with text, shows the full description in details and provides an undo action.

I inspected light mode at 1440 × 900, 390 × 844 and 1920 × 1080. I used the eight fictional records and inspected the code for ownership and storage behavior. I didn't test a physical phone, a screen reader or a live approval service. The original has no dark theme.
