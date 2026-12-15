# Published TradingView Versions

Tracks the active published version numbers on TradingView so library imports
and Git tags stay synchronized.

---

## Indicators

| Indicator | File | TradingView Version | Notes |
| :--- | :--- | :--- | :--- |
| **Parallax** | `indicators/Parallax.pine` | `v1.0` | Initial multi-asset, fractal-timeframe divergence & PSP release |
| **[Circuit Breaker Ranges](https://www.tradingview.com/script/rwKzM42z-Circuit-Breaker-Ranges/)** | `indicators/CircuitBreakerRanges.pine` | `v1.0` | Official settlement-anchored ±CB dealing ranges (`Twin Tower IMP 10/24/36`, `Single 7-6-7` & `CME Official Limits`) |

---

## Libraries

| Library | File | TradingView Import Version | Dependencies |
| :--- | :--- | :--- | :--- |
| **HelperLibrary** | `libraries/HelperLibrary.pine` | `/1` | None |
| **AssetLibrary** | `libraries/AssetLibrary.pine` | `/1` | None |
| **GoldbachLibrary** | `libraries/GoldbachLibrary.pine` | `/1` | `Asset` |
| **TimeFrameLibrary** | `libraries/TimeFrameLibrary.pine` | `/1` | None |
| **CandleLibrary** | `libraries/CandleLibrary.pine` | `/1` | None |
| **SwingLibrary** | `libraries/SwingLibrary.pine` | `/1` | None |
| **GapLibrary** | `libraries/GapLibrary.pine` | `/1` | None |
| **OrderBlockLibrary** | `libraries/OrderBlockLibrary.pine` | `/1` | None |
| **SmtLibrary** | `libraries/SmtLibrary.pine` | `/1` | None |
| **EngineLibrary** | `libraries/EngineLibrary.pine` | `/1` | `Helper`, `Asset`, `TimeFrame`, `Candle`, `Swing`, `Gap`, `Smt` |
