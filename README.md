# Trimtab plugin

Connect Claude, Codex or ChatGPT to Trimtab with its bundled MCP connector and operating skills.
The connection defaults to `https://engine.trimtab.cc/api/mcp`.

## Install in Claude Code

Run these commands in a Claude Code session, then review the plugin and choose an installation scope.

```text
/plugin marketplace add archipelagoaec/trimtab
/plugin install trimtab@trimtab
```

For automatic updates, open `/plugin`, select the trimtab marketplace under Marketplaces,
and select Enable auto-update.
[Claude Code installation and updates](https://code.claude.com/docs/en/discover-plugins), checked 2026-10-25.

## Install in claude.ai

1. Open **Customize > Plugins**.
2. Choose **Add > Add marketplace** and enter `https://github.com/archipelagoaec/trimtab`.
3. Select Trimtab and choose **Add**.
4. Open Trimtab's **Connectors** tab. Add the connector if it shows **Not added**, then connect it if it shows **Not connected**.

On Team and Enterprise plans, an Owner adds the connector for the organization.
Each person then connects with their own account.
For updates from this GitHub marketplace, enable **Sync automatically**, or select **Check for updates**.
[Anthropic plugin installation, connectors, and updates](https://claude.com/docs/plugins/overview), checked 2026-10-25.

## Install in Codex

Run these commands in a terminal, then start Codex. The first Trimtab tool call asks you to sign in.

```text
codex plugin marketplace add archipelagoaec/trimtab
codex plugin add trimtab@trimtab
```

To update later, run `codex plugin marketplace upgrade trimtab`.
[OpenAI plugin packaging and Codex marketplaces](https://developers.openai.com/plugins/build/plugins), checked 2026-11-19.

## Add to a ChatGPT workspace

A ChatGPT workspace admin can import this marketplace for the workspace:

1. Open **Admin > Plugins** and select **Add > Import marketplace**.
2. Enter `https://github.com/archipelagoaec/trimtab` as the source and select **Import marketplace**.

Each person then signs in to Trimtab with their own account the first time they use it.
[OpenAI plugin management](https://learn.chatgpt.com/docs/enterprise/plugin-management), checked 2026-11-19.

## Use Trimtab

Describe your task to load a matching skill, or use `/trimtab:feedback`,
`/trimtab:bug-report`, or `/trimtab:feature-request`.
The connector requires access to a Trimtab organization.

## License

See [LICENSE](LICENSE) for the GNU Affero General Public License, version 3.
