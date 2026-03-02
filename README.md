# RAG Next.js Application

A complete Retrieval-Augmented Generation (RAG) application built with Next.js, TypeScript, OpenAI, and Pinecone.

## Features

- 📄 **PDF Document Processing**: Upload and index PDF documents
- 🔍 **Semantic Search**: Vector-based similarity search using Pinecone
- 🤖 **AI-Powered Chat**: Context-aware responses using OpenAI
- ⚡ **Streaming Responses**: Real-time AI output with Vercel AI SDK
- 📝 **TypeScript**: Full type safety throughout

## Quick Start

```bash
# Clone the repository
git clone https://github.com/realmpastai-web/rag-nextjs.git
cd rag-nextjs

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env.local
# Edit .env.local with your API keys

# Run the development server
npm run dev
```

## Environment Variables

```env
OPENAI_API_KEY=your_openai_api_key
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_INDEX_NAME=rag-documents
```

## Architecture

```
User Query → Embedding → Vector Search → Context Injection → AI Response
```

## Tech Stack

- **Framework**: Next.js 15 with App Router
- **Language**: TypeScript
- **AI**: OpenAI GPT-4o-mini, text-embedding-3-small
- **Vector DB**: Pinecone
- **Styling**: Tailwind CSS
- **SDK**: Vercel AI SDK

## Learn More

Read the full tutorial: [Building RAG Applications with Vector Embeddings in Next.js](https://dev.to/realmpastai/building-rag-applications-with-vector-embeddings-in-nextjs)

## License

MIT

---

Built by [QuantBitRealm](https://quantbitrealm.com)
