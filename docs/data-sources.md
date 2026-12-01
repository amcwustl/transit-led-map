# Data sources

All live data comes from the OneBusAway Puget Sound API, operated by Sound Transit. One
service covers both King County Metro buses and Link trains.

Base URL: `https://api.pugetsound.onebusaway.org/api/where/`

API reference: <https://developer.onebusaway.org/api/where>

## Calls used

| Call | Used for |
|---|---|
| `stops-for-route/{routeId}.json?includePolylines=true` | Route shapes and the ordered stops for each direction. Fetched once and cached. |
| `trips-for-route/{routeId}.json?includeStatus=true` | Live vehicle positions, direction, next stop and schedule deviation |
| `arrivals-and-departures-for-stop/{stopId}.json` | Predicted arrival times at one stop |

Every call takes a `key` parameter.

## Route ids

| Line | Route id |
|---|---|
| King County Metro Route 45 | `1_100225` |
| RapidRide E Line | `1_102615` |
| Link 1 Line | `40_100479` |
| Link 2 Line | `40_2LINE` |

The prefix is the agency: `1` is King County Metro, `40` is Sound Transit.

## Finding your stop id

Each screen needs the id of one stop and the direction (0 or 1) that serves it. Both
go in `config.toml`.

1. Fetch the stops for the route:

   ```
   curl "https://api.pugetsound.onebusaway.org/api/where/stops-for-route/1_100225.json?key=TEST"
   ```

2. In the response, `data.entry.stopGroupings` has one group per direction. The group's
   `id` is the direction, and its `stopIds` are in travel order.
3. Look up each id's name in `data.references.stops` and pick yours. The two sides of
   the same street have different ids, one in each direction's list.

The example ids in `config.example.toml`:

| Screen | Stop | Stop id | Direction |
|---|---|---|---|
| Route 45, toward UW | NW 85th St & 15th Ave NW | `1_35600` | 1 |
| Route 45, toward Loyal Heights | NW 85th St & 15th Ave NW | `1_37081` | 0 |
| E Line, toward Downtown | Aurora Ave N & N 46th St | `1_75408` | 1 |
| Link, southbound | Westlake | `40_1108` | 0 |

## API keys and rate limits

- The shared `TEST` key works but is heavily rate limited and returns HTTP 429 when
  pushed. With it, space calls at least 1.5 seconds apart, retry on 429, and refresh
  live data no more than every 30 seconds.
- A personal key is free. Sound Transit's
  [Open Transit Data page](https://www.soundtransit.org/help-contacts/business-information/open-transit-data-otd)
  explains how to request one: email them a contact name, an email address and your
  agreement to the data terms.
- Put the key in `config.toml`, or set the `OBA_KEY` environment variable. Never commit
  it.
- Cache route shapes on disk. They rarely change, and refetching them on every start
  is the quickest way to hit the rate limit.

## Pitfalls

- **`trips-for-route` returns more than the route.** It includes trips on other routes
  (interlined buses, and 2 Line trains in a 1 Line query) and schedule-only trips with
  no vehicle. Keep a trip only if its route matches, its status is `predicted`, and its
  `phase` is `in_progress`.
- **A direction's shape can arrive as several polylines.** Northbound Link is split in
  two, so keeping only the longest piece drops half the line. Keep them all, and treat
  each as a separate piece: a vehicle should not glide from the end of one to the start
  of another.
- **Some pieces retrace a stretch already drawn.** Skip those or the line doubles up.
- **Stale data looks live.** If the API has been unreachable for a few minutes, show
  that instead of leaving vehicles frozen in place.

## Other sources

- King County Metro publishes a raw GTFS-realtime vehicle feed that needs no key:
  `https://s3.amazonaws.com/kcm-alerts-realtime-prod/vehiclepositions.pb`. It covers
  every Metro bus in protobuf form. Not used here, because OneBusAway also covers Link
  and returns JSON.
- Shorelines were downloaded once from OpenStreetMap through the Overpass API and
  simplified into a small file of outlines. The Overpass server requires a User-Agent
  header and may need a few retries.

## Attribution

Transit scheduling, geographic and real-time data provided by permission of King
County. Shoreline data © OpenStreetMap contributors, available under the Open Database
License.
