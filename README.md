# XChange Frontend

A **real-time cryptocurrency exchange UI** built with Next.js 14, React 18, and TypeScript. Features live order book depth, candlestick charting, market listings, and a trading interface — all powered by WebSocket streaming and REST APIs.

---

## Screenshots & Features

- **Home Page** — Market listings with live prices, 24h change, and market cap sourced from CoinGecko.
- **Trading Page** — Full trading interface with candlestick chart, live order book, ticker bar, and buy/sell panel.
- **Real-time Updates** — WebSocket-driven ticker and depth data with sub-second latency.

---

## Tech Stack

| Technology             | Purpose                                           |
|------------------------|---------------------------------------------------|
| **Next.js 14**         | React framework (App Router, SSR, dynamic routes) |
| **React 18**           | UI library                                        |
| **TypeScript**         | Type-safe development                             |
| **Tailwind CSS 3**     | Utility-first styling                             |
| **shadcn/ui**          | Reusable UI component primitives                  |
| **lightweight-charts** | TradingView-style candlestick charting            |
| **Axios**              | HTTP client for REST API calls                    |
| **WebSocket (native)** | Real-time ticker and depth streaming              |
| **lucide-react**       | Icon library                                      |
| **react-spinners**     | Loading indicators                                |
| **tailwindcss-animate**| CSS animation utilities                           |
| **Inter (Google Font)**| Typography                                        |

---

## Project Structure

```
xchange-frontend/
├── package.json
├── next.config.mjs            # Next.js config (defaults)
├── tailwind.config.ts         # Custom colors (accentGreen, accentRed, etc.)
├── postcss.config.mjs
├── tsconfig.json              # Path alias @/* → ./*
├── components.json            # shadcn/ui configuration
│
├── app/
│   ├── globals.css            # Tailwind base + CSS variables (dark theme)
│   ├── layout.tsx             # Root layout — Inter font + <Topbar />
│   ├── page.tsx               # Home page — server-rendered market list
│   │
│   ├── components/
│   │   ├── topbar.tsx         # Navigation bar (logo, Markets, Trade, auth buttons)
│   │   ├── markets.tsx        # Market row (icon, name, price, 24h change, market cap)
│   │   ├── marketTable.tsx    # Market card stub
│   │   ├── marketBar.tsx      # Ticker info bar (price, 24h high/low/volume/change)
│   │   ├── depth.tsx          # Order book container — fetches + streams depth
│   │   ├── asksTable.tsx      # Ask (sell) side table with cumulative depth bars
│   │   ├── bidsTable.tsx      # Bid (buy) side table with cumulative depth bars
│   │   ├── swapUI.tsx         # Buy/Sell panel (Limit + Market order modes)
│   │   └── tradeview.tsx      # Candlestick chart (lightweight-charts)
│   │
│   ├── trade/
│   │   └── [market]/
│   │       └── page.tsx       # Dynamic trading page — 5-column grid layout
│   │
│   └── utils/
│       ├── types.ts           # Interfaces (Depth, Ticker, KLines, etc.) + market constants
│       ├── httpClients.ts     # REST API functions (getDepth, getTicker, getKLines, etc.)
│       ├── chartManager.ts    # Lightweight-charts wrapper class
│       ├── signalingManager.tsx# WebSocket singleton (subscribe/unsubscribe + callbacks)
│       └── intlNumber.ts      # Number formatters (compact + comma-separated)
│
├── lib/
│   └── utils.ts               # shadcn/ui cn() utility (clsx + tailwind-merge)
│
└── public/
    └── coins/                  # Market coin icons
        ├── BTC.png
        ├── ETH.png
        ├── HNT.png
        ├── SHIB.png
        └── SOL.png
```

---

## Pages & Routing

| Route               | Type   | Description                                    |
|----------------------|--------|------------------------------------------------|
| `/`                 | Server | Home page — fetches market data, renders market listing table |
| `/trade/[market]`   | Client | Trading page — candlestick chart, order book, ticker bar, swap UI |

---

## Components

### Navigation

- **Topbar** — App-wide nav bar with logo, "Markets" and "Trade" links, Sign In / Sign Up buttons (UI-only, auth not wired).

### Home Page

- **Markets** — Clickable market row displaying coin icon, name, current price, market cap (compact notation), and 24h percentage change (red/green). Navigates to `/trade/{SYMBOL}_USDC`.

### Trading Page

- **MarketBar** — Real-time ticker display: last price, 24h change (absolute + %), 24h high, 24h low, 24h volume. Subscribes to WebSocket `ticker` events.

- **TradeView** — Candlestick chart powered by `lightweight-charts`. Fetches 7 days of 1-hour K-line data. Black background with crosshair, no grid lines. Auto-destroys/recreates on market change.

- **Depth** — Order book component. Fetches initial depth via REST, then subscribes to WebSocket `depth` updates for real-time incremental changes. Renders `<AskTable>` and `<BidsTable>` with current price between them.

- **AsksTable / BidsTable** — Display top 15 price levels with price, quantity, and running total. Rows have progressive background fill bars (red for asks, green for bids) representing cumulative depth.

- **SwapUI** — Buy/Sell toggle with Limit and Market order mode tabs.
  - **Limit mode**: Price + Quantity inputs with calculated total.
  - **Market mode**: Order Value (buy) or Quantity (sell) input.
  - "Sign Up to Trade" CTA (order submission not yet implemented).

---

## Real-time Data

### WebSocket — `SignalingManager` (Singleton)

Connects to `wss://ws.backpack.exchange/` for real-time market data:

- **Ticker updates** — Live price, 24h high/low/volume/change per market.
- **Depth updates** — Incremental bid/ask changes applied to the local order book state.
- Supports `SUBSCRIBE` / `UNSUBSCRIBE` message types.
- Callback registry for `ticker` and `depth` event types.
- Message buffering while WebSocket is connecting.

### REST APIs — `httpClients.ts`

| Function        | Endpoint                              | Description              |
|-----------------|---------------------------------------|--------------------------|
| `getDepth()`    | `/api/v1/depth?symbol=`              | Order book depth         |
| `getTrades()`   | `/api/v1/trades?symbol=`             | Recent trades            |
| `getKLines()`   | `/api/v1/klines?symbol=&interval=`   | Candlestick (OHLCV) data|
| `getTicker()`   | `/api/v1/tickers` (filtered)         | Single market ticker     |
| `getTickers()`  | `/api/v1/tickers`                    | All market tickers       |

API base URL: `https://exchange-proxy.100xdevs.com/api/v1`

---

## Styling

- **Dark theme by default** — Black background (`#000`), white foreground, custom accent colors.
- **Custom Tailwind colors**:
  - `accentGreen` — `rgb(0, 194, 120)` — used for buy side, positive changes.
  - `accentRed` — used for sell side, negative changes.
  - `accentGrayBg` — `#0e0e0e` — card/panel backgrounds.
  - `accentGrayBorder` — `#222224` — border color.
  - `accentBlue` — accent buttons.
- **shadcn/ui** CSS variables for component theming (HSL-based).
- **Hidden scrollbars** via `.scrollbar-hide` utility class.

---

## Supported Markets

The app defines ~30 market pairs including:

`SOL_USDC`, `BTC_USDC`, `ETH_USDC`, `SHIB_USDC`, `HNT_USDC`, `AAVE_USDC`, `BONK_USDC`, `DRIFT_USDC`, `UNI_USDC`, and more.

Each market has a `name`, `icon`, `priceDecimalPlaces`, and `quantityDecimalPlaces` configuration.

---

## Getting Started

### Prerequisites

- **Node.js** >= 18
- **npm**, **yarn**, **pnpm**, or **bun**

### Installation

```bash
cd xchange-frontend
npm install
```

### Development

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build & Production

```bash
npm run build
npm start
```

### Lint

```bash
npm run lint
```

---

## Environment Notes

- The home page fetches market prices from a **CoinGecko-style price indexer** (`https://price-indexer.workers.madlads.com/`).
- Trading data (depth, klines, tickers) is proxied through `https://exchange-proxy.100xdevs.com/api/v1` — a Backpack Exchange proxy.
- Real-time streaming connects to `wss://ws.backpack.exchange/`.

> To connect this frontend to the **XChange Backend** instead, update the API base URL in `app/utils/httpClients.ts` and the WebSocket URL in `app/utils/signalingManager.tsx`.

---

## Current Status

| Feature                | Status         |
|------------------------|----------------|
| Market listing         | Done           |
| Candlestick chart      | Done           |
| Live order book        | Done           |
| Ticker display         | Done           |
| Buy/Sell UI            | UI only        |
| Order submission       | Not implemented|
| Authentication         | Not implemented|
| Portfolio / Balances   | Not implemented|

---

## License

This project is for educational purposes.
