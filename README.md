# minware agent plugins

Plugins from [minware](https://www.minware.com) for AI agents. Each plugin is a folder under
`plugins/`, and this repository is the marketplace that lists them.

| Plugin | What it does |
| --- | --- |
| [minware](plugins/minware) | Connects the agent to the minware MCP server and adds skills that run minware's analyses of tickets, code, and AI coding agents as minware reports. |

## Install in Claude Code

```
/plugin marketplace add minwareco/agent-plugins
/plugin install minware@minware
```

Each plugin's README covers signing in and what the plugin does.

## Contributing

The plugin manifests, READMEs, license, and icon are written here. The minware plugin's
`skills/` folder and the list of skills in its README are generated from minware's configuration
and rewritten on each release, so a change to a skill is made to the analysis it runs, not here. Hand-written skills are in
`plugins/minware/hand-written-skills/` and the build does not touch them.

## Support

Email [support@minware.com](mailto:support@minware.com) with questions or problems.
