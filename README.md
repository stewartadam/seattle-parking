# Seattle parking

[![ios](https://github.com/stewartadam/seattle-parking/actions/workflows/ios.yml/badge.svg?branch=main)](https://github.com/stewartadam/seattle-parking/actions/workflows/ios.yml)
[![test](https://github.com/stewartadam/seattle-parking/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/stewartadam/seattle-parking/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/github/license/stewartadam/seattle-parking)](LICENSE)
[![App Store version](https://img.shields.io/itunes/v/6836030651?label=App%20Store)](https://apps.apple.com/us/app/seattle-parking-zones/id6836030651)

**Seattle Parking Zones** is a free iPhone app that tells you where you can park in Seattle, and for how long, using the City of Seattle's own street parking data. Ask Siri while you drive, or look at the map.

<a href="https://apps.apple.com/us/app/seattle-parking-zones/id6836030651"><img src="https://toolbox.marketingtools.apple.com/api/v2/badges/download-on-the-app-store/black/en-us" alt="Download on the App Store" height="40"></a>

## Features

- **Find Parking map**: every street is colored by what you can do there right now. Tap a street to see its rules, or search for an address to look around a destination.
- **Your permit**: add your Restricted Parking Zone permit in Settings and blocks in your zone count as unlimited.
- **Works offline**: the city's data is kept on the phone and refreshed weekly.

## Ask Siri

Answers are kept short because you're probably driving: Siri names only the closest street, and the screen shows the rest. Say:

- **"Parking rules here in Seattle Parking"**: Siri says the rules on the street you're on, for example "free, 2-hour limit without a zone 4 permit", and shows both sides of the block on screen.
- **"Find parking with Seattle Parking"**: Siri says the closest legal spot and offers directions. Add a stay ("for two hours", "overnight", "until a certain time") or a place ("near a place") to narrow it down.

## Privacy

The app is private by design. It downloads the whole city's parking data to the phone, refreshes it weekly and works offline, so your location never leaves your phone. There's no account, no tracking and no server of ours in between. Address search uses Apple Maps. See the [privacy policy](PRIVACY.md).

## Build it yourself

To build and install the app, run its tests, or see every Siri phrase, see [ios/README.md](ios/README.md).

## Data

All parking data comes from the City of Seattle's public ArcGIS services (no API key needed):

- [Parking Categories](https://services.arcgis.com/ZOyb2t4B0UYuYNYH/arcgis/rest/services/Parking_Categories/FeatureServer/0): one record per side of every block, with its category (paid, time limited, RPZ, unrestricted, no parking, carpool), paid hours and hourly rates by time of day, time limit, RPZ zone and weekday peak-hour tow-away windows.
- [Restricted Parking Zones](https://services.arcgis.com/ZOyb2t4B0UYuYNYH/arcgis/rest/services/Restricted_Parking_Zone_Areas/FeatureServer/4): RPZ boundaries with zone name and hours in effect.

Rules are evaluated at the current Seattle time: paid parking outside its hours is reported as free, rush-hour tow-away blocks are excluded while active, and a block that becomes a tow-away zone soon has its usable time capped.

**Known gaps.** The city data doesn't include the hours for most "time limited" blocks or for RPZ visitor limits on individual blocks, so those answers say to check the sign. Temporary no-parking signs, special events and street cleaning aren't covered. Always check the posted signs.

The Seattle Parking Zones app is not affiliated with or endorsed by the City of Seattle.

## AI disclosure

This app, its code and this README were written largely by Claude, Anthropic's AI assistant, with Stewart Adam directing, reviewing and testing the work.
