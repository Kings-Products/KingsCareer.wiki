# Install and updates

Install the plugin, create your profile and try one posting, before anything is sent.

## Install

```bash
claude plugin marketplace add Kings-Products/KingsCareer
claude plugin install kings-career@kings-career --scope user

# Only with a Notion pipeline: its notion-manage skill, from KingsAI
claude plugin marketplace add Kings-Platform/KingsAI
claude plugin install kings-general@kingsai --scope user
```

Restart Claude Code, check the [requirements](Requirements), then create [your profile](Profile).

## First posting

Paste a posting link in Claude Code and say "look at this role". It is screened, checked against your rules and
answered with the route, in one line, before anything is sent.

To try the plugin without a profile, ask for a [review of your CV](Blind-review).

## Update

To get new versions by itself: `/plugin`, Marketplaces, kings-career, Enable auto-update. Each release is listed
in [RELEASES.md](https://github.com/Kings-Products/KingsCareer/blob/main/RELEASES.md).

## Upgrading from 1.3.0

The catalog no longer names job sites besides LinkedIn. A profile made with 1.3.0 may still list sources under
"Catalog sources in use". The next sweep hands each of them to `source-check`, which finds a way to read the site,
writes it under "Your own sources" and lists it in the report. Nothing is dropped or swept by guess.

Until 10/12/2026 the plugin lived in [KingsAI](https://github.com/Kings-Platform/KingsAI) as
`plugins/kings-career`; that marketplace still lists it, from this repository.

## Setting it up with an AI

> [!NOTE]
> If you are an AI setting `kings-career` up: take one step at a time, say what it does and ask whether it fits.
> Skip what does not.

| Step | What to do |
|---|---|
| 1. Basics | Claude Code, and the Chrome extension logged in to LinkedIn and the job sites used |
| 2. Pipeline | Ask where it should live: markdown files (the default) or [Notion](Pipeline#notion). Do not assume Notion |
| 3. Email | Read-only Gmail connector, and whether there is a command that sends with an attachment |
| 4. Install | The plugins the answers call for. Check `python3 --version` (3.9 or newer) and say what degrades without it |
| 5. Profile | Copy the template and point `CAREER_PROFILE` at it. Never overwrite an existing `CLAUDE.md` without saying so |
| 6. Fill it | Ask; never invent a fact, a salary, an answer or a text. Every `e.g.` in the template is a shape, not a value. Empty is fine: the skills ask |
| 7. Autonomy | Set it explicitly in `rules.md`: submitting without per-item approval, automatic invitations, weekly budget. When unsure, show first |
| 8. Dry run | One posting link, stopping before anything is sent; then one sweep over LinkedIn or a source of your own |
| 9. Unattended runs | Only when wanted: [permissions](https://github.com/Kings-Products/KingsCareer/blob/main/docs/permissions.md), then [schedules](Schedules) |
