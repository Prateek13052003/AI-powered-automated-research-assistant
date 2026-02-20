---

# 🤖 AI Research Automation System
---
An end-to-end **AI-powered multi-agent research system** that automatically:

* Plans structured web searches
* Collects and summarizes information
* Generates detailed research reports
* Converts reports into HTML
* Sends them via email

This project demonstrates advanced **AI agent orchestration, async workflows, and automation pipelines**.

---

## 🚀 Features

✅ Intelligent research planning using AI
✅ Automated web search integration
✅ Structured summarization
✅ 1000+ word professional report generation
✅ HTML email formatting
✅ Email delivery via SendGrid
✅ Async execution pipeline
✅ Modular multi-agent architecture

---

## 🏗️ Architecture

```
User Query
    ↓
Planner Agent
    ↓
Search Agent
    ↓
Writer Agent
    ↓
Email Agent
    ↓
Final Report Delivered
```

Each agent has a dedicated responsibility:

* **Planner Agent** → Breaks the query into structured web searches
* **Search Agent** → Fetches and summarizes online data
* **Writer Agent** → Creates a detailed research report
* **Email Agent** → Converts report to HTML and sends via email

---

## 🛠️ Tech Stack

* Python 3.9+
* OpenAI Agents SDK
* Pydantic (Structured Outputs)
* Asyncio
* SendGrid API
* WebSearchTool

---

## 📦 Installation

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/yourusername/your-repo-name.git
cd your-repo-name
```

### 2️⃣ Create Virtual Environment

```bash
python -m venv venv
source venv/bin/activate   # Mac/Linux
venv\Scripts\activate      # Windows
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 Environment Variables

Create a `.env` file:

```
OPENAI_API_KEY=your_openai_key
SENDGRID_API_KEY=your_sendgrid_key
SENDER_EMAIL=your_verified_sender_email
```

---

## ▶️ Run the Project

```bash
python main.py
```

Then enter your research query.

The system will:

1. Plan the research
2. Perform searches
3. Generate a report
4. Send the report to your email

---

## 📄 Example Use Case

**Input:**

> "Impact of AI on Healthcare in 2026"

**Output:**

* Structured web research
* Professional 1000+ word analysis
* HTML formatted email report

---

## 🎯 Learning Outcomes

This project demonstrates:

* Multi-agent AI design
* AI workflow orchestration
* Async programming in Python
* Structured data modeling
* Automated report generation
* Production-style system architecture

---

## 🔒 Future Improvements

* Add database logging
* Add frontend dashboard
* Add PDF export
* Add scheduling automation
* Deploy to cloud (AWS / GCP / Azure)

---

