<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.0.0/dist/crests/therma-mesa-512.png" alt="Therma Mesa crest: a sky brachiosaur" width="96">

# Therma Mesa Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#E8F9E7","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  DUR["Durango, Bayfield, Pagosa Springs<br/>Florida Mesa & San Juan Basin"] --> ASTRO["Astro 7 static site<br/>+ Worker /mcp"]
  CS["coloradostartups.org<br/>daily sync-cs-data issue check"] -.-> DUR
  ASTRO --> DOM["thermamesa.co<br/>HTTP/2 200"]
  DOM --> NET["#5 of 6 Colorado Startups Places"]
```

[![Map of Therma Mesa](https://coloradostartups.org/maps/therma-mesa.svg)](https://coloradostartups.org/regions/therma-mesa/)

## 📊 KPIs & Live Rank (`#5 of 6`)

| Metric | Value | Source |
|---|---|---|
| Live Domain | [`https://thermamesa.co`](https://thermamesa.co) (`HTTP/2 200`, `0` `noindex`) | Cloudflare Worker |
| Footprint & Loop | `71 sq mi` (`0.75x` SV, `17.3 mi` span, `7` roads: `Florida Rd · CR 234 · US-160 · CR 516 · CO-172 · CR 302 · US-550 and Camino del Rio`) | `website#224` / `therma-mesa#11` |
| Core & Nearby Cities | Core: `Durango`, `Bayfield` · Nearby: `Ignacio`, `Pagosa Springs`, `Cortez`, `Telluride`, `Ouray`, `Silverton` | `data/cs-regions.json` |
| 4-Way Tally | `2` Startups · `2` Investors · `0` Events · `4` Resources (`8` score) | Live `/data/cs-regions.json` |
| MCP & Discovery | [`thermamesa.co/mcp`](https://thermamesa.co/mcp) (10 tools), `api-catalog`, `server-card.json`, `ai-catalog.json`, `llms.txt` | `site/src/mcp/server.ts` |

## 🧭 Verified Anchors

| Group | Anchors |
|---|---|
| Energy & propulsion | Florida Mesa Enhanced Geothermal Project (SIMCOE LLC); Bront Energy; Pagosa Springs Geothermal Heating District; King Energy; Agile Space Industries |
| Rural software, AI & capital | SCAPE; Howdy Partners; AI Institute at Fort Lewis College; Center for Rural AI; Voormi |

## 🔒 DNS & Security Posture

| Control | State |
|---|---|
| Cost | `$0` Free Cloudflare zone (`www` 301 -> apex, HTTPS, TLS 1.2+, RUM off) |
| Mail lockdown | Null MX `0 .`, SPF `-all`, strict DMARC `sp=reject; adkim=s; aspf=s;`, Null DKIM `*._domainkey` |
| Registrar / DNSSEC | `email_verified: true`; DNSSEC pending auto-DS window ([`#2`](https://github.com/Colorado-Startups/therma-mesa/issues/2)) |

## 🎯 Project Board (`#26`)

| Priority | Status | Item | Scope |
|---|---|---|---|
| `P2` | `Next` | [`#12`](https://github.com/Colorado-Startups/therma-mesa/issues/12) | Clean internal Decision #125 footer caption and inspect hidden empty anchor |
| `P2` | `Next` | [`#2`](https://github.com/Colorado-Startups/therma-mesa/issues/2), [`#3`](https://github.com/Colorado-Startups/therma-mesa/issues/3), [`#4`](https://github.com/Colorado-Startups/therma-mesa/issues/4) | Auto-DNSSEC active check, local anchors, SV-scale landmark checks |
| `P3` | `Ideas` | [`#5`](https://github.com/Colorado-Startups/therma-mesa/issues/5), [`#6`](https://github.com/Colorado-Startups/therma-mesa/issues/6) | Test `/mcp` in desktop AI apps; add local startup events & investors |
| `P0`/`P1` | `Done` | [`#7`](https://github.com/Colorado-Startups/therma-mesa/issues/7) / [`#8`](https://github.com/Colorado-Startups/therma-mesa/pull/8) / [`#10`](https://github.com/Colorado-Startups/therma-mesa/pull/10) / [`#11`](https://github.com/Colorado-Startups/therma-mesa/pull/11) / [`#1`](https://github.com/Colorado-Startups/therma-mesa/issues/1) | Live `thermamesa.co` launch + 7-road `71 sq mi` sync + Wave 3A OSS parity |
| Board | Live | [`Project #26`](https://github.com/orgs/Colorado-Startups/projects/26) | Complete prioritized backlog |

## 🤝 Attribution & Region Games Sync

> Built jointly by Colorado Startups and Colorado Compute.

| Metric | State | Tracker |
| --- | --- | --- |
| Region Games Hub | `Therma Mesa` ranked live #1 to #6 on `coloradostartups.org` (`website#234`, `ce462ef`) | [`Project #26`](https://github.com/orgs/Colorado-Startups/projects/26) |
| Co-Brand & Site | `thermamesa.co` synchronized with `/regions/therma-mesa/` | [Issues](https://github.com/Colorado-Startups/therma-mesa/issues) |
