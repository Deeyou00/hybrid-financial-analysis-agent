# Financial Asset QA System

A full-stack financial question-answering system that provides intelligent responses about stocks, market trends, financial concepts, and news sentiment analysis. Built with FastAPI, React, LangGraph, and a hybrid RAG pipeline.

## Features

### AI Agent
- **Conversational QA**: Ask questions about stocks, financial concepts, valuation metrics, and market trends
- **Contextual Analysis**: Select a market news item to attach news context to your question
- **News Sentiment Analysis**: Automatically analyzes the sentiment (positive/neutral/negative) of selected news articles
- **Streaming Responses**: Real-time streaming answers via NDJSON

### Market Data Integration
- **Live Market Data**: Fetches real-time and historical price data from Twelve Data API
- **Company Fundamentals**: Retrieves valuation metrics, P/E ratios, EPS, revenue, and other key statistics
- **Market News Feed**: Curated financial news from Alpha Vantage with sentiment labels

### Knowledge Base (RAG)
- **Hybrid Retrieval**: Combines vector similarity search (Redis) with keyword search
- **Re-ranking**: Uses a cross-encoder reranker to improve result relevance
- **Finance-Specific Knowledge**: Trained on financial documents, SEC filings, and market analysis

### News Sentiment Classification
- **Pre-trained Model**: LinearSVC classifier trained on FinancialPhraseBank dataset
- **TF-IDF Features**: (1,2)-gram features with optimized preprocessing
- **Accuracy**: 87.61% | Macro F1: 83.01%

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                        Frontend (React)                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │  Market Feed │  │  AI Agent    │  │  Structured      │  │
│  │  Panel       │  │  Chat Panel  │  │  Answer Cards    │  │
│  └──────────────┘  └──────────────┘  └──────────────────┘  │
└───────────────────────────┬──────────────────────────────────┘
                            │ HTTP / NDJSON Streaming
┌───────────────────────────▼──────────────────────────────────┐
│                     Backend (FastAPI)                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │  LangGraph   │  │  RAG Service │  │  News Sentiment  │  │
│  │  Agent       │  │  (Hybrid)    │  │  Classifier      │  │
│  └──────────────┘  └──────────────┘  └──────────────────┘  │
└───────────────────────────┬──────────────────────────────────┘
                            │
┌───────────────────────────▼──────────────────────────────────┐
│                     Data Services                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │    Redis     │  │  Twelve Data │  │  Alpha Vantage   │  │
│  │  (Vector DB) │  │  (Market)    │  │  (News API)      │  │
│  └──────────────┘  └──────────────┘  └──────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 18, TypeScript, Tailwind CSS, Recharts, Vite |
| Backend | FastAPI, LangGraph, Python 3.12 |
| Vector Store | Redis (vector similarity + keyword search) |
| LLM | OpenAI GPT-4o-mini (configurable) |
| Embeddings | OpenAI text-embedding-3-small |
| Reranker | Cross-encoder (BAAI/bge-reranker-base) |
| Sentiment Model | LinearSVC + TF-IDF (scikit-learn) |
| Container | Docker, Docker Compose, NGINX |

## Quick Start

### Prerequisites

- Docker and Docker Compose
- API Keys (see `.env` configuration below)

### Configuration

Create a `.env` file in the project root with your API keys:

```env
# LLM Configuration
OPENAI_API_KEY=your_openai_api_key
OPENAI_BASE_URL=https://api.openai.com/v1
OPENAI_MODEL=gpt-4o-mini

# Market Data (Twelve Data)
MARKET_DATA_PROVIDER=twelvedata
TWELVE_DATA_API_KEY=your_twelvedata_api_key
TWELVE_DATA_BASE_URL=https://api.twelvedata.com

# Market News (Alpha Vantage)
ALPHA_VANTAGE_API_KEY=your_alpha_vantage_api_key
ALPHA_VANTAGE_BASE_URL=https://www.alphavantage.co/query

# CORS
CORS_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
```

### Running with Docker

```bash
# Build and start all services
docker-compose up --build

# Run in background
docker-compose up --build -d

# For viewing backend logs in real-time with full application output, you can run:
docker-compose logs -f backend
#This will show all backend container logs including the custom format with timestamps, logger name, and log level.
```

Services will be available at:
- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:8000
- **API Docs**: http://localhost:8000/docs

### Running Locally (Development)

#### Backend

```bash
cd backend
pip install -r requirements.txt
PYTHONPATH=. uvicorn backend.api.main:app --reload --port 8000
```

#### Frontend

```bash
cd frontend
npm install
npm run dev
```

#### External Services

The backend requires **Redis** running on `localhost:6379`. Install and start Redis:

```bash
# macOS
brew install redis
brew services start redis

# Ubuntu/Debian
sudo apt-get install redis-server
sudo systemctl start redis

# Windows (WSL recommended)
sudo apt-get install redis-server
redis-server
```

## Project Structure

```
new_agent/
├── backend/
│   ├── api/
│   │   ├── main.py           # FastAPI application entry
│   │   ├── runner.py         # Agent execution logic
│   │   └── schemas.py        # Pydantic request/response models
│   ├── agent/
│   │   ├── nodes.py          # LangGraph node functions
│   │   ├── graph.py          # LangGraph workflow definition
│   │   ├── state.py          # Agent state TypedDict
│   │   └── websearch_agent.py
│   ├── rag/
│   │   └── service/
│   │       ├── rag_service.py          # Main RAG orchestration
│   │       ├── vector_store_service.py  # Redis vector search
│   │       ├── keyword_search_service.py # Redis keyword search
│   │       ├── embedding_service.py     # OpenAI embeddings
│   │       ├── reranker_service.py      # Cross-encoder reranking
│   │       └── llm_service.py            # LLM wrapper
│   ├── services/
│   │   ├── market_data_service.py    # Twelve Data API
│   │   ├── fundamental_data_service.py # Company fundamentals
│   │   ├── news_api.py               # Alpha Vantage news
│   │   └── sentiment_service.py       # News sentiment classifier
│   ├── models/
│   │   └── news_sentiment/           # Trained sentiment model
│   │       ├── vectorizer.joblib
│   │       ├── model.joblib
│   │       └── metadata.joblib
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── agent/      # AI Agent chat components
│   │   │   ├── feed/       # Market news feed
│   │   │   └── layout/     # Layout components
│   │   ├── pages/
│   │   │   └── HomePage.tsx
│   │   ├── services/
│   │   │   └── api.ts      # Backend API client
│   │   └── types/
│   │       └── index.ts    # TypeScript interfaces
│   ├── Dockerfile
│   ├── nginx.conf          # NGINX configuration
│   └── package.json
├── models/                 # Trained ML models
├── docker-compose.yml
├── .env.example
└── README.md
```

## API Reference

### Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/health` | Health check |
| `GET` | `/api/news` | Fetch market news (Alpha Vantage) |
| `POST` | `/api/ask` | Single Q&A request |
| `POST` | `/api/stream` | Streaming Q&A (NDJSON) |

### Example Request

```bash
curl -X POST http://localhost:8000/api/stream \
  -H "Content-Type: application/json" \
  -d '{"question": "What is Apple'\''s P/E ratio?", "context": null}'
```

### Response Format (Streaming)

Each NDJSON line contains an event:

```json
{"type": "start", "request_id": "...", "question": "..."}
{"type": "node", "request_id": "...", "node": "decide_next_action", "output": {...}}
{"type": "node", "request_id": "...", "node": "retrieve_knowledge_context", "output": {...}}
{"type": "node", "request_id": "...", "node": "generate_final_answer", "output": {...}}
{"type": "final", "request_id": "...", "response": {...}}
```

## Agent Workflow

The LangGraph agent follows this decision flow:

```
1. decide_next_action
   ├── [Has news context?] → Run sentiment analysis
   └── [Route by keywords]
       ├── KNOWLEDGE_KEYWORDS → retrieve_knowledge_context
       ├── FUNDAMENTAL_KEYWORDS → get_fundamental_data
       ├── ASSET_KEYWORDS → get_market_data
       └── NEWS_SIGNAL_KEYWORDS → execute_web_search

2. Tool execution → Return to decide_next_action

3. If enough evidence OR max_iterations → generate_final_answer
```

## News Sentiment Model

The sentiment classification model is trained on the **FinancialPhraseBank Sentences_AllAgree** dataset.

| Metric | Value |
|--------|-------|
| Model | LinearSVC(C=1, class_weight="balanced") |
| Features | TF-IDF (1,2)-gram, min_df=1, max_df=0.95, sublinear_tf=True |
| Accuracy | 87.61% |
| Macro F1 | 83.01% |
| Labels | positive, neutral, negative |

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `REDIS_HOST` | localhost | Redis server host |
| `REDIS_PORT` | 6379 | Redis server port |
| `ELASTICSEARCH_HOST` | localhost | Elasticsearch host (optional) |
| `ELASTICSEARCH_PORT` | 9200 | Elasticsearch port (optional) |
| `EMBEDDING_MODEL` | text-embedding-3-small | OpenAI embedding model |
| `EMBEDDING_DIM` | 1536 | Embedding dimension |
| `TOP_K` | 5 | Number of RAG chunks to retrieve |
| `RERANK_ENABLED` | true | Enable reranking |
| `HYBRID_ALPHA` | 0.5 | Weight between vector (0) and keyword (1) search |

## Docker Services

| Service | Image | Port | Description |
|---------|-------|------|-------------|
| redis | redis:7-alpine | 6379 | Vector store and keyword search |
| backend | Dockerfile | 8000 | FastAPI application |
| frontend | Dockerfile | 80 | NGINX serving React app |

## Troubleshooting

### Backend won't start
- Ensure Redis is running: `redis-cli ping` should return `PONG`
- Check API keys in `.env` are valid
- View logs: `docker-compose logs backend`

### Frontend shows "Network Error"
- Ensure backend is healthy: `curl http://localhost:8000/api/health`
- Check CORS origins in `.env` include your frontend URL

### RAG returns no results
- Check Redis connection: `docker-compose logs redis`
- Verify knowledge base is loaded (2206 chunks expected on first run)

### News sentiment not working
- Ensure sentiment model files exist in `backend/models/news_sentiment/`
- Check logs for `[SENTIMENT]` prefix

## License

MIT License
