# mcbridemusings — Claude Code plugin marketplace

A personal [Claude Code plugin marketplace](https://docs.claude.com/en/docs/claude-code/plugin-marketplaces).

## Install

Add the marketplace once per machine:

```
/plugin marketplace add McBrideMusings/claude-plugins
```

Then install any plugin from it:

```
/plugin install <plugin-name>@mcbridemusings
```

## Plugins

| Plugin | Source | Description |
| --- | --- | --- |
| [`claude-drop`](https://github.com/McBrideMusings/claude-drop) | `McBrideMusings/claude-drop` | Tailscale-backed file fetching across SSH boundaries. |

## Adding a plugin

Each plugin lives in its own repo. To add one to this marketplace, append an
entry to `.claude-plugin/marketplace.json`:

```json
{
  "name": "<plugin-name>",
  "source": { "source": "github", "repo": "McBrideMusings/<plugin-repo>" },
  "description": "..."
}
```

Then commit and push. Users get the new plugin offering on their next
`/plugin marketplace update mcbridemusings` (or whenever Claude Code refreshes
the marketplace cache).
