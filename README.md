# InterviewAce AI 🚀
### An AI-powered Interview Preparation Assistant

Built using **Langflow** and **IBM watsonx.ai (Granite)**
**AICTE IBM SkillsBuild University Engagement 2026 — Problem Statement #22**

---

InterviewAce AI helps students, freshers, and professionals prepare for job interviews through an interactive and personalized conversation. The assistant collects user information, understands career goals, and provides tailored interview guidance and mock interview support.

---

## ✨ Features

- 👋 Friendly conversational interface
- 📋 Step-by-step user profile collection
- 🎯 Personalized interview preparation
- 💻 Technical interview guidance
- 🤝 HR and behavioral interview support
- 🧠 Context-aware conversation memory
- 🎤 Interactive mock interview mode
- 📈 Constructive feedback and confidence building

---

## 🏗️ Project Architecture

```text
Chat Input
     │
     ▼
 InterviewAce AI Agent (IBM Granite via watsonx.ai)
     │
     ▼
 Chat Output
```

The AI Agent is powered by **IBM watsonx.ai** foundation models and orchestrated using **Langflow**.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Langflow | Visual agent pipeline builder |
| IBM watsonx.ai | LLM API hosting |
| IBM Granite | Foundation model for Q&A generation |
| IBM Cloud Lite | Free cloud infrastructure |
| LangChain IBM | IBM model integration |
| Python Dotenv | Secure credential management |

---

## 📂 Project Structure

```text
InterviewAce-AI/
│
├── flow/
│   └── InterviewAce-AI.json        ← Import this into Langflow
│
├── screenshots/
│   ├── 01-agent-home.png
│   ├── 02-langflow-canvas.png
│   ├── 03-playground-start.png
│   ├── 04-user-interaction.png
│   └── 05-final-demo.png
│
├── .env.example                    ← Copy this to .env and fill credentials
├── .gitignore
├── requirements.txt
└── README.md
```

---

## ⚙️ Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/InterviewAce-AI.git
cd InterviewAce-AI
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file based on `.env.example`:

```env
WATSONX_API_KEY=your_ibm_api_key_here
WATSONX_PROJECT_ID=your_project_id_here
WATSONX_ENDPOINT=https://au-syd.ml.cloud.ibm.com
WATSONX_MODEL=ibm/granite-8b-code-instruct
```

> ⚠️ **Never upload your real `.env` file or API keys to GitHub.**

### 4. Run Langflow

```bash
langflow run
```

### 5. Open your browser

```
http://localhost:7860
```

### 6. Import the flow

Go to Langflow → New Flow → Import → select `flow/InterviewAce-AI.json`

### 7. Configure credentials

In the Agent node → paste your IBM API Key, Project ID, and Endpoint.

### 8. Start chatting

Click **Playground** → start your interview preparation!

---

## 💬 Sample Conversation

**User:**
> Hi, I want to prepare for a Python Developer interview.

**InterviewAce AI:**
> Hello! I'd be happy to help you prepare for a Python Developer interview.
> First, what is your name?

**User:**
> Sri

**InterviewAce AI:**
> Nice to meet you, Sri! What is your experience level — are you a fresher, or do you have prior experience as a Python Developer?

---

## 🎯 Use Cases

- 🎓 Campus Placements
- 💼 Internship Preparation
- 💻 Technical Interview Practice
- 🤝 HR Interview Preparation
- 🧭 Career Guidance
- 🎤 Mock Interview Sessions

---

## 🔒 Security

- API keys are stored locally using environment variables
- `.env` is excluded via `.gitignore`
- Only `.env.example` is committed for reference

---

## 📸 Screenshots

The `screenshots/` folder contains:

| File | Description |
|------|-------------|
| 01-agent-home.png | Langflow canvas with full flow |
| 02-langflow-canvas.png | Agent node configuration |
| 03-playground-start.png | Playground chat interface |
| 04-user-interaction.png | Live sample conversation |
| 05-final-demo.png | Complete working demo |

---

## 🌟 Future Enhancements

- [ ] Resume analysis and feedback
- [ ] Company-specific interview preparation
- [ ] Speech-based mock interviews
- [ ] Performance scoring dashboard
- [ ] Multi-role interview support
- [ ] Exportable interview preparation reports

---

## 👨‍💻 Author

**Nanda GunaSri**
B.Tech – Computer Science Engineering
Mohan Babu University

AICTE IBM SkillsBuild University Engagement 2026

---

## 📄 License

This project is created for educational and learning purposes as part of the AICTE IBM SkillsBuild 2026 program.

---

*Built with ❤️ using Langflow + IBM watsonx.ai*