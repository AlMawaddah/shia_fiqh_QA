# Shia Fiqh Q&A Platform - Deployment & Walkthrough

I've built a comprehensive AI-powered Shia Islamic jurisprudence Q&A platform. This project uses Retrieval-Augmented Generation (RAG) to provide authentic rulings from Marjaʿ sources while preventing AI hallucinations.

## Quick Start (Demo Mode)

**You can launch the website right now without API keys!**
The project includes a **"Demo Mode"** that works immediately upon deployment.

## Deployment Steps

Detailed instructions can be found in [DEPLOY.md](file:///C:/Users/mustafa/.gemini/antigravity/scratch/shia-fiqh-qa/DEPLOY.md).

1. **GitHub**: Push this code to a new repository.
2. **Vercel**: Import the repository and deploy.
3. **Database**: Set up a PostgreSQL database (Supabase/Neon) and update environment variables.
4. **AI**: Add your OpenAI and Pinecone keys to enable live RAG.

## Features
- Multi-language support (EN, AR, FA) with RTL toggle.
- Admin dashboard for content management.
- Verified source citations.
- Hallucination-resistant AI pipeline.
