# Support Ticket Automation

An n8n workflow that handled routine Arabic support requests in Jira, from reading the ticket to replying to the requester.

![Diagram of the ticket automation workflow](ticket-automation-workflow.png)

*Redrawn without internal system details. The original ran on a former employer's systems, so the workflow file isn't included.*

## The problem

The team received roughly 3,000 tickets a month. Many were the same routine change, requested in free-text Arabic, and each one took an engineer away from finding root causes.

## How it worked

1. **Scheduled run.** Every six hours, the workflow fetched matching tickets from Jira.
2. **Read the request.** It extracted the record number and the new status from the Arabic text.
3. **Check the details.** Nothing was changed until both were found.
4. **If complete:** it looked up the record, applied the change through the platform API, replied in Arabic, and moved the ticket to Need Confirmation.
5. **If something was missing:** it commented in Arabic with what was needed and moved the ticket to Need More Info.

## Design choices

- **Ask, don't guess.** An incomplete request went back to the requester.
- **Pattern matching instead of AI.** The requests were predictable enough for text rules, which give the same result every time.
- **One ticket at a time,** so each ticket got its own result and reply.
- **The requester had the last word.** Tickets moved to Need Confirmation, not straight to Done.

## Result

This and similar workflows handled about 40% of the monthly tickets, giving engineers that time back for root causes.
