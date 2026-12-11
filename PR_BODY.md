<!-- Add the related story/sub-task/bug number, like Resolves #123, or remove if NA -->
**Related issue:** Resolves #57627

Layout fixes for the two tables in **Controls > Variables**. CSS only, all in `frontend/pages/ManageControlsPage/Variables/_styles.scss`.

- **Actions column.** The shared `DataTable` styles give `th.actions__header` a fixed 99px content width, sized for an actions dropdown. The Global variables table renders two small icon buttons instead (60px for Copy + Delete), so the right-aligned buttons left 39px of empty space on their left. `width: 1%` on the cell lets the column shrink to its content.
- **Created / Updated column.** `white-space: nowrap` keeps the relative timestamp on one line.
- **Name and Variable columns** (second commit, added on December 11). A one-line date is 30 to 60px wider than a wrapped one with the test data. With the two rules above alone, the table started to scroll sideways, and the row actions left the view, at wider windows than on `main` (see the table below). These cells already truncate with a tooltip, but as flex boxes they hold their column at the full text width, up to the `w250`/`w400` cap. Making them a grid with a `minmax(0, max-content)` track lets those columns shrink first. The table still scrolls once they have nothing left to give, and nothing changes while the table fits. In Custom host vitals only Name shrinks: the `$FLEET_HOST_VITAL_<id>` token is short and ends with the ID.

The issue suggested checking the **Custom host vitals** tab in the same pass. It had the same problems (Updated wrapping to 3 lines, and a smaller 7px gap in the Actions column), so the rules cover both tables.

One difference from the snippet in the issue: `white-space: nowrap` on the actions cell is left out. The buttons sit in a flex container that does not wrap, and the measurements were identical with and without it. Happy to add it if you prefer.

The second commit goes beyond the issue. The issue asks to let the table overflow horizontally rather than wrap the date when it cannot fit, and that still holds. The columns that truncate now give way first, so the table fits longer before it scrolls. If you would rather keep this PR to the issue's snippet, I will drop that commit and propose it separately.

Related: #56390 reports the same page with a 255-character name (time on 3 lines, row actions cut off). With this PR and that data, the time stays on one line and both tables fit down to a 1024px window. I did not mark it as resolved because its expected behavior is still TODO.

# Checklist for submitter

- [x] Changes file added for user-visible changes in `changes/`, `orbit/changes/` or `ee/fleetd-chrome/changes`.
  See [Changes files](https://github.com/fleetdm/fleet/blob/main/docs/Contributing/guides/committing-changes.md#changes-files) for more information.

## Testing

- [x] QA'd all new/changed functionality manually

How it was checked:

- Local dev server built from this branch (`fleet serve --dev --dev_license`), with four global variables and three custom host vitals, one of each with a 255-character name. Measured again with the long-name rows removed from the table.
- Headless Chromium driven by a Playwright script, signed in as a global admin. It measures the table wrapper, the columns, the date and the action buttons at 11 viewport widths from 1920px to 768px, on both tabs. `main` and the first commit are reproduced in the same build by overriding the later rules. A real build of `main`'s stylesheet gave the same numbers at the widths I compared.

| Table, data | `main` | First commit only | This PR |
| --- | --- | --- | --- |
| Global variables, one 255-character name | Date on 3 lines at ≤1280px. Actions clipped at 1200px, all out of view at ≤1100px | Date on 1 line. Scrolls from 1280px. Half of the actions out of view at 1241px, all at ≤1200px | Date on 1 line. Fits down to 900px. 5px of scroll at 768px, nothing clipped |
| Global variables, short names | Date on 2 to 3 lines at ≤1100px. Actions all out of view at ≤900px | Date on 1 line. Half of the actions out of view at 1024px, all at ≤900px | Date on 1 line. Fits down to 900px. 4px of scroll at 768px, nothing clipped |
| Custom host vitals, one 255-character name | Date on 2 to 3 lines at ≤1100px. Actions clipped at 1024px, all out of view at ≤900px | Date on 1 line. Actions clipped at 1100px, 6 of 9 out of view at 1024px, all at ≤900px | Date on 1 line. Fits down to 1024px. Last button clipped by 21px at 900px, all out of view at 768px |
| Custom host vitals, short names | Date on 3 lines at ≤900px. Actions clipped at 900px, all out of view at 768px | Date on 1 line. 2 of 6 actions out of view at 900px, all at 768px | Date on 1 line. Fits down to 1024px. 15px of scroll at 900px, nothing clipped. 4 of 6 out of view at 768px |

"Out of view" means reachable only by scrolling the table sideways. At every width measured, this PR scrolls as much as `main` or less, and never hides more buttons. The page itself never gets a horizontal scrollbar.

- Actions column, same as with the first commit: 147px → 108px in Global variables (39px of empty space gone), 147px → 140px in Custom host vitals (7px gone).
- Signed in as a fleet-level admin, who only gets the Copy button: no scroll from 1440px down to 900px in the four cases above.
- Tooltips: at 1024px and 1440px, every truncated Name or Variable cell shows its tooltip with the full text on hover, and the cells that are not truncated show none (28 cells checked). The date tooltip still shows.
- Wide windows: at 1920px, 1440px and 1366px, the Name and Variable cells' boxes are identical with and without the second commit.
- Firefox 162 and WebKitGTK 2.52.6 agree with Chromium at the same 11 widths: date on one line, no scroll at ≥1024px, and the same figures within 5px below that (one visible difference: at 768px WebKitGTK hides all 6 actions of the short-name Custom host vitals table instead of 4). That check ran on a static copy of the rendered page (same DOM and compiled CSS), not on the live app. Safari itself was not available.
- Limits of the second commit:
  - The shared truncated cell decides when it mounts whether it needs a tooltip. A name that only becomes truncated because the window was resized after loading gets its tooltip on the next load (checked: load at 1440px, resize to 1024px). From reading the code, the Reports name column has the same limit below 990px.
  - When the window is narrow enough, short names and tokens are shortened too (`$FLEET_SECRET_API_T…` at 1024px in the third image).
- No automated test added: this is layout-only CSS, which Jest/jsdom does not compute. The existing suites for both tabs pass (2 suites, 21 tests), `prettier --check` is clean on the stylesheet, and `eslint` reports nothing in the page's folder. Local runs used Node 22 instead of the repo's Node 24.

## AI

**AI:** Claude Code (not disclosed)

The session this was produced in does not allow writing the model ID into a PR; the commits' `Co-Authored-By` trailers name the model. The fix, the local QA and this description were produced with Claude Code, acting on the PR author's behalf.

## Frontend

- [x] Attached a screenshot or screen recording of each user-visible change. For changes to existing UI, show the before and after.

In each image, "Before" is `main` and "After" is this PR.

**Global variables at 1440px: Actions column**

![Global variables at 1440px, before and after](https://raw.githubusercontent.com/ihabontop/fleet/da9a9ef88dc2a2ab34f9c2e6606bde763c3a44fe/1-global-variables-1440px-actions-column.png)

**Global variables at 1280px, with a 255-character name: Created column**

![Global variables at 1280px with a long name, before and after](https://raw.githubusercontent.com/ihabontop/fleet/da9a9ef88dc2a2ab34f9c2e6606bde763c3a44fe/2-global-variables-1280px-long-names.png)

**Global variables at 1024px, same data: Created column and row actions**

![Global variables at 1024px, before and after](https://raw.githubusercontent.com/ihabontop/fleet/da9a9ef88dc2a2ab34f9c2e6606bde763c3a44fe/3-global-variables-1024px.png)

**Custom host vitals at 1024px, with a 255-character name: Updated column and row actions**

![Custom host vitals at 1024px, before and after](https://raw.githubusercontent.com/ihabontop/fleet/da9a9ef88dc2a2ab34f9c2e6606bde763c3a44fe/4-custom-host-vitals-1024px.png)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_014ysP39X1gPR2y4UcFFipRo
