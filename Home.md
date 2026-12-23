# kings-career

![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?logo=claude&logoColor=white)

</br>

Job search as an **operation**: a posting link comes in; a screened, applied and recorded result comes out, with the human only where the human is needed.

Everything personal lives **outside** the plugin, in the candidate's profile, found through the named path `CAREER_PROFILE`. The plugin holds the procedures; the profile holds the facts, the rules, the texts and the pipeline. Point the name at another profile and the same plugin serves another person.

Source: [Kings-Products/KingsCareer](https://github.com/Kings-Products/KingsCareer). Until 10/12/2026 it lived in [KingsAI](https://github.com/Kings-Platform/KingsAI) as `plugins/kings-career`; its history came along.

#### Index

- [How it works](#how-it-works)
- [What it needs, and what's optional](#what-it-needs-and-whats-optional)
- [Setup](#setup)
- [Pre-setup and reports](#pre-setup-and-reports)
- [Why](#why)
- [The big picture](#the-big-picture)
- [Flow](#flow)
- [Components](#components)
- [Notion pipeline](#notion-pipeline)
- [Sweep order, status check, CV match and the LinkedIn pause](#sweep-order-status-check-cv-match-and-the-linkedin-pause)
- [AI autonomy](#ai-autonomy)
- [The profile](#the-profile)

## How it works

You talk to Claude Code in plain words ("look at this role", "run the job search", "any news in my inbox?"); each request lands on a **skill**, which holds the order of the work and hands the heavy or risky parts to **agents** with few tools and a fixed output. Together they cover the whole loop of a job search:

| Process | What happens | Main pieces |
|---|---|---|
| **Find roles** | Your job sources (LinkedIn, which the plugin ships, and the sites and company boards you add) are swept on a schedule; closed, duplicate and off-target roles are dropped; new sources are found through the recruiters in your network and validated before they enter the sweep | `job-sweep`, `source-check`, `source-discovery` |
| **Screen a posting** | A link becomes a structured card (company, role, location, requirements, pay, channel, red flags), checked against what you already applied to and against your rules | `job-intake`, `job-screener` |
| **Apply** | Through the posting's form (one playbook per ATS) or by email; the CV can be tailored to the posting first, using only facts you already have. A sweep can hand the roles that fit to an application run of its own, which applies to each and leaves only what needs you | `ats-apply`, `form-filler`, `cv-tailor`, `application-email`, `job-apply` |
| **Reach out** | Connection invitations with a note and DMs from your templates, within a weekly budget | `linkedin-outreach` |
| **Follow up** | Recruiter replies drafted for your approval; the inbox sorted into rejections, confirmations, interviews and actions for you; each selection process kept up to date | `reply-drafter`, `inbox-triage`, `process-log` |
| **Prepare and improve** | Interview topics, stories and scripts; a cold recruiter read of your CV, LinkedIn and messages | `interview-prep`, `blind-review` |
| **Record** | Every action leaves a row (or a page) in your pipeline, so nothing depends on the conversation's memory | `pipeline-keeper`, `opportunity-log` |

What you decide stays with you: anything a person must say or sign, accounts, CAPTCHAs, tests and interviews ([AI autonomy](#ai-autonomy)).

## What it needs, and what's optional

The core is small: the plugin, a browser and a folder of markdown files. Everything else is an integration you add when it pays off — skip it and the plugin keeps working, only that part changes.

| Piece | Status | Why it's used | Without it |
|---|---|---|---|
| [Claude Code](https://code.claude.com) + the `kings-career` plugin | **Core** | Runs the skills and agents | — |
| ![Claude in Chrome](https://img.shields.io/badge/Claude_in_Chrome-D97757?logo=claude&logoColor=white), logged in to LinkedIn and your job sites | **Core** | LinkedIn (invitations, DMs, reading profiles), ATS forms, postings that need a browser | Only the browser-free parts work: API sources, drafts, prep |
| Your **profile** folder (`CAREER_PROFILE`) | **Core** | Your facts, rules, answers, texts, sources and pipeline — the plugin holds procedures, never your data | Only `blind-review` runs, with everything given in the chat |
| ![Notion connector](https://img.shields.io/badge/Notion_connector-000000?logo=notion&logoColor=white) + the [kings-general](https://kings-platform.github.io/KingsAI/plugins/kings-general.html) plugin | Optional | A richer pipeline: shareable opportunity pages with the posting's text, private application pages, one page per selection process | The pipeline is a markdown table in the profile (the default); `opportunity-log` and `process-log` are skipped |
| ![Gmail connector](https://img.shields.io/badge/Gmail_connector-EA4335?logo=gmail&logoColor=white), read-only | Optional | Inbox triage, recruiter threads for `process-log` | You tell Claude what arrived |
| A local send-email command that attaches a file (e.g. [KingsScript](https://github.com/Kings-Platform/KingsScript)'s `kings mail send`) | Optional | Email applications sent for you, with the CV attached — email connectors can't attach | `application-email` hands you the ready message (recipient, subject, body, attachments) to send yourself |
| The `kings` CLI ([KingsScript](https://github.com/Kings-Platform/KingsScript)) | Optional | Scheduled runs; a line per skill and script run in its daily log | Nothing changes: no log is written |
| The Notion CLI (`ntn`), logged in | Optional | Pre-setup copies of texts and rules kept in Notion, and the Notion scripts of a sweep | Markdown profiles never call it; the flows read the profile's markdown files |
| Playwright | Optional | Sources whose list only a rendered page shows, read by script | A browser agent reads them |
| `python3` (3.9+ — the macOS Command Line Tools' `python3` is enough) and `curl` | Optional | `fetch_posting.py` (reads postings without the browser), the ATS reader and the per-source scripts of a sweep, `source-discovery`'s log, the CV match and build scripts your profile may name | The browser reads the postings; sweeps cost more; the CV is sent as it is; `source-discovery` doesn't run — [the table](Getting-started#python) |

## Setup

```bash
claude plugin marketplace add Kings-Products/KingsCareer
claude plugin install kings-career@kings-career --scope user
# only with a Notion pipeline (notion-manage), from the KingsAI marketplace:
claude plugin marketplace add Kings-Platform/KingsAI && claude plugin install kings-general@kingsai --scope user
mkdir -p ~/.kings-ai
cp -r "$(ls -d ~/.claude/plugins/cache/*/kings-career/*/profile-template | sort -V | tail -1)" ~/.kings-ai/career
# fill the profile; a skill that hits an empty setting asks, it never guesses
```

`CAREER_PROFILE` resolves through one line in your `CLAUDE.md` (for example `CAREER_PROFILE: ~/career/README.md`); when nothing maps the name, the skills use `~/.kings-ai/career/README.md` if it exists. The whole path for a newcomer, with a typical day, scheduling, permissions and examples: [Getting started with kings-career](Getting-started).

## Pre-setup and reports

**Pre-setup.** A `PreToolUse` hook on the `Skill` tool runs `hooks/pre_setup.py` before any skill of this plugin starts. When the profile's `notion.json` names a `texts` page and a `rules` page (ids; an empty value or a template placeholder counts as none), the hook copies both to `<profile>/.cache/` through the `ntn` CLI, so a flow reads one local file instead of looking each item up. The copies are refreshed when they are older than 30 minutes (`KINGS_CAREER_PRESETUP_TTL_MIN` changes it). A failed refresh is not retried for a few minutes. Without those pages the hook does nothing and prints nothing: the flows read the profile's markdown files.

**Reports.** A sweep opens its report **before reading any source** and updates it after each step, so a run can be followed from its first minute. It lives in one place: the profile's own report tool when it has one (a Notion page), otherwise a markdown file (`<Sweep reports folder>/<date>.md`, or `report.md` in the run folder). Never both.

**Scripts that recovered.** The sources runner retries a failing script once. When the retry works, the first error is kept (`first_error` in `script-results.json`, a `RECOVERED` line in its output) and the report lists it, so a source that only works on the second try doesn't go unnoticed.

## Why

A job search run with an AI assistant has:

- **Volume:** dozens of postings a week, each on a different channel
- **Rules:** how to present yourself, what never to say, salary bands
- **State:** where you applied, who was contacted, what's pending with you
- **External limits:** weekly invitation caps, browser permissions, CAPTCHAs

Kept in the conversation, that gets lost at the first context compaction and costs tokens on every posting. The plugin separates:

| Layer | Lives in | Public? |
|---|---|---|
| **Engine** — skills, agents, playbooks | the plugin | yes |
| **Profile** — facts, rules, answers, templates | `CAREER_PROFILE` | no |
| **State** — the pipeline | the profile | no |

## The big picture

The sweep feeds the applications; source discovery adds new sources for the next sweep, and, when your rules
turn it on, the recruiters found after each application feed it too:

```mermaid
flowchart TB
    subgraph SWEEP["1 · Job sweep — job-sweep"]
        direction LR
        A["Scripted sources<br/>sources_run.py, no model"] --> C["Cards"]
        B["Other sources<br/>source-sweeper agents"] --> C
        C --> O["Origin of each posting<br/>origin.py, no model"]
        O --> D["Duplicates<br/>pipeline check by origin and text"]
        D --> E["Read at the origin and record<br/>posting-briefer · pipeline"]
        E --> F{"Fits the rules?"}
        F -- "yes" --> Q["Application queue"]
        F -- "for you to decide" --> U(["You"])
        U -- "apply" --> Q
    end

    subgraph APPLY["2 · Applications — job-apply"]
        direction LR
        G["Still open and not applied?"] --> R{"Route"}
        R -- "form / Easy Apply" --> H["Tailored CV<br/>cv-tailor · cv-match-reviewer"]
        H --> I["Fill the form<br/>form-filler · ats-apply"]
        R -- "email" --> J["application-email"]
        I --> K["Record the application"]
        J --> K
        K --> L["Invite the role's recruiter<br/>linkedin-outreach"]
    end

    subgraph SOURCES["3 · New sources — source-discovery · source-check"]
        direction LR
        M["Recruiters' employers<br/>linkedin-reader"] --> N["Find each company's job board"]
        N --> W["Cheapest way to read it<br/>source-validator: API, page, browser"]
        W --> P["Record the source and its script"]
        S["Repair the scripts<br/>that stopped reading"] --> P
        P --> T(["Read by the next sweep"])
    end

    SWEEP -- "queued roles" --> APPLY
    L -. "optional: the company's recruiters" .-> M
```

## Flow

```mermaid
flowchart TD
    L[Posting link] --> S[job-screener agent]
    S -->|card| I[job-intake skill]
    I --> D{Already in the pipeline?}
    D -->|yes| STOP[Report, stop]
    D -->|no| F{Fit by rules.md?}
    F -->|red flag| SHOW[Show the card, wait]
    F -->|skip rule| X[Discard with the reason]
    F -->|ok| R{Channel}
    R -->|ATS form| A[ats-apply skill] --> FF[form-filler agent]
    R -->|email address| E[application-email skill]
    R -->|DM me / none| O[linkedin-outreach skill]
    FF --> REC{Pipeline format}
    E --> REC
    REC -->|notion| OL[opportunity-log skill] --> AN[opportunity-analyst agent] --> OW[opportunity-writer agent] --> PAGES[Opportunity page + Application page]
    REC -->|markdown| K[pipeline-keeper agent] --> ROW[One row in the pipeline]
    O --> K
    X --> K
    I -. author not connected .-> O
```

After a sweep, the same routes run unattended:

```mermaid
flowchart TD
    SW[job-sweep] --> T{Roles that fit?}
    T -->|none| END[Sweep report only]
    T -->|some| Q[Application queue: a folder, one file per run — or a queue command, one record per role]
    Q --> JA[job-apply: own run, own report]
    JA --> CHK{Already applied / excluded / closed?}
    CHK -->|yes| NA[Not applied, with the reason]
    CHK -->|no| RT[Route: ats-apply, application-email, linkedin-outreach]
    RT -->|nothing missing| SENT[Sent, recorded]
    RT -->|approve-first, new answer, video| WAIT[Waiting for you: tab open]
    RT -->|login, account, CAPTCHA| BLK[Blocked: tab open, what to do]
```

The sweep and the application are separate runs on purpose: each has its own report, and a sweep that found nothing to apply to ends there. What starts the second run is the scheduler's business — by hand, `claude -p` under cron or launchd, [KingsScript](https://github.com/Kings-Platform/KingsScript)'s `kings schedule` (an on-demand job, `--on-demand --no-retry`, that the sweep's after-finish hook starts with `kings schedule trigger`) or Claude Code's `/schedule`. Generic prompts for the six runs ship in the plugin's [`schedules/`](https://github.com/Kings-Products/KingsCareer/tree/main/schedules) folder ([Scheduling](Getting-started#scheduling)). The application run is never retried automatically: a retry could send twice.

The user sees **one line per link**, plus what only they can do.

## Components

| Component | Type | What it does | Stops for the user when |
|---|---|---|---|
| `job-intake` | ![Skill](https://img.shields.io/badge/skill-blue) | Entry point for a posting link: screen, duplicate check (Notion or the markdown log), fit by the rules, route, record | Red flag; seniority gap with `ask first`; Easy Apply when the rules don't let the AI submit it |
| `ats-apply` | ![Skill](https://img.shields.io/badge/skill-blue) | Resolves every answer from the profile; tailors the CV to the posting when the profile names a CV match command (`cv-tailor`, then `cv-match-reviewer`); hands the form to `form-filler` with the platform playbook and the profile's site notes, makes the final submit click, records | A question with no answer in the bank; a blocked platform |
| `platform-profile` | ![Skill](https://img.shields.io/badge/skill-blue) | Creates or completes a profile on a talent platform or job board (Revelo, Uplers, Welcome to the Jungle, AI-training pools, an ATS candidate portal): resolves every section from the facts and answers, hands the editor to `profile-filler`, removes what the platform's CV parser imported wrong, files what the site taught in the site notes | Account creation, password, CAPTCHA, terms; the final publish or submit-for-review click is the session's |
| `application-email` | ![Skill](https://img.shields.io/badge/skill-blue) | Template in the posting's language; lines the template marks as dynamic (e.g. the stack) get the posting's required skills the facts support; CV attached, sent through the profile's own command | Red flag |
| `linkedin-outreach` | ![Skill](https://img.shields.io/badge/skill-blue) | Invitation with note or DM from the templates; counts the weekly budget; queues the rest (profile visits meanwhile); withdraws old pending invitations on request | Never sends past the budget |
| `reply-drafter` | ![Skill](https://img.shields.io/badge/skill-blue) | Reply to a recruiter in the profile's tone | Always — shown before sending |
| `inbox-triage` | ![Skill](https://img.shields.io/badge/skill-blue) | Classifies recent email (rejection, confirmation, process, action for the user, noise); updates the application's status (Notion page or markdown row); a process email goes on to `process-log` when the profile has a processes database | Activation links, replies |
| `job-sweep` | ![Skill](https://img.shields.io/badge/skill-blue) | Sweeps the profile's sources (LinkedIn, and the user's own: sites, lists, company boards): first the sources that have a **script** ([contract](https://github.com/Kings-Products/KingsCareer/blob/main/skills/job-sweep/script-contract.md), run by `sources_run.py` with no model, when the profile's index names **Scripted sources**), then the rest through `source-sweeper` agents in parallel; drops what is closed, already in the pipeline (the Opportunities table or the Notion opportunities) or off-target, and records what it found so it doesn't come back as new; LinkedIn ships with its method and script in the [catalog](https://github.com/Kings-Products/KingsCareer/blob/main/skills/job-sweep/sources-catalog.md). A sweeper is in only when its cards are: one that returns with its crawl still running is told to finish. A sweep the usage limit or credits stopped resumes where it stopped ("resume the sweep") | Never applies — the user picks, or the roles that fit go to the profile's Application queue for `job-apply` |
| `job-apply` | ![Skill](https://img.shields.io/badge/skill-blue) | Applies to the roles a sweep queued, in a run of its own: claims the queue (the folder's files, or the `Queued` records of a queue command, each outcome set back on its record: Applied, Blocked, trash), re-checks each role (already applied, excluded, closed), applies one at a time through `ats-apply` / `application-email` / `linkedin-outreach`, runs the outreach step after each application as `job-intake` does, writes each result as soon as the role ends (a stopped run resumes without applying twice), records in Notion or in the markdown pipeline, reports sent / waiting for you / blocked / not applied | A company on the approve-first list, a new free-text answer, an optional video, a salary question, a red flag (form filled, tab open); a login, account or CAPTCHA (blocked) |
| `source-check` | ![Skill](https://img.shields.io/badge/skill-blue) | Validates a job source before it enters the sweep (and re-validates the ones on the browser): API or feed first, plain HTML next, the browser last; records the tested method through the profile's [sources command](https://github.com/Kings-Products/KingsCareer/blob/main/skills/source-check/sources-command.md) — or, without one, writes the row on the sources page. Leads that need the browser wait in the profile's source queue for a run of their own: it validates by curl in batches of ~20, then the browser for the leads left over, 4 at a time; each validator writes its result file itself, and the results are recorded (with their scripts) after every batch, never only at the end. When the profile keeps per-source scripts, a source recorded on is finished only with its script (written to the contract, run, compared with the page, stored); every source recorded off says why (not tech, browser only, CAPTCHA, login, robots, down, no listing…); a CAPTCHA is never solved — the tab is left for you and the source goes off with that reason | A login, a paywall, a challenge (left open for you, the source recorded off) |
| `source-discovery` | ![Skill](https://img.shields.io/badge/skill-blue) | Finds new sources through the recruiters in your LinkedIn network: every company they worked at, deduped against a log and the sources page, website read, then handed to `source-check` | Stops at the first LinkedIn warning |
| `interview-prep` | ![Skill](https://img.shields.io/badge/skill-blue) | Topics, STAR stories with numbers, audio scripts, platform rules | Always — prepares, never performs |
| `blind-review` | ![Skill](https://img.shields.io/badge/skill-blue) | A recruiter's cold read of the LinkedIn profile, the CV and the outreach messages (connection note, DM, reply, application email — templates included, placeholders filled as a real send) against the target role; then `profile-coach` turns the profile and CV reports into an improvement plan. Also runs without a profile ([guide](Blind-review)) | Never edits the profile — the plan goes to the user |
| `opportunity-log` | ![Skill](https://img.shields.io/badge/skill-blue) | Saves a posting to the pipeline (with a markdown pipeline it records the rows through `pipeline-keeper`). With Notion: the shareable opportunity page with the posting's literal text, and the private application page; batches the two agents below | A posting nobody can read (asks for the text) |
| `process-log` | ![Skill](https://img.shields.io/badge/skill-blue) | Keeps each selection process true — a page in the Notion processes database, or a file in the profile's `processes/` folder with a markdown pipeline: creates it when an interview is scheduled, then reads the meeting transcript and the recruiter's mail to update phase, money, contract, overview, contacts and history; runs the two agents below per process | Mail is read-only — never sends or drafts |
| `job-screener` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Reads a posting or post (follows the redirect) → structured card. Tries `WebFetch` first; the browser only when that comes back empty or behind a login, in a tab it creates, checks and closes itself (other agents run in parallel) | Login walls |
| `blind-reviewer` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Opus. Reviews one profile, CV or message as a stranger recruiter would: gets only the role, the artifact (for a message, also the channel and what the recipient has in hand), the report language and the output path — no facts, no history, no earlier reviews. Ignores owner-only UI when the browser is logged in as the owner | Owner-only view: the rendered language may differ from a stranger's |
| `profile-coach` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Opus. Runs only after the blind reviews, and knows the candidate: sorts each finding against the facts (real problem, true but not shown, misread, lacks it, can't tell), scores each artifact 0–10 now → after, and writes each fix with the current text, a ready-to-paste rewrite and the fact behind it. Asks only questions that unlock a fix | A gap nothing supports is never a fix; nothing it knows goes back to a reviewer |
| `source-sweeper` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Sonnet. One group of sources: reads each list the cheapest way that works, confirms every role is open, applies the targeting, returns cards | Never — reports a source it couldn't read |
| `sweep-verifier` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Sonnet. Reads the sweep's cards that may duplicate a role the pipeline already has and decides each from the posting's text, not its title: duplicate, merge (a country copy of a role recorded today) or new (with the earlier page as `previous` when the role was recorded on an earlier day); names the employer on every card it keeps | A card it cannot decide (a candidate page it cannot read) — reported |
| `posting-briefer` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Haiku. Follows a new sweep card to the page where one really applies, checks that origin against the pipeline and writes the card's briefing from it | Never fills a form, logs in or applies |
| `source-validator` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Sonnet. One source: climbs ATS API → feed or data in the page → plain HTML → the page's own calls (own tab), tests the method with curl and counts it against the page | Never — gets around no login, challenge or paywall |
| `linkedin-reader` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Sonnet. Read-only LinkedIn pages for `source-discovery`: recruiter connections, every employer of a recruiter, a company's About page | Never clicks Connect, Follow or Message; stops at the first LinkedIn warning |
| `form-filler` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | One ATS form from a playbook and resolved answers; fills, verifies and stops before the submit button (`SUBMIT: no`, the default) | Account, login, CAPTCHA, document numbers, unanswered questions |
| `profile-filler` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Sonnet. One platform's profile editor: maps every section and field (map mode) or fills it section by section from the resolved values, saving and reading each one back | Never deletes, logs in or submits the profile for review |
| `answer-writer` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Opus. Writes a form's new open answers in your voice, only with facts you have | No fact supports an answer — it says so |
| `cv-tailor` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Sonnet. Tailors the CV to one posting from the base CV's keyword report: rewrites only the blocks the profile allows, with facts already in the master CV or the facts file; builds the PDF and checks it again | Never sends anything |
| `cv-match-reviewer` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Haiku. Final check of a tailored CV: each missing or near term → add (where, which fact), ignore (context only) or honest gap | Read-only on the CV |
| `pipeline-keeper` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | The only writer of the markdown pipeline: outreach, queue, and opportunities and applications when the profile keeps them in markdown; duplicate check (by link, by company + role) before adding | Never — an opportunity, application or status event of a Notion pipeline is handed to `opportunity-log` |
| `opportunity-analyst` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Sonnet. Fetches the posting's literal text (`fetch_posting.py`, or its own browser tab), decides every Notion value, writes the opportunity page, emits a plan file | Nothing readable (`NEEDS_TEXT`) |
| `opportunity-writer` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Haiku. Mechanical: writes the private application page from the plan, linked to the opportunity | A failed call — reports, never works around it |
| `process-analyst` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Sonnet. One process: reads the application and opportunity pages, the process page, the meeting notes with transcript and the mail threads; decides and writes properties, overview, contacts and the meeting's fields; emits a plan file with the new history rows. With a markdown pipeline it reads and writes the process file instead (note files you point at, no Notion) | Nothing new since the last history row (`NOTHING_NEW`); never invents a contact email or url |
| `history-keeper` | ![Agent](https://img.shields.io/badge/agent-blueviolet) | Haiku. Inserts dated rows into a page's history table, newest first, without duplicates; creates the heading and table when missing. Works on any page with a history, or the history table of a process file | Never edits other sections |

### Platform guides (ATS)

One guide per applicant tracking system, kept as a playbook under [`skills/ats-apply/playbooks/`](https://github.com/Kings-Products/KingsCareer/tree/main/skills/ats-apply/playbooks): Greenhouse, Lever, Ashby, Workday, Workable, SmartRecruiters, InHire, Gupy, Zoho Recruit, Tracker RMS, SuccessFactors, Oracle Cloud, Keka, Cornerstone, Comeet, Personio, Quickin, Phenom, iCIMS, Eightfold, Homerun, People (KSA), Wellfound, Google Forms, Recruit CRM, Factorial, Breezy HR, Traffit, Recruitify, Manatal, Teamtailor, Dice, LinkedIn Easy Apply, and a generic one. Each holds:

- **What works:** selectors, input technique per control
- **What breaks:** autofill traps, hidden option lists, cookie banners
- **What stays with the user:** account, CAPTCHA, document numbers

The folder is the list of supported platforms. A platform without a playbook falls back to the generic one plus the profile's **site notes**. After each form, the `form-filler` returns `notes` and the skill files them where they belong: a mechanic every tenant of an ATS shares goes to the playbook; anything specific to one site, tenant or employer goes to the profile's site notes (the `Site notes` setting in the index). A new site never needs a plugin change.

## Notion pipeline

Three ways to use the plugin; the profile's [`notion.md`](https://github.com/Kings-Products/KingsCareer/blob/main/profile-template/notion.md) opens with the same table:

| You use | You fill in |
|---|---|
| **The plugin's Notion template** (template link: coming soon) | Duplicate it, then only the database ids, in `notion.json` and the table of `notion.md`. `notion_check.py` reads the databases and lists anything that does not match |
| **Your own Notion** | The ids, plus `notion.json` → `names`: the names of your properties and options, and the page texts, that differ from the template's (only the differences) |
| **No Notion** | Nothing: set `Pipeline format: markdown table`. `pipeline.md`, `sources.md` and `processes.md` cover the flow, and the sweep's `known_links.py` answers known or new per link |

The sweep's Notion scripts read their property names, option names and page texts from one schema (`notion_schema.py`; the template's English names unless `names` says otherwise), and the titles they keep from the profile's `rules.md` → Targeting. `notion_check.py` checks Opportunities and Sources; the other databases are used by agents through the connector and are not checked.

With `Pipeline format: notion` in the profile index, applications live in two Notion databases the profile's Notion page describes (ids, property rules, page model) — plus up to four optional ones (processes, meetings, contacts, sources). You create them: the template's [`notion.md`](https://github.com/Kings-Products/KingsCareer/blob/main/profile-template/notion.md) has a "Create the databases" checklist with every property, its type and its options; the agents never change a schema. Its **Names** table maps each role to your own property and section names, in any language — the agents never assume a name:

| Database | Visibility | Holds |
|---|---|---|
| Opportunities | shareable | The posting as published: company, location, country tags, model, contract, pay when published, technologies, an overview, the official contact, and the posting's **literal text** in a synced block |
| Applications | private | What the candidate sent: date, channel, platform, language, expectation, gaps, the answers as sent, status and every dated return |
| Processes, Meetings, Contacts (optional) | private | One page per selection process (`process-log`), the interview notes, the recruiters and interviewers |
| Sources (optional) | private | One page per job source, when you want the sweep's sources in Notion instead of the markdown page — with the `Script` checkbox and the off-reason multi-select the sweep and `source-check` use |

`opportunity-log` runs two agents per posting. The analyst (Sonnet) gets the literal text — [`fetch_posting.py`](https://github.com/Kings-Products/KingsCareer/blob/main/skills/opportunity-log/scripts/fetch_posting.py) reads the sources its docstring lists without a browser (the list lives only there); anything else goes through the agent's own browser tab — decides every value and writes the opportunity page itself, so the copy stays faithful. The writer (Haiku) copies the plan into the application page. Analysts run in parallel, browser ones included: each creates its own tab, and the skill keeps an anchor tab open for the whole batch, since Chrome removes a tab group the moment it empties. Agents that click or type (`form-filler`, Easy Apply) still run one at a time; new select options are created once per batch by the skill, never by a writer. Status changes from `inbox-triage` and `reply-drafter` go straight onto the application page; `pipeline-keeper` keeps outreach and the queue.

### Processes in markdown

Without Notion, `process-log` keeps each selection process as a file, `processes/<company>.md`, in the folder the profile index names. The file has a field table (status, phase, expectation or offer, contract), a history table newest first, an overview, the pending items that are yours and a contacts table. `process-analyst` decides and writes the sections from the mail threads and the note files you point at; `history-keeper` adds the history rows; `pipeline-keeper` records the application's status change. The Notion path is unchanged. The model is the template's [`processes.md`](https://github.com/Kings-Products/KingsCareer/blob/main/profile-template/processes.md).

## Sweep order, status check, CV match and the LinkedIn pause

**The order of a sweep.** A scripted sweep runs in a fixed order, every run: the pipeline's index, the scripted sources, the sweepers, the candidates script, mode and level, fold and refine, the [`sweep-verifier`](Home#components) agent (a decision from the posting's text), enrichment, creation. Each step leaves a mark on disk (`since.txt`, a `.done` file per sweeper and per verifier, `created` in each card), so a stopped run goes on from the files. The whole table, for a Notion pipeline and for a markdown one, is [`skills/job-sweep/pipeline-order.md`](https://github.com/Kings-Products/KingsCareer/blob/main/skills/job-sweep/pipeline-order.md).

**Is it still open?** A weekly schedule ([`schedules/opportunity-status.md`](https://github.com/Kings-Products/KingsCareer/blob/main/schedules/opportunity-status.md)) runs [`status_check.py`](https://github.com/Kings-Products/KingsCareer/blob/main/skills/opportunity-log/scripts/status_check.py) over the roles recorded as open. A role is closed only with evidence (a 404, a full sentence about the job such as "this job is no longer accepting applications", an ATS API that no longer lists it, a redirect to a list page that no longer shows the role); a loose fragment on a page that still shows the role, a login wall, a challenge or a refusal leaves it unconfirmed, and nothing is worked around. A record that is only a LinkedIn post expires after 21 days. A closed record is never reopened by the check; with a markdown pipeline the script writes nothing and hands the status changes to `pipeline-keeper`.

**CV match.** With a CV match command in the profile, [`cv_match.py`](https://github.com/Kings-Products/KingsCareer/blob/main/skills/ats-apply/scripts/cv_match.py) reads the posting and the CV with no model and reports each term of **your** vocabulary (`cv-vocabulary.json` in the profile; the template has a neutral example) as found, in the master CV, near, or missing. The report's section names are a contract with `cv-tailor` and `cv-match-reviewer`: [`match-report.md`](https://github.com/Kings-Products/KingsCareer/blob/main/skills/ats-apply/match-report.md).

**The application queue in Notion.** With a Notion Applications database (its id in `notion.json` → `data_sources.applications`), the queue command `add`, `list`, `count`, `set` has a reference implementation: [`apply_queue.py`](https://github.com/Kings-Products/KingsCareer/blob/main/skills/job-apply/scripts/apply_queue.py). With a markdown pipeline the queue folder already covers the same flow.

**Recruiters of the company (optional).** After an application, `job-apply` can find who recruits at that company and hand their employers to `source-discovery`. It does nothing unless `rules.md` → Discovery allows reading LinkedIn profiles **and** turns this step on; both are `no` by default.

**LinkedIn.** The one job source the plugin ships is LinkedIn, with its instructions and a script (`linkedin_jobs`, a source script of that single line: the sources runner runs it with no approval, politely, with 600 seconds to read, and stops at the first refusal: the source is then `paused`, never `suspect`, and no agent reads it that day). Every other source is yours, added with `source-check` or `source-discovery`.

**The LinkedIn pause.** At the first LinkedIn warning, whoever sees it writes a file with the date (the profile's **LinkedIn pause file**, default `linkedin-paused.txt` in the profile folder). Every skill and schedule that reads or sends on LinkedIn checks it first, so the rest of the day leaves LinkedIn alone. The first refusal writes it (a 429, a 401/403/999 or a login wall, also one answered with 200); a connection failure or a 5xx does not. The script refuses to overwrite a file that is not a pause file. The next day's date makes it end by itself.

## AI autonomy

| Action | Default |
|---|---|
| Read a posting, decide the route, record it | Automatic |
| Submit an application (form or email) | The agent fills and stops before the button; the final click is made in the main session — automatic once the profile grants it, otherwise shown first. A submit is never relayed to a running agent. Companies on the profile's approve-first list are always left filled, unsubmitted, for the user |
| Diversity / EEO questions | The profile's rule; without one, "prefer not to answer" |
| Invitation with the standard note | Automatic, within the weekly budget |
| Reply to a recruiter | Draft shown first, always — and sent only after an explicit "send": liking the text approves the text, not the send. After any change the whole text is shown again |
| Attach the CV to a reply or follow-up | No — they have it — unless they asked or you say so |
| Any message, invitation, follow-up or e-mail | The conversation is re-read right before it is sent: already sent, or already answered → not sent, and you are told what was found. A person already talking to you gets an invitation without the standard note |
| LinkedIn after a warning | Paused for the day (the pause file): no search, invitation, DM or page read until the next day |
| A "tell us about yourself" / cover-letter field in a form | Your cover letter, tailored to the posting (its stack and must-haves your facts support) — not treated as a new free-text question. Only what the letter and the answer bank don't cover is new |
| A sign-up form on a site that needs an account | Pre-filled (name, email, country, phone); the password, the terms, the create click and the e-mail confirmation are yours |
| Create an account, log in, solve a CAPTCHA, type a document number | Always the user. A CAPTCHA on a job source leaves the tab open for you and records the source off with that reason |
| A browser domain the extension refuses | Yours to allow (`ClaudeInChromeDomain(<host>)` in the settings), unless `rules.md` lets the AI add it and go on |
| Listing something as "waiting for you" | Only after checking what can be checked (the tab, the thread, the record) |
| Technical test, audio, video, interview | Always the user — the plugin prepares, never impersonates |
| Salary outside the answer bank | Ask |
| Work around a blocked tool or a platform limit | Never — report and queue |

The profile's `rules.md` → Autonomy overrides the defaults per candidate, except the two ethical lines: replies are always shown, and tests are never taken by the AI. Written figures from a company (a posting, a message, an e-mail) always beat hedged spoken ones in a transcript.

## The profile

The named path `CAREER_PROFILE` points to the profile's index; the default is `~/.kings-ai/career/README.md` (used when nothing maps the name and the file exists), and any other location works through the `CAREER_PROFILE` environment variable or a `CAREER_PROFILE: <path>` line in the project's `CLAUDE.md` or `AGENTS.md`, then in `~/.claude/CLAUDE.md`. The value is the profile folder or its `README.md`. The shape is the contract:

```
<profile>/
├── README.md      index + settings: languages, CV paths, send-email command, pipeline, invitation budget, scripted sources, queues
├── facts.md       external version of who you are; an "Internal" section for what must never leak
├── rules.md       presentation, never-say, targeting, outreach, red flags, autonomy overrides
├── answers.md     the form answer bank
├── sources.md     job sources to sweep: search terms, frequency, the LinkedIn sources, your own sources with their tested access
├── templates/     invite / dm / email / cover letter / relocation, per language; its README maps each text to its source (a file here, or a doc elsewhere)
├── sites.md       site notes: selectors, traps and quirks of specific job sites (any name; the index points to it)
├── pipeline.md    opportunities (roles found, the sweep's memory), outreach and queue — plus applications, unless the pipeline format is notion
├── processes/     with a markdown pipeline: one file per selection process (status, phase, offer, history, pending items, contacts); the index names the folder, `processes.md` is the model
├── cv-vocabulary.json  the terms of your field and their aliases, for the CV match command
├── linkedin-paused.txt written at the first LinkedIn warning of a day (the date and the warning); optional, the index can name another path
├── discovery/     Discovery log: the recruiters read and the companies seen by source-discovery, between rounds (the index names the folder)
├── queue/         Application queue: one file per sweep with the roles that fit, taken by job-apply (optional; the index names the folder — or an Application queue command instead)
├── sources/       optional: the source queue (leads waiting for the browser pass) and the scripts folder (index.json + one script per source, to the plugin's contract)
├── sweeps/        optional: the sweep reports and run folders (the index names the folder)
├── schedules/     optional: your copies of the plugin's scheduled-run prompts
└── notion.md      with a Notion pipeline: database ids and the creation checklist, property and mapping rules, page model, plan-file shape (the index points to it)
```

One text, one source: a candidate who keeps the texts in a doc points the templates index there, and the skills read them from it every time, with no local copy. When the source can't be read, the skill stops.

The template ships in the plugin: [`profile-template/`](https://github.com/Kings-Products/KingsCareer/tree/main/profile-template). Skills **read** it and never copy it: a rule lives in one place.
