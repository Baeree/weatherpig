# weatherpig

Snout for the sky. Terminal weather forecast, defaults to Cabot VT, or pass any US zipcode.

## Usage

```sh
weatherpig          # Cabot, VT
weatherpig 05401    # Burlington, VT (any 5-digit zipcode)
```

Shows current conditions, today hour-by-hour, and a 7-day outlook: temps, precipitation %, rainfall totals, WMO condition names, and an ascii precip bar.

## Dependencies

- `bash`, `curl`, `jq`, `python3`

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/Baeree/weatherpig/main/weatherpig -o ~/.local/bin/weatherpig
chmod +x ~/.local/bin/weatherpig
```

(adjust `~/.local/bin` to wherever your PATH points — or just drop it in `~/bin`)

## Data

- Forecast: [Open-Meteo](https://open-meteo.com) — free, no API key
- Geocoding: zippopotam.us → Open-Meteo → Nominatim fallback chain
