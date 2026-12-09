# Friend (v1 — MIT App Inventor)

> **Your Personal AI Companion App** — Created by **Pranab Mukherjee**  
> **Live Web App (Friend v2):** [friend-web.netlify.app](https://friend-web.netlify.app)

### Why I Built Friend ❓

Friend started as an experiment to create a lightweight AI companion app using **MIT App Inventor** while learning app development and AI interaction systems. Once it outgrew visual blocks, the project evolved into **Friend v2** (kept in a private repository during development) with a Python/FastAPI backend, PostgreSQL database, multi-provider AI routing, and a Flutter frontend.

---

### 🧠 How Friend v1 Works

1. User sends a message
2. Message is processed through the AI model
3. Response is added to the chat UI
4. Chats are stored locally using **TinyDB**
5. Chat history is restored after reopening the app

---

### ✨ v1 Features

- AI chatbot system (`You` / `Friend` message flow)
- Local chat memory using TinyDB
- Text-to-Speech greeting & voice playback
- Microphone input support
- Persistent chats after reopening the app
- Clear chat system
- Clean mobile chat UI & About screen

---

### 📥 v1 Downloads (MIT App Inventor APKs)

- **v1.08** *(Final v1 release)* — [Download FRIEND_AI.apk](https://github.com/Pranab-dev/friend-ai/releases/download/v1.08/FRIEND_AI.apk)
- **v1.07** — [Download FRIEND_AI.apk](https://github.com/Pranab-dev/friend-ai/releases/download/v1.07/FRIEND_AI.apk)
- **v1.06** — [Download FRIEND_AI.apk](https://github.com/Pranab-dev/friend-ai/releases/download/v1.06/FRIEND_AI.apk)
- **v1.05** — [Download FRIEND_AI.apk](https://github.com/Pranab-dev/friend-ai/releases/download/v1.05/FRIEND_AI.apk)
- **v1.04** — [Download Friend_Ai.apk](https://github.com/Pranab-dev/friend-ai/releases/download/v1.04/Friend_Ai.apk)
- **v1.03** — [Download Friend_Ai.apk](https://github.com/Pranab-dev/friend-ai/releases/download/v1.03/Friend_Ai.apk)
- **v1.02** — [Download Friend_Ai.apk](https://github.com/Pranab-dev/friend-ai/releases/download/v1.02/Friend_Ai.apk)
- **v1.01** — [Download Friend_Ai.apk](https://github.com/Pranab-dev/friend-ai/releases/download/v1.01/Friend_Ai.apk)

---

### 📱 v1 Screenshots

#### Main Chat Screen
![Main Chat](screenshots/chat.jpg)

#### About Screen
![About](screenshots/about.jpg)

---

### 🧰 Built With (v1 vs v2)

| Layer | Friend v1 (This Repo) | Friend v2 (Private Repo / Live Web) |
| :--- | :--- | :--- |
| **Frontend** | MIT App Inventor (Android) | Flutter (Web on Netlify + Android APK) |
| **Backend** | Client-side blocks | Python, FastAPI, Uvicorn (Render) |
| **Database & Memory** | Local TinyDB | PostgreSQL (Neon), SQLAlchemy, Alembic + AI long-term memory |
| **AI Routing** | Single Gemini API integration | Multi-provider failover (Groq, Gemini, NVIDIA NIM, OpenRouter) + SSE streaming |
| **Accounts & Safety** | Single local device | Email/OTP auth, guest conversations, DPDP compliance, moderation & `/backend-admin` |

---

### 🚧 v1 Limitations

- Free API plan limits
- Visual block constraints in MIT App Inventor
- Local-only experimental memory (`TinyDB`)

---

### ⚠️ Known Issues (v1)

- None tracked as of `v1.08` testing (feel free to open an issue if you test an older APK).

---

### 🚀 Evolution to Friend v2 (Completed Milestones)

Early ideas from the v1 roadmap have been built out in **Friend v2** (private source repository, live at [friend-web.netlify.app](https://friend-web.netlify.app)):
- [x] Persistent cloud AI memory with automatic extraction & Settings management
- [x] Rich Markdown rendering, syntax-highlighted code blocks, and adaptive 4-tier responsive UI (Mobile, Tablet, Laptop, Computer)
- [x] Multi-provider AI routing with automatic failover and response modes (`Auto`, `Productive`, `Friendly`, `Deep Dive`)
- [x] Real-time SSE token streaming with `Stop Generation` and `Answer Now` controls
- [x] Full authentication (username/email + password, email OTP, persistent reload sessions) and multi-conversation guest mode

---

### 📜 Changelog

See [`CHANGELOG.md`](CHANGELOG.md) for v1 version history.
