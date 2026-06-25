# Build Log

## Format (one entry per session, newest on top)
### YYYY-MM-DD — Layer N: [topic]
**Did:** what you built/ran today, 1-3 lines
**Learned:** the actual concept that clicked, in your own words
**Stuck on:** what confused you / didn't work (this is the most valuable line — don't skip it)
**Next:** the very next concrete step

---

### Example entry:
### 2026-06-25 — Layer 2: RAG
**Did:** chunked 5 PDFs, embedded with Claude API, stored in ChromaDB, ran first retrieval query
**Learned:** chunk size matters more than I thought — 500 tokens lost context, 1500 worked better for my docs
**Stuck on:** not sure why some obviously relevant chunks didn't get retrieved — need to check embedding model choice
**Next:** read about hybrid search (keyword + vector) to fix the retrieval miss
 
