# Research OS

<p align="center">
  <img src="docs/img/cover.jpg" alt="Research OS cover" width="560">
</p>

A serverless research paper assistant. Upload academic papers, group them into study sessions, and ask questions about them with Retrieval-Augmented Generation (RAG). Answers come with source citations.

- App: https://main.d30knig06eps89.amplifyapp.com/
- Video: https://youtu.be/GeS0Z_cRaHQ

## Architecture

<p align="center">
  <img src="docs/img/architecture.png" alt="Research OS architecture" width="820">
</p>

Uploaded PDFs are queued, split into overlapping chunks, embedded and stored in Pinecone under the user's namespace. A question retrieves the top 5 chunks from the session's papers and Claude 3 Haiku (via Bedrock) writes the answer.

## Features

- PDF upload, plus import from Semantic Scholar and arXiv
- Study sessions that group papers for Q&A
- RAG chat with citations
- Auto-generated methodology flowchart per paper
- Text-to-speech for answers
- Google sign-in through Cognito, with per-user data isolation

## Layout

- `lambdas/`: the six Lambda functions (paper-upload, paper-processor, chat-handler, session-manager, search-handler, text-to-speech)
- `shared/`: code shared by the functions (embeddings, LLM, Pinecone, DynamoDB, PDF chunking)
- `infrastructure/`: AWS SAM template and deploy config
- `frontend-1/`: Next.js 14 frontend

## Getting started

Needs an AWS account, AWS SAM CLI, Node.js 18+, Python 3.11 and a Pinecone index.

Backend: build the shared Lambda layer, set your parameters in `infrastructure/samconfig.toml`, then

```bash
cd infrastructure
sam build
sam deploy
```

Frontend: create `frontend-1/.env.local` with `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_COGNITO_USER_POOL_ID`, `NEXT_PUBLIC_COGNITO_CLIENT_ID`, `NEXT_PUBLIC_COGNITO_DOMAIN` and `NEXT_PUBLIC_AWS_REGION` (values come from the stack outputs), then

```bash
cd frontend-1
npm install
npm run dev
```
