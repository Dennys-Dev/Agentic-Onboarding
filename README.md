# Agentic AI Onboarding System

A working MVP for onboarding MSPs into a SaaS platform such as SuperOps, PSA, or RMM products.

## What is included

- Admin/training interface for modules, playbooks, and knowledge sources
- Customer-facing onboarding assistant with session state
- Rule-based decision engine for onboarding type and module selection
- Retrieval layer over URLs, FAQs, notes, Storylane links, videos, SOPs, and uploaded files
- Optional OpenAI response generation with deterministic local fallback

## Project structure

```text
agentic-onboarding/
  app/
    main.py
    models.py
    storage.py
    rag.py
    decision_engine.py
    llm.py
    seed_data.py
  data/
    modules.json
    playbooks.json
    knowledge_sources.json
    sessions.json
    uploads/
  static/
    index.html
    styles.css
    app.js
  requirements.txt
  README.md
```

## Data models

- `Module`: onboarding area, prerequisites, qualifying questions, implementation steps, keywords
- `Playbook`: onboarding flow, triggers, module ordering, prerequisites, flow steps
- `KnowledgeSource`: URL, FAQ, Storylane, video, SOP, note, or uploaded document text
- `SessionState`: session history, inferred onboarding type, chosen playbook, module scope, next actions

## Run locally

1. Create a virtual environment:
   - `python3 -m venv .venv`
   - `source .venv/bin/activate`
2. Install dependencies:
   - `pip install -r requirements.txt`
3. Optionally set OpenAI credentials:
   - `export OPENAI_API_KEY=your_key_here`
   - `export OPENAI_MODEL=gpt-4.1-mini`
4. Start the app:
   - `uvicorn app.main:app --reload --app-dir .`
5. Open:
   - [http://127.0.0.1:8000](http://127.0.0.1:8000)

## How the system works

### Decision engine

- Detects onboarding type: `greenfield`, `migration`, or `security-first`
- Selects the best playbook using trigger phrases and user message analysis
- Selects the most relevant modules using playbook scope plus keyword matching
- Chooses the next unanswered qualifying question

### Retrieval system

- Stores knowledge as structured source objects
- Pulls text from URLs and uploaded files
- Uses a lightweight in-memory TF-IDF-like scorer for MVP retrieval
- Biases results toward the selected module and playbook

### Response generation

- If `OPENAI_API_KEY` is present, calls the OpenAI Responses API
- If no key is present, uses a built-in deterministic solution-engine style response generator
- Always includes structured next-step guidance instead of generic small-talk

## Current MVP limits

- Persistence is JSON-file based, not a database
- Retrieval is in-memory and lexical, not embeddings-based
- URL extraction is basic HTML text extraction
- Video and Storylane sources are stored as metadata plus notes unless you add transcripts or summaries

## Recommended next steps

1. Replace JSON storage with SQLite or Postgres
2. Add embeddings + FAISS or pgvector
3. Add transcript ingestion for videos and Storylanes
4. Add auth and role-based admin access
5. Add richer session memory and source citations in the UI
