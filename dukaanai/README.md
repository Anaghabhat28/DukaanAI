# DukaanAI — Smart Shop Accounting & Voice AI Platform

## Features

- **User-Driven Store Setup:** Shopkeeper enters their own store name, owner name, and opening cash drawer balance.
- **Voice-to-Transaction Conversion:** Uses Browser Web Speech API (`en-IN`) and Google Gemini API (`gemini-2.5-flash`) to convert spoken sales, Udhaar/credit entries, and expenses into SQLite records.
- **Live Financial Calculations:** Real-time computation of Today's Sales, Cash & UPI Received, Udhaar Pending, Cash Drawer Balance, Net Profit, and 7-Day Cash-Flow Forecast.
- **Complete Modules:** Dashboard, Sales (Manual & Inventory), Udhaar Book (Customer Credit Ledger), Expenses, Inventory, Reports, and DukaanAI Assistant.
- **Data Visualization:** Uses Recharts for financial charts and dashboard visualizations.

## Tech Stack

- **Frontend:** React, Vite, JavaScript, CSS, Recharts
- **Backend:** Python, FastAPI
- **Database:** SQLite
- **AI Model:** Google Gemini 2.5 Flash (`gemini-2.5-flash`)
- **AI API:** Google Gemini API
- **Python SDK:** `google-genai`
- **Voice Input:** Browser Web Speech API (`en-IN`)

## Setup & Run

### Prerequisites

- Python 3.10+
- Node.js and npm
- Google Gemini API key ([Google AI Studio](https://aistudio.google.com/))

### 1. Backend Setup

Open Terminal 1 (PowerShell):

```powershell
cd dukaanai\backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Create `.env` from `.env.example` if it does not already exist:

```powershell
Copy-Item .env.example .env
```

Add your Gemini API key to `.env`:

```env
GEMINI_API_KEY=your_actual_api_key
```

Run the backend:

```powershell
uvicorn main:app --reload --port 8000
```

Backend: `http://127.0.0.1:8000`

API Docs: `http://127.0.0.1:8000/docs`

### 2. Frontend Setup

Open a second terminal (PowerShell):

```powershell
cd dukaanai\frontend
npm install
npm run dev
```

Open the URL displayed in the terminal (usually `http://localhost:5173`).

## Environment Variables

| Variable | Description |
|---|---|
| `GEMINI_API_KEY` | Google Gemini API key |

- Keep `.env` private.
- Do not upload API keys to GitHub.
- Keep `.env.example` in the repository.

## Important

- Keep both backend and frontend terminals running.
- Allow microphone access for voice-based transaction entry.
- Use Chrome or Edge for speech recognition.
