# Hi, I'm Praneeth Kumar Ediguttu 👋

**AI Engineer · Full-Stack Developer** · 4+ years shipping production apps across Python and Node.js backends and React/Next.js frontends. I build GenAI systems (RAG pipelines, LangGraph agents, MCP tool integrations) and fault-tolerant workflows on AWS and Google Cloud.

📍 Bengaluru, India · 📫 praneethrms04@gmail.com · [LinkedIn](https://www.linkedin.com/in/praneethkumar481158186/) · [Portfolio](https://praneethkumarediguttu.netlify.app/)

---

### 🛠️ Tech Stack

**AI / LLM** &nbsp;
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langgraph&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat&logo=modelcontextprotocol&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat&logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat&logo=googlegemini&logoColor=white)
![Bedrock](https://img.shields.io/badge/Amazon_Bedrock-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat&logo=pinecone&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat&logo=meta&logoColor=white)
![LangSmith](https://img.shields.io/badge/LangSmith-1C3C3C?style=flat&logo=langchain&logoColor=white)

**Frontend** &nbsp;
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Redux](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=flat&logo=redux&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=flat&logo=reactquery&logoColor=white)

**Backend & Data** &nbsp;
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)

**Cloud & DevOps** &nbsp;
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat&logo=googlecloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white)

---

### 💼 Experience

| Role | Highlights |
|---|---|
| **SDE II · Incresco Technology Solutions**<br>Oct 2026 – Dec 2026 | Full-stack on a newsroom and media-licensing platform for a Swiss news agency (Django, PostgreSQL + pgvector, Next.js, Google Cloud)<br>• Image-embedding service powering "similar images" search, deployed with Terraform<br>• Resumable, idempotent archive-import job running hourly on Cloud Run<br>• Playwright E2E specs in CI and Salesforce CDC sync hardening |
| **Software Developer · JaaGa.AI**<br>Jun 2023 – Sep 2026 | • Python/FastAPI GenAI service on AWS ECS Fargate: RAG (LangChain, Bedrock, Gemini, FAISS) over legal property documents, with async ingestion on Lambda + SQS<br>• LangGraph multi-agent property-audit workflow with MCP tools and human-in-the-loop approval<br>• Production observability and security: LangSmith, CloudWatch, least-privilege IAM, KMS, PII guardrails<br>• 3 production React/TypeScript apps and in-browser PDF/DOCX tooling (Fabric.js) |
| **Frontend Developer · Stareout Games**<br>Sep 2022 – Apr 2023 | • Responsive React and Tailwind interfaces built from a reusable component library<br>• Debounced search that cut unnecessary API calls by 25% |

---

### 🚀 Featured Projects

| Project | What it does | Stack |
|---|---|---|
| **[Agentic AI Chatbot](https://github.com/praneethkumar0045/agentic-chatbot)** | LangGraph chat assistant with tool calling (calculator, Tavily web search) and SSE streaming. JWT auth with rotating refresh tokens and per-user conversation history. | FastAPI · LangGraph · Gemini · PostgreSQL · Next.js |
| **[TripMate AI](https://github.com/praneethkumar0045/trip-mate)** | Turns a free-text travel request into a draft trip plan through a LangGraph workflow with human approve/revise review. Uses flight, geocoding and weather tools plus an MCP budget service. | FastAPI · LangGraph · Groq · MCP |
| **[Medical AI Chatbot](https://github.com/praneethkumar0045/medical-chatbot)** | RAG assistant that answers only from medical guideline PDFs, with source citations. Declines when retrieval confidence is low, and a safety layer handles emergencies and refuses diagnosis requests. | FastAPI · LangChain · Pinecone · PostgreSQL · Next.js |
| **[BitsTrade](https://bitstrade.in)** (live) | Real-time, keyboard-driven options trading terminal with WebSocket market data, multi-broker sync (Zerodha, Upstox), auto-hedging and a Gemini-powered GenAI integration. | React · TypeScript · WebSockets · Node.js · Python |

---

### 📊 GitHub Stats

![Praneeth's GitHub stats](https://github-readme-stats.vercel.app/api?username=praneethrms04&show_icons=true&hide_border=true&count_private=true)

🤝 *Open to AI Engineer, GenAI Developer and Full-Stack Developer roles.*
