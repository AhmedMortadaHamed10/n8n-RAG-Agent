# Setup Checklist
1. Import both JSON files into n8n.
2. Connect Google Drive and set the target folder ID in `Docs - Vector Uploader.json`.
3. Verify Supabase table `documents` and RPC function `match_documents`.
4. Connect Cohere (`embed-multilingual-v3.0`) and OpenRouter credentials.
5. Update `systemMessage` and test both ingestion and chat retrieval.