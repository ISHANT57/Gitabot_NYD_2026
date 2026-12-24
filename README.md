<div align="center">

# DharmaBot (Gitabot)

**Ask questions about the Bhagavad Gita, Ramayana and Mahabharata in plain language and get answers grounded in passages retrieved from the texts.**

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3-000000?logo=flask&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-vector%20search-0467DF)
![Mistral](https://img.shields.io/badge/Mistral-embeddings-FA520F)
![Groq](https://img.shields.io/badge/Groq-answers-F55036)

[Live demo](https://gitabot-hl2n.onrender.com) ·
[Screenshots](#screenshots) ·
[Features](#features) ·
[How it works](#how-it-works) ·
[Getting started](#getting-started) ·
[Project structure](#project-structure)

<img src="docs/screenshots/answer.png" alt="DharmaBot answering a question about duty, with the retrieved Gita verses and similarity scores" width="100%" />

</div>

> **About the screenshots.** They show the real chat UI with **scripted API responses**. The source passages are real verses taken from this repo's own dataset, but the similarity scores, the answer text and the index statistics are sample values, not output from the live retrieval pipeline or an LLM. The live demo sleeps on Render's free tier, so the first request after a pause can take a minute.

## Overview

DharmaBot is a retrieval-augmented generation (RAG) web app for Hindu sacred texts. Verse collections, Q&A datasets and character data for the three epics are chunked, embedded with Mistral's `mistral-embed` model, and stored in a FAISS index. For each question the app retrieves the closest passages, drops weak matches, and asks an LLM to answer using only that context. The chat UI shows the matching source passages and their similarity scores next to the answer.

## Screenshots

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="docs/screenshots/welcome.png"><img src="docs/screenshots/welcome.png" alt="Welcome screen" width="100%" /></a>
      <br/><b>Welcome</b><br/>
      Filter by text, look up a verse by chapter and number, or start from a suggested question.
    </td>
    <td width="50%" valign="top">
      <a href="docs/screenshots/answer-soul.png"><img src="docs/screenshots/answer-soul.png" alt="An answer with a relevance bar" width="100%" /></a>
      <br/><b>Answers with a relevance bar</b><br/>
      Relevance is the average similarity of the retrieved passages. It says how close the sources are to the question, not whether the answer is correct.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="docs/screenshots/verse-lookup.png"><img src="docs/screenshots/verse-lookup.png" alt="Verse lookup dialog" width="100%" /></a>
      <br/><b>Verse lookup</b><br/>
      Ask for a chapter and verse and get the Sanskrit and translation straight from the metadata store, with no LLM call.
    </td>
    <td width="50%" valign="top">
      <a href="docs/screenshots/off-topic.png"><img src="docs/screenshots/off-topic.png" alt="Polite refusal of an off-topic question" width="100%" /></a>
      <br/><b>Off-topic guard</b><br/>
      A keyword check turns away clearly unrelated questions before any embedding or LLM call is made.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="docs/screenshots/index-stats.png"><img src="docs/screenshots/index-stats.png" alt="Index statistics drawer" width="100%" /></a>
      <br/><b>Index status</b><br/>
      Document and vector counts and the store status, which is also what the health check reads.
    </td>
    <td width="50%" valign="top">
      <a href="docs/screenshots/mobile.png"><img src="docs/screenshots/mobile.png" alt="Mobile layout" width="100%" /></a>
      <br/><b>Mobile</b><br/>
      The same chat in a collapsible-sidebar layout for phones.
    </td>
  </tr>
</table>

## Features

- Chat interface for natural-language questions about the Bhagavad Gita, Ramayana and Mahabharata
- Source filter to search all texts or only one epic
- The top 5 retrieved passages are shown with each answer, with source, chapter/verse and similarity score
- Lookup by chapter and verse number, answered straight from the metadata store with no LLM call
- Answer generation tries Groq first, then Gemini, then OpenRouter, so a missing key or a failed call falls through to the next provider
- Off-topic guard: a keyword check turns away clearly unrelated questions (sports, finance, celebrities and similar topics)
- Small memory footprint: an 8-bit quantized FAISS index plus on-disk SQLite metadata, sized for a 512 MB instance
- Command-line client (`backend_chatbot.py`) for single questions, verse lookup, stats and an interactive mode

## Tech stack

- **Backend:** Python 3.11, Flask, Gunicorn
- **Retrieval:** FAISS (`IndexScalarQuantizer`, 8-bit, inner product) and SQLite for passage metadata
- **Embeddings:** Mistral `mistral-embed` (1024-dim)
- **Answer LLMs:** Groq (`llama-3.3-70b-versatile` by default), Google Gemini (`gemini-2.5-flash` by default), OpenRouter (`mistralai/mixtral-8x7b-instruct`)
- **Data processing:** pandas
- **Frontend:** server-rendered HTML with vanilla JavaScript and CSS
- **Hosting:** Render (`render.yaml`), with the prebuilt index stored in a Hugging Face dataset repo

## How it works

```mermaid
flowchart LR
    Q[User question] --> G{Off-topic<br/>keyword check}
    G -- rejected --> R[Polite refusal]
    G -- ok --> E[Embed with<br/>Mistral API]
    E --> S[FAISS search<br/>top 20]
    S --> F[Keep score >= 0.65<br/>top 5 passages]
    F --> L[LLM answer<br/>Groq -> Gemini -> OpenRouter]
    L --> A[Answer + sources<br/>+ confidence]
```

1. **Indexing (offline).** `DocumentProcessor` reads the CSV and JSON files listed in `config.py` from `attached_assets/`, splits long text into about 400-token chunks with 100 tokens of overlap, and keeps the source, chapter, verse, Sanskrit, translation and commentary as metadata. Every chunk is embedded through the Mistral API and written to `vector_index.faiss` (vectors) and `metadata.db` (SQLite).
2. **Publishing the index.** The index files are git-ignored. `upload_index.py` pushes them to a Hugging Face dataset repo, and on deploy `download_index.py` pulls them before Gunicorn starts.
3. **Serving.** `/api/search` embeds the question with the same Mistral model, searches FAISS (optionally filtered by source), keeps matches scoring at least 0.65, and sends the top 5 to the first answer provider that works. "Confidence" in the response is the average similarity score of those passages, not a measure of answer accuracy.

### API

| Method | Route | Purpose |
|--------|-------|---------|
| `GET` | `/` | Chat UI |
| `POST` | `/api/search` | Body `{"question": "...", "source_filter": "gita" \| "ramayana" \| "mahabharata" \| null}`; returns `answer`, `confidence`, `sources` |
| `GET` | `/api/verse/<chapter>/<verse>` | Look up a passage by chapter and verse |
| `GET` | `/api/stats` | Index size and status (also the Render health check) |
| `POST` | `/api/initialize` | Builds the index from `attached_assets/`; `{"force_reload": true}` rebuilds it |

## Getting started

### Prerequisites

- Python 3.11+
- A Mistral API key (for embeddings) and at least one answer-generation key: Groq, Gemini or OpenRouter

### Install

```bash
git clone https://github.com/ISHANT57/Gitabot_NYD_2026.git
cd Gitabot_NYD_2026
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env               # then fill in your keys
```

### Environment variables

Read from the environment or from `.env` (via `python-dotenv`):

| Variable | Required | Purpose |
|----------|----------|---------|
| `MISTRAL_API_KEY` | Yes | Embeddings (`mistral-embed`), used to build the index **and** to embed every query. If it is missing, the app falls back to hash-based vectors and search results will not be meaningful. |
| `GROQ_API_KEY` | One of these three | Primary answer generator. |
| `GEMINI_API_KEY` | One of these three | First fallback answer generator. |
| `OPENROUTER_API_KEY` | One of these three | Second fallback answer generator (Mixtral 8x7B). |
| `GROQ_MODEL` | No | Defaults to `llama-3.3-70b-versatile`. |
| `GEMINI_MODEL` | No | Defaults to `gemini-2.5-flash`. |
| `HF_REPO_ID` | For download/upload | Hugging Face dataset repo that holds the prebuilt index. |
| `HF_TOKEN` | If private / for upload | Hugging Face token. Needs write access to run `upload_index.py`. |
| `PORT` | No | Dev server port. Defaults to `5000`. |
| `FLASK_DEBUG` | No | `true` enables Flask debug mode. |
| `LOG_LEVEL` | No | Defaults to `INFO`. Avoid `DEBUG` in production, because it logs request URLs that include the Gemini key. |
| `SESSION_SECRET` | No | Flask secret key. Set it in production. |

### Get an index

The app needs `vector_index.faiss` and `metadata.db` in the project root. Pick one option and do it **before** you start the server (starting the app creates an empty `metadata.db`).

**Option A: download the prebuilt index** from Hugging Face:

```bash
HF_REPO_ID=<owner>/<dataset> python download_index.py
```

`download_index.py` reads `HF_REPO_ID` and `HF_TOKEN` from the shell environment, not from `.env`. `render.yaml` points at the dataset the deployment uses.

**Option B: build it yourself** from `attached_assets/`. This embeds every chunk through the Mistral API, so it takes a while and uses API quota:

```bash
python data_loader.py --force           # build, then run one test query
# or
python backend_chatbot.py --init --force-reload
```

### Run

```bash
python main.py                          # http://localhost:5000
```

Production-style, as on Render:

```bash
gunicorn --bind=0.0.0.0:5000 --workers=1 --threads=4 --preload --timeout=300 main:app
```

From the command line:

```bash
python backend_chatbot.py -q "What is dharma?"   # quote the question
python backend_chatbot.py --verse 2 47
python backend_chatbot.py --stats
python backend_chatbot.py -i                     # interactive mode
```

### Publish a rebuilt index

Whenever the corpus or the embedding model changes, rebuild the index and push it, or production will keep serving the old one:

```bash
python upload_index.py                  # uses HF_REPO_ID and HF_TOKEN (write access)
```

### Deploy on Render

`render.yaml` is a Render Blueprint. Connect the repo, then set the secret variables (`MISTRAL_API_KEY`, `GROQ_API_KEY`, and optionally `GEMINI_API_KEY`, `OPENROUTER_API_KEY`, `HF_TOKEN`) in the dashboard. On boot the service runs `download_index.py` and then Gunicorn, and the `/api/stats` health check passes once the index has loaded. Groq and Gemini free-tier quotas apply, so heavy traffic can get `429` responses.

## Project structure

```
.
├── app.py                  # Flask app factory, ProxyFix, blueprint registration
├── main.py                 # Entry point (python main.py / gunicorn main:app)
├── config.py               # Keys, models, chunking and retrieval settings, data file list
├── routes/main.py          # UI route and /api/* endpoints
├── services/
│   ├── rag_service.py      # Orchestrates indexing, retrieval and answering
│   ├── document_processor.py  # Parses CSV/JSON/TXT sources into chunks with metadata
│   ├── faiss_vector_store.py  # Quantized FAISS index + SQLite metadata
│   └── api_client.py       # Mistral embeddings; Groq/Gemini/OpenRouter answers
├── utils/text_utils.py     # Text chunking and query normalisation
├── templates/, static/     # Chat UI
├── attached_assets/        # Source datasets (Gita, Ramayana, Mahabharata)
├── backend_chatbot.py      # CLI client
├── data_loader.py          # Build the index locally
├── download_index.py       # Pull the prebuilt index from Hugging Face
├── upload_index.py         # Push the index to Hugging Face
├── requirements.txt
└── render.yaml             # Render Blueprint
```

FAISS is the only vector store. The `QDRANT_*` settings in `config.py` and `.env.example` are left over from an earlier Qdrant backend and are unused.
