# How a source is read

The cheapest way of reading a source is a script: seconds, and no model. So every source goes through these steps, in
this order, and stops at the first one that brings the **whole** list.

| Order | It tries | The source is then read by |
|---|---|---|
| 1 | The public API of a known job board (Greenhouse, Lever, Workday, Gupy…) | A script |
| 2 | A feed, or data embedded in the page | A script |
| 3 | The plain HTML of the page | A script |
| 4 | The page's own calls: it opens the page, finds the request that brings the jobs and repeats it without a browser | A script |
| 5 | The page rendered in a headless browser, with [Playwright](https://playwright.dev) | A script, slower |
| 6 | The site's hidden API, with [`reverse-api-engineer`](https://github.com/kalil0321/reverse-api-engineer): it records the site's traffic and points to the call | A script |
| 7 | Nothing above worked | An agent in your browser, or the source is turned off with the reason |

A way counts only after it ran, its total matched what the page shows, and its pages were followed to the last one.

## Optional tools

The plugin never installs them. Without one, its step is skipped and the rest works the same.

| Tool | Step | Cost | Setting in the profile's index |
|---|---|---|---|
| Playwright | 5 | None | Playwright: `auto` or `off` |
| `reverse-api-engineer`, a release after 0.19.0 | 6 | One model session per source | Reverse API engineering: `auto` or `off`. Reverse API cost limit: an amount in USD, or `none` |

`reverse-api-engineer` always runs in its own sandbox, in a separate browser without your sessions, and what it
captured is deleted. The client it writes is only read to find the call: it never becomes the source's script.

## What stops it

| The site shows | Result |
|---|---|
| A CAPTCHA, or a check that asks for a person | Never solved. The source is turned off as `captcha` |
| A login | Turned off as `login`, or left to an agent in your logged-in browser: you decide |
| A paywall | Turned off as `paid` |
| A page that refuses bots | Never worked around: no disguise, no proxy |
