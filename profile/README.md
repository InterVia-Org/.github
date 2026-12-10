# InterVia — AI-Powered Interview Simulator

**Graduation Project** | Faculty of Computers and Information, Tanta University  
**Supervisor:** Dr. Aida Nasr | **Team:** GPTeam

---

## Project Abstract

> InterVia is an AI-powered interview simulator designed to help job seekers prepare for job interviews and improve their skills. Users can select a job position and experience level, then answer HR and behavioral questions, along with a limited number of technical questions for selected career tracks, through text or voice. The system analyzes and evaluates responses using AI techniques, providing scores and feedback to highlight strengths and areas for improvement.

---

## System Architecture

```mermaid
flowchart LR
    FE["Web Client (Frontend)"] -->|"REST API + JWT"| BE["ASP.NET Core Backend API"]
    MOB["Mobile App (Flutter)"] -->|"REST API + JWT"| BE
    BE -->|"EF Core"| DB[("SQL Server Database")]
    BE -->|"Internal HTTP / REST"| AI["Python FastAPI AI Service"]
    AI -->|"Local Embeddings"| RAG["HR RAG Index (MiniLM)"]
    AI -->|"LLM & Future Modules"| LLM["Groq LLM + Future Whisper / Eval"]
```

---

## Repositories

| Repository | Tech Stack | Owning Team | Purpose |
|---|---|---|---|
| [project-docs](https://github.com/InterVia-Org/project-docs) | Markdown / Mermaid | All Teams | API contracts, architecture design, database ERD, and shared specifications |
| [backend-api](https://github.com/InterVia-Org/backend-api) | ASP.NET Core + SQL Server | Backend Team | Auth, interview lifecycle, catalog management, audio storage, and AI orchestration |
| [ai-service](https://github.com/InterVia-Org/ai-service) | Python + FastAPI + RAG | AI Team | HR/Tech question retrieval & generation, TTS, and upcoming STT/evaluation |
| [frontend-app](https://github.com/InterVia-Org/frontend-app) | Web Client | Frontend Team | Web user interface, interview session flow, audio recording, and feedback display |
| [mobile-app](https://github.com/InterVia-Org/mobile-app) | Flutter (Dart) | Mobile Team | Cross-platform mobile interview app, audio recording, and feedback display |

---

## Roadmap

| Phase | Scope & Deliverables | Status |
|---|---|---|
| **Phase 1 (MVP)** | User Registration & Login (JWT), Interview Configuration (Track, Experience, Duration, Voice/Text modes), HR RAG Question Generation (3 Fixed + N RAG), Text/Voice Answer Capture, Session Timer & Lifecycle (`UC01`–`UC06`) | In Progress |
| **Phase 2 (Next Milestone)** | Selected Technical Career Tracks, Whisper Speech-to-Text (STT), AI Answer Evaluation, Scoring & Actionable Feedback, Dynamic Follow-up Questions, Final Interview Report | Planned |
