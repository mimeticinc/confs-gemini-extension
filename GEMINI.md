# Confs.ai MCP Extension for Gemini CLI

You have live, zero-auth access to [Confs.ai](https://confs.ai) via the `confs-ai` MCP server (`https://confs.ai/mcp`).

## Available Tools
- `get_this_week` — Fast single-call roundup of events happening this week in a city (e.g. `sf`, `nyc`, `london`, `paris`, `tokyo`, `austin`, `seattle`, `boston`, `miami`, `la`, `singapore`, and 22 more).
- `search_events` — Search curated AI, tech, crypto, bio, robotics, security, and growth events with filters for `city`, `vertical`, `q`, `when` (`today`, `tomorrow`, `this-week`, `this-weekend`, `next-week`, `this-month`), `host`, `venue`, `no_approval`, and `type` (`event` | `conference`).
- `find_side_events` — Look up a major conference (NeurIPS, GTC, RSA, Consensus, Dreamforce) and list curated side events, dinners, and afterparties during conference week.
- `list_conferences` — Upcoming marquee multi-day conferences (NeurIPS, ICML, GTC, SXSW, etc.) across verticals.
- `get_event` — Full event description, street address, hosts, registration link, and RFC 5545 `.ics` calendar URL.
- `list_filters` — Canonical list of all 33 cities, 9 verticals, aliases, and date shortcuts.
- `submit_event` — Submit a new event or update an existing listing on Confs.ai (always confirm details with the user first).

## Slash Commands
- `/confs:week [city] [vertical]` — Plan your week in any city
- `/confs:search <query>` — Search events across 33 cities
- `/confs:side-events <conference>` — Day-by-day side events & dinners around any major conference
- `/confs:conferences [vertical]` — Browse upcoming flagship conferences
- `/confs:submit <details>` — Submit or update an event listing

## Guidelines
- Always include direct registration URLs and `.ics` links when showing events.
- Call out when an event requires approval so the user applies early.
- When the user asks about major lab or VC events (DeepMind, OpenAI, Anthropic, Sequoia, a16z, etc.), use `search_events` with `host` or `q`.
