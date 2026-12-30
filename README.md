# Japan-based buyers of US multifamily — 2025–2026

**Scope:** US multifamily property sales, sale date 2025-01-01 → 2026-12-30 (past two years), buyers whose company headquarters address is in Japan.

**Source:** live CoStar Sale Comps search via the VPS bridge, 2026-12-30.
`POST /home/api/v1/search/sale-comps/companies` with `associationType: 1` (buyers),
`Property.PropertyTypes: [11]` (Multifamily), `SaleStatuses: [5]` (Sold),
`SoldDate.Minimum: 2025-01-01`, US bounding box.

**Result:** 32 Japan-based buyers, 74 sales, $3,652,541,825 total sale value.

## Buyers

| Buyer | HQ | Sales | Sale value |
|---|---|---:|---:|
| Mitsubishi Estate Co., Ltd. | Chiyoda-Ku, TKY | 12 | $1,428,677,000 |
| Hulic Co., Ltd. | Chuo-Ku, TKY | 8 | $732,050,000 |
| Sun Frontier Fudousan Co., Ltd. | TKY | 8 | $98,363,000 |
| ORIX Corporation | Minato-Ku, TKY | 6 | $115,100,000 |
| Kenedix, Inc. | Chiyoda-Ku, TKY | 5 | $410,000,000 |
| Yamasa Group |  | 4 | $0 |
| Daito Trust Construction Co Ltd | TKY | 3 | $45,999,325 |
| Tokyu Fudosan Holdings Corp | Shibuya-Ku, TKY | 2 | $62,137,500 |
| Hankyu Hanshin Properties Corporation | Osaka, OSA | 2 | $59,460,000 |
| General Co. LTD |  | 2 | $12,160,000 |
| Sekisui House | Osaka, OSA | 1 | $299,000,000 |
| Fuyo General Lease Co., Ltd. | TKY | 1 | $176,500,000 |
| Success Pro Co., Ltd. | TKY | 1 | $42,600,000 |
| Sanyo Sangyo Inc. |  | 1 | $26,000,000 |
| YOKOMORI MFG.Co.,LTD. | TKY | 1 | $22,800,000 |
| Maruishi Pharmaceutical Co., Ltd. | OSA | 1 | $18,150,000 |
| Hanshin Juken | Osaka-Shi, OSA | 1 | $18,025,000 |
| Hikari Power Z Co Ltd |  | 1 | $15,200,000 |
| Kajima Corporation | TKY | 1 | $14,000,000 |
| Mitsui Fudosan Co., Ltd. | TKY | 1 | $11,500,000 |
| Sanwa Holdings Corporation | Shinjuku City, TKY | 1 | $10,850,000 |
| Norbil Trust Co., Ltd. | Minato-Ku, TKY | 1 | $10,400,000 |
| Kyu Kim |  | 1 | $6,650,000 |
| Tatsuya Hagiwara |  | 1 | $3,550,000 |
| Takefumi Uematsu | MIY | 1 | $3,150,000 |
| Keiko Kawai | EHI | 1 | $2,820,000 |
| Yukinori Kamibayashi | KAG | 1 | $2,750,000 |
| BELLUNA Co., Ltd. | Saitama, SAI | 1 | $2,450,000 |
| Syowa Sangyo Inc |  | 1 | $2,200,000 |
| Tazono Urban Corporation |  | 1 | $0 |
| Tokio Marine Asset Management Co., Ltd. | Chiyoda City, TKY | 1 | $0 |
| Marubeni Corporation | Chiyoda-Ku, TKY | 1 | $0 |

## Method and caveats

- The buyer-company aggregate caps at 2,000 companies per search, so the US was partitioned into an adaptive grid of bounding boxes (93 calls, 32,644 unique buyer companies).
- For the companies in the global top-2,000 by sale value, counts/values are the global search totals; for smaller buyers they are the sum across partitions and may be lower bounds.
- "Based in Japan" = company HQ address in Japan (state TKY/OSA or Japanese postal/ward pattern). Japanese-parent companies with US addresses (e.g. Mitsui Fudosan America, ORIX USA, Sekisui House Asset Management) are recorded separately and not included.
- The list includes a few individual buyers (e.g. Kyu Kim, Tatsuya Hagiwara).
- This is US multifamily only (the CoStar account's product); it does not cover other property types.

## Contacts

Added 2026-12-30.

| File | What it is |
|---|---|
| `japan_buyers_contacts.csv` | One row per person (545 rows) |
| `japan_buyers_contacts.json` | Same, with company summary |
| `japan_buyers_company_contacts.csv` | One row per buyer: HQ, phone, website, employees, counts |

**Coverage:** 18 of the 32 buyers have individual contacts (545 people, 463
with email, 532 with phone). The other 14 have company-level phone/website in
`japan_buyers_company_contacts.csv` where CoStar holds them.

**Sources:**
- `companiesSync.companyDetailSync(companyKey)` — company phone/website/
  employees and **executive contact keys** (49 executives across 11 buyers),
  one aliased GraphQL request for all 32 companies.
- `contactSync.contactListSync(keys)` — hydrate executive keys (20 per request).
- `contactSync.contactSearchWithListSync` with
  `contact.company.companyKey` — Directory contacts for each company (32
  requests, one per company).

**Caveat:** the Directory query for a company can return people at its
subsidiaries/affiliates (e.g. Mitsui Fudosan America, ORIX USA); the
`contact_company` column shows the person's actual company.
