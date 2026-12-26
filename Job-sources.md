# Job sources and sweeps

How a source gets in, how a sweep reads it, and what stops it.

## Sources

The plugin ships one source, LinkedIn. Every other one is yours.

| To | Say |
|---|---|
| Add a site | "add this source" |
| Find new ones through the companies your LinkedIn recruiters worked at | "find new sources" |
| Fix what stopped reading | "repair the scripts" |

A new source gets the cheapest way of reading that works. `source-check` tries them in this order and stops at the
first that brings the whole list:

| Order | It tries | The source is then read by |
|---|---|---|
| 1 | The public API of a known job board (Greenhouse, Lever, Workday, Gupy…) | A script |
| 2 | A feed, or data embedded in the page | A script |
| 3 | The plain HTML of the page | A script |
| 4 | The page's own calls: it opens the page, finds the request that brings the jobs and repeats it without a browser | A script |
| 5 | The page rendered in a headless browser, when Playwright is installed | A script, slower |
| 6 | [`reverse-api-engineer`](https://github.com/kalil0321/reverse-api-engineer), when it is installed: it records the site's traffic and points to the hidden call | A script |
| 7 | Nothing above worked | An agent in your browser, or the source is turned off with the reason |

A CAPTCHA is never solved, and a login, paywall or bot challenge is never worked around. The details of each step are
in the [`source-validator`](https://kings-products.github.io/KingsCareer/agents/source-validator) agent.

## Order of a sweep

Scripted sources run first with no model, then agents read the rest in parallel, then duplicates are decided from
the posting's text and new roles are recorded. Each step leaves a mark on disk, so a stopped run goes on from the
files. The exact order is in
[`pipeline-order.md`](https://github.com/Kings-Products/KingsCareer/blob/main/skills/job-sweep/pipeline-order.md).

| Behaviour | Detail |
|---|---|
| Report | Opened before any source is read and updated every minute: a markdown file in your profile, or a Notion page when you configured one, never both |
| A script that fails | Retried once. When the retry works, the first error is kept and the report lists it |
| Usage limit | "resume the sweep" continues the same run when the index names a resume command; otherwise run a new sweep yourself |

## Source scripts

A source that is not a known job board is read by a script an agent wrote from its page. The sweep runs it only
after you approved its exact content; until then an agent reads the source, which costs more.

```bash
R=<plugin>/skills/job-sweep/scripts/sources_run.py
python3 -I $R pending --scripts <scripts folder>        # what waits for you
python3 -I $R show --scripts <scripts folder> <id>      # the code, and what changed
python3 -I $R approve --scripts <scripts folder> <id>   # or --all, for scripts you already had
```

> [!WARNING]
> Approval is not a sandbox: an approved script runs with your access. In `rules.md`, under Discovery,
> "Approve new and changed source scripts" set to `automatic` approves every script in the folder, including
> those pulled from a Notion database someone else can edit. Use it only when you are the only one who edits it.
> The default is `ask`.

## Is it still open

A [weekly run](https://github.com/Kings-Products/KingsCareer/blob/main/schedules/opportunity-status.md) re-reads
the roles recorded as open.

| Finding | Result |
|---|---|
| A 404, a full sentence saying the job is closed, an API that no longer lists it, a redirect to a list without it | Closed |
| A loose fragment on a page that still shows the role, a login wall, a challenge, a refusal | Unconfirmed |
| A record that is only a LinkedIn post, 21 days old | Expired |

This run never reopens a closed record; a sweep does, when the same posting is open again. With a markdown
pipeline the script writes nothing: the changes go through `pipeline-keeper`.

## The LinkedIn pause

At the first LinkedIn warning, whoever sees it writes the pause file with the date, and every skill and scheduled
run leaves LinkedIn alone for the rest of the day. A 429 (the sweep script retries once), a 401, 403, 999 or a login wall pauses; a
connection failure or a 5xx does not. The next day it ends by itself. The file is `linkedin-paused.txt` in the
profile, or the one the index names.
