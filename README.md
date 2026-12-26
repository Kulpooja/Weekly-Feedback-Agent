# Weekly Customer Feedback Agent

An n8n workflow that reads customer comments from a Google Sheet, classifies each one with Gemini, counts the themes and emails a weekly "top 3 issues" brief through Gmail.

Built by Pooja Anant Kulkarni as an assignment for the "Becoming an AI PM" course.

## What it does
1. Starts on a schedule (Mondays, 9am), by hand, or from a public link.
2. Reads 50 rows from Google Sheets.
3. Masks names, emails and phone numbers (built-in Edit Fields steps, no Code nodes).
4. Gemini tags each comment with a theme (fixed list of 15), sentiment and severity.
5. Checks the AI reply is valid, counts rows by theme and picks the top 3.
6. A second Gemini call writes the brief, with one real quote and one action for each theme.
7. Sends the email through Gmail.

## Results
Hand-labelled 15 rows and compared them with the agent's answers: sentiment 15/15, theme 12/15, severity 14/15 (41 of 45 fields correct).
The sample is deliberately tricky (sarcasm, Hinglish, a prompt injection), so a random sample would likely score higher.

## Files
- `workflow/weekly-feedback-agent.json`: the n8n export. Credential names only, no API keys.
- `docs/Writeup.pdf`: one-page write-up.
- `docs/screenshots/`: the canvas, the published agent and the emails from two runs.

## Run it yourself
1. In n8n, choose Import from file and pick the JSON.
2. Connect your own Google Sheets, Gemini and Gmail credentials.
3. In "Get row(s) in sheet", point to your own sheet. It needs the columns id, date, customer_name, email, channel, feedback.
4. In "Send a message", replace `YOUR_EMAIL@example.com`.

## Known limits
- Two runs can rank themes differently. The first test reused pinned classifier answers, and the second called Gemini live.
- The masking is regex-based and can miss unusual names. It needs more testing.
