# EcoWallet: Nostr-Powered Eco-Commerce Wallet for M-PESA Merchants

An open-source embedded wallet for eco-commerce platforms that allows merchants to accept global Bitcoin Lightning payments and instantly settle to local M-PESA via decentralized Pontmore swap agents.

## The Problem
Eco-commerce platforms in emerging markets want to attract international customers by accepting Bitcoin, but local merchants can't pay their suppliers or staff in crypto — they need M-PESA (KES). Existing commerce setups force merchants to use centralized exchanges with high fees and heavy KYC just to cash out their earnings to mobile money.

## The Solution
EcoWallet is an open-source, non-custodial embedded wallet designed directly for eco-commerce platforms. It gives merchants a sovereign way to receive, hold, and convert funds.

1. **Global Bitcoin Inflow** — instant BTC Lightning invoices at checkout for global buyers.
2. **Embedded Merchant Wallet** — balance shown in sats and KES inside the merchant dashboard.
3. **Decentralized M-PESA Off-Ramp via Pontmore** — withdrawals broadcast as peer-to-peer swap requests over Nostr.
4. **Agent Matching** — a local mobile money broker accepts the swap, takes the BTC, and pays KES to M-PESA.

## How we built it
- **Pontmore Protocol & Nostr** — decentralized P2P coordination between merchant wallets and M-PESA agents.
- **Bitcoin Lightning Network (LNbits / Galoy API)** — core wallet engine for instant, low-fee payments.
- **Mobile Money Broker Interface** — agent workflow that listens for Pontmore swap states and clears them via M-PESA.

## Run the demo
Open [index.html](index.html) in a browser. The page contains three panes:
- **Checkout** — global buyer pays a Lightning invoice.
- **Merchant Wallet** — shows BTC + KES balance, broadcasts Pontmore swap requests over Nostr.
- **Agent Dashboard** — local M-PESA broker accepts swaps and confirms KES payout.

## Tracks
- Overall 1st, 2nd, 3rd
- Best use of Pontmore (Powered by Minmo)
- Best Tool for Mobile Money brokers/agents using Bitcoin (Powered by Minmo)
- Best Contribution to Open Source (FOSS)

## License
MIT — free and open-source software.
