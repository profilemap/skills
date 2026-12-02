# ProfileMap for AI agents

[ProfileMap](https://profilemap.ai) runs synthetic buyer research for online sellers: register a product, pick a market and buyers, start a study, then read how the buyers decided and why.

This repository holds:

- `skills/profilemap-research`: an Agent Skill that teaches an agent to use ProfileMap well (the workflow, good questions, credits, reading results).
- `plugins/profilemap`: a Claude Code plugin with the ProfileMap connection, the skill and slash commands in one install.

The skill works through the ProfileMap connector, a remote MCP server at `https://api.profilemap.ai/mcp`. Your agent signs in with your ProfileMap account.

## Connect

### Claude (claude.ai and Claude Desktop)

Settings → Connectors → Add custom connector: name `ProfileMap`, URL `https://api.profilemap.ai/mcp`. Or open [this link](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ProfileMap&connectorUrl=https%3A%2F%2Fapi.profilemap.ai%2Fmcp).

### Claude Code

```
/plugin marketplace add profilemap/skills
/plugin install profilemap@profilemap
```

The connection alone: `claude mcp add --transport http profilemap https://api.profilemap.ai/mcp`

### Codex

Add to `~/.codex/config.toml`:

```toml
[mcp_servers.profilemap]
url = "https://api.profilemap.ai/mcp"
```

Then sign in with `codex mcp login profilemap`. The skill: `npx skills add profilemap/skills`.

### ChatGPT

In developer mode, add a connector with the URL `https://api.profilemap.ai/mcp`.

### Cursor and other agents

Add a remote MCP server with the URL `https://api.profilemap.ai/mcp` (it signs in with OAuth). The skill: `npx skills add profilemap/skills`.

## What your agent can do

- Register products from a store page, typed details, photos or files.
- Set up a study: the question, the market, the number of buyers, saved buyer templates.
- Show you the credit quote, and start only after you say yes.
- Read the results and the buyers' own words, get improvement proposals, test them, and share a report link.

Credits are bought on the ProfileMap website. One buyer is one credit.

## You stay in control

In ProfileMap, the API page (its Agents tab) lists every connected agent and what it did. You can limit an agent to some workspaces, block it from spending credits, set a daily credit limit, or disconnect it. A team's owners and admins can turn agents off for the whole team.

## Privacy and terms

- Privacy policy: https://profilemap.ai/privacy
- Terms of service: https://profilemap.ai/terms

## Licence

The files in this repository are under the Apache License 2.0 (see LICENSE and NOTICE), copyright MadmanStudio. The licence does not grant permission to use the ProfileMap name or logo. Using the ProfileMap service follows its terms of service.
