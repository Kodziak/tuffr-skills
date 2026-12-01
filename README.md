# Tuffr agent skills

Skills that teach an AI agent (Claude Code, Codex, Cursor and [many more](https://skills.sh)) to work with [Tuffr](https://tuffr.app), the iPhone training app for HYROX® and triathlon athletes, through the Tuffr MCP server.

| Skill | What it does |
| --- | --- |
| [`tuffr-mcp`](skills/tuffr-mcp/SKILL.md) | Connects your agent to the Tuffr MCP server and uses its tools to read and change your training plan: sessions, gym logs, watch delivery, weekly review. |
| [`tuffr-coaching`](skills/tuffr-coaching/SKILL.md) | Plans training the Tuffr way: weekly review and next week, training blocks, race week and taper, quick changes. |

## Install

```bash
npx skills add Kodziak/tuffr-skills
```

Or straight from the site: `npx skills add https://tuffr.app`.

## Requirements

- Tuffr Premium. The MCP server is `https://api.tuffr.app/mcp` (Streamable HTTP, OAuth). You approve each connection in the app, under Sources, AI assistants, and choose read only or read and write.
- Strava and Garmin data never reach your agent. More on the [Tuffr MCP page](https://tuffr.app/en/mcp).

These files are mirrored from tuffr.app; changes land there first.

HYROX® is a trademark of HYROX World GmbH; IRONMAN® and 70.3® are trademarks of World Triathlon Corporation. Tuffr is not affiliated with or endorsed by these organisers.
