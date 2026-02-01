# Deployment Guide for Shia Fiqh Q&A Platform

This guide covers how to deploy the application to **Vercel** (recommended), set up the **PostgreSQL** database, and configure **Pinecone** for vector search.

---

## 1. Prerequisites

Before deploying, ensure you have accounts for:
- [Vercel](https://vercel.com) (for hosting)
- [Supabase](https://supabase.com) or [Neon](https://neon.tech) (for PostgreSQL database)
- [Pinecone](https://pinecone.io) (for vector database)
- [OpenAI](https://platform.openai.com) (for AI embeddings and generation)

---

## 2. Database Setup (Supabase)

1.  Create a new project in Supabase/Neon.
2.  Go to **Project Settings** -> **Database**.
3.  Copy the **Connection String** (use the Transaction Pooler or Direct connection).
    *   *Note: If using Prisma with Serverless functions (Vercel), using the Transaction Pooler (port 6543) is recommended.*
    *   Format: `postgres://[user]:[password]@[host]:[port]/[db]?pgbouncer=true`

---

## 3. Vector Database Setup (Pinecone)

1.  Create a new Index in Pinecone Console:
    *   **Name**: `shia-fiqh-rulings`
    *   **Dimensions**: `1536` (matching `text-embedding-3-small` model)
    *   **Metric**: `cosine`
2.  Get your **API Key** and **Environment** region (e.g., `us-east-1-aws`).

---

## 4. Deploying to Vercel

There are two ways to deploy: using the Vercel CLI or via GitHub integration.

### Option A: GitHub Integration (Recommended)

1.  **Create a Repository on GitHub**: 
    - Go to [github.com/new](https://github.com/new).
    - Give it a name (e.g., `shia-fiqh-qa`) and click **Create repository**.
2.  **Push your code**:
    - If you have Git installed, run these commands in the project folder:
    ```bash
    git init
    git add .
    git commit -m "Initial commit: Fiqh Q&A Platform"
    git branch -M main
    git remote add origin https://github.com/YOUR_USERNAME/shia-fiqh-qa.git
    git push -u origin main
    ```
3.  **Connect to Vercel**:
    - Log in to [Vercel](https://vercel.com).
    - Click **Add New** -> **Project**.
    - Import your new `shia-fiqh-qa` repository.
    - Add the Environment Variables (see below).
    - Click **Deploy**.

### Environment Variables

| Variable | Value Description |
|----------|-------------------|
| `DATABASE_URL` | Your PostgreSQL connection string |
| `OPENAI_API_KEY` | Your OpenAI secret key (`sk-...`) |
| `PINECONE_API_KEY` | Your Pinecone API key |
| `PINECONE_INDEX_NAME` | `shia-fiqh-rulings` |
| `PINECONE_ENVIRONMENT` | Your Pinecone region (e.g., `us-east-1`) |

---

## 5. Post-Deployment Steps

### 1. Apply Database Schema
From your local machine:
```bash
npx prisma db push
```

### 2. Seed Initial Data
```bash
npx prisma db seed
```

### 3. Sync Content
Visit `https://your-project.vercel.app/admin/ingest` and click **Start Synchronization**.
