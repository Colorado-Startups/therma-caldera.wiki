<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/main/dist/crests/therma-caldera-512.png" alt="Therma Caldera crest: a sky brachiosaur" width="96">

# Therma Caldera Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#E8F9E7","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  COR["Durango, Bayfield, Ignacio<br/>Florida Mesa, San Juan Basin & Pagosa Springs"] --> WEB["Shared region/ build<br/>Colorado-Startups/website"]
  WEB --> HUB["coloradostartups.org/regions/therma-caldera/"]
  WEB --> DOM["thermacaldera.co (pending CF Registrar)<br/>thermamesa.co live until cutover"]
  DOM --> RANK["7 Colorado Startups Regions<br/>98 sq mi (1.03x Silicon Valley)"]
```

[![Map of Therma Caldera](https://coloradostartups.org/maps/therma-caldera.svg)](https://coloradostartups.org/regions/therma-caldera/)

## KPIs & Architecture

| Metric | Value | Source |
| --- | --- | --- |
| Live Hub Page | [`coloradostartups.org/regions/therma-caldera/`](https://coloradostartups.org/regions/therma-caldera/) (`200 OK`; `/regions/therma-mesa/` 301-redirects here) | `Colorado-Startups/website` (`#343`) |
| Standalone Domain | `https://thermacaldera.co` pending Cloudflare Registrar registration; `https://thermamesa.co` stays live until cutover, then 301-redirects keeping path and query | Brand Decision 140 |
| Footprint & Loop | `98 sq mi` (`1.03x` SV, `21.8 mi` span, `8` roads: `Florida Rd`, `CR 234`, `US-160`, `CR 526 and CR 523`, `CR 334`, `CO-151 and CO-172`, `CR 302`, `US-550 and Camino del Rio`) | [`data/therma-caldera-loop.geojson`](https://github.com/Colorado-Startups/therma-caldera/blob/main/data/therma-caldera-loop.geojson) |
| Core & Nearby Cities | Core: `Durango`, `Bayfield`, `Ignacio`. Nearby: `Pagosa Springs`, `Cortez`, `Mancos`, `Dolores`, `Telluride`, `Mountain Village`, `Silverton`, `Ouray`, `Ridgway`, `Rico` | [`AGENTS.md`](https://github.com/Colorado-Startups/therma-caldera/blob/main/AGENTS.md) |
| Visual System | Light-only Brand Prism Meadow (`#75E07C` fill, `#03791F` ink, `#E8F9E7` ground, `#001970` navy floor) | `Colorado-Startups/brand` |
| Site & MCP Build | Shared `region/` build in `Colorado-Startups/website`; this repo exports `data/anchors.json` and `data/therma-caldera-loop.geojson` | Legacy `site/` retired (`#21`) |
| Spend | `$0` extra spend | Free Cloudflare Worker |

## Verified Anchors (`12`)

| Category | Anchors | City / Corridor |
| --- | --- | --- |
| Geothermal (`3`) | **Florida Mesa Enhanced Geothermal Project (SIMCOE LLC)** · **Pagosa Springs Geothermal Heating District** · **Bront Energy** | Florida Mesa · Pagosa Springs · Durango |
| Aerospace & Solar (`2`) | **Agile Space Industries** · **King Energy** | Durango · Animas Valley |
| Apparel & Accelerators (`4`) | **Voormi** · **SCAPE** · **SCAPE Invest** · **Telluride Venture Accelerator** | Pagosa Springs · Durango · Telluride |
| Education & Consulting (`3`) | **Fort Lewis College** · **Southwest Colorado SBDC** · **Ewing School** | Durango |

## Project Board `#26`

Features and improvements live on [Project Board #26](https://github.com/orgs/Colorado-Startups/projects/26); bugs and quick fixes live in [Issues](https://github.com/Colorado-Startups/therma-caldera/issues).

| Order | Priority | Column | Card | Scope |
| ---: | :---: | --- | --- | --- |
| `1` | `P1` | `Next` | Domain Cutover | Cut over `thermacaldera.co` after Cloudflare Registrar registration and 301-redirect `thermamesa.co` |
| `2` | `P2` | `Next` | Directory Expansion | Add verified startups, labs, and community anchors across Durango, Bayfield, and Ignacio |
| `3` | `P2` | `Next` | Corridor Map QA | Verify `98 sq mi` corridor landmarks and Durango, Bayfield, Ignacio map pins |
| `4` | `P3` | `Ideas` | Upstream Counts | Add Southwest Colorado startup events and investor records upstream |
| `5` | `P3` | `Ideas` | MCP Client Recipes | Expand `thermacaldera.co/mcp` client testing and founder prompt recipes |
| `6` | `P1` | `Done` | [`PR #23`](https://github.com/Colorado-Startups/therma-caldera/pull/23) | Renamed `therma-mesa` to `therma-caldera` per Decision 140 |
| `7` | `P1` | `Done` | [`PR #21`](https://github.com/Colorado-Startups/therma-caldera/pull/21) & [`PR #22`](https://github.com/Colorado-Startups/therma-caldera/pull/22) | Retired legacy `site/` after shared `region/` cutover and synced `AGENTS.md` / `CLAUDE.md` |
