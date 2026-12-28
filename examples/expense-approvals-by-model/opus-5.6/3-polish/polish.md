# Polish notes

`index.html` starts from `2-review/index.html` and takes away what was marked on every row. The eight requests are unchanged.

## Focus

| Area | What Maya should notice first |
|---|---|
| Top bar | Which page she's on |
| Status tabs | The status she's looking at |
| Toolbar | The search field |
| List | The request that's open |
| Pane (sheet on phones) | `Approve $1,248.60`, then the amount |
| Bottom bar, below 1200px | `Review 5 pending` |
| Spending | The bars |

I blurred all three stages to check. In the first, eight status chips and ten row buttons compete with New request. In the second there's still a tinted tab, an amber chip and a column of red text. In the third, two things stand out: the open row and its Approve button.

## What I cut

Counts are for the main screen at 1440x900 with the first request open, unless the row says Spending.

| Device | Before | After | What says it now |
|---|---|---|---|
| Approved or Rejected on a row | 3 | 0 | The group heading |
| "37 days waiting" on a row | 5 | 0 | `Waiting 37 to 40 days` beside the Pending heading, and the exact wait in the pane |
| Category chips | 9 | 0 | Plain gray text |
| Initials in circles | 10 | 0 | The name beside them. Phones keep one, for the account |
| Approve and Reject on rows, at rest | 10 | 0 | The pane. A row shows its own pair when you point at it or tab to it |
| Lines under rows | 8 | 0 | Space |
| Filled group bars | 2 | 0 | Space and a bold heading |
| Marks on the open row | 2 (tint and left bar) | 1 (tint) | |
| Outlined category filters | 5 | 0 | Plain text. The chosen one gets the tint |
| Cards | 3 | 1 | Only the pane is a card |
| Bold text (600 weight) | 37 | 7 | |
| Colored text | 14 | 1 | Reject, in the pane |
| Colored icons | 4 | 0 | |
| The year in list dates | 8 | 0 | It comes back for any date outside this year. The pane shows the full date |
| Pending in the pane | 3 (chip, count, "Waiting on you") | 1 (`1 of 5 pending`) | |
| Share meter in the pane | 1 | 0 | The sentence already says 30% |
| Row lines on Spending | 13 | 0 | Space |
| `$0.00` on Spending | 13 | 0 | A dash |

The sentence under the Approvals title is gone, since the tabs give the count and the Pending heading gives the wait. The reject and new request dialogs lost their X because Cancel and Escape already close them.

### Where "Approved" still appears

No row shows the word. All eight show a date. It stays in these places:

- The status tab, which is a filter.
- One heading above the approved rows. Without it, searching for Sofia would return a row that doesn't say whether it was approved or rejected.
- The detail and toast for a request once it's decided, the finished state, and the Spending figures.
- Each row's screen reader name ("Sofia Lindqvist, approved"), which isn't visible.

"Decided" became two headings, Approved and Rejected, so no row needs a mark.

## Layout

Taking things out left holes, so I measured the rendered boxes and laid the page out again.

### 1440x900

| What | Before | After | Why |
|---|---|---|---|
| Content width | 1280px | 1136px | The 164px Decision column is gone |
| List column | 896px | 744px | Same |
| List to pane | 24px | 32px | There's no list card edge between them any more |
| Top of the pane | 248px | 145px | Level with the top of the list column. The status tabs moved into that column |
| Pane height | 554px | 385px | Track, meter and chips gone, and Reject sits beside Approve |
| Status tabs | 66px tall, 1280px wide | 47px tall, sized to their text | |
| Top of the first row | 394px | 336px | |
| Left edges for title, tabs, search and checkboxes | 80, 97, 97, 97 | 152 for all four | They were split by the card's padding |
| Left edges inside the list | 97, 141, 185, 487, 591 | 152, 184, 600, 688 | Heading, column label and name now share 184 |
| Right edge of the list | Dates, amounts and decisions ended at 677, 799 and 963 | Amounts end at 896, level with the last category filter | |
| Last row to next heading | 0px plus a filled bar | 32px | Twice the 16px between rows |
| Space held for row buttons | 164px | 0 | They use the free end of the Request column. The longest description ends at 455.0 and the buttons start at 455.2 |

### 390x844

| What | Before | After |
|---|---|---|
| Row height | 84 to 88px, four different heights | 56px, all the same |
| Left edges for title, tabs, search and checkboxes | 16, 33, 29, 33 | 16 for all four |
| Name | 65px | 48px |
| Amount, right edge | 361px | 374px, level with New request |
| Date | On a third line with the wait and category | Right-aligned under the amount |
| Status tabs | 139px, two rows | 47px, one row |
| Top of the first row | 510px | 336px |
| Rows visible above the bottom bar | 3 | 7 |
| Request sheet | 553px | 364px |
| Close X, right edge | 360px, 6px short of the content | 366px, on the content edge |

### Between those sizes

Below 1200px the page is one column, capped at 760px and centered. The category column now stays down to 720px, because it fits.

Gaps come from the spacing tokens. Gap sizes here are between line boxes, so the space you see between letters is a pixel or two more. The edge listing shows no near misses among edges that are meant to line up. What's left within 8px of each other is the loose end of right-aligned numbers and dates.

## Bugs I fixed on the way

- The new batch list first cut off its amounts. I saw it in a render and fixed it.
- A very long name made the phone layout 30px too wide. The checks caught it.
- Opening the phone sheet used to focus the X, which could show a stray ring and tooltip. Focus now goes to the request.

## Suggestions

I left all of these in.

- **Drop the counts on the category filters.** With eight requests they rarely change a choice.
- **Drop the row Approve and Reject.** Opening a row takes one click and shows what approving does. The row buttons skip that.
- **Move New request off this page.** Maya comes here to decide, and it's the only outlined button outside the pane.
- **Use real photos if Acme Spend has them.** Faces help people scan. Initials only repeated the name.

## Checks

- 58 behavior checks pass, with no console errors. That's the earlier set plus new ones for the dates, statuses, row buttons and dialog focus.
- No text under 4.5:1 in any captured state or theme. No sideways scroll at 320, 720, 768, 1024, 1199, 1200 or 1440. Phone targets are at least 44px. I left the name links out of that count because the whole row opens the request.
- `1-create/` and `2-review/` still match the hashes I took before starting.

I didn't test with a screen reader, on a real phone, or in Safari or Firefox. On phones, a row no longer shows its category. It's in the request sheet and the filters.
