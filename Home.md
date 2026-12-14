<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.0.0/dist/crests/therma-mesa-512.png" alt="Therma Mesa crest: a sky brachiosaur" width="96">

# Therma Mesa Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#E8F9E7","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  COR["Durango, Bayfield, Ignacio<br/>Florida Mesa, San Juan Basin & Pagosa Springs"] --> ASTRO["Astro 7 Static Site<br/>+ Worker /mcp (10 Tools)"]
  CS["coloradostartups.org<br/>daily sync-cs-data.yml"] -.-> COR
  ASTRO --> DOM["thermamesa.co<br/>HTTP/2 200 (DNSSEC Active)"]
  DOM --> RANK["#6 of 6 Colorado Startups Regions<br/>98 sq mi (1.03x Silicon Valley)"]
```

[![Map of Therma Mesa](https://coloradostartups.org/maps/therma-mesa.svg?v=98-sq-mi)](https://coloradostartups.org/regions/therma-mesa/)

## 📊 KPIs & Live Rank (`#6 of 6`)

| Metric | Value | Source |
| --- | --- | --- |
| Live Domain | [`https://thermamesa.co`](https://thermamesa.co) (`HTTP/2 200`, `0` `noindex`) | Cloudflare Worker |
| Footprint & Loop | `98 sq mi` (`1.03x` SV, `21.8 mi` span, `8` roads, `319` vertices: `Florida Rd`, `CR 234`, `US-160`, `CR 526 and CR 523`, `CR 334`, `CO-151 and CO-172`, `CR 302`, `US-550 and Camino del Rio`) | [`website#260`](https://github.com/Colorado-Startups/website/pull/260) / [`PR #14`](https://github.com/Colorado-Startups/therma-mesa/pull/14) |
| Core & Nearby Cities | Core: `Durango`, `Bayfield`, `Ignacio` · Nearby: `Pagosa Springs`, `Cortez`, `Mancos`, `Dolores`, `Telluride`, `Mountain Village`, `Silverton`, `Ouray`, `Ridgway`, `Rico` | [`data/cs-regions.json`](https://github.com/Colorado-Startups/therma-mesa/blob/main/data/cs-regions.json) |
| 4-Way Tally | `2` Startups · `3` Investors · `0` Events · `7` Resources (`12` score, `#6 of 6`, `2026-12-14`) · `1` Sponsor · `1` Mentor | [`cs-regions.json`](https://coloradostartups.org/data/cs-regions.json) via shared `region/` |
| MCP & Discovery | [`thermamesa.co/mcp`](https://thermamesa.co/mcp) (`10` read-only tools, `7` AI apps), `api-catalog`, `server-card.json`, `ai-catalog.json`, `llms.txt` | [`site/src/mcp/server.ts`](https://github.com/Colorado-Startups/therma-mesa/blob/main/site/src/mcp/server.ts) |
| Cost | `$0` extra spend | Free Cloudflare Worker |

## 🧭 Verified Anchors (`12`)

| Category | Anchors | City / Corridor |
| --- | --- | --- |
| Geothermal (`3`) | **Florida Mesa Enhanced Geothermal Project (SIMCOE LLC)** · **Pagosa Springs Geothermal Heating District** · **Bront Energy** | Florida Mesa · Pagosa Springs · Durango |
| Aerospace & Solar (`2`) | **Agile Space Industries** · **King Energy** | Durango · Animas Valley |
| Apparel & Accelerators (`4`) | **Voormi** · **SCAPE** · **SCAPE Invest** · **Telluride Venture Accelerator** | Pagosa Springs · Durango · Telluride |
| Education & Consulting (`3`) | **Fort Lewis College** · **Southwest Colorado SBDC** · **Ewing School** | Durango |

## 🔒 DNS & Security Posture

| Control | State | Verification |
| --- | --- | --- |
| Cloudflare Zone | Free plan (`www` 301 to apex, HTTPS, TLS 1.2+, RUM off) | `wrangler.jsonc` |
| DNSSEC | **Active** (`DS 2371 13 2`, ZSK `256` & KSK `257`, `ECDSAP256SHA256`) | Verified `2026-12-11` ([`#2`](https://github.com/Colorado-Startups/therma-mesa/issues/2) closed) |
| Mail Lockdown | Null MX `0 .`, SPF `-all`, DMARC `sp=reject; adkim=s; aspf=s;`, Null DKIM `*._domainkey` | Public DNS |

## 🎯 Project Board `#26` (`11` Items: `5` Active `P1` to `P3` Above `6` `Done`)

Features and improvements live on [Project Board #26](https://github.com/orgs/Colorado-Startups/projects/26); bugs and quick fixes live in [Issues](https://github.com/Colorado-Startups/therma-mesa/issues).

| Order | Priority | Column | Card | Scope |
| ---: | :---: | --- | --- | --- |
| `1` | `P1` | `Next` | Region Games Sync | Sync `thermamesa.co` local events, startups, and `/mcp` feed with Region Games |
| `2` | `P2` | `Next` | Directory Expansion | Add verified startups, labs, and community anchors across Durango, Bayfield, and Ignacio |
| `3` | `P2` | `Next` | Corridor Map QA | Verify `98 sq mi` corridor landmarks and Durango, Bayfield, Ignacio map pins |
| `4` | `P3` | `Ideas` | Upstream Counts | Add Southwest Colorado startup events and investor records upstream |
| `5` | `P3` | `Ideas` | MCP Client Recipes | Expand `thermamesa.co/mcp` client testing and founder prompt recipes |
| `6` | `P0` | `Done` | [`PR #10`](https://github.com/Colorado-Startups/therma-mesa/pull/10) | Launch Astro 7 site, `10`-tool `/mcp` Worker, and daily issue-handoff CI on `thermamesa.co` |
| `7` | `P1` | `Done` | [`PR #14`](https://github.com/Colorado-Startups/therma-mesa/pull/14) | Sync `98 sq mi` (`1.03x` SV, `8` roads, `Durango, Bayfield, Ignacio`) loop from `website#260` |
| `8` | `P1` | `Done` | Region Games Live | Live scoring (`#1` to `#6`) & joint Colorado Compute attribution (`website#234`) |
| `9` | `P1` | `Done` | [`PR #11`](https://github.com/Colorado-Startups/therma-mesa/pull/11) | Sync `71 sq mi` loop and `7` corridors from `website#224` |
| `10` | `P1` | `Done` | [`PR #8`](https://github.com/Colorado-Startups/therma-mesa/pull/8) | Wave 3A OSS parity, `ci / ci-ok` + DCO checks, and `sync-cs-data.yml` |
| `11` | `P1` | `Done` | [`#1`](https://github.com/Colorado-Startups/therma-mesa/issues/1) | Rename `outdoor-mesa` to `therma-mesa` and harden Cloudflare zone |

## 🐛 GitHub Issues (Bugs, Errors & Fixes, Ordered `P1` to `P3`)

| Order | Priority | State | Issue | Scope |
| ---: | :---: | --- | --- | --- |
| `1` | `P1` | `Open` | [`#12`](https://github.com/Colorado-Startups/therma-mesa/issues/12) | Clean internal Decision #125 caption note & inspect hidden empty anchor |
| `2` | `P1` | `Open` | [`#16`](https://github.com/Colorado-Startups/therma-mesa/issues/16) | Resolve `3` moderate `css-what` Dependabot alerts (`#1`, `#2`, `#3`) in `package-lock.json` |
| `3` | `P3` | `Open` | [`#15`](https://github.com/Colorado-Startups/therma-mesa/issues/15) | Sync `SUPPORT.md` (and `AGENTS.md` pending owner approval) with `Ignacio` core city |
| `4` | `P0` to `P2` | `Closed` | [Closed issues](https://github.com/Colorado-Startups/therma-mesa/issues?q=is%3Aissue+is%3Aclosed) | Completed fixes: [`#13`](https://github.com/Colorado-Startups/therma-mesa/issues/13) (PR `#14`), [`#2`](https://github.com/Colorado-Startups/therma-mesa/issues/2) (DNSSEC), [`#7`](https://github.com/Colorado-Startups/therma-mesa/issues/7) (Launch), [`#1`](https://github.com/Colorado-Startups/therma-mesa/issues/1) (Rename) |

## 🤝 Attribution & Canonical Links

> Built jointly by [Colorado Startups](https://coloradostartups.org/regions/therma-mesa/) and [Colorado Compute](https://coloradoai.us). Dedicated to the public domain under [`CC0-1.0`](https://github.com/Colorado-Startups/therma-mesa/blob/main/LICENSE).

| Need | Go to |
| --- | --- |
| Live site & map | [`thermamesa.co`](https://thermamesa.co) · [`/map/`](https://thermamesa.co/map/) · [`/directory/`](https://thermamesa.co/directory/) |
| Open data & MCP | [`/data/index.json`](https://thermamesa.co/data/index.json) · [`/ai/`](https://thermamesa.co/ai/) · [`/llms.txt`](https://thermamesa.co/llms.txt) |
| Roadmaps & bugs | [`Project #26`](https://github.com/orgs/Colorado-Startups/projects/26) · [Issues](https://github.com/Colorado-Startups/therma-mesa/issues) |
| Repository docs | [`README.md`](https://github.com/Colorado-Startups/therma-mesa#readme) · [`CONTRIBUTING.md`](https://github.com/Colorado-Startups/therma-mesa/blob/main/CONTRIBUTING.md) · [`SUPPORT.md`](https://github.com/Colorado-Startups/therma-mesa/blob/main/SUPPORT.md) |
