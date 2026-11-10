---
name: human-interventions
description: "Analyze how often people have to step in while AI coding agents work — answering permission prompts and agent questions, correcting mistakes, redirecting the approach, changing requirements, testing, supplying information, relaying review or CI feedback, or fixing the environment — for one team or one person, over the past year, the past quarter (the default) or the past two weeks, and turn it into findings with action items that would let agents run further on their own. It shows the overall intervention rate, waiting and token cost, how they changed, and the breakdown by kind of intervention, then the specific recurring causes, each sized by the interventions, waiting and token cost its action item is expected to remove, with an action item and three real sessions showing the events that led up to it and why the action would have prevented it, and saves it as a minware report. Use this whenever the user asks about agent interventions, the human intervention rate, how autonomous their coding agents are, why people keep correcting or babysitting an agent, how much time agents spend waiting on people, permission prompt fatigue, what to put in CLAUDE.md or allow lists, or how to get more out of Claude Code for a team or person, even when the user does not say \"intervention\"."
---

<!-- This entire file is generated from minware's internal configuration. Edit that configuration rather than this file, which is replaced on each release. -->

# Human interventions

This skill runs through the minware connector that comes with this plugin. When its tools are
missing, ask the user to connect it: in Claude Code with `/mcp`, and in claude.ai, the desktop
app, or Cowork from the plugin's Connectors tab.

Call `get_skill` with `skill: "dcca9a0a-514d-4af5-a0ff-17f6fbb5c9b8"` and follow the instructions it returns. Do this every
time the skill is used, since the instructions change; never work from a remembered copy.
