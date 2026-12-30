# Automations

Workflows I built with [n8n](https://n8n.io/) to run my team and my own work.

| Automation | What it does | Leverage |
|---|---|---|
| [Ticket Automation](Ticket%20Automation/) | Read Arabic support requests from Jira, made the change through an API, and replied to the requester | This and similar workflows handled about 40% of roughly 3,000 monthly tickets |
| [Job Hunter](Job%20Hunter/) | Searches job sites through SearchApi, scores new jobs with Claude, and emails the top five | Replaces a daily manual search in two languages |

## What's in each folder

- **Ticket Automation:** a description and a redrawn diagram. The original ran on a former employer's internal systems, so the workflow file isn't included.
- **Job Hunter:** the full workflow file, ready to import into n8n, with setup steps.

## How I approach automation

- **Check before changing anything.** If a request is incomplete, ask instead of guessing.
- **Keep AI to the part that needs judgment.** Plain code handles the rest.
- **Make failures visible.** One broken step shouldn't pass silently.

## Contact

Kawther Essam, Engineering Manager · [LinkedIn](https://www.linkedin.com/in/kawther-essam-93ba7812a)
