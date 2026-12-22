---
name: sureshake-netsuite
description: Set up or troubleshoot Sureshake's NetSuite integration, including OAuth 2.0 redirect URI, account realm and token-based authentication (TBA).
---

# Connect NetSuite

Confirm the Sureshake company, NetSuite account and environment with the administrator. Open the company in [Sureshake](https://www.sureshake.com) → **Integrations** → **NetSuite**. For an existing connection, start with **Test Connection**. A failed status read leaves setup unknown.

Have the administrator choose **Connect NetSuite** and enter credentials directly in the Sureshake form. Never request credentials, screenshots of the form, callback links or authorization codes in chat.

- **OAuth 2.0** — Check that OAuth 2.0 is enabled in NetSuite. Register the exact redirect URI displayed by Sureshake, including the site origin and `/netsuite/callback`. On the form enter Account ID (Realm), Client ID (Consumer Key) and Client Secret (Consumer Secret). Have the person review authorization in NetSuite and return to the same company.
- **Token Based Auth (TBA)** — If the administrator uses TBA, check it is enabled and the token belongs to the intended account, integration and role. Enter the realm, consumer key and secret, token ID and token secret in the TBA tab.

Check the saved account and **Test Connection**. For a failure check realm, environment, redirect URI or role permissions for the selected method. Stop before editing a working connection or changing roles. For reporting, confirm the intended statement period in Reporter and request approval before importing. Check the synced period separately before linking a NetSuite KPI.
