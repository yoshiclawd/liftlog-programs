# Trading scan routine prompts — 2026-08-31 update (not yet applied)

Updated prompt texts for the four ClawdBot trading-scan cloud routines. These could
NOT be applied from the agent session: the routines were created via the HTTP API
("created_via": "http_api"), and agents may only update routines they created.
Apply them through the same pipeline/API that created the routines (or recreate the
routines from the claude.ai routines UI with the Robinhood connector attached).

| File | Routine | Trigger ID |
|---|---|---|
| trading-scan-00.prompt.txt | trading-scan-00 (`0 14-20 * * 1-5`) | trig_01Un4obJFsEc1EGLevzh7eim |
| trading-scan-15.prompt.txt | trading-scan-15 (`15 14-20 * * 1-5`) | trig_0188n28vyooCjX9gJ5sRPZNv |
| trading-scan-30.prompt.txt | trading-scan-30 (`30 13-20 * * 1-5`, reset leg) | trig_01PtwCmARD6nYRrF8Jhx7V5A |
| trading-scan-45.prompt.txt | trading-scan-45 (`45 13-20 * * 1-5`) | trig_018u4db6mvTs8HJ1MuKaVvyv |

## What changed vs. the live prompts

Context: the account has been ~100% invested with under $30 of buying power, so the
existing entry pipeline was effectively dead — step 4 sizes buys down to available
buying power, and with no cash every entry signal died silently. Result: zero trades
for multiple sessions. These edits make the book actively rotate on real-world
events and earnings while keeping every trade behind Thomas's Telegram approval.

1. **New step 2b — EARNINGS REACTION PLAYS** (all four legs): each run, check
   yesterday's/today's earnings reporters. Two new valid `event` entries:
   a controlled beat-and-raise gap (< ~12%, above VWAP), or a quality large-cap
   (> $10B) down 5%+ on a headline miss with guidance intact. Same one-event-per-run
   cap and daily budget.

2. **New step 2c — ROTATION FUNDING** (all four legs): when buying power is under
   $2,500 and a qualified entry exists, pair the BUY ticket with a SELL ticket of the
   weakest holding (thesis broken > down-and-below-20d-EMA > catalyst-less drifter),
   cross-referenced reasons, buy sized to sell proceeds. Max one pair per run. Never
   funds from same-day buys or positions already ticketed.

3. **Step 4 amended** (all four legs): the size-down-to-buying-power rule no longer
   applies to a rotation-pair buy (it is sized to the paired sell's proceeds).

4. **New step 1a — DAILY PORTFOLIO REVIEW** (scan-30 / reset leg only): once per day
   on the first run at/after 14:30 UTC (summer), walk every holding for dead money
   (down from cost + below 20-day EMA + no catalyst within ~2 weeks, verified against
   news and the earnings calendar). Max two `exit: dead money` SELL tickets per day.

Everything else — the never-place-orders rule, PDT guards, ticket webhook contract,
watchlist budget, sizing — is unchanged.
