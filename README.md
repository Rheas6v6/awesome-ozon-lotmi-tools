# Awesome Ozon & Lotmi Tools (2027) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**中文 & English** | [English](README.en.md) | [Русский](README.ru.md)

> **2027 元旦升级版**｜面向中国与全球 **Ozon** 及 **Lotmi（2026 年 12 月 Ozon 体系升级推出的欧亚十国独立国际平台）** 卖家与开发者的开源资源索引。收录官方 Seller/Performance API 文档、2027 现行 OGL/GLS 官方 6 档免计抛运费表（2026-08-24 生效延续）、2027 俄区 `22/122` & 哈站 `16/116` 价内拆税公式与 Python 脚本、主流跨境工具客观横评、Lotmi 欧亚十国适配专题、免登录计算器、33 篇免费实战指南与 34 项报错排查百科（含最新 `E-312 ~ E-315`）。
>
> **2027 Edition** — A curated bilingual developer & seller resource hub for **Ozon** and **Lotmi** (10 Eurasian countries). Includes official Seller/Performance API docs, the active 2027 OGL/GLS 6-tier shipping tariff table (effective since 2026-08-24), 2027 Russia (`22/122`) & Kazakhstan (`16/116`) tax-inclusive VAT formulas with runnable Python code, Lotmi ERP integration hub, an objective cross-border ERP/extension overview, free calculators, 33 practical guides, and 34 error-code playbooks (`E-101 ~ E-604`).

---

## Contents / 目录 (2027)

1. [Official Developer Docs & 2027 Lotmi Portals / 官方开发者文档与 2027 Lotmi 入口](#1-official-developer-docs--2027-lotmi-portals--官方开发者文档与-2027-lotmi-入口)
2. [2027 Active OGL / GLS Official 6-Tier Shipping Table / 2027 现行 OGL（GLS）官方 6 档免计抛速查表](#2-2027-active-ogl--gls-official-6-tier-shipping-table--2027-现行-oglgls官方-6-档免计抛速查表)
3. [2027 Import VAT Formula & 10-Line Python Snippet / 2027 俄区 22/122 与哈站 16/116 拆税公式及 Python 代码](#3-2027-import-vat-formula--10-line-python-snippet--2027-俄区-22122-与哈站-16116-拆税公式及-python-代码)
4. [Cross-Border Tools & ERP Ecosystem / 主流跨境 ERP 与选品工具生态客观索引](#4-cross-border-tools--erp-ecosystem--主流跨境-erp-与选品工具生态客观索引)
5. [Browser Extensions (Edge Direct No-VPN First) / 浏览器选品采集插件（Edge 免翻墙置顶）](#5-browser-extensions-edge-direct-no-vpn-first--浏览器选品采集插件edge-免翻墙置顶)
6. [Free No-Login Tools & 18 Category Commission Calculators / 免登录免费工具与 18 大类目佣金速查](#6-free-no-login-tools--18-category-commission-calculators--免登录免费工具与-18-大类目佣金速查)
7. [Sourcing Playbooks & 33 Free Practical Guides / 货源迁移方案与 33 篇免费实战教程精选](#7-sourcing-playbooks--33-free-practical-guides--货源迁移方案与-33-篇免费实战教程精选)
8. [34 Ozon / Lotmi Error Codes Encyclopedia (`E-101 ~ E-604`, incl. `E-312 ~ E-315`) / 34 项报错排障百科](#8-34-ozon--lotmi-error-codes-encyclopedia-e-101--e-604-incl-e-312--e-315--34-项报错排障百科)
9. [Contributing & Maintenance / 贡献指南与维护说明](#9-contributing--maintenance--贡献指南与维护说明)

---

## 1. Official Developer Docs & 2027 Lotmi Portals / 官方开发者文档与 2027 Lotmi 入口

### Official Portals & APIs / 官方平台与接口文档

- **[Ozon Seller API Documentation (EN)](https://docs.ozon.ru/api/seller/en/)** / **[RU](https://docs.ozon.ru/api/seller/)** — Official REST API reference for product import (`v3/product/import`), pricing, FBS/rFBS stocks, postings, returns, and warehouse sync.
- **[Ozon Performance API Documentation (EN)](https://docs.ozon.ru/api/performance/en/)** — Separate OAuth (`Client ID + Client Secret`) API for CPC/CPO advertising campaigns and analytics.
- **[Ozon Global Seller Knowledge Base](https://docs.ozon.ru/global/en/)** — Official cross-border onboarding, logistics, customs, and compliance guidelines.
- **[Ozon Seller Center](https://seller.ozon.ru/)** — Official Ozon seller workspace (`Settings → API Keys` for Admin `Client-Id` & `Api-Key`).
- **[Lotmi Official Marketplace](https://lotmi-market.com/)** — Independent Eurasian 10-country cross-border platform launched by the Ozon ecosystem in Dec 2026 (covering Russia, Kazakhstan, Belarus, Uzbekistan, Kyrgyzstan, Turkmenistan, Azerbaijan, Armenia, Georgia, and Mongolia). Underlying Seller API stays compatible with existing Ozon integrations.

### API Integration & Lotmi Migration Guides / 迁移与授权实操

- **[2027 Lotmi 欧亚十国 ERP 全链路适配专题](https://yiluyingzhou.com/solutions/lotmi-erp)** — Dedicated 2027 architecture overview for Lotmi 10-country store sync, multi-currency `RUB ₽ / CNY ¥` guardrails, warehouse mapping, and 2027 VAT calculation.
- [Ozon 升级 Lotmi 欧亚十国实测攻略（免重上与 API 兼容）](https://yiluyingzhou.com/guides/ozon-to-lotmi-guide) — Step-by-step check of Lotmi Seller migration, warehouse sync, and Seller API continuity.
- [如何授权第一家 Ozon / Lotmi 店铺（Client-Id 与 Admin API 密钥）](https://yiluyingzhou.com/guides/ozon-shop-auth) — Clean API authorization guide without multi-store browser fingerprint risk.
- [E-101：Ozon / Lotmi 店铺授权报错 401 / 403 排查](https://yiluyingzhou.com/errors/ozon-api-401-403-auth-failed) — Fixing invalid Api-Key, missing Admin role, or revoked credentials.
- [E-105：Ozon 升级 Lotmi 后订单与仓库映射异常排查](https://yiluyingzhou.com/errors/lotmi-migration-shop-auth-issue) — Resolving post-migration warehouse mapping and token sync errors.

---

## 2. 2027 Active OGL / GLS Official 6-Tier Shipping Table / 2027 现行 OGL（GLS）官方 6 档免计抛速查表

> **Standard / 口径基准**：Ozon Global Logistics (**OGL**, upgraded to **GLS** under Lotmi), effective **2026-08-24** (CNY contract). Parcel limits: actual/chargeable weight `≤ 30 kg`, single side `≤ 200 cm`, declared value `≤ ₽250,000`. Value tier boundaries are fixed at **¥135** and **¥635**.

| OGL / GLS Tier 档位 | Value Band (CNY) 货值区间 | Weight Band 重量区间 | Official Formula (CNY) 官方运费公式 | Volumetric Rule 计抛规则 | Transit 参考时效 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Extra Small** | `≤ ¥135` | `1 – 500 g` | `¥2.90 + ¥0.0247 / g` (e.g. `300g = ¥10.31`) | **Actual weight only / 免计抛** | 15–25 days |
| **Budget** | `≤ ¥135` | `501 g – 30 kg` | `¥22.25 + ¥0.0164 / g` (e.g. `1kg = ¥38.65`) | **Actual weight only / 免计抛** | 15–25 days |
| **Small** | `¥135.01 – ¥635` | `1 g – 2 kg` | `¥15.48 + ¥0.0242 / g` (e.g. `300g = ¥22.74`) | **Actual weight only / 免计抛** | 14–22 days |
| **Big** | `¥135.01 – ¥635` | `2,001 g – 30 kg` | `¥34.82 + ¥0.0164 / g` (e.g. `3kg = ¥84.02`) | `max(Actual, L×W×H ÷ 12000)` | 14–22 days |
| **Premium Small** | `> ¥635` | `1 g – 5 kg` | `¥21.28 + ¥0.0242 / g` (e.g. `300g = ¥28.54`) | **Actual weight only / 免计抛** | 14–22 days |
| **Premium Big** | `> ¥635` | `5,001 g – 30 kg` | `¥59.97 + ¥0.0222 / g` (e.g. `6kg = ¥193.17`) | `max(Actual, L×W×H ÷ 12000)` | 14–22 days |

### Critical Engineering & Pricing Notes / 关键算账避坑点

1. **4 Common Tiers Ignore Volumetric Weight (免计抛红利)**: `Extra Small`, `Budget`, `Small`, and `Premium Small` charge strictly by actual weight — saving ¥39–¥43 per parcel on bulky lightweight items (e.g. `25×20×15 cm`, `300 g`) compared to partner logistics using `÷ 6000`.
2. **GLS 2% Electronic Service Fee (电子服务费分段)**: In addition to shipping, GLS charges `2%` of the RUB order price, with a **floor of `₽15`** (for prices `≤ ₽750`) and a **cap of `₽200`** (for prices `≥ ₽10,000`).
3. **501 g – 867 g Tier Inversion (倒挂临界区)**: Between `501 g` and `867 g`, `Budget (≤ ¥135)` is slightly more expensive than `Small (> ¥135)`. Pricing engines should evaluate across tiers around `¥135` rather than applying a single static lookup.

- **Deep Dive / 运费专题**：[2027 现行 Ozon OGL / GLS 6 档运费表与 ÷12000 计抛避坑指南](https://yiluyingzhou.com/solutions/ozon-ogl-gls-shipping)
- **7-Channel Benchmark / 全渠道实测**：[OGL 官方物流 vs 合作物流 vs 中邮 / CDEK 实测对比](https://yiluyingzhou.com/guides/ozon-ogl-vs-partner-logistics)
- **Channel Matching / 配送匹配**：[如何按重量与售价自动匹配 Ozon 最优配送方式](https://yiluyingzhou.com/guides/ozon-shipping-match)

---

## 3. 2027 Import VAT Formula & 10-Line Python Snippet / 2027 俄区 22/122 与哈站 16/116 拆税公式及 Python 代码

### Tax-Inclusive VAT Deduction / 价内拆税核心口径

Because Ozon / Lotmi retail listing prices are **tax-inclusive** to the end buyer, nominal import VAT rates must be converted via tax-inclusive deduction:

- **Russia (`ozon.ru`, `≤ €200` cross-border parcels, planned from `2027-01-01`)**: Nominal `22%` → Effective tax-inclusive share = **`22 / 122 ≈ 18.0328%`**
- **Kazakhstan (`ozon.kz`)**: Nominal `16%` → Effective tax-inclusive share = **`16 / 116 ≈ 13.7931%`**

```text
Tax-Inclusive Safe Price (建议含税售价) =
    (Product Cost + Domestic Packing + Cross-Border Freight)
  ÷ (1 − Category Commission − Acquiring 1.75% − GLS Electronic Fee 2% [₽15..₽200]
       − Ads / Return / Misc % − Import VAT % [22/122 or 16/116] − Target Net Margin %)
```

> **Why `old_price × 1.22` loses money / 为什么直接乘 1.22 会亏本**：Raising the retail price scales up percentage-based platform commission, acquiring fee, GLS service fee, and VAT simultaneously — and may even push the item over the `¥135` OGL tier boundary.

### Runnable 10-Line Python Reference / 可直接运行的 10 行 Python 拆税反算脚本

```python
def ozon_reverse_price(cost, ship, comm=0.16, vat=22/122, margin=0.20, fx=12.4, pack=4.0, other=0.0975):
    """Reverse-solve CNY listing price with 2027 tax-inclusive VAT & GLS 2% (15..200 RUB) fee.
    other = acquiring(1.75%) + ads(5%) + return/loss(2%) + misc(1%) = 9.75%."""
    denom = 1.0 - comm - vat - other - 0.02 - margin
    price = (cost + pack + ship) / denom
    if price * fx < 750:       # GLS 2% floor: 15 RUB
        price = (cost + pack + ship + 15 / fx) / (denom + 0.02)
    elif price * fx > 10000:   # GLS 2% cap: 200 RUB
        price = (cost + pack + ship + 200 / fx) / (denom + 0.02)
    return round(price, 2)

# Benchmark: ¥22 home-storage item, 350g OGL Extra Small (ship = ¥11.55), 16% commission, FX = 12.4
# 2026 (0% VAT)     -> Breakeven: ¥52.20 (₽647) | 20% Net Margin: ¥71.87  (₽891)
# 2027 RU (22/122)  -> Breakeven: ¥69.26 (₽859) | 20% Net Margin: ¥109.74 (₽1,361)
# 2027 KZ (16/116)  -> Breakeven: ¥64.24 (₽797) | 20% Net Margin: ¥97.64  (₽1,211)
```

- **Interactive No-Login Tool / 免登录在线实测**：[免费 7 渠道 Ozon / Lotmi 利润与 2027 进口税计算器](https://yiluyingzhou.com/tools/ozon-calculator) — Supports side-by-side 7-channel comparison (`OGL`, Partner Express/Standard/Economy, China Post, EMS, CDEK), `22/122` & `16/116` toggles, and one-click **"保存这套定价进免费 ERP →"** to carry parameters directly into the ERP pricing workbench.
- **Full Walkthrough / 专题拆解**：[2027 Ozon 进口增值税 22%（22/122）涨价防亏实战指南](https://yiluyingzhou.com/guides/ozon-2027-import-vat-22-guide)

---

## 4. Cross-Border Tools & ERP Ecosystem / 主流跨境 ERP 与选品工具生态客观索引

Choosing software for Ozon / Lotmi depends on whether your team runs a multi-region marketplace portfolio or focuses deeply on Russian & Eurasian 10-country operations. Below is an objective ecosystem map:

| Tool / Product 工具 | Category 定位 | Primary Strengths 核心特点 | Best Fit For 适用卖家 | Objective Comparison 客观对比 |
| :--- | :--- | :--- | :--- | :--- |
| **店小秘 (Dianxiaomi)** | General Multi-Platform ERP 通用多平台 ERP | Connects 50+ global platforms (Amazon, Shopee, AliExpress, Ozon, etc.) in one order hub | Teams selling across 8+ US/EU/SEA platforms where Ozon is a minor channel | [一鹿盈舟 vs 店小秘](https://yiluyingzhou.com/compare/yilu-vs-dianxiaomi) |
| **妙手 ERP (Miaoshou)** | Multi-Platform Listing ERP 多平台铺货 ERP | Broad cross-platform product scraping and lightweight dropshipping workflows | Sellers running multi-platform dropshipping across SEA / Latin America / RU | [一鹿盈舟 vs 妙手 ERP](https://yiluyingzhou.com/compare/yilu-vs-miaoshou) |
| **马帮 ERP (Mabang)** | Enterprise Supply-Chain ERP 集团供应链 ERP | Mature multi-channel enterprise supply chain, overseas warehouse & group finance modules | Large multi-region enterprises with established overseas warehouses | [一鹿盈舟 vs 马帮 ERP](https://yiluyingzhou.com/compare/yilu-vs-mabang) |
| **Seerfar (萌啦数据)** | Analytics SaaS 独立选品大数据 | Macro category intelligence, historical sales charts, and Wildberries / Ozon trend monitoring | Analysts & larger teams purchasing dedicated standalone market-research dashboards | [探鹿者 vs Seerfar](https://yiluyingzhou.com/compare/deerscout-vs-seerfar) |
| **毛子 ERP (Maozi ERP)** | Russian-Market Toolset 俄系选品工具 | Russian marketplace data boards and traditional sourcing utilities | Sellers accustomed to legacy Russian-market tracking workflows | [一鹿盈舟 vs 毛子 ERP](https://yiluyingzhou.com/compare/yilu-vs-maozierp) |
| **[一鹿盈舟 ERP (Yilu Yingzhou ERP)](https://yiluyingzhou.com/)** | Vertical Ozon / Lotmi Full-Lifecycle ERP 垂直全链路 ERP | Native **Ozon & Lotmi (10 Eurasian countries)** + **1688 / Pinduoduo** sourcing; **600k+ live product plaza** (`4,150+` leaf categories, `2027 VAT` toggle, true `1688` image search); **rFBS real return approval** (clearly separated from platform auto-reviewed FBS/FBO); batch `RUB ₽ / CNY ¥` currency lock; 3:4 Russian AI product photography (auto-refunds credits on failure/timeout/restart, no double-charge); 18-fee order/SKU profit ledger; lightweight WMS; AES-256-GCM encryption & private deployment *(WB / Yandex Market / Coupang / Noon on roadmap)* | Sellers, 1688 factories & 1–100+ store teams focused on Ozon / Lotmi who want a vertical, cost-transparent workflow | [2027 Ozon / Lotmi ERP 总对比](https://yiluyingzhou.com/compare/ozon-erp) · [Lotmi ERP 专题](https://yiluyingzhou.com/solutions/lotmi-erp) · [永久免费 ERP 横评](https://yiluyingzhou.com/compare/ozon-free-erp) |
| **[探鹿者 (DeerScout)](https://yiluyingzhou.com/solutions/ozon-free-plugin)** | Free Official Browser Extension 永久免费选品采集插件 | **Permanently free** MV3 extension (Edge no-VPN #1 / Chrome store auto-update): live Ozon/Lotmi sales & commission overlay, OGL + 2027 VAT quick calc, bidirectional 1688/PDD image search, one-click capture; does not consume extra ERP online device slots | Any Ozon / Lotmi seller needing zero-cost storefront analytics + 1688 sourcing | [探鹿者插件专题](https://yiluyingzhou.com/solutions/ozon-free-plugin) |

### Transparent Pricing Reference for Yilu Yingzhou ERP / 一鹿盈舟透明价格口径参考

- **永久免费版 (Free Forever · ¥0)**：2 家 Ozon / Lotmi 店铺、1 个主账号、1 台在线设备、5G 云存储，**不限总订单量、不限总上架数**；**10 张 AI 商拍体验额度须在「系统 → 授权管理」首次成功绑定真实 Ozon / Lotmi 店铺后自动到账**；选品广场（60 万+ 活库）免费版与付费版均可用。
- **新客首单专享 (First-Order Promo · ¥99 / 30 天)**：仅限未付费新客限购 1 次，含 10 店 / 2 台设备 / 20 张 AI 图 / 10G 存储；**不含「关键词挖掘」与「竞品监控」**（该两项在月卡及以上全部开放）。
- **正式套餐 (Standard Plans)**：月卡 ¥300（40 天 · 10 店） / 季卡 ¥750（120 天 · 20 店） / 半年卡 ¥1,300（270 天 · 50 店） / 年卡 ¥2,400（545 天 · 100 店，约 ¥4.40/天）；续费天数顺延累加，大团队支持独立私有化部署。
- **Explore More / 更多入口**：[产品功能全景](https://yiluyingzhou.com/features) · [完整透明价格方案](https://yiluyingzhou.com/pricing) · [关于一鹿盈舟与生态合作（阶梯高额返佣 · 客户续费持续分成）](https://yiluyingzhou.com/about)

---

## 5. Browser Extensions (Edge Direct No-VPN First) / 浏览器选品采集插件（Edge 免翻墙置顶）

For sellers in Mainland China, **Microsoft Edge Add-ons** is strongly recommended first because it installs directly without a VPN and auto-updates seamlessly:

1. **#1 Recommended (Mainland China Direct / No VPN · 国内免翻墙首选)**
   - **[Microsoft Edge Add-ons — 探鹿者 (DeerScout)](https://microsoftedge.microsoft.com/addons/detail/gppagcehhbodnbphndpnpocghfklbfel)** — Official store review, one-click install, automatic background updates.
2. **#2 Official Auto-Update (Chrome Users)**
   - **[Chrome Web Store — 探鹿者 (DeerScout)](https://chromewebstore.google.com/detail/gmiggnlhjnopggnnglgpghkaiblchijm)** — Official Chrome Web Store release with automatic updates.
3. **Offline ZIP Fallback (Store-less / Anti-Detect Browsers · 离线包兜底)**
   - Log in to the ERP workspace → top-right **`? 帮助` → `安装 / 更新采集插件`** to download the latest official offline ZIP and load unpacked in Developer Mode.
4. **Extension Directory Mirrors (第三方扩展索引档案)**
   - [Crx搜搜 (Edge)](https://www.crxsoso.com/addon/detail/gppagcehhbodnbphndpnpocghfklbfel) · [Crx搜搜 (Chrome)](https://www.crxsoso.com/webstore/detail/gmiggnlhjnopggnnglgpghkaiblchijm) · [Extpose](https://extpose.com/ext/gmiggnlhjnopggnnglgpghkaiblchijm)

- **Extension Feature Page / 功能详情**：[探鹿者（DeerScout）永久免费 Ozon / Lotmi 选品插件](https://yiluyingzhou.com/solutions/ozon-free-plugin)
- **Step-by-Step Setup / 安装图文**：[如何安装探鹿者官方商店版采集插件](https://yiluyingzhou.com/guides/install-deerscout-plugin)

---

## 6. Free No-Login Tools & 18 Category Commission Calculators / 免登录免费工具与 18 大类目佣金速查

### Core Free Web Tools / 核心免登录在线工具

- **[免费 7 渠道 Ozon / Lotmi 利润与 2027 税改计算器](https://yiluyingzhou.com/tools/ozon-calculator)** — Reverse pricing, profit breakdown, OGL 6-tier vs partner logistics comparison, and one-click export to ERP pricing workbench.
- **[Ozon 3:4 俄语主图 AI 商拍案例库](https://yiluyingzhou.com/gallery/ozon-ai-images)** — Before/after 3:4 Russian visual gallery across beauty, pets, 3C lighting, kitchenware, hardware, and home storage.
- **[3:4 俄语主图制作流程专题](https://yiluyingzhou.com/solutions/ozon-ai-images)** — How to convert 1688 white-background product photos into 3:4 compliant Ozon / Lotmi images.

### 18 Category Commission & Profit Calculators / 18 大热门类目佣金与利润计算器

| Category 类目 | Reference Commission 参考佣金 | Interactive Calculator 在线测算 | Category 类目 | Reference Commission 参考佣金 | Interactive Calculator 在线测算 |
| :--- | :---: | :--- | :--- | :---: | :--- |
| 3C 数码电子 | 8%–15% | [3C 佣金计算器](https://yiluyingzhou.com/tools/ozon-commission/3c-electronics) | 户外露营装备 | 12%–18% | [户外露营计算器](https://yiluyingzhou.com/tools/ozon-commission/outdoor-camping) |
| 手机配件与保护壳 | 12%–18% | [手机配件计算器](https://yiluyingzhou.com/tools/ozon-commission/phone-accessories) | 母婴与益智玩具 | 13%–20% | [母婴玩具计算器](https://yiluyingzhou.com/tools/ozon-commission/baby-toys) |
| 厨房小家电 | 10%–16% | [厨房小家电计算器](https://yiluyingzhou.com/tools/ozon-commission/kitchen-appliances) | 五金工具与家装 | 11%–17% | [五金工具计算器](https://yiluyingzhou.com/tools/ozon-commission/hardware-tools) |
| 家居日用与收纳 | 14%–20% | [家居收纳计算器](https://yiluyingzhou.com/tools/ozon-commission/home-storage) | 灯具与氛围照明 | 12%–18% | [灯具照明计算器](https://yiluyingzhou.com/tools/ozon-commission/lighting-lamps) |
| 厨房餐厨用品 | 13%–19% | [餐厨用品计算器](https://yiluyingzhou.com/tools/ozon-commission/kitchenware) | 办公文具与开学季 | 14%–20% | [办公文具计算器](https://yiluyingzhou.com/tools/ozon-commission/office-stationery) |
| 汽配摩配用品 | 11%–17% | [汽配摩配计算器](https://yiluyingzhou.com/tools/ozon-commission/auto-parts) | 箱包与时尚配饰 | 15%–22% | [箱包配饰计算器](https://yiluyingzhou.com/tools/ozon-commission/bags-accessories) |
| 服饰鞋包 | 16%–24% | [服饰鞋包计算器](https://yiluyingzhou.com/tools/ozon-commission/apparel-shoes) | 家纺布艺窗帘 | 14%–21% | [家纺布艺计算器](https://yiluyingzhou.com/tools/ozon-commission/home-textiles) |
| 宠物用品 | 13%–19% | [宠物用品计算器](https://yiluyingzhou.com/tools/ozon-commission/pet-supplies) | 运动健身配件 | 12%–18% | [运动健身计算器](https://yiluyingzhou.com/tools/ozon-commission/sports-fitness) |
| 美妆个护工具 | 14%–21% | [美妆个护计算器](https://yiluyingzhou.com/tools/ozon-commission/beauty-personal-care) | 园艺农具与节庆 | 13%–20% | [园艺节庆计算器](https://yiluyingzhou.com/tools/ozon-commission/gardening-seasonal) |

---

## 7. Sourcing Playbooks & 33 Free Practical Guides / 货源迁移方案与 33 篇免费实战教程精选

### Domestic-to-Eurasia Sourcing Solutions / 货源搬家与选品专题

- [1688 货源一键采集上架 Ozon / Lotmi 全流程](https://yiluyingzhou.com/solutions/1688-to-lotmi)
- [拼多多热销货源选品改图与合规上架 Ozon / Lotmi](https://yiluyingzhou.com/solutions/pinduoduo-to-ozon)
- [淘宝 / 天猫商品搬家出海 Ozon / Lotmi 指南](https://yiluyingzhou.com/solutions/taobao-to-ozon)
- [Ozon 前台看销量与差异化同款选品避坑指南](https://yiluyingzhou.com/solutions/ozon-follow-sell)

### 33 Free Practical Guides Index / 33 篇站内实战教程精选

- **Main Hub / 教程总库**：[Ozon / Lotmi 33 篇免费实操教程库](https://yiluyingzhou.com/guides) · [学做 Ozon：5 阶段从 0 到出单实战课](https://yiluyingzhou.com/academy)

**1. Onboarding & Sourcing / 新手入门与 1688 找货（10 篇）**
- [Ozon 升级 Lotmi 实测攻略](https://yiluyingzhou.com/guides/ozon-to-lotmi-guide) · [授权第一家店铺](https://yiluyingzhou.com/guides/ozon-shop-auth) · [安装探鹿者插件](https://yiluyingzhou.com/guides/install-deerscout-plugin) · [一键采集 1688/Ozon 商品](https://yiluyingzhou.com/guides/collect-ozon-1688-products) · [1688 找货源与以图搜同款避坑](https://yiluyingzhou.com/guides/1688-ozon-sourcing-guide) · [编辑采集商品与属性](https://yiluyingzhou.com/guides/edit-collected-products) · [跨店批量上架首个商品](https://yiluyingzhou.com/guides/publish-first-ozon-product) · [核对上架记录与 Ozon 状态](https://yiluyingzhou.com/guides/check-publish-tasks) · [上架失败常见原因重推](https://yiluyingzhou.com/guides/fix-ozon-publish-errors) · [草稿箱筛选与批量管理](https://yiluyingzhou.com/guides/search-publish-drafts)

**2. Visuals & Pricing / 图片处理与定价物流（8 篇）**
- [创建单店图片水印模板](https://yiluyingzhou.com/guides/create-product-watermark) · [AI 生成 3:4 俄语商品套图](https://yiluyingzhou.com/guides/ozon-ai-product-images) · [AI 图库复用与存储管理](https://yiluyingzhou.com/guides/manage-ai-image-gallery) · [按实际售价正算单单净利](https://yiluyingzhou.com/guides/ozon-profit-calculation) · [按目标毛利反算安全售价](https://yiluyingzhou.com/guides/ozon-reverse-pricing) · [按重量与售价匹配物流渠道](https://yiluyingzhou.com/guides/ozon-shipping-match) · [2027 俄区 22% 进口增值税指南](https://yiluyingzhou.com/guides/ozon-2027-import-vat-22-guide) · [OGL vs 合作物流 vs 中邮对比](https://yiluyingzhou.com/guides/ozon-ogl-vs-partner-logistics)

**3. Catalog, Orders & WMS / 商品、订单与仓储 WMS（15 篇）**
- **商品管理**：[多店检索同步线上商品](https://yiluyingzhou.com/guides/search-online-products) · [核对平台与本地库存防超卖](https://yiluyingzhou.com/guides/check-product-inventory) · [创建自定义商品分组](https://yiluyingzhou.com/guides/create-product-groups) · [查询末级类目必填属性字典](https://yiluyingzhou.com/guides/ozon-category-attributes) · [新增与维护运费模板](https://yiluyingzhou.com/guides/create-freight-template)
- **订单管理**：[跨店聚合查询与处理订单](https://yiluyingzhou.com/guides/search-ozon-orders) · [多店买家消息集中回复](https://yiluyingzhou.com/guides/manage-buyer-messages) · [商品问答 Q&A 集中答复](https://yiluyingzhou.com/guides/manage-product-qa) · [合规处理买家退货申请](https://yiluyingzhou.com/guides/handle-ozon-returns) · [新建集包货位 BOX 归集发运](https://yiluyingzhou.com/guides/create-shipping-box)
- **仓库 WMS**：[新建自营仓/代发仓与 1688 地址](https://yiluyingzhou.com/guides/create-warehouse) · [规划库区/货架/层位仓位](https://yiluyingzhou.com/guides/create-storage-bin) · [多仓库存与仓位占用总览](https://yiluyingzhou.com/guides/search-warehouse) · [快速检索空余仓位上架](https://yiluyingzhou.com/guides/search-storage-bin) · [查看仓位库存流水对账](https://yiluyingzhou.com/guides/view-inventory-ledger)

---

## 8. 34 Ozon / Lotmi Error Codes Encyclopedia (`E-101 ~ E-604`, incl. `E-312 ~ E-315`) / 34 项报错排障百科

- **Full Index / 报错百科总入口**：[2027 Ozon / Lotmi 34 项高频报错码与拒审排查百科](https://yiluyingzhou.com/errors)

### Newly Added High-Frequency Listing Error Codes (`E-312 ~ E-315`) / 最新扩容报错词条

| Code 编号 | Error Symptom / Ozon API Message 报错现象 | Key Fix Checklist 核心修复要点 | Full Guide 详细排障页 |
| :--- | :--- | :--- | :--- |
| **E-312** | 售价未设置 / 批量上传缺价阻断 | 补填与目标店铺币种一致的售价（`RUB ₽ / CNY ¥`），混币店铺分币种上传 | [E-312 售价未设置排查](https://yiluyingzhou.com/errors/ozon-publish-price-not-set) |
| **E-313** | `INCORRECT_DENSITY`（包装尺寸与重量密度异常） | 回退编辑器核对毫米与克换算（`1 cm = 10 mm`, `1 kg = 1000 g`），防小数点错位 | [E-313 INCORRECT_DENSITY 排查](https://yiluyingzhou.com/errors/ozon-incorrect-density-error) |
| **E-314** | `SPU_ALREADY_EXISTS_IN_ANOTHER_ACCOUNT` | 勿反复盲点重试；修改 `offer_id` 为店铺内唯一新货号后重新提交 | [E-314 货号被占用排查](https://yiluyingzhou.com/errors/ozon-spu-already-exists-another-account) |
| **E-315** | `PRODUCT_IS_NOT_CREATED`（补库存提示建卡未完成） | 24 小时内等待异步重试并点「核对 Ozon」查真实过审状态，勿重复盲点补库存 | [E-315 PRODUCT_IS_NOT_CREATED 排查](https://yiluyingzhou.com/errors/ozon-product-is-not-created) |

### Core High-Frequency Troubleshooting Lookup / 核心高频报错速查

| Code 编号 | Module 模块 | Troubleshooting Guide 排查指南 |
| :--- | :--- | :--- |
| **E-101** | 授权 | [Ozon / Lotmi 店铺授权报错 401 / 403 或 API 密钥权限不足](https://yiluyingzhou.com/errors/ozon-api-401-403-auth-failed) |
| **E-105** | 授权 | [Ozon 升级 Lotmi 后同步订单或仓库映射异常](https://yiluyingzhou.com/errors/lotmi-migration-shop-auth-issue) |
| **E-201** | 插件 | [从 Ozon / 1688 采集商品只有 1 张图片或 Service Worker 无效](https://yiluyingzhou.com/errors/ozon-collect-only-one-image) |
| **E-202** | 插件 | [提示未检测到探鹿者插件或点击图标无反应](https://yiluyingzhou.com/errors/plugin-not-detected-or-outdated) |
| **E-301** | 刊登 | [缺少末级类目必填属性（Attribute Required）或字典值无效](https://yiluyingzhou.com/errors/ozon-missing-mandatory-attributes) |
| **E-303** | 刊登 | [主图拒审或后台无图：比例非 3:4、像素过低或残留中文水印](https://yiluyingzhou.com/errors/ozon-image-aspect-ratio-3-4-rejected) |
| **E-305** | 刊登 | [商品过审但前台一直显示「无货 / 不可售」（rFBS 仓库库存同步）](https://yiluyingzhou.com/errors/ozon-fbs-stock-sync-failed) |
| **E-306** | 刊登 | [划线价 `old_price` 比例不合规或降价过大进价格隔离](https://yiluyingzhou.com/errors/ozon-price-discount-validation-error) |
| **E-309** | 刊登 | [体积重计抛导致跨境运费暴涨亏本（`L×W×H ÷ 5000/6000`）](https://yiluyingzhou.com/errors/ozon-volumetric-weight-shipping-loss) |
| **E-601** | 采购 | [1688 自动下单提示取不到可下单的 1688 子规格](https://yiluyingzhou.com/errors/po-1688-missing-spec-error) |

<details>
<summary><strong>Expand remaining 20 verified error codes (`E-102 ~ E-604`) / 展开其余 20 项完整报错词条</strong></summary>

- **账号与权限**：[E-102 授权店铺数达套餐上限或跨号重复绑定](https://yiluyingzhou.com/errors/shop-quota-limit-reached) · [E-103 子账号达上限或功能未开通](https://yiluyingzhou.com/errors/sub-account-or-feature-limit) · [E-104 子账号菜单不全或无可用店铺](https://yiluyingzhou.com/errors/sub-account-missing-menu-or-shop)
- **采集排查**：[E-203 采集 1688 商品失败、规格价格错位或滑块验证](https://yiluyingzhou.com/errors/ozon-1688-spec-price-collect-mismatch)
- **刊登与审核**：[E-302 包装尺寸 mm / 重量 g 缺失或填错](https://yiluyingzhou.com/errors/ozon-dimension-unit-mm-g-mistake) · [E-304 `offer_id` 重复或条码冲突](https://yiluyingzhou.com/errors/ozon-duplicate-offer-id-barcode) · [E-307 缺少品牌授权或命中禁限售词](https://yiluyingzhou.com/errors/ozon-brand-trademark-prohibited-words) · [E-308 结算币种 CNY/RUB/USD 不一致](https://yiluyingzhou.com/errors/ozon-currency-mismatch-or-video-fail) · [E-310 类目选错导致高佣金或无曝光](https://yiluyingzhou.com/errors/ozon-wrong-category-high-commission) · [E-311 长时间卡在审核中/处理中](https://yiluyingzhou.com/errors/ozon-product-stuck-in-moderation)
- **AI 商拍与额度**：[E-401 AI 生图颜色或欧规插头规格偏移](https://yiluyingzhou.com/errors/ai-image-color-or-plug-drift) · [E-402 生图额度/余额不足或未首绑真店](https://yiluyingzhou.com/errors/ai-quota-or-balance-insufficient) · [E-403 生图队列超时（E5302/E5001）或内容合规校验（E4201）](https://yiluyingzhou.com/errors/ai-queue-busy-or-safety-filter)
- **订单与利润**：[E-501 后台出单但 ERP 列表未同步](https://yiluyingzhou.com/errors/order-not-syncing-or-delayed) · [E-502 申请运单号失败或面单打印空白](https://yiluyingzhou.com/errors/order-tracking-or-pack-failed) · [E-503 利润报表采购成本为 0 或毛利偏差](https://yiluyingzhou.com/errors/profit-cost-zero-or-inaccurate) · [E-504 备货超时预警与店铺取消率防限流](https://yiluyingzhou.com/errors/ozon-order-cancellation-rate-alert)
- **1688 采购与仓库**：[E-602 随单附送小赠品如何绑定或核销](https://yiluyingzhou.com/errors/po-gift-sku-how-to-handle) · [E-603 1688 收货仓库置灰提示地址不完整](https://yiluyingzhou.com/errors/po-warehouse-address-incomplete) · [E-604 1688 账号未绑定、跨号重复绑定或待付款同步单号](https://yiluyingzhou.com/errors/po-1688-account-unbound-or-unpaid)

</details>

---

## 9. Contributing & Maintenance / 贡献指南与维护说明

- **Pull Requests Welcome / 欢迎提交 PR**：Feel free to open an issue or PR to add new Ozon / Lotmi API wrappers, updated 2027 customs/VAT rate announcements, logistics calculators, or verified seller tools. Please keep descriptions objective, factual, and free of unverified claims.
- **Technical Notes & Changelog / 技术专栏同步**：Additional Ozon Seller API troubleshooting and cross-border engineering notes are mirrored on [CSDN 技术博客（YLYZerp）](https://blog.csdn.net/YLYZerp).
- **License**：Documentation and code snippets in this repository are released under the **MIT License**.
