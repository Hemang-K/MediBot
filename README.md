# 🩺 MediBot — AI-Powered Medical Chatbot

An intelligent **AI-powered Medical Chatbot** built using **Large Language Models (LLMs)** and **Retrieval-Augmented Generation (RAG)** to provide accurate, context-aware, and trustworthy responses based on verified medical documents.

By combining **semantic search**, **vector databases**, and **modern LLM orchestration frameworks**, MediBot minimizes hallucinations and generates reliable, source-grounded healthcare answers.

---

## 🚀 Features

* 📚 PDF-based medical knowledge ingestion
* 🔍 Semantic search using vector embeddings
* 🧠 Retrieval-Augmented Generation (RAG)
* 🤖 LLM-powered medical question answering
* 📄 Source-aware and context-grounded responses
* 💬 Interactive Streamlit chat interface
* ⚡ Fast document retrieval with FAISS/ChromaDB
* 🔒 Secure API key management using `.env`
* 🧩 Modular and scalable architecture

---

## 🏗️ System Architecture

```text
Medical PDFs
      │
      ▼
Text Extraction
      │
      ▼
Document Chunking
      │
      ▼
Embedding Generation
      │
      ▼
Vector Database (FAISS/Chroma)
      │
      ▼
Semantic Retrieval
      │
      ▼
LLM + Prompt Template
      │
      ▼
Medical Answer Generation
      │
      ▼
Streamlit Chat Interface
```

---

## 🛠️ Tech Stack

| Technology            | Purpose                         |
| --------------------- | ------------------------------- |
| Python                | Core Programming Language       |
| LangChain             | LLM Orchestration               |
| Hugging Face          | Embeddings & Models             |
| Mistral 7B            | Open-Source LLM                 |
| Sentence Transformers | Text Embeddings                 |
| FAISS / ChromaDB      | Vector Database                 |
| Streamlit             | Frontend Interface              |
| PyPDF                 | PDF Processing                  |
| python-dotenv         | Environment Variable Management |

---

## 📂 Project Structure

```text
MediBot/
│
├── data/                  # Medical PDFs
├── vectorstore/           # Stored vector embeddings
├── src/
│   ├── helper.py
│   ├── prompt.py
│   ├── retriever.py
│   ├── embeddings.py
│   └── chains.py
│
├── app.py                 # Streamlit frontend
├── store_index.py         # Vector database creation
├── requirements.txt
├── .env
└── README.md
```

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Hemang-K/MediBot.git
cd MediBot
```

### 2. Create a Virtual Environment

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 Environment Variables

Create a `.env` file in the project root:

```env
HUGGINGFACEHUB_API_TOKEN=your_huggingface_api_key
```

---

## 📚 Add Medical Documents

Place your medical PDF files inside:

```text
data/
```

Example:

```text
data/Gale-Encyclopedia-of-Medicine.pdf
```

---

## 🧠 Build the Vector Database

Run:

```bash
python store_index.py
```

This process:

* Extracts text from PDFs
* Splits documents into chunks
* Generates embeddings
* Stores vectors in FAISS/ChromaDB

---

## ▶️ Run the Application

```bash
streamlit run app.py
```

---

## 💬 Example Queries

* What are the symptoms of diabetes?
* How is lung cancer treated?
* What causes high blood pressure?
* Explain the symptoms of malaria.
* What are the side effects of hypertension medication?

---

## 🧩 How Retrieval-Augmented Generation (RAG) Works

### Step 1: User Query

```
"What are the symptoms of cancer?"
```

### Step 2: Embedding Generation

The query is converted into vector embeddings.

### Step 3: Semantic Retrieval

The most relevant document chunks are retrieved from the vector database.

### Step 4: Prompt Construction

Retrieved context and user query are combined into a prompt.

### Step 5: LLM Response

The language model generates a context-aware response based only on the retrieved medical documents.

---

## 🔍 Why RAG?

| Traditional LLM   | RAG-Based Chatbot          |
| ----------------- | -------------------------- |
| May hallucinate   | Context-grounded           |
| Static knowledge  | Dynamic document retrieval |
| No source context | Uses retrieved documents   |
| Less reliable     | More trustworthy           |

---

## 📈 Future Improvements

* 🔐 User Authentication
* 📤 Custom PDF Upload
* 🧠 Conversational Memory
* 🌍 Multi-language Support
* 🖼️ Multi-modal RAG
* ☁️ Cloud Deployment
* 🧪 Unit & Integration Testing
* 🔍 Hybrid Search & Re-ranking
* 🤖 Agentic AI Workflow Integration

---

## 🧪 Advanced Concepts Used

* Retrieval-Augmented Generation (RAG)
* Semantic Search
* Vector Embeddings
* Intelligent Document Chunking
* Prompt Engineering
* Similarity Search
* Vector Databases
* LLM Orchestration
* Source Traceability
* Hallucination Reduction

---

## 📊 Workflow Diagram

```text
┌────────────────────┐
│   Medical PDFs     │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│   Text Chunking    │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│ Embedding Model    │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│ Vector Database    │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│ Semantic Retriever │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│   Mistral 7B LLM   │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│   Streamlit UI     │
└────────────────────┘
```

---

## 📸 Sample Interaction

**👤 User:**

> What are the symptoms of diabetes?

**🤖 MediBot:**

> Common symptoms include increased thirst, frequent urination, fatigue, blurred vision, unexplained weight loss, and slow wound healing.

**📄 Source:**

> Retrieved from indexed medical documentation.

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to your branch
5. Open a Pull Request

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Hemang K**

AI/ML Enthusiast • Generative AI Developer • Python Developer

---

## ⭐ Support

If you found this project helpful:

* ⭐ Star the repository
* 🍴 Fork the project
* 🧠 Share it with others
* 💡 Contribute improvements

---

## 📌 Keywords

AI • Medical Chatbot • RAG • LLM • LangChain • FAISS • ChromaDB • Streamlit • Hugging Face • Mistral 7B • Vector Database • Semantic Search • Prompt Engineering • Healthcare AI • Generative AI
