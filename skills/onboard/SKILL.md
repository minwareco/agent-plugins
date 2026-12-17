---
name: onboard
description: "Set up minware for a new organization from the coding agent: connect the team's git provider (GitHub, GitLab, Bitbucket or Azure Repos), its ticketing tool (Jira, Linear or Azure Boards, or skip it and hear what that leaves out), and the AI coding agent's telemetry to minware (OpenTelemetry for Claude Code or Codex), checking each connection as it goes and saying which minware reports each source unlocks. Use this when the user asks to set up, onboard to, get started with, or connect a data source to minware, asks what to do after signing up for minware or installing the minware plugin, or wants to add a source they skipped. It picks up from whatever is already connected, so it can be run again at any time. To check what data minware has loaded, or why a report looks empty, use data-availability instead."
---

<!-- This entire file is generated from minware's internal configuration. Edit that configuration rather than this file, which is replaced on each release. -->

# Set up minware

This skill uses the tools of the minware connector. If they are missing, the connector is not
connected: ask the user to connect it, then stop. In Claude Code, run `/mcp` and sign in to minware.
In Codex, run `codex mcp login minware` in a terminal. In Cursor, open Cursor Settings > Tools &
MCP and choose Connect on minware. In claude.ai, the desktop app, or Cowork, open the plugin's
Connectors tab.

This skill walks the user through connecting the organization's data to minware: their git
provider, their ticketing tool, and the telemetry of the coding agent they are using now. Keep
the conversation here; send the user to the browser only for what has to happen there, one step
at a time, and check each step with `list_integrations` before going on. Never ask the user to
paste a token, password or API key into the chat. They go into minware's forms in the browser or
straight into a settings file.

The skill can be run again at any time. Each run starts from what is already connected, so a user
who stopped halfway, restarted their agent, or skipped a source picks up where they left off.

**Asking questions.** Ask each question on its own, with your tool for asking the user a
multiple-choice question when you have one (`AskUserQuestion` in Claude Code), using the choices
given below. That tool adds an "Other" choice itself, so do not add one. Without such a tool, ask
in plain text, one question at a time, list the choices, and say they can name another.

## Prerequisite

Ask, with the choices "Yes" and "No":

> Are you an owner in your organization's minware account? Only an owner can connect sources or
> create the API key that telemetry needs. If you aren't one, you can still read along, but an
> owner will have to run this.

- **No.** Stop, and tell the user: "No problem. Come back and ask me to set up minware again
  once you've connected with your organization's minware owner."
- **Yes.** Go on.

Then call `list_integrations`. It gives the organization the minware connection is signed in to,
as `org` with its `orgName` and `orgId`, and every source already connected.

- **No `org` in the result.** Ask the user to paste the address of any minware page they have
  open. The `orgName` is the part after `/org/` or `/settings/org/`. Without the `orgId`, the
  telemetry step asks for the endpoint instead of building it.
- **Some sources are connected.** Say which, and leave out their questions and steps below. A
  source that is connected but not working (see Checking a connection) is the first thing to fix.

## Two quick questions

Ask these one at a time:

1. **Which git provider does your team use?** Choices: GitHub, GitLab, Bitbucket, Azure Repos.
2. **Which ticketing tool does your team use?** Choices: Jira, Linear, Azure Boards, None.

You know which coding agent you are: Claude Code, Codex or another agent. Do not ask about it,
and do not look in the repository for anything else. After the questions, tell the user, for
Claude Code or Codex: "We'll connect <agent> telemetry at the end." For another agent: "I can't
set up <agent> telemetry yet; at the end I'll show you the other options."

A tool the choices do not list may still be one minware connects: the integrations page lists
every source it supports, under **More** in each section. If it is not there, minware cannot
connect it yet. Say so, and go on to the next step.

## The steps

Number the steps the user actually goes through, from Step 1, leaving out sources already
connected and a ticketing tool of None. Open each step with its line of copy, naming the user's
tool in place of the example.

### Connect git

> Step 1: Connect GitHub. The GitHub data will give you insights and action items to support your
> team's workflow and efficiency.

Give the user the link for their provider, where `<org>` is the `orgName`:

`https://app.minware.com/settings/org/<org>/integrations?addSource=<source>`

with `<source>` one of `github`, `gitlab`, `bitbucket` or `azure-git`. It opens the provider's
connect screen. For GitHub, the screen offers two ways to connect: installing minware's app, or
an access token. Installing the app needs someone who can approve it in GitHub; if the user
cannot, the token is the quicker route (see Access tokens). Tell them to follow it through, then
say when they are done, and check the connection.

### Connect ticketing

> Step 2: Connect Jira. With your GitHub data, Jira data gives you insights and action items on
> predictability, delivery workflow and cost capitalization.

The same link, with `<source>` one of `jira`, `linear` or `azure-tickets`. Jira's connect screen
offers the same choice of an app or an access token as GitHub's. Linear connects with a personal
API key, which its connect screen explains. If the link does not open a connect screen, the user
picks the tool from the Ticketing section of the same page. Check the connection.

If the user chose None, or wants to skip this step, tell them what they will miss:
predictability, workflow and DORA, cost capitalization, and AI ROI. They can add it later by
running this skill again.

### Set up agent telemetry

> Step 3: Set up Claude Code telemetry. Telemetry gives you insights and action items on how your
> team uses AI: session and prompt efficiency, token spend and adoption. Together with GitHub and
> Jira, it also shows AI ROI.

Leave out the last sentence when git or ticketing was skipped.

**Another agent than Claude Code or Codex.** This skill cannot set up its telemetry. Offer an AI
vendor's API from the AI Usage section of the integrations page, or a skip, and name what a skip
misses: the efficiency and token-spend reports, and AI adoption and AI ROI without a vendor's
API. Then go to the wrap-up.

**Claude Code or Codex.** First, in the browser:

1. Open `https://app.minware.com/settings/org/<org>/integrations`, choose **Claude OTel (all
   plans)** or **Codex (Otel)** under AI Usage, and create the integration. Skip this when
   `list_integrations` already lists a `customIntegration` with the `dataFormat`
   `claudecodeotel` or `codexotel`.
2. Open `https://app.minware.com/settings/org/<org>/api-keys` and create a key with the **Data
   Upload (OTel / Custom CSV/JSON)** access. Keep it open; it is shown once.

Call `list_integrations` again for the integration's `customIntegrationId`. The endpoint is
`https://app.minware.com/api/org/<orgId>/customIntegration/<customIntegrationId>/collect`. Without
the `orgId`, ask the user to copy the **OTLP Endpoint URL** from the integration's setup screen
instead.

Tell the user that this sends their prompts, the agent's responses and its tool calls to minware,
which its reports are built from. Then write the settings. Read the file first, change only what
is shown below and keep everything else, and show the user the change before saving it. If the
file already sends telemetry somewhere else, ask before replacing it.

**Claude Code.** In the user's settings, `~/.claude/settings.json` (under `CLAUDE_CONFIG_DIR`
instead when that is set), merge these into `env`:

```json
{
  "env": {
    "CLAUDE_CODE_ENABLE_TELEMETRY": "1",
    "OTEL_EXPORTER_OTLP_ENDPOINT": "<endpoint>",
    "OTEL_EXPORTER_OTLP_HEADERS": "Authorization=Bearer <YOUR_API_KEY>",
    "OTEL_EXPORTER_OTLP_PROTOCOL": "http/json",
    "OTEL_LOGS_EXPORTER": "otlp",
    "OTEL_LOG_ASSISTANT_RESPONSES": "1",
    "OTEL_LOG_TOOL_CONTENT": "1",
    "OTEL_LOG_TOOL_DETAILS": "1",
    "OTEL_LOG_USER_PROMPTS": "1",
    "OTEL_METRICS_EXPORTER": "otlp",
    "OTEL_METRICS_INCLUDE_ENTRYPOINT": "true",
    "OTEL_METRICS_INCLUDE_VERSION": "true",
    "OTEL_TRACES_EXPORTER": "otlp"
  }
}
```

**Codex.** In `~/.codex/config.toml` (under `CODEX_HOME` instead when that is set), set the
`[otel]` table:

```toml
[otel]
environment = "production"
log_user_prompt = true
exporter = { otlp-http = {
  endpoint = "<endpoint>/v1/logs",
  protocol = "json",
  headers = { Authorization = "Bearer <YOUR_API_KEY>" }
} }

metrics_exporter = { otlp-http = {
  endpoint = "<endpoint>/v1/metrics",
  protocol = "json",
  headers = { Authorization = "Bearer <YOUR_API_KEY>" }
} }

trace_exporter = { otlp-http = {
  endpoint = "<endpoint>/v1/traces",
  protocol = "json",
  headers = { Authorization = "Bearer <YOUR_API_KEY>" }
} }
```

Leave `<YOUR_API_KEY>` as it is. Tell the user to open the file, replace `<YOUR_API_KEY>` with the
key they created, save it, restart the agent, and run this skill again. The agent reads the
settings only when it starts.

**Checking it.** On the next run, the integration's `lastDataReceived` is set once data arrives.
If it is still null, ask the user to send the agent a prompt or two, wait a few minutes, and
check again. If it stays null, check that the key in the file is the whole key, with nothing of
the placeholder left, and that the agent was restarted.

## Wrap up

- List the sources connected and the reports they unlock (see What each source unlocks), and
  what any skipped source would add.
- Data shows up in reports after minware's first ingestion of it. `lastIngestedAt` is null until
  the first one; a first sync of a large organization can take a while. The data-availability
  skill checks what has loaded.
- **Claude Code only:** an admin can give the whole team the same telemetry settings through
  Claude Code's managed settings, so each person does not have to run this.
- Say they can run this skill again to add a source or check one.

## What each source unlocks

| Report | Needs |
| --- | --- |
| Session, prompt and token efficiency | Agent telemetry |
| Token spend | Agent telemetry |
| AI adoption | Agent telemetry, or an AI vendor's API |
| AI ROI | Agent telemetry or an AI vendor's API, plus git and ticketing |
| Predictability | Ticketing |
| Workflow and DORA | Git and ticketing |
| Cost capitalization | Git and ticketing |

An AI vendor's API, set up from the AI Usage section of minware's integrations page, gives
adoption but not the efficiency and token-spend reports.

## Checking a connection

Call `list_integrations` and find the entry for the source.

- **Not listed.** The user did not finish the connect screen; ask them to go back to it.
- **`status` is `initializing` or `pending`.** It is still connecting; check again in a minute.
- **`status` is `awaitingApproval`.** An owner of the provider's account has to approve the app
  install. The user can ask that person, or connect with an access token instead (see Access
  tokens).
- **`repositorySelection` is `selectSpecific` with no repositories, or `ticketProjectSelection`
  is `selectSpecific` with no ticket projects.** Nothing is selected, so nothing syncs. Ask the
  user to pick the repositories or projects on the integration in minware.
- **`status` is `disabled` or `expired`, or `error` is set.** Tell the user what it says, and that
  reconnecting from the integrations page fixes most of these.
- **`status` is `active`.** It is connected; go on.

## Access tokens

The GitHub and Jira connect screens offer an access token as well as an app install, and Linear
always uses one. A token needs no one to approve an app. Tell the user, before they choose it:

- A token sees only what the person who created it can see.
- It stops working if that person leaves or the token expires, and the connection then needs a
  new one.
- Some GitHub organizations restrict tokens too, such as by requiring an owner's approval or
  SSO authorization.
- It does not get around minware's rule: only a minware owner can connect a source.

The token goes into minware's form in the browser, never into this chat.
