---
name: open-pr
description: Push the current branch and open its pull request as a DRAFT with gh, with a title and body that pass the repo's PR checks. Use when the user says "open a PR", "open pr", "create the PR", "push and open a pull request", or runs /devflow:open-pr. Always a draft, so review bots such as CodeRabbit wait until the user marks it ready.
argument-hint: [short description] [--base <branch>]
arguments: [description]
---

# Open PR (always draft)

Usage: `/devflow:open-pr [short description] [--base <branch>]`

Every PR this skill opens is a **draft**. Review bots (CodeRabbit and similar) skip
drafts and review once the PR is marked ready, so the review lands on finished work
and not on every push. Never open a non-draft PR and never mark it ready yourself:
the user does that with `gh pr ready` or the "Ready for review" button when they are
done. If the user explicitly asks for a ready PR in this request, say that this skill
only opens drafts and stop.

Work through the steps in order. Stop at the first failure rather than improvising.

## Step 1 — Preflight

- Must be inside a git repo (`git rev-parse --show-toplevel`) with `gh` signed in
  (`gh auth status`).
- Current branch: `git branch --show-current`. If it is the default branch (see
  below) or detached, stop: PRs come from a feature branch.
- Default branch: `git symbolic-ref --short refs/remotes/origin/HEAD` (strip
  `origin/`); if that fails, use whichever of `development`, `develop`, `main`,
  `master` exists on origin, else ask. Base = `--base` if given, else the default
  branch.
- If a PR already exists for this branch (`gh pr view --json url,isDraft,state`),
  show its URL and state and stop. Do not open a second one.
- If `git status --porcelain` is not empty, show the changes and ask whether to
  commit them first or open the PR without them. Never stash, reset or discard.
- There must be commits ahead of base:
  `git fetch origin <base> && git log --oneline origin/<base>..HEAD`. If empty, stop.

## Step 2 — Read the repo's rules

- Read the repo's `CLAUDE.md` (and `AGENTS.md` if present) for PR conventions.
- Grep `.github/workflows/` for a PR-title or branch-name check (`pr_title`,
  `pull_request` with a regex, `amannn/action-semantic-pull-request`, etc.). That
  workflow is the source of truth for the title format.
- Look for a PR template: `.github/pull_request_template.md`,
  `.github/PULL_REQUEST_TEMPLATE.md`, `.github/PULL_REQUEST_TEMPLATE/*.md`,
  `docs/pull_request_template.md`.

## Step 3 — Title and body

Title:

- If the branch starts with a ticket key (`^[A-Z][A-Z0-9]+-[0-9]+/`), the default
  title is `<KEY>-<number>: <description>`.
- Description = the user's argument if given, else a short summary of the commits
  (`git log --format=%s origin/<base>..HEAD`), else the Jira ticket summary.
- If the repo's title check uses a different format, follow the check.
- Do not put `WIP` or `Draft` in the title: the draft state already says it, and
  title checks may reject it.

Body:

- Fill the repo's PR template if there is one, keeping its headings. Otherwise use:
  Summary (what and why), Changes (bullets), How to test (concrete steps), and the
  ticket link if there is a key.
- Base it on the real diff (`git diff --stat origin/<base>...HEAD` and the commits).
  Do not claim tests ran unless you ran them in this session.
- End with any attribution lines the session asks for.

## Step 4 — Push and open the draft

Write the body to a temp file (use the session scratchpad if there is one, else
`mktemp`), then:

```bash
git push -u origin <branch>
gh pr create --draft --base <base> --title '<title>' --body-file <body-file>
```

`--draft` is required: never drop it. If the repo does not support drafts (private
repo on a plan without them, `gh` fails with a draft error), stop and tell the user
instead of opening a ready PR.

Delete the temp file afterwards.

## Step 5 — Report

One short message:

- the PR URL, its base, and that it is a **draft**
- the title used, and which check it was matched against
- how to request review when done: `gh pr ready` (or the "Ready for review" button);
  after that, a fresh bot review on later pushes needs `@coderabbitai review`
  (or the bot's own command) if the repo turns off incremental reviews
