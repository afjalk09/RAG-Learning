# RAG Learning Project

A beginner-friendly Retrieval-Augmented Generation (RAG) project built with LangChain. It loads the company policy PDF, splits it into chunks, creates embeddings, stores those embeddings in ChromaDB, retrieves relevant context, and sends it to a Groq-hosted chat model.

## How It Works

1. `Documents/Company-Policy.pdf` is loaded with `PyPDFLoader`.
2. The document is split into overlapping chunks.
3. Each chunk is converted into a vector with `sentence-transformers/all-mpnet-base-v2`.
4. ChromaDB stores and retrieves the vectors locally.
5. The top three matching chunks are provided as context to `openai/gpt-oss-120b` through Groq.
6. The model answers using only the retrieved policy context.

## Project Files

- `rag.ipynb` - End-to-end PDF loading, chunking, embedding, retrieval, and answer generation example.
- `chatModel.py` - Standalone Groq chat-model initialization example.
- `Documents/Company-Policy.pdf` - Source document used by the RAG notebook.
- `chroma_langchain_db/` - Persisted local ChromaDB vector store.
- `.env` - Local environment variables; not committed to Git.
- `requirements.txt` - Core Python dependencies.

## Prerequisites

- Python 3.10 or newer
- A Groq API key
- Internet access for downloading the embedding model and calling Groq

## Setup

Create and activate a virtual environment:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

Install the project dependencies:

```powershell
pip install -r requirements.txt
pip install langchain-community langchain-groq langchain-core python-dotenv ipykernel
python -m ipykernel install --user --name rag-learning
```

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
```

Do not commit `.env` or `.venv`. Both are excluded by `.gitignore`.

## Run the Project

Start Jupyter:

```powershell
jupyter notebook
```

Open `rag.ipynb` and run the cells in order. The notebook currently reads:

```text
Documents/Company-Policy.pdf
```

To use another PDF, update the `file_path` in the loading cell and rerun the notebook.

The notebook creates or updates the local vector database in:

```text
chroma_langchain_db/
```

## Standalone Chat Example

Run the Groq model initialization example from the project directory:

```powershell
python chatModel.py
```

The example loads `GROQ_API_KEY` from `.env`.

## Example Questions

- "List the types of leave offered by the company."
- "How many earned leaves are provided per year?"
- "What happens if a new employee joins in the middle of the month?"
- "Is leave allowed during the notice period?"

## Notes

- Answers are grounded in the retrieved PDF context and should not be assumed to cover documents outside the policy.
- The Hugging Face embedding model is downloaded and cached the first time it is used.
- If a Groq API key is exposed or committed, revoke it and create a replacement key.
