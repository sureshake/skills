---
name: sureshake-onboarding
description: Guide someone through creating a Sureshake account, signing in from an invitation, resuming onboarding, setting up a personal profile or adding a company. Use for first-time setup or a stuck signup. No API key required.
---

# Set up a Sureshake account

Give the next useful step, then wait for the result. Use the goal the person already gave you. If it is unclear, ask what they want to do first. A person can manage their own profile and several companies with one account.

## Find the right starting point

- **Invitation or shared report** — Have the recipient open the original link themselves and use the invited identity. Keep private links out of chat. If asked to complete a profile, return to the original link afterward. For a collection, let them review the invitation and choose **Accept Collection Invite** if they want to join. Stop once the requested item opens. An expired or revoked invitation needs a new invitation from the sender.
- **Already connected** — For a setup check, use Sureshake MCP's `get_onboarding_status` with `{}` if available and authorized (`entities:read`). Inspect `data.emailVerified`, `personalProfile.hasBasicProfile`, `ownedEntities` and `claimableEntities`. Avoid repeating personal details. A missing tool, permission error or failed read leaves status unknown. Offer the browser path. [Connect an assistant](https://docs.sureshake.com/developers/mcp/) only if the person wants that option.
- **New or signed out** — Send the person to [Sureshake sign-in](https://www.sureshake.com/get-started). If prompted, choose **Open secure sign-in** or **Create account or sign in** on a report invitation. The person completes the provider flow and any email verification on site. Never request, read or relay passwords, sign-in codes, magic links, cookies, tokens or keys. No API key or MCP call creates the person's identity.
- **Returning** — Resume [onboarding](https://www.sureshake.com/onboarding) at the step shown. If sign-in stalls, use **Retry sign-in** when offered. If access is denied, check the selected account and invitation before proposing another signup.

## Follow the screen the person sees

If asked where they are starting from, match the goal to **Building a startup**, **Running an established business**, **Investing, lending, or allocating**, or **Proving my own work**. A claim link or saved choice can skip this question.

Before **Continue** on **About you**, explain that saving creates a public profile. Have the person review full name, work email, relationship and optional role on site. Choose the actual relationship, even when the default differs. Verify that any suggested profile belongs to them. Leave LinkedIn connection and claims to their decision.

- **Individual or investor** — Following a search result changes the feed. They can go straight to **Go to dashboard** or **Open dashboard & market feed** without adding a company or following anyone.
- **Company or startup** — Check for an existing workspace or matching listing before creating another. If the work email is unverified, verify it in Sureshake before a domain claim. A search match alone does not grant ownership. If `canClaim` is false, do not claim it or create a duplicate. Ask the current administrator for access or use [support](https://www.sureshake.com/support). Review the company, website, HQ location, industry, employee count and description, including any draft suggestions. Let the person choose **Accept and create company** or **I don't have a company**. A ledger connection is optional. **Skip for now** allows reporting from statements later.

## Check the result

Keep sign-in, profile creation, company ownership and report access separate. A dashboard shortcut alone does not confirm the profile was saved. Check the resulting screen, the person's confirmation or a fresh authorized status read. If a save fails, name the failed step and resume there. Never repeat an uncertain creation or claim without checking its result.

Stop at the requested milestone. For additional [profile or company setup](https://docs.sureshake.com/agent/quickstart/), show the exact proposed change and obtain explicit approval immediately before each write. Treat pending claims and staged edits as pending. Never connect a ledger, post, publish or share as part of account creation.
