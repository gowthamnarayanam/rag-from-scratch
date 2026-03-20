# 🔍 RAG From Scratch — Beginner Project

A beginner-friendly implementation of **Retrieval-Augmented Generation (RAG)** built from scratch using free, open-source tools. No API key required!

## 🧠 What is RAG?

RAG = **Retrieval-Augmented Generation**

Instead of relying only on what an LLM was trained on, RAG lets the model look up relevant information first, then generate a more accurate answer.

```
User Question → Embed → Search Vector Store → Retrieve Docs → LLM → Answer
```

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| `sentence-transformers` | Convert text into vector embeddings |
| `FAISS` | Store and search embeddings efficiently |
| `transformers` (flan-t5-base) | Free local LLM to generate answers |
| `numpy` | Numerical operations |

## 🚀 How to Run

### Option 1: Google Colab (Recommended for beginners)
1. Upload `RAG_From_Scratch_Beginner.ipynb` to [Google Colab](https://colab.research.google.com)
2. Run each cell from top to bottom
3. No setup needed — Colab handles everything!

### Option 2: Local Setup
```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/rag-from-scratch.git
cd rag-from-scratch

# Install dependencies
pip install sentence-transformers faiss-cpu transformers torch numpy

# Launch Jupyter
jupyter notebook RAG_From_Scratch_Beginner.ipynb
```

## 📓 Notebook Structure

| Step | Description |
|---|---|
| 1 | Install required libraries |
| 2 | Import libraries |
| 3 | Create a sample knowledge base |
| 4 | Generate embeddings with `sentence-transformers` |
| 5 | Build FAISS vector index |
| 6 | Build the retrieval function |
| 7 | Load a free local LLM (`flan-t5-base`) |
| 8 | Build the full RAG pipeline |
| 9 | Ask questions and see results |
| 10 | Try your own custom question |
| 11 | Add your own documents |

## 💡 Example Output

```
❓ Question: What is RAG and how does it work?
💡 Answer: RAG combines a retrieval system with a language model. 
           The retrieval step finds relevant documents, and the model 
           generates an answer based on them.
```

## 🔮 Next Steps

- Replace sample text with a real PDF
- Use OpenAI or Anthropic API for a more powerful LLM  
- Add a chat UI with Streamlit or Gradio
- Explore chunking strategies for large documents
- Try persistent vector stores like ChromaDB or Pinecone

## 📚 Key Concepts

- **Embedding**: A numerical vector representing the meaning of text
- **Vector Store**: A database optimized for similarity search
- **Retrieval**: Finding documents most relevant to a query
- **Generation**: Using an LLM to produce a human-readable answer
- **Context Window**: The text passed to the LLM along with the question
