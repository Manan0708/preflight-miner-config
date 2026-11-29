# Paid app runs, 2026-11-29 (Ethereum Sepolia testnet)

Every paid ask below was paid from the Telegraph escrow deposit with test USDC. Each carries its receipt (`receipt_hash`, `rail: "escrow"`), and the run record names the Provider of every finding, including the answers tried and set aside.

Escrow account after all of today's runs, from the public ledger (`https://devnode.telegraphprotocol.com/v1/ledger/account/0x9B3c9555c28CA6cc1D07085d5fE81D9d229f0975`): deposited 5,000,000, charged 3,360,000, with 740,000 unbilled, available 900,000.

## Counterparty Check (#192 Legal, #191 Institutional Markets): Huawei Technologies Co., Ltd.

Input: `input-counterparty-huawei.json`. Huawei is on the US BIS Entity List and on OFAC's Non-SDN Chinese Military-Industrial Complex Companies list. It is not on the SDN list. That makes it the case where a "no match" on SDN alone would wrongly read as clean.

| Run record | Paid asks | Cost | Decision |
|---|---|---|---|
| `2026-11-29T04-02-32-572Z-huawei-technologies.json` | 15 | $0.15 | **STOP** |

What the run found:

- **Sanctions:** Telegraph Sentinel (miner 501) answered `matched: false`, score 0, naming no list. The check does not treat an answer that names no list as a clean screen, so it asked again. Sanctions Name Evidence (miner 710637) gave a match score of 1 with the result left empty, which the check reads as a possible match. A person must confirm it, so the run stops.
- **Registry record:** VulnRank (miner 7310099) returned an unrelated company, SHENZHEN LDROBOT CO., LTD (registration 91440300MA5ETL7D53), as Huawei's record. The check did not use it. The next Provider (DataWire, miner 7393) returned no legal name, so the record is left unverified.
- **Regulatory filings:** 8 filings in the last 12 months mention "Huawei Technologies" (miner 88715). Two of them are national-security designations or restrictions, including the notice of the designation of Chinese military companies. The check flags them for a person to read.
- **Adverse media:** a search answer (miner 78432) links Huawei to a risk term. The check flags it for a person.
- **Claim check** ("Huawei is headquartered in Shenzhen, China"): the routed ask went to Zenodo Records (miner 75005), whose answer was a raw search dump. A second opinion (FactWire, miner 7420) answered "Unverified". So no verdict was given, and the check says so.

No code change was needed for this run. The 23 Nov sanctions fixes held.

## Listing Desk (#189 Exchange): Curve DAO (CRV)

Input: `input-listing-desk-crv.json`. CRV on Ethereum (`0xD533a949740bb3306d119CC777fa900bA034cd52`, symbol read on-chain). Before the run, `totalSupply` on a public RPC read 2,438,228,995 CRV. DEX Screener's deepest CRV/WETH pool held about $1.16 million (`0x4eBdF703948ddCEA3B11f675B4D1Fba9d2414A14`), and the deepest CRV pool of any pair held about $4.5 million.

| Run record | Paid asks | Cost | Decision |
|---|---|---|---|
| `2026-11-29T04-08-29-334Z-crv.json` | 9 | $0.09 | REVIEW |
| `2026-11-29T04-15-05-408Z-crv.json` (after the fix) | 17 | $0.17 | REVIEW |

The first run passed four answers that were about the wrong thing:

| Check | Paid answer | What it should be |
|---|---|---|
| Total supply (Circle Stable Supply, miner 154005) | 69,581,657,042 CRV, which is about USDC's supply | 2,438,228,995 on-chain |
| Pool liquidity (TxLens, miner 9002) | CRV/WETH $294,529,149 | about $1.16 million |
| Social authenticity (TxLens, miner 9002) | `likely_bot`, 0.8, for **@CurveFi** | we asked about @CurveFinance |
| Issuer sanctions screen (Sentinel, miner 501) | `matched: false`, `lists: null` | names no list, so not a clean screen |

The fix is Telegraph commit 448f76d:
- Total supply is held against the contract's own `totalSupply`.
- Pool liquidity is held against the deepest public pool for the pair.
- A bot verdict must be about the account asked.
- An issuer "no match" must name more than one list. Counterparty Check has applied this rule since 23 Nov.

What the rerun did:
- **Total supply:** it set aside Circle Stable Supply's USDC figure again, and two answers about other assets (miners 154006 and 27741). It then used Truvian (miner 8453): 2,438,229,155 CRV, matching the contract.
- **Sanctions:** it set aside Sentinel's no-list answer and an EU-only answer (miner 78001). It used Sanctions Name Evidence (miner 710637): no match on OFAC SDN, OFAC non-SDN, UK, Canada and others.
- **Pool liquidity:** it set aside TxLens's $294.5M and Truvian's $126,062, both far from the public $1.16M. The check stays unverified.
- **Social:** TxLens again assessed @CurveFi. Two other Providers answered "inconclusive" for @CurveFinance. The check stays unverified.

The rerun goes to REVIEW for those two checks. Another reason is the same as in earlier reviews: the only contract-audit answer came from a miner that does not declare `SMART_CONTRACT_AUDIT_GENERAL` (#224).

## Allocation Agent (#200 Mining & Power): a correction

`GRID_POWER_PRICE_GENERAL` scores the **CAISO day-ahead** LMP for the interval; the intent's response spec says so. Since 23 Nov the agent had held paid prices to CAISO's **real-time** price instead. That was our mistake.

| Run record | Paid asks | Cost | Call | Why |
|---|---|---|---|---|
| `2026-11-29T04-08-55-880Z-th_np15_gen-apnd.json` | 3 | $0.03 | HOLD | TxLens $49.99, held to real-time $79.08 |
| `2026-11-29T04-09-16-480Z-th_sp15_gen-apnd.json` | 3 | $0.03 | HOLD | TxLens $45.65, held to real-time $67.50 |
| `2026-11-29T04-15-39-281Z-th_np15_gen-apnd.json` | 6 | $0.06 | HOLD | second opinion (our own miner, 20260828) $49.99: the same figure |
| `2026-11-29T04-16-19-693Z-th_sp15_gen-apnd.json` | 6 | $0.06 | HOLD | second opinion (20260828) $45.65: the same figure |
| `2026-11-29T04-22-30-678Z-th_np15_gen-apnd.json` (after the fix) | 3 | $0.03 | **LEASE** | $49.99 = CAISO day-ahead; leasing nets $35.01/MWh against -$8.98 for hashing |
| `2026-11-29T04-22-59-369Z-th_sp15_gen-apnd.json` (after the fix) | 3 | $0.03 | **HASH** | $45.65 = CAISO day-ahead; hashing nets $9.37/MWh |

Two Providers giving the same figure to the cent is what exposed the mistake. Checked against CAISO's day-ahead prices for the same hours, earlier runs split into two groups:
- **Answers that were right, which our check wrongly held:** 11 runs from 24 to 29 Nov. They came from miners 714106, 7310042 and TxLens (9002), and from our own 20260828. This includes the 27 Nov 13:00 NP15 run reported earlier as "$42.95 against CAISO's $35.18": $42.95 was the exact day-ahead price.
- **Answers that were wrong, which are still caught:**
  - miner 6164: $41.20 at every hour on 22–23 Nov, against day-ahead prices of $59.77–84.20;
  - miner 190131: $144.56 on 25 Nov 03:00, against $60.59;
  - ChainSight (miner 302): $45.20 for SP15 on 27 Nov 17:00, against $0.93.

Telegraph commits:
- **0fc7453:** the comparison now runs inside the check, so a far-off answer buys a second opinion from another Provider instead of holding the site.
- **7361349:** the reference is the day-ahead price.
