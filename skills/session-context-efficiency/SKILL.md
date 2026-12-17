---
name: session-context-efficiency
description: "Analyze how much of AI coding agents' cost goes to carrying conversation context, such as sessions that run on across unrelated tasks, prompt-cache rebuilds after breaks or model switches, and heavy starting context from MCP servers, plugins, and instruction files, for an organization, team, or person, and turn it into findings with action items that make sessions cheaper, saved as a minware report. Use this when the user asks how much of the agent spend of their organization, a team, or one person goes to carrying conversation context in the agent sessions minware has recorded: long sessions that run across unrelated tasks, prompt-cache misses, or the starting context that MCP servers, plugins, and instruction files add. For slow, large, or failing tool calls, use tool-efficiency instead. This analyzes the recorded telemetry of an organization's or a team's sessions over a period, not the current conversation, so it suits questions about a team or the whole organization over time."
---

<!-- This entire file is generated from minware's internal configuration. Edit that configuration rather than this file, which is replaced on each release. -->

# Session context efficiency

This skill uses the tools of the minware connector. If they are missing, the connector is not
connected: ask the user to connect it, then stop. In Claude Code, run `/mcp` and sign in to minware.
In Codex, run `codex mcp login minware` in a terminal. In Cursor, open Cursor Settings > Tools &
MCP and choose Connect on minware. In claude.ai, the desktop app, or Cowork, open the plugin's
Connectors tab.

Session context efficiency runs in the minware cloud agent, which saves its result as a minware report.

1. **Choose the target.** It runs for one of: the whole organization (`target: { "objectType": "org" }`), team (`objectType: "team"`; The ids of one or more teams, from list_teams.), person (`objectType: "person"`; The id of one person.). Take the target from the user's question. When the question could mean more than one target, ask the user which one before starting the run; when it names none, use the whole organization.
2. **Choose the dates.** Pick the `timeRange` that fits the question, and use `quarter` when it names none:

   - `recent`: The last two weeks, to the end of yesterday; a new report each day.
   - `quarter`: The last twelve complete weeks; a new report each week.
   - `annual`: The last twelve complete months; a new report each month.

   `list_task_types` gives the dates each range covers today. Give an exact `startDate` and
   `endDate` instead only when the user asks for specific dates.
3. **Start the run.** Call `run_task` with `task: "810993ef-7e12-4a58-8ea5-73656c4bc9cf"`, the target, and the dates.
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
