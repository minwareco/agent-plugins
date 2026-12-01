---
name: human-interventions
description: "Analyze how often people have to step in while AI coding agents work, such as approving routine steps, correcting mistakes, redirecting the approach, changing requirements, testing, supplying information, relaying review or CI feedback, or fixing the environment, for an organization, team, or person, and turn it into findings with action items that would let agents run further on their own, saved as a minware report. Use this whenever the user asks about agent interventions, the human intervention rate, how autonomous their coding agents are, why people keep correcting or babysitting an agent, what to put in CLAUDE.md, or how to get more out of Claude Code for an organization, team, or person, even when the user does not say \"intervention\". For permission prompts and allow lists, use permission-checks instead."
---

<!-- This entire file is generated from minware's internal configuration. Edit that configuration rather than this file, which is replaced on each release. -->

# Human interventions

This skill uses the tools of the minware connector. If they are missing, the connector is not
connected: ask the user to connect it (Claude Code: `/mcp`; claude.ai, the desktop app, or Cowork:
the plugin's Connectors tab), then stop.

## What the report covers

The report counts the times people have to step in while AI coding agents work: approving routine
steps, correcting mistakes, redirecting the approach, changing requirements, testing, supplying
information, relaying review or CI feedback, or fixing the environment. It covers the whole
organization broken down by team, one team broken down by person, or one person, and shows:

- the overall intervention rate and how it changed;
- the interventions by kind and by cause;
- the findings: the specific recurring causes, each sized by the interventions its action item is
  expected to remove, with an action item and three real sessions showing the events that led up to
  it and why the action would have prevented it.

## Before the run

This analysis reads the labels of the organization's `promptIntent` classifier, which the
classifier-builder task builds and keeps. Check that the organization has it before starting
the run: call `list_reports` with `skillName: "classifier-builder"` and
`tags: ["classifier:promptIntent"]`.

- **A report is listed.** The classifier exists; go on to the run. Never start a classifier
  run to refresh it: new events are labeled as the analysis reads them.
- **No report is listed.** Tell the user that the classifier has to be built first and that a
  build takes most of an hour. Build it as below, and go on to the run once its `outcome` is
  `succeeded`.

### Building the classifier

Give `inputs: { "classifierKey": "promptIntent" }` and nothing else: leave `request` out.

Classifier builder runs in the minware cloud agent and takes no dates.

1. **Choose the target.** It runs for the whole organization: pass `target: { "objectType": "org" }`.
2. **Give the inputs.** Pass `inputs` by name. When these instructions say which inputs to give, give exactly those and leave the rest out; otherwise take them from the user's request:

   - `request` (optional): What to do, in free text: the classifier to create and what it should label, a change to one, a question about one, or something to remember for later runs. Name the classifier by its key when it has one. Leave it out to create or refresh the classifier classifierKey names.
   - `classifierKey` (optional): The key of the classifier the run is about: the name of the computed property that outputs its label, such as promptIntent, from an earlier run or a global template classifier.
   - `classifyFrom` (optional): The first day the classifier labels events from, as YYYY-MM-DD. Omitted, a new classifier covers the last 91 days and an existing one keeps its start. Moving an existing classifier's start earlier labels every event from the new day again.
   - `keepPreviousResults` (optional): Whether a change to an existing classifier keeps the labels events already have (true, the default when omitted) or labels every event from its start again (false), which costs more and changes what earlier periods report.
3. **Start the run.** Call `run_task` with `task: "f51ed119-5b10-4459-ac40-d79e2f6fb291"`, the target, and the inputs.
   Every call starts a run, and a call is refused while another run of the task for the same
   target is in flight. If `run_task` refuses the task because this account lacks a scope it
   needs, tell the user what it says, and never try to get the result another way.
4. **Follow the run.** Until its `status` is `done`, call `get_task_run` with the
   `runId`, waiting a minute or so between calls, and tell the user what its latest events say.
   A run can take up to 60 minutes. Never call `run_task` again to
   follow a run.
5. **Check the outcome.** When the `outcome` is not `succeeded`, tell the user the run's
   `outcome` and `statusReason`, and stop.

## The run

Human interventions runs in the minware cloud agent, which saves its result as a minware report.

1. **Choose the target.** It runs for one of: the whole organization (`target: { "objectType": "org" }`), team (`objectType: "team"`; The ids of one or more teams, from list_teams.), person (`objectType: "person"`; The id of one person.). Take the target from the user's question. When the question could mean more than one target, ask the user which one before starting the run; when it names none, use the whole organization.
2. **Choose the dates.** Pick the `timeRange` that fits the question, and use `quarter` when it names none:

   - `recent`: The last two weeks, to the end of yesterday; a new report each day.
   - `quarter`: The last twelve complete weeks; a new report each week.
   - `annual`: The last twelve complete months; a new report each month.

   `list_task_types` gives the dates each range covers today. Give an exact `startDate` and
   `endDate` instead only when the user asks for specific dates.
3. **Start the run.** Call `run_task` with `task: "dcca9a0a-514d-4af5-a0ff-17f6fbb5c9b8"`, the target, and the dates.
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

## Working with the report

The report is built around its findings: the recurring causes of interventions, each with an
action item. Read it with `get_report` for its outline, then with `view: "sections"` for only
the sections a question needs; never read the whole report at once.

- A report whose first text starts with the heading `# Not analyzed` could not be made. Tell
  the user why, as it says, and stop.
- `# Overview` has the headline table, with a **Current** row and an **After Addressing All
  Findings** row (the intervention rate, the interventions, and the human prompts and
  decisions they are a share of), and a sentence or two on what changed over the period.
- `# Findings` has one row per finding: its key (`F.1`, …), the finding, its action item, the
  kinds of intervention it covers, the interventions its action item is expected to remove,
  its status (`New`, `Existing` or `Resolved`) and its priority (`🔴 High`, `🟡 Medium` or
  `🟢 Low`).
- `# Finding Details` has a section per finding, under its key and title, with its
  description, action item, impact and example sessions. The caveats follow the last one.

**Present it.** Give the two rows of the headline table, what changed, and the high-priority
findings with their action items, then the `dashboardUrl`. Then ask which finding the user
wants to look into.

**Answer from the report first.** For a question about a finding, read that finding's section
under Finding Details and answer from its description, impact and example sessions, naming the
finding by its key. For what the numbers leave out or how far to trust them, read the caveats.
The labels are approximate, by rule for decisions and by a language model for typed prompts,
so a count is an estimate of many events and one example proves nothing about the rest.

**A number the report does not have** (another breakdown, one person of a team, a week by week
trend) is a new query, not a new run. Read the Definition and Labels sections of the
classifier's report, which `list_reports` gives with `skillName: "classifier-builder"` and
`tags: ["classifier:promptIntent"]`, for the ids of the Human Intervention Rate metric and of
the Prompt Intent properties and for what each label means. Then call `get_metric` with that
metric over the report's dates, filtered to the report's target and broken down as the question
asks, and `get_items` for the sessions behind a number. Say that such a figure comes from a
query made now and is not in the report.

**Acting on an action item.** When the user asks to carry one out, such as adding an
instruction to a `CLAUDE.md`, write the change from the finding's action item and example
sessions and show it to the user before making it.

**Another target or other dates** is another run: start again from the first step. Pass
`forceUpdate: true` only when the user asks for the same analysis to be made again.
