# Formatting conventions & examples

Read this before producing any note.

## The shape

```
**Yesterday:**

* **Orders Service** — one-line item
* **Web App** — item with parts:
  * themed sub-bullet
  * themed sub-bullet

**Today:**

* **Service** — planned item

**Blockers:** None
**Workload:** Full
```

Rules:
- Past-section header: **Yesterday:** if literally yesterday; otherwise the weekday, optionally dated — **Friday:** or **Friday (Nov 27):**.
- Each bullet: `**Service Name** — text`. Em-dash with spaces.
- Two services on one item: `**A / B** — text`.
- **Blockers:** and **Workload:** each on their own bold-labelled line. Blank line / paragraph break before them.
- Keep ticket keys (PROJ-1234) and #PR numbers. Put identifiers, endpoints, columns, flags, filenames in `backticks`.

## Service labels, glossary, people

These come from the personal config (`~/.claude/standup-notes/config.md`):

- **Repo → service label** — use the table's exact labels. A repo that isn't in the table gets its name in Title Case, and the assumption goes in the trailing comment.
- **Systems glossary** — spell third-party systems exactly as listed, and keep an abbreviation where the user used it.
- **People** — mention a colleague only when the work actually involved them ("aligned with Sam", "Alex's review"). Don't invent collaborators.

Non-code buckets always available: **Research**, **Reviews**, **Docs**, **Releases**, plus any extras in the config. Use these when the work isn't a single service (investigations, PR reviews, documentation, version promotions).

## Commit hygiene — worked examples

### Collapse a branch commit + its squash-merge
Raw:
```
76e4b18 feat(backend): report deployed version and db status on /health
8604ab9 feat(backend): report deployed version and db status on /health (#498)
```
→ one line: `feat(backend): report deployed version and db status on /health (#498)`

### Collapse with-PR / without-PR duplicate
```
b904a94 feat: expose uploaded document id in the export
0f8cdd4 feat: expose uploaded document id in the export (#356)
```
→ `expose uploaded document id in the export (#356)`

### Collapse a revert pair
```
d1608dc PROJ-3785: no-op the inbound appointment webhook
d39a82c Revert "PROJ-3785: no-op the inbound appointment webhook (#779)"
```
→ `no-op the inbound appointment webhook (PROJ-3785), then reverted`

### Group many commits by theme
A day with 15 commits in one service becomes:
```
* **Orders Service** — <headline / ticket>:
  * Features — …, …
  * Fixes — …, …
  * Tooling/CI — …
  * Docs — …
```
not fifteen flat bullets.

### Strip noise
Drop: commit hashes, branch names, editor links (`vscode-webview://…`), raw timestamps, stash entries ("not a real commit"), and pasted tool prompts like "Anything else from yesterday not in the commits?". Always remove them.

## Filtering team-wide reports

Some recaps list the whole team's commits grouped by author. **Keep only the user's** (their name, or "you (N):"). Drop every other author's lines entirely, even as context. The note is their standup.

## Workload decision table

| situation | Workload |
|---|---|
| normal day | Full |
| out part of the day / left early / easing back | Half (reason in parens) |
| only light support work | Reduced (reason) |
| working from home, real tasks lined up | Full (short note if a reason was given) |
| full day off sick or vacation | past section is a time-off line; workload reflects that day |

## Sick leave / time off

- Out all day → past section is just `* Out on sick leave` or `* On vacation`. No work bullets. Pull any "sick leave" mention out of service items.
- Out half a day → keep the work done, add `* Out on sick leave for half the day`, set Workload Half.
- Don't carry a previous note's planned "today" into a completed-work claim if the user was then off.

## Trailing comment (below `---`)

Put here, never in the standup body:
- Open/unmerged PRs, awaiting-review PRs, a follow-up commit that didn't reach the branch.
- Candidate blockers to promote (missing DB access, stuck prod deploy, a required manual step, a secret to rotate).
- Serious loose ends: unauthenticated endpoints, committed secrets, prod bugs with no recorded fix.
- Service-tagging assumptions, date assumptions.
- Connector gaps during gather.

Tone: concise, one line each, actionable. This is the part that stops threads being dropped — but it stays out of the note itself.
