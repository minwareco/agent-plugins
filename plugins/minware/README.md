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
name (for example, "run minware's data hygiene check for the platform team").

<!-- skills:start -->
- **Data availability** (`/minware:data-availability`): Check which data sources minware has loaded for the organization (tickets, git, and AI agent sessions), how far back and how current each one is, and which repos and people have records, and save the findings as a minware report that later checks reuse.
- **Data hygiene** (`/minware:data-hygiene`): Check whether the organization, or one team of it, follows the practices that keep its engineering metrics accurate, such as committing on branches, merging through pull requests, linking code to tickets, and giving tickets estimates, epics, and sprints, then rate how far each family of metrics can be trusted and save it as a minware report that later analyses reuse.
- **Human interventions** (`/minware:human-interventions`): Analyze how often people have to step in while AI coding agents work, such as approving routine steps, correcting mistakes, redirecting the approach, changing requirements, testing, supplying information, relaying review or CI feedback, or fixing the environment, for an organization, team, or person, and turn it into findings with action items that would let agents run further on their own, saved as a minware report.
- **Individual contributions** (`/minware:individual-contributions`): Show what each person on one team contributes, including their likely role, the tickets they complete and create, the code they write and review, and how their work changed, and save it as a minware report for that team.
- **Permission checks** (`/minware:permission-checks`): Analyze how often people are stopped to allow or refuse an action while AI coding agents work, at permission prompts and when a rule or auto mode blocks an action, for an organization, team, or person, and turn it into findings with action items, such as allow rules, that remove the checks nobody reads, saved as a minware report.
- **Session context efficiency** (`/minware:session-context-efficiency`): Analyze how much of AI coding agents' cost goes to carrying conversation context, such as sessions that run on across unrelated tasks, prompt-cache rebuilds after breaks or model switches, and heavy starting context from MCP servers, plugins, and instruction files, for an organization, team, or person, and turn it into findings with action items that make sessions cheaper, saved as a minware report.
- **Tool efficiency** (`/minware:tool-efficiency`): Analyze how AI coding agents use their tools, such as which calls slow sessions down (slow tests, builds, hooks, long MCP queries), fill the conversation with tokens (whole-file reads, verbose output, large MCP pages), or fail, and how widely MCP connectors, skills, and subagents are adopted, for an organization, team, or person, and turn it into findings with action items that make sessions faster and cheaper and spread the tools that work, saved as a minware report.
<!-- skills:end -->

## Updates

The skills under `skills/` and the list above are generated from minware's configuration, so they
change as the analyses do.
Third-party marketplaces don't update automatically by default: run `/plugin marketplace update
minware`, or turn on auto-update for the marketplace in `/plugin`.

## Support

Email [support@minware.com](mailto:support@minware.com).
