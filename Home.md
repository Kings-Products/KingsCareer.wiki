# How it works

Job search as an operation: a posting link comes in, and a screened, applied and recorded result comes out.

You ask in plain words ("look at this role", "run the job search"). A **skill** holds the order of the work and
hands the heavy or risky parts to **agents** with few tools and a fixed output.

| Stage | What happens |
|---|---|
| Find roles | Your sources are swept; closed, duplicate and off-target roles are dropped |
| Screen | A link becomes a card (company, role, location, requirements, pay, channel, red flags), checked against your pipeline and rules |
| Apply | Through the posting's form or by email, with a CV tailored from facts you already have when your profile asks for it |
| Reach out | Invitations and DMs from your templates, within a weekly budget |
| Follow up | Replies drafted for your approval, the inbox sorted, each selection process kept up to date |
| Prepare | Interview topics and scripts; a cold recruiter read of your CV and LinkedIn |
| Record | Every action leaves a row or a page in your pipeline, so nothing depends on the conversation |

## Engine, profile and state

A job search has volume, rules, state and external limits. Kept in a conversation, that is lost at the first
context compaction and costs tokens on every posting. The plugin splits it:

| Layer | Holds | Lives in | Public |
|---|---|---|---|
| Engine | Skills, agents, platform playbooks | The plugin | Yes |
| Profile | Facts, rules, answers, templates | [Your profile](Profile) | No |
| State | The [pipeline](Pipeline) | Your profile, or your Notion | No |

Point the profile at another folder and the same plugin serves another person.

## The big picture

The sweep feeds the applications. Source discovery adds sources for the next sweep.

| Run | Steps | Feeds |
|---|---|---|
| 1. Job sweep | Scripted sources with no model, the rest by agents; origin and duplicate check; each new role read at its origin and recorded | Roles that fit go to the application queue. Doubtful ones go to you, and join the queue when you say apply |
| 2. Applications | Still open and not applied; form (with a tailored CV) or email; record; invite the recruiter | Optionally, the company's recruiters go to source discovery |
| 3. New sources | Employers of your recruiters; each company's job board; the cheapest way to read it; the source and its script recorded | The next sweep |

## Keeping it cheap

A posting read through a browser costs an agent, a tab and minutes; through an API it costs a script.

| Choice | Effect |
|---|---|
| APIs and scripts first, the browser last | A sweep over hundreds of boards runs with no model, in seconds to minutes, the same way every run |
| Read-only browser agents run in parallel | Each in its own tab. The session keeps an anchor tab open: Chrome removes an empty tab group, and the agents' tabs with it |
| Agents that click or type run one at a time | They work on the window's active tab |
| A model per job | Mechanical work on Haiku, reading and deciding on Sonnet, judgment and rewriting on Opus |
| Skills hold the order, the profile holds the rules | A rule changes in one place |
