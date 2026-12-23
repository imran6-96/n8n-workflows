# n8n Workflows

A collection of automation workflows built with [n8n](https://n8n.io/).
Each folder holds one project: the n8n workflow file(s) to import and a README that explains the project in detail.

All workflows use AI models from Google Gemini. None of them include credentials.
You connect your own accounts after you import them.

## Projects

| Project | Workflow file(s) | Starts with | What it does |
|---|---|---|---|
| [podcast-generator](podcast-generator/) | `workflow.json` | Webhook (POST) | Turns a topic into a podcast script and an audio file, then sends the audio back to a website. |
| [multi-tool-ai-agent](multi-tool-ai-agent/) | `workflow.json` | Telegram message | A Telegram bot that talks with you, remembers the chat, and uses tools (search, math, Wikipedia, Google Calendar). |
| [linkedin-auto-poster](linkedin-auto-poster/) | `workflow.json` | New row in Google Sheets | Reads an article, summarizes it, writes a LinkedIn post, and publishes it. |
| [internship-finder](internship-finder/) | `collect-listings.json`, `send-applications.json` | Schedule / new row in Google Sheets | Finds internship jobs, writes a cover letter for each one, and sends the application after you approve it. |

The repo has 4 projects and 5 workflow files. The internship finder uses two workflows that work as a pair.

## What each workflow needs

| Project | Accounts and keys | Placeholders to replace |
|---|---|---|
| Podcast Generator | Google Gemini API key, Murf API key | `YOUR_WEBHOOK_PATH`, `YOUR_MURF_API_KEY` |
| Multi-Tool AI Agent | Telegram bot token, Google Gemini API key, SerpAPI key, Google Calendar (OAuth2), Redis | None in the workflow (credentials are picked in n8n). Optional: add your own ID check. |
| LinkedIn Auto-Poster | Google Sheets (OAuth2), Google Gemini API key, LinkedIn account with the `w_member_social` permission | `YOUR_SHEET_ID`, `YOUR_LINKEDIN_PERSON_ID`, the article column name in the first prompt |
| Internship Finder | Google Gemini API key, Google Sheets (OAuth2), Gmail (OAuth2) | `YOUR_SHEET_ID`, `YOUR_NAME`, `YOUR_EMAIL`, `YOUR_PHONE`, `YOUR_GITHUB_URL`, `YOUR_EDUCATION`, `YOUR_SKILLS`, `YOUR_PROJECT_1` to `YOUR_PROJECT_3` |

The workflows that call Gemini use the model `models/gemini-3.5-flash-lite` where a model is set. Check that this model exists in your Google account, or pick another one in the model node.

## How to import a workflow

1. Download the `.json` file from the project folder.
2. Open your n8n canvas.
3. Open the menu (`...` at the top right) and select **Import from File**.
4. Select the file.
5. Open each node and pick or add your credentials.
6. Replace the placeholders listed above.
7. Save the workflow. Turn it **Active** when you are ready to run it.

## Project details

### Podcast Generator

Turns a topic into a podcast with a webhook, Gemini, and the Murf text-to-speech API.

1. **Receive Topic** — a POST webhook takes the topic from a website.
2. **Write Podcast Script** — Gemini writes the script.
3. **Generate Podcast Audio (Murf)** — sends the script to the Murf API and gets audio back.
4. **Send Audio to Website** — returns the audio to the website.

The file is saved as active. The project README says the workflow runs on a local n8n instance, so live generation is not always available.

### Multi-Tool AI Agent (Telegram Bot)

A Telegram bot with an AI agent and several tools. The project README calls it **Multi-Tool AI Agent**; the workflow name inside the JSON is `Multi Powered AI Agent`.

1. **Telegram Trigger** — listens for new messages.
2. **AI Agent** — reads the message, answers, and calls a tool when needed.
3. Tools: Google Gemini Chat Model, SerpAPI (Google search), Calculator, Wikipedia, and Google Calendar (create, get many, delete an event).
4. **Redis Chat Memory** — keeps the chat history for each user. The key is the Telegram chat ID.
5. **Send a text message** — sends the answer back to the same chat.

The workflow uses the `Asia/Kolkata` timezone. The agent is told the user is in India and writes calendar times with the `+05:30` offset.

### LinkedIn Auto-Poster

Turns article links from a Google Sheet into LinkedIn posts. The workflow name inside the JSON is `LinkedIn AutoPost`.

1. **Google Sheets Trigger** — starts when a new row is added.
2. **Basic LLM Chain** — Gemini summarizes the article.
3. **Basic LLM Chain1** — Gemini writes a LinkedIn post from that summary.
4. **Create a post** — publishes the post to LinkedIn as the person set in `YOUR_LINKEDIN_PERSON_ID`.

The first prompt reads the article from the sheet column `What is Cloud Computing?`. Change that column name to match your own sheet.

### Internship Finder

Two workflows that work as a pair. One writes the application; the other sends it. A manual step in Google Sheets sits between them, so nothing goes out without your approval.

The Google Sheet needs these columns:
`Title`, `Link`, `Published Date`, `About Company`, `Job Description`, `Technical Skills`, `Cover letter`, `HR Email`, `Status`

**1. Internship Tracker (`collect-listings.json`)**

1. **Schedule Trigger** — runs every day at 10:00.
2. **HTTP Request** — gets internship jobs from the Jobicy API (`https://jobicy.com/api/jobs?type=internship`).
3. **Split Out** — turns each job into its own item.
4. **Basic LLM Chain** (Gemini + Structured Output Parser) — writes a company summary, a job summary, the technical skills, and a 150–200 word cover letter, using only the facts in the prompt.
5. **Append or update row in sheet** — saves the result to Google Sheets and matches rows by `Link`, so the same job is not added twice.

This workflow never sends email. It leaves `Status` empty.

**2. Internship Applier (`send-applications.json`)**

1. **Google Sheets Trigger** — starts when a new row is added.
2. **Filter** — passes the row only if `HR Email` is not empty and `Status` is empty.
3. **Send a message (Gmail)** — sends the `Cover letter` column to `HR Email`, with the subject `Application for <Title>`.
4. **Update row in sheet** — sets `Status` to `Sent`, matched by `Link`.

You add `HR Email` by hand. This is the "approve and send" field. It lets you read and edit the cover letter, check the email address, and choose when to send.

This workflow sends real emails. Keep it off until you finish testing.

## Folder layout

```
n8n-workflows/
├── README.md
├── internship-finder/
│   ├── README.md
│   ├── collect-listings.json
│   └── send-applications.json
├── linkedin-auto-poster/
│   ├── README.md
│   └── workflow.json
├── multi-tool-ai-agent/
│   ├── README.md
│   └── workflow.json
└── podcast-generator/
    ├── README.md
    └── workflow.json
```

## Notes

- Each project folder has its own README with full setup steps. Read it before you turn the workflow on.
- The workflows do not include credentials. After import, n8n asks you to pick your own accounts.
- AI output can contain mistakes. Read the text before it goes to a website, a social account, or an employer.
- Some project READMEs mention files that are not in the repo: the LinkedIn README refers to `LinkedIn AutoPost.json` (the file is `workflow.json`) and a `LICENSE` file (there is none at the repo root).
