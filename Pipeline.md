# Pipeline

Where roles, applications, outreach and selection processes are recorded: markdown files by default, or Notion.

| | Markdown | Notion |
|---|---|---|
| Setup | Nothing to install | Connector, `kings-general` plugin, your databases |
| Roles and applications | Rows in `pipeline.md` | A page per posting and per application |
| Posting's literal text | Not kept | Kept on the opportunity page |
| Selection processes | A file each, in `processes/` | A page each |
| Outreach and queue | `pipeline.md` | `pipeline.md`, or your own command |

## Markdown

Set by default. `pipeline.md` is written only by the `pipeline-keeper` agent, newest first. Fictional data:

```markdown
## Opportunities

| Found | Company | Role | Link | Source | Location / mode | Status | Note |
|---|---|---|---|---|---|---|---|
| 2026-10-28 | Northwind Health | iOS Engineer | https://jobs.example.com/northwind/88 | LinkedIn | Remote, LATAM | applied | |
| 2026-10-28 | Contoso | Mobile Engineer | https://jobs.example.com/contoso/12 | company site | Remote | skipped: other stack | |

## Applications

| Date | Company | Role | Channel | Contact | External id | Status | Next step |
|---|---|---|---|---|---|---|---|
| 2026-10-28 | Northwind Health | iOS Engineer | email | Jane Doe | msg-4f2a | sent | |

## Outreach

| Date | Person | Company | Kind | Language | Status |
|---|---|---|---|---|---|
| 2026-10-28 | Jane Doe | Northwind Health | invite | en | sent |

## Queue

| Opened | Item | Blocked by | Owner |
|---|---|---|---|
| 2026-10-27 | Contoso: create the Workday account | account | user |
```

The Opportunities table is the sweep's memory: a role recorded there does not come back as new, and the
application queue points at it by link. The weekly invitation budget is counted on Outreach.

A selection process is a file, `processes/<company>.md`, with status, phase, offer, contract, a history table, an
overview, your pending items and contacts. The model is
[`processes.md`](https://github.com/Kings-Products/KingsCareer/blob/main/profile-template/processes.md).

## Notion

Set `Pipeline format: notion` in the profile index.

| You use | You fill in |
|---|---|
| The plugin's Notion template (link not published yet) | Duplicate it, then only the database ids, in `notion.json` and the table of `notion.md` |
| Your own databases | The ids, and in `notion.json` under `names` the property, option and page names that differ from the template's |
| No Notion | Nothing: use the markdown pipeline |

To create your own, follow the "Create the databases" checklist of
[`notion.md`](https://github.com/Kings-Products/KingsCareer/blob/main/profile-template/notion.md): every property,
type and option. The agents never change a schema, and read every name from your **Names** table, in any language.
`notion_check.py` compares the Opportunities, Sources and Applications databases with your configuration, each when
its id is set; the others are not checked.

| Database | Shared | Holds |
|---|---|---|
| Opportunities (required) | Shareable | The posting as published: company, link, location, country, model, contract, pay, seniority, technologies, overview, official contact and the literal text |
| Applications (required) | Private | What you sent: date, channel, platform, language, expectation, gaps, answers, status and every dated return |
| Processes (optional) | Private | One page per selection process |
| Meetings, Contacts (optional) | Private | Interview notes, recruiters and interviewers |
| Sources (optional) | Private | One page per job source, instead of `sources.md` |

An application's status goes from Applied to Confirmed, In progress, and then Rejected, No return or Closed.
A posting saved without an application is one kept for someone else: Opportunities doubles as a list you can share
with a friend.

With a Notion Applications database, the application queue can live there, through
[`apply_queue.py`](https://github.com/Kings-Products/KingsCareer/blob/main/skills/job-apply/scripts/apply_queue.py).
