# 🤖 White-Label AI Chatbot Framework

> A reusable, production-ready AI chatbot framework built with **FastAPI** and **Google Gemini**, designed to deploy branded AI chatbots for multiple companies using a single codebase.

![Python](https://img.shields.io/badge/Python-3.11+-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-Framework-009688)
![Gemini](https://img.shields.io/badge/Google-Gemini-orange)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📌 Overview

This project is a **White-Label AI Chatbot Framework** that allows organizations to deploy AI-powered chatbots for multiple companies without modifying the backend code.

Each company has its own:

- 🎨 Branding
- 📚 Knowledge Base
- 💬 Welcome Message
- 🏢 Company Information

The chatbot dynamically loads the selected company's configuration using the `COMPANY_CODE` environment variable.

---

# ✨ Features

- 🏢 White-Label Architecture
- 🤖 Google Gemini Integration
- 🎨 Dynamic Theme Loading
- 📚 Company Knowledge Base
- 🚫 Anti-Hallucination Prompting
- ⚙️ Environment-based Configuration
- 🧩 Modular AI Provider Architecture
- 📝 Automatic Company Template Generator
- 📜 Logging & Error Handling
- 🔄 Easily Extendable

---

# 🌐 Live Demo

🚀 **Deployed Application**

🔗 https://white-label-chatbot-framework.onrender.com


The chatbot is deployed on cloud infrastructure and dynamically serves company-specific AI assistants based on configuration.

---

# 🏗️ Architecture

```
                    User
                      │
                      ▼
        HTML / CSS / JavaScript UI
                      │
                      ▼
              FastAPI Backend
                      │
                      ▼
              Company Loader
          ┌───────────┴───────────┐
          ▼                       ▼
     Theme Loader         Knowledge Loader
          │                       │
          └───────────┬───────────┘
                      ▼
              Prompt Manager
                      │
                      ▼
             AI Provider Layer
                      │
                      ▼
             Google Gemini API
                      │
                      ▼
                 AI Response
```

---

# 📂 Project Structure

```
chatbot-template/

│── app.py
│── config.py
│── requirements.txt
│── .env.example
│── .python-version

├── chatbot/
│   ├── ai_provider.py
│   ├── gemini_provider.py
│   ├── prompt_manager.py
│   ├── knowledge_loader.py
│   ├── company_loader.py
│   ├── routes.py
│   └── utils.py

├── companies/
│   └── demo/
│       ├── theme.py
│       └── data/
│           └── company_data.txt

├── scripts/
│   └── create_company.py

├── templates/
│   └── index.html

├── static/
│   ├── css/
│   ├── js/
│   └── images/

└── logs/
```

---

# 🏢 White-Label Company Structure

Each company has its own folder.

```
companies/

designerhub/
│── theme.py
└── data/
    └── company_data.txt

company2/
│── theme.py
└── data/
    └── company_data.txt

company3/
│── theme.py
└── data/
    └── company_data.txt
```

Adding a new company does **not require backend changes.**

---

# 🚀 Installation

## Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/white-label-chatbot-framework.git

cd white-label-chatbot-framework
```

---

## Create Virtual Environment

```bash
python -m venv venv
```

Windows

```bash
venv\Scripts\activate
```

Linux/Mac

```bash
source venv/bin/activate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

# ⚙️ Environment Configuration

Create a `.env` file.

```
COMPANY_CODE=demo

AI_PROVIDER=gemini

GEMINI_API_KEY=YOUR_API_KEY

HOST=0.0.0.0

PORT=8000

DEBUG=true
```

---

# ▶️ Run Project

```bash
uvicorn app:app --reload
```

Open

```
http://localhost:8000
```

---

# 🤖 How It Works

```
User asks question
        │
        ▼
Company Loader
        │
        ▼
Load Theme
        │
        ▼
Load Company Knowledge
        │
        ▼
Prompt Manager
        │
        ▼
Google Gemini API
        │
        ▼
Response Returned
```

---

# 🧠 Anti-Hallucination

The chatbot is instructed to:

- Answer only from company knowledge
- Never invent company information
- Reject unrelated questions
- Politely respond when information is unavailable

This ensures reliable and company-specific responses.

---

# 📚 REST APIs

## POST `/chat`

### Request

```json
{
    "message":"Who is your CEO?"
}
```

### Response

```json
{
    "response":"The CEO is ..."
}
```

---

## GET `/theme`

Returns the active company's branding configuration.

---

## GET `/health`

```json
{
    "status":"ok",
    "company":"demo"
}
```

---

# ➕ Create a New Company

Generate a new company in seconds.

```bash
python scripts/create_company.py acme "Acme Corporation"
```

Generated Structure

```
companies/

acme/
│── theme.py
└── data/
    └── company_data.txt
```

Update

- Theme
- Colors
- Logo
- Company Information

Set

```
COMPANY_CODE=acme
```

Restart the application.

Done.

---

# 🔌 Supported AI Providers

Current

- ✅ Google Gemini

Future Ready

- OpenAI
- Claude
- Azure OpenAI
- Ollama
- DeepSeek
- Llama

The provider architecture is modular, allowing new AI services to be integrated with minimal changes.

---

# 📖 Future Enhancements

- PDF Knowledge Base
- Word Document Support
- Excel Support
- Website Crawling
- Vector Database (RAG)
- OpenAI Integration
- Claude Integration
- Conversation History
- Admin Dashboard
- Analytics Dashboard
- Authentication
- Multi-Tenant Deployment
- Embeddable Chat Widget
- Docker Support
- Kubernetes Deployment

---

# 🛠 Tech Stack

| Technology | Usage |
|------------|-------|
| Python | Backend |
| FastAPI | REST API |
| Google Gemini | AI Model |
| HTML | Frontend |
| CSS | Styling |
| JavaScript | Client Logic |
| Uvicorn | ASGI Server |
| python-dotenv | Environment Variables |

---

# 📸 Screenshots

> Add screenshots here.

```
docs/

home.png

chatbot.png

theme.png
```

---

# 🤝 Contributing

Contributions are welcome.

1. Fork the repository

2. Create a feature branch

3. Commit your changes

4. Push to GitHub

5. Open a Pull Request

---

# 📄 License

This project is licensed under the MIT License.

---

# 👩‍💻 Author

**Sakshi Srivastava**

MCA | AI & Data Science Enthusiast

GitHub: https://github.com/Sakshi-Srivastava19

LinkedIn: https://www.linkedin.com/in/sakshi-srivastava-59a3b3313/

---

## ⭐ If you found this project useful, don't forget to Star the repository!