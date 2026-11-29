# Rabbit R1 widgets

**Small widgets built for the Rabbit R1's 240 × 282 screen: a stock ticker, TradingView widgets and a quick-launch calculator.**

| Folder | What it is | Snapshot |
| --- | --- | --- |
| `ticker/` | Self-contained price ticker: a 240 × 282 page cycling through ten symbols, with a chart per symbol. | `8e74035` |
| `stock/` | TradingView *Symbol Overview* embed, saved as an HTML fragment. | `589216b` |
| `heatmap/` | `Trading Rabbit`: a TypeScript creation on the `@rabbit-r1/sdk` app model (heatmap, chart scroller, watchlist manager). Needs a build step; `rabbit-config.json` declares its screen, permissions and scroll-wheel input. | `6ef7548` |
| `calculator/` | `CALC-1`, a Teenage Engineering-styled quick-launch calculator, installable as a PWA (`manifest.webmanifest`, `service-worker.js`). Two alternate layouts are kept as `index2.html` and `index5.html`. | `300a3cb` |

![](previews/ticker.png)
![](previews/calculator.png)

## Notes

- `ticker/` renders as delivered: a single page, no build, no network code of its own (the chart data comes from the embedded widget).
- `stock/index.html` is only the TradingView embed block, not a full document — wrap it in a page or paste it into a creation before use.
- `heatmap/` is source only: `npm install` and a TypeScript build against the Rabbit SDK are required.
- `calculator/` is taller than the R1 screen (about 1500 px at 240 px wide), so it scrolls rather than fitting in one view like the ticker.
- In this copy, the calculator manifest, its `<link rel="icon">` tags and its service worker pointed at an `icons/` folder that does not exist; they now use `./icon-192.png` and `./icon-512.png` at the widget root, which is where the PNGs are. That missing folder made the offline install fail. No other code was changed.

## Snapshots

Each folder is a copy of a separate repository's tree at the commit above. Previews were captured at 240 × 282 from a local static server. Widgets depend on Rabbit's creations portal or an R1-compatible OS such as `r1os` to run; nothing here is deployed.

License: [MIT](LICENSE).
