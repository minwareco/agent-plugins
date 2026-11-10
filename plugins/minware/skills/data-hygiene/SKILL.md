---
name: data-hygiene
description: "Check whether the organization, or one team of it, follows the practices that keep its engineering metrics accurate — committing on branches, merging through pull requests, linking code to tickets, and giving tickets estimates, epics, sprints, assignees and an in-progress status — then rate how far each family of metrics can be trusted (🟢 Green, 🟡 Yellow, 🔴 Red) and save it as a minware report that later analyses reuse. Use this whenever the user asks whether people are using tickets, branches, PRs, sprints, epics or estimates consistently, whether the data is clean or hygienic, why a metric looks lower or thinner than expected, or which teams follow the process; and before drawing conclusions from any metric that depends on those practices (cycle time, points, sprint or project completion, PR workflow, per-person work), even when the user does not say \"hygiene\". It presumes the sources are connected; run data-availability first when that is in doubt."
---

<!-- This entire file is generated from minware's internal configuration. Edit that configuration rather than this file, which is replaced on each release. -->

# Data hygiene

This skill runs through the minware connector that comes with this plugin. When its tools are
missing, ask the user to connect it: in Claude Code with `/mcp`, and in claude.ai, the desktop
app, or Cowork from the plugin's Connectors tab.

Call `get_skill` with `skill: "2e96cb93-955f-4c42-b676-9a2752a2ce25"` and follow the instructions it returns. Do this every
time the skill is used, since the instructions change; never work from a remembered copy.
