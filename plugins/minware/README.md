# minware plugin for Claude Code

[minware](https://www.minware.com) measures how engineering work gets done, across tickets, code,
and AI coding agents. This plugin connects Claude Code to the minware MCP server and adds skills
that run minware's analyses for you. Each analysis runs in the minware cloud agent and saves its
result as a minware report, which Claude then walks you through.

## Install

```
/plugin marketplace add minwareco/agent-plugins
/plugin install minware@minware
```

Then run `/mcp`, choose `minware`, and sign in with your minware account. You need a minware
account with access to reports.

## Skills

Claude uses these skills on its own when your question calls for one, or you can ask for one by
name (for example, "run minware's human interventions analysis for the platform team").

<!-- skills:start -->
- **Data availability** (`/minware:data-availability`): Check what data minware has loaded for the organization — which data sources (tickets, git, AI agent sessions) are connected, how activity has trended over the last year (or three years on request), when each source's data starts and how current it is, and which repos and people actually have records — then save the findings as a minware report and reuse that report instead of re-checking.
- **Human interventions** (`/minware:human-interventions`): Analyze how often people have to step in while AI coding agents work — approving routine steps, correcting mistakes, redirecting the approach, changing requirements, testing, supplying information, relaying review or CI feedback, or fixing the environment — for the whole organization (broken down by team), one team (by person) or one person, over the past year, the past quarter (the default) or the past two weeks, and turn it into findings with action items that would let agents run further on their own.
- **Permission checks** (`/minware:permission-checks`): Analyze how often people are stopped to allow or refuse an action while AI coding agents work — permission prompts they answer, and actions a rule or auto mode blocked that they then allow in a typed reply — for the whole organization (broken down by team), one team (by person) or one person, over the past year, the past quarter (the default) or the past two weeks, and turn it into findings with action items that remove the checks nobody reads.
- **Session context efficiency** (`/minware:session-context-efficiency`): Analyze how much of AI coding agents' cost goes to carrying conversation context — the whole conversation read again on every model request, sessions that run on across several unrelated tasks, prompt-cache rebuilds after breaks, model switches or mid-session changes, heavy starting context from MCP servers, plugins and instruction files, and background work — for the whole organization (broken down by team), one team (by person) or one person, over the past year, the past quarter (the default) or the past two weeks, and turn it into findings with action items that make sessions cheaper.
- **Tool efficiency** (`/minware:tool-efficiency`): Analyze how AI coding agents use their tools — which tool calls slow sessions down (slow tests, builds, hooks, long MCP queries), which fill the conversation with tokens (whole-file reads, verbose command output, large MCP pages), which fail or repeat earlier work, and how widely MCP connectors, skills and subagents are adopted — for the whole organization (broken down by team), one team (by person) or one person, over the past year, the past quarter (the default) or the past two weeks, and turn it into findings with action items that make sessions faster and cheaper and spread the tools that work.
<!-- skills:end -->

## Updates

The skills under `skills/` and the list above are generated from minware's configuration, so they
change as the analyses do.
Third-party marketplaces don't update automatically by default: run `/plugin marketplace update
minware`, or turn on auto-update for the marketplace in `/plugin`.

## Support

Email [support@minware.com](mailto:support@minware.com).
