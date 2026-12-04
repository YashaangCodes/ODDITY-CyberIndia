# ODDITY Cyber India

### Find what doesn't fit.

**A rule-based digital threat investigation platform that helps users examine suspicious messages, URLs, and phone numbers using indicators inspired by Indian scam patterns.**

---

## 📸 Application Preview

Explore ODDITY Cyber India's investigation interface, featuring message, URL, and phone number analysis with a consistent dark-mode experience.

\<p align="center">   \<img src="assets/screenshots/home.png" width="49%" alt="ODDITY Home Dashboard" />   \<img src="assets/screenshots/message-analyzer.png" width="49%" alt="ODDITY Message Analyzer" /> \</p>

\<p align="center">   \<img src="assets/screenshots/url-analyzer.png" width="49%" alt="ODDITY URL Analyzer" />   \<img src="assets/screenshots/phone-analyzer.png" width="49%" alt="ODDITY Phone Analyzer" /> \</p>

---

## About the Project

ODDITY Cyber India is a digital threat investigation and scam-awareness platform designed to help users examine suspicious digital content before interacting with it.

Phishing messages, fraudulent links, impersonation attempts, and phone-based scams often rely on urgency, deception, and misplaced trust. ODDITY aims to make some of the warning signs easier to recognize.

The platform brings together three analysis modules:

- **Message Analyzer:** Implemented and usable for examining suspicious message content.
- **URL Analyzer:** Implemented and usable for examining suspicious URL characteristics.
- **Phone Analyzer:** Experimental and currently under development/testing.

The analyzers use predefined rules and available reputation indicators to identify potential warning signs and return an explainable risk assessment. ODDITY is an investigation aid, not an authority that can determine with certainty whether something is safe or malicious.

The goal is simple: help users understand **what doesn't fit and why.**

## Features

### 1. Message Analyzer

Examines submitted message content for indicators commonly associated with fraudulent communication.

- Detects suspicious credential and OTP requests.
- Identifies urgency and pressure-based language.
- Recognizes reward, prize, and lottery lures.
- Examines combinations of suspicious indicators.
- Generates a risk assessment with supporting evidence.

**Status:** Implemented and usable. Results are rule-based and should be treated as indicators, not definitive verdicts.

### 2. URL Analyzer

Examines URLs for structural irregularities and characteristics that may be associated with phishing or impersonation.

- URL validation and normalization.
- HTTPS and domain-structure checks.
- IP-address-based URL detection.
- Brand impersonation detection.
- Typosquatting detection.
- Suspicious brand references in URL paths.
- Encoded brand-path detection.
- Redirect and URL user-information checks.
- Risk assessment with explanatory indicators.

**Status:** Implemented and usable. A URL that receives a low-risk score is not guaranteed to be legitimate or harmless.

### 3. Phone Analyzer

Designed to evaluate phone numbers using validation, normalization, and available reputation indicators.

- Phone number validation.
- Number normalization.
- Country and number-type identification.
- Reputation-based assessment.
- Risk scoring and supporting explanations.

**Status:** Experimental and under development/testing. Its data coverage and assessment logic are still being evaluated. Treat its output as preliminary.

## How It Works

ODDITY follows a frontend-backend architecture.

1. The user selects an analyzer and submits content for examination.
2. The React frontend sends the input to the corresponding FastAPI endpoint.
3. The backend processes the input using the relevant analysis module.
4. Detection rules and available reputation indicators are evaluated.
5. The backend returns a structured analysis response.
6. The frontend presents the risk assessment and supporting indicators.

The analysis logic resides in the backend. The frontend is responsible for collecting input and presenting results.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, JavaScript, CSS |
| Build Tool | Vite |
| Backend | Python, FastAPI |
| API Validation | Pydantic |
| Phone Analysis | phonenumbers |
| API Communication | REST, JSON |
| UI Icons | Lucide React |

## Project Architecture

```text
ODDITY-CyberIndia/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   ├── message_routes.py
│   │   │   ├── url_routes.py
│   │   │   └── phone_routes.py
│   │   │
│   │   ├── data/
│   │   │   ├── brands.py
│   │   │   └── phone_reputation.py
│   │   │
│   │   ├── schemas/
│   │   ├── services/
│   │   ├── utils/
│   │   └── main.py
│   │
│   └── requirements.txt
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── context/
│   │   ├── hooks/
│   │   ├── mappers/
│   │   ├── services/
│   │   ├── utils/
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   └── package.json
│
├── .gitignore
└── README.md
```

## Running Locally

### Prerequisites

- Python 3.10 or later
- Node.js and npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/YashaangCodes/ODDITY-CyberIndia.git
cd ODDITY-CyberIndia
```

### 2. Start the Backend

```bash
cd backend
python -m venv .venv
```

Activate the environment:

**Windows**
```bash
.venv\Scripts\activate
```

**Linux / macOS**
```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the FastAPI server:

```bash
uvicorn app.main:app --reload
```

Backend: `http://127.0.0.1:8000`

API documentation: `http://127.0.0.1:8000/docs`

### 3. Start the Frontend

Open another terminal:

```bash
cd frontend
npm install
```

Create a `.env` file inside the frontend directory:

```env
VITE_API_BASE_URL=http://127.0.0.1:8000
```

Start the development server:

```bash
npm run dev
```

Frontend: `http://localhost:5173`

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Backend status |
| GET | `/health` | Health check |
| POST | `/api/v1/analyze/message` | Message analysis |
| POST | `/api/v1/analyze/url` | URL analysis |
| POST | `/api/v1/analyze/phone` | Phone analysis (experimental) |

Interactive API documentation is available through FastAPI's Swagger UI at `/docs`.

## Project Scope and Limitations

ODDITY Cyber India is an educational investigation and scam-awareness prototype.

- Detection relies on predefined rules and the reputation data available to the application.
- It may produce false positives or false negatives.
- It does not guarantee detection of every scam, phishing attempt, or malicious link.
- A low-risk result does not guarantee that submitted content is safe.
- Reputation data may be limited and may include demonstration or synthetic entries.
- The Phone Analyzer is experimental and its results are especially subject to change while testing continues.
- The platform does not replace professional cybersecurity tools, trusted security advice, or independent verification.

**Never share passwords, OTPs, banking credentials, or other sensitive information based solely on an ODDITY result. Verify suspicious requests through an official, independently obtained channel.**

## Project Status

ODDITY Cyber India is a college project exploring practical applications of cybersecurity concepts, rule-based detection, API development, and frontend-backend integration.

- **Message Analyzer:** Implemented and usable.
- **URL Analyzer:** Implemented and usable.
- **Phone Analyzer:** Under development/testing.

The project is an evolving academic prototype. Features, detection rules, and data coverage may change as development and testing continue.

## Acknowledgements

Built with curiosity, experimentation, and the goal of making digital threat awareness more accessible.

---

**ODDITY Cyber India | Find what doesn't fit.**
