# Confs.ai Gemini CLI Extension

Search curated AI, tech, founder, investor, and growth events across 33 cities on [Confs.ai](https://confs.ai), browse marquee conferences, grab `.ics` calendar invites, and submit event listings directly from Gemini CLI. Zero auth required.

## Install

```bash
gemini extensions install https://github.com/mimeticinc/confs-gemini-extension
```

## Slash Commands

- `/confs:week sf ai` — Curated AI events happening this week in San Francisco
- `/confs:search deepmind` — Search events by host, keyword, city, venue, or date
- `/confs:side-events NeurIPS` — Dinners, meetups & afterparties during conference week
- `/confs:conferences ai` — Upcoming flagship conferences
- `/confs:submit` — Submit or update an event listing on Confs.ai

## MCP Tools Included (`https://confs.ai/mcp`)

| Tool | Description |
| --- | --- |
| `get_this_week` | Single-call weekly roundup for any of 33 cities |
| `search_events` | Filter by city, vertical, date shortcut, host, venue, or open-RSVP |
| `find_side_events` | Side events, dinners & afterparties around any major conference |
| `list_conferences` | Browse upcoming multi-day marquee conferences |
| `get_event` | Full event details, street address, registration link & `.ics` invite |
| `list_filters` | All supported cities, verticals, aliases, and date shortcuts |
| `submit_event` | Submit or update an event listing on Confs.ai |

Also exposes MCP Prompts (`plan_my_week`, `lab_and_vc_events`, `submit_my_event`) and Resources (`confs://filters`, `confs://events/{city}/this-week`, `confs://event/{city}/{slug}`, `confs://conferences/{vertical}`).

## Links

- Website: https://confs.ai/agents
- MCP Endpoint: `https://confs.ai/mcp`
- Official MCP Registry: `ai.confs/confs-ai`
- OpenAPI 3.1 Spec: https://confs.ai/openapi.json
- Portable Skill: https://confs.ai/skill.md
