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

Run these commands in a terminal. The last one signs you in to Trimtab in your browser.
Then start Codex.

```text
codex plugin marketplace add archipelagoaec/trimtab
codex plugin add trimtab@trimtab
codex mcp login trimtab
```

To update later, run `codex plugin marketplace upgrade trimtab`.
[OpenAI plugin packaging and Codex marketplaces](https://developers.openai.com/plugins/build/plugins), checked 2026-11-19.

## Add to a ChatGPT workspace

A ChatGPT workspace admin imports the marketplace once:

1. Open **Admin > Plugins** and select **Add > Import marketplace**.
2. Enter `https://github.com/archipelagoaec/trimtab` as the source and select **Import marketplace**.
3. Keep Trimtab **Available for installation**, and make sure members are allowed to use plugins.

Each member then installs it:

1. Open the **Plugins** tab, choose your workspace's tab, and open Trimtab.
2. Select the plus button to install it, and connect it with your Trimtab account when asked.
3. Start a new chat and ask ChatGPT to use Trimtab.

If Trimtab shows **Desktop only**, install and use it from the ChatGPT desktop app.
[OpenAI plugin management](https://learn.chatgpt.com/docs/enterprise/plugin-management) and
[installing plugins](https://learn.chatgpt.com/docs/plugins), checked 2026-11-19.

## Use Trimtab

Describe your task to load a matching skill. In Claude Code you can also use `/trimtab:feedback`,
`/trimtab:bug-report`, or `/trimtab:feature-request`.
The connector requires access to a Trimtab organization.

## License

See [LICENSE](LICENSE) for the GNU Affero General Public License, version 3.
