---
name: live-ov
description: Answer questions about live public transport in the Netherlands with the ov-nu MCP tools - next departures at a stop and whether they are on time, where a bus, tram, metro, train or ferry is right now, when a trip arrives at a stop, and direct services between two stops. Use for questions such as "wanneer gaat de volgende tram vanaf Amsterdam Dam", "waar is mijn bus", "rijdt lijn 300 op tijd", "which stops are near me" or "when does the next bus leave". Not for journeys with transfers, fares or disruptions.
---

# Live Dutch public transport (ov-nu.nl)

The `ov-nu` MCP server gives read-only, live data for all Dutch operators: buses, trams, metros, trains and ferries. It covers the Netherlands only. Tool output is JSON with Dutch text; answer in the language the user writes in.

## What it cannot do

Say so plainly instead of improvising an answer:

- **No journey planning.** It does not compute trips with transfers, walking routes or the fastest way from A to B. Refer the user to 9292.nl or the NS app for that.
- **No fares, crowding, disruption notices or planned works.**
- **No addresses or places.** Only stop names can be searched. If the user gives an address, ask for a nearby stop or use coordinates if you have them.
- **Trains** have live positions but often no live delay or platform change. For current train times, point to the NS app.

## Recipes

Every question starts with `search_stops`, because the other tools need `stop_ids`. Never invent a `stop_id` or `trip_id`.

**Next departures at a stop**
1. `search_stops` with the stop name. Names are usually "Plaats, Halte" ("Utrecht, Centraal Station"); a part of the name works too.
2. If several stops match, ask which one is meant.
3. `get_stop_departures` with *all* `stop_ids` of that stop. Each platform and each direction has its own id; passing only one hides half the departures. Use `line` to narrow to one line.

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

**Results look empty or wrong**
Call `get_data_status` before concluding that nothing is running. It shows how fresh the feeds are and which operators are sending positions.

## Presenting the answer

- Times are local time (Europe/Amsterdam). Use `minutes_from_now` for "in 4 minutes".
- `realtime: false` means only the timetable is known. Say that there is no live information for that trip rather than calling it "on time".
- Positions can be up to about two minutes old (`last_seen_seconds_ago`). Do not present them as exact.
- Every result has `now` and `notes`. Read the notes and pass on any caveat that affects the answer.
- `trip_id`s change every day. If one is rejected, fetch a fresh one.
