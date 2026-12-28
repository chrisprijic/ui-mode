# The same screen from two models

Astra 6.3 and Opus 5.6 each built the Acme Spend approvals page, reviewed it, and polished it. The
company, people, and expenses are fictional.

## Astra 6.3

![Astra 6.3: illustrated summary cards and a chip on every row, then a queue beside a decision panel, then a plain list with one tinted row](shots/astra-6.3-stages-1440.png)

| Stage | Page | Notes |
|---|---|---|
| Create | [page](astra-6.3/1-create/index.html) | one shot, no skill |
| Review and fix | [page](astra-6.3/2-review/index.html) | [10 findings](astra-6.3/2-review/review.md) |
| Polish | [page](astra-6.3/3-polish/index.html) | [what it cut and measured](astra-6.3/3-polish/polish.md) |

Its review noticed that Maya could approve her own expense, and that a bulk approval never showed its
total. After polish, rows went from about 100 px to 72 px and all eight requests fit on a 1440 x 900
screen.

It also went somewhere the skill didn't ask it to. To get rid of a repeated "Approved", it renamed the
filter to "Accepted" and marked those rows with a small check.

![Astra 6.3 on a phone, all three stages](shots/astra-6.3-stages-390.png)

## Opus 5.6

![Opus 5.6: four summary cards and buttons on every row, then a grouped queue beside a detail pane, then a list with status only in its headings](shots/opus-5.6-stages-1440.png)

| Stage | Page | Notes |
|---|---|---|
| Create | [page](opus-5.6/1-create/index.html) | one shot, no skill |
| Review and fix | [page](opus-5.6/2-review/index.html) | [16 findings](opus-5.6/2-review/review.md) |
| Polish | [page](opus-5.6/3-polish/index.html) | [what it cut and measured](opus-5.6/3-polish/polish.md) |

Its review caught a bulk total that included money already approved, Reject buttons cut off at 1024 px,
and four menu items that went nowhere. The rebuilt pane also says what approving does to that category's
spend. After polish, status appears once per group, in the heading.

Two bugs are still there. Decisions are lost on reload, and keyboard focus is lost after an undo. The
review also never listed the broken search in the first version, though the rebuild fixed it.

![Opus 5.6 on a phone, all three stages](shots/opus-5.6-stages-390.png)

## Counts

Create, then review, then polish. The first three rows count the screens in the 1440 px strips above,
with all eight requests showing.

| | Astra 6.3 | Opus 5.6 |
|---|---|---|
| Outlined boxes | 4, 3, 0 | 5, 3, 1 |
| Divider lines | 10, 15, 2 | 12, 14, 1 |
| Badges, pills, and initials | 25, 23, 0 | 22, 26, 0 |
| Review findings | 10 (6 high, 4 medium) | 16 (5 high, 9 medium, 2 low) |

Review fixed what was wrong and left the clutter about where it was. Polish is what cleared it.

On both polished pages, search, approve, undo, bulk approve, and export work, and no text is under 4.5:1.
Astra's page never scrolls sideways from 320 to 1440 px. Opus's is 1 px too wide at 360 px, and up to
16 px too wide in a desktop window of 360 to 375 px whose scrollbar takes up space.

## How it was run

Both models ran at high reasoning effort with the same prompts, using an earlier draft of the polish
playbook. The create prompt told them to load no skill or design guide. The first Opus attempt picked up
personal design notes anyway, so it was thrown out and rerun with one more line telling it to ignore
them.

That leaves one run per model, which shows what the stages do. It doesn't rank the models. The pages and
notes are the models' own, minus links to screenshots that aren't included here.
