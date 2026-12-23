# Multi-Tool AI Agent (Telegram Bot)

A Telegram bot built in n8n. It reads your messages, picks the right tool when needed, and answers you in Telegram. It remembers your conversation.

##Demo


https://github.com/user-attachments/assets/6d6db9d7-d8ee-41ff-8442-375bbf4d2c91



## What it does

- **Telegram Trigger** listens for new messages.
- **AI Agent** reads the message, decides how to answer and picks a tool when needed. It runs on Google Gemini (`gemini-3.5-flash-lite`).
- **Send a text message** sends the answer back to the same chat.

## Tools the agent can use

| Tool | Use it for |
|---|---|
| Google Gemini Chat Model | Normal talk, writing, explaining ideas |
| SerpAPI (Google search) | Live facts, news, prices, current events |
| Calculator | Math, percentages, unit conversion, date differences |
| Wikipedia | People and companies |
| Google Calendar: Create an event | Making a new event |
| Google Calendar: Get many events | Listing events |
| Google Calendar: Delete an event | Removing an event |

## Memory

**Redis Chat Memory** keeps the chat history for each user. The key is the Telegram chat ID, so each person has their own memory.

## Date and time

The workflow runs in the `Asia/Kolkata` timezone. The agent is told the user is in India and all times are IST. It writes calendar times with the `+05:30` offset. An event lasts 1 hour unless the user says otherwise.

## Files

- `workflow.json` — the n8n workflow file. Import it into n8n.

## Setup

1. Import the workflow into n8n.
2. Add these credentials in n8n:
   - Telegram bot token
   - Google Gemini (PaLM) API key
   - SerpApi API key
   - Google Calendar OAuth2 account
   - Redis account
3. Open each node and pick the matching credential.
4. Check the Google Calendar field. It uses `primary`, which is your main calendar.
5. Save and turn the workflow **Active**.

## Notes

- The reply goes to the chat that sent the message. The chat ID is read from the Telegram message, not typed by hand.
- The bot answers everyone who can message it. To limit it to one person, add an IF node after the Telegram Trigger and check `{{ $json.message.from.id }}`.
- The model name is `models/gemini-3.5-flash-lite`. Change it in the Google Gemini Chat Model node if your account uses a different one.
