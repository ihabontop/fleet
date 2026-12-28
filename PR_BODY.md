<!-- Add the related story/sub-task/bug number, like Resolves #123, or remove if NA -->
**Related issue:** Resolves #56503

On **Software > Add software**, adding a Fleet-maintained app or a custom package keeps going after you leave the page. When the request finished, the page that had started it still called `router.push` to the software title, so you were pulled away from wherever you were by then and lost what you were typing.

`FleetMaintainedAppDetailsPage` and `SoftwareCustomPackage` now keep an `isMountedRef` (same shape as the one in `GoogleConditionalAccessModal`) and only go to the software title while they are still mounted. The cache invalidations and the toast are unchanged, so after leaving you stay where you are and still see "successfully added". On the Fleet-maintained app page this also covers the path where the app is added but its patch policy fails: you get that error toast without being moved.

`FleetMaintainedAppDetailsPage` now also calls `useBlockNavigation` while its "Add software" modal is up, so closing or reloading the tab during the add shows the browser's leave warning, as Custom package already does.

Two things to check:

- **What counts as "left".** I went with "the page that started the add is no longer on screen". Pressing Back from a Fleet-maintained app lands on the Fleet-maintained list, which is still under Add software. With this PR you stay on that list and get the toast. The issue lists the Back button as leaving, and that list is where you may already be opening another app. If you'd rather keep the redirect anywhere under `/software/add`, I can check the current path instead.
- **Not covered.** Once you've left the page, the leave warning is gone, because the hook lives in the page. Closing the tab at that point drops the request without a warning. That's how Custom package behaves today. Keeping the warning after leaving would mean tracking the add above the page, which I left out of this fix.

# Checklist for submitter

- [x] Changes file added for user-visible changes in `changes/`, `orbit/changes/` or `ee/fleetd-chrome/changes`.
  See [Changes files](https://github.com/fleetdm/fleet/blob/main/docs/Contributing/guides/committing-changes.md#changes-files) for more information.

## Testing

- [x] Added/updated automated tests
- [x] QA'd all new/changed functionality manually

**Automated.** Six tests in the two existing test files. Four fail on `main` and pass with the fix:

- `FleetMaintainedAppDetailsPage`: stays where the user is when the add finishes after they left the page; same when patch policy creation fails after they left; warns before the tab is closed or reloaded while the add is in progress.
- `SoftwareCustomPackage`: stays where the user is when the upload finishes after they left the page.

The other two are controls that pass on both: each page still goes to the added software when the add finishes on the page. "Left the page" is an unmount while the add request is held open.

**Manual.** Local dev server built from `main` at d9b926c41 (`fleet serve --dev --dev_license`), global admin, one fleet. A Playwright script on headless Chromium loads the Software page once and then only navigates inside the app, so Back is handled by the router. It ran against the frontend built from `main`, then from this branch.

- Custom package: a real upload of a small `.deb`. The script holds the request for 6 seconds before passing it on to the server.
- Fleet-maintained app: my test machine can't download vendor installers, so the script answers `POST /software/fleet_maintained_apps` itself after 6 seconds, with the ID of a title that exists or with a 400. These runs exercise the frontend only.

| While the add is in progress | `main` | This PR |
| --- | --- | --- |
| Fleet-maintained app: Back, **Reports > Add report**, type a query | Taken to the software title, query lost | Stay on New report, query kept, success toast |
| Same, and the add fails | Stay on New report, error toast | Same |
| Same, with a patch policy that fails to be created | Taken to the software title, with the "Software was added, but…" toast | Stay on New report, same toast |
| Fleet-maintained app: stay on the page | Taken to the software title, success toast | Same |
| Fleet-maintained app: leave warning on tab close or reload | Off | On during the add, off before and after |
| Custom package: Back, **Reports > Add report**, type a query | Taken to the software title, query lost | Stay on New report, query kept, success toast |
| Custom package: Back, wait on the Software page | Taken to the software title | Stay on the Software page, success toast |
| Custom package: stay on the page | Taken to the software title, success toast | Same |
| Custom package: leave warning on tab close or reload | On during the upload | Same |

Also with this PR only:

- Fleet-maintained app, Back and wait on the Fleet-maintained list: you stay on the list and see the success toast.
- Back, then Forward before the add finishes, on both pages: a fresh copy of the page is on screen, without the progress modal. When the add finishes you stay on it and see the success toast.

Checks:

- Jest: the two files (12 tests), then all of `frontend/pages/SoftwarePage/SoftwareAddPage` and `useBlockNavigation` (12 suites, 92 tests) pass.
- `prettier --check` is clean on the four files, `eslint` reports nothing on the two folders, `tsc --noEmit` passes. Local runs used Node 22 instead of the repo's Node 24.
- Chromium only: the change is in whether the app navigates, not in layout.

## AI

**AI:** Claude Code (not disclosed)

The session this was produced in does not allow writing the model ID into a PR; the commit's `Co-Authored-By` trailer names the model. The fix, the local QA and this description were produced with Claude Code, acting on the PR author's behalf.

## Frontend

- [x] Attached a screenshot or screen recording of each user-visible change. For changes to existing UI, show the before and after.

Both pairs show the moment the add finishes, after Back and a query typed in **Reports > Add report**. "Before" is `main`, "After" is this PR.

Custom package (real upload):

![Custom package upload finishing after the user left the page, before and after](https://raw.githubusercontent.com/ihabontop/fleet/0b0ac87b832913d63da026c022b135ba32856e26/1-custom-package-upload-finishes-after-leaving.png)

Fleet-maintained app. The add request is answered by the test script with the ID of an existing title, which is why "Before" lands on a title named `qa-anchor`:

![Fleet-maintained app add finishing after the user left the page, before and after](https://raw.githubusercontent.com/ihabontop/fleet/0b0ac87b832913d63da026c022b135ba32856e26/2-fleet-maintained-app-add-finishes-after-leaving.png)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_014ysP39X1gPR2y4UcFFipRo
