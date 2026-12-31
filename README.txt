# Gold Smart Signal Bot V1 (Android-friendly PWA)

## Install on Android
1. Extract this ZIP.
2. Host the folder on an HTTPS static host (for example GitHub Pages or another HTTPS host).
3. Open the hosted `index.html` in Chrome on Android.
4. Chrome menu (⋮) -> Add to Home screen / Install app.
5. Keep the app open for live monitoring; allow notifications.

## Data source
Pyth `Metal.XAU/USD` feed, feed ID:
`0x765d2ba906dbc32ca17cc11f5310a89e9ee1f6420508c63861f2f8ba4ee34bb2`

This is a spot reference price, NOT Exness XAUUSDm CFD. It may differ from Exness due to broker pricing, spread and contract conditions.

## Critical limitations
- This V1 builds 15-minute candles locally from the moment it starts receiving feed updates. It needs 60 closed candles before calculating the configured indicators; initial warm-up can take about 15 hours, and more data improves indicator stability.
- The app must remain open. Android/Chrome may suspend a page in the background. This V1 does NOT provide reliable background push notifications.
- Breakout/retest detection is not implemented in V1.
- Swing-based SL and 1:2 TP are indicative only. Contract size and minimum lot are editable; verify exact Exness symbol specifications. Risk cap remains 0.01% and can reject almost every minimum-lot setup.
- This app does not place trades and does not guarantee profitable signals.
- Do not treat it as ready for live trading until feed parsing, price alignment, candle construction and signals have been independently tested against the broker's chart.
