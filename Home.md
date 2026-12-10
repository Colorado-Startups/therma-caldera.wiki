<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.0.0-rc.2/dist/crests/therma-mesa-512.png" alt="Therma Mesa crest: a sky brachiosaur" width="96">

# Therma Mesa Wiki

```mermaid
flowchart LR
  DUR["Durango, Bayfield, Pagosa Springs<br/>Florida Mesa & San Juan Basin"] --> ASTRO["Astro 7 static site<br/>+ Worker /mcp"]
  CS["coloradostartups.org<br/>daily sync-cs-data issue check"] -.-> DUR
  ASTRO --> DOM["thermamesa.co (Wave 4F)"]
  DOM --> NET["#5 of 6 Colorado Startups Places"]
```

[![Colorado 6-region map](https://coloradostartups.org/maps/colorado.svg)](https://coloradostartups.org/regions/)

## 📊 KPIs & Rank (`#5 of 6`)

| Metric | Value | Source |
|---|---|---|
| Target Domain | `https://thermamesa.co` (Wave 4F Astro 7 + Worker deploy) | Brand Decision `#125` |
| Place Loop Cities | Durango, Bayfield (`148 sq mi`, `1.56x` SV) | `website/data/geo` |
| Brand Towns | Durango, Pagosa Springs (`Florida Mesa and the San Juan Basin`) | Brand `v5.0.0-rc.2` |
| Baseline 4-Way Tally | `2` Startups · `2` Investors · `0` Events · `4` Resources (`8` total) | `coloradostartups.org` |
| Naming Effect | Supersedes `outdoor-mesa`; 6 regions keep 6 distinct landforms | Decision `#125` |

## 🧭 Architecture & Anchors

| Group | Verified anchors |
|---|---|
| Energy & propulsion | Florida Mesa Enhanced Geothermal Project (SIMCOE LLC); Bront Energy; Pagosa Springs Geothermal Heating District; King Energy; Agile Space Industries |
| Rural software, AI & capital | SCAPE; Howdy Partners; AI Institute at Fort Lewis College; Center for Rural AI |

## 🔒 DNS and Security Posture

| Control | State |
|---|---|
| Cost | `$0` Free Cloudflare zone (`www` 301, HTTPS, TLS 1.2+, RUM off) |
| Mail lockdown | Null MX `0 .`, SPF `-all`, strict DMARC `sp=reject; adkim=s; aspf=s;`, Null DKIM `*._domainkey` |
| Registrar / DNSSEC | `email_verified: true`; DNSSEC pending auto-DS |

## 🎯 Issues & Project Board (`#26`)

| Priority | Item | State |
|---|---|---|
| `In Progress` | `#7` | Wave 4F `thermamesa.co` Astro 7 & `/mcp` deploy + issue-handoff `sync-cs-data.yml` & `**/*.json` CI filter |
| `Done` | `#8` | Wave 3-A 21-file OSS/CI parity + `main: required checks` ruleset (`29156010`) |
| `Next/P2` | `#2` | Confirm auto-DNSSEC active |
| `Done` | `#1` | Rename (`outdoor-mesa` -> `therma-mesa`) & mail/DNS hardening |
| Board | [`Project #26`](https://github.com/orgs/Colorado-Startups/projects/26) | Complete history & backlog |
