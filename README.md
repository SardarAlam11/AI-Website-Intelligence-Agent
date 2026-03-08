[README.md](https://github.com/user-attachments/files/25828515/README.md)
# 🌐 Website Intelligence Agent

An AI-powered agent that scrapes any public website and lets you chat with its content using a local LLM — no API key required.

## Tech Stack

| Layer | Tool |
|---|---|
| Web Scraping | BeautifulSoup + Playwright |
| Text Processing | LangChain RecursiveCharacterTextSplitter |
| Embeddings | SentenceTransformers (`all-MiniLM-L6-v2`) |
| Vector Store | FAISS |
| LLM | Ollama (Llama 3, Mistral, etc.) |
| Interface | Streamlit |

---

## 🚀 Quick Start

### 1. Clone & install

```bash
git clone <repo-url>
cd website-intelligence-agent

python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate

pip install -r requirements.txt
playwright install chromium
```

### 2. Install and start Ollama

Download from https://ollama.com then:

```bash
ollama pull llama3        # or: mistral, phi3, gemma2
ollama serve              # keep this running in a separate terminal
```

### 3. Run the app

```bash
streamlit run app.py
```

Open http://localhost:8501 in your browser.

---

## 🗂️ Project Structure

```
website-intelligence-agent/
├── app.py                   ← Streamlit UI entry point
├── requirements.txt
├── README.md
├── config/
│   └── settings.py          ← All tunable parameters
├── agent/
│   ├── scraper.py           ← Web crawling & text extraction
│   ├── processor.py         ← Chunking & cleaning
│   ├── embedder.py          ← SentenceTransformer embeddings
│   ├── vector_store.py      ← FAISS index management
│   ├── rag_chain.py         ← LangChain conversational RAG
│   └── tools.py             ← Agent tool definitions
├── data/
│   ├── indexes/             ← Persisted FAISS indexes (auto-created)
│   └── cache/               ← Scraped page cache (auto-created)
└── tests/
    ├── test_scraper.py
    └── test_rag_chain.py
```

---

## ⚙️ Configuration

Edit `config/settings.py` to tune behaviour:

| Parameter | Default | Description |
|---|---|---|
| `CRAWL_DEPTH` | 3 | Link levels to crawl from root URL |
| `MAX_PAGES` | 50 | Hard cap on pages scraped |
| `CHUNK_SIZE` | 512 | Tokens per chunk |
| `CHUNK_OVERLAP` | 64 | Overlap between chunks |
| `EMBEDDING_MODEL` | `all-MiniLM-L6-v2` | SentenceTransformer model |
| `LLM_MODEL` | `llama3` | Ollama model to use |
| `TOP_K_RETRIEVAL` | 5 | Chunks returned per query |
| `TEMPERATURE` | 0.1 | LLM sampling temperature |
| `MEMORY_WINDOW` | 5 | Conversation turns in memory |

---

## 🧪 Running Tests

```bash
pytest tests/ -v
```

---

## 💡 Usage Tips

- **First load** will scrape and index the site (may take 1–3 min for large sites).
- **Subsequent loads** of the same domain reload from the saved index instantly.
- Check **"Force re-scrape"** in the sidebar to refresh stale content.
- Use the **Export Conversation** button to save your Q&A session as JSON.
- For JS-heavy sites, Playwright kicks in automatically — no configuration needed.

---

## ⚠️ Known Limitations

| Issue | Workaround |
|---|---|
| Sites behind login | Not supported (use session cookie injection) |
| Very large sites (500+ pages) | Lower `MAX_PAGES` in settings |
| Non-English sites | Switch to `multilingual-e5-large` embedding model |
| PDFs linked on site | Enable PyMuPDF integration (see `processor.py`) |

---

## 📄 License

MIT
