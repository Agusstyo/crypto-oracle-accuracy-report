Crypto Oracle API — Accuracy Test Report
=========================================
API: https://crypto-oracle.akuncuanarypto.workers.dev/price (x402 v2, $0.001 USDC/call on Base)
Tested: 2026-12-03, 01:19–01:22 UTC
Method: 3 paid x402 calls (BTC, ETH, SOL) from a Base wallet; each oracle price compared
against CoinGecko's public price fetched seconds before/after the paid call.
Payment settlements (Base):
- BTC: https://basescan.org/tx/0xf6ab41315e32dd956fab8d0c1834a1c6942b2bbf96aa38cdcbd17f765daf0195
- SOL: https://basescan.org/tx/0xdeab44bd4544bf73479f44915e39afdcdf4a17c8dd55e591cd722a19c3028953
- ETH: https://basescan.org/tx/0xd9d95a4a50f93129065a058f3ed09975a65e72814c2f4bfa63bbf508acb2acf8

Results
-------
1) Bitcoin (GET /price?coin=bitcoin)
   Oracle:    price_usd 59138.01, change_24h_percent -0.8504, as_of 2026-12-03T01:19:28Z
   CoinGecko: 59122 at 01:19:03Z (24h -0.8951%), 59167 at 01:20:36Z (24h -0.8787%)
   Difference: +0.027% vs the 01:19:03Z reading — MATCH (within 1%)
   Response time: 20,457 ms end-to-end (402 quote phase 19,499 ms; paid request itself 836 ms)

2) Solana (GET /price?coin=solana)
   Oracle:    price_usd 70.95, change_24h_percent -1.6359, as_of 2026-12-03T01:20:35Z
   CoinGecko: 70.79 at 01:19:03Z (24h -1.9897%), 70.88 at 01:20:36Z (24h -1.9264%)
   Difference: +0.099% vs the 01:20:36Z reading — MATCH (within 1%)
   Response time: 6,494 ms end-to-end (quote 5,392 ms; paid request 1,069 ms)

3) Ethereum (GET /price?symbol=ETH — see Issues for why symbol was used)
   Oracle:    price_usd 1657.00, change_24h_percent -0.1878, as_of 2026-12-03T01:21:46Z
   CoinGecko: 1657.19 at 01:21:46Z (24h -0.1759%)
   Difference: -0.011% — MATCH (within 1%)
   Response time: 1,477 ms end-to-end (quote 565 ms; paid request 866 ms)

Issues found
------------
1) ?coin=ethereum consistently times out. Two GET attempts to /price?coin=ethereum
   (01:20Z and 01:21Z) both exceeded the 30-second client timeout with no response
   (failed requests are not charged). The same coin via ?symbol=ETH answered in
   ~0.9 s. This points to a slow/flaky server-side path for the ethereum coin-id
   lookup specifically. ?coin=bitcoin also timed out once (01:17Z) before succeeding
   on retry; ?coin=solana worked first try.
2) SOL change_24h_percent differs from CoinGecko's. Oracle reported -1.6359% while
   CoinGecko showed -1.93% to -1.99% at the same moments (~0.3 percentage points
   apart), even though the SOL price itself matched within 0.1%. The 24h reference
   window or caching on the oracle side likely differs from CoinGecko's.
   (BTC and ETH 24h changes matched CoinGecko within ~0.05 pp.)
3) Minor: POST /price returns 404 {"error":"not found"} — expected for a GET-only
   API, noted for completeness. The 402 challenge, discovery document
   (/.well-known/x402) and OpenAPI spec all validate cleanly (11/11 checks).

Verdict
-------
Prices are accurate: all three matched CoinGecko within 0.1%, with fresh as_of
timestamps (seconds old) and correct symbols/currency fields. The x402 payment
flow works end to end (3 settlements on Base, ~1 s settle time). The one real
reliability issue is the ?coin=ethereum timeout — worth fixing server-side,
since agents calling by coin id (as the docs suggest) will hit it.
