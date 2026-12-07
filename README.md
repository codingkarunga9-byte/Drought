# Karnataka Bara Mitra (ಕರ್ನಾಟಕ ಬರ ಮಿತ್ರ)
Drought Vulnerability & Seasonal Outlook Dashboard for all 31 districts of Karnataka (including Vijayanagara).

## Folder Structure
- `frontend/` — React + TypeScript + Vite web app
- `backend/` — Data fetchers (Open-Meteo ERA5-Land/SEAS5, NASA POWER IMERG, ORNL DAAC MODIS/VIIRS, ISRIC SoilGrids), 24h cache & local Express dev server
- `api/` — Thin Vercel Serverless Function entrypoints (with 24h Edge CDN caching)
- `shared/` — Shared TypeScript types & verified 31-district reference data (GoK Economic Survey 2023–24, Appendix 6.4)

## Run Locally
```bash
npm install
npm run test:tumakuru   # Live end-to-end test for Tumakuru across all APIs
npm run dev:backend     # Terminal 1: API on http://localhost:8080
npm run dev:frontend    # Terminal 2: UI on http://localhost:5173
```

## Deploy to Vercel
1. Push this folder to GitHub.
2. Import the repository at https://vercel.com/new
3. Add `GEMINI_API_KEY` under Environment Variables (for AI explanation steps).
4. Click **Deploy**.

*Indicative assessment. Official drought declarations are made by the Government of Karnataka / KSNDMC.*
