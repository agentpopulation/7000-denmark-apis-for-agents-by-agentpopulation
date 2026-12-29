<p align="center"><img src="assets/banner.svg" width="100%" alt="Denmark: 7,028 API endpoints for AI agents. agentpopulation.com."></p>

# Denmark API endpoints

**7,028 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 48 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Denmark_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 7,028.

Selection rule: rows where `country` is `DK` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Denmark_API_Endpoints_AgentPopulation_part01.csv.gz` | 7,028 |
| `data/Denmark_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Denmark_API_Services_AgentPopulation.csv` | 48 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| vandah.miljoeportal.dk | vandah.miljoeportal.dk | 3,361 |
| Aalborg University CAMPUS agreement (ArcGIS Online) | services1.arcgis.com | 431 |
| Aarhus Universitet (ArcGIS Online) | services1.arcgis.com | 421 |
| Sønderborg Kommune (ArcGIS Online) | services5.arcgis.com | 308 |
| Jelling Musikfestival (ArcGIS Online) | services8.arcgis.com | 233 |
| Fra Geografi til værdi (ArcGIS Online) | services.arcgis.com | 203 |
| SkoleGIS (ArcGIS Online) | services1.arcgis.com | 193 |
| Spejdernes Lejr (ArcGIS Online) | services3.arcgis.com | 177 |
| Geoinfo-kursus (ArcGIS Online) | services2.arcgis.com | 140 |
| Aalborg Forsyning (ArcGIS Online) | services6.arcgis.com | 140 |

## Examples

- [INSPIRE - Lightning data from DMI](https://opendataapi.dmi.dk/v2/lightningdata/) · opendataapi.dmi.dk · 2026-12-16
- [Copenhagen 3D City Model WSL25](https://services-eu1.arcgis.com/rlIybMUnGup3xH2v/arcgis/rest/services/Copenhagen_3D_City_Model_WSL25/FeatureServer/29/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Geological Survey of Denmark and Greenland (GEUS) (ArcGIS Online) · 2026-12-19
- [Groen flade](https://services6.arcgis.com/QHir1urgnGYroCLG/arcgis/rest/services/Varmeproducenter_WFL1/FeatureServer/4/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Aalborg Forsyning (ArcGIS Online) · 2026-12-20
- [VanDa station Snogebæk, SV for Kirkerup (70000841)](https://vandah.miljoeportal.dk/api/stations?stationId=70000841&format=json) · vandah.miljoeportal.dk · 2026-12-25
- [VanDa station 33\_24,17 Bvs tryksensor 2m (70003172)](https://vandah.miljoeportal.dk/api/stations?stationId=70003172&format=json) · vandah.miljoeportal.dk · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 7,021, geojson 5, csv 2.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
