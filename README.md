# Mumbai Tour - Game Resources

Downloadable game resources for the **Mumbai Tour** Android game.

The app reads the root `manifest.json` on every launch. Each listed resource is
downloaded only when it is missing on the device or when its `version` /
`sha256` changed, verified by SHA-256 and stored on the device. After the first
online launch everything listed here works offline; new or updated files go
live for players on their next launch without an app update.

## Root manifest (`manifest.json`)

| Field | Meaning |
|---|---|
| `schema` | Manifest format (currently `2`) |
| `resources` | List of downloadable resources |

Each resource entry:

| Field | Meaning |
|---|---|
| `id` | Stable folder id on the device (`map`, `models`, `audio`, ...) |
| `type` | `map` is installed into the 3D world; other types are data/assets for future features |
| `name` | Shown to the player while downloading |
| `version` | Integer, raise it whenever the file changes |
| `path` | File path inside this repository |
| `sha256` | Integrity check performed by the app after download |
| `bytes` | Size of the file (used for the progress bar) |
| `attribution` | Required credit shown in the app |

## Map pack

`map/mumbai-map.json` is the real Mumbai map built from OpenStreetMap.
`map/manifest.json` is the legacy single-map manifest kept for older app
builds.

### What is inside the map pack

- North-up land rows of the Mumbai peninsula and harbour side (`rows`)
- Drivable roads (motorways, trunks, primary, secondary, tertiary) with widths
- Low-poly building plots (footprint, height, colour, style, seed)
- Landmark anchors (Gateway of India, Taj, Marine Drive, Chowpatty, Haji Ali,
  Bandra-Worli Sea Link, CSMT, Nariman Point, Siddhivinayak, Bandstand)
- Tour stops, district names, rail line, Sea Link bridge profile,
  traffic loops and pedestrian paths

### Raw URLs

- Manifest: `https://raw.githubusercontent.com/hpupadhyay/mumbai-tour-resources/main/manifest.json`
- Map: `https://raw.githubusercontent.com/hpupadhyay/mumbai-tour-resources/main/map/mumbai-map.json`

## Adding a new resource

1. Put the file in a folder named after its id (for example `models/` or `audio/`).
2. Add an entry to `resources` in the root `manifest.json` with the new
   `version`, `sha256`, `bytes` and `path`.
3. Commit and push to `main`. Installed apps pick it up on the next launch.

The map pack is produced from OpenStreetMap data by the map builder script in
the Mumbai Tour project (`tools/map-builder/build_map.py
--resources-manifest ../manifest.json`).

## Attribution

Map data copyright OpenStreetMap contributors, available under the
Open Database License (ODbL): https://www.openstreetmap.org/copyright
