# Five-Desk — AI Market Analysis for Solana

Five specialist AI analysts read live CoinGecko market data and Solana on-chain
state, argue in the open, and a timing director issues one grounded verdict with
an invalidation line. **Analysis & simulation only — no real-money trading, no
return promises, not financial advice.**

![Five-Desk](docs/screenshot.png)

## Run it (30 seconds, no build step)

```bash
git clone https://github.com/pikapi-works/longtail-five-desk.git
cd longtail-five-desk
python3 -m http.server 8000
# open http://localhost:8000 and press "Run the desk"
```

Or just open `index.html` in a browser. A CoinGecko demo/Analyst key is
optional: paste it into the page (it stays in your browser, never committed).
See `.env.example`.

## The five roles

1. **Majors analyst** — BTC/ETH/SOL structure; direction never fights the majors.
2. **Solana altcoins analyst** — ecosystem breadth & rotation across the top 15
   Solana-ecosystem tokens, not one hero token.
3. **Macro / risk analyst** — global market cap and BTC dominance as a context
   gauge; it never votes direction alone.
4. **News-sentiment judge** — CoinGecko trending attention, capped so hype
   cannot outvote price and breadth.
5. **Timing director** — final call plus an anti-trap veto when the tape is
   thin or overheated.

Every score shows its inputs, and the decision log lists the exact API calls,
so any number can be traced back to CoinGecko data.

## How CoinGecko API is used

CoinGecko data is the core of the product — every analyst score is computed
from it:

- `GET /coins/markets?category=solana-ecosystem` — top-15 Solana ecosystem
  board (price, 24h/7d change, volume, market cap) driving the altcoins score.
- `GET /coins/markets?ids=bitcoin,ethereum,solana` — majors structure.
- `GET /global` — total market cap change and BTC dominance (macro gauge).
- `GET /search/trending` — sentiment judge input.

Market data is attributed on-page ("Data powered by CoinGecko") following the
CoinGecko attribution guide. No API key is committed; an optional demo key is
entered client-side only.

## How Solana is used

- The subject matter is the Solana ecosystem, read through CoinGecko's
  `solana-ecosystem` category.
- Read-only Solana JSON-RPC (`https://api.mainnet.solana.com`):
  `getSlot`, `getBlockHeight`, and optional `getBalance` for a wallet the user
  pastes in. No signing, no transactions, no custody.

## What was built from 1 Dec 2026 (hackathon window)

The five-role trading-desk concept and scoring discipline predate the
hackathon. Built new for Long Tail: this entire CoinGecko-API-driven,
Solana-focused implementation — live ecosystem board, five grounded analyst
scores, timing-director veto, decision log with API traceability, and read-only
Solana RPC integration.

## Demo

`docs/demo.mp4` (under 3 minutes) — also linked from the Superteam Earn
submission.

## Safety

Simulated analysis only. It does not connect to exchanges, sign transactions,
or move funds. Scores are a research aid, not a recommendation.
