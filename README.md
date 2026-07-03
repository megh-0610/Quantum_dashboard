# Quantum Dashboard

---

## Overview

Quantum Dashboard is a web-based application developed to simplify and visualize quantum computing operations using Qiskit and FastAPI. The dashboard provides an interactive interface where users can monitor quantum jobs, explore quantum computing concepts, and interact with IBM Quantum services through a clean and user-friendly interface.

The project combines a lightweight HTML frontend with a FastAPI backend powered by Qiskit to create an interactive quantum computing dashboard.

---

## 🌐 Live Demo

### Frontend (Dashboard)

**https://rainbow-truffle-cb4852.netlify.app**

### Backend API

**https://quantum-dashboard-3504.onrender.com**

### API Documentation (Swagger UI)

**https://quantum-dashboard-3504.onrender.com/docs**

---

## Features

- Interactive Quantum Dashboard
- IBM Quantum Runtime Integration
- Quantum Job Monitoring
- Real-time Backend Communication
- FastAPI REST API
- Responsive HTML Frontend
- Qiskit-powered Quantum Operations
- API Documentation using Swagger UI

---

## Project Structure

```text
Quantum_dashboard/
│
├── backend/
│   ├── main.py
│   └── requirements.txt
│
├── frontend/
│   ├── final.html
│   └── _redirects
│
└── README.md
```

### Folder Description

- **frontend/** – Contains the HTML dashboard and Netlify redirect configuration.
- **backend/** – Contains the FastAPI application and quantum processing logic.
- **README.md** – Project documentation.

---

## Running the Project Locally

### Prerequisites

- Python 3.8+
- Git
- FastAPI
- Qiskit

---

## Backend Setup

Navigate to the backend folder:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the virtual environment.

### Windows

```bash
.venv\Scripts\activate
```

### Linux / macOS

```bash
source .venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Run the FastAPI server:

```bash
uvicorn main:app --reload
```

The backend will be available at:

```
http://localhost:8000
```

---

## Frontend Setup

1. Open the `frontend` folder.
2. Open `final.html` in your browser.
3. Ensure the `BASE_URL` points to:

```javascript
https://quantum-dashboard-3504.onrender.com
```

---

## Deployment

### Frontend

Hosted on **Netlify**

```
https://rainbow-truffle-cb4852.netlify.app
```

### Backend

Hosted on **Render**

```
https://quantum-dashboard-3504.onrender.com
```

---

## Usage

1. Open the live dashboard.
2. Connect using your IBM Quantum credentials.
3. Monitor quantum jobs.
4. View quantum execution details.
5. Explore quantum backend information.

---

## Technologies Used

- Python
- FastAPI
- Qiskit IBM Runtime
- HTML
- CSS
- JavaScript
- Git
- GitHub
- Netlify
- Render

---

## Acknowledgments

- IBM Quantum
- Qiskit
- FastAPI
- Netlify
- Render

---
