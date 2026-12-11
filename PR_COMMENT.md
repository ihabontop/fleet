I pushed a second commit (a2f63a7f) and updated the description.

Re-testing with 255-character names, the data used in #56390, I measured that the first commit alone made the tables scroll sideways at wider windows than on `main`, so the row actions left the view sooner. In Global variables they started to go out of view at 1241px instead of 1100px. The second commit lets the Name and Variable columns, which already truncate, give up their width first. With that data, both tables now fit down to a 1024px window and the date stays on one line.

This goes one step beyond the snippet in the issue. If you prefer to keep this PR minimal, I will drop that commit and propose it separately. The numbers, the limits and the new screenshots are in the description.

CI: `Run Scorecard on PR` failed on this commit before it reached the code. Its install step got no version from the GitHub API, so the Scorecard download returned 404. The other 23 checks finished without a failure. I cannot re-run it from a fork.

> Posted with Claude Code on behalf of the PR author.
