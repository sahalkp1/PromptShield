# 🛡️ PromptShield

**Real-Time Guardrail and Detection Firewall for Prompt-Injection Attacks on Tool-Using LLM Agents**

![Status](https://img.shields.io/badge/status-in%20development-orange)
![Phase](https://img.shields.io/badge/phase-1%20(setup%20%26%20planning)-blue)
![Python](https://img.shields.io/badge/python-3.11-3776AB?logo=python&logoColor=white)
![Node](https://img.shields.io/badge/node-LTS-339933?logo=nodedotjs&logoColor=white)
![License](https://img.shields.io/badge/license-TBD-lightgrey)

> ⚠️ **Work in progress.** This project is under active development. Structure, APIs, and documentation will change as we move through each phase.

---

## 📖 Overview

AI agents that use tools (web browsing, file reading, email, APIs) often process **untrusted content**. Attackers can hide instructions inside that content to hijack the agent. This is called **prompt injection**.

**PromptShield** is a security layer that sits between untrusted content and the AI agent. It inspects incoming content, scores the risk, and decides whether the agent should be allowed to see or act on it.

### Key idea: hybrid detection

| Layer | Technique | Purpose |
| --- | --- | --- |
| Rule-based | Pattern and heuristic matching | Fast detection of known attack signatures |
| Machine learning | TF-IDF + Logistic Regression | Generalizes to variations rules may miss |
| Decision engine | Combined risk score | Produces a final verdict for the agent |

---

## 🏗️ Architecture (draft)

> Final architecture and API contracts will be agreed in **Phase 1, Session 3**.

```
Untrusted content (web page, file, email, tool output)
              │
              ▼
     ┌─────────────────┐
     │   PromptShield  │
     │                 │
     │  Rule-based     │
     │  detection      │
     │       +         │
     │  ML classifier  │
     │       │         │
     │       ▼         │
     │ Decision engine │──► Risk score + verdict
     └─────────────────┘
              │
              ▼
        LLM Agent (Ollama)  ◄──► Tools
              │
              ▼
      React dashboard (monitoring)
```

---

## 🧰 Tech Stack

| Area | Technology |
| --- | --- |
| ML classifier | Python, scikit-learn (TF-IDF + Logistic Regression), pandas, NumPy |
| Backend API | FastAPI, Uvicorn, Pydantic |
| Demo agent LLM | Ollama (`qwen2.5:1.5b`, lightweight local model) |
| Frontend | React + Vite |
| NLP resources | Hugging Face (`transformers`, `datasets`) |
| DevOps | Git, GitHub, Docker |

---

## 📁 Project Structure

```
PromptShield/
├── backend/      # FastAPI service + decision engine
├── ml/           # TF-IDF + Logistic Regression classifier
├── agent/        # LLM agent + tool integration
├── frontend/     # React dashboard
├── datasets/     # Training and evaluation data
├── tests/        # Automated tests
├── docs/         # Documentation, architecture, API specs
├── docker/       # Docker configuration
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 🚦 Project Status

### Phase 1: Setup and Planning

- [x] Project idea and research
- [x] Technology stack selected
- [ ] Session 2: Environment and repository setup *(in progress)*
- [ ] Session 3: Architecture finalization and API specification

### Upcoming phases

- [ ] Rule-based detection module
- [ ] Dataset collection and preparation
- [ ] ML classifier training and evaluation
- [ ] Decision engine and risk scoring
- [ ] Backend API
- [ ] Demo agent with tool use
- [ ] Dashboard
- [ ] Testing and attack simulations
- [ ] Final documentation and demo

---

## 🚀 Getting Started

### Prerequisites

- Windows 11 (other platforms are untested)
- [Git](https://git-scm.com/downloads/win)
- [Python 3.11](https://www.python.org/downloads/release/python-3119/)
- [Node.js LTS](https://nodejs.org/en/download)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (optional during early development)
- [Ollama](https://ollama.com/download/windows) (for the demo agent)

> 💡 **8 GB RAM note:** Use one small local model at a time and avoid running Docker, Ollama, and multiple dev servers together.

### 1. Clone the repository

```powershell
git clone https://github.com/<your-org-or-username>/PromptShield.git
cd PromptShield
```

### 2. Set up the Python environment

```powershell
python -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 3. Set up the frontend

```powershell
cd frontend
npm install
npm run dev
```

The dashboard runs at `http://localhost:5173`.

### 4. Set up the local LLM

```powershell
ollama run qwen2.5:1.5b
```

Ollama's API is available at `http://localhost:11434`.

> Backend run instructions will be added once the API is implemented.

---

## 🤝 Team Workflow

We use **feature branches** and **Pull Requests**. Please don't push directly to `main`.

| Module | Branch |
| --- | --- |
| ML classifier | `ml-development` |
| Backend and decision engine | `backend-development` |
| Agent and LLM integration | `agent-development` |
| Frontend dashboard | `frontend-development` |

```powershell
git checkout -b <your-branch>
git pull origin main
# ... make changes ...
git add .
git commit -m "Short, clear description of the change"
git push origin <your-branch>
```

Then open a Pull Request into `main` on GitHub.

### Rules

- 🔐 Never commit API keys, passwords, or `.env` files.
- 📦 Never commit virtual environments, `node_modules`, or large model files.
- 🔄 Pull the latest `main` before starting work.

---

## 👥 Team

| Role | Name | Responsibility |
| --- | --- | --- |
| Team Lead | _TBD_ | Repository, coordination |
| M1 | _TBD_ | ML classifier |
| M2 | _TBD_ | Backend and decision engine |
| M3 | _TBD_ | Agent and Ollama integration |
| M4 | _TBD_ | Frontend dashboard |

---

## 🗺️ Documentation

Project documents will live in [`/docs`](./docs):

- Architecture overview *(coming in Session 3)*
- API specification *(coming in Session 3)*
- Threat model *(planned)*
- Dataset notes *(planned)*

---

## 📄 License

To be decided.

---

<p align="center"><i>PromptShield is a college project. Built to make tool-using AI agents safer.</i></p>
