# What stays with you

What the plugin does on its own, what it asks first, and the risks you take by using it.

## What it never does

- Log in, type a password, create an account, solve a CAPTCHA or type a document number
- Take a test, answer a screening, or record audio or video. It prepares; you perform
- Send a message, reply or application you did not approve or delegate in your rules
- Claim a skill, number or fact that is not in your profile
- Work around a blocked site, a LinkedIn limit, a paywall or a bot challenge

## Defaults

`rules.md`, under Autonomy overrides, changes a default. Two cannot change: a reply is always shown first, and a
test is never taken by the AI.

| Action | Default |
|---|---|
| Read a posting, decide the route, record it | Automatic |
| Submit an application | Filled, then shown to you; automatic only when your rules grant it |
| A company on your approve-first list | Left filled and unsubmitted |
| Invitation with the standard note | Automatic, within the weekly budget |
| Reply to a recruiter | Draft first; sent only after you say "send". Liking the text is not sending it, and a changed text is shown again in full |
| CV on a reply or follow-up | Not attached, unless they or you ask |
| Any message, right before sending | The conversation is read again: already sent or answered means it is not sent, and you are told |
| Invitation to someone already talking to you | Sent without the standard note |
| "Tell us about yourself" or cover letter field | Your cover letter, tailored to the posting; only what it and your answers do not cover counts as new |
| Diversity questions | Your rule; without one, "prefer not to answer" |
| Salary outside your answers | Asks |
| Sign-up form | Name, email, country and phone filled; password, terms, create click and email confirmation are yours |
| A CAPTCHA on a job source | The tab is left for you and the source turned off with that reason |
| A browser domain the extension refuses | Yours to allow, unless your rules let the AI add it |
| "Waiting for you" | Listed only after checking the tab, thread or record |

A figure a company wrote (posting, message, email) beats a hedged one spoken in a call.

## Risks

> [!WARNING]
> The plugin works through your logged-in browser and runs code on your machine.

| Risk | Detail |
|---|---|
| LinkedIn can restrict your account | Automating it goes against its terms of use, and the plugin uses the web app and an internal API with your session. Weekly caps and the daily pause lower the chance, not remove it |
| Profile visits are seen | Outreach avoids opening profiles. Source discovery reads recruiters' profiles in batches, so it is off until your rules turn it on |
| Other sites have terms too | Scraping, auto-filling or signing up can break them; you answer for what runs in your name |
| Source scripts run with your access | Read [source scripts](Job-sources#source-scripts) before approving |
| What is sent is real | Keep the rules that make the plugin ask first |
