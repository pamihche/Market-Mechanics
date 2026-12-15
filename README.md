# Market-Mechanics

![Pine Script v6](https://img.shields.io/badge/Pine_Script-v6-2962FF?style=flat-square&logo=tradingview&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-TradingView-131722?style=flat-square&logo=tradingview&logoColor=white)

Quantitative market-structure libraries and precision **Pine Script v6**
indicators for time-synchronized intermarket divergence, exchange-settled
circuit breaker dealing ranges, Power-of-3 (`PO3`) partitions, liquidity, and
price delivery.

---

## Overview

**Market-Mechanics** is a modular TradingView suite engineered in
**Pine Script v6**.

Instead of duplicating logic inside monolithic indicators, core market-structure
and session primitives are isolated into strongly typed libraries alongside
standalone zero-dependency production tools:

- **Strict Time & Session Alignment** — Cross-asset structures, `America/New_York`
  settlement rollovers (`16:00 ET` CME cut, `18:00 ET` Globex open), and
  multi-timeframe anchors are evaluated on exact bar timestamps.
- **Live & Replay Safe** — State management is built with `varip` persistence
  to behave consistently across historical bars, live intrabar ticks, early-close
  holidays, session boundaries, and Bar Replay.
- **Modular Primitives** — Asset classification & official settlement tracking,
  Power-of-3 (`PO3`) Trifecta partitions, fractal timeframe mapping, candle
  aggregation, liquidity swings, imbalances (`FVG` / `VI` / `NDOG` / `NWOG`),
  order blocks, and intermarket divergence each live in dedicated libraries.
- **Diff-Synced Rendering** — Chart drawings update in place rather than
  deleting and recreating objects on every tick.

---

## Architecture

```text
Market-Mechanics/
├── indicators/                       # Production Indicators
│   ├── Parallax.pine                 # Intermarket divergence & PSP indicator
│   ├── CircuitBreakerRanges.pine     # Settlement-anchored ±CB dealing ranges
│   └── GoldbachMatrix.pine           # PO3 dealing ranges & Trifecta layers
│
├── libraries/                        # Core Pine Script v6 Libraries (dependency order)
│   ├── HelperLibrary.pine            # Composite keys, lookback scopes & utilities
│   ├── AssetLibrary.pine             # Asset classes, pairing & official settlements
│   ├── GoldbachLibrary.pine          # PO3 partitions & Trifecta layer rendering
│   ├── TimeFrameLibrary.pine         # Fractal timeframe hierarchy & calendar mapping
│   ├── CandleLibrary.pine            # OHLC state, LTF-to-HTF merging & storage
│   ├── SwingLibrary.pine             # Structural swings, sweep/break state & extremes
│   ├── GapLibrary.pine               # FVG, VI, NDOG & NWOG lifecycle + inversion
│   ├── OrderBlockLibrary.pine        # Order blocks, mitigation & breaker conversion
│   ├── SmtLibrary.pine               # Divergence candidates, ranking & rendering
│   └── EngineLibrary.pine            # Multi-asset, multi-timeframe orchestrator
│
├── sandbox/                          # Test harnesses & R&D prototypes
└── VERSIONS.md                       # Published TradingView version registry
```

---

## Core Modules

### Indicators (`indicators/`)

- **`Parallax`**
  Flagship intermarket divergence and Precision Swing Point (`PSP`) indicator
  powered by `EngineLibrary`. Reveals structural cracks in correlation across
  paired and triad instruments across aligned chart and higher fractal
  timeframes.

- **[`Circuit Breaker Ranges`](https://www.tradingview.com/script/rwKzM42z-Circuit-Breaker-Ranges/)**
  Self-contained institutional dealing-range indicator anchored to official
  exchange settlement (`EQ`). Automatically classifies instruments (US/EU/JP
  Equity Indices, Metals, Energy, FX, Crypto, Equities), tracks live afternoon
  settlement rollovers (`16:00 ET` CME cut) and early-close holiday holds, and
  projects **Twin Tower (`IMP 10 / 24 / 36`)**, **Single Range (`7-6-7`)**, and
  **CME Official Hard Limit (`±7% / -13% / -20%`)** structures with live breach
  telemetry.

- **`Goldbach Matrix`**
  Power-of-3 (`3^n`) dealing-range and **Trifecta Layer** indicator powered by
  `AssetLibrary` and `GoldbachLibrary`. Supports both **Fixed Base-0 (`ODR`)**
  and **Dynamic Anchor (`EQ`)** partitions (`Previous Day Settlement`, `Day Open`,
  `Regular Open/Close`, `Week Open`, `Month Open`) across the symmetric
  **Liquidity (`[03/07/11]` & `GIP [17]`)**, **Flow (`[23/29/35]`)**, and
  **Rebalance (`[41/47/50/53/59]`)** layers with higher-`PO3` boundary
  confluence.

### Libraries (`libraries/`)

- **`HelperLibrary`**
  Provides zero-dependency foundational utilities, including collision-free
  composite integer key encoding for multi-dimensional maps and rolling
  calendar/bar lookback window guards (`1D` through `6M`) to scope historical
  processing cleanly.

- **`AssetLibrary`**
  Zero-dependency instrument classification, automatic triad/pair resolution,
  and session/settlement state machine across index futures, micro futures,
  energies, metals, crypto, FX, and equities — tracking `TradingDayInfo`,
  `TradingWeekInfo`, `TradingMonthInfo`, RTH boundaries, early-close holidays,
  and official exchange settlements.

- **`GoldbachLibrary`**
  Implements Power-of-3 (`PO3`) hierarchy scaling, `Fixed Base-0` and
  `Dynamic Anchor` partition lifecycles, Trifecta layer (`Liquidity`, `Flow`,
  `Rebalance`) level generation, `Algo 1 / Algo 2` filters, higher-`PO3`
  boundary matching, and diff-synced `DrawingsHolder` rendering.

- **`TimeFrameLibrary`**
  Models the institutional timeframe hierarchy (`1m` through `3M`), converting
  between Pine timeframe strings, seconds, and human-readable labels while
  resolving valid higher-timeframe monitoring chains for any active chart.

- **`CandleLibrary`**
  Defines `varip`-safe OHLC candle primitives, bounded chronological storage
  holders, and real-time lower-to-higher timeframe candle merging across open
  sessions.

- **`SwingLibrary`**
  Detects 3-bar structural swing highs and lows, distinguishes liquidity wick
  sweeps from candle-body breaks with exact bar/timestamp attribution, and
  tracks monotonic structural extremes and active dealing ranges (`BSL` / `SSL`
  / `EQ`).

- **`GapLibrary`**
  Manages price-delivery imbalances across their full lifecycle: Fair Value
  Gaps (`FVG`), standalone Volume Imbalances (`VI`), New Day Opening Gaps
  (`NDOG`), and New Week Opening Gaps (`NWOG`), including partial fills, full
  mitigation, inversion (`IFVG`), and diff-synced rendering.

- **`OrderBlockLibrary`**
  Identifies bullish and bearish Order Blocks anchored to structural
  displacement, tracking touch/mitigation state, body invalidation, automatic
  conversion into Breaker Blocks, and dynamic right-edge chart rendering.

- **`SmtLibrary`**
  Provides the data structures, candidate storage, label placement geometry,
  and zero-flicker diff-synced drawing holders for Swing, Gap-Fill, Session,
  and Sequential (`SSMT`) intermarket divergences plus Precision Swing Point
  (`PSP`) markers.

- **`EngineLibrary`**
  The central multi-asset, multi-timeframe orchestrator. Coordinates scoped
  `request.security` feeds across up to 3 correlated assets, maintains
  synchronized runtime snapshots per timeframe, drives real-time candle/swing/
  gap/divergence state machines, and ranks active non-crossing divergences for
  display.

---

## Versioning & Workflow

- **`main`** always reflects verified code live on TradingView.
- Every TradingView publish is logged in `VERSIONS.md` and tagged in Git
  (e.g., `EngineLibrary-v1`, `Parallax-v1.0`) so any live TradingView build
  can be reproduced at any time.
