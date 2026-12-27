# Illos skills: illustrations for Claude Code, Cursor and Codex

[![mcptry](https://mcptry.com/badge/dev.illos/illos)](https://mcptry.com/servers/dev.illos/illos) [![Illos illustrations MCP server](https://mcprush.com/badge/illos-illustrations-mcp/compact.svg)](https://mcprush.com/to/illos-illustrations-mcp?ref=badge) [![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/navedux/illos-skills) [![Illos illustrations MCP connector: tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/dev.illos/illos/badges/score.svg)](https://glama.ai/mcp/connectors/dev.illos/illos)

A Claude Code skill for illustrations, also for Cursor, Codex and any agent that reads `SKILL.md` folders. Your coding agent adds animated SVG illustrations to your website or app, in one style across every page. This repo has the free skill and the Illos MCP server.

[Illos.dev](https://illos.dev) makes animated SVG illustrations for product and developer sites, in Shader, HUD, Isometric, Interface and Cybernetics styles, each in light and dark. The free ones can be used commercially, with no account and no credit. Lifetime access adds the full library and the skills that make new illustrations in the same style.

## What it does

Ask your agent for a picture where a page needs one:

> Add an illustration to the empty notifications screen.
> Use Illos Isometric illustrations for the feature sections on the home page.

The `illos-library` skill picks one style for the whole site, finds the illustration that explains each section, and adds it: with one `npx shadcn` command in a React project, or as an SVG file anywhere else.

## Install

**Claude Code** (the skill and the MCP server):

```
/plugin marketplace add navedux/illos-skills
/plugin install illos@illos-dev
```

**Any agent, with the skills CLI** ([skills.sh](https://skills.sh)):

```bash
npx skills add navedux/illos-skills
```

**Cursor:** open Customize, From GitHub Repository, and paste this repo's URL. Or copy `skills/illos-library` into `.cursor/skills/`.

**Codex:** copy `skills/illos-library` into `.agents/skills/` in your project, or `~/.agents/skills/` for every project.

### The MCP server on its own

`https://illos.dev/mcp` (Streamable HTTP, no sign-in) gives any MCP client five tools: `find_illustrations`, `get_illustration` and `list_themes` for illustrations, and `find_resources` and `get_resource` for templates, blocks, components and skills.

```bash
claude mcp add --transport http illos https://illos.dev/mcp
```

Cursor (`~/.cursor/mcp.json`):

```json
{ "mcpServers": { "illos": { "url": "https://illos.dev/mcp" } } }
```

## New illustrations in the same style

When the library doesn't have what a page needs, the [Illos skills](https://illos.dev/skills) teach your agent a style's rules, so it can make new illustrations that match and check each one. They come with [Lifetime access](https://illos.dev/pro).

## Licence

The skill and the files in this repo: MIT. The illustrations: [illos.dev/license](https://illos.dev/license). Free ones need no credit.
