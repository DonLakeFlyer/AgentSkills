---
name: gh-create-pr
description: Create a GitHub pull request from the current work, update it against upstream master, run relevant tests, and request a balanced Copilot review. Use when the user asks to create or open a PR.
---

# Create a GitHub pull request

Publish the user's current work as one commit and create a PR against an
up-to-date upstream base. Preserve unrelated work and report what was verified.

## 1. Inspect and update the base

- Inspect the working tree, current branch, commits, remotes, and existing PRs.
  Identify precisely which changes belong in this PR. If unrelated or
  ambiguous changes are present, stop and ask before staging or switching.
- Fetch `upstream/master` and verify the PR work is based on its latest commit
  using Git ancestry, not a stale remote-tracking ref. If that remote or branch
  does not exist, ask which upstream repository and base branch to use.
- Bring the work up to date before testing. Preserve all uncommitted changes;
  never use stash, reset, or a destructive checkout as a shortcut. If updating
  would overwrite work or requires conflict resolution, stop and ask.
- Never rewrite published history without explicit confirmation. For a new PR,
  use one coherent commit; if that requires rewriting published commits, ask
  first. Do not silently include unrelated commits.
- Create a feature branch when needed, stage only the intended paths, and push
  to the user's fork. Creating the PR authorizes the necessary branch, commit,
  and push, but not rewriting published history.

## 2. Validate

- Read the target repository's contribution guidelines, code of conduct, coding
  standards, and documented build/test instructions.
- After updating the base, run the relevant unit tests and the smallest
  appropriate build and lint checks for the changes. Record each exact command
  and its result. If a check fails, fix an in-scope problem or stop and report
  it; do not silently fix unrelated issues or present a failure as a pass.
- Do not run a full test suite without explicit user approval. If there is a
  concrete risk that targeted tests cannot cover, explain that risk and ask
  before running the full suite. Otherwise run only targeted tests.
- If tests are not applicable or cannot run, explain why and identify any
  resulting validation gap in the PR and final report.

## 3. Create the PR

- Inspect `.github/pull_request_template.md` and `.github/PULL_REQUEST_TEMPLATE/`.
  Use the default template if present; otherwise use the applicable alternative.
  Preserve its headings, comments, checklist items, and order. If multiple
  alternatives are plausible and there is no default, ask which to use. If no
  template exists, summarize the changes and testing.
- Fill in the template accurately. Include exact validation commands and
  results, and explicitly report skipped checks.
- Check the following items only when they are true; otherwise leave them
  unchecked and explain the gap rather than claiming completion:
  - Read the contribution guidelines.
  - Read the code of conduct.
  - Code follows the project's coding standards.
  - Tests were added to prove the fix or feature works.
  - New and existing unit tests pass locally.
- In particular, do not claim all unit tests passed if only a targeted subset
  ran. If the change does not warrant a test, say why rather than checking
  the test-added item.
- Create the PR against the verified upstream base. Respect existing authorship,
  and do not add Copilot attribution to the commit or PR body.

## 4. Request and verify the review

Request Copilot review at **Balanced** effort, not the repository default:

```sh
gh api -X POST repos/OWNER/REPO/pulls/PR/copilot-code-review -f review_effort=balanced
```

- A successful response with `state: PENDING` confirms the balanced request was
  accepted. If the endpoint fails, report the error; do not silently fall back
  to a default-effort reviewer request.
- If a review is already pending (409), do not request another. Report that
  it is pending and that its effort is unverified unless independently proven.
- Verify the PR is open, its base repository and branch are correct, and its
  head SHA equals the intended pushed commit. Verify the review request using
  the endpoint response and, if needed, the PR issue event log; Copilot may
  clear its pending reviewer slot as soon as it starts.

## 5. Report

Provide the full clickable PR URL, the tests and checks run with results, any
skipped validation, and whether the balanced review was requested or could
not be verified. Explicitly say if the full suite was not run.
