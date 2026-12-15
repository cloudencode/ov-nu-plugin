# ov-nu: live Dutch public transport for AI agents

A Claude Code plugin that connects your agent to the [ov-nu.nl](https://ov-nu.nl) MCP server: live public transport data for the whole of the Netherlands, covering buses, trams, metros, trains and ferries of all operators.

Ask things like:

- "Wanneer gaat de volgende tram vanaf Amsterdam, Dam, en is hij op tijd?"
- "Where are the buses of line 300 right now?"
- "I'm on the next bus from Utrecht Centraal to the Padualaan. What time will it arrive?"
- "Which stops are near 52.0907, 5.1214 and which lines stop there?"

## Install

```
/plugin marketplace add cloudencode/ov-nu-plugin
/plugin install ov-nu@ov-nu-nl
```

No account, API key or local software is needed. The plugin points at the hosted server at `https://ov-nu.nl/api/mcp`.

## What you get

- **MCP server `ov-nu`** with six read-only tools:

  | Tool | What it does |
  | --- | --- |
  | `search_stops` | Find stops by name or near a coordinate |
  | `get_stop_departures` | Upcoming departures at a stop, with live delay and cancellations |
  | `get_trip_details` | Follow one trip stop by stop, with the vehicle position |
  | `find_live_vehicles` | Vehicles running now, by line, operator, vehicle number or location |
  | `find_direct_connections` | Services between two stops without a transfer |
  | `get_data_status` | How fresh the data feeds are |

- **Skill `live-ov`** that tells the agent when to use these tools, in which order, and where their limits are.

## What it is not

It is deliberately not a journey planner. It does not compute transfers, walking routes or fares, and it has no disruption notices. Trains have live positions but often no live delay. Use 9292.nl or the NS app for travel advice.

Tool output is in Dutch. The service is free and rate limited per IP address.

## Using it without the plugin

In Claude on the web, desktop or mobile, add ov-nu.nl from the [connector directory](https://claude.ai/plugins/id/plugin_01P2nLrFtfxktMyT6rH2pZY4?via=directory), or go to Settings → Connectors and search for `ov-nu`. This gives you the same tools, without the `live-ov` skill.

In Claude Code, one command connects the server directly:

```
claude mcp add --transport http ov-nu https://ov-nu.nl/api/mcp
```

## Links

- Documentation: https://ov-nu.nl/mcp
- Privacy policy: https://ov-nu.nl/privacy
- Terms of use: https://ov-nu.nl/voorwaarden
- Support: support@cloudencode.nl

Data comes from NDOV Loket, openOV GTFS-realtime and the OVapi timetable.

## License

The files in this plugin are released under the [MIT License](LICENSE). Use of the hosted server is covered by the [terms of use](https://ov-nu.nl/voorwaarden).
