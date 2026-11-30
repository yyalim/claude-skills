# Gathering the day's work

Concrete recipes for the full-pipeline mode. Read this when you need to pull data rather than format pasted text. Workspace path, git identity, Jira site/project and Slack channels come from the personal config (`~/.claude/standup-notes/config.md`).

## Reporting window as dates

Compute two dates: the reporting day ("yesterday" = last working day) and today.

```bash
TODAY=$(date +%Y-%m-%d)
DOW=$(date +%u)            # 1=Mon ... 7=Sun
if [ "$DOW" = "1" ]; then BACK=3; else BACK=1; fi
# macOS (BSD date)
YDAY=$(date -v-${BACK}d +%Y-%m-%d)
# Linux (GNU date)
# YDAY=$(date -d "-${BACK} day" +%Y-%m-%d)
echo "reporting day: $YDAY  today: $TODAY"
```

Use `$YDAY 00:00` .. `$YDAY 23:59` as the commit window.

## Git

The author identity can vary by repo; match on the email from the config, or read it once:

```bash
git config user.email
```

Then across every repo under the workspace path:

```bash
WORKSPACE=~/code             # from config
ME_EMAIL="<user email>"      # from config

for repo in "$WORKSPACE"/*/; do
  [ -e "$repo/.git" ] || continue
  name=$(basename "$repo")
  log=$(git -C "$repo" log --all --no-merges \
        --since="$YDAY 00:00" --until="$YDAY 23:59" \
        --author="$ME_EMAIL" \
        --pretty='%h %ad %s' --date=format:'%H:%M' 2>/dev/null)
  [ -n "$log" ] && printf '\n=== %s ===\n%s\n' "$name" "$log"
done
```

Notes:
- `--all` catches work still on branches (not yet on the default branch).
- `--no-merges` drops promotion merges; but you still want to know a release promotion happened, so also scan merge commits separately if the day was a release day:
  ```bash
  git -C "$repo" log --merges --since=... --until=... --author="$ME_EMAIL" --pretty='%s'
  ```
- **Deduplicate**: the same logical change shows up as a branch commit and a squash-merge, and across multiple worktrees of the same repo. Match on the commit subject (ignoring a trailing `(#123)`), keep one, keep the PR number.
- **Only the user's commits.** Don't include other authors' work even for context.

## Jira (Atlassian MCP)

Tickets the user owns that aren't done (for the "today" section and carry-overs):

```
searchJiraIssuesUsingJql
  jql: assignee = currentUser() AND statusCategory != Done ORDER BY updated DESC
  fields: ["summary","status","issuetype","priority","updated"]
```

Add `AND project = <KEY>` when the config names a project.

Tickets that moved on the reporting day (status changes):

```
jql: assignee = currentUser() AND updated >= "<YDAY> 00:00" AND updated <= "<YDAY> 23:59" ORDER BY updated DESC
```

Caveat: `updated` catches automation-driven moves too. A ticket reaching a deploy-related status may have been moved by a pipeline, not by the user. Note such items as status facts, don't claim them as their actions.

If the connection errors, say so in the trailing comment and continue with git + Slack.

## Slack (Slack MCP)

Search the user's own messages for the day to recover non-code work (meetings, reviews, releases announced, bugs flagged, alignments):

- `slack_search_public_and_private` with `from:me` and an `on:<YDAY>` / `after:`/`before:` window.
- Prioritise the channels listed in the config.
- Pull release announcements (version numbers), "I flagged X", "aligned with Y on Z", and anything they told a named person.

Private DMs are out of scope unless the config or the user says otherwise.

## Assembling

Merge the three sources into a single draft day-summary, then hand it to the formatter (`references/format.md`). Resolve overlaps:
- A release shows up in both git (promotion merges) and Slack (announcement) — state it once.
- A ticket shows up in both Jira and a commit — the commit is the work, the ticket is the reference; combine into one line with the ticket key.
