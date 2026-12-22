---
name: sureshake-stripe
description: Connect Stripe for read-only billing KPI verification in Sureshake. Use for restricted key setup, account or mode mismatch, or checking subscription and MRR evidence.
---

# Connect Stripe for reporting

Confirm the Sureshake company, Stripe account and whether the person intends live or test data. This connection is for reporting. Do not change billing, subscriptions or payments.

1. Open the company in [Sureshake](https://www.sureshake.com) → **Integrations** → **Stripe**. If already connected, compare the saved account and mode. Stop on a mismatch. Do not rotate or disconnect a key to diagnose a missing value.
2. Have the Stripe administrator create a restricted key for the chosen account and mode with read access to **Subscriptions**, **Invoices** and **Customers**. Avoid full secret keys and write permissions. Never request, display or pass a key through chat or an assistant tool.
3. Have the person choose **Connect Stripe**, enter the key directly in Sureshake and select **Verify & connect**. Reopen the card and confirm the account, mode and status. If verification fails, check key restrictions and mode on site. Keep test results clearly labeled.
4. For a requested metric, open **Reporting KPIs → Add KPI**, choose Stripe and check the matching preset, such as `stripe.mrr` for monthly recurring revenue or `stripe.active_subscriptions` for a count. Review the currency or unit and period with the person. Preview the value in an Update before claiming it matches.

A saved connection alone cannot establish the accuracy of a particular value. Report missing evidence or a discrepancy as shown.
