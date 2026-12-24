# Troubleshooting

Common stops, how to go on, and what is not finished.

| Symptom | What to do |
|---|---|
| "Permission denied ... on this domain" from a Chrome tool | It is Claude Code's own list, not the site. Allow the host, `ClaudeInChromeDomain(<host>)`, and run again |
| "Browser extension is not connected", for instance after the Mac slept | Ask Claude to invoke the `claude-in-chrome` skill and call the tabs tool again before restarting anything |
| An email or a submit was blocked by the automatic approval step | A classifier treating it as a real transaction, not the plugin. Usually the text was never shown in the chat: read it there and approve |
| A sweep stopped on the usage limit | "resume the sweep", when the index names a resume command. Without one, run a new sweep |
| A source's state looks old | With a sources pull in the profile the skills refresh first; by hand, run the pull |
| A scheduled run says "ok" but something was not done | Look for the refused action in its log and allow it: [permissions](https://github.com/Kings-Products/KingsCareer/blob/main/docs/permissions.md) |

## A form behaves wrong

| Where the lesson goes | When |
|---|---|
| Your site notes (`sites.md`), under the site or the platform | Always. The skills write it after each form |
| Text for an issue or a pull request to the plugin | Also offered when every company on that system shares the mechanic. It is never opened without your yes |

Nothing is written in the plugin's folder, which every update replaces. A new site never needs a plugin change: it falls back to the generic
playbook and your notes.

## Known limits

- Reading a posting without the browser works only for the sites that
  [`fetch_posting.py`](https://github.com/Kings-Products/KingsCareer/blob/main/skills/opportunity-log/scripts/fetch_posting.py)
  lists; the rest go through the browser
- The LinkedIn Easy Apply playbook names the step buttons in Portuguese only. In English read them as Next, Review
  and Submit application
- The Notion template link is not published yet
