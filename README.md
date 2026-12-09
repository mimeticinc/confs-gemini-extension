# Confs.ai for Gemini CLI

Connects [Gemini CLI](https://github.com/google-gemini/gemini-cli) to [Confs.ai](https://confs.ai/events/ai): a curated, daily-updated calendar of AI, tech, founder, investor and growth events across 33 cities, plus major annual conferences.

## Install

```bash
gemini extensions install https://github.com/mimeticinc/confs-gemini-extension
```

No sign-in or API key is required. Once installed, ask Gemini things like:

- "What AI events are happening in San Francisco this week?"
- "Find free founder dinners in NYC this weekend that don't require approval."
- "Are there any Google DeepMind or Anthropic events coming up in SF?"
- "List upcoming AI and security conferences in 2027."
- "Submit my event https://lu.ma/my-event (host@company.com) to Confs.ai."

## Included MCP tools, prompts & resources

- **Tools:** `get_this_week`, `search_events`, `list_conferences`, `get_event`, `list_filters`, `submit_event`
- **Prompts:** `plan_my_week`, `lab_and_vc_events`, `submit_my_event`
- **Resources:** `confs://filters`, `confs://events/{city}/this-week`, `confs://event/{city}/{slug}`, `confs://conferences/{vertical}`

Endpoint: `https://confs.ai/mcp` · Descriptor: `https://confs.ai/.well-known/mcp.json` · OpenAPI: `https://confs.ai/openapi.json`

## License

MIT
