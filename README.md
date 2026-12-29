# Nerian

A local-first personal finance and working-time tracker PWA.

## Run locally
For the PWA/offline service worker, serve this folder over localhost:
- Python: `python -m http.server 8000`
- Open `http://localhost:8000`

You can also deploy the folder contents to GitHub Pages. Use HTTPS for installation and service-worker support.

## Features
- Single-column responsive layout with deep-blue theme
- Expense graphs by category, including spend percentages and working-time cost
- Savings goals can be edited or deleted
- Updated offline cache version (v9); cache refreshes on activation
- Monthly take-home pay and weekly hours settings
- Price-to-working-time calculator
- Wishlist and purchased list
- Monthly income/expense transactions and category breakdown
- Category budgets
- Recurring transaction templates (manually add to a month to avoid accidental duplicates)
- Savings goals and debt balances/APR notes
- JSON backup/restore and transaction CSV export
- Local browser storage and offline cache

## Data and privacy
Financial records are saved in localStorage in the browser profile on the device. They are not synced and may be lost if browser site data is cleared. Export JSON backups regularly. This is a personal tracking tool, not a bank-connected service or regulated financial advice tool.

## Calculation
Hourly estimate = monthly take-home pay / (weekly contracted hours × 52 / 12).
Purchase time = price / hourly estimate.


Version 7 updates: single-column layouts across screen sizes; category budgets can be set as spending limits or savings targets; savings pots support deposits, withdrawals and editing their name/target; the interest-rate page has been removed from navigation; buttons use a darker blue theme. Existing local data remains under the same `workworth-data` storage key.


Version 8: app branding changed to Nerian, including the installed PWA name, browser title, header, icon, backup filenames and cache version. The local data key remains `workworth-data` so existing records are retained.


## PWA installation files (v9)
The repository includes `manifest.json`, 192×192 and 512×512 PNG app icons, and a service worker that precaches these assets. Upload **the contents of this folder** to the GitHub Pages repository root (not the enclosing folder and not just the ZIP).
