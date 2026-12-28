# Trade fair leads

[![Trade fair leads: an n8n workflow with 17 steps, and the email that the sales rep gets](trade-fair-leads.png)](trade-fair-leads.png)

A sales rep pastes the notes from one conversation at a trade fair and confirms the company. The workflow does the research, scores the lead, saves it in a sheet and emails the rep.

This is a course exercise for a fictional training company. It started from a colleague's proposal for a form and a sheet. I built the workflow. File: [`trade-fair-leads.json`](trade-fair-leads.json), 17 steps.

## How it works

1. **Save the notes first.** Python tidies up the notes and replaces the emails and phone numbers it finds with codes, so the AI does not see them. Only the domain of an email stays, because it helps to find the company. The notes go to the sheet before the AI or the web search can fail.
2. **Find the right company.** The AI takes the name from the notes and Tavily looks it up. The rep sees the result and confirms it, corrects the name for a new search, or goes on without web research.
3. **Research, check and score.** Tavily searches for risks. The AI reads everything and answers in fixed fields. Python checks the answer, adds up the points, updates the row and writes the email.

If the rep closes the page, the workflow goes on after 30 minutes and the email says that nobody confirmed the company.

## The score

The AI collects the facts, but it does not give the score. A Python step adds up the points, so the same facts always give the same result.

| Fact | Points |
| --- | --- |
| There is a training budget | 4 |
| 10, 50 or 250 employees or more | 1, 2 or 3 |
| The lead is cold, warm or hot | 1, 2 or 3 |

If the budget or the size is unknown, the email also shows how high the score could still go.

## What Python checks

- A contact's email or phone number only counts if it is in the notes.
- A company size only counts if it comes with one of the web pages that Tavily found. A risk without one is marked "Not confirmed".
- Whatever is missing, doubtful or removed goes to the top of the email, under "Check first".
- Leads only go to addresses of the domain set in step 2.
- Every lead has its own ID. The same notes sent twice on the same day update the same row.

The rep also gets a draft reply. The workflow never writes to the lead.

## When something fails

| What fails | What happens |
| --- | --- |
| The AI does not answer | The rep gets the notes and the sources, marked "BY HAND" and without a score |
| The web search does not answer | The lead is scored without it, and the email says what was not checked |
| The sheet does not answer | The email still goes out, with a warning at the top |
| Any other step, such as the email | n8n sends an alert to Slack |

## Setup

1. Import the file.
2. Connect Gemini and Tavily as **Header Auth**, then Google Sheets, SMTP and Slack. The note inside the workflow says which step needs which one.
3. Create a spreadsheet with a tab called `Sheet1` and the columns below. Put its ID in steps 3 and 14.
4. Change the allowed domain and the default recipient at the top of step 2, the sender in step 15 and the Slack channel in the alert.
5. The Python steps need an n8n with native Python (task runners).

Columns: `lead-id`, `status`, `date`, `sales-rep`, `trade-fair`, `name/surname`, `email`, `phone`, `company`, `employees-number`, `training-budget-available`, `urgency`, `lead-score`, `to-check`, `company-background`, `red-flags`, `next-steps`, `further-comments`, `original-notes`.

The status is `new` (notes saved), `ready`, `check` (see `to-check`) or `by hand` (the AI did not answer).

## How it was tested

This version ran from start to finish in n8n 2.47.7, through its real form pages, in 21 cases. They include a wrong or missing company, the same notes twice, a rep who never answers (with a shorter wait), invented contacts and risks from the AI, different phone formats, and each service down.

Gemini, Tavily, Google Sheets and Slack were replaced by stand-ins, and all the data was invented. This version has not run with the real services yet.

## Before real use

- Try it with your own accounts and a few old notes, and compare the result with what you know about those companies.
- Python knows the usual ways to write a phone number, but an unusual one can slip through. The names of people always reach the AI and stay in the sheet. Use a paid Gemini plan with a data processing agreement, and decide how long to keep the leads.
- The form is open to anyone with the link. Turn on its login (**Basic Auth** in step 1).
- A source shows where a fact comes from, not that it is true. The rep should open it before the first call.
