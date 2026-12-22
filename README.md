# Sureshake Agent Skills

Use these skills to get started on [Sureshake](https://www.sureshake.com/get-started), work with company records and review financial reports. Each skill is a set of instructions your assistant can load when you need it.

## Choose a skill

| Skill | Try asking | What you need |
| --- | --- | --- |
| [Account creation and onboarding](skills/sureshake-onboarding/SKILL.md) | “I received a report invitation and don’t have an account. Walk me through it.” | A browser. No API key required. |
| [Company lookup](skills/sureshake-company-lookup/SKILL.md) | “Check where this company’s billing contact came from.” | A configured Read API key or firm token with `companies:lookup`. |
| [Financial reporting](skills/sureshake-financial-reporting/SKILL.md) | “Help me prepare my first quarterly report and check the preview.” | A company workspace and access to the source statements. |
| [Due diligence](skills/sureshake-due-diligence/SKILL.md) | “Which disclosures support the debt figure? Cite the report and flag gaps.” | For live review, [connect Sureshake MCP](https://docs.sureshake.com/developers/mcp/) with `reports:read` and access to the report. |
| [REST API](skills/sureshake-api/SKILL.md) | “Show me how to test my API key without displaying it.” | The [API reference](https://docs.sureshake.com/reference/) and a server-side key for authenticated calls. |

## Install

List the available skills with the [Skills CLI](https://github.com/vercel-labs/skills).

```sh
npx skills add sureshake/skills --list
```

Install just the onboarding skill in your project.

```sh
npx skills add sureshake/skills --skill sureshake-onboarding
```

To choose another skill, use the folder name from the table link. To select several interactively, run `npx skills add sureshake/skills`.

## First session

Ask your assistant to “Use sureshake-onboarding to help me create a personal account.” Complete sign-in and email verification yourself in the browser. If you received an invitation, start with the original link. Keep sign-in codes, invite links, API keys and session tokens out of chat.

Installing a skill grants no account permissions. You control which services to connect, which changes to approve and when to publish or share.

## Verify the files

The [production discovery index](https://docs.sureshake.com/.well-known/agent-skills/index.json) lists the skills and SHA-256 digests deployed to the docs site. A GitHub update can appear before the docs rollout finishes. For the same version, compare the digest in the index with the checksum from your checkout.

```sh
shasum -a 256 skills/sureshake-onboarding/SKILL.md
```

See the [onboarding playbook](https://docs.sureshake.com/agent/quickstart/) and [API authentication guide](https://docs.sureshake.com/developers/authentication/) for more detail.

## License

[MIT](LICENSE)
