# Troubleshooting

Common stops, how to go on, and what is not finished.

| Symptom | What to do |
|---|---|
| "Permission denied ... on this domain" from a Chrome tool | It is Claude Code's own list, not the site. Allow the host, `ClaudeInChromeDomain(<host>)`, and run again |
| "Browser extension is not connected", for instance after the Mac slept | Ask Claude to invoke the `claude-in-chrome` skill and call the tabs tool again before restarting anything |
| An email or a submit was blocked by the automatic approval step | A classifier treating it as a real transaction, not the plugin. Usually the text was never shown in the chat: read it there and approve |
| A sweep stopped on the usage limit | "resume the sweep" |
| A source's state looks old | With a sources pull in the profile the skills refresh first; by hand, run the pull |
| A scheduled run says "ok" but something was not done | Look for the refused action in its log and allow it: [permissions](https://github.com/Kings-Products/KingsCareer/blob/main/docs/permissions.md) |

## A form behaves wrong

| Where the lesson goes | When |
|---|---|
| The platform playbook in the plugin | A mechanic every company on that system shares |
| Your site notes (`sites.md`) | Anything specific to one site or company |

The skills file it themselves after each form. A new site never needs a plugin change: it falls back to the generic
playbook and your notes.

## Known limits

- Reading a posting without the browser works only for the sites that
  [`fetch_posting.py`](https://github.com/Kings-Products/KingsCareer/blob/main/skills/opportunity-log/scripts/fetch_posting.py)
  lists; the rest go through the browser
- The LinkedIn Easy Apply playbook names the step buttons in Portuguese only. In English read them as Next, Review
  and Submit application
- The Notion template link is not published yet
