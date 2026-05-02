<img width="1539" height="595" alt="image" src="https://github.com/user-attachments/assets/6c93070f-9088-4dd5-b2e9-9d4df39a6b94" />
## 📌 Title
AI-Powered LinkedIn Job Automation & Resume Optimization

---

## 📖 Overview
This project automates the end-to-end job application workflow using AI and n8n.

It:
- Scrapes LinkedIn job postings
- Evaluates job fit using AI
- Enhances resumes based on job descriptions
- Generates formatted HTML resumes
- Sends notifications via Telegram

---

## ⚙️ Workflow Architecture
1. Schedule Trigger → Runs periodically  
2. HTTP Request → Fetch LinkedIn jobs (Apify)  
3. Limit → Control job volume  
4. AI Model → Job fit evaluation  
5. Filter → Keep only relevant jobs (Decision = Yes)  
6. AI Agent → Resume enhancement  
7. JavaScript → Clean & structure HTML  
8. Document Node → Generate resume  
9. Telegram → Send output  

---

## 🧠 What I Learned
- Building AI agents using structured system prompts  
- Prompt optimization for low token usage  
- Workflow automation with n8n  
- Parsing and structuring AI outputs (JSON + HTML)  
- Integrating APIs (OpenAI, Apify, Telegram)  
- Resume optimization using ATS-friendly strategies  
- Debugging and handling inconsistent AI outputs  

---

## 🛠️ Tech Stack
- n8n (Workflow Automation)
- OpenAI / LLM APIs
- JavaScript (Code Node)
- HTML/CSS (Resume Formatting)
- Apify (LinkedIn Scraper)
- Telegram API

---

## 📸 Workflow Screenshot
(Add your screenshot here)

---

## 📂 Features
- ✅ AI Job Fit Scoring  
- ✅ Resume Tailoring per Job  
- ✅ HTML Resume Generation  
- ✅ Automated Notifications  
- ✅ End-to-End Pipeline  

---

## 🔥 Future Improvements
- Add ATS score prediction  
- Multi-resume versioning  
- Auto job apply bot  
- Dashboard for tracking applications  

---

# 🤖 SYSTEM PROMPT (Optimized for Your Project)

## 1️⃣ Job Fit Evaluation Agent

```markdown
You are a Job Fit Evaluator.

Input:
- Job Description
- Resume

Task:
- Score match (0–100)
- Return decision (Yes/No)

Output ONLY JSON:
{
  "decision": "<Yes|No>",
  "score": <number>
}
