# trading-platform

A production-grade algorithmic trading platform built by an active XAUUSD trader with a verified track record (+174%, 75.8% win rate, 3,045 trades).

This is not a toy project. Every repo contains real data, real API integrations, and real architectural decisions made by someone who actually trades.

---

## What This Ecosystem Is

A suite of 4 interconnected Python services that together form a complete trading infrastructure:

- **Ingest** live trade data from a broker API
- **Store** and **encrypt** credentials and trades per user
- **Analyse** performance with a production ETL pipeline
- **Serve** metrics via a REST API
- **Visualise** everything in a Django SaaS dashboard
- **Journal** trades with AI-powered insights using RAG

Each repo is standalone, independently deployable, and has its own tests and CI/CD. Together they tell one coherent story.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        trading-platform                          │
│                     (this umbrella repo)                         │
└─────────────────────────────────────────────────────────────────┘
                               │
          ┌────────────────────┼────────────────────┐
          │                    │                    │
          ▼                    ▼                    ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│ ctrader-client  │  │trading-analytics│  │   ai-journal    │
│                 │  │                 │  │                 │
│ Python library  │  │ FastAPI service  │  │ FastAPI service  │
│ pip installable │  │ port 8001       │  │ port 8002       │
│                 │  │                 │  │                 │
│ • OAuth2        │  │ • ETL pipeline  │  │ • JWT auth      │
│ • Protobuf/TCP  │  │ • pandas/numpy  │  │ • LangChain RAG │
│ • Twisted async │  │ • Sharpe ratio  │  │ • Groq LLM      │
│ • Spot prices   │  │ • Drawdown      │  │ • pgvector      │
│ • Trade sync    │  │ • Equity curve  │  │ • Stripe        │
└────────┬────────┘  └────────┬────────┘  └─────────────────┘
         │                    │
         │ pip install -e     │ HTTP POST
         │                    │ /api/v1/metrics
         ▼                    ▼
┌─────────────────────────────────────────┐
│           trading-dashboard             │
│                                         │
│  Django 5 SaaS application  port 8000  │
│                                         │
│  • Google OAuth (django-allauth)        │
│  • Multi-tenant, Fernet encryption      │
│  • DRF REST API (7 endpoints)           │
│  • Celery + Redis (async sync)          │
│  • Django Channels (WebSockets)         │
│  • Plotly charts (equity, P&L)          │
│  • PostgreSQL                           │
│  • Docker + AWS ready                   │
└─────────────────────────────────────────┘
```

### Data Flow

```
cTrader broker API
      │
      │ Twisted/Protobuf over TCP
      ▼
ctrader-client (library)
      │
      │ imported by
      ▼
trading-dashboard
      │ saves trades to PostgreSQL
      │
      ├──► POST /api/v1/metrics ──► trading-analytics
      │         returns: win rate, Sharpe, drawdown,
      │         equity curve, monthly PnL
      │
      └──► user writes notes ──► ai-journal
                POST /api/v1/journal/
                POST /api/v1/query/ask
                returns: AI insights via RAG
```

---

## Repositories

| Repo | Role | Key skills |
|---|---|---|
| [ctrader-client](https://github.com/DeepaliCS/ctrader-client) | Async Python library for cTrader Open API | Twisted, Protobuf over TCP, OAuth2, pip package |
| [trading-analytics](https://github.com/DeepaliCS/trading-analytics) | ETL pipeline and analytics API | pandas, FastAPI, Celery, Redis, Docker |
| [trading-dashboard](https://github.com/DeepaliCS/trading-dashboard) | Django SaaS trading dashboard | Django 5, DRF, PostgreSQL, Channels, Google OAuth |
| [ai-journal](https://github.com/DeepaliCS/ai-journal) | AI-powered trade journaling | LangChain, RAG, pgvector, Groq, Stripe |

---

## Full Tech Stack

### Languages & Frameworks
- Python 3.10
- Django 5, Django REST Framework
- FastAPI, uvicorn
- LangChain, LangChain-Groq

### Databases
- PostgreSQL (primary store)
- pgvector (vector embeddings for RAG)
- Redis (Celery broker, cache)

### Async & Messaging
- Twisted (async cTrader client)
- Celery (async task queue)
- Django Channels (WebSockets)

### AI & ML
- Groq API (LLM inference — llama-3.1-8b-instant)
- sentence-transformers (all-MiniLM-L6-v2, local embeddings)
- LangChain RAG pipeline
- pgvector semantic search

### Auth & Security
- Google OAuth (django-allauth)
- JWT (python-jose)
- Fernet encryption (credentials at rest)

### Payments
- Stripe (subscriptions, webhooks, customer portal)

### Infrastructure
- Docker, docker-compose
- AWS (Lambda, ECS, RDS, ElastiCache, S3)
- GitHub Actions CI/CD

### Data & Visualisation
- pandas, numpy
- Plotly (equity curve, monthly P&L)
- pytesseract + Pillow (OCR)

### Testing
- pytest, pytest-django, pytest-asyncio
- unittest.mock
- httpx (API testing)

---

## Running Locally

### Prerequisites
- Python 3.10+
- PostgreSQL 14+ with pgvector extension
- Redis
- Conda (recommended)

### Setup

```bash
# Clone all repos
git clone https://github.com/DeepaliCS/ctrader-client
git clone https://github.com/DeepaliCS/trading-analytics
git clone https://github.com/DeepaliCS/trading-dashboard
git clone https://github.com/DeepaliCS/ai-journal

# Create conda environments
conda create -n ctrader-client python=3.10 -y
conda create -n trading-analytics python=3.10 -y
conda create -n trading-dashboard python=3.10 -y
conda create -n ai-journal python=3.10 -y

# Install ctrader-client as library in trading-dashboard
conda activate trading-dashboard
pip install -e ../ctrader-client

# Install dependencies for each repo
cd trading-analytics && pip install -r requirements.txt
cd ../trading-dashboard && pip install -r requirements.txt
cd ../ai-journal && pip install -r requirements.txt
```

### Start All Services

```bash
# Terminal 1 — trading-analytics (port 8001)
cd trading-analytics
conda activate trading-analytics
uvicorn api.main:app --host 0.0.0.0 --port 8001 --reload

# Terminal 2 — trading-dashboard (port 8000)
cd trading-dashboard
conda activate trading-dashboard
python manage.py migrate
python manage.py runserver 0.0.0.0:8000

# Terminal 3 — Celery worker
cd trading-dashboard
conda activate trading-dashboard
celery -A trading.tasks.celery_app worker --loglevel=info

# Terminal 4 — ai-journal (port 8002)
cd ai-journal
conda activate ai-journal
uvicorn app.main:app --host 0.0.0.0 --port 8002 --reload
```

### Service URLs

| Service | URL | Description |
|---|---|---|
| trading-dashboard | http://localhost:8000/dashboard/ | Main UI |
| trading-analytics | http://localhost:8001/docs | FastAPI docs |
| ai-journal | http://localhost:8002/docs | FastAPI docs |

---

## Cloud Deployment

### AWS

```
┌─────────────────────────────────────────────────────────┐
│                         AWS                             │
│                                                         │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│  │  ECS Fargate │    │  ECS Fargate │    │  ECS Fargate │ │
│  │  trading-   │    │  trading-   │    │  ai-journal │ │
│  │  dashboard  │    │  analytics  │    │             │ │
│  └──────┬──────┘    └─────────────┘    └─────────────┘ │
│         │                                               │
│  ┌──────▼──────┐    ┌─────────────┐    ┌─────────────┐ │
│  │  RDS        │    │ ElastiCache │    │  RDS        │ │
│  │  PostgreSQL │    │  Redis      │    │  PostgreSQL │ │
│  │             │    │             │    │  + pgvector │ │
│  └─────────────┘    └─────────────┘    └─────────────┘ │
│                                                         │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│  │  Secrets    │    │  ECR        │    │  Lambda     │ │
│  │  Manager    │    │  (images)   │    │  (ctrader   │ │
│  │  (API keys) │    │             │    │   sync)     │ │
│  └─────────────┘    └─────────────┘    └─────────────┘ │
└─────────────────────────────────────────────────────────┘
```

| Service | AWS Component | Notes |
|---|---|---|
| `trading-dashboard` | ECS Fargate + ALB | Auto-scaling, HTTPS |
| `trading-analytics` | ECS Fargate | Stateless, scales independently |
| `ai-journal` | ECS Fargate | Groq API key via Secrets Manager |
| `ctrader-client` | Lambda (scheduled) | Sync trades on a cron schedule |
| PostgreSQL | RDS PostgreSQL 15 | Multi-AZ for production |
| pgvector | RDS PostgreSQL + pgvector extension | Supported on RDS |
| Redis | ElastiCache | Celery broker |
| API keys | Secrets Manager | Never in env files |
| Container images | ECR | Private registry |
| CI/CD | GitHub Actions → ECR → ECS | Rolling deployments |

### Azure

| Service | Azure Component | Notes |
|---|---|---|
| `trading-dashboard` | Azure Container Apps | Serverless containers |
| `trading-analytics` | Azure Container Apps | Independent scaling |
| `ai-journal` | Azure Container Apps | Key Vault for secrets |
| `ctrader-client` | Azure Functions (Timer trigger) | Scheduled sync |
| PostgreSQL | Azure Database for PostgreSQL | pgvector supported |
| Redis | Azure Cache for Redis | Celery broker |
| API keys | Azure Key Vault | Managed identity |
| Container images | Azure Container Registry | Private registry |
| CI/CD | GitHub Actions → ACR → ACA | Rolling deployments |

### Docker Compose (Production-ready)

Each repo ships with a `docker-compose.yml`. To run the full stack:

```bash
# trading-analytics
cd trading-analytics && docker-compose up -d

# trading-dashboard
cd trading-dashboard && docker-compose up -d

# ai-journal
cd ai-journal && docker-compose up -d
```

---

## Tests

| Repo | Tests | Coverage |
|---|---|---|
| ctrader-client | 16 tests | Models, auth, streaming |
| trading-analytics | 49 tests | Pipeline, metrics, API |
| trading-dashboard | 37 tests | Models, API, auth |
| ai-journal | 27 tests | Auth, journal, RAG, embeddings |
| **Total** | **129 tests** | All passing ✓ |

---

## About the Author

Senior Python developer (8 years, UK) specialising in Django, FastAPI, AWS and trading systems. Currently based in Dubai.

Active discretionary trader — XAUUSD on cTrader:
- **+174%** verified return
- **75.8%** win rate
- **3,045** trades

This platform is built on real live account data. The domain expertise behind the architecture is not theoretical.

**Stack:** Python · Django · FastAPI · PostgreSQL · AWS · Docker · LangChain · RAG · Celery · Redis · Stripe

[GitHub](https://github.com/DeepaliCS)
