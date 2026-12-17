# minware plugin

[minware](https://www.minware.com) measures how engineering work gets done, across tickets, code,
and AI coding agents. This plugin connects your coding agent (Claude Code, Codex, Cursor, claude.ai,
the Claude desktop app, or Cowork) to the minware MCP server and adds skills that run minware's
analyses. Each analysis runs in minware's cloud agent and saves its result as a minware report,
which your agent then walks you through.

## Install and sign in

You need a minware account with access to reports.

### Claude Code

```
/plugin marketplace add minwareco/agent-plugins
/plugin install minware@minware
```

Then run `/mcp`, choose `minware`, and sign in with your minware account.

### Codex

```
codex plugin marketplace add minwareco/agent-plugins
codex plugin add minware@minware
codex mcp login minware
```

The last command opens a minware sign-in in your browser.

### Cursor

On a Teams or Enterprise plan, a Cursor admin can add the plugin for the whole team:

1. Open [cursor.com/dashboard/plugins](https://cursor.com/dashboard/plugins) and choose
   **Marketplaces**.
2. Choose **New marketplace**, then **Import from a repository**, and enter
   `https://github.com/minwareco/agent-plugins`.

Members then install minware from **Customize** in Cursor.

On a personal plan, until the minware plugin is listed in Cursor's marketplace, install it from
this repository as a local plugin:

```
git clone https://github.com/minwareco/agent-plugins ~/.cursor/plugins/local/minware
```

Then restart Cursor.

Either way, open **Cursor Settings > Tools & MCP** and choose **Connect** on minware. That opens a
minware sign-in in your browser.

### claude.ai, the Claude desktop app, and Cowork

1. Open **Customize > Plugins**.
2. Choose **Add > Add marketplace**, enter `minwareco/agent-plugins`, and add the minware plugin.
3. Open the plugin's **Connectors** tab and connect minware.

## Skills

Your agent uses these skills on its own when your question calls for one, or you can ask for one by
name (for example, "run minware's data hygiene check for the platform team").

<!-- skills:start -->
- **Data availability** (`data-availability`): Check which data sources minware has loaded for the organization (tickets, git, and AI agent sessions), how far back and how current each one is, and which repos and people have records, and save the findings as a minware report that later checks reuse.
  - "Is all of our Jira and GitHub data loaded in minware, and how far back does it go?"
  - "Why does our cycle time dashboard look empty for the last two weeks?"
- **Data hygiene** (`data-hygiene`): Check whether the organization, or one team of it, follows the practices that keep its engineering metrics accurate, such as committing on branches, merging through pull requests, linking code to tickets, and giving tickets estimates, epics, and sprints, then rate how far each family of metrics can be trusted and save it as a minware report that later analyses reuse.
  - "Can we trust our sprint and cycle time metrics? Check our data hygiene."
  - "Which teams aren't linking their pull requests to tickets?"
- **Human interventions** (`human-interventions`): Analyze how often people have to step in while AI coding agents work, such as approving routine steps, correcting mistakes, redirecting the approach, changing requirements, testing, supplying information, relaying review or CI feedback, or fixing the environment, for an organization, team, or person, and turn it into findings with action items that would let agents run further on their own, saved as a minware report.
  - "How often do people on the platform team have to step in while Claude Code works, and why?"
  - "Which corrections do our engineers make to Claude Code most often, and what would prevent them?"
- **Individual contributions** (`individual-contributions`): Show what each person on one team contributes, including their likely role, the tickets they complete and create, the code they write and review, and how their work changed, and save it as a minware report for that team.
  - "Who does what on the payments team, and how has that changed this quarter?"
  - "Give me material for my one-on-ones with each person on my team."
- **Set up minware** (`onboard`): Set up minware for a new organization from the coding agent: connect the team's git provider (GitHub, GitLab, Bitbucket or Azure Repos), its ticketing tool (Jira, Linear or Azure Boards, or skip it and hear what that leaves out), and the AI coding agent's telemetry to minware (OpenTelemetry for Claude Code or Codex), checking each connection as it goes and saying which minware reports each source unlocks.
  - "Help me set up minware and connect our GitHub and Jira."
  - "I just installed the minware plugin. What should I do next?"
- **Permission checks** (`permission-checks`): Analyze how often people are stopped to allow or refuse an action while AI coding agents work, at permission prompts and when a rule or auto mode blocks an action, for an organization, team, or person, and turn it into findings with action items, such as allow rules, that remove the checks nobody reads, saved as a minware report.
  - "Which permission prompts do our engineers approve nearly every time?"
  - "Which allow rules should we roll out to the platform team to cut down on permission prompts?"
- **Session context efficiency** (`session-context-efficiency`): Analyze how much of AI coding agents' cost goes to carrying conversation context, such as sessions that run on across unrelated tasks, prompt-cache rebuilds after breaks or model switches, and heavy starting context from MCP servers, plugins, and instruction files, for an organization, team, or person, and turn it into findings with action items that make sessions cheaper, saved as a minware report.
  - "How much of our Claude Code spend goes to carrying conversation context?"
  - "Are long sessions or our MCP servers making the platform team's agents more expensive?"
- **Tool efficiency** (`tool-efficiency`): Analyze how AI coding agents use their tools, such as which calls slow sessions down (slow tests, builds, hooks, long MCP queries), fill the conversation with tokens (whole-file reads, verbose output, large MCP pages), or fail, and how widely MCP connectors, skills, and subagents are adopted, for an organization, team, or person, and turn it into findings with action items that make sessions faster and cheaper and spread the tools that work, saved as a minware report.
  - "Which tool calls slow down our engineers' Claude Code sessions or fill them with tokens?"
  - "How widely are MCP connectors, skills, and subagents used across the organization?"
<!-- skills:end -->

## Updates

The skills under `skills/` and the list above are generated from minware's configuration, so they
change as the analyses do.
To get the latest version:

- Claude Code: run `/plugin marketplace update minware`, or turn on auto-update for the
  marketplace in `/plugin`.
- Codex: run `codex plugin marketplace upgrade minware`.
- Cursor, from a team marketplace: an admin chooses **Refresh** on the marketplace in Cursor's
  dashboard, or turns on its auto refresh.
- Cursor, as a local plugin: run `git -C ~/.cursor/plugins/local/minware pull`, then restart
  Cursor.

## What this plugin does with your data

The plugin connects only to app.minware.com, through the minware MCP server at
`https://app.minware.com/api/mcp`, which it uses only to read your organization's minware data and
reports and to run analyses. Each analysis runs in minware's cloud agent, in minware's own
infrastructure, acting as you with your access to the organization, and with no web access. The
minware cloud agent (not your own agent) uses Anthropic's API as its model provider. The result is
saved as a minware report in your organization, which every member can see and edit, including a
report about a single team or person, and minware keeps a record of each run, including its prompts,
tool calls, and model responses. For details, see
[minware.com/docs/mcp](https://minware.com/docs/mcp).

## Troubleshooting

### Your agent says the minware connector isn't connected

The plugin adds the minware MCP server, but your agent can't use it until you sign in. In Claude
Code, run `/mcp`, choose `minware`, and sign in. In Codex, run `codex mcp login minware`. In
Cursor, open **Cursor Settings > Tools & MCP** and choose **Connect** on minware. If `minware` isn't
in the list, check that the plugin is installed and enabled: in Claude Code, look in `/plugin` and
then run `/reload-plugins`; in Codex, run `codex plugin list` and then start a new session; in
Cursor, check that minware is installed in **Customize**, or for a local plugin that
`~/.cursor/plugins/local/minware` holds this repository, and restart Cursor.

### Sign-in says there is no minware account

You signed in with an email address that has no minware account. Sign in with the address you use
for minware, or sign up at [minware.com](https://www.minware.com) first, then sign in again: in
Claude Code, run `/mcp`, choose `minware`, and sign in; in Codex, run `codex mcp logout minware`,
then `codex mcp login minware`; in Cursor, sign out of minware in **Cursor Settings > Tools & MCP**
and connect it again.

### Sign-in says your agent was not connected because none of your orgs allow report access

Your account isn't a member of any minware organization that gives it access to reports. Ask an
admin of your organization to add you, then sign in again: in Claude Code, run `/mcp`, choose
`minware`, and sign in; in Codex, run `codex mcp logout minware`, then `codex mcp login minware`;
in Cursor, sign out of minware in **Cursor Settings > Tools & MCP** and connect it again.

### Your agent is reading the wrong organization

A connection reads one organization: the one you chose when you signed in. To switch, sign in again
and choose the other organization. In Claude Code, run `/mcp`, choose `minware`, clear its
authentication, and sign in. In Codex, run `codex mcp logout minware`, then
`codex mcp login minware`. In Cursor, sign out of minware in **Cursor Settings > Tools & MCP** and
connect it again.

### Your agent asks you to sign in again right after you connected

If your organization requires two-factor authentication, minware can end the sign-in the first time
you use the connection, so that you can set it up. In Claude Code, run `/mcp`, choose `minware`, and
sign in again. In Codex, run `codex mcp logout minware`, then `codex mcp login minware`. In Cursor,
sign out of minware in **Cursor Settings > Tools & MCP** and connect it again. You'll be asked to set up two-factor authentication if you haven't already.

### Calls fail with "not a member of the org" or "this organization is disabled"

You were removed from the organization you connected to, or its access to minware was turned off.
Sign in again and choose another organization (in Claude Code, run `/mcp`, choose `minware`,
clear its authentication, and sign in; in Codex, run `codex mcp logout minware`, then
`codex mcp login minware`; in Cursor, sign out of minware in **Cursor Settings > Tools & MCP** and
connect it again), or ask an admin of your organization.

### Your agent can't change your organization's settings, metrics, or users

Connecting lets your agent read and save reports. Reading or changing how your organization's
metrics, settings, and users are set up is open only to owners of the organization, and an owner
is asked to approve that access the first time your agent uses it.

### An analysis is taking a long time

Each analysis runs in the minware cloud agent and can take up to an hour. Your agent checks on the
run about once a minute and tells you what it's doing. The first Human interventions analysis for an
organization takes longer, because it first builds the classifier that labels prompts, which takes
most of an hour on its own.

The run goes on in the cloud if you close your agent. Ask for the same analysis again later, with
the same target and dates, and your agent picks up the run in progress or the report it made.

### An analysis returned a report from earlier

When a report for the same analysis, target, and dates already exists, minware returns it rather
than running the analysis again. Ask for a fresh analysis, for example "run it again with current
data", to start a new run.

### An analysis failed, timed out, or was cancelled

Your agent tells you the reason the run gives. Ask it to run the analysis again. If it fails
again, email support with the analysis you ran and the reason your agent gave.

### An analysis finds no data, or the numbers look wrong

Run **Data availability** to see which data sources minware has loaded for your organization and how
current each one is, and **Data hygiene** to see which metrics can be trusted.

Human interventions, Permission checks, Session context efficiency, and Tool efficiency read the
telemetry that Claude Code sends to minware. Sessions from Codex and other agents are not analyzed
by them yet. If your organization doesn't send Claude Code's telemetry yet, an owner can set it up
by following [Claude Code Agent Telemetry
Integration](https://www.minware.com/docs/integrations/agent-telemetry/claude).

## Contributing

The plugin manifests, README, license, and icon are written here. The `skills/` folder and the
list of skills in this README are generated from minware's configuration and rewritten on each
release, so a change to a skill is made to the analysis it runs, not here.

The plugin's icon is kept in two places, one for Claude's plugin directory and one for the other
tools' manifests, so a new logo replaces both.

## Support

Email [support@minware.com](mailto:support@minware.com).
