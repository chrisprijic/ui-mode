# ui-mode polish: Acme Spend approvals

`playbooks/polish.md`, run on `after/index.html`. The result is `polished/index.html`: the same eight requests and the same features, with less on screen competing for the lead's attention.

![Polished, 1440 px, light](shots/polished-1440-light.png)

## Focus

| Area | The one thing to notice |
|---|---|
| Nav | which page this is |
| List | the request under review, then any request over policy |
| Panel | "Approve $47.93" |

## What got cut

Counted on the default 1440 px view, before and after.

| Device | Before | After | What carries the meaning now |
|---|---|---|---|
| Chips | 13 | 1 | "Over by $26.40" keeps its chip because it changes the decision. Status moved to the group headings, and category is plain text. |
| Accent bars | 3 | 0 | The selected row has an outline. The current page has a fill and heavier text. The employee's note is a plain paragraph. |
| All-caps labels | 1 | 0 | "Note from Ellis" in sentence case |
| Colored text and icons | 8 | 2 | Only the policy warning and "Return…" are colored |
| "$4,112.93" (the waiting total) | 2 | 1 | The summary line |

A few more cuts don't show up in a count:
- "Within policy" was a filled box on every request that passed. It's plain text now, and only a problem gets the box.
- The receipt was a card in a well in a card. It's one slip on the panel.
- The four-step progress track is gone from waiting requests, where the date and "Goes to Finance, then gets paid" already say it. Decided requests keep it, because that's where people ask what happened next.

## Why "Approved" could go from the rows

The first try removed the word and left the heading as "Recently decided". Searching for "Sofia" then showed one row with a date and nothing to say it was approved, so it failed the alone test. Splitting the group into "Returned" and "Approved" fixed that, and "Returned" stopped needing a badge too. Screen readers hear "Approved Nov 18" on the row itself.

## What moved

| Where | Before | After |
|---|---|---|
| Amounts and dates, right edge (1440) | x 971, 53 px short of the list edge | x 1024, shared with the search field and "Export CSV" |
| "Export CSV" label, right edge | x 1008 | x 1024, on the same line as the summary |
| Checkboxes, left edge (1440) | x 285 | x 272, shared with the page title |
| Headings and avatars (1440) | x 317, inside a card | x 300, no card |
| Gap between groups | 0 px, split by a gray band | 48 px, no band |
| Row height (1440) | 64 and 65 px | 64 px |
| Checkbox, left edge (390) | x 14, title at x 16 | x 16 |
| Heading and avatar (390) | x 48 and x 44 | both x 44 |
| Checkbox and avatar centers (390) | 6 px apart, 18 px on the row with a chip | level |
| Filter width when counts load | grew 25 px | doesn't move |

The 53 px hole on the right was space held for an approve button that only appears on hover. It now floats beside the amount.

## Checked

- 1440×900 and 390×844 in light and dark, plus 900×900 and 1920×1080 in light.
- Loading, empty, search, bulk selection, return form, over policy, approved, returned, and a 39-character name with a $1,234,567.89 amount.
- 14 scripted checks: approve, undo, return, bulk approve, filters, arrow keys, and the text a screen reader gets for each row.
- Text on its new backgrounds is 5.06:1 or better.
- The loading skeleton's rows land on the same y as the real ones.

## Suggestions, not applied

- Drop the sidebar count or the one on the "Waiting" filter. They say the same number on this page, but the sidebar's is useful from other pages.
- Rethink the grouping if the list ever sorts by amount. Without headings, status needs a plain text column.

## Not checked

- No screen reader, touch device, or 200% zoom.
- Nobody who approves expenses has used it. Ask three to five of them whether Sofia's request was approved, and when. If they hesitate, the rows lost too much.
