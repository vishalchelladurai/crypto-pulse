# CryptoPulse — Cryptocurrency Market Tracker

A responsive React dashboard using the CoinGecko public markets API.

## Features
- Top 50 cryptocurrency prices and market rankings
- Search by coin name or ticker
- USD, INR and EUR currency selection
- 24-hour price movement, market cap and volume
- Watchlist saved in browser localStorage
- Manual refresh and automatic refresh every 60 seconds
- Responsive dark interface

## Stack
React, Vite, JavaScript, CSS, CoinGecko API, Lucide React.

## Run locally
```bash
npm install
npm run dev
```
Build with `npm run build`.

## API
Uses CoinGecko's public `/coins/markets` endpoint. Public API rate limits may apply; wait and retry if data cannot be loaded.

## Disclaimer
Prices are informational, may be delayed and are not financial advice. This app does not execute trades or connect to wallets.