# 🤖 TulasiAI - LLM-Powered Career Intelligence Platform

<div align="center">

**AI-Driven Career Insights | RAG Pipeline | Production-Ready Architecture**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-tulasi--ai.vercel.app-blue?style=for-the-badge)](https://tulasi-ai.vercel.app)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11+-blue?style=for-the-badge&logo=python)](https://python.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6+-blue?style=for-the-badge&logo=typescript)](https://typescriptlang.org)

</div>

---

## 🎯 Overview

**TulasiAI** is a production-grade AI platform that democratizes career intelligence for engineers worldwide. It bridges the gap between academic theory and global industry standards by leveraging **large language models**, **retrieval-augmented generation (RAG)**, and **real-time data integration**.

### **Core Mission**
Transform career planning from guesswork into data-driven intelligence using advanced AI systems.

### **Key Differentiators**
✨ **LLM-Powered Insights** - Multi-model AI orchestration for nuanced understanding  
✨ **RAG Architecture** - 500+ document knowledge base with semantic search  
✨ **Production Deployment** - Fully containerized, scalable, cloud-ready  
✨ **Real-time Analytics** - Live data streaming and dashboard updates  
✨ **Enterprise Security** - OAuth 2.0, JWT, role-based access control  

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                   Frontend (Next.js 15 + PWA)               │
│  • Real-time dashboard with analytics                       │
│  • Offline-first with IndexedDB sync                        │
│  • Type-safe TypeScript + Tailwind CSS                      │
│  • Redux state management with TanStack Query               │
└─────────────────┬───────────────────────────────────────────┘
                  │ HTTPS / WebSocket
┌─────────────────▼───────────────────────────────────────────┐
│              Backend (FastAPI + Async/Await)                │
│  • Async request handling (5000+ concurrent connections)    │
│  • Connection pooling for optimal performance               │
│  • JWT + OAuth 2.0 authentication layer                     │
│  • Rate limiting & security middleware                      │
└─────────────────┬───────────────────────────────────────────┘
                  │
      ┌───────────┼───────────┬──────────────┐
      │           │           │              │
┌─────▼────┐ ┌──▼─────┐ ┌──▼────────┐ ┌──▼────────┐
│PostgreSQL │ │ Redis  │ │ ChromaDB  │ │ File      │
│ Database  │ │ Cache  │ │ Vectors   │ │ Storage   │
│ (Primary) │ │ Layer  │ │ (RAG)     │ │ (S3/GCS)  │
└───────────┘ └────────┘ └───────────┘ └───────────┘
      │
      └──────────────────┬──────────────────┐
                         │                  │
                ┌────────▼──────┐  ┌───────▼────────┐
                │   LLM APIs    │  │  RAG Pipeline  │
                │ • OpenAI      │  │ • Embeddings   │
                │ • Claude      │  │ • Semantic     │
                │ • Gemini      │  │   Search       │
                │ • Groq        │  │ • Knowledge    │
                │               │  │   Retrieval    │
                └────────────────┘  └────────────────┘
```

---

## ✨ Key Features

### **1. LLM-Powered Career Insights**
- 🧠 Multi-model AI orchestration
- 💬 Natural language interface
- 🔍 Context-aware recommendations
- 📊 Data-driven insights

### **2. RAG (Retrieval-Augmented Generation) Pipeline**
- 📚 500+ documents in knowledge base
- 🔎 Semantic search with embeddings
- 🎯 Hybrid retrieval (BM25 + vectors)
- ⚡ Sub-100ms retrieval latency

### **3. Real-Time Analytics Dashboard**
- 📈 Live salary trends
- 🌍 Global job market analysis
- 📊 Career trajectory visualization
- 💼 Company intelligence

### **4. Production Deployment**
- 🐳 Full Docker containerization
- ☁️ Vercel + Render deployment
- 🔄 CI/CD with GitHub Actions
- 📊 Monitoring & error tracking

### **5. Enterprise Security**
- 🔐 OAuth 2.0 + JWT authentication
- 🎫 Role-based access control
- 🔒 Encrypted data at rest & in transit
- 📝 Complete audit logging

---

## 🚀 Quick Start

### **Prerequisites**
- Node.js 18+
- Python 3.11+
- Docker (optional)

### **One-Click Setup (Windows)**
```bash
git clone https://github.com/Abishek2207/TulasiAI.git
cd TulasiAI
./start_dev.bat
```

### **Manual Setup**

**Backend:**
```bash
cd backend
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload --port 10000
```

**Frontend:**
```bash
cd frontend
npm install
cp .env.example .env.local
npm run dev
```

---

## 📋 Environment Configuration

### **Backend (.env)**
```env
DATABASE_URL=postgresql://user:password@localhost:5432/tulasiai
REDIS_URL=redis://localhost:6379
OPENAI_API_KEY=sk-...
SECRET_KEY=your-secret-key
FRONTEND_URL=http://localhost:3000
```

### **Frontend (.env.local)**
```env
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_WS_URL=ws://localhost:8000/ws
```

---

## 📊 Project Structure

```
TulasiAI/
├── backend/              # FastAPI backend
│   ├── app/
│   │   ├── api/routes/   # API endpoints
│   │   ├── models/       # Database models
│   │   ├── schemas/      # Pydantic schemas
│   │   └── services/     # Business logic
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/             # Next.js frontend
│   ├── app/
│   ├── components/
│   ├── hooks/
│   └── package.json
└── docker-compose.yml
```

---

## 🔗 API Documentation

- `POST /api/auth/login` - User authentication
- `POST /api/career/insights` - Get career recommendations
- `POST /api/rag/query` - Query RAG pipeline
- `GET /api/analytics/dashboard` - Get dashboard data

**Full docs:** http://localhost:8000/docs

---

## 🧪 Testing

```bash
# Backend tests
cd backend
pytest --cov=app

# Frontend tests
cd frontend
npm test -- --coverage
```

---

## 🚀 Deployment

**Frontend (Vercel):**
```bash
vercel deploy --prod
```

**Backend (Render/Railway):**
- Connect GitHub repository
- Set environment variables
- Deploy on push

---

## 📄 License

MIT License - see [LICENSE](LICENSE) file

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push and open a PR

---

## 📧 Support

- Email: abishek@tulasiai.in
- GitHub Issues: [Report bugs](https://github.com/Abishek2207/TulasiAI/issues)

---

<div align="center">

**Made with ❤️ by [Abishek R](https://github.com/Abishek2207)**

</div>
