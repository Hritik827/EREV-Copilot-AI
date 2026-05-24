# 🚘 EREV Copilot AI — Analytics Dashboard + Local RAG Q&A Assistant

![Python](https://img.shields.io/badge/Python-3.10-blue?style=for-the-badge&logo=python)
![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-red?style=for-the-badge&logo=streamlit)
![Ollama](https://img.shields.io/badge/Ollama-Local_LLM-black?style=for-the-badge)
![Llama](https://img.shields.io/badge/Llama_3.2-1B-purple?style=for-the-badge)
![RAG](https://img.shields.io/badge/RAG-Q%26A-green?style=for-the-badge)
![AWS](https://img.shields.io/badge/AWS-EC2-orange?style=for-the-badge&logo=amazonaws)
![Docker](https://img.shields.io/badge/Docker-Deployment-blue?style=for-the-badge&logo=docker)

---

## 📌 Project Overview

**EREV Copilot AI** is an end-to-end analytics and AI assistant system built for the study of **Extended-Range Electric Vehicles (EREVs)**.  

This project combines:

- 📊 **Interactive EREV analytics dashboard**
- 🤖 **Local RAG-based PDF Q&A assistant**
- 🧠 **Ollama + Llama 3.2-1B local LLM**
- 🔎 **SentenceTransformers embedding-based retrieval**
- ☁️ **AWS EC2 CPU-only deployment**
- 🐳 **Docker-ready deployment workflow**

The system helps analyze how different EREV battery ranges affect:

- Vehicle miles traveled  
- Electrified miles  
- Battery efficiency  
- Cost-per-mile  
- CO₂ savings  
- BEV vs EREV trade-offs  

Unlike cloud-based AI tools, this copilot runs **fully locally** without OpenAI API keys, external LLM APIs, or paid inference services.

---

## 🎯 Objective

The main goal of this project is to identify the battery range that maximizes **electrified vehicle miles per kWh** while minimizing unnecessary battery size and cost.

The analysis suggests that **smaller battery ranges, approximately 50–150 miles**, can achieve highly efficient electrification while reducing battery material usage, cost, and environmental impact.

---

## 🧠 What Makes This Project Special?

Most EV dashboards only show static charts.  
This project goes further by combining **data analytics + AI Q&A + local deployment**.

Users can:

- Explore EREV vs BEV trade-offs visually
- Ask natural language questions about uploaded research PDFs
- Run the system fully offline using a local LLM
- Deploy the complete application on AWS EC2
- Use a CPU-only architecture without expensive GPU instances

---

## 🚀 Key Features

### 📊 Analytics Dashboard

- FHWA 2023 Vehicle Miles Traveled integration
- Cost-per-mile comparison
- CO₂ savings analysis
- EREV vs BEV range trade-off visualization
- Battery size vs electrified miles comparison
- Interactive Streamlit dashboard
- Research-driven visual insights

### 🤖 Local RAG Copilot

- Ask questions from research PDFs
- Fully local retrieval augmented generation
- No OpenAI API required
- No external API keys required
- Uses local embeddings and local LLM inference
- Ollama-powered Llama 3.2-1B backend

### ☁️ Deployment Ready

- Runs locally on Windows/Linux/Mac
- Deployable on AWS EC2 `t3.large`
- CPU-only deployment
- Streamlit public hosting through EC2
- Docker-compatible structure

---

## 🛠️ Tech Stack

| Category | Tools Used |
|---|---|
| Programming Language | Python 3.10 |
| Dashboard | Streamlit |
| LLM Backend | Ollama |
| Local LLM | Llama 3.2-1B |
| Embeddings | SentenceTransformers |
| RAG | Local PDF Retrieval Pipeline |
| Data Analysis | Pandas, NumPy |
| Visualization | Plotly, Streamlit Charts |
| Deployment | AWS EC2 |
| Environment | Python venv |
| Containerization | Docker |
| Documents | PDF Knowledge Base |

---

## 🧩 System Architecture

```text
Research PDFs + EREV Data
          |
          v
PDF Text Extraction
          |
          v
SentenceTransformers Embeddings
          |
          v
Local Knowledge Base Index
          |
          v
User Question from Streamlit UI
          |
          v
Relevant Context Retrieval
          |
          v
Ollama + Llama 3.2-1B
          |
          v
Final AI Answer + Analytics Dashboard
