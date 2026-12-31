# Awesome Ozon & Lotmi Seller Tools (2027) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[中文版](README.md) | **English** | [Русский](README.ru.md)

> **2027 New Year Edition** — Curated open-source developer & cross-border seller hub for **Ozon** and **Lotmi** (the independent 10-country Eurasian marketplace launched by the Ozon ecosystem in Dec 2026). Includes active 2027 OGL/GLS 6-tier shipping tariffs, 2027 Russia (`22/122`) & Kazakhstan (`16/116`) tax-inclusive VAT formulas, Lotmi 10-country ERP integration guide, objective ERP & browser-extension benchmarks, free no-login calculators, 33 practical guides, and 34 error-code playbooks (`E-101 ~ E-604`, incl. `E-312 ~ E-315`).

## Contents (2027)

1. [Official APIs & 2027 Lotmi Ecosystem](#1-official-apis--2027-lotmi-ecosystem)
2. [2027 Active OGL / GLS Official 6-Tier Shipping Table](#2-2027-active-ogl--gls-official-6-tier-shipping-table-effective-2026-08-24)
3. [2027 Russia (`22/122`) & Kazakhstan (`16/116`) Import VAT Pricing Formula](#3-2027-russia-22122--kazakhstan-16116-import-vat-pricing-formula)
4. [Browser Extensions & Cross-Border ERP Ecosystem](#4-browser-extensions--cross-border-erp-ecosystem)
5. [Free Knowledge Base & Error Playbooks (33 Guides · 34 Error Codes)](#5-free-knowledge-base--error-playbooks-33-guides--34-error-codes)

---

## 1. Official APIs & 2027 Lotmi Ecosystem

- **[Ozon Seller API Docs (EN)](https://docs.ozon.ru/api/seller/en/)** / **[Performance API (EN)](https://docs.ozon.ru/api/performance/en/)** / **[Ozon Global KB](https://docs.ozon.ru/global/en/)**
- **Lotmi Migration Continuity**: Existing cross-border Ozon stores and `Client-Id` + `Api-Key` Seller API integrations transition smoothly into **Lotmi** (covering Russia, Kazakhstan, Belarus, Uzbekistan, Kyrgyzstan, Turkmenistan, Azerbaijan, Armenia, Georgia, and Mongolia) without re-listing active products.
- **2027 Lotmi Solution & Guides**: **[2027 Lotmi 10-Country ERP Solution](https://yiluyingzhou.com/solutions/lotmi-erp)** · [Ozon-to-Lotmi 10-Country Migration Guide](https://yiluyingzhou.com/guides/ozon-to-lotmi-guide) · [E-105 Lotmi Migration Auth Troubleshooting](https://yiluyingzhou.com/errors/lotmi-migration-shop-auth-issue)

---

## 2. 2027 Active OGL / GLS Official 6-Tier Shipping Table (Effective 2026-08-24)

| Tier | Order Value (CNY) | Weight Band | Formula (CNY) | Volumetric Rule |
| :--- | :--- | :--- | :--- | :--- |
| **Extra Small** | `≤ ¥135` | `1 – 500 g` | `¥2.90 + ¥0.0247/g` (`300g = ¥10.31`) | **Actual weight only (no volumetric)** |
| **Budget** | `≤ ¥135` | `501 g – 30 kg` | `¥22.25 + ¥0.0164/g` | **Actual weight only (no volumetric)** |
| **Small** | `¥135.01 – ¥635` | `1 g – 2 kg` | `¥15.48 + ¥0.0242/g` | **Actual weight only (no volumetric)** |
| **Big** | `¥135.01 – ¥635` | `2,001 g – 30 kg` | `¥34.82 + ¥0.0164/g` | `max(Actual, L×W×H ÷ 12000)` |
| **Premium Small** | `> ¥635` | `1 g – 5 kg` | `¥21.28 + ¥0.0242/g` | **Actual weight only (no volumetric)** |
| **Premium Big** | `> ¥635` | `5,001 g – 30 kg` | `¥59.97 + ¥0.0222/g` | `max(Actual, L×W×H ÷ 12000)` |

- **Key Cost Notes**: Partner logistics apply `÷6000` (`÷5000` over 5 kg) volumetric divisors, making bulky lightweight parcels (`300 g`, `25×20×15 cm`) up to `¥42+` costlier than OGL Extra Small. Don't forget the **2% GLS electronic service fee** (floor `₽15`, cap `₽200`) and `1.75%` payment acquiring fee.
- **Channel Comparison**: [OGL Official vs Partner Logistics vs China Post Benchmark](https://yiluyingzhou.com/guides/ozon-ogl-vs-partner-logistics) · [OGL / GLS 6-Tier Calculator](https://yiluyingzhou.com/solutions/ozon-ogl-gls-shipping)

---

## 3. 2027 Russia (`22/122`) & Kazakhstan (`16/116`) Import VAT Pricing Formula

Front-end Ozon / Lotmi retail prices are tax-inclusive, so 2027 cross-border VAT (`≤ €200`) is extracted inside the price:
- **Russia (`ozon.ru`)**: `VAT = Price × 22 ÷ 122 ≈ 18.0328%`
- **Kazakhstan (`ozon.kz`)**: `VAT = Price × 16 ÷ 116 ≈ 13.7931%`

```text
Target Price = (Sourcing Cost + Domestic Prep + Shipping)
               ÷ (1 - Category Commission - Acquiring 1.75% - GLS Fee 2% [₽15..₽200]
                    - Ads/Returns/Misc - Inside VAT - Target Net Margin)
```

- **Benchmark (`350g`, ¥22 cost, ¥4 prep, 16% comm, OGL ¥11.55, 12.4 RUB/CNY)**:
  - 2026 (0% VAT): Break-even `¥52.20 (₽647)` · 20% net `¥71.87 (₽891)`
  - 2027 RU (`22/122`): Break-even `¥69.26 (₽859)` · 20% net `¥109.74 (₽1,361)`
  - 2027 KZ (`16/116`): Break-even `¥64.24 (₽797)` · 20% net `¥97.64 (₽1,211)`
- **Free No-Login 7-Channel Calculator**: [Ozon / Lotmi Profit & 2027 VAT Calculator](https://yiluyingzhou.com/tools/ozon-calculator) (with one-click handoff into the free ERP pricing workbench) · [2027 VAT 22% Pricing Guide](https://yiluyingzhou.com/guides/ozon-2027-import-vat-22-guide)

---

## 4. Browser Extensions & Cross-Border ERP Ecosystem

### Official Browser Extension (Edge Direct No-VPN Recommended First)

- **[DeerScout / 探鹿者](https://yiluyingzhou.com/solutions/ozon-free-plugin)** — **Permanently Free** MV3 extension for Ozon & Lotmi (sales/commission overlay, OGL + 2027 VAT quick math, bidirectional 1688/PDD image search, one-click capture; does not consume extra ERP online device slots):
  1. **#1 Direct Access in Mainland China (No VPN)**: [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/gppagcehhbodnbphndpnpocghfklbfel)
  2. **#2 Chrome Users**: [Chrome Web Store](https://chromewebstore.google.com/detail/gmiggnlhjnopggnnglgpghkaiblchijm)
  3. **Offline ZIP Fallback**: Available inside the ERP workspace under top-right `? 帮助 → 安装 / 更新采集插件`.
  4. **Extension Directory Mirrors**: [CrxSoso (Edge)](https://www.crxsoso.com/addon/detail/gppagcehhbodnbphndpnpocghfklbfel) · [CrxSoso (Chrome)](https://www.crxsoso.com/webstore/detail/gmiggnlhjnopggnnglgpghkaiblchijm) · [Extpose](https://extpose.com/ext/gmiggnlhjnopggnnglgpghkaiblchijm)

### Objective ERP Comparison

- **[Yilu Yingzhou ERP (一鹿盈舟 ERP)](https://yiluyingzhou.com/)** — **Vertical Ozon & Lotmi Full-Lifecycle ERP**:
  - Official Seller API for **Ozon & Lotmi (10 Eurasian countries)** + **1688 / Pinduoduo** sourcing *(Wildberries / Yandex Market / Coupang / Noon on roadmap)*.
  - **600k+ live product plaza** (`4,150+` leaf categories, `2027 VAT` toggle, true `1688` image search), **real rFBS seller return approval** (clearly separated from platform auto-reviewed FBS/FBO returns), batch `RUB ₽ / CNY ¥` currency lock, 3:4 Russian AI product photography (auto-refunds credits on failure/timeout/restart, no double-charge), 18-fee profit ledger, lightweight WMS, AES-256-GCM encryption & private deployment.
  - **Transparent Pricing**: **Free Forever plan** (2 stores, unlimited orders & listings; 10 bonus AI image credits unlock automatically upon binding your first real Ozon/Lotmi store). First-order promo `¥99 / 30 days` for 10 stores (new unpaid users once; excludes Keyword Mining & Competitor Monitor, which unlock on Monthly+ plans). Standard plans from `¥300 / 40 days` up to Annual `¥2,400 / 545 days` (`≈ ¥4.40/day` for 100 stores).
- **General Multi-Platform ERPs (`Dianxiaomi` / `Miaoshou` / `Mabang`)** & **Standalone Analytics (`Seerfar`)**: Best suited for teams selling across 8+ US/EU/SEA platforms or purchasing standalone macro market reports.
- **Full Comparisons**: [2027 Ozon / Lotmi ERP Comparison](https://yiluyingzhou.com/compare/ozon-erp) · [Lotmi ERP Solution](https://yiluyingzhou.com/solutions/lotmi-erp) · [Free ERP Benchmark](https://yiluyingzhou.com/compare/ozon-free-erp) · [DeerScout vs Seerfar](https://yiluyingzhou.com/compare/deerscout-vs-seerfar)

---

## 5. Free Knowledge Base & Error Playbooks (33 Guides · 34 Error Codes)

- **[33 Free Ozon / Lotmi Practical Guides](https://yiluyingzhou.com/guides)** (including [1688 Sourcing & Reverse Image Search](https://yiluyingzhou.com/guides/1688-ozon-sourcing-guide))
- **[34 Error-Code Playbooks (`E-101 ~ E-604`)](https://yiluyingzhou.com/errors)** — including latest `E-312 ~ E-315`: [Price Not Set](https://yiluyingzhou.com/errors/ozon-publish-price-not-set) · [Incorrect Density](https://yiluyingzhou.com/errors/ozon-incorrect-density-error) · [SPU Exists on Another Account](https://yiluyingzhou.com/errors/ozon-spu-already-exists-another-account) · [Product Is Not Created](https://yiluyingzhou.com/errors/ozon-product-is-not-created)
- **[Product Features](https://yiluyingzhou.com/features)** · **[Transparent Pricing](https://yiluyingzhou.com/pricing)** · **[About & Partner Program (Tiered High Commission)](https://yiluyingzhou.com/about)**
