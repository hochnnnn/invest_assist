# GitHub issue tracker

Track issues and specs in GitHub Issues for `hochnnnn/invest_assist`. Use the GitHub CLI.

- Verify the target with `gh repo view --json nameWithOwner` before publishing.
- Publish with `gh issue create --title "<title>" --body-file "<path>"`. Use `--body-file` for multiline text.
- Fetch a ticket with `gh issue view <number> --json number,title,body,labels,comments`.
- Filter tickets with `gh issue list --state <state> --label "<label>"`.
- Use `gh issue comment <number> --body-file "<path>"` for comments and `gh issue edit <number> --add-label "<label>"` or `--remove-label "<label>"` for label changes. When closing an issue, post the reason and run `gh issue close <number>`.
- Use GitHub sub-issues and issue dependencies for parent and blocker relationships. Use `gh issue edit <parent> --add-sub-issue <child>` and `gh issue edit <child> --add-blocked-by <blocker>` on supported CLI versions. If those relationships are unavailable, record them in the child body as `Part of #<parent>` and `Blocked by: #<blocker>`. A ticket is unblocked when every blocker is closed.

**PRs as a request surface: no.**

## Wayfinding

For `/wayfinder`, record progress in one parent issue and track individual tasks as sub-issues. If sub-issues are unavailable, list the children in a task list in the parent issue. Pick the first open, unassigned and unblocked ticket in map order. Assign it before work, then comment with the resolution, close the ticket and record the outcome in the parent issue.
