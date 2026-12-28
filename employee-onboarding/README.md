# Employee onboarding

[![Employee onboarding: two n8n workflows with 61 steps, five human approvals and three AI jobs](employee-onboarding.png)](employee-onboarding.png)

HR fills in one form for a new hire. The first workflow plans 34 tasks, asks people for approval in Slack and checks the list every morning. It calls the second workflow for three AI jobs.

This is a course exercise for a fictional company. I built both workflows.

| File | Steps | What it does |
| --- | --- | --- |
| [`workflow-1-process.json`](workflow-1-process.json) | 43 | The process: form, tasks, approvals, emails and the daily check at 08:00 |
| [`workflow-2-ai-jobs.json`](workflow-2-ai-jobs.json) | 18 | The AI jobs: read the contract, write the messages, book the meetings |

## Where a person decides

| Approval | Who | What happens without it |
| --- | --- | --- |
| A | HR checks the data from the contract | No record is created and nothing is planned |
| B | IT confirms that the accounts exist | The process waits |
| C | The Head of Marketing grants the licences and names a buddy | The process waits |
| D | HR reads the messages | The welcome email is not sent |
| E | HR closes the first week | The task stays open in the list |

## What the AI may and may not do

Some limits are built into the workflow. Others are only written in the prompt, so the AI could break them.

| Job | Gets | Built into the workflow | Only in the prompt |
| --- | --- | --- | --- |
| Read the contract | The text of the PDF | Fixed fields. A missing field goes to HR | |
| Write the messages | First name, role, department, start date and language | Two Notion tools, search and read. No tool to change a page or send a message | Never invent a time, a place or a name |
| Book the meetings | Meetings, roles, dates and email addresses | One test calendar, and at most eight rounds | Invite only the people in the list. Book nothing if there is no free slot |

Every AI answer goes through a step that checks its format. If the answer is not valid, the workflow gets a clear error. The booking agent sees only that one calendar, not the calendars of the people it invites.

## Setup

1. Import both files. In workflow 1, point the three **WF2** steps at your copy of workflow 2.
2. Connect Google Sheets, Gmail, Slack, Gemini, Notion (MCP) and Google Calendar.
3. Create a spreadsheet and put its ID in every Google Sheets step. It needs three tabs:

   | Tab | Columns |
   | --- | --- |
   | `catalog` | `task_id`, `title`, `checklist`, `category`, `owner`, `day_offset`, `depends_on` |
   | `tracker` | `task_key`, `onboarding_id`, `task_id`, `title`, `category`, `owner`, `due_date`, `depends_on`, `status`, `approval_ref`, `updated_at`, `note`, `last_action` |
   | `personio_mock` | `onboarding_id`, `first_name`, `last_name`, `company_email`, `personal_email`, `department`, `role`, `manager_email`, `start_date`, `contract_type`, `leave_days`, `weekly_hours`, `created_at` |

4. Fill in `catalog` with your own tasks. The 34 tasks came from the course material, so they are not included. [`catalog-example.csv`](catalog-example.csv) shows the format with four of them in my own words. The code uses the IDs `G1` to `G18` and `M1` to `M13`, so check the steps **Plan 34 tasks**, **Mark B tasks done**, **Mark C tasks done** and **What's due today?** if you use other IDs.
5. Change the addresses in three code steps: the company domain in **Validate data**, the two suppliers in **Vendor emails** and the role table in **Prepare meetings**.
6. Pick your Slack channels, and use a test calendar.

## Before real use

- Replace the Google Sheet that stands in for the HR system with the real one.
- Add an approval before the meetings are booked. The agent books them directly, which is fine only on a test calendar.
- Add error handling and an alert when a step fails.
- Agree with the works council and the data protection officer which data goes to an AI provider. The whole contract text does today.
