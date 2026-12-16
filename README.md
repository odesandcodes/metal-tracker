# Ledger

Formerly Metalz-Calc, briefly Scrooge's Ledger — the proprietor signs at the bottom now. A home ledger, not a trading terminal: what are my gold and silver ounces worth today, and what did I make since I got them? Dickens, not Disney — dry, plain, and not too dark. Scrooge repents, after all.

**Live:** [metal.odesandcodes.com](https://metal.odesandcodes.com)

## How it works

1. **Spot today** loads from CoinGecko (PAX Gold and Kinesis Silver, tokens backed by 1 troy oz each — a close proxy for the spot price in the news). One call on page load, and a fresh call when you hit Reckon gain, so the number is current at the moment you ask. Accuracy to the dollar, not the penny or the minute.
2. **Quick tally:** enter your **ounces** for gold and/or silver and the values and full total ("In the cash-box") keep themselves as you type. No dates, no button.
3. Optionally enter **when you got them** — quarter and year, e.g. Q2 2008. Year only works too: the app falls back to mid-year spot (Q2/Q3 average) and says so, since a rough memory deserves a labelled rough number, not a nag.
4. Click **Reckon gain** for a fresh spot and your gain since that quarter, using the same ounces from the tally.

If CoinGecko doesn't answer, the app says prices are unavailable and points you to [Kitco](https://www.kitco.com/price). It never invents fallback prices.

## The quarterly table

Gain needs exactly two prices: spot when you got the metal, and spot today. The "then" price comes from a table embedded in the page — quarterly average spot for gold and silver, 1995 Q1 through 2026 Q3 — so history costs no API calls and never changes under you.

Source: [World Bank Commodity Price Data (The Pink Sheet)](https://www.worldbank.org/en/research/commodity-markets), monthly average prices in nominal USD per troy ounce (gold: spot average of daily rates from June 2025, London afternoon fixing before; silver: London afternoon fixing), averaged over each quarter. Retrieved December 16, 2026. Add four rows a year to keep it current.

Spot only — no dealer premiums, no price-paid entry. The premium on a special coin is your business, not the calculator's.

## Example

- 2 oz gold, got it 2008 Q2 (spot then ~$896/oz)
- Spot today ~$3,650/oz → value ~$7,300, gain ~+$5,508 since 2008 Q2

(Example numbers rounded; the app uses the live spot at the moment you calculate.)

## Tech

- **Astro** static site, one page (`src/pages/index.astro`), vanilla JS, no frameworks
- **CoinGecko API** for current spot, client-side
- Donut chart is a CSS conic gradient
- Installable home-screen app (manifest + icons), no data stored anywhere — holdings are typed each visit, nothing is saved or transmitted

Automatic deployment via Cloudflare Pages on push to `main`.

## Limitations

- Spot proxy (PAX Gold / Kinesis Silver) can differ from raw spot by a fraction of a percent
- Quarterly average is the "then" price — exact buy-day prices will differ, especially in wild quarters
- CoinGecko's free tier rate-limits; when it does, prices show as unavailable rather than stale or invented
- Current quarter's gain appears once the quarter is finished and added to the table

## Disclaimer

**EDUCATIONAL USE ONLY.** Not financial advice. Prices are spot approximations and don't account for premiums, storage, taxes, or transaction costs.

## License

MIT
