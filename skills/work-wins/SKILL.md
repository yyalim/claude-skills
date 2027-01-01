---
name: work-wins
description: >-
  ALWAYS load this skill before writing work wins, achievements or lessons from the user's work, even when they paste a short, clean git log that looks easy to summarise. Never answer from memory: without the rules in this skill the reply leaks confidential names and invents results. Turns a period of work (default: last calendar month) into a redacted record of wins and lessons for the user's progress log, 1:1s and performance reviews, gathered from git, Jira and Slack or from pasted notes. Use it for "work wins", "my wins last month", "brag doc", "achievements", "track my progress", "how have I grown", "what did I learn last month", "performance review evidence", "self-review", or a "STAR story" from real work, and when the user pastes a git log, notes or a chat recap and wants wins or lessons from it. For a daily update or standup, use standup-notes instead.
---

# Work Wins

Turn a period of work into a record of wins and lessons, so the user can follow their own growth. Two modes:

1. **Full pipeline** (default with no pasted input): gather the period's work from git + Jira + Slack, then format.
2. **Format-only**: the user pastes notes, a git log or a chat recap. Skip gathering and work only from that text.

Detect the mode from context. If the message already contains the work, it's format-only. Otherwise gather first.

The output is a chat message, not a file, unless the user asks to save it.

## Hard rules

These apply in both modes, to every line of the reply: wins, optional formats, questions and comments.

- **Never invent results or numbers.** With no evidence of an outcome, write "to measure" and say what to measure. The same goes for the other fields: a reason or a lesson that isn't in the evidence is a question for the user, not a guess. Don't fill in how things worked before, the cause of a bug or how a fix was made: "moved the job to a queue" doesn't say the old job was synchronous.
- **Never overstate the role.** A commit proves a contribution, not ownership. Ask before writing "led", "owned", "designed" or "drove". A fix commit shows who fixed something, not who found it: write "found", "identified" or "diagnosed" only if the input says so.
- **Keep security work generic in every field.** Never say what the weakness was, what it exposed or how it was fixed, not even in general words like "missing authentication" or "credentials in logs". This covers the title, all five fields, the questions, "Check before sharing" and the trailing comment. `references/format.md` has the wording to use.
- **Redact before showing.** Nothing reaches the chat until it has been through Step 4.
- **Never upload or send the result anywhere**: no message, page, document, gist, ticket or PR.

---

## Step 0 — Load the personal config (both modes)

This skill has no config of its own. If `~/.claude/standup-notes/config.md` exists, read it before anything else, also in format-only mode. Its repo, system, channel and colleague names are a ready-made list of things to redact in Step 4.

In format-only mode, use it only for redaction, never as a source of facts about the work. The full pipeline also takes the workspace path, git identity, Jira project and Slack channels from it.

## Step 1 — Determine the period

- Default: the **last calendar month**, first day to last day.
- Otherwise use what the user names ("Q3", "since March", "the last two weeks"). State the exact dates at the top of the result.
- Format-only: use the dates in the text. If it has none, write "Period: not stated" rather than assuming last month.

## Step 2 — Gather (full pipeline only)

Follow `../standup-notes/references/gather.md` for the author filter, dedupe and "only the user's commits" rules, with the date-range changes in `references/gather.md`. Read both before gathering.

If a connector is unavailable, say so briefly in the trailing comment and build from the sources you did reach.

## Step 3 — Pick and write the wins

Group commits, tickets and messages into pieces of work, then keep the ones that make evidence: a problem solved, a decision made, a result, or something learned. Aim for **3 to 6 wins** for a month. Fewer is fine, and a thin period should give a short list. Drop routine churn (lockfile fixes, rebases, version bumps) and mention in one line what kind of work was left out.

In a team-wide log or recap, keep only the user's work. If you can't tell which lines are theirs, ask before writing.

Each win has five fields:

| Field | What goes in | If there is no evidence |
|---|---|---|
| **Problem** | What was wrong or needed, and for whom | "To confirm:" + a question |
| **My role** | What the evidence shows the user did | The contribution only, + a question about the rest |
| **Decision** | The choice made and why | "To confirm:" + a question |
| **Result** | The observed outcome | "To measure:" + what to measure |
| **Learned** | What the user said they learned | "To confirm:" + a question |

- Shipping is not a result. "Released to production" is a status; the result is what changed because of it.
- A fix commit isn't proof that the fix worked. Write what was worked on ("fixed a report that skipped its first page"), never the state afterwards ("the report now shows every page"), unless the input says someone saw it work. Otherwise the result is "To measure:".
- Keep questions open. Ask "what was the cause?" without offering possible answers: a suggested cause, method, reason or lesson is a guess too. With no lesson in the input, **Learned** is exactly "To confirm: what did you learn from this?"
- A title is a claim too. Unless the result is proven, name the work, not the outcome: "Parallel test runs", not "Faster test pipeline".
- Use verbs the evidence supports: "implemented", "fixed", "wrote", "contributed to". Upgrade them only after the user confirms.
- Work the user shared with others is shared: say "with a teammate", without the name.
- Reverted or abandoned work is not a win by default. Include it only if the input itself says what it taught, and say it was reverted. Otherwise leave it out and mention it in the trailing comment.

Don't hold the draft back for answers. Write it with the cautious wording and put the questions in the fields, so the user can reply and get an updated version.

### Optional formats

Add these only when asked, or offer them in one line at the end:

- **One-line summary**: one line per win, action first.
- **STAR story**: Situation / Task / Action / Result, in the first person.

Both are rewrites of the five fields and add no new facts. An open "to confirm" or "to measure" stays visible as a `[placeholder]`.

Read `references/format.md` before writing. It has the exact shape and worked examples.

## Step 4 — Redaction pass

Do this on the finished draft, as a separate pass, before showing anything. Check it against the names in the config from Step 0 as well. Remove:

| Remove | Write instead |
|---|---|
| Code, commands, identifiers, endpoints, table and column names | What it does: "a search endpoint" |
| People (colleagues, managers, customers) | "a teammate", "the product team" |
| Customer, partner or patient names and data | "a large customer", "a healthcare client" |
| Internal system, service, project and channel names | "the billing service", "an internal tool" |
| Ticket keys, PR numbers, commit hashes, branch and repo names, URLs | Nothing |
| Security details: vulnerabilities, incidents, secrets, how access works | "improved the security of an internal service", and nothing more specific in any field |
| Unreleased plans, launch dates, deals, reorganisations | Leave out, or "an upcoming feature" |
| Non-public figures: revenue, costs, prices, customer or user counts, headcount | "a significant share", or leave out |

- **Engineering measurements** (latency, build time, error rate) are often the best evidence and may still be non-public. Give the relative change ("about 60% faster") instead of raw values, and list it under "Check before sharing".
- Well-known public technologies (PostgreSQL, React, Kubernetes) can stay, unless naming one gives away a security detail.
- Generalise until the detail can't be worked out. A nickname, an initial, a rare job title or "our biggest client in <city>" still identifies someone.
- When in doubt, take it out.

Then reread the **whole reply** line by line against the table, including the title, the questions and the trailing comment. Don't list what you removed by value: "removed a customer name" is fine, the name is not.

If the input contains a live-looking secret (API key, token, password), always show this line, even if the value looks fake, old or already removed, and add nothing about its type, name or where it's stored: "Your input contains what looks like a live secret. If it's real, rotate it now." Put it on its own line right after the period and sources. It is the only mention in the whole reply: nothing about a secret, key, credential or rotation in the wins, "Check before sharing" or the trailing comment, not even to say it was left out or still needs rotating. A note that a secret is exposed or unrotated is not work the user did: never turn it into a win. Show the line above and say nothing else about it. Only a commit or note saying the user fixed it counts as security work.

## Step 5 — Show the result

In chat, in this order:

1. Period and sources. If the input contains a secret value, the live-secret line from Step 4 comes next: check for one every time.
2. The wins.
3. **Check before sharing**: lines you weren't sure about, described generically ("Win 2: the percentage may be a non-public figure"). Never quote the original wording here. If there are none, say "Nothing specific flagged."
4. The review reminder, every time:

   > Redaction can miss things. Review the text yourself and follow your employer's policy before you share it.

5. Trailing comment after a `---`: gather gaps, assumptions, what was left out, and the offer of optional formats. If the input had a secret, this comment acts as if that note wasn't there: don't say that a note, issue or concern was left out, and don't name where it was.

## Saving (only if asked)

- Ask where if the user didn't say. Save the redacted text only, never the raw notes.
- **Never inside a git repo.** Check the target folder first, or its nearest existing parent. Use the full absolute path, because `~` isn't expanded inside quotes:

  ```bash
  LC_ALL=C git -C "<absolute path>" rev-parse --is-inside-work-tree
  ```

  Save only if it fails with "not a git repository". If it prints `true`, don't save there, even if the file would be ignored: say why and ask for another folder. Any other output or error means the check didn't work, so fix the path and run it again, or ask for another folder.
- If the user asks you to send or publish the result, say that this skill doesn't do that and leave it to them after their own review.
