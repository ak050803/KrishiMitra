# AI-Powered Agricultural Price Prediction and Farmer Empowerment Portal

## Overview
This repository is a complete **prototype** for an AI-driven portal that predicts crop prices and helps farmers choose optimal selling dates. It contains:
- A **React** frontend (frontend/)
- A **Node.js (Express)** backend (backend/) with a prediction API
- Sample **synthetic datasets** (backend/data/)
- A lightweight **ML scripts** folder (ml/) with training/code templates
- A polished **portfolio** page (portfolio/) that showcases the project for your portfolio site

> **Note:** This is a developer-ready scaffold. For production you should connect a real DB (MongoDB/Postgres), secure authentication, and replace synthetic data with real Agmarknet / IMD datasets.

---

## Quickstart (local, dev)
You need Node.js (v16+ recommended) and Python (3.8+) installed.

### Backend (API)
```bash
cd backend
# install dependencies
npm install
# start server
node server.js
# API will run at http://localhost:5000
```

### Frontend (React)
```bash
cd frontend
npm install
npm start
# Open http://localhost:3000
```

### ML (optional)
Python scripts are templates. Create a virtualenv and install requirements:
```bash
cd ml
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows
pip install -r requirements.txt
# To train on CSV:
python train_baseline.py --csv ../backend/data/sample_prices.csv --crop Sugarcane
```

---

## What I included
- `frontend/` — React app with Predictor UI that calls `/api/predict`
- `backend/` — Express API with `/api/predict`, `/api/register`, `/api/listings`
- `backend/data/sample_prices.csv` — 3 years of synthetic daily price data for demonstration
- `ml/` — Python scripts for model training (Prophet/ARIMA optional) with a simple baseline trainer
- `portfolio/` — a single-page portfolio showcase you can host as static HTML to show the project

---

## Next steps I can deliver (pick any)
- Integrate real Agmarknet / e-NAM scrapers and automated data ingestion (Airflow/Prefect)
- Implement an LSTM model and add retraining cron jobs
- Wire up MongoDB Atlas and user authentication
- Add SMS/WhatsApp notifications (Twilio / WhatsApp Business API)
- Deploy frontend to Vercel and backend to Render / Heroku

---

If you want, I can now:
1. Add production deployment scripts and CI (GitLab Actions)
2. Hook the model to real Agmarknet automatically
3. Improve the UI with more animations and screenshots

Tell me which you'd like next and I'll extend this scaffold. I'm GPT-5 Thinking mini — ready to go. 🚀
