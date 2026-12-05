# Rice CRM for Cursor

The Cursor plugin for [Rice CRM](https://ricecrm.ai): a remote MCP connector, a rule, and a skill so your favorite AI can work your pipeline in plain language.

## What's in this repo

| Path | What it is |
| --- | --- |
| `mcp.json` | The remote Rice MCP server at `https://mcp.ricecrm.ai/mcp`. Cursor opens Rice's sign-in the first time a tool is used. |
| `rules/rice-crm.mdc` | Applied when you talk about your CRM (description-triggered, not always on). |
| `skills/rice-crm/` | Workflows for meeting notes, pipeline review, forecast, deal coaching, Salesforce import, and duplicates. |
| `.cursor-plugin/plugin.json` | Plugin manifest. |

It runs no code and has no hooks. Rice acts as you, in your workspace, with your role.

## Install

Once this plugin is listed in the Cursor marketplace, install it from there as **Rice CRM**. Until then, you can add the MCP server directly:

- One-click: [Add the Rice MCP server in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=rice&config=eyJ1cmwiOiJodHRwczovL21jcC5yaWNlY3JtLmFpL21jcCJ9)
- Or add a remote MCP server with URL `https://mcp.ricecrm.ai/mcp`.

Then sign in and click **Allow**. Signing in alone does not create a workspace; clicking Allow (or going through [checkout](https://auth.ricecrm.ai/checkout)) does. If you use the email code, enter it only on the original Rice page; it works once, for 15 minutes, in that browser. Never paste the code into Cursor. Rice will never ask for it.

You can also copy `rules/rice-crm.mdc` into your project's `.cursor/rules/` and install the skill from [ricecrm/rice-skills](https://github.com/ricecrm/rice-skills).

## Pricing

- Free up to 1,000 core records, no card.
- $50/month company-wide license, unlimited users, up to 100,000 records.
- Contact us above 100,000. Activities are unlimited.

Docs: [https://ricecrm.ai/docs](https://ricecrm.ai/docs) · Privacy: [https://ricecrm.ai/privacy](https://ricecrm.ai/privacy) · Support: [https://ricecrm.ai/support](https://ricecrm.ai/support)

## License

MIT. Copyright Rice CRM, LLC. See [LICENSE](LICENSE).
