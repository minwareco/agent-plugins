---
name: data-availability
description: "Check what data minware has loaded for the organization — which data sources (tickets, git, AI agent sessions) are connected, how activity has trended over the last year (or three years on request), when each source's data starts and how current it is, and which repos and people actually have records — then save the findings as a minware report and reuse that report instead of re-checking. Use this whenever the user asks whether data is loaded, connected, synced, ingested, complete or missing, how far back the data goes, which repos/teams/people are covered, why a metric or dashboard looks empty or lower than expected, or before any analysis whose answer depends on data being present. Use it even when the user does not say \"data availability\", and whenever a minware tool returns no rows and you are tempted to conclude that the data does not exist."
---

<!-- This entire file is generated from minware's internal configuration. Edit that configuration rather than this file, which is replaced on each release. -->

# Data availability

Call `get_skill` with `skill: "547d14f6-2e9c-4335-903d-cc6e22379851"` and follow what it
returns, every time: the instructions change, so never work from a remembered copy.

If `get_skill` is missing, the minware connector is not connected. Ask the user to connect it
(Claude Code: `/mcp`; claude.ai, the desktop app, or Cowork: the plugin's Connectors tab), then
stop.
