# FactVerifier x402: pay-per-verdict fact-checking API for agents

One factual claim verified by GenLayer consensus, paid $0.10 USDC on Base
Sepolia through the x402 protocol (v2, exact scheme). No API key, no account,
no signup.

This is the demo repo for the Internet Court Partner Demo Lab entry: x402
(payment, Internet Court layer 04) + GenLayer (verification, layer 06)
working together. GenLayer is the product, not decoration: without the
consensus verdict there is nothing to sell.

## Live demo

- Live API: https://genlayer-factverifier.vercel.app/api/verify
- Live frontend: https://genlayer-factverifier.vercel.app
- Demo video (42 seconds): https://www.youtube.com/watch?v=23PUeOWPDL4

Verified live, 26 Nov 2026: an unpaid request returns HTTP 402 with the
payment terms; a paid request settles 0.10 USDC on Base Sepolia and returns a
claim ID; polling returns verified with consensus score 100 and 2/2 sources
supporting, about 38 seconds from paid request to verdict. Four claims
verified on-chain so far (claim_1 to claim_4), all consensus 100.

## Reproduce it

```bash
git clone https://github.com/agusty30/genlayer-factverifier-x402-demo
cd genlayer-factverifier-x402-demo/scripts
npm install
export DEMO_PRIVATE_KEY=0x...   # payer wallet with >= $0.10 Base Sepolia USDC per check
node x402-demo-client.mjs
```

The client runs the full flow: unpaid request (expect 402), paid request
(expect claim_id + tx_hash), poll until the verdict lands (about 1-2 min).
See SKILL.md for the full guide, options, and funding a payer wallet
(Circle faucet, 10 USDC per claim).

## Repository layout

- `scripts/x402-demo-client.mjs`: the demo client (unpaid 402 check, paid
  request, verdict polling).
- `contracts/fact_verifier.py`: the FactVerifier Intelligent Contract, the
  claimed verification source. Deployed at
  0xD0C23F62660e68fF2A6D70369aF33CDE5822fe11 on GenLayer Studio Dev, chain
  61997, explorer:
  https://explorer-studio-dev.genlayer.com/address/0xD0C23F62660e68fF2A6D70369aF33CDE5822fe11
- `frontend/app/api/verify/route.ts`: the paid API route, wrapped in
  `withX402`, which submits each claim to the contract.
- `frontend/lib/genlayer/server.ts`: the server-side GenLayer client,
  `submitClaimServer`, which builds and sends the `submit_claim`
  transaction.
- `frontend/app/api/claim/[id]/route.ts`: the free polling route that reads
  the verdict back from the contract.

This API code is the live implementation deployed at
https://genlayer-factverifier.vercel.app. The full FactVerifier project,
including the frontend, lives at
https://github.com/agusty30/genlayer-factverifier.
