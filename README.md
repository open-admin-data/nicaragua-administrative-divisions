# Nicaragua Administrative Divisions / Nicaragua



## Overview

| Item | Details |
|------|---------|
| Department | 17 |
| Municipality | 153 |
| Coordinates | ✅ Included (all levels) |
| Formats | JSON, NDJSON, CSV |
| License | CC-BY-4.0 |
| Last Updated | 2026-07-02 |
| Website | [openadmindata.org/ni](https://openadmindata.org/ni/) |
| API | [openadmindata.org/api/ni](https://openadmindata.org/api/ni/) |

## Browse by Department

| # | Department | Municipalitys | Link |
|---|----|----|------|
| 1 | Boaco | 6 | [Browse](divisions/boaco-ni50/) |
| 2 | Carazo | 8 | [Browse](divisions/carazo-ni75/) |
| 3 | Chinandega | 13 | [Browse](divisions/chinandega-ni30/) |
| 4 | Chontales | 10 | [Browse](divisions/chontales-ni65/) |
| 5 | Estelí (Esteli) | 6 | [Browse](divisions/esteli-ni25/) |
| 6 | Granada | 4 | [Browse](divisions/granada-ni70/) |
| 7 | Jinotega | 8 | [Browse](divisions/jinotega-ni10/) |
| 8 | León (Leon) | 10 | [Browse](divisions/leon-ni35/) |
| 9 | Madriz | 9 | [Browse](divisions/madriz-ni20/) |
| 10 | Managua | 9 | [Browse](divisions/managua-ni55/) |
| 11 | Masaya | 9 | [Browse](divisions/masaya-ni60/) |
| 12 | Matagalpa | 13 | [Browse](divisions/matagalpa-ni40/) |
| 13 | Nueva Segovia | 12 | [Browse](divisions/nueva-segovia-ni05/) |
| 14 | Región Autónoma Costa Caribe Norte (Region Autonoma Costa Caribe Norte) | 8 | [Browse](divisions/region-autonoma-costa-caribe-norte-ni91/) |
| 15 | Región Autónoma de la Costa Caribe Sur (Region Autonoma de la Costa Caribe Sur) | 12 | [Browse](divisions/region-autonoma-de-la-costa-caribe-sur-ni93/) |
| 16 | Río San Juan (Rio San Juan) | 6 | [Browse](divisions/rio-san-juan-ni85/) |
| 17 | Rivas | 10 | [Browse](divisions/rivas-ni80/) |

## Data Files

| File | Format | Description |
|------|--------|-------------|
| [all-department.json](data/all-department.json) | JSON | All 17 department records |
| [all-municipality.json](data/all-municipality.json) | JSON | All 153 municipality records |
| [all-flat.json](data/all-flat.json) | JSON | Levels 1-1 flat array |
| [all-flat.ndjson](data/all-flat.ndjson) | NDJSON | Streaming format |
| [all-flat.csv](data/all-flat.csv) | CSV | Spreadsheet format |
| [hierarchy.json](data/hierarchy.json) | JSON | Nested tree |
| [schema.json](data/schema.json) | JSON Schema | Data schema |

## Quick Start

### Python

```python
import json

with open("data/all-department.json", "r", encoding="utf-8") as f:
    data = json.load(f)

for r in data:
    print(f"{r['name']['local']} ({r['name']['en']}) — {r['children_count']['municipality']} municipalitys")
```

### JavaScript

```javascript
import { readFileSync } from "fs";

const data = JSON.parse(readFileSync("data/all-department.json", "utf-8"));
console.log(`Total: ${data.length} departments`);
```

## Schema

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `level` | integer | 1=department, 2=municipality |
| `level_name` | object | Level label (local + English) |
| `name.local` | string | Name in local script |
| `name.en` | string | English name |
| `name.slug` | string | URL-safe slug |
| `parent` | object/null | Parent division reference |
| `ancestors` | array | Full ancestor chain |
| `children_count` | object | Count of children per level |
| `zip_codes` | array | Postal codes (where available) |
| `geo.lat` | string | Latitude (WGS84) |
| `geo.lon` | string | Longitude (WGS84) |

Full schema: [data/schema.json](data/schema.json)

## Hierarchy Browse

```
divisions/{department-slug}/
```

Municipalitys are listed inline in each department's README.

## AI Integration

- [llms.txt](docs/llms.txt) — Quick reference for AI agents
- [llms-full.txt](docs/llms-full.txt) — Summary with per-department links
- [Per-department data](docs/llms-full/) — Full data by department

## Citation

```
Nicaragua Administrative Divisions Dataset (CC-BY-4.0)
URL: https://github.com/open-admin-data/nicaragua-administrative-divisions
```

See [CITATION.cff](CITATION.cff) for machine-readable citation.

## License

- **Data**: [CC-BY-4.0](LICENSE)

## Related

- [Open Admin Data](https://openadmindata.org) — Browse, search and explore administrative divisions for every country
- [open-admin-data](https://github.com/open-admin-data) — GitHub organization with all country repos
- [ListBase](https://www.listbase.org) — Structured reference data for every country
