# Your profile

A private folder with everything about you. The plugin holds the procedures; every fact, rule and text is read from here.

> [!IMPORTANT]
> The profile holds personal data. Never commit it to a public repository.

## Create it

```bash
mkdir -p ~/.kings-ai
cp -r "$(ls -d ~/.claude/plugins/cache/*/kings-career/*/profile-template | sort -V | tail -1)" ~/.kings-ai/career
# or, from a clone: cp -r KingsCareer/profile-template ~/.kings-ai/career
```

The `*` after `cache/` is the marketplace name, so the command works whichever marketplace the plugin came from.

## Where the plugin looks for it

The named path `CAREER_PROFILE` points to the folder or its `README.md`. The first match wins:

| Order | Source |
|---|---|
| 1 | The `CAREER_PROFILE` environment variable, for anything that runs outside a session: `export CAREER_PROFILE=~/career` |
| 2 | A `CAREER_PROFILE: <path>` line, or a row of a named-paths table, in the project's `CLAUDE.md` or `AGENTS.md` |
| 3 | The same, in `~/.claude/CLAUDE.md` (the usual way) |
| 4 | The default, `~/.kings-ai/career` |

```markdown
CAREER_PROFILE: ~/career/README.md
```

## Fill it

A skill that finds an empty setting asks once and writes the answer back; it never guesses. Start with the index.

| Page | What goes in | Start with |
|---|---|---|
| `README.md` | Index and settings: languages, target roles, CV paths, send-email command, pipeline format, invitation budget, sources, queues | All of it, with `none` for what you do not have |
| `facts.md` | The outside version of you: identity, experience, education, stories with numbers; an "Internal" section for what must never leak | Identity, experience, summary |
| `rules.md` | How to present you, what never to say, what to apply to or skip, outreach, application rules, red flags, autonomy | Targeting and red flags |
| `answers.md` | Form answers: salary per context, work authorization, relocation, notice, degree, diversity questions | Before the first form |
| `templates/` | Your approved texts per language: invite, DM, email, cover letter, relocation | Before the first outreach or email |
| `sources.md` | Search terms, which titles count, freshness, frequency, LinkedIn sources, your own sources, companies to watch | Before the first sweep |
| `pipeline.md` | Roles found, applications, outreach and queue | Empty |
| `sites.md` | What a specific job site taught the form fillers, written by the skills | Empty |
| `notion.md`, `notion.json` | Only with a [Notion pipeline](Pipeline#notion) | When you choose Notion |

## Folder layout

```text
<profile>/
├── README.md            index and settings
├── facts.md
├── rules.md
├── answers.md
├── sources.md
├── templates/           its README maps each text to its source
├── sites.md             site notes; the index can name another file
├── pipeline.md
├── processes.md         model of a process file, with a markdown pipeline
├── processes/           one file per selection process
├── notion.md            Notion pipeline: databases, rules, page model
├── notion.json          Notion pipeline: database and page ids
├── cv-vocabulary.json   terms of your field, for the CV match
├── linkedin-paused.txt  written at the first LinkedIn warning of a day
├── discovery/           recruiters read and companies seen by source discovery
├── queue/               roles waiting to be applied to (optional)
├── sources/             source queue and source scripts (optional)
├── sweeps/              sweep reports and run folders (optional)
└── schedules/           your copies of the scheduled prompts (optional)
```

## One text, one source

To keep your texts in a document, point the templates index at it: the skills read it from there every time, with
no local copy, and stop when it cannot be read. Skills read the profile and never copy it.

## Texts and rules in Notion

When `notion.json` names a `texts` page and a `rules` page, a hook copies both to `<profile>/.cache/` through the
`ntn` command before a skill of the plugin starts, so a flow reads one local file. A copy is refreshed after 30
minutes (`KINGS_CAREER_PRESETUP_TTL_MIN` changes it), and a failed refresh is not retried for a few minutes.
Without those pages the skills read the profile's markdown files.

## Tailored CV

Off until these three are set:

| Setting | Where |
|---|---|
| Applications send a CV tailored to the posting | `rules.md`, Applications |
| CV match command | The index. The plugin ships it |
| Tailored CV build, the command that prints your CV as a PDF | The index. It is yours |

Before a form, the CV is compared with the posting, with no model: each term of your `cv-vocabulary.json` is
reported as found, in the master CV, near or missing. The CV is then rewritten only in the blocks you allow, with
facts you already have.
