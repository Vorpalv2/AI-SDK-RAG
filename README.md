![Next.js](https://img.shields.io/badge/Next.js-v15.5-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-v19.1-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-v5.0-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4.0-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![PostgreSQL (Neon)](https://img.shields.io/badge/PostgreSQL_(Neon)-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![Google](https://img.shields.io/badge/Google-4285F4?style=for-the-badge&logo=google&logoColor=white)

PDFs don’t need a separate vector database for every RAG workflow. 🧠

This project uses the Vercel AI SDK, Next.js, OpenAI embeddings, Gemini, and Neon Postgres (pgvector) to turn uploaded PDFs into a searchable chat knowledge base.

🧩 The Old Way
- Manually chunk documents and build custom embedding + retrieval endpoints.
- Connect a separate vector database to the chat app.
- Wire up streaming responses and chat UI plumbing yourself.

⚙️ The New Way (This Project)
- Upload → extract text → chunk → embed → store in Postgres with pgvector.
- A Zod-typed `searchKnowledgeBase` tool lets Gemini retrieve relevant chunks.
- `streamText` + `useChat` stream answers directly into the UI.
- Clerk handles authentication and admin-only uploads.

Repo: https://github.com/Vorpalv2/AI-SDK-RAG

How do you handle RAG in production? 👇

Would you like me to publish this to your LinkedIn feed now?
