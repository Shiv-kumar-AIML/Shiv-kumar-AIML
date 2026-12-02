<div align="center">

<img src="assets/ai-banner.svg" alt="Shiv Kumar — AI/ML Engineer" width="100%"/>

<a href="https://github.com/Shiv-kumar-AIML">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=3200&pause=900&color=67E8F9&center=true&vCenter=true&width=720&lines=I+build+AI+that+ships+to+production.;63-tool+LLM+agents+%C2%B7+Hybrid+RAG+%C2%B7+Computer+Vision;Reliable.+Measurable.+Cost-efficient." alt="Typing animation" />
</a>

<br/>

[![Portfolio](https://img.shields.io/badge/Talk_to_my_AI_Portfolio-0D2538?style=for-the-badge&logo=googlechrome&logoColor=67E8F9)](https://shiv.techknowcrave.in/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0D2538?style=for-the-badge&logo=linkedin&logoColor=67E8F9)](https://www.linkedin.com/in/shiv-kumar-85013728a)
[![Email](https://img.shields.io/badge/Email-0D2538?style=for-the-badge&logo=gmail&logoColor=67E8F9)](mailto:shivam020930@gmail.com)

</div>

---

## 👋 Hi, I'm Shiv

**Associate AI/ML Developer @ Mind Roots.** I take AI from a notebook to a deployed product: LLM agents, retrieval pipelines, computer vision, the backend around them, and the AWS infra that keeps them running.

I care about one thing more than demos: **AI that is reliable, measurable and cheap enough to run in production.**

> 💬 **My portfolio is itself an AI agent** with tools and hybrid RAG. Don't read, just ask it about my projects → **[shiv.techknowcrave.in](https://shiv.techknowcrave.in/)**

---

## 📊 Results I've shipped

| What I built | Result |
| :--- | :--- |
| 🤖 **Dexter**, 63-tool LLM agent | **−35%** tokens (31k → 20k) · **−21%** LLM cost |
| 🎙️ Dexter voice dictation | First word in **0.9 s**, down from 5.2 s (**−83%**) |
| 🔎 **Aureus** hybrid RAG (pgvector + FTS + RRF) | **Recall@5 = 21/21** · **MRR 0.853** |
| 🔊 Aureus speech | Swapped paid OpenAI TTS for local **Kokoro** → **zero per-request speech cost** |
| 🎾 Padel analyzer (CV) | **72 hits** detected & attributed to players on a sample match |

---

## 🧱 What I've built

### 🛠️ Dexter · AI Tradesman
A business assistant that turns **text, voice or photos** into quotes and invoices.

- **63-tool agent** streaming over **SSE**, with conversation memory
- **Deterministic tool guardrails** + **confirmation gates** before any sensitive action
- Hybrid architecture: modular-monolith API with the **AI agent as a separate FastAPI microservice**

```mermaid
flowchart LR
    U[User: text / voice / photo] --> API[Modular-monolith API]
    API -->|SSE stream| AG[Dexter Agent<br/>FastAPI microservice]
    AG --> G{Guardrails +<br/>Confirmation gate}
    G --> T[63 tools]
    AG <--> LLM[OpenAI API]
    API --> DB[(PostgreSQL)]
```

### 📈 Aureus · AI Trading Academy
An **AI Mentor microservice** that answers from a knowledge base and analyzes chart screenshots.

- **Hybrid retrieval**: pgvector + full-text search, fused with **Reciprocal Rank Fusion**
- LLM **context routing**, **long-term memory**, **multimodal chart analysis**
- Staging + production on AWS via Docker Compose, Nginx, GitHub Actions

```mermaid
flowchart LR
    Q[Question] --> R[LLM context router]
    R --> V[pgvector<br/>semantic search]
    R --> F[Full-text<br/>search]
    V --> RRF[RRF fusion]
    F --> RRF
    RRF --> M[Mentor LLM<br/>+ long-term memory]
    M --> A[Answer]
```

### 🎾 Padel Game Analysis · Computer Vision POC
End-to-end match analyzer: **YOLOv8** detection of players and ball, stable **P1–P4 IDs via Hungarian matching**, hit detection from **velocity spikes**, player scoring (0–100), 6-zone court analysis, auto-generated dashboards and coverage heatmaps.

### 🚨 Accident Detection System
CNN-based classifier that flags **accident vs non-accident** CCTV frames for real-time monitoring and alerts. *(TensorFlow/Keras · OpenCV)*

---

## 🧰 Tech stack

<div align="center">

![Python](https://img.shields.io/badge/Python-0D2538?style=flat-square&logo=python&logoColor=67E8F9)
![PyTorch](https://img.shields.io/badge/PyTorch-0D2538?style=flat-square&logo=pytorch&logoColor=67E8F9)
![TensorFlow](https://img.shields.io/badge/TensorFlow-0D2538?style=flat-square&logo=tensorflow&logoColor=67E8F9)
![OpenCV](https://img.shields.io/badge/OpenCV-0D2538?style=flat-square&logo=opencv&logoColor=67E8F9)
![FastAPI](https://img.shields.io/badge/FastAPI-0D2538?style=flat-square&logo=fastapi&logoColor=67E8F9)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0D2538?style=flat-square&logo=postgresql&logoColor=67E8F9)
![Redis](https://img.shields.io/badge/Redis-0D2538?style=flat-square&logo=redis&logoColor=67E8F9)
![Docker](https://img.shields.io/badge/Docker-0D2538?style=flat-square&logo=docker&logoColor=67E8F9)
![Kubernetes](https://img.shields.io/badge/Kubernetes-0D2538?style=flat-square&logo=kubernetes&logoColor=67E8F9)
![AWS](https://img.shields.io/badge/AWS-0D2538?style=flat-square&logo=amazonwebservices&logoColor=67E8F9)
![Nginx](https://img.shields.io/badge/Nginx-0D2538?style=flat-square&logo=nginx&logoColor=67E8F9)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-0D2538?style=flat-square&logo=githubactions&logoColor=67E8F9)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-0D2538?style=flat-square&logo=huggingface&logoColor=67E8F9)
![Ollama](https://img.shields.io/badge/Ollama-0D2538?style=flat-square&logo=ollama&logoColor=67E8F9)

</div>

<details>
<summary><b>Full breakdown by domain</b></summary>
<br/>

| Domain | Technologies & concepts |
| :--- | :--- |
| **GenAI & Agents** | OpenAI Agents SDK, LangChain, LangGraph, RAG, embeddings, tool calling, local models |
| **Vision** | YOLOv8, U-Net, ByteTrack, Grounding DINO, OpenCV |
| **Speech & NLP** | STT / TTS (Kokoro), OCR, NLTK |
| **Backend & Data** | FastAPI, REST, PostgreSQL, pgvector, Redis, ChromaDB, Graph DB |
| **Cloud & DevOps** | AWS (EC2, ECR, RDS), Docker, Docker Compose, Kubernetes, Nginx, GitHub Actions |

</details>

---

## 🧭 How I build

- **Measure first.** If I can't put a number on it (tokens, latency, Recall@k, cost), I don't call it improved.
- **Guardrails over hope.** Deterministic checks and confirmation gates around every sensitive tool call.
- **Cost is a feature.** Fewer tokens, local models where they make sense, smarter routing.
- **Ship it.** Dockerized, CI/CD-deployed, running on AWS, not stuck in a notebook.

---

## 🔭 Currently exploring

`Advanced RAG architectures` · `LLM internals` · `Model fine-tuning` · `Vision-language models` · `Inference optimization`

---

<div align="center">

### 🤝 Open to AI/ML engineering roles and interesting problems

If you're building agents, RAG systems or vision products, let's talk.

**[💬 Chat with my AI portfolio](https://shiv.techknowcrave.in/)** · **[LinkedIn](https://www.linkedin.com/in/shiv-kumar-85013728a)** · **[shivam020930@gmail.com](mailto:shivam020930@gmail.com)**

<sub>📍 Haryana, India</sub>

</div>
