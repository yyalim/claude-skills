# Gathering a date range

Changes to `../../standup-notes/references/gather.md` for a period instead of a day. Read that file first. Its author filter, dedupe, "only the user's commits" and private-DM rules apply here, with one exception: the revert check below looks at everyone's commits.

## Period as dates

Replaces the reporting-day block. Default is the last calendar month:

```bash
# macOS (BSD date)
START=$(date -v1d -v-1m +%Y-%m-%d)
END=$(date -v1d -v-1d +%Y-%m-%d)
# Linux (GNU date)
# START=$(date -d "$(date +%Y-%m-01) -1 month" +%Y-%m-%d)
# END=$(date -d "$(date +%Y-%m-01) -1 day" +%Y-%m-%d)
echo "period: $START to $END"
```

For a period the user names, set both dates by hand. There is no working-day logic: weekends inside the range count.

## Git

Use the same loop with these changes:

- Window: `--since="$START 00:00:00"` and **no `--until`**. Then keep only the commits whose author date (`%ad`) is from `$START` to `$END`.
- Format: `--pretty='%h %ad %s' --date=short`, because the day matters now and the time doesn't.
- Why: `--since` and `--until` filter on the **commit** date, which a rebase changes. An `--until` would hide work written in the period but rebased after it, and older work can be rebased into the period.
- Dedupe across the whole period, not per day: a branch commit and its squash-merge can be weeks apart.
- Check for reverts before calling something a win. A teammate may have made the revert, and it can land weeks after `$END`, so run this in each repo **without the author filter or an end date**:

  ```bash
  git -C "$repo" log --all --since="$START 00:00:00" --grep='^Revert' --pretty='%h %ad %s' --date=short
  ```

  Match the results to the user's commits by subject. Use them only for this check: never report them as the user's work or name who reverted. It only finds reverts whose message has a line starting with "Revert", so for a likely win that was merged, also check that the change is still on the default branch.
- For a long log, group by subject and ticket key first, then read the diffs only for the likely wins.

## Jira

`updated` only keeps the latest change, so with an upper bound it misses tickets touched again after the period. Use history instead:

```
jql: assignee WAS currentUser() DURING ("<START> 00:00", "<END> 23:59") AND status CHANGED DURING ("<START> 00:00", "<END> 23:59") ORDER BY updated DESC
```

- Add `AND project = <KEY>` before `ORDER BY` when the config names a project.
- Keep the times: a date without one means midnight, which would drop the last day.
- Skip the "tickets that aren't done" query. It feeds the standup's Today section, which doesn't exist here.
- Read the description of tickets behind a likely win: it often holds the Problem.
- A status is not a result, and automation moves tickets. The ticket's assignee isn't proof of ownership either.

## Slack

- Use `from:me` with `after:<day before START> before:<day after END>`. Both bounds are exclusive.
- A month is too much to read in full. Search for the likely wins by topic, then for outcomes: "faster", "fixed", "thanks", "shipped", "root cause".
- `from:me` never returns what others wrote. For their replies, read the thread under the user's message about a likely win. Private DMs stay out of scope unless the config or the user says otherwise.
- Praise from others is a lead to a result, not a result. Never quote it or name who said it.

## Assembling

Merge the sources per piece of work, not per day, and keep a private note of which source supports each field. A field with no source becomes "to confirm" or "to measure". Then go to Step 3 of `SKILL.md`.

Raw logs, tickets and messages stay out of the reply: they haven't been redacted.
