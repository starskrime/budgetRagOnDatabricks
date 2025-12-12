# 🧠 Hybrid RAG System Design Advisor

> A serverless, cost-efficient Retrieval Augmented Generation (RAG) pipeline built on Databricks Free Edition using LangChain, FAISS, and Anthropic Claude 4.5.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Databricks](https://img.shields.io/badge/Platform-Databricks-orange)
![LangChain](https://img.shields.io/badge/Framework-LangChain%20v0.3-green)
![Anthropic](https://img.shields.io/badge/AI-Claude%204.5-purple)

## 📖 Overview

This project demonstrates how to build a production-grade AI knowledge assistant without expensive GPU compute.

Designed as a **System Design Advisor**, this tool ingests complex technical documentation (PDFs), indexes them locally, and uses state-of-the-art LLMs to synthesize answers about architectural trade-offs, consistency models, and distributed systems.

**Key Differentiator:** This uses a **Hybrid Architecture** that decouples memory from reasoning to optimize costs.

## 🏗 Architecture

The system operates entirely on a standard CPU cluster (Databricks Free/Community Edition) by leveraging local open-source embeddings while offloading complex reasoning to an external API.

| Component | Technology | Role | Location |
| :--- | :--- | :--- | :--- |
| **Orchestration** | **LangChain (LCEL)** | Manages data flow & prompt engineering | Local (CPU) |
| **Embeddings** | **HuggingFace** (`all-MiniLM-L6-v2`) | Vectorizes text for semantic search | Local (CPU) |
| **Vector Store** | **FAISS** | Stores & retrieves relevant context chunks | Local (RAM) |
| **Reasoning** | **Anthropic Claude 4.5** | Synthesizes context into answers | Remote (API) |

## 🚀 Features

* **Zero GPU Cost:** Runs on standard CPU instances.
* **Modern Syntax:** Implemented using **LangChain Expression Language (LCEL)** to replace deprecated chain methods.
* **Model Agnostic:** Modular design allows swapping LLMs (OpenAI/Anthropic) or Embeddings easily.
* **Secure:** Uses `getpass` for secure runtime API key handling.

## 🛠️ Prerequisites

* **Databricks Account** (Community Edition or Free Tier).
* **Anthropic API Key** (for Claude 4.5 access).
* A PDF document for knowledge base ingestion (e.g., *ByteByteGo System Design*).

## 💻 Installation & Usage

### 1. Library Setup
Run the following in the first cell of your Databricks Notebook:
```python
%pip install langchain langchain-community langchain-anthropic faiss-cpu pypdf tiktoken sentence-transformers
dbutils.library.restartPython()