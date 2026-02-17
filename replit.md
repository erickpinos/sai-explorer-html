# Sai.fun Transaction Explorer

## Overview
A static HTML dashboard for exploring perpetual trading transactions on the Sai.fun platform (Nibiru chain). It fetches data from the Sai Keeper GraphQL API and displays trades, LP deposits, withdraw requests, market stats, and activity charts.

## Project Architecture
- **index.html** - Main single-page application (static HTML with inline JS/CSS)
- **server.js** - Simple Node.js static file server for development (port 5000)
- **analyze_trades.js** - CLI script to analyze trade data from `all_trades.json`
- **generate_volume_by_user.js** - CLI script to generate volume-by-user stats
- **fetch_all_transactions.js** - Node.js script to fetch all transactions from GraphQL API
- **fetch_all_transactions.sh** - Shell script alternative for fetching transactions
- **JSON data files** - `all_trades.json`, `perp_trades.json`, `lp_deposits.json`, `lp_withdraws.json`, `trading_volume_by_user.json`, `perp_analysis.json`

## How to Run
- The workflow "Start application" runs `node server.js` which serves the static files on port 5000
- The dashboard fetches live data from the Sai Keeper GraphQL API directly from the browser

## Recent Changes
- 2026-02-17: Initial Replit setup with static file server
