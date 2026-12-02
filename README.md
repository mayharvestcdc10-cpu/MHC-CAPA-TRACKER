# May Harvest Corporation — CAPA Tracker

Corrective and Preventive Action (CAPA) Register and Audit Monitoring System with real-time Supabase Cloud Sync and Document Control revision tracking.

## Features
- **Audit Type Tabs & Pipeline Stages:** Filter CAPAs across `Internal`, `External`, `Supplier`, `Regulatory`, and `Customer` audits, plus pipeline counts (`Open`, `In progress`, `Effectiveness check`, `Closed`) and overdue / due-within-7-days alerts.
- **Audit Summary & My Findings:** Track progress per audit or filter findings assigned to a specific owner.
- **Verification & Closure Gate:** Requires effectiveness evidence and independent verification (`Verified (effective)`) before closing a CAPA.
- **Document Control:** Manage Document Code, Document Title, Revision No., Revision Date, Effectivity Date, Approved By, and full revision history (`QF-CAPA-001` baseline).
- **Real-Time Cloud Sync (`cloud-sync.js`):** Automatically syncs CAPA records and Document Control revisions across all devices via Supabase (`public.party_sync`, isolated room `mhc_capa_tracker`) with `/api/sync` and `localStorage` fallback.
- **CSV Export & Print:** Download the full CAPA register stamped with the active Document Code and Revision No., or print cleanly via `Print`.

---

## Deploy to Cloudflare Workers
This repository includes `wrangler.jsonc` and `index.html` for instant static + CDN deployment:

1. Push the repository to GitHub (`mayharvestcdc10-cpu/MHC-CAPA-TRACKER`).
2. In **Cloudflare Dashboard → Workers & Pages → Create → Import a repository**, select `mayharvestcdc10-cpu/MHC-CAPA-TRACKER`.
3. Leave build command blank (or `npm test`) — `wrangler.jsonc` serves `.` directly (`"name": "mhc-capa-tracker"`).
4. Deploy! Your live URL will be `https://mhc-capa-tracker.<account>.workers.dev/`.

---

## Run Locally
```bash
npm start
```
Open `http://localhost:3000` in your browser.
