---
name: sureshake-posthog
description: Start or check a PostHog connection in Sureshake, including connect_posthog over MCP, project ID, US or EU region, and usage KPI verification.
---

# Connect PostHog

Confirm the Sureshake company, numeric PostHog project ID and cloud region. Only a company administrator can complete setup. Never accept a key in chat, a URL or an MCP input.

1. If authorized for `entities:read` and the tool is available, call `connect_posthog` with the confirmed `entityId`. Optional inputs are `projectId` as a digit string and `region` as `us` or `eu`. Omit unknown fields. This reads saved status and prepares a setup link.
2. If `data.connected` is true, compare `data.connectedProjectId` and `data.connectedRegion` with the intended project. If both match, skip setup and check evidence only if requested. On a mismatch or unknown region, stop and check the saved account with the administrator. Only use **Update credentials** if the administrator confirms the replacement. If `data.connected` is false, offer `data.setupUrl` after checking it points to the correct Sureshake company. Without MCP, use the company in [Sureshake](https://www.sureshake.com) → **Integrations → Connect PostHog**. If access is denied, involve the company administrator.
3. Have the person confirm the project ID and US Cloud or EU Cloud host on site. They enter a personal API key scoped to the project with `project:read` and `query:read` directly in Sureshake and select **Verify & connect**. The SDK project token cannot authorize these reads.
4. Check the saved project and region again on the card or by repeating the tool call. A link alone means setup is pending. A failed read leaves status unknown.

For live evidence, select a PostHog metric such as `posthog.mau` or `posthog.event_count` under **Reporting KPIs**. Check the event definition and period, then preview verification in an Update. Report query errors separately from saved connection status.
