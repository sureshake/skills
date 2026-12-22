---
name: sureshake-integrations
description: Choose or troubleshoot a Sureshake company integration for accounting, billing or product metrics. Use for a general data source setup question or when a KPI has no evidence.
---

# Choose a company data source

Confirm the company and the number the person wants to check. Open that company in [Sureshake](https://www.sureshake.com) and select **Integrations**. If controls are missing, check company administration access. Keep credentials and private records out of chat.

| Goal                    | Start here                                               | Skill if installed     |
| ----------------------- | -------------------------------------------------------- | ---------------------- |
| Financial statements    | QuickBooks through Intuit                                | `sureshake-quickbooks` |
| ERP statements          | NetSuite through OAuth 2.0 or token-based authentication | `sureshake-netsuite`   |
| Subscription metrics    | Stripe with restricted read access                       | `sureshake-stripe`     |
| Product usage           | PostHog with project and query access                    | `sureshake-posthog`    |
| Enter a number yourself | Reporting KPIs → Add KPI → Manual                        | `sureshake-kpis`       |

Guide the person through one provider at a time. Let them authorize in the browser. Stop if the company, provider account or environment is ambiguous. A failed status read leaves the connection unknown. Check an existing connection before suggesting any change. Never replace credentials, disconnect a provider or start an import without specific approval.

If a connected source has no evidence, check the selected account, reporting period and source metric in **Reporting KPIs**. For accounting data check statement coverage for that period. Preview verification in an Update. Report missing evidence as unavailable. Never substitute zero or label a manual value verified.

For assistant access, use the [MCP guide](https://docs.sureshake.com/developers/mcp/). Authorizing the assistant alone does not connect a provider.
