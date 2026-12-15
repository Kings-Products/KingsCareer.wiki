# kings-career — what it can do

Everything the plugin does, in the words you'd use to ask for it, and what each part needs on your
machine. How it works and how to set it up: [kings-career](Home) and
[Getting started](Getting-started).

#### Index

- [Find jobs](#find-jobs)
- [Apply](#apply)
- [CV and profiles](#cv-and-profiles)
- [LinkedIn](#linkedin)
- [Email and replies](#email-and-replies)
- [Interviews and processes](#interviews-and-processes)
- [Keep a record](#keep-a-record)
- [What it needs](#what-it-needs)
- [What it never does](#what-it-never-does)

## Find jobs

| You can | Ask like | Skill |
|---|---|---|
| Screen a posting you found (a LinkedIn post, a careers page, an ATS link): duplicates, fit against your rules, route | paste the link | `job-intake` |
| Sweep every job source for new roles since the last run, and get a report | "run the job search", "any new roles?" | `job-sweep` |
| Add a site with jobs as a source — it finds the cheapest way to read it (public API → page → browser) and writes a script for it | "add this source", "can we read X without the browser?" | `source-check` |
| Re-check the sources, repair the scripts that stopped reading | "revalidate the sources", "repair the scripts" | `source-check` |
| Discover new sources through the companies your LinkedIn recruiters worked at | "find new sources" | `source-discovery` |

## Apply

| You can | Ask like | Skill |
|---|---|---|
| Fill an application form on 25+ ATS platforms (Greenhouse, Lever, Ashby, Workday, Gupy, SmartRecruiters, SuccessFactors…) or a company's own form; you click submit, or it does when you delegate it | "apply to this one" | `ats-apply` |
| Apply by email with your CV attached | "apply by email" | `application-email` |
| Apply to the roles a sweep queued, one after another | "apply to the sweep's roles" | `job-apply` |
| Easy Apply on LinkedIn, when your rules allow it | — (routed by `job-intake`) | `ats-apply` |

## CV and profiles

| You can | Ask like | Skill |
|---|---|---|
| Get a CV tailored to each posting (rewording and reordering only facts you have), with keyword coverage before → after | — (part of applying, when your profile asks for it) | `ats-apply` |
| Get a cold recruiter's read of your LinkedIn, CV or message templates, and a plan of fixes with ready-to-paste text | "review my LinkedIn", "would a recruiter answer this?" | `blind-review` |
| Fill or update your profile on talent platforms (Revelo, Turing, Arc, Welcome to the Jungle…) | "fill my profile on X" | `platform-profile` |

It **suggests** changes to your LinkedIn profile; it doesn't edit the profile itself.

## LinkedIn

| You can | Ask like | Skill |
|---|---|---|
| Send invitations with a note, within a weekly budget, and queue the rest | "connect with these" | `linkedin-outreach` |
| Send a DM to a connection | "send the DM to" | `linkedin-outreach` |
| Withdraw old pending invitations | "clean up sent invitations" | `linkedin-outreach` |
| Read LinkedIn job searches and the feed for roles (your logged-in browser) | — (sources of `job-sweep`) | `job-sweep` |
| Read your recruiters' experience to find companies | — | `source-discovery` |

## Email and replies

| You can | Ask like | Skill |
|---|---|---|
| Sort the inbox: rejections, confirmations, interview and test invitations with deadlines, actions only you can take | "check my email", "any news?" | `inbox-triage` |
| Draft a reply to a recruiter (LinkedIn, email, WhatsApp text); it sends only after your yes | "X replied, prepare an answer" | `reply-drafter` |

## Interviews and processes

| You can | Ask like | Skill |
|---|---|---|
| Prepare for a test, AI screening, recorded answer or interview: likely topics, STAR stories, a script for timed answers | "prepare me for", "what will they ask?" | `interview-prep` |
| Keep each selection process current — a Notion page, or a file in your `processes/` folder with a markdown pipeline — from the meeting transcript or notes and the mail thread | "the interview is over, read the transcript" | `process-log` |

## Keep a record

| You can | Ask like | Skill |
|---|---|---|
| Save postings and applications to Notion (a shareable opportunity page, a private application page); with a markdown pipeline the same request records the rows instead | "save this job to Notion" | `opportunity-log` |
| Or keep the whole pipeline in markdown files: opportunities, applications, outreach, queue and one file per selection process | — (your profile's choice) | `pipeline-keeper` agent |
| Check that the roles you recorded as open still are, closing only with evidence | a weekly schedule | `opportunity-log` · [Home](Home#sweep-order-status-check-cv-match-and-the-linkedin-pause) |
| Run any of the above on a schedule (daily sweep, inbox, applications) | — | [Scheduling](Getting-started#scheduling) |

## What it needs

| Tool | Turns on | Without it |
|---|---|---|
| Claude Code | Everything | — |
| Chrome + the Claude in Chrome extension | Forms, LinkedIn, browser-only sources, platform profiles | Only what scripts and email can do |
| `python3` 3.9+ and `curl` | Reading postings and sources by script (fast, no model), the CV match, `source-discovery` | The browser reads instead; sweeps cost more and take longer — [details](Getting-started#python) |
| Playwright (optional) | Sources whose list only a rendered page shows, read by script | A browser agent reads them |
| Notion connector | The Notion pipeline (from the plugin's template, or your own databases with their names set in `notion.json`) | The markdown pipeline, which covers the sweep, applications and processes |
| Gmail connector (read) + your profile's send command | Inbox triage; applications by email with the CV attached | You read and send yourself |

No part of the plugin uses Node.

## What it never does

- Log in, type a password, create an account or solve a CAPTCHA — it pre-fills sign-ups and hands
  you the rest
- Send a message, a reply or an application you didn't approve (or delegate in your profile's rules)
- Claim a skill or fact that isn't in your profile, in a CV, a form or a message
- Take a test or an interview in your place
- Get around a site's login, paywall or bot challenge
