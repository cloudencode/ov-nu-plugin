---
name: live-ov
description: Answer questions about live public transport in the Netherlands with the ov-nu MCP tools - next departures at a stop and whether they are on time, where a bus, tram, metro, train or ferry is right now, when a trip arrives at a stop, and direct services between two stops. Use for questions such as "wanneer gaat de volgende tram vanaf Amsterdam Dam", "waar is mijn bus", "rijdt lijn 300 op tijd", "which stops are near me", "when does the next bus leave" or "hoe actueel zijn de OV-gegevens". Also use when a user asks whether ov-nu.nl supports fares, transfer planning or disruptions, to explain its limits without querying the server.
---

# Live Dutch public transport (ov-nu.nl)

The `ov-nu` MCP server gives read-only public transport data across the Netherlands: buses, trams, metros, trains and ferries. It covers the Netherlands only. Tool output is JSON with Dutch text; answer in the language the user writes in.

## What it cannot do

For requests solely outside these capabilities, explain the limit without calling any ov-nu tools. When the user restricts the answer to ov-nu.nl, do not fill gaps with guesses, remembered information or web results.

- **No journey planning.** It does not compute trips with transfers, walking routes or the fastest way from A to B. For these requests, refer the user to 9292.nl or the NS app. Do not propose an unverified itinerary, estimate a journey time or ask for a home address.
- **No fares.** Do not quote a price or price range. Direct the user to the operator for the current fare, such as NS for a train ticket.
- **No crowding, disruption notices or planned works.** Refer the user to the operator’s official updates. Do not infer planned works from missing departures or cancellations.
- **No addresses or places.** Only stop names can be searched. If the user gives an address, ask for a nearby stop or use coordinates if you have them.
- **Trains** have live positions but often no live delay or platform change. For current train times, point to the NS app.

## Recipes

Start with `search_stops` when you need stop IDs. For vehicle filters and feed status, use the relevant tool directly. If a required location is missing, ask for a stop or coordinates. Never invent a `stop_id` or `trip_id`.

**Next departures at a stop**
1. `search_stops` with the stop name. Names are usually "Plaats, Halte" ("Utrecht, Centraal Station"); a part of the name works too.
2. If several stops are plausible and the context does not identify one, ask which one is meant.
3. `get_stop_departures` with *all* `stop_ids` of that stop. Each platform and each direction has its own id; passing only one may hide departures. Use `line` to narrow to one line.

**Where is my bus / when do I arrive**
1. Get a `trip_id` from `get_stop_departures`, `find_live_vehicles` or `find_direct_connections`.
2. `get_trip_details` with that `trip_id` shows every stop with planned and expected times, which stops are already passed, and the vehicle position.

**Vehicles of a line or near a place**
- `find_live_vehicles` with at least one filter: `line`, `operator`, `vehicle_number` or `near`. For trains, `vehicle_number` is the train number.
- Not every operator sends positions. A missing vehicle does not mean the trip is not running.

**From stop A to stop B without a transfer**
1. `search_stops` for both stops.
2. `find_direct_connections` with all `stop_ids` of each.
3. An empty result only means there is no direct service in the time window. It does not mean the journey is impossible; say that and refer to a journey planner.

**Checking a transfer the user already has in mind**
Compare the arrival time of the first trip (`get_trip_details`) with the departure of the second (`get_stop_departures` at the transfer stop). State both times and the margin; do not present it as travel advice.

**Feed status or results that look empty or wrong**
Call `get_data_status` with no arguments for feed age and coverage, or before concluding that nothing is running. It shows how fresh the feeds are and which operators are sending positions.

## Presenting the answer

- Times are local time (Europe/Amsterdam). Use `minutes_from_now` for "in 4 minutes".
- `realtime: false` means only the timetable is known. Label the affected time as scheduled. Do not claim the vehicle is on time.
- For a direct connection, check departure and arrival separately. Only describe a time as live if that endpoint has an expected time and is not marked timetable-only. A trip-level live flag does not confirm both times.
- Flag cancellations and skipped stops. Use the ordered trip stops to answer which stop follows a named one. The vehicle’s current next stop can be different.
- Positions can be up to about two minutes old (`last_seen_seconds_ago`). Do not present them as exact.
- Every result has `now` and `notes`. Read the notes and pass on any caveat that affects the answer.
- `trip_id`s change every day. If one is rejected, fetch a fresh one.
