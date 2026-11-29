# Evidence, 30 Nov 2026

- `listing-desk-torn.json`: a live Listing Desk run on Tornado Cash (TORN), 29 Nov 23:01 UTC, from the public form at https://telegraph-topaz.vercel.app/desk/new. 5 paid requests, $0.05 test USDC, signed memo (hash and signature in the file). Decision REVIEW: the contract audit came from a miner that does not declare SMART_CONTRACT_AUDIT_GENERAL, so the desk did not use it. The issuer screen found no OFAC match, which is correct today: OFAC removed Tornado Cash from the SDN list on 21 Mar 2025.

Live runs from the public form are not stored on the serverless host, so this record is kept here.
