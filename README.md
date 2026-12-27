# Farin for AI agents

Connect ChatGPT, Claude, Gemini, Grok, Muse, Hermes and other AI agents to [Farin](https://farin.app), the software for bakeries, restaurants and other food businesses. Ask about vendors, orders, recipes, production, wholesale, schedules, tasks and your website, and make changes you approve.

You need a Farin account and must be a manager. You sign in to Farin and choose what the agent can view or change. No API key is needed.

## Connect

Add this address as a custom connector or MCP server in your agent, then sign in:

```text
https://farin.app/api/mcp
```

[Steps for each app](https://farin.app/help/connect-farin-to-your-ai-agent)

**Claude Code**

```text
/plugin marketplace add sgerner/farin-agent-plugin
/plugin install farin@farin
```

**Hermes**

```bash
hermes mcp add farin --url https://farin.app/api/mcp --auth oauth
```

## What is included

- `skills/farin/SKILL.md`: how an agent should use Farin. Shared by every app.
- `plugin.json` and `mcp.json`: ChatGPT and Codex.
- `.claude-plugin/` and `.mcp.json`: Claude.
- `.grok-plugin/`: Grok.
- `hermes/`: Hermes.

## Privacy and safety

The plugin contains no code that runs on your computer. Your agent sends requests to `farin.app`, which returns only what you approved. If you choose **View and change** for an area, the agent can create, update and delete records there. Payroll, card charges, bank payments and staff permissions are never available. Disconnect any time on [API Keys](https://farin.app/config/api-keys) in Farin.

[Privacy policy](https://farin.app/privacy-policy) · [Terms](https://farin.app/terms-of-service) · [Help](https://farin.app/help)
