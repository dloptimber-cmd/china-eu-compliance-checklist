# China Sourcing & EU/UK Compliance Checklists

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Plain-text field checklists and Mandarin WeChat verification scripts for EU and UK importers buying from Chinese factories.

I'm Ziqian Wang, based in Beijing. I keep my working notes here so importers don't learn China-side compliance traps the hard way after wiring a deposit. All Markdown files in this repo are MIT-licensed and work offline.

*Last checked: 2026-12-30*

## Checklists in This Repo

| File | Scope | When to Use |
| --- | --- | --- |
| [`checklists/10-point-china-supplier-preorder-checklist.md`](checklists/10-point-china-supplier-preorder-checklist.md) | 10-point pre-deposit check (USCC, business scope, bank match, lab reports, Incoterms). | Before wiring a 30% deposit to a new supplier. |
| [`checklists/uscc-gsxt-verification-cheatsheet.md`](checklists/uscc-gsxt-verification-cheatsheet.md) | 18-digit China USCC (GB 32100-2015 Mod-31) lookup and GSXT factory-vs-trader keywords. | When an Alibaba or 1688 seller claims "direct factory." |
| [`checklists/eu-gpsr-2023-988-technical-file-skeleton.md`](checklists/eu-gpsr-2023-988-technical-file-skeleton.md) | Art. 9, 16, and 19 technical-file folder layout and Amazon.de listing check. | Before paying an EU Responsible Person hourly review fees. |
| [`checklists/eu-battery-passport-2027-02-18-checklist.md`](checklists/eu-battery-passport-2027-02-18-checklist.md) | Annex XIII data fields and Chinese cell/pack supplier request items. | Before locking BOMs for LiFePO4, LMT, or >2 kWh packs. |

## Regulatory Timeline (Primary Sources)

| Regulation | Primary Legal Text | Status / Key Date | China-Side Friction Point |
| --- | --- | --- | --- |
| EU GPSR | [Reg. (EU) 2023/988](https://eur-lex.europa.eu/eli/reg/2023/988/oj) (Art. 9, 16, 19) | Applicable since 13 Dec 2024 | Amazon.de blocks ASINs for missing EU RP electronic addresses, SKU mismatches, or 1-page CoCs without an ISO/IEC 17025 EN test report. |
| EU PPWR | [Reg. (EU) 2025/40](https://eur-lex.europa.eu/eli/reg/2025/40/oj) | In force 11 Feb 2025. Applies from 12 Aug 2026 | Packaging converters quote gross weight instead of per-material tare grams. That breaks [German LUCID](https://www.verpackungsregister.org/) and Annex VII files. |
| EU CBAM | [Reg. (EU) 2023/956](https://eur-lex.europa.eu/eli/reg/2023/956/oj) (amended by [Reg. (EU) 2025/2083](https://eur-lex.europa.eu/eli/reg/2025/2083/oj)) | Definitive period from 1 Jan 2026 | EN 10204 3.1 mill certs have zero CO2 data. 50-tonne mass threshold applies. 2026 steel/aluminium covers direct and precursor emissions. |
| UK CBAM | [GOV.UK CBAM Guidance](https://www.gov.uk/guidance/carbon-border-adjustment-mechanism) (Finance Act 2026) | Effective 1 Jan 2027 | Separate from EU CBAM. £50,000 rolling 12-month / 30-day forward customs-value threshold. Covers direct and precursor emissions (indirect electricity deferred to 2029+). |
| EU Battery Reg | [Reg. (EU) 2023/1542](https://eur-lex.europa.eu/eli/reg/2023/1542/oj) (Annex XIII) | Battery Passport mandatory from 18 Feb 2027 | Covers EV, LMT (e-bike/e-scooter), and industrial packs >2 kWh. Pack assemblers rarely hold upstream cell records unless asked pre-PO. |

## Copy-Paste Mandarin WeChat Verification Scripts

Chinese factory sales reps rarely read long English compliance PDFs over email. Short Mandarin messages on WeChat get real answers fast. Each script includes an English summary and the evasive replies that flag a middleman.

### 1. GSXT USCC & Workshop Check (Unverified Alibaba / 1688 Leads)

Use this before paying a deposit to a cold Alibaba or 1688 lead. Skip the date-stamped video demand with established Tier-2 OEMs, or they'll just ignore you. Check the 18-digit USCC on [GSXT](https://www.gsxt.gov.cn/) and inspect the business scope (`经营范围`) for `生产` or `制造`. If it only lists `进出口`, `贸易`, or `销售`, it's a trading company.

Practical catch: `gsxt.gov.cn` routinely geoblocks non-Mainland IPs and throws Chinese CAPTCHAs. If it won't load from abroad, ask a Mainland contact to pull it. You can also request a full-page timestamped extract from Qichacha (`企查查`) or Tianyancha (`天眼查`) alongside the license photo.

```text
你好，下单前我们财务和合规部门需要核对三项基础资料，麻烦发一下：
1. 贵司最新《营业执照》完整清晰照片（能看清18位统一社会信用代码和经营范围）；
2. 收款对公账户名称是否与营业执照抬头完全一致？若走香港离岸账户，请说明两家公司关系；
3. 麻烦拍一段10秒左右现场小视频：从工厂大门厂牌走进生产车间，镜头里带一下当天日期（纸条或手机时间都可以）。
资料核对没问题我们就推进样品/合同，谢谢配合。
```

- What it asks: Full business license photo showing the 18-digit USCC and business scope. Confirmation that the bank account matches the license entity (or shareholding proof for a Hong Kong offshore account). A 10-second uncut clip walking from the gate signboard into the workshop with today's date visible.
- Red-flag replies: Cropping `经营范围` out of the license photo. Claiming "confidentiality" to dodge the 10-second clip. Filming a gate signboard (`厂牌`) whose Chinese company name doesn't match the `名称` on the business license (a classic trader trick using a partner factory). Pushing an unrelated HK shell bank account.

### 2. Amazon.de EN Test Report & Per-Material Packaging Tare Weight

Use this when a supplier sends a generic 1-page CoC from a non-accredited Shenzhen agency without the ISO/IEC 17025 EN test report. It also fixes the gross-weight trap.

Note on EU PPWR (applying since 12 Aug 2026): Article 5(4) heavy-metal caps (100 mg/kg) apply to all packaging. Article 5(5) PFAS limits apply specifically to food-contact packaging. Don't demand a food-contact PFAS declaration from a plain carton converter unless your SKU touches food.

```text
你好，这批货要上德国亚马逊（Amazon.de），合规审核很严，麻烦帮忙确认两件事：
1. 检测报告：我们需要具备ISO/IEC 17025资质的第三方实验室出具的完整英文EN测试报告（带报告编号和实验室官网可查链接），不能只给一页CE声明或非认可机构证书。报告上的产品型号/SKU必须和外箱及本体铭牌一致。
2. 包装分材质克重（德国LUCID和欧盟PPWR用）：请不要只报毛重，麻烦按单个SKU拆开称一下纯包装皮重（单位：克）：
   - 瓦楞纸箱/彩盒：___ g
   - PE塑料袋/气泡袋：___ g
   - 珍珠棉(EPE)/吸塑内托：___ g
   - 说明书/纸卡：___ g
这两项确认好我们就能锁包装规格，辛苦核一下。
```

- What it asks: Full English EN test report from an ISO/IEC 17025 lab with report number and online lookup link, matching the SKU on the product and outer carton. Net packaging tare weight per SKU in grams split by corrugated box, PE/bubble bag, EPE foam/tray, and paper insert.
- Red-flag replies: Claiming "this CE works for all European buyers" while hiding the report number. Sending a report under a different model code. Replying with one gross carton weight in kilograms.

### 3. LiFePO4 Cell UN 38.3 & EU Battery Passport (Annex XIII) Pre-Check

Pack assemblers often buy bare cells from upstream makers like EVE, CATL, REPT, or Gotion. They rarely keep Annex XIII fields on file. Send this before locking the BOM for any EV, e-bike/LMT, or >2 kWh industrial pack shipping to the EU ahead of 18 Feb 2027.

```text
你好，这款磷酸铁锂（LiFePO4）电池包计划出口欧盟，需提前按欧盟电池法规 (EU) 2023/1542 附录XIII（2027年2月18日强制电池护照）备档，麻烦确认贵司能否提供以下电芯与整包资料：
1. 电芯原厂品牌与具体型号（如亿纬/宁德/瑞浦等），以及对应的UN 38.3测试摘要和电芯规格书（Datasheet）；
2. 整包核心参数：电芯化学体系、额定容量（Ah/Wh）、标称电压、以及80% SoH下的循环寿命测试条件与次数；
3. 上游电芯厂目前是否已有碳足迹测算基础数据或再生材料比例说明（没有的话请如实告知，我们提前做备选方案）。
麻烦按实际能提供的项回复一下，谢谢。
```

- What it asks: Upstream cell brand/model plus UN 38.3 test summary and datasheet. Pack chemistry, rated capacity (Ah/Wh), nominal voltage, and cycle-life test conditions at 80% SoH. Honest status on whether the cell maker holds carbon-footprint or recycled-content data.
- Red-flag replies: Saying "Grade-A cells" without naming the cell maker or model code. Promising "full EU compliance" while unable to send a standard UN 38.3 test summary.

### 4. EU & UK CBAM Mill Emissions Pre-Check (Steel, Aluminium, Fasteners)

Map your supplier's 10-digit China HS code to the exact EU/UK 8-digit CN code first (e.g. CN 7318 fasteners fall in scope, while some adjacent hardware codes don't). Confirm whether your annual volume crosses the EU 50-tonne mass threshold or the UK £50,000 threshold (effective 1 Jan 2027). Send this before paying a deposit so you know whether the actual mill can supply emissions data.

```text
你好，这批钢铁/铝材/紧固件要发往欧盟/英国，涉及CBAM碳边境申报（欧盟已进入正式期，英国2027年1月1日生效），普通3.1材质单里没有碳排放数据。下单前麻烦确认两件事：
1. 这批货对应的实际冶炼/轧制钢厂或铝厂全称是什么？
2. 上游钢厂/铝厂能否配合提供生产工艺路线（如高炉/电弧炉）及直接与前体排放基础数据？如目前只走默认排放值，也请如实说明，我们提前算成本。
谢谢配合。
```

- What it asks: Full legal name of the actual smelting or rolling mill behind the order. Whether that mill can supply production-route (e.g. BF-BOF vs EAF) and direct/precursor emissions records beyond a standard EN 10204 3.1 MTC.
- Red-flag replies: Insisting an EN 10204 3.1 MTC is "already enough for European customs." Refusing to disclose the upstream mill name because they're a trading shell.

## Scope, Boundaries & Contributions

These checklists and WeChat scripts are operational references for sourcing and documentation prep. They aren't legal advice, accredited lab testing, customs brokerage, EU-accredited CBAM verification, or EU Authorized Representative / Responsible Person services. Confirm statutory obligations with qualified EU/UK counsel, an accredited lab, or your appointed EU Responsible Person.

Spot an outdated EUR-Lex citation, a CN code edge case, or a sharper Mandarin prompt? Issues and PRs (including standalone Markdown checklists for CBAM or PPWR) are welcome.

<details>
<summary>Optional: 4 redacted reference PDFs (hosted externally to keep binaries out of git, direct links, no signup)</summary>

- [China Supplier USCC Verification Sample (PDF)](https://zqdesk.trade/downloads/Sample_China_Supplier_Verification_Report_ZQDesk.pdf)
- [EU GPSR Technical File Pre-Check Sample (PDF)](https://zqdesk.trade/downloads/Sample_EU_GPSR_Technical_File_PreCheck_ZQDesk.pdf)
- [EU Battery Passport Annex XIII Sample (PDF)](https://zqdesk.trade/downloads/Sample_EU_Battery_Passport_Annex_XIII_Redacted_ZQDesk.pdf)
- [EU CBAM China Factory Emissions Preview (PDF)](https://zqdesk.trade/downloads/zqdesk-cbam-china-factory-sample-preview.pdf)

</details>

Maintained by Ziqian Wang ([ZQDesk](https://zqdesk.trade/)). Licensed under the [MIT License](LICENSE).

*Disclosure: AI tools assist with drafting and translation checks.*
