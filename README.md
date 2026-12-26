<div dir="rtl">

# n8n RAG AI Agent

نموذج عملي (PoC / Demo) مبني على n8n ومقسوم لملفين:

- `Docs - Vector Uploader.json`: يراقب مجلد Google Drive (`YOUR_GOOGLE_DRIVE_FOLDER_ID`)، يستخرج نصوص PDF ويقسّمها (`chunkSize: 200`, `chunkOverlap: 20`)، ويخزّنها في Supabase (`documents`) عبر Cohere (`embed-multilingual-v3.0`).
- `RAG AI Agent.json`: مساعد دعم عملاء TechServe بذاكرة محادثة (`Simple Memory` بحد 3 رسائل) وأداة `match_documents` (`Top K = 2`) عبر OpenRouter (`nvidia/nemotron-3-ultra-550b-a55b:free`).

## Screenshots

- Ingestion Flow:
  ![Ingestion Flow](screenshots/01-ingestion-flow.png)
- Agent Flow:
  ![Agent Flow](screenshots/02-agent-flow.png)
- Grounded Answer:
  ![Grounded Answer](screenshots/03-grounded-answer.png)
- No Hallucination:
  ![No Hallucination](screenshots/04-no-hallucination.png)

</div>