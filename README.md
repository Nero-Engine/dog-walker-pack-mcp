# Dog Walker Pack

[![Dog Walker Pack MCP connector](https://glama.ai/mcp/connectors/io.github.Nero-Engine/dog-walker-pack/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.Nero-Engine/dog-walker-pack)

Free tools, with live UK weather and crime lookups, that a UK dog walker's AI assistant uses: walk plans flagged for heat, frost and wind, a dog theft safety plan for the area, walk prices with weekly and monthly totals, plain words rules on council dog limits, livestock, bites, XL Bully dogs and insurance, and checklists.

**Endpoint:** `https://dog-walker-pack.nerolabs.workers.dev/mcp` (MCP, Streamable HTTP)
**Sign-in:** None. No account, no key and no sign-in: add the address and use it.
**How to connect:** https://dog-walker-pack.nerolabs.workers.dev/docs
**Privacy:** https://dog-walker-pack.nerolabs.workers.dev/privacy
**Support:** founder@neroengine.com

## Tools

| Tool | What it does |
|---|---|
| `list_capabilities` | What Dog Walker Pack can do. Lists Dog Walker Pack's tools, the services and default prices, the rules topics, the checklists, the live sources and what it deliberately does not do. |
| `walk_weather_check` | Live walk weather: heat, frost, wind and rain flagged for dogs. Live weather for the next 1 to 7 days at the postcode (MET Norway forecast, whole UK) with each day flagged for walking dogs: heat (20 and 25 degrees, when dogs get heatstroke and pavements burn paws), frost and grit on paws, strong wind and gales in woodla... |
| `walk_area_check` | Live area check: dog theft and vehicle crime near a postcode. Looks up police recorded crime within about a mile of a postcode for the latest month (data.police.uk: England, Wales and Northern Ireland) and counts the crimes that matter to a dog walker: vehicle crime (vans with dogs or kit inside), other theft and thef... |
| `quote_dog_walk` | Dog walk price calculator with weekly and monthly totals. Prices dog walks and visits from the walker's own prices or labelled defaults: each service times quantity, extra dogs from the same home, out of hours (evenings, weekends, bank holidays), a regular customer discount, travel past the free miles, the minimum... |
| `dog_walking_rules` | UK rules for dog walkers: licences, limits, livestock, bites and contracts. Before acting, returns a verdict (allowed, check_first, must_do) for the topic and nation, with what to do step by step, the law in plain words and official sources. |
| `walker_checklist` | Dog walker checklists: meet and greet, every walk, hot days, lost dog, bites. Step by step lists a dog walker follows. |
| `trade_profile` | Check the dog walking business's details. Checks the business's own details (Nero Trade Profile v1: trading name, Companies House number, membership or licence and number such as NarpsUK (National Association of Registered Pet Sitters and Dog Walkers) or Pet Industry Federation (PIF), postcode, con... |

Every tool carries a plain title and the read-only, destructive and open-world hints, so your AI app can ask before anything that changes data.

## Skills

The server also serves ready playbooks over the MCP Skills extension (`skills/list`, `resources/read`), so an AI app that supports skills can follow them:

- **book-a-new-dog-walking-client**: Take a new dog walking enquiry for a UK dog walker from first message to first walk: collect the details, price the walks with weekly and monthly totals, check the council limit on dogs and the area's theft risk, list the meet and greet steps, and write the reply. Use when a dog walker pastes an enquiry or asks to quote or book a new dog.
- **plan-walks-for-the-weather**: Plan a UK dog walker's walks for the coming days around the live forecast: flag hot, frosty, windy and wet days for dogs, move walks to safe times, and draft the message to owners. Use when a dog walker asks about the weather, a heatwave, ice or storms, or wants to tell owners about changed walk times.

## Connect

- **Claude (web or desktop):** Settings, Connectors, Add custom connector, paste the endpoint.
- **ChatGPT:** Settings, Apps and connectors, Advanced settings, switch on Developer mode, then Create, paste the endpoint, No authentication.
- **Claude Code:** `claude mcp add --transport http dog-walker-pack https://dog-walker-pack.nerolabs.workers.dev/mcp`
- **Cline:** add `"dog-walker-pack": { "type": "streamableHttp", "url": "https://dog-walker-pack.nerolabs.workers.dev/mcp" }` under `mcpServers` in cline_mcp_settings.json (see llms-install.md).
- **Gemini CLI:** `gemini extensions install https://github.com/Nero-Engine/dog-walker-pack-mcp`
- **Cursor, VS Code, Windsurf and others:**

```json
{ "mcpServers": { "dog-walker-pack": { "type": "http", "url": "https://dog-walker-pack.nerolabs.workers.dev/mcp" } } }
```

## Try asking

- "Check the walk weather at LS6 3HB for the next 3 days: is it too hot for the dogs?"
- "Price a group walk for 2 dogs from the same home, 5 days a week, as a regular customer."
- "How many dogs can I walk at once and do I need a licence?"

## Good to know

- Built for UK dog walkers and dog walking businesses. Every answer shows its working and sources and lists what the trade must check. The trade doing the work stays responsible for it.
- Free forever: no sign-up, no key, no daily cap, no paid plan.
- Walk prices are indicative defaults labelled in every answer; pass your own price list.
- Weather comes from the MET Norway forecast (CC BY 4.0) and crime from data.police.uk (Open Government Licence), asked live each time.
- Rules checks summarise the Animal Welfare Act 2006, the 2018 animal activities licensing rules, PSPOs, the Dangerous Dogs Act 1991, livestock and countryside law, consumer law and UK GDPR in our own words, with the source named in every answer. Not legal advice.

## Privacy

What is kept, what is never kept, and how to get data deleted: https://dog-walker-pack.nerolabs.workers.dev/privacy. Usage counts log the tool name, time, AI app name, country and a one-way scrambled caller code; never your questions, the answers or IP addresses.

This repository holds the listing only (README and server.json). The server runs at the endpoint above.

Built by Nero Labs (Nero Engine Group Ltd, UK).
