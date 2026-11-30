---
name: permission-checks
description: "Analyze how often people are stopped to allow or refuse an action while AI coding agents work — permission prompts they answer, and actions a rule or auto mode blocked that they then allow in a typed reply — for the whole organization (broken down by team), one team (by person) or one person, over the past year, the past quarter (the default) or the past two weeks, and turn it into findings with action items that remove the checks nobody reads. It shows the manual permission rate (permission checks for each prompt a person typed), how it changed, and the checks, approvals and denials by kind of tool, tool and shell command, then the findings: tools approved nearly every time that can be allowed outright, allow rules for the safest and most accepted commands of the tools with the most checks, tools refused often, rules that are not shared across a team, and blocked actions that are always allowed in the next prompt, each sized by the checks its action item is expected to remove, with the rule written out and real sessions showing it, and saves it as a minware report. Use this whenever the user asks about permission prompts, permission fatigue, approvals or denials of tool calls, allow lists or deny lists, permission modes, auto mode blocking actions, sandboxing agents, or what to put in Claude Code's permission settings for an organization, team or person, even when the user does not say \"permission check\"."
---

<!-- This entire file is generated from minware's internal configuration. Edit that configuration rather than this file, which is replaced on each release. -->

# Permission checks

Call `get_skill` with `skill: "544a9629-5a54-4ba1-bf27-85927c641fa2"` and follow what it
returns, every time: the instructions change, so never work from a remembered copy.

If `get_skill` is missing, the minware connector is not connected. Ask the user to connect it
(Claude Code: `/mcp`; claude.ai, the desktop app, or Cowork: the plugin's Connectors tab), then
stop.
