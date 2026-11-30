---
name: human-interventions
description: "Analyze how often people have to step in while AI coding agents work — approving routine steps, correcting mistakes, redirecting the approach, changing requirements, testing, supplying information, relaying review or CI feedback, or fixing the environment — for the whole organization (broken down by team), one team (by person) or one person, over the past year, the past quarter (the default) or the past two weeks, and turn it into findings with action items that would let agents run further on their own. It shows the overall intervention rate, how it changed, and the breakdown by kind and cause of intervention, then the specific recurring causes, each sized by the interventions its action item is expected to remove, with an action item and three real sessions showing the events that led up to it and why the action would have prevented it, and saves it as a minware report. Use this whenever the user asks about agent interventions, the human intervention rate, how autonomous their coding agents are, why people keep correcting or babysitting an agent, what to put in CLAUDE.md, or how to get more out of Claude Code for an organization, team or person, even when the user does not say \"intervention\". Permission prompts and allow lists are the permission-checks task's, not this one's."
---

<!-- This entire file is generated from minware's internal configuration. Edit that configuration rather than this file, which is replaced on each release. -->

# Human interventions

Call `get_skill` with `skill: "22b3c600-d48f-4205-b1fa-d1b0e8b6cd7c"` and follow what it
returns, every time: the instructions change, so never work from a remembered copy.

If `get_skill` is missing, the minware connector is not connected. Ask the user to connect it
(Claude Code: `/mcp`; claude.ai, the desktop app, or Cowork: the plugin's Connectors tab), then
stop.
