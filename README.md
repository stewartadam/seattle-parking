# Seattle parking

[![ios](https://github.com/stewartadam/seattle-parking/actions/workflows/ios.yml/badge.svg?branch=main)](https://github.com/stewartadam/seattle-parking/actions/workflows/ios.yml)
[![test](https://github.com/stewartadam/seattle-parking/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/stewartadam/seattle-parking/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/github/license/stewartadam/seattle-parking)](LICENSE)
[![App Store version](https://img.shields.io/itunes/v/6836030651?label=App%20Store)](https://apps.apple.com/us/app/seattle-parking-zones/id6836030651)

**Seattle Parking Zones** is a free iPhone app that tells you where you can park in Seattle, and for how long, using the City of Seattle's own street parking data. Ask Siri while you drive, or look at the map.

<a href="https://apps.apple.com/us/app/seattle-parking-zones/id6836030651"><img src="https://toolbox.marketingtools.apple.com/api/v2/badges/download-on-the-app-store/black/en-us" alt="Download on the App Store" height="40"></a>

- **"Parking rules here in Seattle Parking"**: Siri says the rules on the street you're on, for example "free, 2-hour limit without a zone 4 permit", and shows both sides of the block on screen.
- **"Find parking with Seattle Parking"**: Siri says the closest legal spot and offers directions. Add a stay ("for two hours", "overnight", "until a certain time") or a place ("near a place") to narrow it down.
- **Find Parking map**: every street is colored by what you can do there right now. Tap a street to see its rules, or search for an address to look around a destination.
- **Your permit**: add your Restricted Parking Zone permit in Settings and blocks in your zone count as unlimited.

Answers are kept short because you're probably driving: Siri names only the closest street, and the screen shows the rest.

The app is private by design. It downloads the whole city's parking data to the phone, refreshes it weekly and works offline, so your location never leaves your phone. There's no account, no tracking and no server of ours in between. Address search uses Apple Maps. See the [privacy policy](PRIVACY.md).

Build it yourself, run its tests, and see every Siri phrase in [ios/README.md](ios/README.md).

## Data

All parking data comes from the City of Seattle's public ArcGIS services (no API key needed):

- [Parking Categories](https://services.arcgis.com/ZOyb2t4B0UYuYNYH/arcgis/rest/services/Parking_Categories/FeatureServer/0): one record per side of every block, with its category (paid, time limited, RPZ, unrestricted, no parking, carpool), paid hours and hourly rates by time of day, time limit, RPZ zone and weekday peak-hour tow-away windows.
- [Restricted Parking Zones](https://services.arcgis.com/ZOyb2t4B0UYuYNYH/arcgis/rest/services/Restricted_Parking_Zone_Areas/FeatureServer/4): RPZ boundaries with zone name and hours in effect.

Rules are evaluated at the current Seattle time: paid parking outside its hours is reported as free, rush-hour tow-away blocks are excluded while active, and a block that becomes a tow-away zone soon has its usable time capped.

**Known gaps.** The city data doesn't include the hours for most "time limited" blocks or for RPZ visitor limits on individual blocks, so those answers say to check the sign. Temporary no-parking signs, special events and street cleaning aren't covered. Always check the posted signs.

## Optional: self-hosted server

The repository also holds the small Node server that the app grew out of (`src/`). The app doesn't need it. It answers the same questions over a REST API and MCP, which is handy for an iOS Shortcut, a custom ChatGPT, Claude or any other MCP client. There's no public instance, so you run your own.

| Client | How | Location |
| --- | --- | --- |
| **Siri Shortcut** | An iOS Shortcut calls the REST API | Phone GPS, automatic |
| **ChatGPT** (voice or text) | A custom GPT Action (`/openapi.json`) or an MCP connector (`/mcp`) | You say where you are ("I'm at Broadway and Pine") |
| **Claude / any MCP client** | MCP over Streamable HTTP at `/mcp` | Address or coordinates |

Setup guides: [Siri Shortcut](docs/siri-shortcut.md) · [ChatGPT](docs/chatgpt.md)

The server queries the city's data live for each request, and geocodes spoken addresses with the ArcGIS World Geocoder. The app uses a Swift port of the same rules (`ios/SeattleParking/Parking/`), so if you change the rules in `src/parking.js`, make the same change there.

### API

```
GET /api/here?lat=47.6239&lon=-122.3145
GET /api/here?address=Broadway%20and%20Pine
GET /api/nearby?lat=47.6239&lon=-122.3145&minMinutes=180&freeOnly=true
```

| Param | Endpoints | Meaning |
| --- | --- | --- |
| `lat`, `lon` | both | Location. Or use `address` instead. |
| `address` | both | Place in words; Seattle is assumed. |
| `permitZone` | both | Your RPZ permit zone, so blocks in that zone count as unlimited. |
| `minMinutes` | nearby | Only places where you can stay at least this long. |
| `freeOnly` | nearby | Only places that are free right now. |
| `radiusMeters` | nearby | Search radius, default 500, max 1500. |
| `limit` | nearby | Number of results, default 3, max 10. |
| `format=text` | both | Return just the spoken sentence as plain text. |

JSON responses always include `speech`. `/api/nearby` results also carry `distanceMeters`, `direction`, `point` and a walking-directions `mapsUrl`.

MCP tools (`POST /mcp`): `parking_rules_here` and `find_nearest_parking`, with the same parameters.

### Running it

From source:

```sh
npm install
npm test
API_KEY=some-long-random-string npm start   # listens on $PORT, default 3000
```

Or with Docker:

```sh
docker build -t seattle-parking .
docker run -d -p 3000:3000 -e API_KEY=some-long-random-string seattle-parking
```

Then put it behind HTTPS (see below) and use that address and the same `API_KEY` in your Siri Shortcut or ChatGPT setup.

Siri and ChatGPT need to reach it over public HTTPS, so deploy it somewhere: the included `Dockerfile` runs on Fly.io, Render, Google Cloud Run, Azure Container Apps and similar. For a quick test from your phone, `npx cloudflared tunnel --url http://localhost:3000` gives you a temporary HTTPS URL.

Environment variables:

- `API_KEY`: if set, every request except `/`, `/healthz` and `/openapi.json` needs it, as an `X-API-Key` header, `Authorization: Bearer …`, or `?key=` (for MCP clients that only take a URL). Set this on any public deployment.
- `PORT`: listen port (default 3000).
- `PUBLIC_URL`: the public base URL to advertise in `/openapi.json` (defaults to the request's host).
