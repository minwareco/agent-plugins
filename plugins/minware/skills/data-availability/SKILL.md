---
name: data-availability
description: "Check what data minware has loaded for the organization — which data sources (tickets, git, AI agent sessions) are connected, how activity has trended over the last year (or three years on request), when each source's data starts and how current it is, and which repos and people actually have records — then save the findings as a minware report and reuse that report instead of re-checking. Use this whenever the user asks whether data is loaded, connected, synced, ingested, complete or missing, how far back the data goes, which repos/teams/people are covered, why a metric or dashboard looks empty or lower than expected, or before any analysis whose answer depends on data being present. Use it even when the user does not say \"data availability\", and whenever a minware tool returns no rows and you are tempted to conclude that the data does not exist."
---

<!-- This entire file is generated from minware's internal configuration. Edit that configuration rather than this file, which is replaced on each release. -->

# Data availability

This skill uses the tools of the minware connector. If they are missing, the connector is not
connected: ask the user to connect it (Claude Code: `/mcp`; claude.ai, the desktop app, or Cowork:
the plugin's Connectors tab), then stop.

Data availability runs in the minware cloud agent, which saves its result as a minware report.

1. **Choose the target.** It covers the whole organization and takes no target: leave `target` out.
2. **Choose the dates.** Pick the `timeRange` that fits the question, and use `quarter` when it names none:

   - `recent`: The last two weeks, to the end of yesterday; a new report each day.
   - `quarter`: The last twelve complete weeks; a new report each week.
   - `annual`: The last twelve complete months; a new report each month.

   `list_task_types` gives the dates each range covers today. Give an exact `startDate` and
   `endDate` instead only when the user asks for specific dates.
3. **Start the run.** Call `run_task` with `task: "547d14f6-2e9c-4335-903d-cc6e22379851"`, the target, and the dates.
   It returns the run already in flight or the report already made for the same target and
   dates when there is one. Pass `forceUpdate: true` only when the user asks for a fresh
   analysis. If `run_task` refuses the task because this account lacks a scope it
   needs, tell the user what it says, and never try to get the result another way.
4. **Follow the run.** Until its `status` is `done`, call `get_task_run` with the
   `runId`, waiting a minute or so between calls, and tell the user what its latest events say.
   A run can take up to 30 minutes. Never call `run_task` again to
   follow a run.
5. **Present the report.** When the `outcome` is `succeeded`, call `get_report` with the
   `dashboardId` for its outline, then with `view: 'sections'` for only the sections that hold
   its headline numbers and its highest-priority actions. Summarize those, and give the
   `dashboardUrl`. Otherwise tell the user the run's `outcome` and `statusReason`.
