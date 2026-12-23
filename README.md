# Rank Prompt

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-rankprompt-rankprompt-mcp-93ea7deb/badge.svg)](https://www.tensorblock.co/mcp/servers/github-rankprompt-rankprompt-mcp-93ea7deb)

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=rankprompt&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.rankprompt.com%2Fdirectory%2Fmcp%22%7D)

Rank Prompt shows how AI assistants mention and cite your brand, and turns what they miss into a list of work. This
plugin connects your AI tool to your Rank Prompt account, so you can ask about your reports in plain words and act on
the answers.

It covers answers from ChatGPT, Google AI Overviews, Perplexity, Gemini, Microsoft Copilot, Meta AI, Grok, DeepSeek and
Claude. What you see depends on the platforms your reports use.

## What you can ask

- How visible is my brand in its latest report, and on which AI platforms is it weakest?
- Which competitors do AI answers name more often than my brand?
- Which websites do AI answers cite the most in my market?
- What should I fix first on my website?
- Create a high priority task to add an FAQ to my pricing page.

## Connect

You need a Rank Prompt account. You can create one at https://app.rankprompt.com.

| App | After you install the plugin |
| --- | --- |
| Claude Code | Run `/mcp`, choose `rankprompt` and sign in. |
| Cursor and Grok Build | Open the MCP settings, find `rankprompt` and sign in. |
| Gemini CLI | Run `/mcp auth rankprompt` and sign in. |
| Antigravity | Sign in when your browser opens. |
| Kiro | Use the Add to Kiro button above, then sign in when Kiro asks. |

Your browser opens Rank Prompt, where you see the access requested and approve it. There is no key to copy.

Gemini CLI installs it from this repository:

```sh
gemini extensions install https://github.com/rankprompt/rankprompt-mcp
```

The Antigravity CLI does too:

```sh
agy plugin install https://github.com/rankprompt/rankprompt-mcp
```

To connect Claude Code without the plugin:

```sh
claude mcp add --transport http rankprompt https://mcp.rankprompt.com/directory/mcp
```

To connect Kiro by hand, add this to `~/.kiro/settings/mcp.json`:

```json
{
  "mcpServers": {
    "rankprompt": {
      "url": "https://mcp.rankprompt.com/directory/mcp"
    }
  }
}
```

Any other app that takes a remote MCP server (Streamable HTTP, OAuth) connects with the address alone:
`https://mcp.rankprompt.com/directory/mcp`

## What it reads

Your brands and their details, reports, prompts and the AI answers to them, competitors, cited pages and websites, brand
audits, site health, content ideas, tasks and your credit balance. If you connected Google Search Console or Google
Analytics to Rank Prompt, it also reads that summary.

## What it changes

- Creates a brand, and updates a brand's profile and facts.
- Creates and runs reports, and adds prompts to them. It can also replace the prompts a report already has.
- Creates and updates tasks, and turns a finished report into recommended tasks.
- Checks public web pages for search and AI readiness.

It does not sell credits or plans, publish content, send outreach emails or delete brands.

## Credits

Some actions spend credits from your Rank Prompt account: running a report, checking pages, generating recommendations
and researching a brand's website. Some of them are free the first time. Credits are spent as soon as the action runs,
so ask your assistant what it would cost first. It can check the cost without running anything.

## What runs and where your data goes

The plugin has no code of its own and runs nothing on your computer. It holds one address, and your app connects to it.
Your app sends Rank Prompt the details of each action, such as the brand, the dates or the text of a task. The answer
goes back to your app, whose own privacy terms apply there.

- Privacy policy: https://rankprompt.com/privacy-policy/
- Terms: https://rankprompt.com/terms/

## Help

- Documentation: https://rankprompt.com/docs/v1/mcp/
- Help center: https://help.rankprompt.com/en
- Support: support@rankprompt.com
- Security reports: info@rankprompt.com

If the connection stops working, sign in again from your app's MCP settings.

## License

The files in this repository are under the [MIT License](LICENSE). It does not cover the Rank Prompt service, or the Rank
Prompt name and logo.

Made by RankPrompt, Inc.
