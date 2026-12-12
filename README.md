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

## Use ChatGPT on the web

Connect Trimtab once for project data. Add Trimtab Guide if you want ChatGPT to look up the current
workflows in this repository. The guide uses the GitHub app for public instructions only.

1. In [ChatGPT Plugins](https://chatgpt.com/plugins), choose **+ > Add custom MCP server** if your account allows it.
2. Name it **Trimtab**, enter `https://engine.trimtab.cc/api/mcp`, and choose **OAuth**.
   Review the permissions, create the plugin and connect your Trimtab account.
3. Connect GitHub in ChatGPT. Download [Trimtab Guide](chatgpt/skills/trimtab-guide/SKILL.md)
   with GitHub's **Download raw file** button. In **Plugins > Skills**, choose **Add > Upload from your computer**
   and install the file. If your workspace already provides Trimtab Guide, install that instead.
4. Start a new chat with GitHub and Trimtab available. Ask “Use Trimtab Guide to list my active projects.
   Tell me which guidance you checked. Make no changes.”

The guide looks up the [catalogue](chatgpt/catalog.txt) on the main branch for each task. Changes to the listed
workflows need no new upload. A personal account needs a fresh install if the guide itself changes.
The guide cannot grant access to Trimtab or read project data through GitHub.

## Import from GitHub as a ChatGPT workspace admin

A ChatGPT workspace admin imports the marketplace once:

1. Open **Admin > Plugins** and select **Add > Import marketplace**.
2. Enter `https://github.com/archipelagoaec/trimtab` as the source. Set **Path** to `chatgpt` for Trimtab Guide.
   Leave the branch field blank to follow the default branch. Select **Import marketplace**.
3. Check the import report and make **Trimtab Guide** available. ChatGPT checks for updates daily.
   Give members access to GitHub and the hosted Trimtab connection separately.

Each member then installs it:

1. Open the **Plugins** tab, choose your workspace's tab, and open Trimtab Guide.
2. Select the plus button to install it. Connect to Trimtab with your own account.
3. Start a new chat and ask ChatGPT to use Trimtab Guide with Trimtab.

Leaving **Path** blank imports the desktop package with its own MCP server declaration.
ChatGPT may mark that package **Desktop only**.
[OpenAI plugin management](https://learn.chatgpt.com/docs/enterprise/plugin-management) and
[installing plugins](https://learn.chatgpt.com/docs/plugins).

## Use Trimtab

Describe your task to load a matching skill. In Claude Code you can also use `/trimtab:feedback`,
`/trimtab:bug-report`, or `/trimtab:feature-request`.
The connector requires access to a Trimtab organization.

## License

See [LICENSE](LICENSE) for the GNU Affero General Public License, version 3.
