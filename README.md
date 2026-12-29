# WorkWorth v3

A personal, offline-capable spending and working-time calculator PWA.

## Features
- Convert a purchase price into working hours and workdays.
- Save purchases to a wishlist or purchase history.
- Categorise purchases and change a purchase category later.
- Store monthly take-home pay and optional gross monthly pay.
- View monthly income, recorded spending, remaining income and spending percentage.
- View spending breakdowns by category and a recent monthly spending trend.
- Keep data in the browser's local storage on the user's device.
- Export app data as JSON.

## Update an existing GitHub Pages installation
1. Download and extract the ZIP.
2. In your existing repository, replace `index.html` and `sw.js` with the files from this version.
3. Commit the changes. Keep your existing `manifest.webmanifest` and icon files.
4. Open WorkWorth online once so the service worker can install the updated files. Close and reopen the app if the previous version remains visible.

The service-worker cache is now `workworth-v3`, so it replaces the previous cached app files.

## Data and compatibility
The app continues to use the existing `workworth-data` localStorage key. Existing hourly pay, shift, wishlist and purchase history are retained. New monthly pay fields default to zero, and older purchases without a category appear as `Other`.

Data is stored locally in the browser and is not sent to a WorkWorth account or database. Local storage is not encrypted. Export a backup before clearing browser data or changing devices.

## Notes on income figures
Enter an average monthly amount if paid weekly or every four weeks. The dashboard compares the pay figure you enter with purchases recorded in WorkWorth; it does not import bank transactions or automatically account for bills that you have not entered. The all-month view estimates income using the monthly take-home amount and the number of months represented in the selected history period.
