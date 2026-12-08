# Control Timezone Status Line Script Runs In

I recently posted about [my stylish and info-dense status line for Claude
Code](https://www.visualmode.dev/add-stylish-and-info-dense-status-line-to-claude-code)
that packs in several bits of useful detail and uses the Tokyo Night color
theme.

One of the key features is that it shows the time when the 5-hour and 7-day
usage windows reset. This is handy because I can continually gauge my usage
habits to hopefully have a sense for whether I'm underutilizing my token budget
or if certain skills or workflows are token hogs.

I noticed in one of my projects that the times looked way off. Like 6 hours off.
Hmm, that sounds suspiciously like it has to do with UTC. In that project's
(`mise`) environment, there is a relevant env var setting -- `TZ=utc`. This was
instituted by the team to create consistency between local and prod
environments.

Claude Code, which is running in the context of that same environment, is
impacted. That's because the status line script formats the times with `date`
which relies on the value of `TZ`. Whereas my other CC sessions didn't have `TZ`
set and would fall back to the system setting (`/etc/localtime`).

```bash
❯ readlink /etc/localtime | sed 's#.*/zoneinfo/##'
America/Chicago
```

To correct this across all sessions, I can simply _unset_ `TZ` in the status
line script allowing the script to fall back to my system timezone.

```bash
#!/bin/bash
# Line 1: Model (effort) | used/total (pct) | 5h pct @reset | 7d pct @reset | vX
# Line 2: +a -d dir@branch

unset TZ

# ...
```
