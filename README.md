# n8n LinkedIn Auto-Poster

An n8n workflow that uses Google Gemini to turn articles listed in a Google Sheet into LinkedIn posts.

## How it works
1. A Google Sheets trigger detects a new row.
2. A first Gemini step summarizes the article.
3. A second Gemini step writes a LinkedIn post from that summary.
4. The post is published to LinkedIn automatically.

## Prerequisites
- An n8n instance (cloud or self-hosted)
- Google OAuth credentials with access to Google Sheets
- A Google Gemini API key
- A LinkedIn Developer App with the `w_member_social` permission
- A Google Sheet with a header row

## How to Import & Setup

1. **Download the Workflow:**
   * Download the `LinkedIn AutoPost.json` file from this repository.

2. **Import into n8n:**
   * Open your n8n canvas.
   * Click on the top-right menu (`...`) and select **Import from File**.
   * Upload the `workflow.json` file.

3. **Configure Credentials:**
   * **Google Sheets Trigger:** Re-authenticate with your Google OAuth account and select your designated Spreadsheet and Sheet name.
   * **LinkedIn Node:** Connect your LinkedIn OAuth account credentials.

4. **Activate:**
   * Toggle the workflow to **Active** to start listening for updates!

## License

This project is open-source and available under the [MIT License](LICENSE).
