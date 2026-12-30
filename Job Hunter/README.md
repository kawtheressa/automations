# Gulf Job Hunter

An n8n workflow that searches several job sites through [SearchApi](https://www.searchapi.io/), scores each new job against my profile with Claude, and emails me the top five.

I built it because checking the same sites every day, in Arabic and English, takes time that is better spent on good applications.

![The workflow in n8n](image.png)

## How it works

1. **Every morning at 8** (Cairo time), the workflow starts. It can also be run manually.
2. **Settings and searches** holds the candidate profile, the email address and the list of searches.
3. **SearchApi** runs four searches:

   | Source | Search | Market |
   |---|---|---|
   | Bayt | engineering manager | Saudi Arabia |
   | Bayt | مدير تطوير برمجيات | Egypt |
   | LinkedIn Jobs | engineering manager | Saudi Arabia |
   | Google Jobs | software engineering manager remote | Remote |

4. **Clean and dedupe** turns the different responses into one list, then removes duplicates and jobs already emailed.
5. **Score with Claude** gives each job a score out of 100, with one reason and one concern.
6. **Pick top 5 and write email** ranks the jobs and builds the email.
7. **Email me** sends it through Gmail.
8. **Remember sent jobs** stops the same job from being sent again for 60 days.

## Design choices

- **One AI request per run.** All jobs are scored together, up to 40 at a time, which costs less than one request per job.
- **Links never come from the AI.** They are taken from the search results, so the model can't invent one.
- **Listings are treated as data.** The prompt tells the model to ignore any instructions written inside a job post.
- **One failed search doesn't stop the run.** The email reports which source failed. If every search fails, the workflow stops with an error.
- **Jobs are remembered only after the email is sent,** so a failed email doesn't hide a job.

## Setup

You need n8n, a SearchApi key, an Anthropic API key and a Gmail account.

1. Download `gulf-job-hunter.json` and import it into n8n with **Import from File**.
2. In **Settings and searches**, add your email, profile and searches.
3. In **SearchApi**, create a Bearer Auth credential with your API key.
4. In **Score with Claude**, add your Anthropic API key.
5. In **Email me**, connect Gmail.
6. Click **Test run**, then activate the workflow.

Each run uses four SearchApi requests, one per search.

## Limitations

- Some listings arrive without a description, so they are scored mainly on title, company and location.
- Scores help decide what to read first. They don't replace reading the job post.
- Sent jobs are remembered on scheduled runs only, so manual tests can show the same jobs again.

## Privacy

The profile and job listings are sent to the Anthropic API for scoring. API keys are stored in n8n credentials, not in this file.
