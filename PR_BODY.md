<!-- Add the related story/sub-task/bug number, like Resolves #123, or remove if NA -->
**Related issue:** Resolves #55162

In **Settings > Integrations > Ticketing**, closing the "Add ticket destination" modal while it shows "Testing connection" doesn't abort the request. When the connection test failed afterwards, the `.catch` of `onAddSubmit` in `TicketDestinations.tsx` still called `notify.error`, so the error toast showed up on a page with no modal.

The handler now drops a failure that arrives after the modal it was submitted from is closed, or after the page is left. This is "Failures on a closed modal are dropped silently — no toast, no re-open" from `frontend/docs/patterns.md`, and what `GoogleConditionalAccessModal` does with its `isMountedRef`. Here the request is sent by the parent and not by the modal, so the ref is in the parent: the cleanup of an effect that runs while the modal is open sets it, and a new submission resets it.

Not changed:

- The success path. A connection test that succeeds after the modal is closed still adds the destination, refreshes the table and shows its "Successfully added" toast. I can drop that toast too, as `GoogleConditionalAccessModal` does, if you prefer.
- A failure that arrives while the modal is open still toasts and brings the form back.

# Checklist for submitter

- [x] Changes file added for user-visible changes in `changes/`, `orbit/changes/` or `ee/fleetd-chrome/changes`.
  See [Changes files](https://github.com/fleetdm/fleet/blob/main/docs/Contributing/guides/committing-changes.md#changes-files) for more information.

## Testing

- [x] Added/updated automated tests
- [x] QA'd all new/changed functionality manually

**Automated.** `TicketDestinations` had no test file, so this adds one with two tests. `drops the toast of a connection test that fails after the modal is closed` fails on `main` and passes with the fix. It closes the modal with Escape, reopens it and only then lets the request fail: the reopened modal shows the form again once the late failure was handled, which gives the test something to wait for. It ends with a second attempt to check that its failure is still reported. `toasts when the connection test fails while the modal is open` is the control and passes on both.

**Manual.** Local dev server built from `main` at fcecafbe (`fleet serve --dev --dev_license`). As suggested in the issue, the destination URL pointed at a local listener that accepts the connection, never answers the TLS handshake and closes after 6 seconds, so "Testing connection" stays up for 6 seconds before the server answers `400 Bad request`. A Playwright script on headless Chromium signs in as a global admin, submits the Jira form, acts while "Testing connection" is displayed, then watches for toasts for 10 seconds. It ran against the frontend built from `main`, then from this branch.

| While "Testing connection" is displayed | `main` | This PR |
| --- | --- | --- |
| Close the modal with Escape | Error toast about 6 seconds later | No toast |
| Close the modal with the X | Error toast about 6 seconds later | No toast |
| Leave the page with the browser's Back button | Error toast on the other page | No toast |
| Close the modal with Escape, then reopen it | Reopened modal shows "Testing connection", then the error toast and the form | Reopened modal shows "Testing connection", then the form, no toast |
| Leave the modal open | Error toast, form is back | Error toast, form is back |

- Same result with a local HTTPS server that answers the Jira project request with a 401 after 6 seconds: error toast after Escape on `main`, none with this PR.
- With that server answering 200 after 6 seconds and the modal closed with Escape, `main` and this PR behave the same: the destination is added, the table shows it and the "Successfully added" toast appears.
- With this PR, after a failure was dropped, a new attempt from a reopened modal that is left open still shows its error toast.
- Zendesk destinations go through the same handler. I did not exercise them against a server: the Zendesk client only connects to `<subdomain>.zendesk.com`, so it can't be pointed at a local listener.
- Not covered: a failure that lands during the modal's 100 ms close animation still toasts, because the parent only learns that the modal is closed when `onExit` runs at the end of the animation.
- Jest: the new file, then all of `frontend/pages/admin/IntegrationsPage` (56 suites, 463 tests) pass. `prettier --check` is clean on the two files and `tsc --noEmit` passes. `eslint` reports no error on them; its two `react-hooks/exhaustive-deps` warnings on `TicketDestinations.tsx` are already there on `main`. Local runs used Node 22 instead of the repo's Node 24.
- The manual QA above was done on `main` at fcecafbe. The branch was then rebased onto f4889da0 and the Jest, Prettier, ESLint and `tsc` runs were repeated there. The six commits in between change nothing under `frontend/`, so I did not repeat the browser runs.
- Chromium only: the change is in whether a toast is shown, not in layout.

## AI

**AI:** Claude Code (not disclosed)

The session this was produced in does not allow writing the model ID into a PR; the commit's `Co-Authored-By` trailer names the model. The fix, the local QA and this description were produced with Claude Code, acting on the PR author's behalf.

## Frontend

- [x] Attached a screenshot or screen recording of each user-visible change. For changes to existing UI, show the before and after.

**Settings > Integrations > Ticketing**, a few seconds after the modal was closed with Escape during "Testing connection", once the connection test has failed. "Before" is `main`, "After" is this PR.

![Ticketing page after the Add ticket destination modal was closed during Testing connection, before and after](https://raw.githubusercontent.com/ihabontop/fleet/83377039e114cec1091cdb05a262174567a99358/1-ticket-destination-toast-after-close.png)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_014ysP39X1gPR2y4UcFFipRo
