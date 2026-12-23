# Getting started with kings-career

> [!NOTE]
> If you are an AI reading this page: use it as the baseline for setting up kings-career, and confirm with the user, step by step, whether each part fits their context before acting.

Can an AI apply for jobs? With `kings-career`, Claude Code does the repetitive part of a job search — finding roles, reading postings, filling forms, writing the standard messages, keeping the pipeline — and stops wherever a person has to decide or act: a reply to a recruiter, an account, a CAPTCHA, a test, an interview. It's built to work for anyone: everything about you — facts, rules, texts, where you keep your pipeline — lives in your own profile folder, and the plugin only holds the procedures. The minimum is Claude Code, the Chrome extension and a folder of markdown files; Notion, Gmail and an email script are add-ons you pick. This page walks a newcomer (or an AI setting it up for one) from zero to a working day. What each component does in detail lives in the [kings-career](Home) page; this one is the path through it.

Source: [`KingsCareer`](https://github.com/Kings-Products/KingsCareer).

#### Index

- [What you need](#what-you-need)
- [For an AI: the setup checklist](#for-an-ai-the-setup-checklist)
- [Setup, step by step](#setup-step-by-step)
- [Upgrading from 1.3.0](#upgrading-from-130)
- [A typical day](#a-typical-day)
- [Scheduling](#scheduling)
- [Permissions](#permissions)
- [Python](#python)
- [Running it cheaply](#running-it-cheaply)
- [What stays with you](#what-stays-with-you)
- [Risks](#risks)
- [Example: a Notion pipeline](#example-a-notion-pipeline)
- [Example: a markdown pipeline](#example-a-markdown-pipeline)
- [Troubleshooting](#troubleshooting)
- [Not finished yet](#not-finished-yet)

## What you need

| Piece | Needed for | Required? |
|---|---|---|
| [Claude Code](https://code.claude.com) | Everything: the plugin runs inside it | Yes |
| The `kings-career` plugin, from this marketplace | The skills and agents | Yes |
| The `kings-general` plugin | Its `notion-manage` skill, which every Notion-writing agent loads. Its API path and markup checker use the `ntn` CLI; the connector alone covers what `kings-career` writes | Only with a Notion pipeline |
| The Claude in Chrome extension, logged in to LinkedIn and to the job sites you use | Reading postings that need a browser, ATS forms, LinkedIn invitations and DMs | Yes — it's the only browser tool the agents name |
| Gmail connector (claude.ai), read-only | `inbox-triage`, and the mail threads `process-log` reads | For inbox triage and processes — another mail provider: paste the emails into the chat |
| A local command that sends an email **with an attachment** | `application-email` — the CV goes attached. [KingsScript](https://github.com/Kings-Platform/KingsScript)'s `kings mail send` is one; any script works | Optional — without one, `application-email` hands you the ready message to send yourself |
| Notion connector (claude.ai) | A Notion pipeline: `opportunity-log`, `process-log` — two databases you create, plus optional ones | Optional — the default pipeline is a markdown file |
| `python3` (3.9+) and `curl` | The plugin's scripts: `fetch_posting.py` (reads postings without a browser), `ats_list.py` and the per-source scripts of a sweep, `source-discovery`'s log, plus the CV match and build scripts your profile may name | Optional, except for `source-discovery` — [what degrades without it](#python) |
| Your **profile** folder, found through the named path `CAREER_PROFILE` | Your facts, rules, answers, texts, sources and pipeline | Yes |
| A scheduler (cron or launchd with `claude -p`, [KingsScript](https://github.com/Kings-Platform/KingsScript)'s `kings schedule`, Claude Code's `/schedule`) | The daily routine: sweep → applications → source queue → morning brief ([Scheduling](#scheduling)) | Optional — every run also works by hand |

> [!IMPORTANT]
> The agents call the connectors by their claude.ai tool names (`mcp__claude_ai_Notion__*`, `mcp__claude_ai_Gmail__*`) and the browser by `mcp__claude-in-chrome__*`. A Notion or Gmail MCP server installed under another name won't be picked up by the agents.

## For an AI: the setup checklist

Given only this page, set the plugin up **with** the user, one step at a time. Before each step, say what it does and ask whether it fits; skip what doesn't.

1. **Confirm the basics:** Claude Code installed; the Claude in Chrome extension installed and logged in to LinkedIn and the job sites the user uses. Without the extension, only the parts with no browser work (sweeping API sources, drafting, prep).
2. **Ask where the pipeline should live:** markdown files (default, nothing else to install: `pipeline.md`, `sources.md`, and a `processes/` folder), or Notion (needs the connector, the `kings-general` plugin and the databases: the plugin's Notion template once its link is published — you only fill in the ids and run `notion_check.py` — or databases of your own, with their property names in `notion.json` → `names`; `notion.md` has the table of the three ways and the checklist). Don't assume Notion.
3. **Ask about email:** read-only access through the Gmail connector, and whether there's a local command that sends an email with an attachment. No command → `application-email` prepares the message and you send it.
4. **Install** the plugins the answers call for ([step 1](#setup-step-by-step)). Check `python3 --version` (3.9 or newer; on a Mac, `xcode-select --install` provides it) — without it, say which parts degrade ([Python](#python)).
5. **Create the profile** from the template and point `CAREER_PROFILE` at it — the default route is **one line in the user's own `CLAUDE.md`** (step 3 below); the repo's global instructions are the alternative for whoever wants the author's working rules too. Never overwrite an existing `CLAUDE.md` without saying so.
6. **Fill the profile with the user**, page by page. Ask; never invent a fact, a salary, an answer or a text. Every value written as `e.g. …` in the template is an example of the shape, not a value. Leave empty what they don't know yet: the skills ask when they hit it.
7. **Set autonomy explicitly** in `rules.md`: whether applications may be submitted without per-item approval, whether standard invitations go automatically, the weekly invitation budget. When unsure, the safer default (show first).
8. **Dry run:** one posting link through `job-intake`, and stop before anything is sent. Then one `job-sweep` over the LinkedIn sources, or a source of your own added with `source-check`.
9. **Permissions and schedule**, only when the user wants unattended runs: the allow rules in [Permissions](#permissions), then the prompts in [Scheduling](#scheduling).

## Setup, step by step

**1. Install the plugins.**

```bash
claude plugin marketplace add Kings-Products/KingsCareer
claude plugin install kings-career@kings-career --scope user
# only with a Notion pipeline (its notion-manage skill):
claude plugin marketplace add Kings-Platform/KingsAI
claude plugin install kings-general@kingsai --scope user
```

To get new versions by itself: `/plugin` → Marketplaces → kings-career → Enable auto-update.

**2. Create your profile** from the template that ships in the plugin. The default location is `~/.kings-ai/career/`. The template is in the installed plugin's cache, so no clone is needed:

```bash
mkdir -p ~/.kings-ai
cp -r "$(ls -d ~/.claude/plugins/cache/*/kings-career/*/profile-template | sort -V | tail -1)" ~/.kings-ai/career
# or, from a clone: cp -r KingsCareer/profile-template ~/.kings-ai/career
```

The `*` after `cache/` is the marketplace name, so the command works whichever marketplace the plugin came from.

The profile is private: it holds your personal data. Never commit it to a public repo.

**3. Tell Claude where the profile is.** The skills, the hook and the scripts look for `CAREER_PROFILE` in this order, and the first match wins: the environment variable, then a line in the project's `CLAUDE.md` or `AGENTS.md`, then the same line in `~/.claude/CLAUDE.md`, then the default `~/.kings-ai/career`. The value is the profile folder or its `README.md`. A profile at the default path works with no setting; a profile elsewhere needs one of these:

- **One line in your own `CLAUDE.md`** (the usual route):

  ```markdown
  CAREER_PROFILE: ~/career/README.md
  ```

  A row `| CAREER_PROFILE | ~/career/README.md |` in a named-paths table works the same way.
- **The `CAREER_PROFILE` environment variable**, for anything that runs outside a session (a cron job, a script): `export CAREER_PROFILE=~/career`.

**4. Fill the profile.** A skill that finds an empty setting asks you once and writes the answer back; it never guesses. Start with the index and grow the rest as the skills ask:

| Page | What goes in | Start with |
|---|---|---|
| `README.md` | The index and its settings: languages, target roles, CV paths, the send-email command, the pipeline format, the weekly invitation budget, the sources page, scripted sources, the Discovery log, Application queue (a folder, or a command with `add` / `list` / `count` / `set` whose records carry a status: `Queued`, `To decide`, `Blocked`…) and Source queue folders | All of it (`none` where you don't have the thing) |
| `facts.md` | The external version of you: identity, experience, education, stories with numbers; an "Internal" section for what must never leak | Identity, experience, summary |
| `rules.md` | Presentation, never-say, targeting (what to apply to, what to skip), outreach (LinkedIn plan, invitation rules), applications (Easy Apply, tailored CV, cover letter, companies to approve first, new free-text answers, optional video or audio), red flags, autonomy overrides | Targeting and red flags |
| `answers.md` | The form answer bank: salary per context, work authorization, relocation, notice, degree, EEO | Before the first form |
| `templates/` | Your approved texts — `invite`, `dm`, `email`, `cover-letter`, `relocation` — per language; its README says where each one lives (a file here, or a doc elsewhere) | Before the first outreach or email |
| `sources.md` | Search terms, the target rule (which titles count), freshness, frequency, the LinkedIn sources ([method and script](https://github.com/Kings-Products/KingsCareer/blob/main/skills/job-sweep/sources-catalog.md)), your own sources (with the access `source-check` tested), companies to watch | Before the first sweep |
| `sites.md` | Site notes: what a specific site or platform taught the form fillers — written by the skills | Empty is fine |
| `pipeline.md` | Opportunities (the roles found — the sweep's memory), outreach and queue — and applications too, with a markdown pipeline | Empty is fine |
| `notion.md` | Only with `Pipeline format: notion`: the "Create the databases" checklist (property → type → options), database ids, the **Names** table (your property and section names — the agents read every name from it), property rules, page model, processes | When you choose Notion |

**5. Pick the pipeline format** in the index: a markdown table (the default — nothing to install) or `notion` ([both examples below](#example-a-notion-pipeline)).

**6. Try one posting.** Paste a posting link into Claude Code and say "look at this role". `job-intake` screens it, checks it against your rules and tells you the route in one line, before anything is sent.

## Upgrading from 1.3.0

The catalog no longer names job sites besides LinkedIn. A profile made with 1.3.0 may still list catalog sources (Himalayas, regional boards…) under "Catalog sources in use". The next sweep does not drop them and does not sweep them by guess: it hands each of those rows to `source-check`, which finds a method of its own for the site (a row under "Your own sources"), and the report lists the rows it handed over.

## A typical day

```mermaid
flowchart TD
    SW[job-sweep: new roles from your sources] --> PICK{You pick}
    LINK[A link someone shared] --> IN
    PICK --> IN[job-intake: screen, duplicate check, fit]
    IN -->|ATS form| ATS[ats-apply: tailored CV, then the form]
    IN -->|email address| EM[application-email]
    IN -->|DM me / no channel| LO[linkedin-outreach]
    IN -->|rule says skip| X[discard, with the reason]
    ATS --> REC[Record: opportunity-log or pipeline-keeper]
    EM --> REC
    LO --> REC
    SW -->|roles that fit, when the profile keeps an Application queue| JA[job-apply: applies on its own, reports what needs you]
    MAIL[inbox-triage: what came in] --> ST[Status updated]
    MAIL -->|a recruiter wrote| RD[reply-drafter: draft, you approve]
    MAIL -->|interview or test| PL[process-log + interview-prep]
```

| When | You say | What runs | What you get |
|---|---|---|---|
| Morning | "run the job search" (or the scheduled run) | `job-sweep`: the sources with a script first (no model), then `source-sweeper` agents in parallel | New and relevant roles, the doubtful ones, what's already in the pipeline, sources that failed — every new role recorded in your Opportunities (markdown) or as an opportunity page (Notion), so it doesn't come back tomorrow |
| You pick roles | paste the links, "apply to these" | `job-intake` → `job-screener`, then the route | One line per link: `sent via X`, `pending: Y` or `discarded: Z` |
| After a sweep (optional) | nothing — or "apply to the sweep's roles" | `job-apply` over the profile's Application queue, one role at a time | Sent, waiting for you (approve-first company, new answer, video — tab open), blocked (login, account, CAPTCHA — tab open), not applied |
| A form | (routed) | `ats-apply`: with a CV match command in the profile, the CV is tailored first (`cv-tailor` → `cv-match-reviewer`); then `form-filler` fills and the final click is made in the main session | The confirmation, the CV that went, and the free-text answers written in your name |
| A recruiter address | (routed) | `application-email` with your template and the CV attached | The message id |
| A "DM me" post | (routed) | `linkedin-outreach`: an invitation with your note, within the weekly budget; the rest is queued | Sent / queued / skipped |
| After applying | (automatic) | `opportunity-log` (Notion) or `pipeline-keeper` (markdown) | The pipeline entry |
| Afternoon | "check my email" | `inbox-triage` (read-only) | Rejections, confirmations, processes with deadlines, actions only you can take |
| A recruiter replied | "X replied, prepare an answer" | `reply-drafter` | A draft — sent only after you approve it |
| An interview was booked | "interview scheduled with X" | `process-log` (Notion) | The process page, kept true after each interview and email |
| A test or interview ahead | "I have a test on HackerRank" | `interview-prep` | Topics (strong / review / gap), STAR stories, a script for timed answers, the platform's rules |
| Now and then | "review my LinkedIn", "review my templates" | `blind-review` → `blind-reviewer` (Opus), then `profile-coach` (Opus) | A cold recruiter read, then a scored plan of fixes with ready-to-paste text, never applied alone |
| A new job site | "add this source" | `source-check` → `source-validator` | How to read it: API, HTML or browser — tested |
| More sources | "find new sources" | `source-discovery` → `linkedin-reader`, then `source-check` | Companies your recruiters worked at, deduped, each with its careers page validated |

The output is short on purpose: one line per posting, then, separately, what only you can do.

**A request is a flow.** A link means `job-intake` end to end (screen, duplicates, fit, route, record, outreach); a site means `source-check`; recruiters mean `source-discovery`; roles to apply to mean the queue and `job-apply`. The steps are never rebuilt by hand in the session — a flow that lacks a step is fixed in the flow, so it runs the same whether you typed the request or a scheduler did.

## Scheduling

The plugin is a routine. Six generic prompts ship in [`schedules/`](https://github.com/Kings-Products/KingsCareer/tree/main/schedules) — copy them into your profile, adjust the settings at the top and give them to a scheduler:

| Prompt | Runs | When |
|---|---|---|
| `job-sweep.md` | `job-sweep` over every active source; queues the roles that fit | Daily, morning |
| `job-apply.md` | `job-apply` over the application queue | Right after the sweep, never beside another browser job |
| `job-sweep-linkedin.md` | The LinkedIn sources of the sweep only | Daily, in the evening |
| `source-queue.md` | `source-check` over the leads waiting for the browser | Daily, when Chrome is free |
| `source-repair.md` | `source-check` repairs the scripts that stopped reading | Daily, after the sweep |
| `morning-brief.md` | `inbox-triage`, then a brief: today, emails that need you, processes, follow-ups, the latest sweep | Early; optionally again mid-afternoon |

Four ways to run them, from the simplest:

1. **By hand** — paste the prompt, or just say "run the job search".
2. **`claude -p` with cron or launchd** — `claude -p "$(cat schedules/job-sweep.md)" --chrome`, in a crontab line or a `launchd` plist (macOS; it also runs a job the machine slept through). The permissions below must be settled first: a headless run denies anything that would need an approval nobody is there to give.
3. **[KingsScript](https://github.com/Kings-Platform/KingsScript)'s `kings schedule`** — built for these runs: timed and on-demand jobs (`--on-demand --no-retry` for the application job the sweep triggers), resume after a usage-limit pause (the index's **Sweep resume command**), logs and a report page. `kings schedule check` is a real run, not a status check.
4. **Claude Code's `/schedule`** — cloud routines on a cron: fine for browser-free runs (an API-only sweep, the brief from the pipeline); the ones that need your logged-in Chrome run on your machine.

The sweep and the application run are separate on purpose, and the application run is never retried by the scheduler — a retry could send twice. The folder's [README](https://github.com/Kings-Products/KingsCareer/blob/main/schedules/README.md) has the details.

**A weekly status check.** A fifth prompt, [`opportunity-status.md`](https://github.com/Kings-Products/KingsCareer/blob/main/schedules/opportunity-status.md), runs once a week on a day with no sweep: it re-reads every role still marked open, closes the ones with evidence that they closed, leaves the rest unconfirmed and never reopens a closed record. The script that writes (`status_check.py apply`) is not in the permission list of the permissions page on purpose: allow it only if you accept an unattended run closing records on the evidence printed.

## Permissions

Claude Code asks before an agent is launched, a command is run or Claude in Chrome opens a new site. In a session you answer the prompt; an unattended run can't, so settle the rules first. Every rule, the settings file to put in the profile folder, what to do when a run's action is refused and what no permission unlocks are in one page: [`docs/permissions.md`](https://github.com/Kings-Products/KingsCareer/blob/main/docs/permissions.md).

In short: one `Agent(<agent name>)` rule per agent, one `Bash(python3 -I <plugin>/...)` rule per script and subcommand (never `Bash(python3 -I *)` or `Bash(curl *)`), one `ClaudeInChromeDomain(<exact host>)` per job site, the Gmail read tools only. A refused action leaves the run "ok" with the action undone: look for it in the run's log.

## Approving source scripts

A source that isn't a known job board is read by a script an agent wrote from its page. The sweep runs it only after you approved its exact content; until then an agent reads the source, which costs more.

```bash
R=<plugin>/skills/job-sweep/scripts/sources_run.py
python3 -I $R pending --scripts <scripts folder>        # what waits for you
python3 -I $R show --scripts <scripts folder> <id>      # the code, and what changed
python3 -I $R approve --scripts <scripts folder> <id>   # or --all, once, for scripts you already had
```

Approval is not a sandbox: an approved script runs with your access. Setting `rules.md` → Discovery → *Approve new and changed source scripts* to `automatic` approves **every** script in the scripts folder after each pull, including the ones pulled from a Notion database someone else can edit: use it only when you are the only one who edits it. `ask` is the default.

## Python

**Why Python, and why so little of it.** Every job source read by a script costs no model tokens: a sweep over hundreds of boards runs in seconds, in parallel, before any agent is launched; an agent reads only what no script can. A script is also deterministic — the same filter, the same date window, the same pagination every run, enforced in code instead of re-decided by a model — and auditable: it prints a total the caller compares with the page. The plugin's scripts are standard-library only, run with `python3 -I`, and fetch through `curl` (the system trust store), so there is nothing to `pip install` and no certificate setup.

**Version:** 3.9 or newer — the plugin's unit tests run on the 3.9.6 the macOS Command Line Tools ship. Install, from the smallest: `xcode-select --install` (the Command Line Tools; gives 3.9.x, enough) · the python.org installer (3.13; the scripts don't hit its missing certificate store because they fetch with `curl`) · `brew install python`. Linux: the system `python3` is usually 3.9 or newer. Not verified on this author's machine: a Mac with no Command Line Tools — there `/usr/bin/python3` is reported to be a stub that offers to install them when run; confirm on a clean Mac. The plugin targets macOS (the browser extension, `pbpaste`, `osascript`).

**Per feature, without `python3`:**

| Script | Used by | Without Python | Fallback |
|---|---|---|---|
| `opportunity-log/scripts/fetch_posting.py` | `opportunity-log` (`--supports` preflight), `opportunity-analyst` (the posting's literal text), sweepers in card mode | Every posting goes through the browser: an agent and a tab per posting; the Notion description block is written by hand by the analyst; a LinkedIn post's exact date is lost | The agent's own browser tab — built in |
| `job-sweep/scripts/ats_list.py` | `source-sweeper`, API groups | The sweeper falls back to `curl` and filters titles itself: works, but pagination and filtering become the model's judgment (tokens, risk of reading only the first page) | Manual `curl`, in the agent's procedure |
| `job-sweep/scripts/sources_run.py` and the per-source scripts | `job-sweep` step 2b, `source-check` §4b | No scripted sources: every source is read by an agent, every run | The agents — leave **Scripted sources** at `none` |
| `job-sweep/scripts/mode_level.py` | optional, after the runner | The agents read mode and level from the text | — |
| `source-discovery/scripts/discovery_log.py` | `source-discovery` — "never by hand" | **The skill doesn't run** | None |
| CV match (the plugin's `cv_match.py` with your `cv-vocabulary.json`) and build (your own script) | `ats-apply` → tailored CV | No tailored CV | The CV as it is — built in |
| `kings-general`'s `check_markup.py` | the read-back after a Notion write | No checker (it also needs the `ntn` CLI) | `notion-fetch` and look for escaped syntax — built in |

In short: without Python, screening, applying (with the CV as it is), email, outreach, inbox, replies, prep, blind review and Notion still work; sweeps cost more and paginate less reliably; `source-discovery` doesn't run.

## Running it cheaply

Every posting read through a browser costs an agent, a tab and minutes; through an API it costs a script. The plugin is built around that:

- **API and scripts first, the browser last.** `source-check` climbs a ladder for each job source — public API or feed, embedded data, plain HTML, the page's own calls — and only records a source as browser-only after trying the rest; when your profile keeps per-source scripts, it also writes the source's script to the plugin's [contract](https://github.com/Kings-Products/KingsCareer/blob/main/skills/job-sweep/script-contract.md), and `job-sweep` runs all of them first, in one command, with no model. `job-sweep` reads ATS boards through their public APIs (Greenhouse, Lever, Ashby, Workable, Recruitee…) to confirm a role is still open. `fetch_posting.py` gets a posting's literal text without a browser for the ATSs it knows; `--supports` tells the caller up front which postings need one (it is a real fetch — no tokens, but it needs the network, and a posting that is gone also routes to the browser).
- **Read-only browser agents run in parallel, each in its own tab.** Before a batch the session opens an **anchor tab** and keeps it until the last agent returns: Chrome removes an empty tab group, and with it the tabs of the agents still running.
- **Agents that click or type run one at a time** (`form-filler`, Easy Apply): they work on the window's active tab. The submit click itself is made in the main session, so your approval applies to that one action.
- **The right model per job:**

| Model | Agents | Why |
|---|---|---|
| Haiku | `opportunity-writer`, `history-keeper`, `pipeline-keeper`, `cv-match-reviewer`, `posting-briefer` | Mechanical: write what they're given |
| Sonnet | `job-screener`, `source-sweeper`, `sweep-verifier`, `source-validator`, `linkedin-reader`, `cv-tailor`, `opportunity-analyst`, `process-analyst`, `profile-filler` | Read and decide |
| Opus | `blind-reviewer` | Judgment with no context |
| Opus | `profile-coach`, `answer-writer` | Rewrites and answers that must stay true to the facts |
| The session's | `form-filler` | Inherits |

- **Skills hold the order, the profile holds the rules.** A rule changes in one place, your profile; no skill keeps a copy.

## What stays with you

- **Nothing reaches a person without your approval** where it matters: a reply to a recruiter is always shown first, and that can't be overridden. An application is submitted without per-item approval only when your `rules.md` grants it; invitations with your standard note go automatically within the weekly budget unless `rules.md` says otherwise. **Approving a text is not approving the send:** after showing a draft the skill asks "send?" and waits for your yes, and after any change it shows the whole text again. A reply goes without the CV unless they asked for it.
- **Never done by the AI:** typing a password, creating an account, logging in, solving a CAPTCHA, typing a document number, taking a test, answering a screening, recording an audio or video. The plugin prepares; you perform. On a site that needs an account it pre-fills the sign-up (name, email, country, phone) and leaves you the password, the terms and the create click; a "tell us about yourself" field gets your cover letter tailored to the posting, not a question back to you.
- **Never worked around:** a blocked site, a LinkedIn limit, a paywall — reported and queued.
- **Never claimed:** a skill or a number your facts don't support. A missing must-have is named honestly or left out.

The full table, with the defaults and what your profile can change: [AI autonomy](Home#ai-autonomy).

## Risks

The plugin works through your logged-in browser and runs code on your machine. Know what that means:

- **LinkedIn can restrict your account.** Automating invitations, messages or page reads goes against
  LinkedIn's terms of use; it limits or restricts accounts that do it, and this plugin uses the web app
  and an internal API with your session. Weekly caps and the pause file (the first LinkedIn warning stops every LinkedIn step for the day) reduce the chance, they don't remove it.
- **Reading a profile counts as a visit.** The person sees it. `linkedin-outreach` avoids opening profiles;
  `source-discovery` reads recruiters' profiles in batches, so it is off until your rules turn it on.
- **Other sites have terms of use too.** Scraping, auto-filling forms or creating sign-ups can break
  them. A site may block your IP or your account; you answer for what runs in your name.
- **Source scripts run with your access.** A script written from a web page is code. The runner executes
  it only after you approved its exact content (`sources_run.py pending`, `show`, `approve`), and a
  changed script waits for you again. That protects against code nobody read; it is not a sandbox: an
  approved script can read your files and use your network and your sessions. With a Notion sources
  database, anyone who can edit it can write a script, so approve only what you read. Scheduled runs
  never approve, unless your rules set it to `automatic`, which approves every script in the scripts folder,
  including the ones pulled from a Notion database someone else can edit: use it only when you are the only one
  who edits it. The permission rules of scheduled runs are in [`docs/permissions.md`](https://github.com/Kings-Products/KingsCareer/blob/main/docs/permissions.md).
- **Pre-filled forms and sent messages are real.** Read the rules that make the plugin ask first, and
  keep them.

## Example: a Notion pipeline

Optional — pick it only if you already live in Notion. `Pipeline format: notion` in the index, and the profile's `notion.md` filled from the [template](https://github.com/Kings-Products/KingsCareer/blob/main/profile-template/notion.md): you create the databases by its "Create the databases" checklist (every property with its type and options — the agents never change a schema), write their ids, and rename the Names table. Two are required; processes, meetings, contacts and sources are optional. Fictional data throughout.

| Database | Shared? | One page per | Example title |
|---|---|---|---|
| Opportunities | Shareable — the posting, nothing about you | Posting | `Acme Robotics → Senior iOS Engineer` |
| Applications | Private — what you sent and how it's going | Application, related to its opportunity | `Acme Robotics → Senior iOS Engineer` |
| Processes (optional) | Private | Selection process, once an interview is booked | `Acme Robotics` |
| Sources (optional) | Private | Job source, when you'd rather keep the sweep's sources in Notion than in `sources.md` | `Acme Robotics` |

An opportunity's properties, decided from the posting only:

| Property | Value |
|---|---|
| Company | Acme Robotics |
| Link | `https://jobs.example.com/acme/123` |
| Model | Remote |
| Country | Brazil, Mexico |
| Pay | empty — the posting publishes none |
| Seniority | Senior |
| Technologies | Swift, SwiftUI |

Its body: an Overview with the must-haves, the official Contact, and the posting's literal text in a synced block. The application holds `Status` (Applied → Confirmed → In progress → Rejected / No return / Closed), `Sent on`, `Channel`, `Platform`, `Language`, `Expectation sent`, `Gaps`, and the answers as sent. `inbox-triage` and `reply-drafter` move the status and append a dated line; `process-log` keeps the process page — phase, money, contract, contacts and a history table — from the meeting transcripts and the mail.

A posting saved without an application is one kept for someone else: the Opportunities database doubles as a list you can share with a friend.

## Example: a markdown pipeline

The default, and enough to run the whole flow from sweep to application. One file, `pipeline.md`, written only by the `pipeline-keeper` agent, newest first:

```markdown
## Opportunities

| Found | Company | Role | Link | Source | Location / mode | Status | Note |
|---|---|---|---|---|---|---|---|
| 2026-10-28 | Northwind Health | iOS Engineer | https://jobs.example.com/northwind/88 | LinkedIn | Remote, LATAM | applied | |
| 2026-10-28 | Contoso | Mobile Engineer (React Native) | https://jobs.example.com/contoso/12 | company site | Remote | skipped: other stack | |
| 2026-10-27 | Acme Robotics | Senior iOS Engineer | https://jobs.example.com/acme/123 | job-intake | Remote, Brazil / Mexico | applied | |

## Applications

| Date | Company | Role | Channel | Contact | External id | Status | Next step |
|---|---|---|---|---|---|---|---|
| 2026-10-28 | Northwind Health | iOS Engineer | email | Jane Doe | msg-4f2a | sent | |
| 2026-10-27 | Acme Robotics | Senior iOS Engineer | greenhouse | | 123 | in-process | Take-home by 2026-11-03 |

## Outreach

| Date | Person | Company | Kind | Language | Status |
|---|---|---|---|---|---|
| 2026-10-28 | Jane Doe | Northwind Health | invite | en | sent |

## Queue

| Opened | Item | Blocked by | Owner |
|---|---|---|---|
| 2026-10-27 | Contoso — create the Workday account | account | user |
```

The Opportunities table is the sweep's memory: a role recorded there (applied, skipped or still open) doesn't come back as new on the next run, and the application queue points at it by link. With markdown there are no opportunity **pages** (the posting's literal text) and no process pages: `opportunity-log` and `process-log` need Notion; a process lives in the application row's status and next step. Outreach and the queue stay in markdown in both formats — the weekly invitation budget is counted there.

## Troubleshooting

- **"Permission denied … on this domain"** from a Chrome tool: Claude Code's own per-domain list, not the site. Allow the host (`ClaudeInChromeDomain(<host>)` — [Permissions](#permissions)) and run again; `rules.md` → Autonomy can let the AI add it itself.
- **"Browser extension is not connected"** mid-session (after the Mac slept, for instance): ask Claude to invoke the `claude-in-chrome` skill and call the tabs tool again before restarting the extension or Chrome. Scheduled runs start with `--chrome` and don't need this.
- **An action was blocked by the automatic approval step** (an email, a submit): it isn't the plugin asking — it's a classifier treating the action as a real-world transaction. The skills avoid it by making the click in the main session with the text shown first; a text nobody saw in the chat is the usual cause.
- **A sweep stopped on the usage limit:** "resume the sweep" continues the same run when the index names a Sweep resume command; without one the run can only be started again.
- **A source's state looks stale** (last run, on/off): with a Sources pull in the profile, the skills refresh the mirror before stating anything; by hand, run the pull.

## Not finished yet

- **[`fetch_posting.py`](https://github.com/Kings-Products/KingsCareer/blob/main/skills/opportunity-log/scripts/fetch_posting.py)** reads only the sources its docstring lists (that list is the one kept up to date); anything else goes through the browser, and `--supports <url>` says which case a posting is — by really fetching it (no tokens, but network needed; a posting that is gone also exits 2).
- **The LinkedIn Easy Apply playbook** matches the Easy Apply button in both Portuguese and English, but the step buttons it names (`Avançar` / `Revisar` / `Avaliar` / `Enviar candidatura`) are listed in Portuguese only — with LinkedIn in English, read them as Next / Review / Submit application.
- **Card mode** of `source-sweeper` and `opportunity-analyst` is used by a sweep that writes pages through the Notion scripts in [`skills/job-sweep/scripts/notion/`](https://github.com/Kings-Products/KingsCareer/tree/main/skills/job-sweep/scripts/notion).
- **A tailored CV** needs a CV match command and a build command (the index names them). The plugin ships the match (`cv_match.py`, with the vocabulary in your profile); the build, which prints your CV as a PDF, is yours.
- **Releases:** the plugin is versioned: each merge to `main` that changes it gets a release (see `RELEASES.md` in the repository).
