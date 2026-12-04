# Dog Groomer Pack

[![Dog Groomer Pack MCP connector](https://glama.ai/mcp/connectors/io.github.Nero-Engine/dog-groomer-pack/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.Nero-Engine/dog-groomer-pack)

Free tools, with live UK weather, waste carrier register, planning and crime lookups, that a UK dog groomer's AI assistant uses: heat and dryer safety for the days ahead, a live check that your waste collector is registered, a salon site check, groom prices by size with VAT, plain words rules on vet limits, waste water, matted coats and insurance, and checklists.

**Endpoint:** `https://dog-groomer-pack.nerolabs.workers.dev/mcp` (MCP, Streamable HTTP)
**Sign-in:** None. No account, no key and no sign-in: add the address and use it.
**How to connect:** https://dog-groomer-pack.nerolabs.workers.dev/docs
**Privacy:** https://dog-groomer-pack.nerolabs.workers.dev/privacy
**Support:** founder@neroengine.com

## Tools

| Tool | What it does |
|---|---|
| `list_capabilities` | What Dog Groomer Pack can do. Lists Dog Groomer Pack's tools, the services and default prices, the rules topics, the checklists, the live sources and what it deliberately does not do. |
| `groom_weather_check` | Live weather for groomers: heat and dryer safety, frost and storms. Live weather for the next 1 to 7 days at the salon or van's postcode (MET Norway forecast, whole UK) with each day flagged for grooming: heat at 20 and 25 degrees (cage and box dryers, kennels and vans overheat dogs), frost (van water tanks and pipes freeze... |
| `waste_carrier_check` | Live waste carrier check before handing over hair and salon waste. Before handing dog hair, used products and salon waste to a collector, searches the Environment Agency's live public register of waste carriers, brokers and dealers (England) by registration number (for example CBDU123456) or business name and postcode: whe... |
| `salon_site_check` | Live salon site check: planning limits, flood risk and crime. Before opening or moving a grooming salon, looks up live at the postcode: conservation area, listed building, Article 4 direction and flood risk zone from planning.data.gov.uk (England, councils that publish), and police recorded burglary and vehicle crime ... |
| `quote_groom` | Dog groom price calculator by size with mobile travel and VAT. Prices a groom from the groomer's own prices or labelled defaults: each service times quantity (full grooms by size, bath and brush, puppy intros, de-matting by the 15 minutes, hand stripping by the hour, nails, teeth, flea bath), out of hours, a regular re... |
| `grooming_rules` | UK rules for dog groomers: licences, vet limits, waste, matted coats and terms. Before acting, returns a verdict (allowed, check_first, must_do) for the topic and nation, with what to do step by step, the law in plain words and official sources. |
| `groomer_checklist` | Dog groomer checklists: new client, each groom, dryer safety, end of day, injuries. Step by step lists a dog groomer follows. |
| `trade_profile` | Check the grooming business's details. Checks the business's own details (Nero Trade Profile v1: trading name, Companies House number, membership or licence and number such as Pet Industry Federation (PIF), including the British Dog Groomers' Association or City and Guilds dog grooming qualifica... |

Every tool carries a plain title and the read-only, destructive and open-world hints, so your AI app can ask before anything that changes data.

## Skills

The server also serves ready playbooks over the MCP Skills extension (`skills/list`, `resources/read`), so an AI app that supports skills can follow them:

- **book-a-dog-groom**: Take a dog grooming enquiry for a UK groomer: collect the dog's size, coat and health, price the groom with de-matting and extras, check the weather for dryer safety on the day, and write the reply. Use when a groomer pastes an enquiry or asks to quote or book a groom.
- **set-up-salon-waste-properly**: Set a UK dog grooming salon or van up to handle hair, salon waste and bath water lawfully: check the collector is a registered waste carrier, keep the transfer notes, and route waste water to the foul sewer. Use when a groomer asks about bins, hair disposal, waste collection or where bath water can go.

## Connect

- **Claude (web or desktop):** Settings, Connectors, Add custom connector, paste the endpoint.
- **ChatGPT:** Settings, Apps and connectors, Advanced settings, switch on Developer mode, then Create, paste the endpoint, No authentication.
- **Claude Code:** `claude mcp add --transport http dog-groomer-pack https://dog-groomer-pack.nerolabs.workers.dev/mcp`
- **Cline:** add `"dog-groomer-pack": { "type": "streamableHttp", "url": "https://dog-groomer-pack.nerolabs.workers.dev/mcp" }` under `mcpServers` in cline_mcp_settings.json (see llms-install.md).
- **Gemini CLI:** `gemini extensions install https://github.com/Nero-Engine/dog-groomer-pack-mcp`
- **Cursor, VS Code, Windsurf and others:**

```json
{ "mcpServers": { "dog-groomer-pack": { "type": "http", "url": "https://dog-groomer-pack.nerolabs.workers.dev/mcp" } } }
```

## Try asking

- "Is it too hot for cage dryers at LS6 3HB this week?"
- "Price a full groom for a medium Cockapoo with 30 minutes of de-matting and a nail clip, regular customer."
- "Is my waste collector a registered waste carrier?"

## Good to know

- Built for UK dog groomers and grooming salons. Every answer shows its working and sources and lists what the trade must check. The trade doing the work stays responsible for it.
- Free forever: no sign-up, no key, no daily cap, no paid plan.
- Groom prices are indicative defaults labelled in every answer; pass your own price list.
- Weather comes from the MET Norway forecast (CC BY 4.0), planning data from planning.data.gov.uk and crime from data.police.uk (Open Government Licence), and the waste carrier register from the Environment Agency, asked live each time.
- Rules checks summarise animal activities licensing, the Veterinary Surgeons Act 1966, the waste duty of care, health and safety law, the Dangerous Dogs Act 1991, consumer law and planning use rules in our own words, with the source named in every answer. Not legal advice.

## Privacy

What is kept, what is never kept, and how to get data deleted: https://dog-groomer-pack.nerolabs.workers.dev/privacy. Usage counts log the tool name, time, AI app name, country and a one-way scrambled caller code; never your questions, the answers or IP addresses.

This repository holds the listing only (README and server.json). The server runs at the endpoint above.

Built by Nero Labs (Nero Engine Group Ltd, UK).
