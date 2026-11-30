---
name: standup-notes
description: >-
  Generate the user's daily standup note end to end: gather the day's work from git, Slack and Jira, then format it into a fixed standup style (Yesterday/Today, bold service names, Blockers, Workload). Use this skill whenever the user asks for a "standup", "daily note", "daily update", "standup note", "what did I do", "make my daily", or runs the /standup command — and also when they paste a raw day-summary (git log, an AI recap, commit lists) and want it turned into the note. Always use this skill for any daily-note request, even a terse one like "daily" or "make note", rather than formatting from memory.
---

# Standup Notes

Produce the user's daily standup note. Two modes:

1. **Full pipeline** (default when run on a schedule or with no pasted input): gather the day's work from git + Slack + Jira, then format.
2. **Format-only**: the user pastes a raw recap (git log, commit dump, or an AI-written summary). Skip gathering and go straight to formatting that text.

Detect the mode from context. If the message already contains a day's worth of commits/recap, it's format-only. Otherwise gather first.

The output is a chat message, not a file, unless the user asks to save it.

---

## Step 0 — Load the personal config

Read `~/.claude/standup-notes/config.md` if it exists. It holds everything specific to the user and their team: workspace path, git identity, Jira site and project, Slack channels, the repo → service label table, a systems glossary and colleague names. Its values override the defaults in this skill.

If the file is missing, carry on with the defaults (repos under the current working directory, service label = repo name in Title Case, no glossary) and say in the trailing comment that `references/config.example.md` can be copied to that path to customise the note.

## Step 1 — Determine the reporting window

"Yesterday" means **the last working day**, not the last calendar day.

- Today is a weekday → "yesterday" is the previous calendar day, **except Monday**, where it is the previous **Friday**.
- Never attribute work to Saturday or Sunday unless the config says the team works weekends.
- Label the past section **Yesterday:** only when it was literally the day before. When it was a named weekday (e.g. today is Monday), use that weekday as the header: **Friday:** or **Friday (Nov 27):**.
- If the user says they were on sick leave or vacation on the reporting day, see "Sick leave & time off" below — the past section becomes a time-off line, not a work list.

If unsure what counts as the last working day (holidays, a stretch off), state the date you're treating as "yesterday" in the note's trailing comment so the user can correct it.

## Step 2 — Gather (full pipeline only)

Pull from all three sources for the reporting window. Do them in parallel where possible.

### Git

For each repo under the workspace path from the config:

- Collect commits authored by the user on the reporting day. Filter by author — shared history includes many other people and **only the user's own commits go in the note**.
- Deduplicate across worktrees: the same repo is often checked out multiple times, and a branch commit plus its squash-merge both appear. Count them once.
- Capture the PR number and the ticket key from each commit message where present.

See `references/gather.md` for concrete git commands.

### Jira (Atlassian MCP)

- Use the site / cloudId and project from the config; without one, look the site up with `getAccessibleAtlassianResources`.
- Tickets assigned to the user that changed status on the reporting day, and their currently open / in-progress tickets (for the "today" section and for surfacing carry-overs).
- Treat status moves cautiously: deploy automation sometimes moves tickets, so a ticket reaching a "ready for production" status isn't necessarily something the user did that day. When in doubt, note it rather than asserting it.

### Slack (Slack MCP)

- The user's own messages and threads from the reporting day: releases announced, bugs flagged, decisions, people they aligned with.
- These fill gaps git can't show — meetings, reviews, discussions, "aligned with X on Y".

If a connector is unavailable, say so briefly in the trailing comment and build the note from the sources you did reach. Never invent commits, PRs, or ticket movements.

## Step 3 — Format the note

This is the core of the skill and applies in **both** modes. Full rules and worked examples are in `references/format.md` — read it before formatting. The essentials:

### Structure

```
**Yesterday:**   (or **Friday:** / **Friday (Nov 27):** per Step 1)

* **Service Name** — short description of the work
* **Service Name** — work with multiple parts:
  * sub-bullet by theme
  * sub-bullet

**Today:**

* **Service Name** — what's planned

**Blockers:** None
**Workload:** Full
```

- **Blockers:** and **Workload:** are each on their **own line**, both labels **bold**.
- Service names are **bold**, followed by a space-em-dash-space (` — `), then the description.
- When one item spans two services, join with a slash: **Service A / Service B — …**.

### Service names

Use the exact labels from the config's repo → service table. Without a config, use the repo name in Title Case (`payment-service` → Payment Service). Non-code buckets are always available: Research · Reviews · Docs · Releases.

Pick the service from the repo or the work, not from whatever was mentioned last. Spell third-party systems the way the config's glossary does.

### Commit-dump hygiene (critical)

When formatting raw commits:

- **Strip** commit hashes, branch names, editor links (e.g. `vscode-webview://`), and timestamps. They don't belong in the note.
- **Collapse duplicate commits**: a branch commit and its squash-merge, or two commits with the same message differing only by a PR number, become **one** line. Keep the PR number.
- **Collapse revert pairs**: "do X" followed by "revert X" nets to a no-op — one line saying it was done then reverted, not two.
- **Group** many commits under a service into themed sub-bullets (features, fixes, tooling, docs), rather than a flat list of twenty lines.
- Keep real identifiers, endpoints, columns, flags in `backticks` (e.g. `GET /orders`, `DB_POOL_SIZE`).
- Keep ticket keys (PROJ-1234) and PR numbers (#123) — they're useful.

### Workload

Default **Full**. Adjust only on signal:

- Out half a day / leaving early / easing back → **Half** (note why in parentheses).
- Light support day only → **Reduced**.
- Working from home with real tasks lined up → keep **Full**, with a short note if the user gave a reason.

### Sick leave & time off

- If the user was out sick or on vacation on the reporting day, the past section is a single line: `* Out on sick leave` / `* On vacation` — **not** a work list, and pull any "sick leave" out of the service bullets.
- If they were out part of the day, note it as time off and set Workload to Half.
- If the previous note's "today" work didn't happen because they were then out, don't carry stale completed-work claims forward.

## Step 4 — Trailing comment (below the note)

After the note, add a short `---` separated comment for anything worth the user's attention that **doesn't belong in the standup itself**:

- Real dependencies and still-open PRs (unmerged, awaiting review, needs a follow-up commit).
- Blockers they may want promoted to the **Blockers:** line (e.g. missing access, a stuck prod deploy, a required manual step).
- Serious loose ends (security holes, unrotated secrets, prod issues with no recorded fix).
- Service-tagging assumptions you made, so they can correct them.
- Any gather gaps (a connector you couldn't reach, a missing config).

Keep the note clean; the caveats live below the line. Never pad the standup with uncertain items — surface them here instead.

## Notes on judgement

- The note is a quick team update, not an audit. Favour the stable, readable summary over commit-by-commit fidelity.
- Prefer durable phrasing; drop internal churn (lockfile fixes, rebases, "address review comments") unless it's the substance of the day.
- When the input trails off or is ambiguous, make the reasonable reading and flag the assumption in the trailing comment rather than asking — unless a work item is too vague to state at all (e.g. "small fixes" with no detail), in which case ask what it was.
