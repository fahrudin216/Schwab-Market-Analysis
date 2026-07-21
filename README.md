# Schwab Market Analysis

Python tooling to authenticate with Schwab and fetch real-time quotes plus market metrics for research and analysis.

## Features

- OAuth2 token flow (`get_token.py`)
- Real-time quote retrieval (`get_market_data.py`)
- Historical price helpers
- Metrics: moving averages, price channels, volume, volatility, value stats
- Typo-aware symbol handling (e.g. `APPL` → `AAPL`)

## Stack

`Python 3.11+` · Schwab Market Data API

## Prerequisites

- Active Schwab brokerage account
- Schwab Developer credentials approved for Market Data Production API

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file:

```env
SCHWAB_CLIENT_ID=your_client_id
SCHWAB_CLIENT_SECRET=your_client_secret
SCHWAB_REDIRECT_URI=your_redirect_uri
```

## Usage

### 1. Authenticate

```bash
python get_token.py
```

Follow the URL, sign in, paste the redirect URL when prompted. Tokens last ~30 minutes.

### 2. Fetch quotes

```bash
python get_market_data.py
```

Enter a symbol (e.g. `AAPL`) or `quit` to exit.

## Security

- Never commit `.env` or `tokens.json`
- Refresh tokens as needed
- Use only in a private environment

## Disclaimer

Informational tooling only — not investment advice.

Related: [Schwab-API-with-Streamlit](https://github.com/fahrudin216/Schwab-API-with-Streamlit)
