<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,45:4F46E5,100:06B6D4&height=220&section=header&text=InterVia&fontSize=70&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=AI-Powered%20Interview%20Simulator%20%7C%20GPTeam%202026&descAlignY=58&descSize=19" width="100%" alt="InterVia Banner" />

<a href="https://github.com/InterVia-Org">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=22&duration=2800&pause=900&color=4F46E5&center=true&vCenter=true&width=780&height=50&lines=Welcome+Home,+GPTeam+Legends!;Where+AI+Meets+Real-World+Interview+Mastery;UI%2FUX+%2B+Backend+%2B+AI+%2B+Web+%2B+Flutter+%3D+Dream+Squad;Tanta+University+%E2%80%A2+Faculty+of+Computers+%26+Information" alt="Typing Animation" />
</a>

<br />

![UI/UX Design](https://img.shields.io/badge/UI%2FUX_Design-F24E1E?style=for-the-badge&logo=figma&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Python RAG](https://img.shields.io/badge/Python_RAG-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Web Client](https://img.shields.io/badge/Web_Client-0EA5E9?style=for-the-badge&logo=html5&logoColor=white)

<br />

**Graduation Project** • Faculty of Computers and Information, Tanta University  
**Supervised by:** Dr. Aida Nasr • **Squad:** `GPTeam`

</div>

---

## 🎉 أهلاً بأجمد تيم في الدفعة — Welcome Aboard, GPTeam!

<div dir="rtl">

أهلاً يا أبطال **InterVia**! 🚀✨  
نورتوا بيت مشروع التخرج الرسمي بتاعنا — هنا المكان اللي هنحول فيه القهوة والكود والضحك لـ **أقوى AI Interview Simulator** بإذن الله! 😎☕

إحنا **تيم فرفوش بس الكود بتاعنا مبيهزرش** 😄🔥، وعشان نطلع مشروع يشرّفنا يوم المناقشة قدام **د/ عايدة نصر** وبأعلى جودة ممكنة، كل فرقة ليها مساحتها وبتبدع فيها بأريحية تامة:

- 🎨 **UI/UX Squad:** الفنانين اللي بيرسموا روح المشروع وتجربة المستخدم الشيك قبل ما نكتب أول سطر كود.
- ⚙️ **Backend Squad:** عمود السيرفر والمعماريات النضيفة والـ APIs اللي بتربط الدنيا ببعضها.
- 🧠 **AI Squad:** العقل المدبر وراء أسئلة الـ RAG والتقييم الذكي وتحويل الصوت.
- 💻 **Frontend Squad:** الواجهة الشيك والتجربة السلسة اللي هتبهر أي مستخدم من أول نظرة.
- 📱 **Flutter Squad:** قوة الموبايل في جيب كل متقدم جاهز يتمرن في أي وقت ومن أي مكان.

📌 **افتكروا دايماً:** ريبو `project-docs` هو **"ترابيزة القهوة المشتركة"** بتاعتنا — كل الـ API Contracts والاتفاقات محطوطة فيه عشان نشتغل بالتوازي من غير ما حد يعطّل التاني أو يدخل في شغل غيره. يلا بينا نكسر الدنيا يا شباب! 💪🌟

</div>

---

## ✨ About InterVia

> InterVia is an AI-powered interview simulator designed to help job seekers prepare for job interviews and improve their skills. Users can select a job position and experience level, then answer HR and behavioral questions, along with a limited number of technical questions for selected career tracks, through text or voice. The system analyzes and evaluates responses using AI techniques, providing scores and feedback to highlight strengths and areas for improvement.

- 🎯 **Smart HR & Technical Interviews:** Tailored to job track, experience level, and interview duration.
- 🎙️ **Flexible Voice & Text Modes:** Practice answering naturally via text or recorded audio.
- 🧠 **RAG-Grounded AI Engine:** Combines curated dataset retrieval with controlled LLM generation to avoid generic or repetitive questions.
- 📊 **Actionable Scoring & Feedback:** Evaluates responses to spotlight strengths and guide targeted improvements.

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    FE["Web Client (Frontend)"] -->|"REST API + JWT"| BE["ASP.NET Core Backend API"]
    MOB["Mobile App (Flutter)"] -->|"REST API + JWT"| BE
    BE -->|"EF Core"| DB[("SQL Server Database")]
    BE -->|"Internal HTTP / REST"| AI["Python FastAPI AI Service"]
    AI -->|"Local Embeddings"| RAG["HR RAG Index (MiniLM)"]
    AI -->|"LLM & Future Modules"| LLM["Groq LLM + Future Whisper / Eval"]

    classDef client fill:#0EA5E9,stroke:#0284C7,color:#FFFFFF,stroke-width:2px
    classDef backend fill:#4F46E5,stroke:#3730A3,color:#FFFFFF,stroke-width:2px
    classDef database fill:#D97706,stroke:#B45309,color:#FFFFFF,stroke-width:2px
    classDef ai fill:#10B981,stroke:#047857,color:#FFFFFF,stroke-width:2px
    classDef llm fill:#F97316,stroke:#C2410C,color:#FFFFFF,stroke-width:2px

    class FE,MOB client
    class BE backend
    class DB database
    class AI,RAG ai
    class LLM llm
```

---

## 🚀 Our Squads & Repositories

| Repository | Tech Stack | Owning Squad | Purpose |
|---|---|---|---|
| 📚 [project-docs](https://github.com/InterVia-Org/project-docs) | `Markdown` / `Mermaid` | All Squads 🌟 | API contracts, architecture guidelines, and shared cross-team specifications |
| ⚙️ [backend-api](https://github.com/InterVia-Org/backend-api) | `ASP.NET Core` + `SQL Server` | Backend Squad ⚙️ | Authentication, interview lifecycle, catalog management, audio storage, and AI orchestration |
| 🧠 [ai-service](https://github.com/InterVia-Org/ai-service) | `Python` + `FastAPI` + `RAG` | AI Squad 🧠 | HR/Tech question retrieval & generation, TTS, and upcoming STT/evaluation |
| 💻 [frontend-app](https://github.com/InterVia-Org/frontend-app) | `Web Client` | Frontend Squad 💻 | Web user interface, interview session flow, audio recording, and feedback display |
| 📱 [mobile-app](https://github.com/InterVia-Org/mobile-app) | `Flutter` (`Dart`) | Mobile Squad 📱 | Cross-platform mobile interview app, audio recording, and feedback display |
| 🎨 UI/UX Design ([project-docs](https://github.com/InterVia-Org/project-docs)) | `Figma` / `Design System` | UI/UX Squad 🎨 | User flows, wireframes, design system, and interactive prototypes for Web & Flutter |

---

## 🗺️ Roadmap & Milestones

| Phase | Scope & Deliverables | Status |
|---|---|---|
| **Phase 1 (MVP)** | User Registration & Login (JWT), Interview Configuration (Track, Experience, Duration, Voice/Text modes), HR RAG Question Generation (3 Fixed + N RAG), Text/Voice Answer Capture, Session Timer & Lifecycle (`UC01`–`UC06`) | ![In Progress](https://img.shields.io/badge/Status-In_Progress-4F46E5?style=flat-square) |
| **Phase 2 (Next Milestone)** | Selected Technical Career Tracks, Whisper Speech-to-Text (STT), AI Answer Evaluation, Scoring & Actionable Feedback, Dynamic Follow-up Questions, Final Interview Report | ![Up Next](https://img.shields.io/badge/Status-Up_Next-06B6D4?style=flat-square) |

---

## 🤝 How We Roll (قواعدنا البسيطة)

1. 📜 **Contract-First in `project-docs`:** Any API or schema change gets documented and agreed upon in `project-docs` first so nobody gets blocked.
2. 🌿 **Feature Branches + PRs:** Keep `main` clean and stable — build on feature branches and merge cleanly via Pull Requests.
3. 🎉 **Have Fun & Ship Awesome Stuff:** Help each other out, ask questions early, celebrate small wins, and enjoy building our graduation project together!

---

<div align="center">

**Built with ❤️, ☕, and Good Vibes by GPTeam — Tanta University**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:06B6D4,55:4F46E5,100:0F172A&height=120&section=footer" width="100%" alt="InterVia Footer" />

</div>
