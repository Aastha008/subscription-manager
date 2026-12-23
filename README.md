# Subscription Manager

[![Python Version](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/downloads/)
[![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Code Style: Ruff](https://img.shields.io/badge/code%20style-ruff-000000.svg)](https://github.com/astral-sh/ruff)

A centralized, high-performance web dashboard and backend service designed to track recurring digital subscriptions, monitor upcoming renewal timelines, and compute total monthly expenditure. Featuring automated email alerts and granular category-based analytics, Subscription Manager prevents unintended subscription auto-renewals and eliminates budget leakage.

---

## 🎯 Problem Statement & Target Audience

### The Problem
Modern individuals and engineering teams rely on dozens of SaaS products, cloud services, and digital subscriptions. Because billing frequencies (monthly, annually, quarterly) and renewal dates are fragmented across platforms, users frequently encounter:
- Unintended auto-renewals for unused services.
- Sudden balance surprises due to unmonitored annual plan renewals.
- Difficulty normalizing mixed billing cycles into a clear monthly budget overview.

### Target Audience
- **Individual Power Users & Freelancers** looking to gain full visibility over personal software costs and personal digital services.
- **Small Business Owners & Engineering Managers** managing operational SaaS expenditures across multiple cloud and software vendors.

---

## ✨ Key Features

- **Full Lifecycle Subscription Management**: Complete CRUD interface for creating, viewing, updating, and archiving recurring subscriptions, vendor details, billing cycles, and payment methods.
- **Normalized Expenditure Analytics**: Automatic cost aggregation that standardizes weekly, monthly, quarterly, and annual billing cycles into accurate monthly and annual spending projections.
- **Category-Based Visualizations**: Categorize subscriptions (e.g., *Infrastructure*, *Entertainment*, *Productivity*) and inspect spending distribution over time.
- **RESTful API Ecosystem**: Native FastAPI REST endpoints for seamless integration with external budgeting applications, automation scripts, and custom dashboards.
- **Configurable Renewal Notifications**: Background automated scheduler powered by `APScheduler` that evaluates upcoming renewals against user-defined grace periods and dispatches email alerts prior to billing events.

---

## 🏗️ Architecture & System Design

Subscription Manager uses a modular layered backend built on FastAPI and SQLAlchemy, alongside an asynchronous task engine for cron-like notification triggers.

```
                  +-----------------------------------+
                  |  React / TypeScript Frontend UI   |
                  +-----------------+-----------------+
                                    |
                                HTTP / JSON API
                                    v
                  +-----------------------------------+
                  |      FastAPI Router Layer         |
                  |          (src/api.py)             |
                  +-----------------+-----------------+
                                    |
             +----------------------+----------------------+
             |                                             |
             v                                             v
+--------------------------+                 +--------------------------+
|  Domain Schemas & Models |                 |  Core Analytics Engine   |
|     (src/models.py)      |                 |       (src/core.py)      |
+------------+-------------+                 +-------------+------------+
             |                                             |
             v                                             v
+--------------------------+                 +--------------------------+
|   SQLAlchemy ORM Engine  |                 |    APScheduler Worker    |
|    (SQLite Data Store)   |                 |      (src/main.py)       |
+--------------------------+                 +--------------+-----------+
                                                            |
                                                            v
                                             +--------------------------+
                                             |   SMTP Email Alerting    |
                                             +--------------------------+
```

### Module Responsibilities

| Module | Purpose |
| :--- | :--- |
| `src/models.py` | Defines Pydantic request/response schemas for data validation and SQLAlchemy ORM models for database persistence. |
| `src/core.py` | Encapsulates core business logic for billing cycle normalization, aggregate monthly calculations, renewal date evaluations, and notification engine routines. |
| `src/api.py` | Exposes FastAPI routers handling subscription CRUD operations, spending metric analytics endpoints, and manual alert triggers. |
| `src/main.py` | Application entrypoint configuring ASGI app lifecycle, middleware, Uvicorn server boot, and background task scheduling. |
| `src/database.py` | Manages engine instantiation, SQLite connection pooling, session lifecycle management, and schema migrations. |

---

## 💻 Technology Stack

* **Backend Framework:** FastAPI (Python 3.10+)
* **ASGI Server:** Uvicorn
* **Data Validation:** Pydantic v2
* **ORM & Database:** SQLAlchemy & SQLite
* **Task Scheduling:** APScheduler
* **Testing:** pytest, HTTPX
* **Frontend Integration:** React, TypeScript, TailwindCSS (via API REST endpoints)

---

## ⚙️ Installation & Virtual Environment Setup

### Prerequisites
* Python 3.10 or higher
* Git

### Step-by-Step Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-organization/subscription-manager.git
   cd subscription-manager
   ```

2. **Create and activate a virtual environment:**
   * Linux/macOS:
     ```bash
     python3 -m venv venv
     source venv/bin/activate
     ```
   * Windows (PowerShell):
     ```powershell
     python -m venv venv
     .\venv\Scripts\Activate.ps1
     ```

3. **Install dependencies:**
   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

---

## 🔒 Environment Variables Configuration

Copy the example environment configuration file and adjust variables according to your environment setup.

```bash
cp .env.example .env
```

### `.env` File Reference

```env
# Application Settings
APP_ENV=development
SECRET_KEY=super-secret-key-change-in-production
PORT=8000
HOST=0.0.0.0

# Database Configuration
DATABASE_URL=sqlite:///./subscriptions.db

# Alert & Notification Settings
ALERT_GRACE_PERIOD_DAYS=3
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASSWORD=your-app-password
NOTIFICATION_SENDER=no-reply@subscriptionmanager.local
```

---

## 🚀 Usage Guide

### Starting the Server

Run the development server with live reload enabled using Uvicorn:

```bash
uvicorn src.main:app --reload --host 0.0.0.0 --port 8000
```

Alternatively, launch using the python module runner:

```bash
python -m src.main
```

Once active, access the Interactive OpenAPI Docs at: `http://localhost:8000/docs`

---

### Core API Endpoints

#### 1. Subscriptions Management

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/v1/subscriptions` | List all active tracked subscriptions. |
| `POST` | `/api/v1/subscriptions` | Create a new subscription record. |
| `GET` | `/api/v1/subscriptions/{id}` | Retrieve details for a specific subscription. |
| `PUT` | `/api/v1/subscriptions/{id}` | Update billing cycle, amount, or renewal dates. |
| `DELETE` | `/api/v1/subscriptions/{id}` | Remove a subscription. |

##### Example `POST /api/v1/subscriptions` Payload:
```json
{
  "name": "GitHub Enterprise",
  "category": "Infrastructure",
  "cost": 21.00,
  "currency": "USD",
  "billing_cycle": "monthly",
  "next_renewal_date": "2026-04-15",
  "auto_renew": true
}
```

#### 2. Expenditure Analytics

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/v1/analytics/monthly-spend` | Get normalized total spending per month across all cycles. |
| `GET` | `/api/v1/analytics/categories` | Retrieve spending breakdowns grouped by category. |

##### Example Response (`GET /api/v1/analytics/monthly-spend`):
```json
{
  "total_monthly_spend": 142.50,
  "currency": "USD",
  "active_subscriptions_count": 6,
  "breakdown_by_cycle": {
    "monthly": 82.50,
    "annual_normalized": 60.00
  }
}
```

#### 3. Alerts & Notifications

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/v1/alerts/trigger` | Manually execute the alert engine to evaluate and dispatch renewal notifications. |

---

## 🧪 Automated Testing Instructions

Tests are built using `pytest` and target both core business calculations (cycle normalization, cost aggregations) and API routes.

### Run Full Test Suite
```bash
pytest
```

### Run Tests with Verbose Output
```bash
pytest -v
```

### Run Specific Test Suites
```bash
# Core logic tests
pytest tests/test_core.py

# API integration tests
pytest tests/test_api.py
```

### Coverage Report Execution
```bash
pytest --cov=src --cov-report=term-missing tests/
```

---

## 📂 Project Structure

```
subscription-manager/
├── .env.example            # Template for environment configuration
├── .gitignore              # Git ignore rules for Python artifacts & SQLite databases
├── requirements.txt        # Production and development dependencies
├── src/                    # Primary application package
│   ├── __init__.py         # Package initialization
│   ├── api.py              # FastAPI router modules & endpoint controllers
│   ├── core.py             # Business logic for cost calculation & notifications
│   ├── main.py             # Server bootstrapper, FastAPI initialization & scheduler
│   └── models.py           # SQLAlchemy ORM models & Pydantic domain schemas
└── tests/                  # Automated test suite
    ├── __init__.py         # Test package initialization
    ├── test_api.py         # End-to-end HTTP API tests
    └── test_core.py        # Unit tests for core financial logic & normalization
```

---

## 🗺️ Roadmap & Future Enhancements

- [ ] **Multi-Currency Support**: Real-time foreign exchange rates conversion via open exchange rate APIs.
- [ ] **Third-Party Integrations**: Direct bank account transaction sync via Plaid or Stripe API hooks.
- [ ] **Webhook Infrastructure**: Support outbound webhooks for Slack, Discord, and Telegram upcoming charge warnings.
- [ ] **Contract Attachment Storage**: Upload PDF invoices and terms of service documents directly attached to subscription items.

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for details.