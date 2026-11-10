---
name: data-availability
description: "Check what data minware has loaded for the organization — which data sources (tickets, git, AI agent sessions) are connected, how activity has trended over the last year (or three years on request), when each source's data starts and how current it is, and which repos and people actually have records — then save the findings as a minware report and reuse that report instead of re-checking. Use this whenever the user asks whether data is loaded, connected, synced, ingested, complete or missing, how far back the data goes, which repos/teams/people are covered, why a metric or dashboard looks empty or lower than expected, or before any analysis whose answer depends on data being present. Use it even when the user does not say \"data availability\", and whenever a minware tool returns no rows and you are tempted to conclude that the data does not exist."
---

<!-- This entire file is generated from minware's internal configuration. Edit that configuration rather than this file, which is replaced on each release. -->

# Data availability

The data availability analysis runs in the minware cloud agent, which saves its result
as a minware report. This skill starts the run, follows it, and walks the user through the
report. It needs the minware connector that comes with this plugin; when its tools are missing,
ask the user to connect it: in Claude Code with `/mcp`, and in claude.ai, the desktop app, or
Cowork from the plugin's Connectors tab.

1. **Find the task.** Call `list_task_types` and take the task whose `slug` is `data-availability`.
   Use its `id`, never a remembered one. When no task has that slug, tell the user the
   data availability analysis is not available to them and stop.
2. **Choose the target.** This analysis covers the whole organization and takes no target: leave `target` out.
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
   A run can take up to 30 minutes. Never call `run_task` again to
   follow a run.
6. **Present the report.** When the `outcome` is `succeeded`, call `get_report` with the
   `dashboardId`, summarize its headline numbers and its highest-priority actions, and give the
   `dashboardUrl`. Otherwise tell the user the run's `outcome` and `statusReason`.
