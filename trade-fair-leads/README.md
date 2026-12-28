# Trade fair leads

[![Trade fair leads: an n8n workflow with ten steps, and the email that the sales rep gets](trade-fair-leads.png)](trade-fair-leads.png)

A sales rep pastes the notes from one conversation at a trade fair. The workflow looks up the company, scores the lead, saves it in a sheet and emails the rep.

This is a course exercise for a fictional training company. It started from a colleague's proposal for a form and a sheet. I built the workflow. File: [`trade-fair-leads.json`](trade-fair-leads.json), 10 steps.

## The score

The AI collects the facts, but it does not give the score. A Python step adds up the points, so the same facts always give the same result.

| Fact | Points |
| --- | --- |
| There is a training budget | 4 |
| 10, 50 or 250 employees or more | 1, 2 or 3 |
| The lead is cold, warm or hot | 1, 2 or 3 |

## What keeps it reliable

- The AI has to answer in fixed fields, and it is told never to invent contact details.
- Doubtful data is marked "(unconfirmed)", and the original notes stay in the email and in the sheet.
- The search for risks always runs, because notes from a fair rarely mention them.
- The email shows how the score was calculated and links to the sources.
- The rep gets a draft reply. The workflow never writes to the lead.

## Setup

1. Import the file.
2. Connect Gemini and Tavily as **Header Auth**, then Google Sheets and SMTP. The note inside the workflow says which step needs which one.
3. Create a spreadsheet with a tab called `Sheet1` and these columns, and put its ID in step 9: `date`, `sales-rep`, `trade-fair`, `name/surname`, `email`, `phone`, `company`, `employees-number`, `training-budget-available`, `urgency`, `lead-score`, `company-background`, `red-flags`, `next-steps`, `further-comments`, `original-notes`.
4. Change the sender in step 10 and the settings at the top of step 2.
5. The Python steps need an n8n with native Python (task runners).

## Before real use

- If the notes never name the company, the searches find nothing useful. Add a step that asks the rep for the name.
- The sheet finds a row by its email address, so two leads without an address share one row. Give every lead its own ID.
- Web results can be old or belong to a company with a similar name, so the rep should open the sources.
- Add error handling and an alert when a step fails.
- Notes contain personal data. Use a paid Gemini plan with a data processing agreement, not the free one.
