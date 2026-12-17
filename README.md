# Full-Stack AI Engineer

I build real-time web apps, document retrieval systems, and voice workflows that connect to business tools.

[Portfolio](https://awais.one/) · [LinkedIn](https://www.linkedin.com/in/awais-ai-engineer/)

## Selected work

### [HIVE](https://github.com/awais-ai-engineer/Hive) — Real-time collaboration
- **Built:** Public communities and private workspaces with channels, threaded messages, reactions, and presence.
- **Stack:** Next.js, React, TypeScript, FastAPI, Socket.IO, PostgreSQL, and Redis.
- **Engineering:** Client-generated message IDs prevent duplicate sends on retry. Reconnecting clients sync missed messages from their last known position.
- **Validation:** 56 shared and web checks passed in a local rerun; [GitHub Actions](https://github.com/awais-ai-engineer/Hive/actions/runs/47064002847) recorded 559 passing backend tests on the same commit. [Case study](https://awais.one/?case=hive)

### [Roofing Receptionist](https://github.com/awais-ai-engineer/Roofing-Receptionist) — Voice scheduling and staff workflows
- **Built:** A voice receptionist for inspection availability, booking, rescheduling, cancellation, and callbacks, with a staff dashboard.
- **Stack:** ElevenLabs, n8n, Google Calendar, Next.js, TypeScript, and Supabase.
- **Engineering:** Rechecks the selected slot before booking. The dashboard tracks request IDs and stops for review when an appointment change has an uncertain outcome.
- **Validation:** 21 simulated dashboard API scenarios passed. Separately, reviewed browser-call logs showed a demo booking returned a calendar event ID and a failed callback was reported as unsaved. [Case study](https://awais.one/?case=roofing)

### [InsightDoc RAG](https://github.com/awais-ai-engineer/InsightDoc-RAG) — Source-aware document Q&A prototype
- **Built:** Upload a PDF or text file, ask a question, and see which source documents backed the answer.
- **Stack:** Python, Streamlit, PyPDF, Sentence Transformers (MiniLM), ChromaDB, and OpenRouter.
- **Retrieval:** Splits documents into overlapping chunks, indexes embeddings with source metadata, and retrieves relevant passages before prompting the model.
- **Design:** Parsing, retrieval, and answer generation live in separate modules, so a poor answer can be traced to the stage that lost the evidence. [Architecture and local setup](https://github.com/awais-ai-engineer/InsightDoc-RAG#architecture)

### [TenderScout AI](https://github.com/awais-ai-engineer/Tenderscout-Ai) — Tender discovery and explainable matching
- **Built:** Ingests public procurement notices from four sources, deduplicates listings, and tracks tender and document revisions.
- **Stack:** Python, FastAPI, Next.js, TypeScript, PostgreSQL, pgvector, Redis, and Celery.
- **Engineering:** Compares tender requirements with company evidence and separates matches, unknowns, and blockers. Scores measure fit, not the odds of winning.
- **Validation:** A [documented CI run](https://github.com/awais-ai-engineer/Tenderscout-Ai/blob/main/docs/task12-report.md) recorded five PostgreSQL/pgvector integration checks passing. Live provider calls and the full worker flow were outside that test.
