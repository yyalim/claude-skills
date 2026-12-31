# claude-skills

Claude Code skills for daily dev workflow, packaged as the `devflow` plugin.

## Install

```
/plugin marketplace add yyalim/claude-skills
/plugin install devflow@yyalim-plugins
```

## Skills

| Skill | What it does | Needs |
|---|---|---|
| `devflow:jira-branch` | Takes a Jira URL or key, reads the ticket title and creates a `<KEY>-<number>/<slug>` branch off the latest default branch. | Atlassian MCP (optional: pass a name to skip the lookup) |
| `devflow:open-pr` | Pushes the current branch and opens its PR as a **draft** with `gh`, title and body matched to the repo's PR checks and template. Review bots wait until you mark it ready. | `gh` signed in |
| `devflow:standup-notes` | Gathers the last working day's work from git, Jira and Slack and formats it as a standup note (Yesterday / Today / Blockers / Workload). Also formats a pasted recap. | Atlassian and Slack MCP for the full pipeline |
| `devflow:work-wins` | Turns a period of work (default: last month) into a record of what you achieved and learned, for tracking your growth, 1:1s and performance reviews: Problem / My role / Decision / Result / Learned, with confidential details redacted. Also formats pasted notes. Review the text before you share it. | Atlassian and Slack MCP for the full pipeline |

`/devflow:standup` is a shortcut command for the standup skill.

## Configuring standup-notes and work-wins

Both skills read the same config file. They work without setup, but get much better with it. It holds your workspace path, Jira project, Slack channels and the labels you use for each repo.

```bash
mkdir -p ~/.claude/standup-notes && cp skills/standup-notes/references/config.example.md ~/.claude/standup-notes/config.md
```

Edit the copy. It lives outside this repo, so team details never get committed here. `work-wins` also uses the names in it as a list of things to redact, including from pasted notes.
