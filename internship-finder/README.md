# Internship Finder

Two n8n workflows that find internship postings, write a cover letter for each one, and send the application.

## How it fits together

1. **Internship Tracker** finds new postings and adds them to your Google Sheet. It writes the cover letter and leaves `Status` empty.
2. **You check the row.** Read the cover letter and edit it if you want.
3. **You add the `HR Email` by hand.** This is on purpose. Nothing is sent while `HR Email` is empty.
4. **Internship Applier** sends the cover letter and marks the row `Sent`.

## Workflows

### 1. Internship Tracker (`collect-listings.json`)

Runs on a schedule and fills your Google Sheet with new postings.

1. **Schedule Trigger** — runs every day at 10:00.
2. **HTTP Request** — gets internship jobs from the Jobicy API (`https://jobicy.com/api/jobs?type=internship`).
3. **Split Out** — turns each job in `jobs` into its own item.
4. **Basic LLM Chain** (Google Gemini + Structured Output Parser) — writes a summary of the company, a summary of the job, the technical skills, and a 150–200 word cover letter. It uses only the candidate facts in the prompt.
5. **Append or update row in sheet** — saves the result to Google Sheets. It matches rows by the `Link` column, so the same job is not added twice.

This workflow never sends email.

### 2. Internship Applier (`send-applications.json`)

Watches your Google Sheet and sends the cover letters.

1. **Google Sheets Trigger** — starts when a new row is added.
2. **Filter** — passes the row only if `HR Email` is not empty and `Status` is empty.
3. **Send a message (Gmail)** — sends the `Cover letter` column to `HR Email`, with the subject `Application for <Title>`.
4. **Update row in sheet** — sets `Status` to `Sent`, matched by `Link`.

## Sheet columns

The Google Sheet needs these columns:

`Title`, `Link`, `Published Date`, `About Company`, `Job Description`, `Technical Skills`, `Cover letter`, `HR Email`, `Status`

## Why `HR Email` is filled by hand

The applier only sends a row when `HR Email` has a value in it. The tracker never fills that column. This gives you a stop point between writing and sending:

- **You read the cover letter first.** The model can make mistakes or miss details. Fix them before they reach an employer.
- **You find and check the email address.** Do not trust a guessed address. Put in the right contact for that company.
- **You edit what you like.** Change the letter, the subject, or the company details in the sheet. The applier sends what is in the sheet, not what the model first wrote.
- **You choose when to send.** Add `HR Email` to the row when you are ready. Leave it empty to skip the job.
- **Rows are sent only once.** After sending, the applier sets `Status` to `Sent`. The filter then skips that row.

Think of `HR Email` as the "approve and send" field.

## Setup

1. Import both `.json` files into n8n.
2. Add your own credentials:
   - Google Gemini API key (for the chat model)
   - Google Sheets OAuth2 (for both workflows)
   - Gmail OAuth2 (for the applier)
3. Open **Internship Tracker** and edit the prompt in the **Basic LLM Chain** node. Replace the placeholders with your details:
   - `YOUR_NAME`
   - `YOUR_EMAIL`
   - `YOUR_PHONE`
   - `YOUR_GITHUB_URL`
   - `YOUR_EDUCATION`
   - `YOUR_SKILLS`
   - `YOUR_PROJECT_1`, `YOUR_PROJECT_2`, `YOUR_PROJECT_3`
4. In both workflows, set the Google Sheets document to your own sheet (replace `YOUR_SHEET_ID`).
5. In the **Google Gemini Chat Model** node, check that the model name exists in your Gemini account.
6. Check that the Jobicy API returns the fields used in the prompt: `jobTitle`, `url`, `pubDate`, `companyName`, `jobGeo`, `jobDescription`.
7. Add one test row by hand with your own email in `HR Email`.
8. Activate both workflows.

## Notes

- The workflows do not include credentials. After import, n8n will ask you to pick your own accounts.
- The applier sends real emails. Keep the Gmail credential off until you finish testing.
- Keep the applier off while you edit. Turn it on when you want rows to send.
- Delete the test row when you are done.
- Cover letters can contain mistakes. Always read one before it goes out.
