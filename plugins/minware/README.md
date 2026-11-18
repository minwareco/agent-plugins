# minware plugin for Claude Code

[minware](https://www.minware.com) measures how engineering work gets done, across tickets, code,
and AI coding agents. This plugin connects Claude Code to the minware MCP server and adds skills
that run minware's analyses for you. Each analysis runs in the minware cloud agent and saves its
result as a minware report, which Claude then walks you through.

## Install

```
/plugin marketplace add minwareco/agent-plugins
/plugin install minware@minware
```

Then run `/mcp`, choose `minware`, and sign in with your minware account. You need a minware
account with access to reports.

## Skills

Claude uses these skills on its own when your question calls for one, or you can ask for one by
name (for example, "run minware's data hygiene check for the platform team").

<!-- skills:start -->
- **Data availability** (`/minware:data-availability`): Check what data minware has loaded for the organization — which data sources (tickets, git, AI agent sessions) are connected, how activity has trended over the last year (or three years on request), when each source's data starts and how current it is, and which repos and people actually have records — then save the findings as a minware report and reuse that report instead of re-checking.
- **Data hygiene** (`/minware:data-hygiene`): Check whether the organization, or one team of it, follows the practices that keep its engineering metrics accurate — committing on branches, merging through pull requests, linking code to tickets, and giving tickets estimates, epics, sprints, assignees and an in-progress status — then rate how far each family of metrics can be trusted (🟢 Green, 🟡 Yellow, 🔴 Red) and save it as a minware report that later analyses reuse.
- **Human interventions** (`/minware:human-interventions`): Analyze how often people have to step in while AI coding agents work — answering permission prompts and agent questions, correcting mistakes, redirecting the approach, changing requirements, testing, supplying information, relaying review or CI feedback, or fixing the environment — for one team or one person, over the past year, the past quarter (the default) or the past two weeks, and turn it into findings with action items that would let agents run further on their own.
- **Improvement summary** (`/minware:improvement-summary`): Summarize the findings of minware's improvement reports — human interventions, tool efficiency, session context efficiency and data hygiene — for one team or one person, over the past year, the past quarter (the default) or the past two weeks.
- **Individual contributions** (`/minware:individual-contributions`): Show what each person on one team contributes — their likely role and responsibilities, how many of their working days show recorded activity, the kinds of tickets they complete (by product area, task type, issue type and epic, with hand-offs between people), the code they write and review (by repository and PR type), the tickets they create, and how their work volume and role changed during the period — then save it as a minware report for that team, over the past year (for performance reviews), the past quarter (the default, for strategic planning such as team composition or roadmap planning) or the past two weeks (for manager one-on-ones).
- **Project health** (`/minware:project-health`): Report the state of one epic (a project, a level-1 ticket) for its manager — whether it is on track (🟢 Green, 🟡 Yellow, 🔴 Red), when it will be done, how fast work is being completed and added, who is working on it and what else is competing for their time, what is left, and which project actions would help — then save it as a minware report for that epic.
- **Session context efficiency** (`/minware:session-context-efficiency`): Analyze how much of AI coding agents' cost goes to carrying conversation context — the whole conversation read again on every model request, sessions that run on across several unrelated tasks, prompt-cache rebuilds after breaks, model switches or mid-session changes, heavy starting context from MCP servers, plugins and instruction files, and background work — for the whole organization (broken down by team), one team (by person) or one person, over the past year, the past quarter (the default) or the past two weeks, and turn it into findings with action items that make sessions cheaper.
- **Tool efficiency** (`/minware:tool-efficiency`): Analyze how AI coding agents use their tools — which tool calls slow sessions down (slow tests, builds, hooks, long MCP queries), which fill the conversation with tokens (whole-file reads, verbose command output, large MCP pages), which fail or repeat earlier work, and how widely MCP connectors, skills and subagents are adopted — for the whole organization (broken down by team), one team (by person) or one person, over the past year, the past quarter (the default) or the past two weeks, and turn it into findings with action items that make sessions faster and cheaper and spread the tools that work.
<!-- skills:end -->
- **Map custom integration** (`/minware:map-custom-integration`): Map the records of a custom integration (CSV, JSON or JSONL uploaded from your own system) onto minware's ticket tables with the minware MCP tools, previewing, saving, reading back and reverting the mapping.

## Updates

The skills under `skills/` and the entries between the markers in the list above are generated
from minware's configuration, so they change as the analyses do. The entry after them is
hand-written, in `hand-written-skills/`.
Third-party marketplaces don't update automatically by default: run `/plugin marketplace update
minware`, or turn on auto-update for the marketplace in `/plugin`.

## Support

Email [support@minware.com](mailto:support@minware.com).
