# HouseSpec for Claude Code

Design a custom house with Claude, check it against local building codes, and export plans for an engineer.

This plugin connects Claude Code to [HouseSpec](https://housespec.ai) and adds a skill that teaches Claude how
to use it well: read the house before changing it, report what really changed, follow refusal hints, and never
invent lot setbacks or limits.

## Install

In Claude Code:

```
/plugin marketplace add tonyramirezlecca/housespec-claude-plugin
/plugin install housespec@housespec
```

The first HouseSpec tool call asks you to sign in to housespec.ai.

## What you get

- The HouseSpec MCP server (`https://housespec.ai/mcp`): projects, rooms, walls, roof, lot, code checks,
  previews and plan exports.
- The `housespec` skill, used when you ask to design a home, edit a floor plan, place a house on a lot, check
  it against building codes, or export plans.

## Without the plugin

Any MCP client can connect directly:

```
claude mcp add --transport http housespec https://housespec.ai/mcp
```

In Claude on the web or desktop: Settings, Connectors, Add custom connector, with the URL
`https://housespec.ai/mcp`.

HouseSpec plans still need review by a licensed structural engineer before permit.
