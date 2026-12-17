# Insight Ledger

Cryptocurrency portfolio and wallet risk analytics platform. Insight Ledger combines live market data, blockchain wallet analytics and a machine-learning model that classifies a wallet as **High Risk** or **Low Risk**.

## Features

- **Live market overview**: top coins by market cap with price, 24-hour change and market cap from the CoinGecko API, plus coin search
- **Multi-currency view**: switch between USD, EUR and INR
- **Wallet connectivity**: connect options for MetaMask, Binance, Bitget and Bybit, with an Ethers.js powered MetaMask dashboard showing the ETH balance
- **On-chain wallet analytics**: balance, transactions, token transfers, transaction count, average transaction value and wallet age, served through Etherscan-backed API routes
- **ML wallet risk assessment**: a Random Forest classifier scores a wallet from four behavioural features
- **Authentication**: sign-in and sign-up with Clerk

## Architecture

```mermaid
flowchart LR
    U[Browser] --> N[Next.js app]
    N -->|market data| CG[CoinGecko API]
    N -->|/api/* routes| E[Etherscan API]
    N -->|/api/predictRisk| P[predict.py]
    P --> M[(trained_model.pkl + scaler.pkl)]
    U -->|wallet| W[MetaMask / Ethers.js]
    N --- C[Clerk auth]
```

1. The Next.js front end loads market data from CoinGecko and renders the dashboard.
2. API routes under `pages/api/` call Etherscan to collect wallet data, which keeps the Etherscan key on the server.
3. For risk scoring, `/api/predictRisk` runs `predict.py`, which loads the trained scaler and Random Forest model and prints the predicted label.

## Tech stack

| Area | Technology |
|---|---|
| Front end | Next.js 15, React 19, CSS Modules, Tailwind CSS 4, react-google-charts |
| Wallets / blockchain | Ethers.js 6, MetaMask onboarding, WalletConnect, Etherscan API |
| Market data | CoinGecko API |
| Auth | Clerk |
| Machine learning | Python, scikit-learn (Random Forest classifier, StandardScaler), joblib, NumPy |

## Risk model

| Item | Detail |
|---|---|
| Algorithm | `RandomForestClassifier`, with features standardised by `StandardScaler` |
| Files | `trained_model.pkl`, `scaler.pkl` |
| Script | `predict.py` |
| Output | `High Risk` or `Low Risk` (class `0` maps to High Risk) |

Input features:

| Feature | Meaning |
|---|---|
| `transaction_count` | Number of transactions for the wallet |
| `avg_transaction_value` | Average transaction value in ETH |
| `transaction_frequency` | How often the wallet transacts |
| `wallet_age` | Wallet age in days |

Run it directly:

```bash
python predict.py --transaction_count 120 --avg_transaction_value 0.8 --transaction_frequency 0.5 --wallet_age 900
```

## API routes

All routes are `GET` and live in `pages/api/`.

| Route | Query parameters | Returns |
|---|---|---|
| `/api/getBalance` | `address` | Etherscan balance response (wei) |
| `/api/getTransactions` | `address` | Normal transaction list |
| `/api/getTokenTx` | `address` | ERC-20 token transfers (first 100) |
| `/api/getTxCount` | `address` | `{ "result": <count> }` |
| `/api/getAvgTxValue` | `address` | `{ "result": <average value in ETH> }` |
| `/api/getWalletAge` | `address` | `{ "result": <age in days> }` |
| `/api/predictRisk` | `transaction_count`, `avg_transaction_value`, `transaction_frequency`, `wallet_age` | `{ "prediction": "High Risk" \| "Low Risk" }` |

Missing parameters return `400`. Upstream failures return `500` with a `details` message.

## Getting started

### Prerequisites

- Node.js (current LTS) and npm
- Python 3 with `scikit-learn`, `joblib` and `numpy`. Use the scikit-learn version the model was trained with, because `.pkl` files are version-sensitive
- An [Etherscan API key](https://etherscan.io/apis)
- A [Clerk](https://clerk.com/) application for authentication

### Install and run

```bash
git clone https://github.com/aanushkapandey/Insight_Ledger.git
cd Insight_Ledger
npm install
pip install scikit-learn joblib numpy
```

Create `.env.local` in the project root:

```bash
ETHERSCAN_API_KEY=your_etherscan_key
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key
```

Start the dev server:

```bash
npm run dev
```

Open <http://localhost:3000>.

### Scripts

| Command | Purpose |
|---|---|
| `npm run dev` | Development server (Turbopack) |
| `npm run build` | Production build |
| `npm start` | Serve the production build |
| `npm run lint` | ESLint |

## Project structure

```
.
├── pages/api/        Etherscan wallet routes and /api/predictRisk
├── src/              Pages, layout, context and styles (market table, MetaMask dashboard, coin view)
├── public/           Static assets and exchange / wallet logos
├── predict.py        Loads the model and scaler, prints the risk label
├── trained_model.pkl Random Forest classifier
├── scaler.pkl        StandardScaler fitted on the training features
└── next.config.mjs
```

## Security notes

- Keep API keys in `.env.local`, never in source. `.env*` files are git-ignored.
- Rotate any key that has ever been committed.
- Wallet addresses and amounts are public blockchain data; the app never asks for private keys or seed phrases.

## Roadmap

- Call the Python model without a shell (or move it to a small prediction service) and validate its inputs
- Move third-party keys to environment variables
- Document and add the model training notebook, with evaluation metrics
- Add tests for the API routes and the risk-scoring flow
- Portfolio view that combines several wallets

## Author

Anushka Pandey: [GitHub](https://github.com/aanushkapandey) · [LinkedIn](https://linkedin.com/in/27anushka)
