# Nexus Command

[![Nexus Command: ten n8n workflows in four groups](nexus-command.png)](nexus-command.png)

[Nexus Command](https://github.com/ASRtech-dev/nexus-command) is my open-source app for redesigning a process before automating it. Ten n8n workflows work around it. The app keeps the rules and the numbers. n8n brings in the files, sends the emails and raises the alarm.

The workflow files live in the app's own repository, so there is only one version of them: [`infra/n8n/workflows`](https://github.com/ASRtech-dev/nexus-command/tree/main/infra/n8n/workflows).

| Workflow | Steps | What it does |
| --- | --- | --- |
| A1 New files | 4 | Each new file in the company folder joins its evidence library |
| B1 Health check | 10 | Looks at the app every 15 minutes. If it is down, the alert goes out without it |
| C1 Alerts | 8 | Posts the alert to Slack, Discord or Telegram and reports back whether it arrived |
| D1 Questions | 5 | The copilot answers from the documents. Actions wait for a person |
| E1 New automations | 4 | The approved process becomes an n8n draft that stays switched off |
| F1 Proposals | 5 | AI drafts the text, the app calculates the figures, a person reviews |
| G1 Failed workflows | 5 | Reports any workflow that fails, even when the app is down |
| H1 Reviews | 11 | Emails the sealed report with a personal link, and a reminder before the deadline |
| J1 Briefings | 11 | Leadership gets the key figures every Monday at 08:00, or on request |
| K1 Procedures | 8 | Emails the approved procedure. Each person confirms it with one link |

Seven of them check a signature or a shared secret before they do anything. No workflow has an AI step of its own: AI runs through the app, which first replaces the personal data it detects.
