# Lexicon SEO agent kit

<img src="assets/lexicon-logo-1024.png" alt="" width="72" height="72">

**The SEO audit you run through your AI agent.**

[Lexicon SEO](https://lexiconseo.com) runs technical SEO and AI-visibility audits. This kit connects your AI agent to Lexicon's hosted [Model Context Protocol](https://modelcontextprotocol.io) server and gives it ready-to-use workflows. Words matter.

| | |
|---|---|
| MCP endpoint | `https://lexiconseo.com/mcp` (Streamable HTTP) |
| Requirements | **A paid Lexicon plan**. See [pricing](https://lexiconseo.com/pricing/). |
| Documentation | [Lexicon MCP docs](https://lexiconseo.com/docs/mcp/) |
| Support | support@lexiconseo.com |

MCP needs a paid plan. A Free account cannot connect. Audits you start through your agent use the same monthly allowance and limits as the Lexicon dashboard. This repository contains client configuration and agent instructions only; the Lexicon service runs at the hosted endpoint.

## Connect your agent

Lexicon uses OAuth 2.0 with dynamic client registration and PKCE (S256). Your client registers itself, so you don't need to create a client ID or paste an API key. The same setup details are available as files in [`configs/`](configs/). Merge the Lexicon entry into an existing config rather than overwriting other servers.

If you previously connected Lexicon with an API key, remove that connection or its `Authorization` header before switching to OAuth.

### Claude Desktop

Claude Desktop adds remote servers through its connector settings, not a config file.

1. Open your connectors page, for example [Claude connectors](https://claude.ai/customize/connectors). Click **+ Add**, then **Add custom connector**.
2. Enter the URL below and click **Continue**.
3. Check the name, choose the sign-in settings below, and click **Add**. Sign in to Lexicon when prompted.
4. In a conversation, use **+ → Connectors** to make sure Lexicon is enabled.

```text
Name: Lexicon SEO
Remote MCP server URL: https://lexiconseo.com/mcp
Sign-in method: OAuth
OAuth client: Automatic registration (DCR)
```

On Claude Team and Enterprise plans, an Owner or Primary Owner first adds the connector under **Organization settings → Connectors → Add → Custom → Web**. Members then connect from the connectors page. ([Claude docs](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp))

### Claude Code

```bash
claude mcp add --transport http lexicon https://lexiconseo.com/mcp --scope user
claude mcp login lexicon
```

You can also sign in from a session with `/mcp`. To share the connection settings with a project, add this to `.mcp.json` in the project root:

```json
{
  "mcpServers": {
    "lexicon": {
      "type": "http",
      "url": "https://lexiconseo.com/mcp"
    }
  }
}
```

([Claude Code docs](https://code.claude.com/docs/en/mcp))

### Cursor and Grok Build

Add this to `.cursor/mcp.json` in a project, or to `~/.cursor/mcp.json` for every project:

```json
{
  "mcpServers": {
    "lexicon": {
      "url": "https://lexiconseo.com/mcp"
    }
  }
}
```

Complete the Lexicon sign-in when your client asks. Hosted cloud agents use the MCP servers configured in the web app, not `~/.cursor/mcp.json`. ([Cursor and Grok Build MCP docs](https://cursor.com/docs/mcp))

### VS Code

For the Copilot harness, add this to `~/.copilot/mcp-config.json` (or `$COPILOT_HOME/mcp-config.json` if `COPILOT_HOME` is set). You can use the same format in a workspace-root `.mcp.json`:

```json
{
  "mcpServers": {
    "lexicon": {
      "type": "http",
      "url": "https://lexiconseo.com/mcp",
      "tools": [
        "*"
      ]
    }
  }
}
```

Complete the Lexicon sign-in when prompted, or use **Authenticate** in the session's server actions when offered.

If you still use the deprecated Local harness, which VS Code plans to remove in February 2027, use `.vscode/mcp.json`:

```json
{
  "servers": {
    "lexicon": {
      "type": "http",
      "url": "https://lexiconseo.com/mcp"
    }
  }
}
```

([VS Code docs](https://code.visualstudio.com/docs/agents/reference/mcp-configuration))

### Codex CLI

Add this to `~/.codex/config.toml`, or to `.codex/config.toml` in a trusted project:

```toml
[mcp_servers.lexicon]
url = "https://lexiconseo.com/mcp"
```

Then sign in:

```bash
codex mcp login lexicon
```

Use `/mcp` in Codex to see active servers. ([Codex docs](https://learn.chatgpt.com/docs/extend/mcp))

### Gemini CLI

Add this to `~/.gemini/settings.json`, or to `.gemini/settings.json` in a project. Gemini uses `httpUrl` for Streamable HTTP:

```json
{
  "mcpServers": {
    "lexicon": {
      "httpUrl": "https://lexiconseo.com/mcp"
    }
  }
}
```

Start Gemini CLI and run:

```text
/mcp auth lexicon
```

([Gemini CLI docs](https://github.com/google-gemini/gemini-cli/blob/main/docs/tools/mcp-server.md))

### ChatGPT

ChatGPT adds remote servers through its web interface. Custom MCP servers are available on ChatGPT Business and Enterprise/Edu, subject to workspace permissions.

1. Go to [ChatGPT Plugins](https://chatgpt.com/plugins), select the plus button, then **Add custom MCP server**.
2. Enter these details and choose OAuth. Complete the Lexicon sign-in if prompted.

```text
Name: Lexicon SEO
Server URL: https://lexiconseo.com/mcp
Authentication: OAuth
```

3. Tick **I understand and want to continue**, then select **Create as a plugin**.
4. Install the plugin. In a conversation, type `@` and select Lexicon SEO.

([ChatGPT docs](https://developers.openai.com/api/docs/guides/custom-mcp-server), [OpenAI Help Center](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt))

After connecting, ask your agent: **Use Lexicon to list my sites. Don't start a new audit.**

## Agent skills

| Skill | Use it to |
|---|---|
| [`lexicon-site-audit`](skills/lexicon-site-audit/SKILL.md) | Run a site audit and summarize the top fixes |
| [`lexicon-ai-readiness`](skills/lexicon-ai-readiness/SKILL.md) | Check AI crawler and llms.txt readiness |
| [`lexicon-recheck-fixes`](skills/lexicon-recheck-fixes/SKILL.md) | Recheck issues after fixes |
| [`lexicon-weekly-monitoring`](skills/lexicon-weekly-monitoring/SKILL.md) | Write a weekly monitoring summary |
| [`lexicon-seo`](skills/lexicon-seo/SKILL.md) | Work with any Lexicon tool, including content and next-action drafts |

Copy the skill folders into your client's skills directory, keeping each folder name:

| Client | Project directory |
|---|---|
| Claude Code | `.claude/skills/` |
| Cursor and Grok Build | `.cursor/skills/` or `.agents/skills/` |
| Codex | `.agents/skills/` |
| Gemini CLI | `.agents/skills/` or `.gemini/skills/` |

For example, from a local copy of this repository, install them for your own Claude Code projects:

```bash
mkdir -p ~/.claude/skills
cp -R skills/lexicon-* ~/.claude/skills/
```

In Claude Desktop or ChatGPT, you can paste the contents of a skill into a conversation and then give your request. Connecting the MCP server and adding skills are separate steps.

## Example prompts

Replace the example URLs with your own site.

1. **Test the connection:** Use Lexicon to list my sites. Don't start a new audit.
2. **Run an audit:** Use Lexicon to audit https://example.com. When it's done, summarize the five most important fixes and give me the audit ID.
3. **Check AI readiness:** Use my existing Lexicon report for https://example.com to review AI crawler access and llms.txt. Tell me what to change and flag anything that wasn't checked.
4. **Recheck a fix:** I fixed the missing title on https://example.com/about. Use Lexicon to check whether that issue is still present on the page.
5. **Compare audits:** Compare these two Lexicon audit IDs for https://example.com: <earlier audit ID> and <later audit ID>. Tell me which issues were fixed, which remain, and which are new.
6. **Weekly summary:** Write a weekly monitoring summary for all my Lexicon sites using only stored data.
7. **Draft a page refresh:** My latest Lexicon audit includes https://example.com/services. Check for an existing content draft first. If there isn't one, tell me what it will use before drafting a new title, meta description, and H1.
8. **Plan next steps:** Use the next actions stored with my latest Lexicon audit of https://example.com to draft a short to-do list. Don't publish or change anything.

## Tools

The hosted server exposes 13 tools. Your client may add a prefix to their names. The live server and the [MCP docs](https://lexiconseo.com/docs/mcp/) are the reference for current parameters.

| Tool | Description | Parameters (required first) |
|---|---|---|
| `list_sites` | List this account's saved monitoring sites and the sites it has audited, including competitors entered for each site. Read-only. | none |
| `start_audit` | Start a read-only audit of one public site. Uses one audit from this month's allowance. After the allowance, credits are used only with `confirm: true`. | `url`; optional `mode`, `confirm` |
| `get_audit_status` | Status, pages crawled so far, and score for an audit on this account. | `id` |
| `get_report` | The stored audit report as Markdown or JSON. | `id`, `format`: `markdown` or `json` |
| `list_issues` | Issues on a stored report, grouped by code. | `report_id`; optional `severity`: `critical`, `warning`, `info`, or `P0`, `P1`, `P2` |
| `get_fix` | Developer fix steps for one issue code, using the same guidance text as the Markdown export. | `issue`; optional `report_id` |
| `verify_fix` | Fetch one public page and report whether that issue code is still present. This does not use an audit. Site-wide codes such as robots.txt are refused. | `url`, `issue_code` |
| `get_monitoring` | Latest stored diff and regressions for one saved monitoring site. | `site`: id, host, or URL |
| `extra_citation` | Ask one citation question past the plan allowance. Returns the price first. Send `confirm: true` to spend credits. Does not publish anything. | `report_id`; optional `confirm` |
| `get_citations` | Citation questions and answer-readiness checks stored on a report. This does not run a new search. | `report_id` |
| `refresh_page` | Draft a title, meta description, and H1 for one page from a finished audit. Uses one content refresh from this month's allowance. Does not publish the page. The same page is not drafted again for 30 days. | `report_id`, `url`; optional `confirm` |
| `get_refresh` | Read a stored content refresh draft. Does not call the model or use the monthly allowance. Omit `url` to list drafts stored on the report. | `report_id`; optional `url` |
| `get_next_actions` | Draft next actions already computed from this audit's stored data: pages close to page one, title drafts, and internal-link suggestions. Does not publish anything. | `report_id` |

`start_audit` accepts `full` (default) or `quick` as its `mode`. A quick scan covers up to 50 pages.

`list_sites` shows one stored audit per audited site. Keep the audit IDs returned when you start audits, especially if you want to compare reports later.

### Usage and credits

- `start_audit` uses one audit from your monthly allowance. `refresh_page` uses one content refresh.
- When Lexicon quotes a credit cost, the agent must ask you before sending `confirm: true`.
- None of these tools publish changes to a live site.
- If requests are rate-limited, wait and try again.
- The score in a report is a Lexicon heuristic, not a Google score.

## Alternative: API key

Use an API key if your client can't complete browser sign-in.

1. Sign in and open [Settings](https://lexiconseo.com/login/?next=/app/settings/).
2. Create an API key and copy it when it is shown.
3. Store it in an environment variable named `LEXICON_API_KEY`. Treat it like a password. Don't commit it or paste it into a chat.

For Claude Code, with `LEXICON_API_KEY` set, add this to your project's `.mcp.json`:

```json
{
  "mcpServers": {
    "lexicon": {
      "type": "http",
      "url": "https://lexiconseo.com/mcp",
      "headers": {
        "Authorization": "Bearer ${LEXICON_API_KEY}"
      }
    }
  }
}
```

For Cursor and Grok Build, use `"Authorization": "Bearer ${env:LEXICON_API_KEY}"` in the same `headers` position.

### Hermes Agent

Lexicon is listed in the Hermes plugin catalog as `lexicon-seo`. The portable `mcp.json` and `plugin.json` in this repository use an API key. Set `LEXICON_API_KEY` in `~/.hermes/.env`. See the [Hermes setup instructions](https://lexiconseo.com/docs/mcp/).

```bash
hermes plugins install lexicon-seo --enable
```

## Troubleshooting

| Problem | What to do |
|---|---|
| Lexicon asks you to upgrade | Sign in with the Lexicon account that has a paid plan. |
| Sign-in fails or the connection expires | Sign in again or reconnect. Check that the URL is exactly `https://lexiconseo.com/mcp`. |
| The client doesn't ask you to sign in | Check for an old API-key header and remove it. |
| The agent can't find Lexicon tools | Enable the Lexicon server or connector in that conversation and name it in your prompt. In ChatGPT, check the discovered tools on the plugin's details page. |
| You can't find the option to add a connector | Your organization's administrator may need to add it or allow it. |
| An audit can't be found | Use the audit ID saved when the audit started, or check `list_sites` and the Lexicon dashboard. |

## Files in this repository

| File | Purpose |
|---|---|
| `configs/` | OAuth setup examples for each client |
| `skills/` | Agent skills |
| `lhm.plugin.json` | LobeHub MCP Market manifest |
| `.claude-plugin/plugin.json` | Claude plugin manifest |
| `.cursor-plugin/plugin.json`, `cursor-mcp.json` | Cursor plugin manifest and its API-key configuration |
| `.mcp.json` | Shared project configuration using OAuth |
| `mcp.json`, `plugin.json` | Portable package for Agent Plugins and Hermes Agent, using an API key |

## Contributing and license

See [CONTRIBUTING.md](CONTRIBUTING.md). This kit is licensed under the [MIT License](LICENSE). Use of the hosted service is subject to Lexicon's [terms](https://lexiconseo.com/terms/).
