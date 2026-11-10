---
name: project-health
description: "Report the state of one epic (a project, a level-1 ticket) for its manager — whether it is on track (🟢 Green, 🟡 Yellow, 🔴 Red), when it will be done, how fast work is being completed and added, who is working on it and what else is competing for their time, what is left, and which project actions would help — then save it as a minware report for that epic. Use this whenever the user asks about the status, health, progress, forecast, completion date, burn-down, scope creep, staffing or risks of an epic, project, initiative or feature, whether a project is on track or slipping, who is on it or why it slowed down, or wants material for a project status update or a prioritization decision, even when the user does not say \"project health\". It runs for one epic at a time, never for a team or the organization, and declines to run on a standing bucket of work such as a maintenance epic."
---

<!-- This entire file is generated from minware's internal configuration. Edit that configuration rather than this file, which is replaced on each release. -->

# Project health

The project health analysis runs in the minware cloud agent, which saves its result
as a minware report. This skill starts the run, follows it, and walks the user through the
report. It needs the minware connector that comes with this plugin; when its tools are missing,
ask the user to connect it: in Claude Code with `/mcp`, and in claude.ai, the desktop app, or
Cowork from the plugin's Connectors tab.

1. **Find the task.** Call `list_task_types` and take the task whose `slug` is `project-health`.
   Use its `id`, never a remembered one. When no task has that slug, tell the user the
   project health analysis is not available to them and stop.
2. **Choose the target.** This analysis runs for one of: ticket (`objectType: "ticket"`). Take the target from the user's question;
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
   A run can take up to 30 minutes. Never call `run_task` again to
   follow a run.
6. **Present the report.** When the `outcome` is `succeeded`, call `get_report` with the
   `dashboardId`, summarize its headline numbers and its highest-priority actions, and give the
   `dashboardUrl`. Otherwise tell the user the run's `outcome` and `statusReason`.
