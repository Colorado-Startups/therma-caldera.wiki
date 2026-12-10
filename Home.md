# 🔥 Therma Mesa Wiki

```mermaid
flowchart LR
  DUR["Durango and Florida Mesa"] --> GEO["Geothermal and solar"]
  DUR --> PROP["Propulsion hardware"]
  DUR --> RAI["Rural software, AI, and venture capital"]
  GEO --> DOM["thermamesa.co"]
  PROP --> DOM
  RAI --> DOM
  classDef hub fill:#FFF7ED,stroke:#EA580C,color:#7C2D12
  classDef work fill:#EFF6FF,stroke:#2563EB,color:#1E3A8A
  classDef live fill:#ECFDF5,stroke:#059669,color:#065F46
  class DUR hub
  class GEO,PROP,RAI work
  class DOM live
```

## 📊 KPIs

| Metric | State |
| --- | --- |
| Role | Durango and Southwest Colorado |
| Focus | Geothermal energy, solar, rural software and AI, propulsion hardware |
| Landforms | Florida Mesa, Animas Valley, San Juan Basin |
| Live domain | `https://thermamesa.co` |
| Naming effect | Replaces Outdoor Mesa; 6 regions keep 6 distinct landforms |

## 🧭 Architecture and Anchors

| Group | Verified anchors |
| --- | --- |
| Energy and propulsion | Florida Mesa Enhanced Geothermal Project, SIMCOE LLC; Bront Energy; Pagosa Springs Geothermal Heating District; King Energy; Agile Space Industries |
| Rural software, AI, and capital | SCAPE; Howdy Partners; AI Institute at Fort Lewis College; Center for Rural AI |

## 🔒 DNS and Security Posture

| Control | State |
| --- | --- |
| Cost | `$0` Free Cloudflare zone |
| Mail lockdown | Null MX `0 .`, SPF `-all`, strict DMARC `sp=reject; adkim=s; aspf=s;` |
| Null DKIM | `*._domainkey` live |
| Transport | HTTPS on, TLS 1.2+, `www` 301, RUM off |
| Registrar | `email_verified: true` |
| DNSSEC | `pending`; automatic DS in 1 to 2 days |

## 🎯 Priority-Ordered Issues and Project Board

| Priority | Item | Work |
| --- | --- | --- |
| `Done/P1` | `#1` | Rename and hardening |
| `Next/P1` | scaffold | Astro site, map, claims register, keeper MCP |
| `Next/P2` | `#2` | Confirm auto-DNSSEC active |
| `Ideas/P2` | deploy | Workers Builds deploy with RUM off |

## 🔗 Quick Links

| Destination | Link |
| --- | --- |
| Project `#26` | https://github.com/orgs/Colorado-Startups/projects/26 |
| Repository | https://github.com/Colorado-Startups/therma-mesa |
| Live domain | https://thermamesa.co |
