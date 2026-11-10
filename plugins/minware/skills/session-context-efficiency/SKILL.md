---
name: session-context-efficiency
description: "Analyze how much of AI coding agents' cost goes to carrying conversation context — the whole conversation read again on every model request, sessions that run on across several unrelated tasks, prompt-cache rebuilds after breaks, model switches or mid-session changes, heavy starting context from MCP servers, plugins and instruction files, and background work — for the whole organization (broken down by team), one team (by person) or one person, over the past year, the past quarter (the default) or the past two weeks, and turn it into findings with action items that make sessions cheaper. It shows how context size, cache reads and writes and starting context drive cost and how they changed, then the specific recurring causes, each sized by the cost its action item is expected to save, with an action item and real sessions showing it, and saves it as a minware report. Use this whenever the user asks about agent token usage, context size or context bloat, long or expensive agent sessions, prompt caching or cache misses, when to use /clear or /compact, how much MCP servers or CLAUDE.md cost, or how to make Claude Code cheaper for an organization, team or person, even when the user does not say \"context\"."
---

<!-- This entire file is generated from minware's internal configuration. Edit that configuration rather than this file, which is replaced on each release. -->

# Session context efficiency

The session context efficiency analysis runs in the minware cloud agent, which saves its result
as a minware report. This skill starts the run, follows it, and walks the user through the
report. It needs the minware connector that comes with this plugin; when its tools are missing,
ask the user to connect it: in Claude Code with `/mcp`, and in claude.ai, the desktop app, or
Cowork from the plugin's Connectors tab.

1. **Find the task.** Call `list_task_types` and take the task whose `slug` is `session-context-efficiency`.
   Use its `id`, never a remembered one. When no task has that slug, tell the user the
   session context efficiency analysis is not available to them and stop.
2. **Choose the target.** This analysis runs for one of: organization (`objectType: "org"`), team (`objectType: "team"`), person (`objectType: "person"`). Take the target from the user's question;
   `list_task_types` says what ids each kind takes and where to get them. When the question
   could mean more than one target, or names none and the organization is not one of the
   choices, ask the user which one before starting the run.
3. **Choose the dates.** Pick the `timeRange` that fits the question, and use
   `quarter` when it names none:

   - `recent`: The last two weeks, to the end of yesterday; a new report each day.
   - `quarter`: The last twelve complete weeks; a new report each week.
   - `annual`: The last twelve complete months; a new report each month.

   Give an exact `startDate` and `endDate` instead only when the user asks for specific
   dates.
4. **Start the run.** Call `run_task` with the task's `id`, the target, the dates, and a
   `goal` that states the user's question. It returns the run already in flight or the report
   already made for the same task, target, and dates when there is one. Pass
   `forceUpdate: true` only when the user asks for a fresh analysis.
5. **Follow the run.** Until its `status` is `done`, call `get_task_run` with the
   `runId`, waiting a minute or so between calls, and tell the user what its latest events say.
   A run can take up to 60 minutes. Never call `run_task` again to
   follow a run.
6. **Present the report.** When the `outcome` is `succeeded`, call `get_report` with the
   `dashboardId`, summarize its headline numbers and its highest-priority actions, and give the
   `dashboardUrl`. Otherwise tell the user the run's `outcome` and `statusReason`.
