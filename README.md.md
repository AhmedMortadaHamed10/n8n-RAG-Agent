# n8n RAG AI Agent

نموذج عملي (PoC / Demo) مبني على n8n ومقسوم لملفين:
- `Docs - Vector Uploader.json`: يراقب مجلد Google Drive (`YOUR_GOOGLE_DRIVE_FOLDER_ID`)، يستخرج نصوص PDF، يقسّمها (`chunkSize: 200`, `chunkOverlap: 20`)، ويخزّنها في Supabase (`documents`) عبر Cohere (`embed-multilingual-v3.0`).
- `RAG AI Agent.json`: مساعد دعم عملاء لـ **TechServe** بذاكرة محادثة (`Simple Memory` بحد 3 رسائل) يستخدم `match_documents` كأداة بحث (`Top K = 2`) مع تقييد استدعاء الأداة لتقليل استهلاك الـ Tokens، ومربوط بـ OpenRouter (`nvidia/nemotron-3-ultra-550b-a55b:free`).

## Screenshots
- `screenshots/02-agent-flow.png`: هيكل الـ workflow وتوصيل العقد الأساسية.
- `screenshots/03-grounded-answer.png`: إجابة موثقة من قاعدة المعرفة (سياسة الاسترجاع والاستبدال وسماعات In-Ear).
- `screenshots/04-no-hallucination.png`: رفض التأليف عند سؤال غير متوفر في الملف مع تحسين استهلاك الـ Tokens (`4,765 Tokens`).

## ملاحظات قبل التشغيل
- الملفان متصدّران بحالة `active: false`.
- تحتاج لتغيير بيانات الاعتماد (Credentials) ومجلد Google Drive لحساب العميل.
- الموديلات المجانية (`:free`) على OpenRouter قابلة للتغيير أو الإيقاف، ويفضّل تبديلها بموديل إنتاجي عند التشغيل الفعلي.