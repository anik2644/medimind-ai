# 🧠 MediMind AI — Smart Doctor Information Retrieval System

> A modular, agentic AI system that intelligently retrieves doctor information from Bangladesh's healthcare ecosystem — combining structured REST API queries with dynamic real-time web crawling.

![Python](https://img.shields.io/badge/Python-3.13-blue?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white)
![Agentic AI](https://img.shields.io/badge/Agentic-AI-orange?logo=openai&logoColor=white)
![Web Crawling](https://img.shields.io/badge/Web-Crawling-red?logo=google-chrome&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?logo=docker&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📌 What is MediMind AI?

MediMind AI is a **hybrid intelligent retrieval system** built specifically for Bangladesh's healthcare domain. When a user queries for doctor information, the AI agent engine decides the best retrieval path:

- ✅ If data exists in the structured database → **API Service** responds instantly
- 🌐 If not found → **Web Search Service** dynamically crawls live healthcare directories

This creates a self-improving, low-latency retrieval system that always returns results.

---

## 🏗️ System Architecture

```
                        User Query
                            │
                            ▼
              ┌─────────────────────────┐
              │   medimind-agent-engine  │
              │  🧠 Agentic AI Core      │
              │  • Understands intent    │
              │  • Plans retrieval path  │
              │  • Orchestrates services │
              └────────────┬────────────┘
                           │
              ┌────────────┴────────────┐
              ▼                         ▼
  ┌─────────────────────┐   ┌────────────────────────┐
  │ medimind-api-service │   │medimind-web-search-    │
  │  🔌 REST API Backend │   │      service           │
  │  • FastAPI           │   │  🌐 Web Crawler        │
  │  • Alembic DB        │   │  • doctorbangladesh.com│
  │  • Dockerized        │   │  • sasthyaseba.com     │
  └─────────────────────┘   │  • hdclbd.com          │
              │              └────────────────────────┘
              │                          │
              └────────────┬─────────────┘
                           ▼
                  Doctor Information
                  Returned to User
```

---

## 📦 Modules

| Module | Description | Stack | Repo |
|--------|-------------|-------|------|
| 🧠 **medimind-agent-engine** | Core agentic AI engine — the main entry point. Understands user queries, plans retrieval strategy, and orchestrates API + crawler services | Python 3.13, Agentic AI | [→ View Repo](https://github.com/anik2644/medimind-agent-engine) |
| 🔌 **medimind-api-service** | REST API backend serving structured doctor data from a database. Includes DB migrations and Docker support | FastAPI, Alembic, Docker | [→ View Repo](https://github.com/anik2644/medimind-api-service) |
| 🌐 **medimind-web-search-service** | Modular web crawler targeting Bangladesh healthcare directories. Extracts, parses, and stores doctor profiles dynamically | Python, Web Scraping | [→ View Repo](https://github.com/anik2644/medimind-web-search-service) |

---

## ⚙️ How It Works

```
1. User submits a doctor query (name / specialty / location)
        │
2. medimind-agent-engine analyzes the query
        │
        ├──► Structured data available?
        │         └──► medimind-api-service returns doctor profile
        │
        └──► Not found in DB?
                  └──► medimind-web-search-service crawls:
                            • doctorbangladesh.com
                            • sasthyaseba.com
                            • hdclbd.com
                            └──► Returns live result to agent
        │
4. Agent unifies response → returned to user
```

---

## 🌐 Supported Healthcare Directories

The web search service crawls the following Bangladesh doctor directories:

| Site | Type |
|------|------|
| [doctorbangladesh.com](https://www.doctorbangladesh.com/) | Doctor profiles & specialties |
| [sasthyaseba.com](https://sasthyaseba.com/) | Healthcare services directory |
| [hdclbd.com](https://hdclbd.com/) | Hospital & doctor listings |

---

## 🚀 Quickstart

### Clone with all submodules
```bash
git clone --recurse-submodules https://github.com/anik2644/medimind-ai
cd medimind-ai
```

### Run the API Service
```bash
cd medimind-api-service
pip install -r requirements.txt
uvicorn app.main:app --reload
```

### Run the Web Search Service
```bash
cd medimind-web-search-service
pip install -r requirements.txt
python main.py
```

### Run the Agent Engine (main entry point)
```bash
cd medimind-agent-engine
pip install -r requirements/base.txt
python agent_system/main.py
```

---

## 📁 Repo Structure

```
medimind-ai/                        ← You are here (umbrella repo)
├── medimind-agent-engine/          ← Submodule: Agentic AI core
│   ├── agent_system/
│   ├── docs/
│   ├── tests/
│   └── requirements/
├── medimind-api-service/           ← Submodule: REST API backend
│   ├── app/
│   ├── alembic/
│   ├── tests/
│   └── Dockerfile
├── medimind-web-search-service/    ← Submodule: Web crawler
│   ├── crawlers/
│   ├── parsers/
│   ├── models/
│   ├── storage/
│   └── core/
└── README.md
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Python 3.13 |
| AI / Agent | Agentic AI (LLM-based orchestration) |
| API Framework | FastAPI |
| Database Migrations | Alembic |
| Web Crawling | Custom Python crawlers |
| Containerization | Docker |
| Architecture | Microservices |

---

## 👤 Author

**Anik** — [@anik2644](https://github.com/anik2644)

---

## 📄 License

This project is licensed under the MIT License.
