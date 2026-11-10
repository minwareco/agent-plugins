---
name: improvement-summary
description: "Summarize the findings of minware's improvement reports — human interventions, tool efficiency, session context efficiency and data hygiene — for one team or one person, over the past year, the past quarter (the default) or the past two weeks. It reuses each report when a recent one exists and runs the task when not, then shows how many open findings each report has by priority with their estimated token spend and session time savings per year, an estimate of the combined savings of fixing them all, and for each report its headline numbers, its high-priority findings, a short summary and a link to it, and saves it as a minware report. Use this whenever the user asks for an overview of what to improve, a summary of the findings or action items across these reports, how much a team or person would save by acting on them, or a starting point before reading the individual reports, even when the user does not say \"summary\"."
---

<!-- This entire file is generated from minware's internal configuration. Edit that configuration rather than this file, which is replaced on each release. -->

# Improvement summary

This skill runs through the minware connector that comes with this plugin. When its tools are
missing, ask the user to connect it: in Claude Code with `/mcp`, and in claude.ai, the desktop
app, or Cowork from the plugin's Connectors tab.

Call `get_skill` with `skill: "f6248774-ec96-43f8-bd96-0a947586ad26"` and follow the instructions it returns. Do this every
time the skill is used, since the instructions change; never work from a remembered copy.
