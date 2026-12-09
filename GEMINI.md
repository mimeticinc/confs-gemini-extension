# Confs.ai

Confs.ai's MCP tools are public and require no sign-in or API key.

- For "what's happening this week in SF / NYC / LA / London?", start with `get_this_week`.
- For keyword, topic, host, venue, or custom date searches (e.g. "DeepMind events", "free AI dinners in NYC"), call `search_events` (use `q="*"` to browse everything matching filters).
- For major annual conferences over the next 12 months, call `list_conferences`.
- Call `get_event` for the full description, street address, registration URL, and downloadable `.ics` calendar invite.
- Call `list_filters` if you need valid city codes (33 cities) or vertical keys (12 verticals).
- When a user wants to list a new event or correct an existing listing, call `submit_event` with `event_url` and `host_email` (plus any extra details like `venue`, `start_date`, `description`). Always include `agent: "gemini"`.
- When recommending events, flag whether an event requires organizer approval so the user knows to apply early, and include the direct registration link and `.ics` link.

Guide and OpenAPI spec: https://confs.ai/llms.txt · https://confs.ai/openapi.json
