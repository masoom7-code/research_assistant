# AI Research Paper Intelligence System

An AI-powered research assistant that helps users discover, analyze, compare, and understand machine learning research papers using Semantic Search, Vector Databases, Large Language Models (LLMs), and Retrieval-Augmented Generation (RAG).

## Overview

Finding relevant research papers is only the first step in the research process. Researchers also need concise summaries, meaningful comparisons, important keywords, and answers to specific questions across multiple papers.

The AI Research Paper Intelligence System transforms traditional paper search into an intelligent research workflow by combining semantic retrieval with Large Language Models. Instead of simply returning similar papers, the system analyzes retrieved documents and generates human-readable insights that accelerate literature review.

Built as part of the CBSOT Summer Internship 2026.

---

## Key Features

* Semantic search using Sentence Transformers
* High-speed vector retrieval with FAISS
* AI-generated research paper summaries
* LLM-powered research assistant using Llama 3.1
* Research paper comparison
* Keyword extraction with KeyBERT
* Natural language question answering
* Retrieval-Augmented Generation (RAG) workflow
* Modular LangChain pipeline

---

## System Architecture

```text
                    User Query
                         │
                         ▼
            Sentence Transformer Encoder
                         │
                  Query Embedding
                         │
                         ▼
                FAISS Vector Database
                         │
               Top Relevant Papers
                         │
                         ▼
                LangChain Pipeline
                         │
        ┌─────────┬─────────┬─────────┐
        ▼         ▼         ▼
   Summarize   Compare   Extract Keywords
        │         │         │
        └─────────┴─────────┘
                 │
                 ▼
         Llama 3.1 (Groq API)
                 │
                 ▼
        Intelligent Research Response
```

---

## Tech Stack

| Category           | Technology                  |
| ------------------ | --------------------------- |
| Language           | Python                      |
| Framework          | LangChain                   |
| Embedding Model    | all-MiniLM-L6-v2            |
| Vector Database    | FAISS                       |
| LLM                | Groq (Llama 3.1 8B Instant) |
| NLP                | Sentence Transformers       |
| Keyword Extraction | KeyBERT                     |
| Data Processing    | Pandas, NumPy               |
| Notebook           | Jupyter Notebook            |

---

## Project Structure

```text
AI-Research-Paper-Intelligence-System/

│── Coding_Blocks_Research_Paper_Intelligence_System.ipynb
│── requirements.txt
│── dataset.md
│── README.md
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/yourusername/AI-Research-Paper-Intelligence-System.git
```

Move into the project directory

```bash
cd AI-Research-Paper-Intelligence-System
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## How to Run

### Step 1

Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 2

Open

```text
Coding_Blocks_Research_Paper_Intelligence_System.ipynb
```

### Step 3

Run every notebook cell sequentially.

The notebook automatically:

* Loads the ML-ArXiv Papers dataset
* Cleans and preprocesses research papers
* Generates sentence embeddings
* Creates a FAISS vector index
* Connects to the Groq LLM
* Initializes the LangChain workflow

### Step 4

Enter your research query.

Example:

```python
"What are the latest transformer architectures for medical image segmentation?"
```

The system will:

* Retrieve the most relevant papers
* Generate concise summaries
* Extract important keywords
* Compare related research papers
* Produce an AI-generated research response

---

## Example Research Queries

* Explain Vision Transformers
* Deep Learning for Medical Imaging
* Reinforcement Learning in Robotics
* Graph Neural Networks
* Explainable Artificial Intelligence
* Federated Learning
* AI in Healthcare
* Computer Vision for Autonomous Driving

---

## Future Improvements

* Interactive Streamlit application
* PDF upload and analysis
* Citation generation
* Research report generation (PDF/DOCX)
* Multi-agent research workflow
* Interactive dashboard
* Chat with uploaded research papers
* Cloud deployment
* Hybrid semantic and keyword search

---

## Learning Outcomes

This project demonstrates practical experience in:

* Natural Language Processing
* Semantic Search
* Vector Databases
* Retrieval-Augmented Generation (RAG)
* Large Language Models (LLMs)
* LangChain
* Prompt Engineering
* Information Retrieval
* AI-powered Research Assistance

---

## Author

**Masoom Perwez Alam**

Developed as part of the **CBSOT Summer Internship 2026**.
