# 🤖 RAG-Powered Document Q&A System

![GitHub Repo stars](https://img.shields.io/github/stars/akshatkumar436/RAG-Powered-Document-Q-A-System?style=social)
![GitHub forks](https://img.shields.io/github/forks/akshatkumar436/RAG-Powered-Document-Q-A-System?style=social)
![License](https://img.shields.io/github/license/akshatkumar436/RAG-Powered-Document-Q-A-System)
![Python](https://img.shields.io/badge/Python-3.8+-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-App-red)

---

## 🚀 Overview

A **Retrieval-Augmented Generation (RAG) chatbot** that allows users to upload PDF documents and ask intelligent questions based on their content.

This system uses:
- 🧠 Cohere (Embeddings + LLM)
- 🔍 Pinecone (Vector Database)
- 🖥️ Streamlit (UI)

---

## 🧠 How It Works (Architecture)

```mermaid
graph TD
A[User Uploads PDF] --> B[Text Extraction]
B --> C[Chunking]
C --> D[Embeddings via Cohere]
D --> E[Store in Pinecone]

F[User Query] --> G[Convert to Embedding]
G --> H[Similarity Search in Pinecone]
H --> I[Relevant Chunks Retrieved]
I --> J[LLM (Cohere)]
J --> K[Final Answer to User]
````

---

## ✨ Features

* 📄 PDF text extraction & chunking
* 🧠 Semantic search using embeddings
* ⚡ Fast retrieval via Pinecone
* 💬 Context-aware AI answers
* 🖥️ Clean Streamlit interface

---

## 📸 Demo Screenshots

### 🔹 Upload Interface

![Upload UI](https://via.placeholder.com/800x400?text=Upload+PDF+UI)

### 🔹 Question Answering

![QA UI](https://via.placeholder.com/800x400?text=Question+Answering+UI)

---

## 🛠️ Tech Stack

* Python
* Streamlit
* Cohere API
* Pinecone

---

## 📦 Installation & Setup

### 1️⃣ Clone Repository

```bash
git clone https://github.com/akshatkumar436/RAG-Powered-Document-Q-A-System
cd RAG-Powered-Document-Q-A-System
```

---

### 2️⃣ Create Virtual Environment

```bash
python -m venv venv
```

Activate:

```bash
# Windows
venv\Scripts\activate

# Mac/Linux
source venv/bin/activate
```

---

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 4️⃣ Add API Keys 🔑

* Cohere → [https://cohere.com](https://cohere.com)
* Pinecone → [https://www.pinecone.io](https://www.pinecone.io)

Enter keys in Streamlit UI.

---

### 5️⃣ Run the App

```bash
cd src
streamlit run app.py
```

---

### 6️⃣ Open in Browser 🌐

[http://localhost:8501](http://localhost:8501)

---

## 🧑‍💻 Usage

1. Upload your PDF
2. Ask a question
3. Get accurate AI-generated answers

---

## 📁 Project Structure

```bash
.
├── src/
│   ├── app.py
│   ├── vectorstore.py
│   ├── chatbot.py
│
├── requirements.txt
├── README.md
└── LICENSE
```

---

## 🚧 Future Improvements

* 🌍 Multi-language support
* 📚 Multi-document support
* ☁️ Cloud deployment
* 💾 Chat history export
* 🔄 Multiple vector DB support

---

## 🤝 Contributing

```bash
git checkout -b feature-name
git commit -m "Added new feature"
git push origin feature-name
```

---

## 📜 License

Apache License

---

## ⭐ Show Your Support

