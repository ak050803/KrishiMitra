# 🌾 KrishiMitra

### AI-Powered Crop Price Prediction and Farmer–Dealer Platform

KrishiMitra is a full-stack agricultural application that combines **machine learning, market data, location-based crop discovery, and farmer–dealer interaction** in one platform.

The system allows users to explore crops by **state and district**, request crop-price predictions for a selected crop and date, and interact with a farmer/dealer marketplace workflow. It also includes authentication and a bilingual FAQ-style chatbot.

The application is built with a **React frontend**, **Flask/Python backend**, **MongoDB**, and **TensorFlow/Keras LSTM models** trained on historical agricultural price data.

---

## ✨ Features

### 📈 Crop Price Prediction

KrishiMitra provides a prediction API that accepts:

* State
* District
* Crop
* Optional date

The request is passed to the prediction service, which selects the appropriate state/crop model and generates a forecast from the trained model artifacts.

The repository contains trained TensorFlow/Keras `.h5` models together with `.pkl` scaler files for individual state–crop combinations.

---

### 🧠 LSTM-Based Time-Series Modeling

The machine-learning pipeline uses **Long Short-Term Memory (LSTM)** neural networks for agricultural price forecasting.

The training service uses:

* TensorFlow / Keras
* LSTM layers
* Dense layers
* Dropout
* Early stopping
* Model checkpoints
* Scikit-learn metrics

The training configuration includes a historical sequence length, prediction horizon, number of epochs, and batch size.

Current configuration defaults include:

| Parameter              | Default |
| ---------------------- | ------: |
| Historical data period | 4 years |
| Sequence length        |      28 |
| Prediction horizon     |       7 |
| Training epochs        |      40 |
| Batch size             |      64 |

These values are configurable through environment variables.

---

## 🗺️ State, District and Crop Discovery

The backend exposes APIs for dynamically retrieving:

```text
State
  ↓
District
  ↓
Crop
```

The application reads this information from MongoDB rather than relying exclusively on hard-coded frontend data.

Available endpoints include:

```text
GET /api/states
GET /api/districts?state=<state>
GET /api/crops?state=<state>&district=<district>
```

The backend queries the `crops` collection to obtain the available geographical and crop values.

---

## 🧑‍🌾 Farmer Selling Workflow

KrishiMitra includes a market workflow where a farmer can submit a **sell intent** containing information such as:

* Farmer name
* Contact information
* Email
* District
* Crop
* Expected price

The backend maintains active farmer selling requests in memory and attempts to match them with dealers whose configured district preferences contain the farmer's district.

### Selling Flow

```text
Farmer
   │
   │ Select crop + district
   ▼
Submit Sell Intent
   │
   ▼
Backend Matching Logic
   │
   ├───────────────┐
   ▼               ▼
Matching       No Matching
Dealers           Dealers
   │
   ▼
Dealer View
```

Active selling intents are configured to expire after **300 seconds (5 minutes)**.

---

## 🤝 Dealer Workflow

The application contains a dedicated dealer experience.

Dealers can configure district preferences and view farmer selling requests relevant to those districts.

This creates a simple connection between:

```text
Farmer's selling requirement
            ↓
District-based matching
            ↓
Relevant dealers
```

The dealer functionality is exposed through the market blueprint in the Flask backend.

---

## 🤖 Bilingual Chatbot

KrishiMitra includes an FAQ-based chatbot exposed through:

```text
/api/chatbot
```

The chatbot contains predefined responses in:

* English
* Hindi

It covers common application questions such as:

* Registration
* Login
* Selling crops
* Platform usage
* Support-related questions

The implementation uses regular expressions and fuzzy string matching to identify the closest supported FAQ when the user's message does not exactly match a predefined phrase.

### Chatbot Flow

```text
User Message
      │
      ▼
Message Processing
      │
      ▼
Keyword / Similarity Matching
      │
      ▼
English / Hindi Response
```

This is a **rule/FAQ-based chatbot**, not a generative AI chatbot.

---

## 🔐 Authentication

The backend contains a dedicated authentication blueprint and JWT infrastructure.

The application supports separate farmer/dealer workflows, with authentication handled through the Flask backend. The Flask application initializes `Flask-JWT-Extended` and registers the authentication blueprint alongside the other application modules.

---

## 🏗️ System Architecture

```text
                         ┌─────────────────────┐
                         │    React Frontend   │
                         │ React 18 + Tailwind │
                         └──────────┬──────────┘
                                    │
                                    │ REST API
                                    ▼
                         ┌─────────────────────┐
                         │   Flask Backend     │
                         │      Python         │
                         └──────────┬──────────┘
                                    │
              ┌─────────────────────┼─────────────────────┐
              │                     │                     │
              ▼                     ▼                     ▼
       ┌─────────────┐       ┌─────────────┐      ┌─────────────┐
       │   MongoDB   │       │ TensorFlow  │      │   Market &  │
       │    Data     │       │    LSTM     │      │   Chatbot   │
       └─────────────┘       └─────────────┘      └─────────────┘
```

The Flask application registers separate blueprints for:

```text
Authentication
Crop Discovery
Prediction
Data Ingestion
Model Training
Market / Dealer
Chatbot
```

---

# 🧠 Machine Learning Pipeline

The project separates data preparation, training, and prediction into dedicated services.

```text
Historical Agricultural Data
            │
            ▼
     Data Ingestion
            │
            ▼
       Preprocessing
            │
            ▼
      Time-Series Data
            │
            ▼
     Sequence Creation
            │
            ▼
        Scaling
            │
            ▼
       LSTM Training
            │
            ▼
       Model (.h5)
            +
       Scaler (.pkl)
            │
            ▼
     Prediction Service
            │
            ▼
      Flask Prediction API
            │
            ▼
        React Frontend
```

The backend contains dedicated services for ingestion, preprocessing, training, prediction, and MongoDB access.

---

## 📊 Data

The repository contains agricultural data under:

```text
backend/data/
```

Current data files include:

```text
Final.csv
farmers.json
listings.json
top_crops_by_district.json
```

`Final.csv` is the primary CSV dataset present in the repository, while the JSON files provide supporting farmer, listing and crop-by-district data.

The backend configuration also defines an Agmarknet bulk-data URL that can be overridden through an environment variable.

---

# 🤖 Trained Models

The repository includes pre-trained model artifacts under:

```text
backend/models/
```

Models are organized using state and crop names, for example:

```text
Andhra Pradesh__Chillies__model.h5
Andhra Pradesh__Chillies__scaler.pkl

Andhra Pradesh__Cotton__model.h5
Andhra Pradesh__Cotton__scaler.pkl

Andhra Pradesh__Groundnut__model.h5
Andhra Pradesh__Groundnut__scaler.pkl
```

The `.h5` files contain trained neural-network models, while the `.pkl` files store the corresponding preprocessing/scaling artifacts.

This design allows the prediction service to select a model according to the requested state and crop rather than using one generic model for every combination.

---

# 🖥️ Frontend

The frontend is a React 18 application using Tailwind CSS and several supporting libraries.

The project includes:

* React 18
* React Router
* Axios
* Tailwind CSS
* Framer Motion
* Chart.js
* React Icons
* Lucide React
* React Simple Typewriter

The source tree is organized into:

```text
frontend/src/
├── components/
├── data/
├── pages/
├── App.jsx
├── index.css
└── index.js
```

---

## 🧩 Frontend Components

The frontend is organized around reusable components for the major application workflows.

Examples include:

* Navigation
* Search
* Crop cards
* Crop grid
* Crop prediction modal
* Authentication context
* Chatbot
* Dealer interface

The frontend also contains dedicated pages for major user-facing sections.

---

# 🛠️ Technology Stack

## Frontend

| Technology              | Purpose                |
| ----------------------- | ---------------------- |
| React 18                | UI development         |
| React Router            | Client-side navigation |
| Tailwind CSS            | Styling                |
| Axios                   | API communication      |
| Framer Motion           | UI animations          |
| Chart.js                | Data visualization     |
| React Icons             | Icons                  |
| Lucide React            | Interface icons        |
| React Simple Typewriter | Animated text          |

## Backend

| Technology         | Purpose                              |
| ------------------ | ------------------------------------ |
| Python             | Backend and ML development           |
| Flask              | REST API                             |
| Flask-CORS         | Cross-origin requests                |
| Flask-JWT-Extended | JWT authentication                   |
| PyMongo            | MongoDB connectivity                 |
| Pandas             | Data processing                      |
| NumPy              | Numerical computation                |
| TensorFlow / Keras | LSTM model training and inference    |
| Scikit-learn       | Scaling and evaluation               |
| Joblib             | Model preprocessing artifact storage |

The backend dependency configuration is maintained in `backend/requirements.txt`.

## Database

**MongoDB** is used as the application's database layer.

The backend configuration supports both a local MongoDB URI and a MongoDB connection string supplied through `MONGODB_URI`.

---

# 📁 Project Structure

```text
KrishiMitra/
│
├── backend/
│   ├── data/
│   │   ├── Final.csv
│   │   ├── farmers.json
│   │   ├── listings.json
│   │   └── top_crops_by_district.json
│   │
│   ├── models/
│   │   ├── *.h5
│   │   └── *.pkl
│   │
│   ├── routes/
│   │   ├── auth_route.py
│   │   ├── chatbot_route.py
│   │   ├── crops_route.py
│   │   ├── ingest_route.py
│   │   ├── market_route.py
│   │   ├── predict_route.py
│   │   └── train_route.py
│   │
│   ├── services/
│   │   ├── ingest_service.py
│   │   ├── mongo_client.py
│   │   ├── predict_service.py
│   │   ├── preprocess_service.py
│   │   └── train_service.py
│   │
│   ├── app.py
│   ├── cleanup.py
│   ├── config.py
│   ├── db.py
│   ├── requirements.txt
│   ├── test_ai.py
│   └── train_all.py
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── data/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── index.js
│   │
│   ├── .env.example
│   ├── package.json
│   ├── postcss.config.js
│   └── tailwind.config.js
│
├── .gitignore
├── LICENSE
└── README.md
```

The repository currently follows this frontend/backend separation and contains dedicated route/service layers on the backend.

---

# ⚙️ Configuration

The backend reads its configuration from environment variables.

Important variables include:

```env
MONGODB_URI=your_mongodb_connection_string
MONGODB_DB=krishimitra

KM_YEARS=4
KM_SEQ_LEN=28
KM_PRED_HORIZON=7
KM_EPOCHS=40
KM_BATCH=64
```

The project also supports overriding the configured Agmarknet data source through:

```env
AGMARKNET_BULK_URL=your_data_source
```

These values are defined in `backend/config.py`.

---

# 🚀 Running the Project Locally

## Prerequisites

Install:

* Python
* Node.js and npm
* MongoDB or MongoDB Atlas
* Git

---

## 1. Clone the Repository

```bash
git clone https://github.com/ak050803/KrishiMitra.git
cd KrishiMitra
```

---

## 2. Backend Setup

Move into the backend:

```bash
cd backend
```

Create a virtual environment.

### Windows

```powershell
python -m venv venv
venv\Scripts\activate
```

### macOS / Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## 3. Configure MongoDB

Set the MongoDB connection variables before starting the backend:

```env
MONGODB_URI=your_mongodb_connection_string
MONGODB_DB=krishimitra
```

The backend configuration defaults to:

```text
mongodb://localhost:27017
```

if `MONGODB_URI` is not supplied.

---

## 4. Start the Backend

From the `backend` directory:

```bash
python app.py
```

The Flask application runs on:

```text
http://localhost:5000
```

The application also provides a basic health endpoint:

```text
GET /api/health
```

and a root endpoint indicating that the backend is running.

---

## 5. Frontend Setup

Open a second terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the React development server:

```bash
npm start
```

The frontend development application is configured through Create React App scripts.

---

# 🔌 Main API Endpoints

## Application

```http
GET /
GET /api/health
```

---

## Location and Crop Discovery

```http
GET /api/states

GET /api/districts?state=<state>

GET /api/crops?state=<state>&district=<district>
```

These endpoints retrieve available state, district and crop information from MongoDB.

---

## Price Prediction

```http
GET /api/predict?state=<state>&district=<district>&crop=<crop>
```

An optional date can also be supplied:

```http
GET /api/predict?state=<state>&district=<district>&crop=<crop>&date=<date>
```

The route passes the request to the prediction service for state/crop-specific inference.

---

## Farmer Market Workflow

```http
POST /api/market/sell-intent
```

Used for submitting a farmer's crop-selling intent.

The market module uses district preferences to identify potentially matching dealers.

---

## Chatbot

The chatbot blueprint is registered under:

```text
/api/chatbot
```

It provides FAQ-based English/Hindi responses using predefined intents and fuzzy matching.

---

# 🔄 End-to-End Prediction Flow

```text
User
 │
 │ Selects state
 ▼
District Selection
 │
 │ Selects crop
 ▼
Crop Selection
 │
 │ Requests prediction
 ▼
GET /api/predict
 │
 ▼
Prediction Service
 │
 ├── Locate state/crop model
 ├── Load .h5 model
 ├── Load scaler
 ├── Prepare historical sequence
 └── Generate forecast
 │
 ▼
Prediction Response
 │
 ▼
React Prediction Interface
```

The prediction route itself delegates the actual forecasting logic to `predict_state_crop()` in the prediction service.

---

# 🔐 Security Notes

KrishiMitra is currently a development/portfolio project and should be hardened before production deployment.

Important areas to address include:

* Move JWT secrets completely into environment variables.
* Never commit MongoDB credentials.
* Configure restrictive CORS origins for production.
* Protect training and ingestion endpoints.
* Validate all incoming API data.
* Add stronger authentication/authorization checks to sensitive operations.
* Configure MongoDB network access securely.

### Important

The current `backend/app.py` contains a JWT secret directly in the source code. Before deploying publicly, replace this with an environment variable and rotate the exposed development secret.

---

# 🧪 Development & Testing

The backend contains:

```text
backend/test_ai.py
```

for AI/prediction-related testing.

The repository also contains:

```text
backend/train_all.py
```

and dedicated training/ingestion routes and services for the ML workflow.

---

# 📌 Current Project Scope

KrishiMitra currently combines four major areas:

### 1. Agricultural Data

Historical crop-price data and supporting agricultural datasets.

### 2. Machine Learning

LSTM-based time-series models and state/crop-specific model artifacts.

### 3. Web Application

React frontend connected to a Flask REST API.

### 4. Farmer–Dealer Interaction

A market workflow for farmer selling intents and district-based dealer matching.

---

# 🎯 What This Project Demonstrates

KrishiMitra brings together several practical software-engineering and machine-learning concepts:

* Full-stack application development
* React component architecture
* REST API development
* Flask Blueprints
* MongoDB integration
* JWT authentication
* Data ingestion
* Data preprocessing
* Time-series forecasting
* LSTM neural networks
* Model serialization
* Scaler management
* State/crop-specific model selection
* Farmer/dealer workflow design
* Fuzzy text matching
* Multilingual FAQ responses
* Tailwind-based frontend development

---

# 🔮 Future Improvements

Potential improvements include:

* [ ] Move JWT secret completely to environment configuration
* [ ] Add stronger role-based authorization
* [ ] Add prediction confidence/error metrics
* [ ] Add historical-vs-predicted price visualization
* [ ] Improve model evaluation and validation
* [ ] Automate periodic model retraining
* [ ] Expand supported crops and regions
* [ ] Add persistent farmer selling-intent storage
* [ ] Add dealer verification
* [ ] Add notifications for farmer/dealer matches
* [ ] Expand chatbot coverage
* [ ] Add comprehensive automated API tests
* [ ] Add production deployment configuration
* [ ] Add monitoring and logging

---

# 👨‍💻 Author

**Ansu Kumar Singh**

GitHub:
https://github.com/ak050803

Project Repository:
https://github.com/ak050803/KrishiMitra

---

## 📄 License

This project is distributed under the license included in the repository.

See [`LICENSE`](LICENSE) for details.

---

⭐ If you find the project interesting, consider giving the repository a star.
