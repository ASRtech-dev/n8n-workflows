# n8n workflows

Three n8n projects, each with its full picture, drawn by n8n itself from the real workflows. The workflow files of the first two are here. The files of Nexus Command live in [its own repository](https://github.com/ASRtech-dev/nexus-command/tree/main/infra/n8n).

| Project | What it does | Size |
| --- | --- | --- |
| [Employee onboarding](employee-onboarding/) | HR fills in one form. The workflow plans 34 tasks, waits for people at five points and gives AI three small jobs. | 2 workflows, 61 steps |
| [Trade fair leads](trade-fair-leads/) | Notes from a trade fair become a researched lead with a score, a row in a sheet and an email. The sales rep confirms the company. | 1 workflow, 17 steps |
| [Nexus Command](nexus-command/) | The ten workflows around my open-source app: files in, emails out, and an alarm when something fails. | 10 workflows, 71 steps |

You can also see them step by step on [my website](https://asrtech-dev.github.io/workflows/), in five languages.

## Employee onboarding

[![Employee onboarding: two n8n workflows with 61 steps, five human approvals and three AI jobs](employee-onboarding/employee-onboarding.png)](employee-onboarding/)

## Trade fair leads

[![Trade fair leads: an n8n workflow with 17 steps, and the email that the sales rep gets](trade-fair-leads/trade-fair-leads.png)](trade-fair-leads/)

## Nexus Command

[![Nexus Command: ten n8n workflows in four groups](nexus-command/nexus-command.png)](nexus-command/)

## What the labels mean

- **Dark label** (for example "HR approves"): a person decides here.
- **Light label** (for example "AI reads"): an AI model works here.
- Everything else is fixed: code, rules and the apps that n8n connects.

## Try one

1. In n8n, create a workflow, open the menu at the top right and choose **Import from file**.
2. Follow the setup list in the folder of that project. For Nexus Command, follow the one in its own repository.
3. Run it with test data first. All the workflows come switched off.

I replaced the account details, spreadsheet IDs, email addresses and calendar IDs with placeholders such as `YOUR_SPREADSHEET_ID`. There are no passwords or keys in these files.

## About these projects

Employee onboarding and Trade fair leads are exercises from my course on AI agents and automation, for a fictional company called Train Today. I built the workflows of both. They use test data and have not run in a company. Each folder says what is missing before real use.

License: [MIT](LICENSE). Nexus Command has its own repository and license.

Alejandro Sánchez Ramírez · [Website](https://asrtech-dev.github.io) · [GitHub](https://github.com/ASRtech-dev)
