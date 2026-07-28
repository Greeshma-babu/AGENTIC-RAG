# AI Smart Hospital Agentic RAG Assistant

An **Agentic AI-powered Hospital Assistant** built using **Retrieval Augmented Generation (RAG), LangChain, LangGraph, FAISS, Hugging Face LLM, and Vector Embeddings**. The system intelligently answers hospital-related queries by retrieving information from hospital documents and generating accurate responses using an LLM.

---

## Project Overview

AI Smart Hospital Agentic RAG Assistant is an intelligent healthcare assistant that uses **Agentic AI and RAG architecture** to answer hospital-related questions.

The system can provide information about:

- ICU and NICU bed availability
- Hospital facilities
- Room management
- Appointment details
- Department information
- Patient services

The AI agent first decides whether the question requires document retrieval or a direct LLM response. If retrieval is required, relevant information is searched from the hospital knowledge base using FAISS vector search.

---

#  Architecture

```
                  User Question
                        |
                        ↓
              LangGraph Router Agent
                        |
              ---------------------
              |                   |
              ↓                   ↓
        Retrieve Data        Direct Answer
              |
              ↓
        FAISS Vector Database
              |
              ↓
        Hospital PDF Documents
              |
              ↓
        Context Retrieval
              |
              ↓
        Hugging Face LLM
              |
              ↓
          Final Response
```

---

# 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Programming Language |
| LangChain | LLM Application Framework |
| LangGraph | Agent Workflow Orchestration |
| FAISS | Vector Database |
| Hugging Face Transformers | LLM Model |
| Qwen2.5-0.5B-Instruct | Language Model |
| Sentence Transformers | Text Embeddings |
| PyPDFLoader | PDF Document Processing |

---

#  Project Workflow

## 1. PDF Document Loading

Hospital information is stored in a PDF document.

The PDF is loaded using LangChain PyPDFLoader.

```
PDF Document
      |
      ↓
PyPDFLoader
      |
      ↓
Extracted Text
```

---

## 2. Text Chunking

The extracted document is divided into smaller chunks for efficient retrieval.

```
Document Text
      |
      ↓
Recursive Character Text Splitter
      |
      ↓
Text Chunks
```

Chunk configuration:

```
chunk_size = 500
chunk_overlap = 100
```

---

## 3. Embedding Generation

Each text chunk is converted into numerical vectors using:

```
sentence-transformers/all-MiniLM-L6-v2
```

The embeddings capture the semantic meaning of hospital information.

---

## 4. FAISS Vector Database

The generated embeddings are stored in FAISS.

FAISS performs similarity search to find relevant hospital information.

```
Text Chunks
      |
      ↓
Embeddings
      |
      ↓
FAISS Vector Database
      |
      ↓
Relevant Documents
```

---

## 5. Agent Routing using LangGraph

The router agent decides whether retrieval is required.

Example:

User Question:

```
Are ICU beds and NICU beds available in the hospital?
```

Router Decision:

```
retrieve
```

The query is sent to FAISS for searching relevant hospital information.

---

## 6. Response Generation

The retrieved document context and user question are passed to the Hugging Face LLM.

The model generates the final response using the retrieved hospital information.

---

#  Installation

Install required dependencies:

```bash
pip install langgraph
pip install langchain
pip install langchain-community
pip install langchain-huggingface
pip install langchain-text-splitters
pip install faiss-cpu
pip install pypdf
pip install transformers
```

---

#  Running the Project

Load the hospital PDF:

```python
loader = PyPDFLoader(
"AI_Smart_Hospital_Agentic_RAG_Project_Report.pdf"
)

docs = loader.load()
```

Create embeddings:

```python
embedding_model = HuggingFaceEmbeddings(
model_name="sentence-transformers/all-MiniLM-L6-v2"
)
```

Create FAISS Vector Database:

```python
vector_db = FAISS.from_documents(
chunks,
embedding_model
)
```

Run the Agent:

```python
response = app.invoke(
{
"question":
"Are ICU beds and NICU beds available in the hospital?"
}
)

print(response)
```

---

#  Example Output

Input:

```
Are ICU beds and NICU beds available in the hospital?
```

Agent Flow:

```
Router Decision: retrieve

Searching hospital documents...

Generating response...
```

Final Response:

```
The hospital provides ICU and NICU facilities.
The availability details are retrieved from the hospital knowledge base.
```

---

#  Project Structure

```
AI-Smart-Hospital-Agentic-RAG
│
├── README.md
├── Agentic_RAG.py
├── Vector_DB - hospital_faiss_index
├── requirements.txt
└── Documents - AI_Smart_Hospital_Agentic_RAG_Project_Report.pdf
```

