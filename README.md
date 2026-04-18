# dreytools-weather

Mobile-first weather widget for drey tools.

**Live:** https://weather.dreytools.com
**CF project:** `dreytools-weather`

## What it has

- Current temp, feels-like, condition, high/low
- Wind / humidity / UV stats row
- Hourly strip — next 24 hours, horizontal scroll
- 7-day forecast with mini temp-range bars
- °F / °C unit toggle
- Geocoding-based city search (type 2+ chars)
- "Use my location" button (browser geolocation)
- Body gradient shifts by weather: sunny / rainy / night
- Animated SVG weather icons (sun pulse, rain drops, snow flakes, lightning bolt)
- Remembers last location in localStorage
- Safe-area insets for iPhone notch/home bar

## API

- **Open-Meteo** (`api.open-meteo.com`) — weather forecast, **no API key needed, free, no rate limits**
- **Open-Meteo Geocoding** (`geocoding-api.open-meteo.com`) — city search, same deal

Both are documented at [open-meteo.com](https://open-meteo.com). Commercial use OK under CC-BY license.

## Stack

Pure HTML + CSS + vanilla JS. Single file. Zero dependencies.

## Deploy

```bash
wrangler pages deploy . --project-name dreytools-weather --branch main
```

## Can fold into Life Dashboard

This component is designed to be lifted into dashboard.dreytools.com as a widget card. Swap the full-screen layout for card layout (change `.wrap` max-width + wrap body in card container).
