KrishiMitra — Frontend (Phase A)

How to run:
1. Extract this folder to your project root as `frontend` (or use as is).
2. Create .env.local in the project root with:
   REACT_APP_GOOGLE_MAPS_KEY=YOUR_GOOGLE_MAPS_API_KEY

3. Install & start:
   cd frontend_phaseA
   npm install
   npm start

Notes:
- The Search bar will attempt to call your backend at http://localhost:5000/api/crops
  If that endpoint is not available, it will fallback to seeded demo crop data.
- To enable Maps page, add a valid Google Maps API key in .env.local

Files of interest:
- src/data/states_districts.json  -> list of states & districts
- src/data/crops_map.json         -> seeded crops mapping for demo
- src/components/SearchBar.jsx    -> top search UI & backend request logic
- src/components/CropGrid.jsx, CropCard.jsx, CropModal.jsx -> UI for crops and forecast modal

If you want, I can now:
- Add more districts (complete India list) — already included common states.
- Wire the frontend to call /api/crops (I can update backend stub if needed).
