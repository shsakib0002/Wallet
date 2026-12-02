# Wallet

Client-side personal budget app for Bangladesh (YNAB-style), presented as "ProWallet". It works offline-first and can sync with Google Sheets.

## What it does

- PIN-protected access to your financial data.
- Dashboard, Transactions, Analytics and Accounts views.
- Budgeting and expense tracking with Bangladesh expense categories.
- Optional Google Sheets sync via Google Sign-In (configure your own Google OAuth client ID; none is bundled in this repo).

## Tech stack

- Plain HTML, CSS and JavaScript — no build step
- Google Identity Services for sign-in and Google Sheets sync

## Structure

```
Wallet/
├── app.js       # App logic and views
├── home.html    # App shell (PIN screen, dashboard, transactions, analytics, accounts)
└── styles.css   # Styling
```

## How to run

Open `home.html` in a browser. Set a PIN on first use, then add accounts and transactions. For Google Sheets sync, add your own Google OAuth client ID in the sign-in configuration.
