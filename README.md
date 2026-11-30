# 🎥 YouTube Video RAG using LangChain & Gemini

A Retrieval-Augmented Generation (RAG) application that allows users to ask questions and get answers based on YouTube video transcripts using LangChain, Google Gemini, and FAISS.

## 📌 Project Overview

This project demonstrates how to build a RAG pipeline using a YouTube video's transcript as the knowledge source.

It extracts the video transcript, splits it into smaller chunks, generates embeddings, and stores them in a FAISS vector database. When a user asks a question, the system retrieves relevant transcript chunks and uses Google Gemini to generate a context-based answer.

## ⚙️ Technologies Used

- **Python** – Core programming language
- **LangChain** – Building the RAG pipeline
- **Google Gemini** – LLM for answer generation
- **Gemini Embeddings** – Text embedding generation (`gemini-embedding-001`)
- **FAISS** – Vector storage and similarity search
- **YouTube Transcript API** – Extracting video transcripts
- **RecursiveCharacterTextSplitter** – Splitting text into chunks
- **Google Colab** – Development environment

## 🔄 RAG Pipeline Architecture

The project follows four main phases:

### 1. Indexing

**Step 1: Document Ingestion**
- Extracts the transcript of a YouTube video using YouTube Transcript API.

**Step 2: Text Splitting**
- Splits the transcript into smaller chunks.
- Chunk size: 500 characters
- Chunk overlap: 100 characters

**Step 3: Embedding Generation & Vector Store**
- Generates embeddings using Google's `gemini-embedding-001` model.
- Stores document embeddings in a FAISS vector database.

### 2. Retrieval

- Uses a similarity-based retriever to find relevant transcript chunks.
- Retrieves the top 4 most relevant chunks for a given question.

### 3. Augmentation

- Combines the retrieved chunks into context.
- Injects the context and user's question into a custom prompt.
- Instructs the LLM to answer only using the provided transcript context.

### 4. Generation

- Uses Google Gemini (`gemini-3.1-flash-lite`) to generate answers based on the retrieved context.
- Returns the final response to the user.

## 🔗 Building the RAG Chain

The pipeline is also implemented using LangChain Runnables:

- `RunnableParallel` – Processes context retrieval and question input in parallel.
- `RunnableLambda` – Formats retrieved documents into context.
- `RunnablePassthrough` – Passes the original question forward.
- `StrOutputParser` – Converts the LLM response into a string.

The complete pipeline is connected using LangChain's LCEL (LangChain Expression Language).

## 💡 Example Questions

- How are AI, ML, and Deep Learning related to each other?
- Can you summarize the video?
- What are the key concepts discussed in the video?

## 🚀 Getting Started

### 1. Clone the Repository

```bash
https://github.com/JiyaSheikh06/langchain-youtube-rag.git
cd youtube-video-rag
```

### 2. Install Dependencies

```bash
pip install youtube-transcript-api langchain-community langchain-google-genai langchain-text-splitters faiss-cpu tiktoken python-dotenv
```

### 3. Configure Google Gemini API Key

In Google Colab, add your Gemini API key to Colab Secrets with the name:

`GEMINI_API_KEY`

Then access it using:

```python
from google.colab import userdata
import os

os.environ["GOOGLE_API_KEY"] = userdata.get("GEMINI_API_KEY")
```

### 4. Run the Notebook

Open `youtube_video_rag.ipynb` in Google Colab and execute the cells sequentially.

## 🎯 Key Learnings

- Understanding the complete RAG architecture.
- Working with YouTube transcript extraction.
- Implementing text chunking and embeddings.
- Using FAISS for vector similarity search.
- Building retrieval-based question-answering systems.
- Creating end-to-end chains using LangChain LCEL and Runnables.

## 🔮 Future Improvements

- Support multiple YouTube videos.
- Add conversational memory for follow-up questions.
- Build an interactive Streamlit interface.
- Add source references to generated answers.
- Improve retrieval using advanced retrievers.

## 👩‍💻 Author

**Javairiya Naeem**

[GitHub](https://github.com/JiyaSheikh06) 

---

⭐ If you find this project useful, consider giving it a star!
