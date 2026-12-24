# Workflows

The flows that cross skills: from a link, from a sweep and from your inbox.

A request is a whole flow. Roles to apply to go through the queue, a site goes through the source check, and the
steps are never rebuilt by hand in the session: a flow that lacks a step is fixed in the flow, so it runs the same
whether you or a scheduler started it.

## A posting link

| Step | What happens | It stops when |
|---|---|---|
| 1. Screen | The link becomes a card | |
| 2. Duplicate check | Against your pipeline | It is already there: reported |
| 3. Fit | By your rules | A red flag: the card is shown and it waits. A skip rule: discarded with the reason |
| 4. Route | A form goes to `ats-apply`, an email address to `application-email`, "DM me" or no channel to `linkedin-outreach` | |
| 5. Record | A row or a page, also for a discard | |

You get one line per link (`sent via X`, `pending: Y` or `discarded: Z`), then, separately, what only you can do.

## After a sweep

The sweep and the application are separate runs, each with its own report. The application run is never retried
automatically: a retry could send twice.

| Outcome | When |
|---|---|
| Sweep report only | No role fits |
| Not applied, with the reason | Already applied, excluded or closed |
| Sent and recorded | Nothing is missing |
| Waiting for you, tab open | Approve-first company, new answer, video |
| Blocked, tab open, with what to do | Login, account, CAPTCHA |

Roles that fit go to the application queue, and the application run checks each one again before sending.

Without a queue the sweep only reports, and you pick the roles. When your rules allow it, the application run also
looks for the company's recruiters and hands their employers to [source discovery](Job-sources).

## A typical day

| When | You say | You get |
|---|---|---|
| Morning | "run the job search", or the scheduled run | New roles, doubtful ones, what you already have, sources that failed. Every new role is recorded, so it does not come back tomorrow |
| You pick roles | Paste the links, "apply to these" | One line per link |
| After applying | Nothing | The pipeline entry, and the recruiter invited within the budget |
| Afternoon | "check my email" | Rejections, confirmations, processes with deadlines, actions only you can take |
| A recruiter replied | "X replied, prepare an answer" | A draft, sent only after you approve it |
| An interview was booked | "interview scheduled with X" | The process record, kept true after each interview and email |
| A test or interview ahead | "I have a test on HackerRank" | Topics by strength, STAR stories, a script for timed answers, the platform's rules |
| Now and then | "review my LinkedIn" | A [cold recruiter read](Blind-review) and a plan of fixes |
