# 🏪 DukaanAI – AI-Powered Digital Business Assistant

DukaanAI is an AI-powered digital business management platform designed to help small shop owners manage their daily business activities efficiently.

It brings essential business operations such as sales tracking, inventory management, customer records, expense tracking, financial reporting, and AI-powered assistance into one platform.

The platform combines digital record-keeping, voice-based interaction, and intelligent financial insights to make everyday shop management easier, smarter, and more accessible.

## ✨ Features

- **User-Driven Store Setup:** Shopkeepers can enter their own store name, owner name, and opening cash drawer balance.
- **Dashboard:** View important business information and daily financial performance.
- **Sales Management:** Record and monitor daily sales through manual entry and inventory-based sales.
- **Voice-to-Transaction Conversion:** Convert spoken sales, Udhaar/credit entries, and expenses into structured transaction records using the browser Web Speech API (`en-IN`) and Google Gemini.
- **Inventory Management:** Manage products, product details, stock quantities, and inventory information.
- **Customer Management:** Maintain customer records and track credit transactions through the Udhaar Book.
- **Expense Tracking:** Record and monitor daily business expenses.
- **Live Financial Calculations:** View Today's Sales, Cash & UPI Received, Udhaar Pending, Cash Drawer Balance, and Net Profit.
- **Cash-Flow Forecast:** View a 7-day cash-flow forecast to understand expected financial activity.
- **Financial Reports:** Analyze sales, expenses, and business performance.
- **Data Visualization:** Interactive financial charts and dashboard visualizations using Recharts.
- **DukaanAI Assistant:** Get AI-powered answers and useful business insights based on available shop data.

## 🤖 AI Models and API Integration

DukaanAI integrates Google's Gemini AI to provide intelligent business assistance and voice-based transaction processing.

**AI Model:** Google Gemini 2.5 Flash (`gemini-2.5-flash`)

**AI Provider:** Google AI

**API:** Google Gemini API

**Python SDK:** `google-genai`

### AI Capabilities

- Answers business-related and financial questions.
- Analyzes available shop data.
- Provides insights based on sales, expenses, customers, and products.
- Converts voice-based business entries into structured transaction information.
- Helps shopkeepers understand their business performance.

### Voice Technology

- Browser Web Speech API for speech recognition.
- Language configuration: Indian English (`en-IN`).
- Google Gemini for interpreting spoken business entries.

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Frontend | React.js, Vite, JavaScript, CSS |
| Data Visualization | Recharts |
| Backend | Python, FastAPI |
| Database | SQLite |
| AI Model | Google Gemini 2.5 Flash |
| AI API | Google Gemini API |
| Python AI SDK | google-genai |
| Voice Input | Browser Web Speech API |
| API Communication | REST API |
| Development Tools | VS Code, Git, GitHub |

## 📂 Project Structure

```text
DukaanAI/
│
├── README.md
├── .gitignore
│
└── dukaanai/
    │
    ├── backend/
    │   ├── main.py
    │   ├── requirements.txt
    │   ├── .env.example
    │   └── ...
    │
    └── frontend/
        ├── src/
        │   ├── App.jsx
        │   ├── api.js
        │   ├── index.css
        │   └── ...
        ├── public/
        ├── package.json
        ├── package-lock.json
        └── index.html
```

## 🚀 How to Run the Project

### Prerequisites

Make sure the following tools are installed:

- Python 3.10 or above
- Node.js and npm
- Git
- Google Gemini API key

Get your Gemini API key from [Google AI Studio](https://aistudio.google.com/).

### 1. Clone the Repository

Open PowerShell or a terminal:

```bash
git clone https://github.com/Anaghabhat28/DukaanAI.git
cd DukaanAI
```

### 2. Backend Setup

Open the first terminal:

```bash
cd dukaanai/backend
```

Create a Python virtual environment:

```bash
python -m venv .venv
```

Activate the virtual environment (Windows PowerShell):

```powershell
.venv\Scripts\activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file inside the `dukaanai/backend/` directory.

You can copy the example file:

```powershell
Copy-Item .env.example .env
```

Open the `.env` file and add your Gemini API key:

```env
GEMINI_API_KEY=your_gemini_api_key_here
```

**Important:** Replace the placeholder with your actual API key. Never upload your `.env` file or expose your API key publicly.

### 4. Start the Backend Server

In the backend terminal, run:

```bash
uvicorn main:app --reload --port 8000
```

Backend URL:

`http://127.0.0.1:8000`

API Documentation:

`http://127.0.0.1:8000/docs`

### 5. Frontend Setup

Open a second terminal:

```bash
cd dukaanai/frontend
```

Install frontend dependencies:

```bash
npm install
```

Start the frontend development server:

```bash
npm run dev
```

Open the URL displayed in the terminal (usually):

`http://localhost:5173`

**Note:** Keep both the backend and frontend terminals running while using DukaanAI.

## 🔐 Environment Variables and Security

DukaanAI uses environment variables to protect sensitive configuration details.

| Variable | Description |
|---|---|
| `GEMINI_API_KEY` | API key used to access Google Gemini |

Security practices:

- Never commit or upload your actual `.env` file.
- Keep `.env.example` in the public repository.
- Add `.env` to `.gitignore`.
- Never expose API keys in frontend code or public GitHub commits.

## 🎯 Project Objective

The main objective of DukaanAI is to simplify business management for small shop owners by combining digital record-keeping with AI-powered assistance.

It aims to make everyday business operations easier, more organized, and more accessible through a single platform.

By integrating voice-based transactions, inventory management, financial tracking, and AI-powered insights, DukaanAI helps shopkeepers manage their businesses more efficiently.

## 👥 Team Members

This project is collaboratively developed by:

1. **J. Anagha Bhat**  
   GitHub: [@Anaghabhat28](https://github.com/Anaghabhat28)

2. **Janani N**  
   GitHub: [@jananigowda18](https://github.com/jananigowda18)

---

**DukaanAI – Smarter Business Management, Powered by AI.**
