<p align="center"><img src="assets/banner.svg" width="100%" alt="Esri UK (ArcGIS Online): 19,778 API endpoints for AI agents. agentpopulation.com."></p>

# Esri UK (ArcGIS Online) API endpoints

**19,778 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Esri_UK_ArcGIS_Online_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 19,778.

Selection rule: rows of one service, `Esri UK (ArcGIS Online)` (https://services.arcgis.com/qHLhLQrcvEnxjtPr); rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-19 and 2026-12-25 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Esri_UK_ArcGIS_Online_API_Endpoints_AgentPopulation_part01.csv.gz` | 19,778 |
| `data/Esri_UK_ArcGIS_Online_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Esri_UK_ArcGIS_Online_API_Services_AgentPopulation.csv` | 1 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| Esri UK (ArcGIS Online) | services.arcgis.com | 19,778 |

## Examples

- [Hours Worked OA](https://services.arcgis.com/qHLhLQrcvEnxjtPr/arcgis/rest/services/HWorked_2011/FeatureServer/4/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Esri UK (ArcGIS Online) · 2026-12-19
- [MSOA2021 Census NM 2022 1](https://services.arcgis.com/qHLhLQrcvEnxjtPr/arcgis/rest/services/SVP_Census_NM_2022_1/FeatureServer/6/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Esri UK (ArcGIS Online) · 2026-12-19
- [MNAE028 Pop Est Male](https://services.arcgis.com/qHLhLQrcvEnxjtPr/arcgis/rest/services/Southwark_Pop_Est_Male/FeatureServer/7/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Esri UK (ArcGIS Online) · 2026-12-25
- [UTLA Hth PHOF Healthcare ASM Male](https://services.arcgis.com/qHLhLQrcvEnxjtPr/arcgis/rest/services/Sport_England_Hth_PHOF_Healthcare_ASM_Male/FeatureServer/3/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Esri UK (ArcGIS Online) · 2026-12-25
- [Rgn Econ Claimants WCAG IS PC](https://services.arcgis.com/qHLhLQrcvEnxjtPr/arcgis/rest/services/Islington_Econ_Claimants_WCAG_IS_PC/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Esri UK (ArcGIS Online) · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 19,778.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
