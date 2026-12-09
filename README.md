<h1 align="center">Hi, I'm Hamza Al-Radaideh 👋</h1>

<h3 align="center">AI & Backend Engineer · Amman, Jordan</h3>

<p align="center">
  I build and ship production systems end to end: multi-agent LLM pipelines, RAG and OCR,
  domain-driven microservices and payment integrations, and the GPU inference and cloud infrastructure behind them.
</p>

<p align="center">
  <a href="https://hamzaradaideh.com">Portfolio</a> •
  <a href="https://linkedin.com/in/hamza-radaideh">LinkedIn</a> •
  <a href="mailto:hjradaideh10@gmail.com">Email</a> •
  <a href="https://hamzaradaideh.com/cv">CV</a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=HamzaRadaideh&label=Profile%20views&color=0e75b6&style=flat" alt="Profile views" />
</p>

---

## About me

- 💼 **Backend Developer at Fekra AI** (Fekra for Artificial Intelligence), since September 2026
- 🤖 Before that, **AI Engineer at Arizona Intelligent Solutions**: multi-agent LLM pipelines, OCR, RAG and self-hosted models on GPUs
- 🧠 Building **[Nestor](https://app.hamzaradaideh.com)**, a multilingual retrieval-augmented AI assistant, end to end
- ⚙️ Hands-on with **FastAPI**, **Django**, **ASP.NET Core**, **Docker**, **vLLM** and **CI/CD**
- 🎓 B.Sc. in Computer Science, **Jordan University of Science and Technology**
- 🏆 **Top 10% in IEEEXtreme 17.0**
- 📫 [hjradaideh10@gmail.com](mailto:hjradaideh10@gmail.com)

---

## Experience

### Backend Developer · Fekra for Artificial Intelligence (Fekra AI)
**September 2026 – present · Amman, Jordan · Full-time, on-site**

- Refactored a large monolithic codebase into simpler, domain-driven microservices
- Integrated card payments, with 3-D Secure flows and billing
- Enhanced the OCR behind the company's AI document workflows
- Optimized services and handled code review, much of the DevOps, and on-call support in production

### Arizona Intelligent Solutions
**December 2024 – September 2026 · Amman, Jordan** · [experience certificate](https://hamzaradaideh.com/cert/arizona-experience.pdf)

**AI Engineer** · full-time, hybrid · June 2025 – September 2026
- Designed and deployed multi-agent LLM pipelines (LangGraph, LangChain, FastAPI) that classify, extract and validate information from documents, and handled code review for the team
- Built the OCR and data pipelines that turn scanned documents into structured data for the agents
- Built a RAG pipeline with embeddings and vector search, traced end to end with LangFuse
- Ran the MLOps: self-hosted LLMs and embedding models with vLLM on GPUs, in Docker
- Handled DevOps and on-call for the platform, from containerized deployments to keeping services running

**Software Engineer** · full-time, remote · January 2025 – June 2025
- Built full-stack features for a digital platform, with ASP.NET Core APIs and a web frontend
- Wrote layered, clean-code services that later phases built on

**Software Engineer intern** · remote · December 2024 – January 2025
- Learned Clean Code and Clean Architecture, applying them to ASP.NET Core Web APIs with Angular frontends

### Software Developer intern · Dinarak
**July 2024 – October 2024 · Amman, Jordan · On-site**

- Built and maintained ASP.NET Core MVC web applications on SQL Server, with responsive jQuery interfaces
- Completed the company's fintech-focused training in developing ASP.NET Core web applications ([certificate](https://hamzaradaideh.com/cert/TrainingDinarak.pdf))

### Earlier training
- **Data Scientist intern, SHAI For AI** (May – August 2024): 120 hours of Python, machine learning, deep learning and data analysis ([certificate](https://hamzaradaideh.com/cert/shai.pdf))
- **Frontend Developer intern, Tuned Applications** (February – June 2024): 80 hours of Flutter mobile development ([certificate](https://hamzaradaideh.com/cert/flutter.pdf))

---

## Featured project

### Nestor · multilingual retrieval-augmented AI assistant
**Live at [app.hamzaradaideh.com](https://app.hamzaradaideh.com)** · [case study](https://hamzaradaideh.com/work/nestor)

- Threaded chat over your documents, images and earlier conversations, with streaming answers (SSE) and a tool-calling agent loop (web search, open URL, stock quotes, calculator, knowledge and source lookup)
- Three-tier retrieval (thread, user, global) on **PostgreSQL + pgvector**, merged with weighted Reciprocal Rank Fusion; a background job summarizes inactive threads and promotes their knowledge
- **Voyage AI** multimodal embeddings; Qwen models on **Groq** with **NVIDIA NIM** as a second provider, each behind a circuit breaker
- Layered **FastAPI** backend (80 endpoints, 43 migrations) with email OTP, Google and GitHub OAuth 2.0, two-factor auth, hashed tokens and Cloudflare Turnstile; usage and cost analytics
- **Next.js** frontend on Cloudflare (English and Arabic); backend in Docker behind Caddy on Oracle Cloud ARM, deployed by GitHub Actions

---

## Tech stack

**AI / LLM:** OpenAI, Claude, Gemini, Llama, Qwen · LangGraph, LangChain, CrewAI, MCP · RAG, Voyage AI · Hugging Face Transformers, vLLM, Ollama, Groq, NVIDIA NIM, OpenRouter · n8n

**ML, vision & data:** PyTorch, scikit-learn, OpenCV, YOLO, Tesseract, PaddleOCR, Pandas, NumPy

**Backend:** Python, FastAPI, Django, SQLAlchemy, Alembic · C#, ASP.NET Core, Entity Framework · Node.js, Express · REST APIs, microservices, domain-driven design

**Data & messaging:** PostgreSQL (pgvector), SQL Server, MongoDB, Redis, Qdrant, Elasticsearch · Celery, Kafka, WebSockets, SSE

**Frontend & mobile:** TypeScript, Next.js, React, Angular, Tailwind CSS, Flutter

**Cloud & DevOps:** Docker, Kubernetes, Terraform, Linux, Nginx, Caddy, GitHub Actions · Cloudflare, Oracle Cloud, Huawei Cloud, Paperspace · Prometheus, Grafana, Loki

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)

---

## Education & recognition

- **B.Sc. in Computer Science**, Jordan University of Science and Technology (2020 – 2024)
- **IEEEXtreme 17.0, Top 10%** (IEEE, 2023) · [certificate](https://hamzaradaideh.com/cert/IEEE_Extreme.pdf)
- **Modern Web Development with TypeScript & React**, Al-Balqa' Applied University, 16-hour workshop (2023) · [certificate](https://hamzaradaideh.com/cert/react.pdf)

---

## GitHub activity

<div align="center">
  <img width="95%" src="https://github-readme-activity-graph.vercel.app/graph?username=HamzaRadaideh&theme=tokyo-night&hide_border=true&custom_title=Contribution%20Activity" alt="GitHub contribution activity graph" />
</div>
