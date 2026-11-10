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
<!-- skills:end -->

## Updates

The skills under `skills/` and the list above are generated from minware's configuration, so they
change as the analyses do.
Third-party marketplaces don't update automatically by default: run `/plugin marketplace update
minware`, or turn on auto-update for the marketplace in `/plugin`.

## Support

Email [support@minware.com](mailto:support@minware.com).
