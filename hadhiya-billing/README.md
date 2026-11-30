# Hadhiya Billing — static starter

A plain HTML/CSS/JavaScript billing and stock app. It has no build step and makes no API calls. All app data is stored in the current browser's `localStorage`.

## Run locally

Open `index.html` in a recent Chrome or Edge browser, or run a simple static server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## First login

- Admin: User ID `admin`, password `admin123`
- Billing: User ID `billing`, password `bill123`

Change both credentials from **Settings** after signing in as Admin.

## Deploy on GitHub Pages / Vercel

1. Create a new GitHub repository.
2. Upload the contents of this folder (keep `index.html`, `css/`, and `js/` at the repository root).
3. For GitHub Pages: open **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
4. For Vercel: choose **Add New → Project**, import the GitHub repository, choose **Other** as the framework preset, leave the build command empty, set the output directory to `.` (or leave the default static output), and deploy.
5. Use HTTPS and test the deployed site on the device/browser where the shop will use it.

## Local storage and security — important

- Data is local to one browser profile on one device. It is **not synced or shared** with another phone, computer, browser profile, or staff member's device.
- Login is only a client-side screen gate. User IDs/passwords and shop data are stored in browser storage; this is **not secure authentication** and must not be treated as a secure multi-user system.
- Clearing browser data can erase the shop data. Download JSON backups regularly and store them somewhere safe.
- Do not use this starter as a multi-device production system until a backend/database and proper authentication are added.

## Import and Excel files

- Purchase import accepts `.xlsx` and `.csv`. `.xlsx` files with ordinary worksheets are read locally by `js/xlsx-lite.js`; CSV is also supported. Legacy binary `.xls` is not supported — open it in Excel and save as `.xlsx` or CSV.
- Upload validation reports each spreadsheet row and imports only valid rows.
- The purchase template and Purchase/Stock exports are real `.xlsx` files generated locally in the browser. No CDN is used.
- `js/xlsx-lite.js`, `js/pdf-lite.js`, and `js/chart-lite.js` are bundled local helpers. They are deliberately lightweight implementations for this static starter, not the full SheetJS, jsPDF, or Chart.js distributions. PDF bills use standard Helvetica and write currency as `Rs.`. Charts are drawn as local SVG.

## Current limitations / next phase

- This first version does not connect to Supabase or any other database. Data is per-browser only.
- WhatsApp sharing opens `wa.me` on desktop with the bill text. On supported phones it offers the PDF through the native share sheet; some browsers may fall back to sharing bill text if PDF file sharing is not supported.
- Tax calculations/GST breakdowns are not implemented; GSTIN is printed as shop metadata only.
- Before using this for live accounts, verify the bill format, tax requirements, inventory valuation and backup/restore procedure for your business.

## File structure

```text
index.html
README.md
css/style.css
js/app.js
js/xlsx-lite.js
js/pdf-lite.js
js/chart-lite.js
```

## Build / smoke checks performed for this bundle

- JavaScript syntax checks passed for the app and spreadsheet helper.
- Generated `.xlsx` workbook was opened with an independent XLSX reader and the exact 12 purchase columns and sample row values were verified.
- Generated PDF was opened with a PDF reader and the invoice text / `Rs.` amount were verified.
- A full interactive Chromium run was attempted in the build environment, but the browser launch/navigation was blocked by the environment (`ERR_BLOCKED_BY_ADMINISTRATOR`). Therefore the end-to-end UI flow (including upload, login restrictions and WhatsApp handoff) has **not** been certified by a browser automation run. Please perform the final acceptance test in your own Chrome/Edge browser before entering live transactions.
