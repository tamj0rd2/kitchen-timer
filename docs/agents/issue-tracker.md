# Issue tracker: GitHub

Issues and specs live in GitHub Issues for `tamj0rd2/kitchen-timer`.
Use the `gh` CLI from this repo.

## Conventions

- Create: `gh issue create --title "..." --body "..."`
  Use a heredoc for multiline bodies.
- Read: `gh issue view <number> --json number,title,body,labels,comments`
- List: `gh issue list --state open --json number,title,body,labels`
  Add label and state filters as needed.
- Comment: `gh issue comment <number> --body "..."`
- Apply/remove labels: `gh issue edit <number> --add-label "..."` /
  `--remove-label "..."`
- Close: post an explanation with `gh issue comment`, then run
  `gh issue close <number>`.

Before the first issue creation in a session, verify the target with
`gh repo view --json nameWithOwner`. It must be
`tamj0rd2/kitchen-timer`; stop and ask if it differs.
Never file issues into the skills' upstream repository.

## Relationships

Use native GitHub sub-issues and issue dependencies when available:

- Parent/child: `gh issue create --parent <parent> ...` or
  `gh issue edit <parent> --add-sub-issue <child>` (gh 2.94+).
- Blockers: `gh issue create --blocked-by <n>,<n> ...` or
  `gh issue edit <child> --add-blocked-by <blocker>` (gh 2.94+).
- If unavailable, put `Part of #<parent>` and
  `Blocked by: #<n>, #<n>` at the top of the child issue body.
- A ticket is unblocked when every blocker is closed.

## Pull requests as a triage surface

**PRs as a request surface: no.**

## Skill instructions

- “Publish to the issue tracker” means create a GitHub issue.
- “Fetch the relevant ticket” means read the GitHub issue.

## Wayfinding operations

- A map is a single issue labelled `wayfinder:map`.
- Link child tickets as sub-issues, or list them in the map's task list
  with `Part of #<map>` in each child.
- Child labels are `wayfinder:<type>`, where type is
  `research`, `prototype`, `grilling`, or `task`.
- Select the first open child in map order with no assignee and no
  open blockers.
- Claim with `gh issue edit <n> --add-assignee @me`.
- Resolve by commenting with the answer, closing the ticket, and adding
  a summary and link under the map's `## Decisions so far` heading.
