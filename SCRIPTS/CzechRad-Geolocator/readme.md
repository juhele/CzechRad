# CzechRad-Geolocator

Batch reverse-geocoding tool that extracts the list of unique municipalities visited along **CzechRad** / **bGeigie** (`$CZRDD`, `$BNRDD`, `$BMRDD`) GPS/radiation `.LOG` tracks using OpenStreetMap [Nominatim](https://nominatim.org/).

*This Python script was created primarily for first responders (paramedics, firefighters, police) who do not have time to record the towns they have driven through.*

<img src="CzechRad-Geolocator_001.png" alt="CzechRad-Geolocator in terminal window">

<img src="CzechRad-Geolocator_002.png" alt="CzechRad-Geolocator generated CSV file">

Uses Python 3 standard library only — no external dependencies required.

**Download:** [CzechRad-Geolocator_script.zip (9.83 kB)](https://github.com/juhele/CzechRad/blob/main/SCRIPTS/CzechRad-Geolocator/CzechRad-Geolocator_script.zip)

## Features

- **Worldwide NMEA support**: Parses valid GPS fixes (`A`) from `.LOG` / `.log` files across all hemispheres and filters out invalid/zero coordinates.
- **Distance-based sampling**: Samples track points by Haversine distance (default `1000 m`) instead of fixed line intervals, avoiding redundant lookups when stationary.
- **Automatic flight filtering**: Skips airborne/flight segments by speed (`> 250 km/h`) and altitude (`> 5500 m`) by default while keeping ground legs before takeoff and after landing (configurable or disableable via `--include-flights`).
- **Smart local / English naming**:
  - Preserves local municipality names whenever they use the Latin script (including diacritics, e.g. `Wien`, `Győr`, `Komárno`, `Łódź`).
  - Automatically switches to the English name for non-Latin scripts (Cyrillic, Greek, CJK, Arabic, etc., e.g. `Kyiv`, `Athens`, `Seoul`).
- **Persistent disk cache & polite rate limiting**: Caches grid cells (`~500 m`) in `nominatim_cache.json`, respects Nominatim's `1 req/s` usage policy, retries transient HTTP/network errors with backoff, and saves progress incrementally after each file (safe to interrupt with `Ctrl+C`).
- **Database-ready CSV output**: Writes semicolon-delimited CSV (`;`) with unique comma-separated municipalities in route order:
  ```csv
  file;municipalities
  20120704_upload_car_l.LOG;Komárno, Iža, Patince
  20120705_upload_car_l.LOG;Komárno, Moča, Radvaň nad Dunajom, Patince, Iža
  ```

## Usage

1. Place your `.LOG` files into the `data/` subfolder next to `CzechRad-Geolocator.py`.
2. Run the script from a terminal (or launch `CzechRad-Geolocator.desktop` on Linux):

```bash
python3 CzechRad-Geolocator.py
```

The output is written to `metadata_municipalities.csv`.

### Useful CLI options

```bash
python3 CzechRad-Geolocator.py --help
```

| Option | Default | Description |
| :--- | :--- | :--- |
| `--input-dir PATH` | `./data` | Folder containing `.LOG` / `.log` files |
| `--output PATH` | `./metadata_municipalities.csv` | Output CSV path |
| `--cache PATH` | `./nominatim_cache.json` | Persistent JSON cache file |
| `--sample-meters N` | `1000` | Minimum sampling distance along track (m) |
| `--grid-deg N` | `0.005` | Cache grid size in degrees (`~500 m`) |
| `--sleep SEC` | `1.15` | Minimum delay between Nominatim requests (s) |
| `--max-speed-kmh N` | `250` | Skip points faster than this (`0` = disabled) |
| `--max-alt-m N` | `5500` | Skip points above this altitude in meters (`0` = disabled) |
| `--include-flights` | off | Disable all flight filtering |
| `--user-agent STR` | `CzechRad-Geolocator/1.4 ...` | Custom HTTP `User-Agent` (please set your own contact email for heavy use per [Nominatim Usage Policy](https://operations.osmfoundation.org/policies/nominatim/)) |
| `--limit N` | `0` | Process at most `N` files (`0` = all; handy for quick tests) |

## Authors & License

- **Authors**: Jan Helebrant & Antigravity (Google DeepMind AI Assistant)
- **License**: Dual-licensed under the **MIT License** or **CC0 1.0 Universal (Public Domain)** — choose whichever fits your needs.
- **Disclaimer**: Provided in good faith in the hope that it will be useful, **"AS IS"**, without warranty of any kind. Map & municipality data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors.
