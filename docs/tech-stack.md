# Technology Stack Decision

| Area                  | Choice                                      | Reason                            |
| :-------------------- | :------------------------------------------ | :-------------------------------- |
| Language (ML/backend) | Python 3.11                                 | Stable, supports all ML libraries |
| ML classifier         | TF-IDF + Logistic Regression (scikit-learn) | Lightweight, fast, explainable    |
| Backend               | FastAPI + Uvicorn                           | Simple, fast, automatic API docs  |
| Frontend              | React + Vite                                | Quick dashboard development       |
| Demo agent LLM        | Ollama (qwen2.5:1.5b)                       | Free, offline, suits 8 GB RAM     |
| Containers            | Docker                                      | Same environment on every laptop  |
| Version control       | Git + GitHub                                | Team collaboration                |

## Decision: Ollama vs paid API

We chose Ollama because the project is a college project, cost must stay near zero, and repeated testing is free. Agent code will stay independent of Ollama so a cloud API can be swapped in later.
