# Hi, I'm Anuj Sambre(Thorium) 👋

Final-year student building full-stack and AI-integrated applications, working toward a career spanning data analysis, AI engineering, and full-stack development.

## 🚀 What I Build

### 🧠 CogniLoad — Cognitive Load Detection
A native desktop app (originally FastAPI/PostgreSQL, migrated to Tauri 2) that detects cognitive load from behavioral input signals.
- React frontend + Rust (Tauri) backend + SQLite
- Python sidecar (pynput) for behavior collection, bundled as a standalone `.exe` via PyInstaller
- ML inference sidecar using a scikit-learn model (joblib/ONNX), 17 behavioral features, classifying load as low/medium/high
- JWT-based auth (access + refresh tokens), fully packaged as a single Windows installer

### 🎮 PlayLink — Android-to-Windows Wireless Gamepad
Turns an Android phone into a wireless Xbox-style controller for a Windows PC — a full real-time client/server system, not a toy demo.
- **PC Host:** WPF + ASP.NET Core Kestrel (C#), ViGEmBus virtual controller driver, WebSocket input + UDP discovery
- **Android Client:** Kotlin, Jetpack Compose, OkHttp WebSocket, CameraX QR pairing, Hilt DI
- Features: rumble/haptic feedback, battery reporting, latency display, configurable input rate & trigger mode, persistent known-device history, reconnect handling
- Tested with NSubstitute + xUnit; shipped under GPLv3 with a full README covering architecture, protocol, and setup
- No Bluetooth/cloud/USB dependency — works with any Xbox-compatible game out of the box

### 🍽️ RecipeAI
AI-powered recipe recommendations based on what's in your pantry.
- **Recipe Finder:** pick ingredients, cuisine & location → a LightGBM model ranks recipes by predicted popularity
- **Chef AI:** four-mode assistant (Q&A, improve a recipe, generate from scratch, write descriptions) powered by Groq (LLaMA 3.3 70B)
- Auth, saved recipes, and search history via Supabase (PostgreSQL + Row Level Security)
- Three-service architecture: Next.js 14 frontend (Vercel) + stateless Flask ML backend (Render) + Supabase (data/auth)

## 🛠️ Tech Stack
**Frontend:** React, Next.js, Vite, Jetpack Compose<br>
**Backend:** Node.js, Express, FastAPI, Flask, ASP.NET Core, Rust (Tauri)<br>
**Database:** MySQL, PostgreSQL, SQLite, Supabase<br>
**AI/ML:** OpenAI API, Groq (LLaMA 3.3), Ollama, LightGBM, scikit-learn, PyTorch, TensorFlow<br>
**Other:** Redis, Celery, JWT, Socket.io, WebSockets<br>

## 📈 Currently
Sharpening DSA fundamentals and deepening ML/LLM knowledge on the path to AI engineering.

## 📫 Reach me

<p align="left">
  <a href="mailto:anujsambre123@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  <a href="https://www.linkedin.com/in/anuj-sambre-b33453226/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://github.com/anuj-th90" target="_blank">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
  <a href="https://myweb-two-roan.vercel.app/" target="_blank">
    <img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/>
  </a>
</p>
