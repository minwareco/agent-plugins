---
name: permission-checks
description: "Analyze how often people are stopped to allow or refuse an action while AI coding agents work, at permission prompts and when a rule or auto mode blocks an action, for an organization, team, or person, and turn it into findings with action items, such as allow rules, that remove the checks nobody reads, saved as a minware report. Use this whenever the user asks about permission prompts, permission fatigue, approvals or denials of tool calls, allow lists or deny lists, permission modes, auto mode blocking actions, sandboxing agents, or what to put in Claude Code's permission settings for an organization, team, or person, even when the user does not say \"permission check\"."
---

<!-- This entire file is generated from minware's internal configuration. Edit that configuration rather than this file, which is replaced on each release. -->

# Permission checks

This skill uses the tools of the minware connector. If they are missing, the connector is not
connected: ask the user to connect it (Claude Code: `/mcp`; claude.ai, the desktop app, or Cowork:
the plugin's Connectors tab), then stop.

## What the report covers

The report counts the times people are stopped to allow or refuse an action while AI coding agents
work: permission prompts they answer, and actions a rule or auto mode blocked that they then allow
in a typed reply. It covers the whole organization broken down by team, one team broken down by
person, or one person, and shows:

- the manual permission rate (permission checks for each prompt a person typed) and how it changed;
- the checks, approvals, and denials by kind of tool, tool, and shell command;
- the findings, each sized by the checks its action item is expected to remove, with the rule
  written out and real sessions showing it:
  - tools approved nearly every time, which can be allowed outright;
  - allow rules for the safest and most accepted commands of the tools with the most checks;
  - tools refused often;
  - rules that are not shared across a team;
  - blocked actions that are always allowed in the next prompt.

## The run

Permission checks runs in the minware cloud agent, which saves its result as a minware report.

1. **Choose the target.** It runs for one of: the whole organization (`target: { "objectType": "org" }`), team (`objectType: "team"`; The ids of one or more teams, from list_teams.), person (`objectType: "person"`; The id of one person.). Take the target from the user's question. When the question could mean more than one target, ask the user which one before starting the run; when it names none, use the whole organization.
2. **Choose the dates.** Pick the `timeRange` that fits the question, and use `quarter` when it names none:

   - `recent`: The last two weeks, to the end of yesterday; a new report each day.
   - `quarter`: The last twelve complete weeks; a new report each week.
   - `annual`: The last twelve complete months; a new report each month.

   `list_task_types` gives the dates each range covers today. Give an exact `startDate` and
   `endDate` instead only when the user asks for specific dates.
3. **Start the run.** Call `run_task` with `task: "2e8863e5-e428-4f5e-9f6a-24c9ba1789d9"`, the target, and the dates.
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
