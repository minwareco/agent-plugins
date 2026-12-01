---
name: individual-contributions
description: "Show what each person on one team contributes, including their likely role, the tickets they complete and create, the code they write and review, and how their work changed, and save it as a minware report for that team. Use this whenever the user asks who does what on a team, how work is divided among its members, what each person's role or focus is, who works in which repositories, who reviews code, whether some kinds of work always land on the same person, who would be missed if someone left, how a team's roles changed recently, or how evenly a team shares bugs, support, infrastructure, or feature work, or wants material for performance reviews, team composition, roadmap planning, or one-on-ones, even when the user does not say \"individual contributions\". It runs for one team at a time, never for the whole organization."
---

<!-- This entire file is generated from minware's internal configuration. Edit that configuration rather than this file, which is replaced on each release. -->

# Individual contributions

This skill uses the tools of the minware connector. If they are missing, the connector is not
connected: ask the user to connect it (Claude Code: `/mcp`; claude.ai, the desktop app, or Cowork:
the plugin's Connectors tab), then stop.

## What the report covers

For each person on one team, the report shows:

- their likely role and responsibilities;
- how many of their working days show recorded activity;
- the kinds of tickets they complete, by product area, task type, issue type, and epic, with
  hand-offs between people;
- the code they write and review, by repository and PR type;
- the tickets they create;
- how their work volume and role changed during the period.

Choose the dates for what the report is for: the past year (`annual`) for performance reviews, the
past quarter (`quarter`, the default) for strategic planning such as team composition or roadmap
planning, or the past two weeks (`recent`) for manager one-on-ones.

## The run

Individual contributions runs in the minware cloud agent, which saves its result as a minware report.

1. **Choose the target.** It runs for one of: team (`objectType: "team"`; The ids of one or more teams, from list_teams.). Take the target from the user's question. When the question could mean more than one target, or names none, ask the user which one before starting the run.
2. **Choose the dates.** Pick the `timeRange` that fits the question, and use `quarter` when it names none:

   - `recent`: The last two weeks, to the end of yesterday; a new report each day.
   - `quarter`: The last twelve complete weeks; a new report each week.
   - `annual`: The last twelve complete months; a new report each month.

   `list_task_types` gives the dates each range covers today. Give an exact `startDate` and
   `endDate` instead only when the user asks for specific dates.
3. **Start the run.** Call `run_task` with `task: "0bfda20f-b899-48b3-b3dd-0e08e957759f"`, the target, and the dates.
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
