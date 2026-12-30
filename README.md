# Mumbai Tour - Game Resources

Downloadable game resources for the **Mumbai Tour** Android game.

## Map pack

`map/manifest.json` points at the current map pack (`map/mumbai-map.json`).

| Field | Meaning |
|---|---|
| `version` | Pack format version (matches the app's map support) |
| `file` | File name of the pack in this folder |
| `sha256` | Integrity check performed by the app after download |
| `bytes` | Size of the pack file |
| `attribution` | Required map credit shown in the app |

### What is inside the map pack

- North-up land rows of the Mumbai peninsula and harbour side (`rows`)
- Drivable roads (motorways, trunks, primary, secondary, tertiary) with widths
- Low-poly building plots (footprint, height, colour, style, seed)
- Landmark anchors (Gateway of India, Taj, Marine Drive, Chowpatty, Haji Ali,
  Bandra-Worli Sea Link, CSMT, Nariman Point, Siddhivinayak, Bandstand)
- Tour stops, district names, rail line, Sea Link bridge profile,
  traffic loops and pedestrian paths

### Raw URLs

- Manifest: `https://raw.githubusercontent.com/hpupadhyay/mumbai-tour-resources/main/map/manifest.json`
- Map: `https://raw.githubusercontent.com/hpupadhyay/mumbai-tour-resources/main/map/mumbai-map.json`

## Attribution

Map data copyright OpenStreetMap contributors, available under the
Open Database License (ODbL): https://www.openstreetmap.org/copyright

The pack is produced from OpenStreetMap data by the map builder script in
the Mumbai Tour project (`tools/map-builder/build_map.py`).
