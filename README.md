# 🤖 Production n8n AI Automation & WhatsApp Chatbot Workflows

A curated collection of production-ready **n8n automation workflows**, **WhatsApp Business AI chatbot architectures**, and **RAG lead-generation pipelines** built with OpenAI, Claude, Gemini, and Python (FastAPI / Django).

> 🔗 **Need custom n8n workflows or a 24/7 WhatsApp AI agent for your business?**  
> Explore [Custom AI Automation & Agents](https://shahzaibjaved.me) or book a setup call via [Shahzaib Javed — AI Automation Engineer](https://www.shahzaibjaved.me).

---

## 📦 What's Inside This Repository

| Workflow | Use Case | Tech Stack |
| :--- | :--- | :--- |
| **1. WhatsApp AI Lead & Support Bot** | 24/7 bilingual (English & Roman Urdu) replies, lead qualification, CRM sync, and human handoff. | `n8n` · `WhatsApp Cloud API` · `OpenAI / Gemini` · `PostgreSQL` |
| **2. RAG Business Knowledge Assistant** | Answers customer FAQs accurately from PDFs, pricing sheets, and Notion docs without hallucinations. | `n8n` · `Vector Store` · `Embeddings` · `FastAPI` |
| **3. Automated B2B Lead Enrichment & Outreach** | Captures inbound webhooks, enriches company data, logs to CRM, and triggers personalized follow-ups. | `n8n` · `Webhooks` · `Google Sheets / HubSpot` · `Gmail` |
| **4. Workflow Error Monitor & Alerting** | Catches failed API/LLM executions and sends instant structured alerts to Telegram or WhatsApp. | `n8n Error Trigger` · `Telegram Bot API` |

---

## 🏗️ Architecture Overview (WhatsApp AI Agent)

```text
[WhatsApp User Message]
        │
        ▼
[n8n Webhook Trigger] ──► [Input Validation & Rate Limit]
        │
        ▼
[Intent Router Agent (LLM)]
   ├──► FAQ / Pricing Query ──► [RAG Knowledge Base] ──► [Send Reply]
   ├──► New Sales Lead      ──► [Sync to CRM / DB]   ──► [Notify Sales Team]
   └──► Complex Issue       ──► [Human Handoff Flag] ──► [Alert Agent]
```

---

## 🚀 Quick Start (Self-Hosted n8n)

1. Run n8n locally via Docker or npx:
   ```bash
   npx n8n
   ```
2. Open `http://localhost:5678` in your browser.
3. Import any workflow `.json` file from the `/workflows` folder.
4. Add your credentials (**OpenAI / Gemini API key**, **WhatsApp Business Cloud API token**, and **Webhook URL**).

---

## 🔗 Related Resources & Live Tools

- 💬 **[WhatsApp AI Chatbot & Automation Service](https://shahzaibjaved.me):** End-to-end WhatsApp bot development with CRM sync and human handoff.
- 🧠 **[PromptForges.tech](https://promptforges.tech):** Ready-to-use AI prompts and n8n automation templates.
- ⚙️ **[Custom FastAPI & Django Backends](https://shahzaibjaved.me):** High-speed Python APIs and Playwright scraping pipelines for AI workflows.
- 🎓 **[1-on-1 n8n AI Automation Mentorship](https://shahzaibjaved.me):** Learn how to build and sell production n8n systems.

---

## 👨‍💻 Author

**Shahzaib Javed** — AI Automation Engineer, Python Backend Developer & Local SEO Specialist  
🌐 Website: [www.shahzaibjaved.me](https://www.shahzaibjaved.me) · 📍 Faisalabad, Pakistan · 📱 WhatsApp: [+92 304 9722748](https://wa.me)
