# CData Connect AI Skills

> [!IMPORTANT]
> This repository is under development. Additional connector-specific skills are in development.
>
> **Family** (in the table below) is a grouping label describing a connector's domain — CRM, ERP, HCM, Accounting, Ticketing, Collaboration, Files, and so on.

## Installation

> [!NOTE]
> `connect-ai-base` must be enabled alongside any **connector** skill — all connector-specific skills build on top of it. Always include `--skill connect-ai-base` when installing a connector skill individually. The **Platform** skills (`connect-ai-manage`, `connect-ai-direct`) are standalone and do **not** require `connect-ai-base`.

Install every skill in this repo:

```
npx skills add CDataSoftware/connect-ai-skills
```

Install a specific skill by name (the folder name under [`skills/`](skills/)). Pair a connector skill with `connect-ai-base`:

```
npx skills add CDataSoftware/connect-ai-skills --skill connect-ai-base --skill connect-ai-salesforce
```

Pass `--skill` multiple times to install several skills in one command:

```
npx skills add CDataSoftware/connect-ai-skills --skill connect-ai-base --skill connect-ai-salesforce --skill connect-ai-jira
```

The Platform skills install standalone (no `connect-ai-base` needed):

```
npx skills add CDataSoftware/connect-ai-skills --skill connect-ai-manage
```

### Available skills

| Skill | Family | Description |
|---|---|---|
| [`connect-ai-base`](skills/connect-ai-base/SKILL.md) | — | **Base skill.** Required connection confirmation, discovery workflow for the generic MCP Server and Toolkits, query construction, and common error recovery. Load this first — all connector skills compose on top of it. |
| [`connect-ai-salesforce`](skills/connectors/connect-ai-salesforce/SKILL.md) | CRM/ERP | Salesforce data model, query patterns, stored procedures, and Salesforce-specific conventions. |
| [`connect-ai-bullhorncrm`](skills/connectors/connect-ai-bullhorncrm/SKILL.md) | CRM/ERP | Bullhorn CRM recruiting data model (Candidates, ClientCorporations, JobOrders, JobSubmissions, Placements), file-attachment procedures, edit-history tables, and Bullhorn conventions. |
| [`connect-ai-hubspot`](skills/connectors/connect-ai-hubspot/SKILL.md) | Marketing | HubSpot's three schema surfaces (HubSpotV3, HubSpotV4, and legacy), surface identification via `getSchemas`, per-surface data models, stored procedures, write operations, and HubSpot-specific conventions. |
| [`connect-ai-dynamics365businesscentral`](skills/connectors/connect-ai-dynamics365businesscentral/SKILL.md) | CRM/ERP | Dynamics 365 Business Central BC Common Service API data model (/api/v2.0 endpoint), company schema routing, sales/purchase document families, journal entries, AL enum encoding, write operations, and BC-specific conventions. |
| [`connect-ai-workday`](skills/connectors/connect-ai-workday/SKILL.md) | CRM/ERP | Workday's multi-connection-type model (REST/WQL/Reports/SOAP), per-connection-type references, prompt-column lookups, value tables, and change-resource procedures. |
| [`connect-ai-odoo`](skills/connectors/connect-ai-odoo/SKILL.md) | CRM/ERP | Odoo data model, relationship columns and their label companions, the FieldReferences map, query patterns, the CallProcedure RPC escape hatch, and Odoo-specific conventions. |
| [`connect-ai-quickbooksonline`](skills/connectors/connect-ai-quickbooksonline/SKILL.md) | Accounting | QuickBooks Online data model (GL, AP, AR, items, banking), line-item patterns, LineAggregate XML for inserts, and report objects. |
| [`connect-ai-sageintacct`](skills/connectors/connect-ai-sageintacct/SKILL.md) | Accounting | Sage Intacct's dual XML/REST surfaces, routed via `getSchemas`, with per-surface data models, the `UseLegacy` performance note, stored procedures, and write operations. |
| [`connect-ai-stripe`](skills/connectors/connect-ai-stripe/SKILL.md) | E-Commerce | Stripe's dual classic/V2 surfaces, routed via `getSchemas`, with the customer-centric billing/payments model, lifecycle stored procedures, cloud-compatible file download patterns, and Stripe-specific conventions. |
| [`connect-ai-jira`](skills/connectors/connect-ai-jira/SKILL.md) | CRM | Jira data model, issue hierarchy, query patterns, stored procedures, and Jira-specific conventions. |
| [`connect-ai-confluence`](skills/connectors/connect-ai-confluence/SKILL.md) | Collaboration | Confluence data model (spaces, pages, comments, attachments, users, and analytics/hierarchy views), the space → page → refine query workflow, and base64 image/attachment retrieval. |
| [`connect-ai-airtable`](skills/connectors/connect-ai-airtable/SKILL.md) | Collaboration | Airtable's multi-schema model (Information metadata plus one schema per base), per-base table/view anatomy, attachment/collaborator fields, comments, and stored procedures. |
| [`connect-ai-asana`](skills/connectors/connect-ai-asana/SKILL.md) | Collaboration | Asana data model (workspaces, projects, sections, tasks, subtasks, stories), the scope filters the Asana API requires, `CF_` custom field columns, task templates, section/project/follower procedures, and read-back after writes. |
| [`connect-ai-docusign`](skills/connectors/connect-ai-docusign/SKILL.md) | Collaboration | DocuSign data model (Envelopes, Templates, Documents, Recipients), envelope lifecycle queries, and procedures for creating/downloading documents. |
| [`connect-ai-googlecalendar`](skills/connectors/connect-ai-googlecalendar/SKILL.md) | Collaboration | Google Calendar data model (events, calendars, ACLs, attachments), the per-calendar table pattern, availability queries, and event create/move procedures. |
| [`connect-ai-googlesheets`](skills/connectors/connect-ai-googlesheets/SKILL.md) | Collaboration | Google Sheets data model (Spreadsheets and Sheets metadata, dynamic per-sheet data tables), the spreadsheet→sheet→data query flow, the create-spreadsheet/add-sheet/insert workflow, and stored procedures. |
| [`connect-ai-exchange`](skills/connectors/connect-ai-exchange/SKILL.md) | Collaboration | Exchange's dual MSGraph/EWS surfaces with surface-detection routing, per-surface data models, query patterns, stored procedures, write operations, and Exchange-specific conventions. |
| [`connect-ai-gmail`](skills/connectors/connect-ai-gmail/SKILL.md) | Collaboration | Gmail data model (messages, threads, drafts, labels, attachments, and account settings), the label-as-view pattern, SearchQuery-based filtering, base64 attachment retrieval, mail-sending and labeling stored procedures, and Gmail-specific conventions. |
| [`connect-ai-googledrive`](skills/connectors/connect-ai-googledrive/SKILL.md) | Files | Google Drive data model (files, folders, drives, permissions) and procedures for uploading and downloading file content. |
| [`connect-ai-instagram`](skills/connectors/connect-ai-instagram/SKILL.md) | Social | Instagram Business data model, media and insights tables, comment/reply write patterns, and Instagram-specific conventions. |

Additional skills will be listed here as they ship.

## Platform

Operate CData Connect AI itself — administration, not data querying. These skills are **standalone** (they do not require `connect-ai-base`). `connect-ai-manage` and `connect-ai-direct` use a direct Auth0/PAT REST transport; `connect-ai-manage-mcp` instead drives the governed **Management MCP** server.

| Skill | Description |
|---|---|
| [`connect-ai-manage`](skills/platform/connect-ai-manage/SKILL.md) | **Platform administration (REST).** Manage Connect AI itself over the admin REST API (`/api/ui/*`, Auth0): connections, drivers, workspaces, toolkits, jobs, users/roles, PATs, and billing. The full admin surface. Not for querying data. |
| [`connect-ai-manage-mcp`](skills/platform/connect-ai-manage-mcp/SKILL.md) | **Platform administration (MCP).** Connection + toolkit administration through the governed Management MCP server (`mcp/mgmt`): create OAuth connections, list/test connections, and build/shape toolkits. The MCP-native counterpart to `connect-ai-manage` — for workspaces, jobs, users, PATs, billing, or hard deletes, use `connect-ai-manage`. |
| [`connect-ai-direct`](skills/platform/connect-ai-direct/SKILL.md) | **Direct-API data path.** Query and write data over the raw REST API (`/api/*`) when no MCP connector is available — Auth0 via the bundled CLI, or a PAT on shell-less surfaces. A discovery-only fallback; prefer `connect-ai-base` + a connector skill whenever a connector is present. |

## Onboarding

New to Connect AI? Start here.

| Skill | Description |
|---|---|
| [`connect-ai-onboarding-claude-code`](skills/onboarding/connect-ai-onboarding-claude-code/SKILL.md) | Guided first-time setup for Claude Code users: create a Connect AI account, authenticate to the MCP server (PAT by default, browser OAuth alternative), connect a data source, and run a first query. |

## Prerequisites

- **CData Connect AI** account with at least one connection configured
- For the **MCP-based skills** (`connect-ai-base` + connector skills): the **Connect AI MCP server** added to your AI integration (see [Connect AI Integrations - AI Tools](https://docs.cloud.cdata.com/en/Integrations#ai-tools))
- For the **REST Platform skills** (`connect-ai-manage`, `connect-ai-direct`): no MCP server required — they authenticate directly (Auth0 browser sign-in via the bundled CLI, or a PAT) and call the Connect AI REST API
- For **`connect-ai-manage-mcp`**: the **Management MCP server** (`https://mcp.cloud.cdata.com/mcp/mgmt`) added to your AI integration — authenticated with a PAT over HTTP Basic, or browser OAuth

## License

[MIT](LICENSE)
