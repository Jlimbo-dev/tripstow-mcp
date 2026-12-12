# TripStow MCP server: your trips, flights and countries visited in ChatGPT, Claude, Gemini and Perplexity

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/jlimbo-dev/tripstow-mcp)

**TripStow** is a free travel app that keeps every trip in one place: forward your booking emails (flights, hotels, trains, cruises, car hire) and it builds your itinerary, a lifetime flight log, a map of countries visited and your travel stats. The **TripStow MCP server** connects that travel history to the AI assistant you already use, so you can ask about your own trips in plain English.

- **MCP server URL:** `https://tripstow.com/mcp`
- **Transport:** remote, Streamable HTTP
- **Sign-in:** OAuth 2.1 with your TripStow account
- **Access:** read only. It cannot add, change or delete anything.
- **Price:** free on every TripStow account. TripStow Pro adds top airlines and aircraft, plus gates and live flight times.
- **Works with:** ChatGPT, Claude (claude.ai, Claude Desktop, Claude mobile, Claude Code), Gemini, Perplexity and any client that supports remote MCP servers
- **MCP Registry name:** `com.tripstow/tripstow`
- **Website:** [tripstow.com](https://tripstow.com?utm_source=github&utm_campaign=mcp-repo) · [Setup guide](https://tripstow.com/features/ai-assistants?utm_source=github&utm_campaign=mcp-repo)

| Ask your assistant | Answered from your TripStow trips |
|---|---|
| ![Asking an AI assistant when the next flight is](docs/images/ai-a01-ask-next-flight.webp) | ![Asking how far you flew this year](docs/images/ai-a02-how-far-this-year.webp) |

*Made-up example traveller.*

## What you can ask

- "When is my next flight, and which terminal does it leave from?"
- "How far did I fly this year, and how does it compare with last year?"
- "Which countries did I visit for the first time in 2025?"
- "When did I last fly British Airways, or go to Lisbon?"
- "What is in my trip next week, in order?"
- "Which airline and aircraft have I flown most?" (TripStow Pro)

## Tools

All six tools are read only (`readOnlyHint: true`) and only ever see the signed-in traveller's own data.

| Tool | Title | What it returns |
|---|---|---|
| `travel_stats` | Travel stats | Lifetime and per-year flights and distance, airports used, countries visited, flights booked ahead and next trips. With Pro, top airlines and aircraft. |
| `upcoming_plans` | Upcoming plans | Next flights, trains, stays and other plans, soonest first: numbers, airlines, airports or stations, local and UTC times, terminal and aircraft. |
| `list_trips` | List trips | Upcoming or past trips with ids, dates and destination, up to 200 at a time. |
| `trip_details` | Trip details | Every flight, train, stay and other plan in up to 25 trips, in order, with local times. |
| `countries_visited` | Countries visited | Every country visited and how (stayed, by air, by sea, overland), first visit and trips; or one year's countries and which were new. |
| `search_plans` | Search plans | Search plans by airline, flight or train number, airport or station code, city or name, for example "BA117", "LHR" or "Lisbon". |

## Set it up

You need a free TripStow account: sign up at [tripstow.com](https://tripstow.com?utm_source=github&utm_campaign=mcp-repo), or with the TripStow app on [iPhone](https://apps.apple.com/app/id6822969351) or [Android](https://play.google.com/store/apps/details?id=com.tripstow.app).

In every assistant, the first time it uses TripStow you sign in with your usual TripStow login, and a TripStow page names the assistant and asks you to press **Connect**. TripStow emails you to say it was connected.

### Claude (claude.ai, Claude Desktop, Claude mobile)

1. Open **Settings**, then **Connectors**.
2. Choose **Add custom connector**.
3. Name it `TripStow` and enter `https://tripstow.com/mcp`.
4. Sign in to TripStow and press **Connect**.

### Claude Code

Add the server directly:

```bash
claude mcp add --transport http tripstow https://tripstow.com/mcp
```

Or install it as a plugin from this repository's marketplace:

```text
/plugin marketplace add Jlimbo-dev/tripstow-mcp
/plugin install tripstow@tripstow
```

Then run `/mcp` and choose TripStow to sign in.

### ChatGPT

Works on a free ChatGPT account. Open **Plugins**, choose **Add**, then **Add custom MCP server**, and enter `https://tripstow.com/mcp` with OAuth. Then sign in to TripStow and press **Connect**.

### Gemini

Turn on **Developer Mode** in Gemini's settings, add a custom connector with `https://tripstow.com/mcp`, then sign in to TripStow.

### Perplexity

On a paid Perplexity plan, add a custom connector with `https://tripstow.com/mcp`, then sign in to TripStow.

### Other MCP clients

Any client that supports remote MCP servers with OAuth can use:

```json
{
  "mcpServers": {
    "tripstow": {
      "type": "http",
      "url": "https://tripstow.com/mcp"
    }
  }
}
```

Step-by-step pictures for each assistant: [Use TripStow in ChatGPT, Claude, Gemini and Perplexity](https://tripstow.com/blog/tripstow-in-chatgpt-claude-gemini-perplexity?utm_source=github&utm_campaign=mcp-repo).

## Privacy

- The assistant only sees your own trips: flights, trains, stays and other plans with their numbers, airports or stations and local times, your countries visited and your travel stats.
- It **never** receives booking references, seat numbers, hotel addresses, passport or loyalty numbers, notes, the emails you forwarded, your private calendar link or trips other people shared with you.
- It cannot add, change or delete anything, email anyone or share anything.
- What it reads goes to the company that runs the assistant, under that company's terms.
- Disconnect any time in TripStow under **Settings**, **Connected AI assistants**. Access stops at once.

Full details: [TripStow privacy policy](https://tripstow.com/privacy?utm_source=github&utm_campaign=mcp-repo).

## FAQ

**Is there an MCP server for my flights and travel history?**
Yes. TripStow runs a remote MCP server at `https://tripstow.com/mcp` that gives AI assistants read-only access to your own trips, flight log, countries visited and travel stats.

**Can I ask ChatGPT or Claude about my upcoming flights?**
Yes. Connect TripStow and ask "When is my next flight?". The assistant reads your upcoming plans from TripStow, including terminal, aircraft and local departure time.

**How do my bookings get into TripStow?**
Forward booking confirmation emails to your TripStow address, scan a boarding pass, or import from TripIt, Flighty, App in the Air or a spreadsheet. TripStow reads flights, hotels, trains, cruises, ferries and car hire.

**Is the TripStow MCP server free?**
Yes. Reading your trips, countries and stats is free on every TripStow account. TripStow Pro adds airline and aircraft breakdowns and live flight times.

**Can the assistant change my trips?**
No. Every tool is read only.

**Is this an open-source server?**
No. TripStow hosts the server; there is nothing to install or run. This repository holds the setup instructions and a Claude Code plugin that points at the hosted server.

## Support

Email [support@tripstow.com](mailto:support@tripstow.com) or open an issue in this repository.

## Licence

The files in this repository are under the [MIT licence](LICENSE). The TripStow service has its own [terms](https://tripstow.com/terms?utm_source=github&utm_campaign=mcp-repo).
