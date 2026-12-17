# Hi, I'm Kshitij Bobade 👋

### Associate Application Engineer (AI/ML) | AI, LLM Apps, RAG & Agentic AI | Computer Vision in Production | Python

<p>
  <a href="https://linkedin.com/in/kshitij-bobade">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="mailto:bobadekshit6@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
</p>

---

## 👨‍💻 About Me

I'm an **Associate Application Engineer (AI/ML)** in Pune with 2 years of experience building production AI systems across **Generative AI and Deep Learning**.

At **Novius Technologies**, I train and optimize deep-learning models for **AI-based railway inspection (MVIS)**: train detection, number recognition (OCR), train-type identification, and defect detection on bogie and undercarriage components.

Outside work, I build **LLM applications** with **RAG, LangChain, LangGraph, MCP, FAISS and the OpenAI API**, including a Dockerized agentic website auditor deployed on Render. I test what I build and measure whether it actually works.

I came into AI from a mechanical engineering degree, so I care about reliability, evaluation and failure modes.

### 🎯 Open To

**AI/ML Engineer · Generative AI Engineer · LLM Application Developer · Machine Learning Engineer**

---

## 🚀 Featured Projects

### 🌐 WebFix AI: Autonomous AI Website Auditor

[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Kshitij1104/WebFix_AI)

> Agentic website auditor that crawls a site and runs bounded deep analysis on selected pages (SEO, performance, interaction, structure). Dockerized and deployed on Render.

- 🔗 Discovered **1,987 URLs**, with deep analysis capped at **5 of 10 crawled pages** to control cost and latency
- 🧠 **LangGraph + MCP + RAG (FAISS) + LoRA fine-tuned Qwen + Playwright**
- ⚙️ Wrapped Playwright's sync browser layer in MCP using per-session single-worker executors, with no rewrite of the browser code
- 🧪 **10 automated test modules** covering agent decisions, MCP, RAG, model output and browser actions
- ✅ Production check: **5/5 deep-audit pages completed, 0 page-level failures**

**Stack:** Python · LangGraph · LangChain · MCP · Playwright · RAG · FAISS · Qwen · LoRA · Streamlit · Docker · Render

---

### ⚖️ LLM-as-a-Judge Audit

[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Kshitij1104/llm-judge-audit)

> Can an LLM grader be trusted? I audited one against blind human grading.

- 📊 **30 Python/SQL answer pairs**, **350 judge calls**, **2 model families**
- 🎯 Human agreement of **11/30 (Cohen's κ = 0.11)**, barely above chance
- 🔄 Swapping answer order changed **15/30 verdicts** vs **9/30** on identical re-runs, pointing to noise rather than position bias
- 🤝 Judges from different model families agreed on **23/30 pairs (κ = 0.47)**
- 📈 Model judges preferred the longer answer **72–80%** of the time vs 57% for human graders
- 🧪 Tested **3 mitigation strategies** with 95% confidence intervals; none gave a statistically significant improvement
- ⚙️ Resumable pipeline: SQLite content-hash cache, token-bucket rate limiting, backoff retries, validated JSON outputs, **10 unit tests**

**Stack:** Python · Groq API · SQLite · LLM Evaluation · Statistics

---

### ⚡ Semantic Cache for an FAQ Bot

[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Kshitij1104/Semantic-Cache-FAQ)

> A semantic cache for an English/Hinglish support bot that cuts unnecessary LLM calls without serving wrong answers.

- ⚡ Exact-match + embedding lookup with per-tenant isolation, LRU eviction, heap-based TTL, single-flight handling of concurrent misses, and LLM fallback
- 🎯 **12% hit rate with 0 false hits** on 100 labelled questions (including negation traps), evaluated on 2 embedding models
- 🛡️ Negation guard roughly halved false hits; added PII bypass and log redaction
- 📊 Benchmarked NumPy, FAISS and HNSW up to **50k entries**: about **0.5 ms vs 7–14 ms** per query
- 🧪 **73 automated tests**

**Stack:** Python · Sentence Transformers · FAISS · NumPy · pytest

---

### 🤖 AI Knowledge Assistant

[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Kshitij1104/Production_AI_Knowledge_Assistant)

> Conversational RAG app that answers from documents, queries a SQL database, and calls tools, with a router choosing the path.

- 📚 **500+ document chunks** retrieved via FAISS, with source citations
- 🧠 **5-node LangGraph workflow** routing between document Q&A, SQL retrieval and MCP tools (Calculator, Weather, SQL)
- 💬 **10+ turn** conversational memory with summarization
- 🧪 **15+ automated test modules, 85%+ code coverage**

**Stack:** Python · LangChain · LangGraph · RAG · FAISS · MCP · SQL · OpenAI API · Streamlit

---

## 💼 Professional Experience

### Associate Application Engineer (AI/ML), Novius Technologies India Pvt. Ltd.

**Feb 2025 – Present | Pune, India**

- Develop AI-based railway inspection (**MVIS**) applications for automated train identification and inspection of rolling-stock components using **deep learning and object detection**
- Train and retrain models for train detection, **number recognition (OCR)**, train-type identification, and **defect detection** on bogie and undercarriage components; annotate and maintain training datasets
- Optimize AI pipelines by analyzing **GPU utilization and memory consumption**; troubleshoot production issues
- Contribute to backend development, database integration, and deployment of AI applications

---

## 🛠️ Tech Stack

**Generative AI & LLMs:** RAG · Agentic AI · LangChain · LangGraph · MCP · OpenAI API · FAISS · Vector Databases · Embeddings · Prompt Engineering · LoRA Fine-tuning

**ML & Computer Vision:** Scikit-learn · Model Training & Retraining · Model Evaluation · Object Detection · OCR · Image Processing · Defect Detection

**Programming & Backend:** Python · SQL · MySQL · MSSQL · REST APIs · Pandas · NumPy · Git

**Tools & Deployment:** Docker · Streamlit · Render · Playwright · pytest · AWS (Cloud Foundations)

---

## 🎓 Education

**B.Tech, Mechanical Engineering**: MIT Academy of Engineering, Pune | 2022–2025 | CGPA 8.32/10

## 📜 Certifications

Oracle Agentic AI Foundations Associate · Google AI-ML Virtual Internship · AWS Academy Cloud Foundations · Alteryx Designer Core

---

## 📬 Let's Connect

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Kshitij_Bobade-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/kshitij-bobade)
[![Email](https://img.shields.io/badge/Email-bobadekshit6@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:bobadekshit6@gmail.com)

</div>
