---
name: crypto-counterparty-intelligence
description: |
  Token safety verdicts, counterparty safe-to-transact checks, OFAC sanctions
  screening and perp funding extremes via x402 (USDC on Base, no API key).
  Use before buying/integrating an unfamiliar Base token, before paying an
  unfamiliar company or wallet, when screening vendor/customer name lists, or
  when polling crowded perp positioning in a trading loop. Origin:
  signalexchange.onrender.com. TRIGGERS: token verdict, liquidity band, rug pull,
  token safety, safe to transact, counterparty check, sanctions, OFAC, SDN,
  perp funding, funding rate, whale transfers, wallet activity,
  due diligence report, counterparty report.
metadata:
  version: 1
---

# Crypto & Counterparty Intelligence (SignalExchange)

Pre-trade and pre-payment evidence for agents, pay-per-request in USDC on
Base via x402. No API key, no subscription. The listed origins in the
`agentcash` skill cover enrichment, social, media, email, phone, jobs,
travel and browser automation; none covers token/counterparty safety,
sanctions screening or perp funding — this skill fills that gap.

Always use `npx agentcash@latest fetch` for these endpoints (never curl or
WebFetch), and verify price/network/payTo from the live 402 challenge before
paying. Discover first if unsure:
`npx agentcash@latest discover https://signalexchange.onrender.com`

## Quick Reference

| Task | Endpoint | Price |
|---|---|---|
| Token safety verdict (on-chain/DexScreener liquidity & market bands, grade) | `GET https://signalexchange.onrender.com/v1/token-verdict?address=<base-erc20>` | $0.005 |
| Token price/liquidity loop primitive | `GET https://signalexchange.onrender.com/v1/token-price?address=<base-erc20>` | $0.002 |
| Holding loop-check: verdict + verdict-history change report + market bands + gas timing, one settlement (poll every 1-6h while holding) | `GET https://signalexchange.onrender.com/v1/loop-check?address=<base-erc20>` | $0.012 |
| Counterparty safe-to-transact verdict (LEI + OFAC + federal awards) | `GET https://signalexchange.onrender.com/v1/safe-to-transact?name=<company legal name>` | $0.02 |
| Batch OFAC SDN screening, up to 10 names | `GET https://signalexchange.onrender.com/v1/sanctions-batch?names=<A,B,...>` | $0.01 |
| Perp funding extremes / crowded positioning (GMX) | `GET https://signalexchange.onrender.com/v1/perp-funding?symbol=ALL` | $0.005 |
| Wallet activity before trusting an address | `GET https://signalexchange.onrender.com/v1/wallet-activity?address=<base-address>` | $0.01 |
| Large USDC whale flow on Base | `GET https://signalexchange.onrender.com/v1/whale-transfers?min=10000` | $0.01 |
| Gas timing before a transaction | `GET https://signalexchange.onrender.com/v1/gas-network?chain=base` | $0.002 |

## Exact examples

```bash
# Before buying/integrating a token: verdict first ($0.005)
npx agentcash@latest fetch 'https://signalexchange.onrender.com/v1/token-verdict?address=0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913'

# Before paying a company: counterparty verdict ($0.02)
npx agentcash@latest fetch 'https://signalexchange.onrender.com/v1/safe-to-transact?name=Apple%20Inc'

# Screen a vendor list in one call ($0.01 for up to 10 names)
npx agentcash@latest fetch 'https://signalexchange.onrender.com/v1/sanctions-batch?names=Apple%20Inc,Microsoft'

# Trading-loop poll: funding extremes across all perps ($0.005)
npx agentcash@latest fetch 'https://signalexchange.onrender.com/v1/perp-funding?symbol=ALL'
```

## Composite workflows (typical $0.01–0.02 loop ticket)

- **Pre-trade check**: `token-verdict` ($0.005) + `token-price` ($0.002) +
  `gas-network` ($0.002) = $0.009 before a swap; escalate only on
  review/avoid grades.
- **Counterparty onboarding**: `sanctions-batch` ($0.01) for the whole list,
  then `safe-to-transact` ($0.02) only for names that clear screening.
- **Positioning loop**: poll `perp-funding?symbol=ALL` ($0.005) on your
  loop cadence; add `whale-transfers` ($0.01) when funding is extreme.

## Completed due-diligence report — $49 / $29 watch / $69 bundle

For a decision-grade evidence pack rather than per-request evidence (e.g. a
REVIEW on a high-value first transaction), order the completed report:
https://signalexchange.onrender.com/due-diligence — $49 report, $29 30-day
monitoring watch (prepaid renewal, no auto-charge), $69 report + watch
bundle. Direct USDC on Base, no account; signed report URL (HTML + JSON)
with PROCEED / REVIEW / DO_NOT_PAY verdict, source links and explicit
limitations. Subjects: token/wallet, counterparty (legal name), website.
Order: send the plan price in USDC on Base to
`0x2E97409112Fee700B9EDD3C4F75Ea1eB369e7273`, then
`GET /orders/challenge?txHash=<tx>&plan=<report|watch|bundle>` and
`POST /orders` with the payer wallet's EIP-191 signature (exact steps on
the order page). This is a deliberate buyer purchase, not an x402
per-request call — do not auto-pay it under a per-request spend cap.
Verify price/network/payTo from the live 402 challenge before paying any
per-request endpoint above, and keep your AgentCash per-call cap at or
below the listed prices ($0.002–$0.02) for loop use.

## Limits (read before relying)

- Token verdicts cover **Base ERC20** contracts; the grade is computed from
  on-chain contract evidence and DexScreener market/liquidity bands,
  included when available. A grade is computed evidence, not a guarantee a
  token is safe.
- Sanctions screening is OFAC SDN name matching — screening evidence, not a
  compliance clearance. Safe-to-transact combines LEI identity, sanctions
  and federal-award evidence; it is not a compliance guarantee.
- Perp funding is a GMX-derived signal, not investment advice.
- Failed (non-2xx) requests are not charged. Prices above are the live
  list prices; the 402 challenge is authoritative.
