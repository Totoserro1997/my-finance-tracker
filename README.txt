MY FINANCE TRACKER V2 — OFFLINE-FIRST PERSONAL BUDGET APP

FILES
- index.html: the app
- manifest.webmanifest: installable web-app metadata
- sw.js: offline app-shell cache

FEATURES
- Add income and expenses
- Categorize transactions and view history
- Monthly expense budget and savings target
- Local persistent storage using IndexedDB (localStorage fallback)
- Excel-compatible CSV export by month
- JSON backup and restore
- Responsive mobile layout

IMPORTANT LIMITATIONS
1. Data stays in the browser on this device. It is not synced to other phones.
2. Browser data clearing, device loss, or uninstall/reset may erase records. Export backups regularly.
3. For reliable PWA installation and service-worker offline caching, host these files on an HTTPS website. After opening once online, the app shell is cached for offline use.
4. The report downloads as CSV, which Microsoft Excel opens. Open it in Excel and use Save As > Excel Workbook (.xlsx) if you need native XLSX format.
5. This is a personal budgeting tool, not a bank or secure multi-user financial system.

QUICK TEST
Open index.html in a modern browser to test the app. For installable/offline PWA behavior, deploy the folder to an HTTPS static host, open it once, then use the browser's Add to Home Screen / Install option.
