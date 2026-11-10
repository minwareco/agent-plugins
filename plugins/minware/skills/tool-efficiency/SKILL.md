---
name: tool-efficiency
description: "Analyze how AI coding agents use their tools — which tool calls slow sessions down (slow tests, builds, hooks, long MCP queries), which fill the conversation with tokens (whole-file reads, verbose command output, large MCP pages), which fail or repeat earlier work, and how widely MCP connectors, skills and subagents are adopted — for the whole organization (broken down by team), one team (by person) or one person, over the past year, the past quarter (the default) or the past two weeks, and turn it into findings with action items that make sessions faster and cheaper and spread the tools that work. It shows tool overhead, execution time, result tokens and their cost and how they changed, the tools and commands behind them, and adoption of connectors, skills and delegation, then the specific recurring causes, each sized by the tool time, tokens and cost its action item is expected to save, with an action item and real calls showing it, and saves it as a minware report. Use this whenever the user asks about agent tool usage, slow or expensive agent sessions, token usage or context bloat, tool call overhead, which MCP servers or skills people use, subagent or delegation adoption, or how to make Claude Code faster or cheaper for an organization, team or person, even when the user does not say \"tool\"."
---

<!-- This entire file is generated from minware's internal configuration. Edit that configuration rather than this file, which is replaced on each release. -->

# Tool efficiency

This skill runs through the minware connector that comes with this plugin. When its tools are
missing, ask the user to connect it: in Claude Code with `/mcp`, and in claude.ai, the desktop
app, or Cowork from the plugin's Connectors tab.

Call `get_skill` with `skill: "b5010961-1f97-454e-a02c-55372d8172a7"` and follow the instructions it returns. Do this every
time the skill is used, since the instructions change; never work from a remembered copy.
