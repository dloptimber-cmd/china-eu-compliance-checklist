# China USCC & GSXT Verification Cheatsheet (Factory vs. Trader)

Every legally registered business in Mainland China has a unique **18-character Unified Social Credit Code (统一社会信用代码 / USCC)** searchable on China's public registry (GSXT — `gsxt.gov.cn`).

## Decoding the 18-Digit USCC
| Position | Length | Meaning | Common Value for Suppliers |
|---|---|---|---|
| **1** | 1 char | Registration Authority | `9` = Market Supervision Administration (commercial enterprise) |
| **2** | 1 char | Entity Category | `1` = Enterprise (公司/工厂), `2` = Sole Proprietorship (个体工商户) |
| **3–8** | 6 digits | Administrative Region Code | e.g., `440300` = Shenzhen, `441900` = Dongguan, `330200` = Ningbo, `330782` = Yiwu |
| **9–17** | 9 chars | Organization Code | Unique core entity identifier |
| **18** | 1 char | Check Digit | Mod-31 checksum digit |

> **Quick Sanity Check:** If a supplier claims to be a "Shenzhen Factory" (`4403xx`) but their USCC starts with `91330782...` (Yiwu trading hub) or `92...` (tiny sole proprietorship), stop and investigate immediately.

## Key Chinese Business Scope Keywords (经营范围)
- **OEM / Real Factory Signals:** `生产` (production), `制造` (manufacturing), `加工` (processing), `装配` (assembly), `研发` (R&D).
- **Trading Company Signals:** `销售` (sales), `批发` (wholesale), `零售` (retail), `贸易` (trading), `互联网销售` (e-commerce sales), `货物进出口` (import/export of goods).

## High-Priority Red Flags on GSXT
1. **经营异常名录 (Abnormal Operations List):** Supplier failed to file annual reports or could not be reached at its registered address.
2. **严重违法失信 (Seriously Dishonest Entity List):** Major regulatory or legal enforcement violation — immediate walk-away.
3. **Paid-In Capital = 0 + <5 Insured Staff:** High counterparty risk if you need to recover a defective-batch claim.

---
*Want a complete bilingual USCC audit template and ready-to-send Mandarin verification prompts? See [zqdesk.trade](https://zqdesk.trade/) ($29 Supplier Vetting Kit / $69 Bundle).*
