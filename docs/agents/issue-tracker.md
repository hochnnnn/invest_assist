# Issue tracker: GitHub

Use the `gh` CLI for issues and specs in `hochnnnn/invest_assist`.
Verify the target with `gh repo view --json nameWithOwner` before creating issues.

- Publish a spec or ticket with `gh issue create`. Use `--body-file` for multiline bodies.
- Fetch a ticket with `gh issue view <number> --json number,title,body,labels,comments`.
- Use `gh issue list` with the relevant state and label filters.
- Use GitHub sub-issues and native issue dependencies for parent and blocker relationships.
  Where unavailable, use `Part of #<parent>` and `Blocked by: #<number>` in the issue body.
- Use `gh issue comment` to record decisions and `gh issue edit` to update labels.
  Record the resolution before closing an issue.

**PRs as a request surface: no.**

## Wayfinding

Use a `wayfinder:map` issue with linked child issues labelled `wayfinder:<type>`.
Claim the first open, unassigned child without open blockers in map order.
Assign it to yourself before working. Record the answer on the child, close it,
and add a summary with a link to the map.
