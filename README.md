**CV RAG Assistant**

Ask questions about my CV and get instant, accurate answers – no scrolling through pages.

**How It Helps**

- Saves time for recruiters and hiring managers  
- Gives instant, relevant answers about experience, skills, and education  
- Works like a chat, not a document scan  
- Can be reused by anyone with their own CV

**Tech Stack**

- **n8n** – workflow automation  
- **Pinecone** – vector database  
- **Cohere** – embeddings (`embed-english-v3.0`)  
- **Groq** – LLM for responses  

**How to Import**

1. Open n8n (desktop or self‑hosted)  
2. Click **Add Workflow** → **Import from File**  
3. Select `cv_ingestion.json` and `cv_retrieval.json`  
4. Add your own API credentials for Pinecone, Cohere, and Groq inside n8n  
5. Run the **ingestion workflow** once to load your CV  
6. Activate the **retrieval workflow** and start chatting
