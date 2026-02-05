# Medical FAQ System with Google GenAI

This repository contains a Retrieval-Augmented Generation (RAG) based **Medical FAQ System** that provides empathetic, context-aware health information. The system uses semantic search to retrieve relevant medical conditions from a local knowledge base and leverages Google's Gemini 2.5 Flash model to generate natural, conversational responses.

---

## 🚀 Features

* **Semantic Search Engine**: Uses `sentence-transformers` and `FAISS` for high-performance vector retrieval based on user symptoms and queries.
* **Google Gemini Integration**: Powered by the `gemini-2.5-flash` model for intelligent, empathetic, and professional health dialogue.
* **Token-Efficient Data Handling**: Implements a custom `@dataclass` for medical entries with built-in compression logic to reduce data size by 50-60%.
* **Comprehensive Knowledge Base**: Pre-loaded with 15 detailed conditions across categories like Respiratory, Cardiovascular, Mental Health, and more.
* **Interactive CLI Chat**: Features a full-featured chat interface with command support for viewing system statistics, conversation history, and clearing logs.

---

## 🛠️ Tech Stack

* **LLM Model**: Google Gemini 2.5 Flash.
* **Embedding Model**: `all-MiniLM-L6-v2`.
* **Vector Database**: FAISS (Facebook AI Similarity Search).
* **Programming Language**: Python.
* **Core Libraries**: `google-genai`, `sentence-transformers`, `faiss-cpu`, `pandas`, `numpy`.

---

## 📊 Knowledge Base Overview

The system includes a diverse dataset of medical conditions, tracking the following attributes for each:

* **Condition & Category**: e.g., Hypertension (Cardiovascular), Migraine (Neurological).
* **Symptom Tracking**: Detailed lists of primary and secondary symptoms.
* **Severity Levels**: Classified as mild or moderate.
* **Clinical Advice**: Includes treatments, prevention strategies, and "when to see a doctor" triggers.

---

## 🚦 Getting Started

### 1. Installation

Install the required packages using pip:

```bash
pip install -q google-genai sentence-transformers faiss-cpu pandas numpy

```

### 2. Configuration

You will need a Google Gemini API key. The system securely prompts for this key at runtime:

1. Obtain your key from [Google AI Studio](https://aistudio.google.com/app/apikey).
2. Run the notebook/script and enter the key when prompted.

### 3. Usage

Run the interactive chat interface to ask questions about symptoms:

* **Ask a question**: Describe symptoms like "I have a high fever and body aches."
* **`stats`**: View the number of conditions and categories in the database.
* **`history`**: Review previous interactions.
* **`exit`**: End the session.

---

## ⚠️ Disclaimer

**This system is for informational purposes only.** It is not a substitute for professional medical advice, diagnosis, or treatment. The system is designed to provide information based on its internal database and always recommends consulting a healthcare professional for definitive diagnosis.

---