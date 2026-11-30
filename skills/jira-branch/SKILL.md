---
name: jira-branch
description: Take a Jira ticket URL (or bare key like PROJ-1234 / ABC-42), read the ticket title, and create a git branch named <KEY>-<number>/<feature-name> off the latest default branch. Use when the user pastes a Jira link and asks for a branch, or says "branch for PROJ-1234".
argument-hint: <jira url or PROJ-1234> [feature-name override]
arguments: [ticket]
---

# Jira branch

Usage: `/devflow:jira-branch https://<site>.atlassian.net/browse/PROJ-1234 [custom-name]`

Branch format: `<KEY>-<number>/<slug>`, e.g. `PROJ-1234/add-login-button`.
The project key comes from the ticket itself — never hard-code or add a prefix.

Work through the steps in order. Stop at the first failure rather than improvising.

## Step 1 — Get the ticket key

`$ticket` may be:

- a browse URL: `https://<site>.atlassian.net/browse/PROJ-1234`
- a board/search URL with `selectedIssue=PROJ-1234` in the query string
- a bare key: `PROJ-1234` (any case)

Extract the first match of `[A-Za-z][A-Za-z0-9]+-[0-9]+` (prefer `selectedIssue=` /
`/browse/` when it is a URL), upper-case it. If there is none, say so and stop.
Never invent a ticket key.

## Step 2 — Get the feature name

If the user passed a second argument, use it as the feature-name source and skip the
Jira lookup.

Otherwise fetch the ticket summary with the Atlassian MCP tool `getJiraIssue`
(load it via ToolSearch first; cloudId is the site host from the URL, e.g.
`<site>.atlassian.net`; for a bare key or if that fails, use
`getAccessibleAtlassianResources`). If the MCP is unavailable, ask the user for a short
feature name instead of guessing.

Turn the summary into a slug:

1. Lower-case. Transliterate `ä→ae ö→oe ü→ue ß→ss`, drop other diacritics.
2. Drop the ticket key and bracketed prefixes like `[BE]`, `[Admin]` if present.
3. Replace every run of characters outside `[a-z0-9]` with `-`; trim leading/trailing `-`.
4. Keep it short: at most ~6 words / 50 characters, cut at a word boundary. Drop
   filler words (`the`, `a`, `an`, `der`, `die`, `das`) only if it is still too long.

Branch = `<KEY>-<number>/<slug>`. Verify it matches
`^[A-Z][A-Z0-9]+-[0-9]+/[a-z0-9][a-z0-9._-]*$`; if not, stop and show why.

## Step 3 — Preflight

- Must be inside a git repo (`git rev-parse --show-toplevel`).
- If the repo has a branch/PR-title check (e.g. grep `.github/workflows` for
  `pr_title` or a branch-name regex), make sure the branch matches it; if not, show the
  required pattern and stop.
- Default branch: `git symbolic-ref --short refs/remotes/origin/HEAD` (strip `origin/`);
  if that fails, use whichever of `development`, `develop`, `main`, `master` exists on
  origin, else ask.
- If `git status --porcelain` is not empty, show the changes and ask whether to carry
  them onto the new branch or stop. Never stash, reset or discard on your own.
- If a local or remote branch with the same `<KEY>-<number>/` prefix already exists
  (`git branch -a --list '*<KEY>-<number>/*'`), show it and ask whether to switch to it
  instead of creating a new one.

## Step 4 — Create the branch

```bash
git fetch origin <default>
git switch -c <KEY>-<number>/<slug> origin/<default>
```

Do not push and do not open a PR — the user decides that. Do not transition the Jira
ticket unless asked (look up the transition id with `getTransitionsForJiraIssue`).

## Step 5 — Report

One short message:

- the branch name and the base commit (`git log --oneline -1`)
- the ticket title it came from
- the PR title to use later: `<KEY>-<number>: <short description>`
