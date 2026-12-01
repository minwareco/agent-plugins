---
name: tool-efficiency
description: "Analyze how AI coding agents use their tools, such as which calls slow sessions down (slow tests, builds, hooks, long MCP queries), fill the conversation with tokens (whole-file reads, verbose output, large MCP pages), or fail, and how widely MCP connectors, skills, and subagents are adopted, for an organization, team, or person, and turn it into findings with action items that make sessions faster and cheaper and spread the tools that work, saved as a minware report. Use this whenever the user asks about agent tool usage, slow or expensive agent sessions, token usage or context bloat, tool call overhead, which MCP servers or skills people use, subagent or delegation adoption, or how to make Claude Code faster or cheaper for an organization, team, or person, even when the user does not say \"tool\"."
---

<!-- This entire file is generated from minware's internal configuration. Edit that configuration rather than this file, which is replaced on each release. -->

# Tool efficiency

This skill uses the tools of the minware connector. If they are missing, the connector is not
connected: ask the user to connect it (Claude Code: `/mcp`; claude.ai, the desktop app, or Cowork:
the plugin's Connectors tab), then stop.

## What the report covers

The report looks at how AI coding agents use their tools:

- tool calls that slow sessions down, such as slow tests, builds, hooks, and long MCP queries;
- tool calls that fill the conversation with tokens, such as whole-file reads, verbose command
  output, and large MCP pages;
- tool calls that fail or repeat earlier work;
- how widely MCP connectors, skills, and subagents are adopted.

It covers the whole organization broken down by team, one team broken down by person, or one
person. It shows tool overhead, execution time, result tokens, and their cost and how they changed,
the tools and commands behind them, and adoption of connectors, skills, and delegation, then the
findings: the specific recurring causes, each sized by the tool time, tokens, and cost its action
item is expected to save, with an action item and real calls showing it.

## The run

Tool efficiency runs in the minware cloud agent, which saves its result as a minware report.

1. **Choose the target.** It runs for one of: the whole organization (`target: { "objectType": "org" }`), team (`objectType: "team"`; The ids of one or more teams, from list_teams.), person (`objectType: "person"`; The id of one person.). Take the target from the user's question. When the question could mean more than one target, ask the user which one before starting the run; when it names none, use the whole organization.
2. **Choose the dates.** Pick the `timeRange` that fits the question, and use `quarter` when it names none:

   - `recent`: The last two weeks, to the end of yesterday; a new report each day.
   - `quarter`: The last twelve complete weeks; a new report each week.
   - `annual`: The last twelve complete months; a new report each month.

   `list_task_types` gives the dates each range covers today. Give an exact `startDate` and
   `endDate` instead only when the user asks for specific dates.
3. **Start the run.** Call `run_task` with `task: "b5010961-1f97-454e-a02c-55372d8172a7"`, the target, and the dates.
   It returns the run already in flight or the report already made for the same target and
   dates when there is one. Pass `forceUpdate: true` only when the user asks for a fresh
   analysis. If `run_task` refuses the task because this account lacks a scope it
   needs, tell the user what it says, and never try to get the result another way.
4. **Follow the run.** Until its `status` is `done`, call `get_task_run` with the
   `runId`, waiting a minute or so between calls, and tell the user what its latest events say.
   A run can take up to 60 minutes. Never call `run_task` again to
   follow a run.
5. **Present the report.** When the `outcome` is `succeeded`, call `get_report` with the
   `dashboardId` for its outline, then with `view: 'sections'` for only the sections that hold
   its headline numbers and its highest-priority actions. Summarize those, and give the
   `dashboardUrl`. Otherwise tell the user the run's `outcome` and `statusReason`.
