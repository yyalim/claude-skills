# Scheduling the standup (one-time setup, run by the user)

One way to get the note every morning is to let the OS scheduler invoke Claude Code headlessly. Pick one. Replace `~/code` with your workspace path.

The command that runs the skill non-interactively:

```bash
cd ~/code && claude -p "Run the standup-notes skill: gather the last working day's work from git, Slack and Jira and produce my daily standup note." \
  --allowedTools "Bash,mcp__Atlassian,mcp__Slack" \
  > ~/standup-$(date +%F).md 2>&1
```

Adjust `--allowedTools` / permissions to match your setup (MCP server names differ per install) so it doesn't block on a prompt. Test it once by hand before scheduling.

## macOS — launchd

`~/Library/LaunchAgents/com.user.standup.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key><string>com.user.standup</string>
  <key>ProgramArguments</key>
  <array>
    <string>/bin/zsh</string>
    <string>-lc</string>
    <string>cd ~/code &amp;&amp; /usr/local/bin/claude -p "Run the standup-notes skill and produce my daily standup note." --allowedTools "Bash,mcp__Atlassian,mcp__Slack" &gt; ~/standup-$(date +%F).md 2>&amp;1</string>
  </array>
  <!-- Mon–Fri at 08:45 -->
  <key>StartCalendarInterval</key>
  <array>
    <dict><key>Weekday</key><integer>1</integer><key>Hour</key><integer>8</integer><key>Minute</key><integer>45</integer></dict>
    <dict><key>Weekday</key><integer>2</integer><key>Hour</key><integer>8</integer><key>Minute</key><integer>45</integer></dict>
    <dict><key>Weekday</key><integer>3</integer><key>Hour</key><integer>8</integer><key>Minute</key><integer>45</integer></dict>
    <dict><key>Weekday</key><integer>4</integer><key>Hour</key><integer>8</integer><key>Minute</key><integer>45</integer></dict>
    <dict><key>Weekday</key><integer>5</integer><key>Hour</key><integer>8</integer><key>Minute</key><integer>45</integer></dict>
  </array>
</dict>
</plist>
```

Load it:
```bash
launchctl load ~/Library/LaunchAgents/com.user.standup.plist
```
(`which claude` to confirm the binary path; replace `/usr/local/bin/claude` if different.)

The Mac must be awake at 08:45; launchd runs a missed job at next wake. The output lands in `~/standup-<date>.md` to review and paste.

## Linux / WSL — cron

```cron
# Mon–Fri 08:45
45 8 * * 1-5 cd ~/code && /usr/bin/claude -p "Run the standup-notes skill and produce my daily standup note." --allowedTools "Bash,mcp__Atlassian,mcp__Slack" > ~/standup-$(date +\%F).md 2>&1
```

## Caveats

- **It drafts, you ship.** The scheduled run writes a file; review it before posting. The skill's job is to get 95% there, not to auto-post to Slack.
- **MCP auth**: a headless run needs Slack/Jira already authorized in Claude Code; if a token lapses, that source is skipped and noted in the trailing comment.
- **Monday logic** is built into the skill, so a Monday run reports Friday.
- Posting to Slack automatically is a bigger step (needs a send-message tool allowed and a target channel) — do that only once you trust the drafts.
