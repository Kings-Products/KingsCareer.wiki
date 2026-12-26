# Requirements

The core is small: the plugin, a browser and a folder of markdown files. Everything else is added when it pays off.

## Core

| Piece | Why | Without it |
|---|---|---|
| [Claude Code](https://code.claude.com) with the `kings-career` plugin | Runs the skills and agents | Nothing runs |
| Claude in Chrome extension, logged in to LinkedIn and your job sites | Forms, LinkedIn, browser-only sources, platform profiles. It is the only browser tool the agents name | Only API sources, drafts and interview prep work |
| Your [profile](Profile) folder | Facts, rules, answers, texts, sources and pipeline | Only the [blind review](Blind-review) runs, with everything given in the chat |

## Optional

| Piece | Turns on | Without it |
|---|---|---|
| Notion connector and the `kings-general` plugin | A [Notion pipeline](Pipeline#notion). Its `notion-manage` skill is loaded by the agents that write to Notion | The markdown pipeline |
| Gmail connector, read-only | Inbox triage and the mail threads of a selection process | You paste the emails in the chat |
| A local command that sends email with an attachment, such as [KingsScript](https://github.com/Kings-Platform/KingsScript)'s `kings mail send` | Applications by email with your CV attached; email connectors cannot attach | You get the ready message to send yourself |
| `python3` 3.9+ and `curl` | The plugin's scripts | See [Python](#python) |
| Playwright | Reading by script the sources that only a rendered page shows | A browser agent reads them |
| [`reverse-api-engineer`](https://github.com/kalil0321/reverse-api-engineer), a release after 0.19.0 | Finding the hidden API of a source nothing else could read. Each use is a model session with its own cost; the profile can set a limit | A browser agent reads them |
| Notion CLI (`ntn`), logged in | The Notion scripts of a sweep and the copies of texts and rules kept in Notion | Markdown profiles never use it |
| A scheduler | [Scheduled runs](Schedules) | Every run works by hand |
| KingsScript's `kings` command | Scheduled runs and a line per skill and script run in its daily log | No log is written |

The agents call the connectors by their claude.ai tool names (`mcp__claude_ai_Notion__*`,
`mcp__claude_ai_Gmail__*`) and the browser by `mcp__claude-in-chrome__*`. A Notion or Gmail server installed
under another name is not picked up.

## Python

The scripts use only the standard library, run with `python3 -I` and fetch through `curl`, so there is nothing to
install with `pip` and no certificate setup. The plugin targets macOS; on a Mac,
`xcode-select --install` provides a recent enough `python3`.

| Without Python | What happens |
|---|---|
| Reading postings | Every posting goes through the browser, and a LinkedIn post loses its exact date |
| Sweeping job boards | Agents filter and paginate with `curl` or the browser: more tokens, less reliable |
| Scripted sources | None: every source is read by an agent, every run |
| Source discovery | It does not run |
| Tailored CV | The CV is sent as it is |
| Notion write check | The page is read back and checked by hand |

Screening, applying, email, outreach, inbox, replies, interview prep and the blind review still work.
