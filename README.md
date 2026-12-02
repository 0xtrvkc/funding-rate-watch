# Funding Rate Watch

A single-file (`index.html`) dashboard that tracks funding-rate arbitrage opportunities on Binance USDⓈ-M perpetuals. The data is live, the layout is spreadsheet-style, and it is built for mobile first.

It uses no build step, no backend and no API key. Open `index.html` in a browser, or host it on GitHub Pages.

## What you see

| Sheet tab | Purpose |
|---|---|
| **Dashboard** | 8 KPIs (BTC/ETH APR, vol-weighted APR, median, % positive, GO count, extremes, next settlement), auto-generated insights, top 12 positive-carry and reverse-carry trades, APR distribution |
| **All** | Every perp, sortable and filterable (sign, interval, min volume). Grouped by default: perps you can hedge on Binance first, then cross-exchange-only. The dropdown switches to Binance-only, cross-exchange-only or no grouping |
| **★ Watch** | Your watchlist |
| **Alerts** | Log of the alerts that fired |
| **Setup** | Fees, holding period, min volume, borrow-rate estimate, alert rules, e-mail |
| **Guide** | How funding works, how to read each column, the main risks, and a checklist for deciding |

Tap a row to open its detail view: the trade legs, whether a hedge exists, cap/floor, basis, 3/7/30-day averages, persistence, open interest, a bar chart of the last 90 settlements, and a position calculator.

### Key metrics
- **APR** = rate × settlements/day × 365. This accounts for 1h, 4h and 8h intervals.
- **Net APR** = expected funding over your holding period, minus round-trip fees and slippage, minus borrow cost for reverse carry, annualised. The expected rate is 40 % the live rate and 60 % the 3-day average, once history has loaded. Before that, it assumes only half of the excess over baseline persists.
- **%/d, %/wk, %/mo** = profit as % of position size if you enter now and exit after 1, 7 or 30 days, after fees (and borrow cost for reverse carry). %/d is usually negative because the round-trip fees are paid up front.
- **BE** = number of settlements needed to cover fees.
- **Pers.** = % of the last 30 settlements with the same sign as now.
- **Trend** (↑/→/↓, also shown next to the rate) = last-24h average funding vs the 7-day average, measured in the direction you'd trade.
- **Streak** = days funding has stayed on the current side.
- **History** verdict: `ENTER` (paying ≥ 1 day, not fading, not a fresh spike, stable), `WAIT` (fresh spike with z > 2.5 vs 30 days, < 24 h old, weakening or unstable), `AVOID` (7-day average didn't pay, frequent sign flips, or collapsing; also an exit signal). `GO` requires `ENTER`.
- **Score** (0–100) = net return (50) + liquidity (20) + persistence (15) + hedge on Binance (15). It is capped at 60 when no hedge exists.
- **Signal**: `GO` means score ≥ 70, net ≥ 20 %, hedgeable, and ≥ 60 % persistence. `WATCH` means score ≥ 45.
- Tags: `S` spot market exists · `M` margin borrow allowed · `C` USDC-margined · `CAP` rate is at its cap/floor.

## Data

**Self-check:** every 60 s the dashboard compares the live stream with a separate REST snapshot. It also checks that each perp's next-funding time fits its interval, the rate is inside its cap/floor, mark ≈ index, and updates are fresh. After each settlement it compares the settled rate with what was shown just before. Results are in the **Data check** section and in the status bar (`✓ verified` / `⚠ n issues`). Flagged symbols show ⚠ and are never GO.

All data comes from public Binance endpoints and is called directly from the browser:
- `wss://fstream.binance.com/ws/!markPrice@arr@1s`: funding, mark, index and next time for every perp, once per second. If the socket goes quiet, the page falls back to REST polling.
- REST `premiumIndex`, `fundingInfo` (interval and caps), `ticker/24hr`, `exchangeInfo`, `fundingRate` (history, loaded for the top ~24 candidates and your watchlist) and `openInterest`.
- Spot `exchangeInfo`, which shows whether a spot pair or margin borrow exists (cached for 12 h).

> Binance blocks some regions (for example US IPs). If the status shows "cannot reach Binance", switch to a different network.

## E-mail alerts (EmailJS, free tier)

A static page cannot send e-mail by itself, so it relays through [EmailJS](https://www.emailjs.com) (free: 200 e-mails/month).

1. Create an EmailJS account. Under **Email Services**, connect Gmail. Copy the **Service ID**.
2. Under **Email Templates**, create a template:
   - **To Email**: `{{to_email}}`
   - **Subject**: `{{subject}}`
   - **Content**: `{{message}}`

   Copy the **Template ID**.
3. Under **Account → General**, copy the **Public Key**.
4. In the dashboard's **Setup** tab, set *Send e-mail = On*, enter your address and the three IDs, then tap **Save** and **Send test e-mail**.

Your address and EmailJS IDs are built in as defaults; anything you change in Setup is stored in that browser's `localStorage`. By default, e-mail is **only the 08:00 Bangkok daily summary**; instant alerts appear on screen, in notifications and in the Alerts tab, but are not e-mailed. To also e-mail instant alerts, set *Max alert e-mails per day* above 0 in Setup. They are then batched: at most one e-mail per 60 minutes, GO signals only.

**Daily summary:** one e-mail a day at **08:00 Asia/Bangkok** (you can change the time and time zone in Setup). It contains the market regime, BTC/ETH funding, the top 10 hedgeable positive-carry trades, the top 5 reverse-carry trades, sign flips, and coins at their cap. If the page wasn't open at 08:00, the summary is sent as soon as you next open it that day. **Send summary now** sends one on demand.

**Limitation:** alerts only run while the page is open. Phones pause background tabs, so for 24/7 alerts keep the page open on a desktop or another always-on device.

## Hosting on GitHub Pages
Go to Settings → Pages → Deploy from branch → `main` / root. The page is then available at `https://<user>.github.io/funding-rate-watch/`. On iOS, use Add to Home Screen so browser notifications work.

*Not financial advice.*
