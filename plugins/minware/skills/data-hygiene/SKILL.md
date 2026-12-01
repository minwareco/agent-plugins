---
name: data-hygiene
description: "Check whether the organization, or one team of it, follows the practices that keep its engineering metrics accurate, such as committing on branches, merging through pull requests, linking code to tickets, and giving tickets estimates, epics, and sprints, then rate how far each family of metrics can be trusted and save it as a minware report that later analyses reuse. Use this whenever the user asks whether people use tickets, branches, PRs, sprints, epics, or estimates consistently, whether the data is clean or hygienic, why a metric looks lower or thinner than expected, or which teams follow the process, and before drawing conclusions from any metric that depends on those practices, such as cycle time, points, sprint or project completion, PR workflow, or per-person work, even when the user does not say \"hygiene\"."
---

<!-- This entire file is generated from minware's internal configuration. Edit that configuration rather than this file, which is replaced on each release. -->

# Data hygiene

This skill uses the tools of the minware connector. If they are missing, the connector is not
connected: ask the user to connect it (Claude Code: `/mcp`; claude.ai, the desktop app, or Cowork:
the plugin's Connectors tab), then stop.

## What the report covers

The report checks whether the organization, or one team of it, follows the practices that keep its
engineering metrics accurate:

- committing on branches;
- merging through pull requests;
- linking code to tickets;
- giving tickets estimates, epics, sprints, assignees, and an in-progress status.

It then rates how far each family of metrics can be trusted (🟢 Green, 🟡 Yellow, 🔴 Red), and later
analyses reuse it. It presumes the data sources are connected: when that is in doubt, run the
data-availability skill first.

## The run

Data hygiene runs in the minware cloud agent, which saves its result as a minware report.

1. **Choose the target.** It runs for one of: the whole organization (`target: { "objectType": "org" }`), team (`objectType: "team"`; The ids of one or more teams, from list_teams.). Take the target from the user's question. When the question could mean more than one target, ask the user which one before starting the run; when it names none, use the whole organization.
2. **Choose the dates.** Pick the `timeRange` that fits the question, and use `quarter` when it names none:

   - `recent`: The last two weeks, to the end of yesterday; a new report each day.
   - `quarter`: The last twelve complete weeks; a new report each week.
   - `annual`: The last twelve complete months; a new report each month.

   `list_task_types` gives the dates each range covers today. Give an exact `startDate` and
   `endDate` instead only when the user asks for specific dates.
3. **Start the run.** Call `run_task` with `task: "2e96cb93-955f-4c42-b676-9a2752a2ce25"`, the target, and the dates.
   It returns the run already in flight or the report already made for the same target and
   dates when there is one. Pass `forceUpdate: true` only when the user asks for a fresh
   analysis. If `run_task` refuses the task because this account lacks a scope it
   needs, tell the user what it says, and never try to get the result another way.
4. **Follow the run.** Until its `status` is `done`, call `get_task_run` with the
   `runId`, waiting a minute or so between calls, and tell the user what its latest events say.
   A run can take up to 45 minutes. Never call `run_task` again to
   follow a run.
5. **Present the report.** When the `outcome` is `succeeded`, call `get_report` with the
   `dashboardId` for its outline, then with `view: 'sections'` for only the sections that hold
   its headline numbers and its highest-priority actions. Summarize those, and give the
   `dashboardUrl`. Otherwise tell the user the run's `outcome` and `statusReason`.
