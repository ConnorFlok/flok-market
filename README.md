# Flok Market

Pokemon card trading platform with AI grading, fractional ownership, social features, and a live trading terminal.

## Setup

1. **Install dependencies:**
```bash
npm install
```

2. **Configure environment:**
```bash
cp .env.example .env
# Edit .env with your base44 credentials
```

3. **Start dev server:**
```bash
npm run dev
```

## Project Structure

```
src/
├── api/              # base44 SDK client
├── components/
│   ├── ui/           # shadcn/ui components
│   ├── shared/       # Reusable components (PageHeader, CardTile, etc.)
│   ├── dashboard/    # Dashboard widgets
│   ├── market/       # Market overview components
│   ├── card/         # Card detail components
│   ├── aigrader/     # AI grading result display
│   ├── marketplace/  # Listing components
│   ├── social/       # Social features
│   ├── trading/      # Trading dialogs
│   ├── terminal/     # Trading terminal components
│   ├── vault/        # Vault components
│   ├── analytics/    # Analytics components
│   ├── social-blueprint/  # Product spec data
│   └── vault-blueprint/   # Product spec data
├── hooks/            # Custom React hooks
├── lib/              # Utilities, auth, query client
├── pages/            # All page components
├── App.jsx           # Root app with routing
├── Layout.jsx        # Sidebar layout
├── pages.config.js   # Page routing config
└── utils.ts          # URL utilities
```

## Pages

| Route | Description |
|-------|-------------|
| `/Dashboard` | Portfolio overview & stats |
| `/Market` | Card market browser |
| `/Portfolio` | Holdings tracker |
| `/Trading` | Marketplace + offer management |
| `/TradingTerminal` | Professional trading terminal |
| `/AIGrader` | AI card grading pipeline |
| `/Analytics` | Portfolio analytics |
| `/MarketSentiment` | Fear & greed index |
| `/Social` | Collections & community |
| `/Vault` | Physical vault management |
| `/FractionalOwnership` | Fractional share trading |
| `/Marketplace` | Card marketplace |
| `/Watchlist` | Price alert watchlist |
| `/TradeBacktesting` | Strategy backtesting |
| `/DevPortal` | API key management |
| `/VaultBlueprint` | Vault product spec |
| `/SocialBlueprint` | Social product spec |
| `/Settings` | Account settings |

## Notes

- Several pages have stub implementations — paste the full component code from the conversation history
- The `sectionData.js` files for blueprints need the full section content pasted in
- All UI components are standard shadcn/ui — install additional ones as needed via `npx shadcn-ui@latest add <component>`
