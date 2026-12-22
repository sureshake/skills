---
name: sureshake-connect
description: Connect an AI assistant to Sureshake over MCP, review OAuth scopes or troubleshoot a missing tool. Use for assistant access and permissions. For a company data source use sureshake-integrations.
---

# Connect an assistant to Sureshake

Ask what the person wants the assistant to do. For sign-up, start at [Sureshake](https://www.sureshake.com/get-started). A downloaded skill gives instructions only. It grants no account access.

1. Open the assistant's connector settings. Follow the [client-specific steps](https://docs.sureshake.com/developers/mcp/) to add `https://mcp.sureshake.com` as a remote Streamable HTTP server. If that option is missing, check the assistant's plan and workspace policy. Offer the Sureshake web app if connectors are unavailable.
2. Have the person sign in and review OAuth consent in their browser. Never collect API keys, tokens, sign-in codes or callback URLs. Sureshake API keys cannot sign in to MCP.
3. Request the least access for the task. The default `reports:read` supports reading accessible reports. Checking onboarding or starting PostHog setup needs `entities:read`. A company role still controls access. Avoid write scopes for setup checks.
4. Refresh the tool list. With permission, run a matching read such as `list_reports` for reports or `get_onboarding_status` with `{}` for onboarding. Report only whether the read worked. An empty result can be a successful read. A tool listing alone leaves access untested.

For a missing tool, check the granted scope before reconnecting. For a denial, check the account and company role. Never broaden access or perform a write to test connectivity. If the person needs accounting, billing or analytics data, open the company's **Integrations** page separately.
