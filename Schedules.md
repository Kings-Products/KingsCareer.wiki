# Scheduled runs

Run the search every day with no one at the keyboard.

The prompts ship in [`schedules/`](https://github.com/Kings-Products/KingsCareer/tree/main/schedules). Copy them to
your profile, adjust the settings at the top and give them to a scheduler.

| Prompt | Runs | When |
|---|---|---|
| `job-sweep.md` | Sweep of every active source; queues the roles that fit | Daily, morning |
| `job-apply.md` | The application queue | Right after the sweep, never beside another browser job |
| `job-sweep-linkedin.md` | The LinkedIn sources only | Daily, evening |
| `source-queue.md` | Sources waiting for the browser | Daily, when Chrome is free |
| `source-repair.md` | Scripts that stopped reading | Daily, after the sweep |
| `opportunity-status.md` | Closes the recorded roles that closed | Weekly, on a day with no sweep |
| `morning-brief.md` | Inbox, then a brief of the day | Early; optionally again mid-afternoon |

## Ways to run them

| Way | Notes |
|---|---|
| By hand | Paste the prompt, or ask in plain words |
| `claude -p` with cron or launchd | `claude -p "$(cat schedules/job-sweep.md)" --chrome`. launchd also runs a job the machine slept through |
| KingsScript's `kings schedule` | Timed and on-demand jobs, resume after a usage limit, logs. `kings schedule check` is a real run, not a status check |
| Claude Code's `/schedule` | Cloud runs: only for those that do not need your logged-in Chrome |

The commands for each are in the [schedules README](https://github.com/Kings-Products/KingsCareer/blob/main/schedules/README.md).

## Before the first unattended run

A run with no one present cannot answer a permission prompt. Allow what it needs first:
[permissions](https://github.com/Kings-Products/KingsCareer/blob/main/docs/permissions.md). A refused action leaves
the run "ok" with the action undone, so look for it in the run's log.

`status_check.py apply`, which writes, is left out of the permission list on purpose: allow it only if you accept
an unattended run closing records.
