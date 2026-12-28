# ui-mode

Agent skills for UI work. Each skill lives in `skills/<name>/` with its own `SKILL.md`, the
layout the [`skills` CLI](https://github.com/vercel-labs/skills) discovers.

> [!IMPORTANT]
> **In active development, not yet stable.** Principles, token values, tell IDs, and playbook
> steps can change between commits, and `npx skills update` takes whatever is on `main`. To
> hold a version, pin a commit or tag (see [Install](#install)).

| Skill | What it does |
|---|---|
| [`ui-mode`](skills/ui-mode/README.md) | UI design mode: `/ui-mode build` designs and builds a UI in 13 checked steps; `/ui-mode review` audits a real UI and returns ranked findings with concrete fixes; `/ui-mode polish` cuts the noise from a working UI and re-measures its spacing. |

## Example

One expense-approvals screen, taken through three stages. The product, company, and people are
fictional, and every page, log, and screenshot for this run is in
[`examples/expense-approvals`](examples/expense-approvals).

### 1. Create

[`before/`](examples/expense-approvals/before/index.html) is the kind of page a model writes in one
shot, without ui-mode.

![Created: gradient header, emoji icons, four KPI cards, and a table with three solid buttons per row](examples/expense-approvals/shots/before-1440-light.png)

### 2. Review and fix

`/ui-mode review` found 65 of the 124 tells it had at the time and grouped them into
[15 ranked findings](examples/expense-approvals/review.md). `/ui-mode build` then
[fixed them](examples/expense-approvals/build.md).

![Reviewed and fixed: a queue grouped by status beside a review panel with the receipt, the policy check, and one "Approve $47.93" button](examples/expense-approvals/shots/after-1440-light.png)

| The review found | The fix |
|---|---|
| The lead approves money without seeing a receipt, limit, or note | A review panel with all three |
| "Reject all pending" rejects $4,112.93 across five people at once | Gone. Each return asks for a reason |
| At 390 px the table runs off the edge | Stacked rows, with the panel as a sheet |
| 19 solid buttons on the first screen, Reject as loud as Approve | One solid button, "Approve $47.93" |
| White on the green Approve button is 2.28:1 | 5.20:1 |

An outside review then caught two bugs the self-review missed (focus escaping the mobile sheet, a
dropped return message). Both are fixed and in the build log.

### 3. Polish

Nothing was broken any more, but every row still wore a badge. `/ui-mode polish`
[cut the noise and re-measured the spacing](examples/expense-approvals/polish.md) without removing a
feature.

![Polished: rows show only a date, status sits in the group headings, and one chip marks the request over policy](examples/expense-approvals/shots/polished-1440-light.png)

| | Before polish | After |
|---|---|---|
| Chips | 13 | 1, on the request that's over policy |
| Accent bars | 3 | 0 |
| Status | a badge on every decided row | the group heading: "Returned", "Approved" |
| Amounts | 53 px short of the list's right edge | lined up with the search field and "Export CSV" |
| Groups | split by gray bands | split by 48 px of space |

### Two models, same prompts

Astra 6.3 and Opus 5.6 each took the same brief through all three stages. The first page in each strip
is the model on its own, in one shot. The pages, reviews, and leftovers are in
[`examples/expense-approvals-by-model`](examples/expense-approvals-by-model/README.md).

Astra 6.3

![Astra 6.3, from create to review to polish](examples/expense-approvals-by-model/shots/astra-6.3-stages-1440.png)

Opus 5.6

![Opus 5.6, from create to review to polish](examples/expense-approvals-by-model/shots/opus-5.6-stages-1440.png)

## Install

The CLI needs Node.js 22.20 or later.

```sh
npx skills add chrisprijic/ui-mode                       # pick skills and agents interactively
npx skills add chrisprijic/ui-mode -g -a claude-code -y  # Claude Code, user-level, no prompts
npx skills add chrisprijic/ui-mode --list                # list skills without installing
npx skills add chrisprijic/ui-mode@<sha> --skill ui-mode # pin a full commit SHA or a tag
```

Swap `claude-code` for your agent (`codex`, `cursor`, and the rest of the CLI's
[supported agents](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)).
`npx skills update` pulls new versions.

Without the CLI, copy or link `skills/ui-mode` into your agent's skills folder, for example
`~/.claude/skills/ui-mode`.

## Add a skill

Create `skills/<name>/SKILL.md` with `name: <name>` (matching the folder) and `license: MIT`
in its frontmatter. Keep relative links inside the skill folder so they survive installation.

## Check

```sh
npm run check
```

Node 22 or later, no dependencies. It validates every skill, then runs the tests:

- frontmatter, relative links, and every `` `file.md` (Section) `` reference
- the counts the docs state in prose: tells, principles, build steps
- ui-mode's color tokens: WCAG contrast for each documented pairing and the sRGB gamut of the
  worked ramp, computed from the tables in `references/color.md` rather than trusted

CI runs it on every push to `main` and every pull request.

## License

[MIT](LICENSE). The skills are original writing. `skills/ui-mode/SOURCES.md` acknowledges the
works that inspired them; ui-mode is not affiliated with or endorsed by any of them, and the
license grants no rights in those works.
