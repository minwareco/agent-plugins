---
name: session-context-efficiency
description: "Analyze how much of AI coding agents' cost goes to carrying conversation context — the whole conversation read again on every model request, sessions that run on across several unrelated tasks, prompt-cache rebuilds after breaks, model switches or mid-session changes, heavy starting context from MCP servers, plugins and instruction files, and background work — for the whole organization (broken down by team), one team (by person) or one person, over the past year, the past quarter (the default) or the past two weeks, and turn it into findings with action items that make sessions cheaper. It shows how context size, cache reads and writes and starting context drive cost and how they changed, then the specific recurring causes, each sized by the cost its action item is expected to save, with an action item and real sessions showing it, and saves it as a minware report. Use this whenever the user asks about agent token usage, context size or context bloat, long or expensive agent sessions, prompt caching or cache misses, when to use /clear or /compact, how much MCP servers or CLAUDE.md cost, or how to make Claude Code cheaper for an organization, team or person, even when the user does not say \"context\"."
---

<!-- This entire file is generated from minware's internal configuration. Edit that configuration rather than this file, which is replaced on each release. -->

# Session context efficiency

This skill runs through the minware connector that comes with this plugin. When its tools are
missing, ask the user to connect it: in Claude Code with `/mcp`, and in claude.ai, the desktop
app, or Cowork from the plugin's Connectors tab.

Call `get_skill` with `skill: "810993ef-7e12-4a58-8ea5-73656c4bc9cf"` and follow the instructions it returns. Do this every
time the skill is used, since the instructions change; never work from a remembered copy.
