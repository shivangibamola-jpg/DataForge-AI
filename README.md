
# 📊 DataForge AI

### 🧠 Universal Business Data Intelligence & Anomaly Detection Platform

📈 📂 🤖 📊 ✨

**DataForge AI** is an enterprise-grade data intelligence platform that transforms raw business datasets into meaningful insights. It supports CSV files and multi-worksheet Excel workbooks, performs automated data profiling, reversible cleaning, anomaly detection, business rule evaluation, predictive analytics, and AI-powered application generation.

*From raw business data to intelligent decisions.*

![Deployment](https://img.shields.io/badge/STATUS-LIVE%20AND%20DEPLOYED-e63946?style=flat-square)
![Frontend](https://img.shields.io/badge/FRONTEND-VERCEL-f08080?style=flat-square)
![Backend](https://img.shields.io/badge/BACKEND-RENDER-e63946?style=flat-square)

---

## 🌐 Live Application

🚀 DataForge AI is fully deployed and accessible online.

| Service | Link |
|---|---|
| 💻 Web Application | [Launch DataForge AI](https://data-forge-ai-4eqe.vercel.app) |
| ⚙️ Backend API Documentation | [Explore API Docs](https://dataforge-ai-m4sr.onrender.com/docs) |
| 💚 Backend Health Check | [Check API Status](https://dataforge-ai-m4sr.onrender.com/api/health) |

---

## 🏗️ Architecture Overview

DataForge AI follows a frontend-backend architecture with two main components: the Universal Data Intelligence Engine and AI App Studio.

- 💻 **Frontend:** React 18, Vite, Tailwind CSS and Recharts.
- ⚙️ **Backend:** FastAPI application server.
- 🧠 **Universal Engine:** Profiling, cleaning, anomaly detection, business rules and predictions.
- 🤖 **AI App Studio:** Excel analysis, database generation and CRUD applications.

---

## ✨ Key Features

### 📂 1. Universal Data Ingestion
- Upload CSV and Excel files.
- Process multi-worksheet workbooks.
- Switch between worksheets.
- Automatically identify data structures and column types.

### 🔍 2. Data Profiling & Exploration
- Automatic semantic column classification.
- Data completeness scores.
- Missing-value detection.
- Interactive dataset exploration.

### 🧹 3. Reversible Data Cleaning
- Remove duplicate records.
- Trim unnecessary whitespace.
- Handle missing values.
- Apply cleaning operations without writing code.
- Review and reverse transformations.

### 🚨 4. Machine Learning Anomaly Detection
- Isolation Forest anomaly detection.
- IQR statistical analysis.
- Z-score detection.
- Multi-metric anomaly identification.

### 📋 5. Business Rules & Exception Management
- Custom business thresholds.
- Automated rule evaluation.
- Severity-based exception classification.
- Approved exception management.

### 📈 6. Predictive Analytics & Visualizations
- Trend-based predictions.
- Automated analytical insights.
- Histogram and bar chart recommendations.
- Scatter plots and correlation analysis.

### 🤖 7. AI App Studio
- Analyze uploaded Excel workbooks.
- Generate database blueprints.
- Create dynamic relational entities.
- SQLite-based record storage.
- Predefined business templates.
- Full CRUD functionality.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| 💻 Frontend | React 18, Vite, TypeScript |
| 🎨 Styling | Tailwind CSS |
| 📊 Visualization | Recharts, Lucide Icons |
| ⚙️ Backend | Python, FastAPI |
| 📂 Data Processing | Pandas, NumPy |
| 🧠 Machine Learning | Scikit-learn, Isolation Forest |
| 📐 Statistics | IQR, Z-score |
| 🗄️ Database | SQLite |
| 🔗 Communication | REST API |
| ☁️ Frontend Hosting | Vercel |
| ☁️ Backend Hosting | Render |
| 🐳 Containerization | Docker, Docker Compose |

---

## 🚀 Quick Start

The repository includes startup scripts that automatically check prerequisites, prepare dependencies and launch both development servers.

### 🍎 macOS / Linux

```bash
./start.sh
```

### 🪟 Windows

```bash
start.bat
```

Open the local application at `http://localhost:3000`.

---

## 💻 Prerequisites

| Software | Supported Versions |
|---|---|
| 🐍 Python | 3.9–3.13 |
| 🟢 Node.js | 18.x, 20.x, 22.x |
| 📦 npm | 9.x or later |

---

## ⚙️ Manual Development Setup

### 1. 🔐 Environment Configuration

```bash
cp .env.example .env
```

### 2. 🐍 Backend Setup

```bash
cd backend

python3 -m venv venv
source venv/bin/activate

pip install --upgrade pip
pip install -r requirements.txt

export PYTHONPATH="$(pwd)"

uvicorn app.main:app --host 127.0.0.1 --port 8080 --reload
```

Windows activation:

```bash
venv\Scripts\activate
```

Backend documentation: `http://localhost:8080/docs`

### 3. ⚛️ Frontend Setup

Open another terminal:

```bash
cd frontend

npm install
npm run dev -- --port 3000 --host 127.0.0.1
```

Open `http://localhost:3000`.

---

## ☁️ Cloud Deployment

DataForge AI is fully deployed using a two-tier cloud architecture.

### ▲ Frontend — Vercel

- React and Vite application.
- Client-side routing and Vercel rewrites.
- Backend connection through `VITE_API_BASE_URL`.
- Optimized frontend builds.

### ☁️ Backend — Render

- Python 3.11 runtime.
- FastAPI and Uvicorn.
- Deployment configuration through `render.yaml`.
- Machine learning and scientific computing dependencies.

### 🔗 Live Deployment Links

- [DataForge AI — Web Application](https://data-forge-ai-4eqe.vercel.app)
- [Backend API](https://dataforge-ai-m4sr.onrender.com)
- [Swagger Documentation](https://dataforge-ai-m4sr.onrender.com/docs)

---

## 🐳 Docker Deployment

The project also supports containerized deployment.

```bash
docker compose up --build
```

This builds the frontend and backend services using the configured production setup.

---

## 🧪 Automated Testing

DataForge AI includes an automated Python test suite for verifying its core capabilities.

Run the tests:

```bash
PYTHONPATH=backend backend/venv/bin/python3 -m unittest backend/tests/test_api.py
```

### Verified Capabilities

1. 📂 Universal CSV and Excel ingestion.
2. 🔍 Data profiling and column classification.
3. 🧹 Reversible data cleaning.
4. 🚨 Machine learning anomaly detection.
5. 📋 Business rules and exception management.
6. 📊 Automated visualizations.
7. 📈 Predictive analytics.
8. 🤖 AI App Studio and CRUD functionality.

---

## 📁 Repository Structure

The repository is organized into separate backend, frontend, and sample-data directories.

See the complete folder structure below.

```text
DataForge-AI/
├── backend/
├── frontend/
├── sample_data/
├── .env.example
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── start.sh
└── start.bat
```

---

## 🔒 Security & Privacy

- 🔐 No API secrets or passwords are committed.
- 📂 Uploaded files are processed in memory or stored locally in the managed SQLite database.
- 🌐 CORS settings are configurable through `CORS_ORIGINS`.
- 🛡️ Environment-specific configuration is maintained separately from application code.

---

## 🌷 Project Vision

DataForge AI was built around a simple idea: business data should be useful without requiring everyone to become a data analyst or programmer.

From manufacturing and supply chain to procurement, inventory and operations, the goal is to make data analysis, anomaly detection and application generation accessible through one platform.

---

## 👩‍💻 About the Author

**Shivangi Bamola**

B.Tech | Artificial Intelligence & Data Science

📊 🧠 🤖 ✨

*Turning complex business data into clarity, one dataset at a time.*
