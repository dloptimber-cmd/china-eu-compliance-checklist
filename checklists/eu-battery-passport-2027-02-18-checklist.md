# EU Battery Passport (Regulation EU 2023/1542) — 2027-02-18 Readiness Checklist

Starting **February 18, 2027**, **Article 77 of Regulation (EU) 2023/1542** mandates a digital **Battery Passport** accessible via QR code for every:
- **EV battery** (Electric Vehicle)
- **LMT battery** (Light Means of Transport — e-bikes, e-scooters)
- **Industrial battery > 2 kWh** (stationary energy storage, commercial/industrial packs)

> **Operational Reality:** Software platforms sell empty DPP portals (€49–€490/month), but the real bottleneck for EU importers is **collecting and normalizing messy Chinese cell/pack factory specs, UN38.3 reports, and BMS data** into clean English schemas.

## 1. Scope & Timeline Verification
- [ ] Confirm whether your SKU falls into **EV**, **LMT**, or **Industrial > 2 kWh** category.
- [ ] Confirm your target EU placement-on-market date relative to **2027-02-18** *(note: carbon footprint fields remain phased per delegated acts, and supply-chain due diligence enforcement shifted to 2027-08-18 — verify current delegated-act status with your compliance partner)*.

## 2. Core Upstream Data to Request From Your Chinese Cell & Pack Factory
- [ ] **Entity & Manufacturing Identifiers:** Legal manufacturer name, USCC, plant location, manufacturing date (month/year), and unique battery model/serial identifier.
- [ ] **Technical & Performance Specs (Annex XIII):** Battery chemistry (e.g., LFP, NMC), rated capacity (Ah), nominal/min/max voltage (V), energy capacity (Wh/kWh), expected lifetime (cycles & calendar years), C-rate, and temperature operating range.
- [ ] **Material Composition & Hazardous Substances:** Critical raw materials breakdown (Co, Li, Ni, Pb), cathode/anode/electrolyte chemistry, and hazardous-substance declarations (mercury, cadmium, lead).
- [ ] **Safety & Transport Evidence:** Current-year **UN38.3** test summary, **MSDS/SDS**, extinguishing agent specification, and **CE / IEC 62133 / IEC 62619** test reports matching the exact pack model.
- [ ] **BMS & Repairability Docs:** Disassembly/dismantling manual, spare-parts availability contact, and BMS data-access documentation (State of Health / State of Charge parameters where applicable).

## 3. QR Code & DPP Platform Handoff
- [ ] Validate all collected Chinese factory sheets into a single normalized English JSON/CSV/Excel master schema.
- [ ] Confirm QR code durability & placement on the battery enclosure before final packaging print run.

---
*Need help chasing and structuring Chinese cell/pack factory data for your DPP platform without €5,000+ consulting retainers? Explore the **China-to-EU Battery Passport Data Bridge** at [zqdesk.trade/battery-passport/](https://zqdesk.trade/battery-passport/).*
