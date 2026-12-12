# DueDiligence Agent — Solana Token Research Agent

Long Tail hackathon (CoinGecko API × Superteam), **AI Agents track**.
Built 13 Dec 2026, during the 1–15 Dec build window.

Give the agent a Solana mint address. It works like a research analyst:

1. **Plan** — states its investigation steps.
2. **Tool calls** — CoinGecko onchain data (GeckoTerminal API: identity,
   price, FDV, total reserve, top pool, liquidity, pool age, CoinGecko
   listing) and Solana mainnet RPC (`getAccountInfo`: mint authority,
   freeze authority). Every tool call is shown in the trace.
3. **Score** — deterministic 0–100 risk score with published deductions:
   active mint authority −25, freeze authority −20, thin/no liquidity
   −15/−35, unlisted on CoinGecko −10, pool younger than 7 days −10.
   No black box: every point lost names its reason.
4. **Report + interrogation** — verdict (LOW/MEDIUM/HIGH RISK, AVOID),
   findings in plain language, follow-up questions answered from the
   gathered evidence ("Is it safe?", "Liquidity deep enough?",
   "Who controls supply?", "One-line verdict"), copyable report,
   local watchlist.

## Run
Open `index.html` in any browser. No build step, no API key needed for the
GeckoTerminal endpoints used. Try BONK:
`DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263`

## Why an agent, not a dashboard
Dashboards dump numbers; an agent investigates, shows its work, commits to
a scored verdict, and answers follow-ups from evidence. Same data layer as
SolCheck (Consumer Apps track), rebuilt as an autonomous analyst.
