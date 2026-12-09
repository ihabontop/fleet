<!-- Add the related story/sub-task/bug number, like Resolves #123, or remove if NA -->
**Related issue:** Resolves #57627

Two layout fixes for the tables in **Controls > Variables**. CSS only: one rule block in `frontend/pages/ManageControlsPage/Variables/_styles.scss`.

- **Actions column.** The shared `DataTable` styles give `th.actions__header` a fixed 99px content width, sized for an actions dropdown. The Global variables table renders two small icon buttons instead (60px for Copy + Delete), so the right-aligned buttons left 39px of empty space on their left. `width: 1%` on the cell lets the column shrink to its content.
- **Created / Updated column.** `white-space: nowrap` keeps the relative timestamp on one line. On narrow viewports the table wrapper (already `overflow-x: auto`) scrolls horizontally instead of the rows growing taller.

The issue suggested checking the **Custom host vitals** tab in the same pass. It had the same two problems (Updated wrapping to 3 lines at 900px, and a smaller 7px gap in the Actions column), so the rule covers both tables.

One difference from the snippet in the issue: `white-space: nowrap` on the actions cell is left out. The buttons sit in a flex container that does not wrap, and the measurements were identical with and without it. Happy to add it if you prefer.

# Checklist for submitter

- [x] Changes file added for user-visible changes in `changes/`, `orbit/changes/` or `ee/fleetd-chrome/changes`.
  See [Changes files](https://github.com/fleetdm/fleet/blob/main/docs/Contributing/guides/committing-changes.md#changes-files) for more information.

## Testing

- [x] QA'd all new/changed functionality manually

How it was checked:

- Local dev server (`fleet serve --dev --dev_license`) with three global variables and two custom host vitals, before and after the change.
- Headless Chromium driven by a Playwright script that measures the cells and takes screenshots at viewport widths of 1440, 1200, 1024, 900 and 768px, on both tabs.

| Table | Viewport | Before | After |
| --- | --- | --- | --- |
| Global variables | 1440px | Actions column 147px wide, 39px empty left of the buttons | 108px, no empty space |
| Global variables | 1200px to 768px | Created wraps to 2–3 lines, rows up to 64px tall | 1 line, 41px rows |
| Custom host vitals | 1440px to 1024px | Actions column 147px wide, 7px empty left of the buttons | 140px, no empty space |
| Custom host vitals | 900px and 768px | Updated wraps to 3 lines, 64px rows | 1 line, 41px rows |

- Signed in as a fleet-level admin, who only gets the Copy button: the column is 76px wide with no empty space, and dates stay on one line (checked after the change, at 1440px and 900px).
- The buttons never spill out of the cell, the date tooltip still shows on hover, and the page itself never gets a horizontal scrollbar at any of the five widths.
- Side effect to be aware of: because the date no longer wraps, the table's minimum width grows (853px → 915px for Global variables, 587px → 628px for Custom host vitals with the test data), so the scroll inside the table wrapper starts a little earlier. This is the behavior the issue asks for.
- The measurements were taken on `3990ecfb` (December 4). The Variables page and the `DataTable` styles have not changed on `main` since; the only `DataTable` change in between is a `tabIndex` tweak.
- No automated test added: this is layout-only CSS, which Jest/jsdom does not compute. The existing suites for both tabs pass (2 suites, 21 tests), and `eslint` (0 errors) and `prettier --check` are clean.
- Not tested: Firefox and Safari. Only Chromium was available.

## AI

**AI:** Claude Code (not disclosed)

The session this was produced in does not allow writing the model ID into a PR; the commit's `Co-Authored-By` trailer names the model. The fix, the local QA and this description were produced with Claude Code, acting on the PR author's behalf.

## Frontend

- [x] Attached a screenshot or screen recording of each user-visible change. For changes to existing UI, show the before and after.

**Global variables at 1440px: Actions column**

![Global variables at 1440px, before and after](https://raw.githubusercontent.com/ihabontop/fleet/b0aaa61415c478370a96f827823e59a1f0eacf62/1-global-variables-1440px-actions-column.png)

**Global variables at 1024px: Created column** (table scrolled to the right in both shots)

![Global variables at 1024px, before and after](https://raw.githubusercontent.com/ihabontop/fleet/b0aaa61415c478370a96f827823e59a1f0eacf62/2-global-variables-1024px-created-column.png)

**Custom host vitals at 900px: Updated column** (table scrolled to the right in both shots)

![Custom host vitals at 900px, before and after](https://raw.githubusercontent.com/ihabontop/fleet/b0aaa61415c478370a96f827823e59a1f0eacf62/3-custom-host-vitals-900px-updated-column.png)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_014ysP39X1gPR2y4UcFFipRo
