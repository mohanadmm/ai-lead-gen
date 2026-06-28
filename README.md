# 🤖 AI Lead Generation System

A fully automated lead generation and outreach pipeline powered by **Groq AI (LLaMA 3.3 70B)**. Capture leads, auto-score them, generate personalized messages, and log everything to a CRM — all from a single HTML file, no server required.

![Demo](https://img.shields.io/badge/Status-Live-brightgreen) ![HTML](https://img.shields.io/badge/HTML-Single%20File-blue) ![Groq](https://img.shields.io/badge/AI-Groq%20LLaMA%203.3-orange)

---

## ✨ Features

- 📥 **Lead capture form** — name, company, email, WhatsApp, industry, source, pain point
- 🔍 **Auto scoring** — leads scored 0–100% based on data quality and source
- 🤖 **AI outreach** — personalized messages generated via Groq API (LLaMA 3.3 70B)
- ✉️ **Multi-channel** — WhatsApp, Email, or LinkedIn DM messages
- 📋 **CRM activity log** — full timestamped history of every action
- ⚡ **No install needed** — runs as a single `.html` file in any browser

---

## 🚀 Quick Start

### 1. Get a free Groq API key
Go to [console.groq.com](https://console.groq.com) → API Keys → Create Key  
Your key will start with `gsk_...`

### 2. Open the app
```bash
# Option A: just double-click index.html in your browser

# Option B: serve locally
npx serve .
# or
python -m http.server 8080
```

### 3. Paste your key
Enter your `gsk_...` key in the top-right field. The dot turns green when valid.

### 4. Capture a lead & generate a message
Use the sidebar to go through the pipeline:
1. **Capture lead** → fill form or use a sample
2. **Lead pipeline** → see score and status
3. **AI outreach** → select lead, pick channel & tone, generate message
4. **CRM log** → full activity history

---

## 🛠️ Tech Stack

| Layer | Tool |
|---|---|
| Frontend | Vanilla HTML/CSS/JS (no framework) |
| AI Model | LLaMA 3.3 70B via Groq API |
| Automation (prod) | n8n / Make.com / Zapier |
| CRM (prod) | Airtable / HubSpot / Google Sheets |
| Outreach (prod) | Twilio WhatsApp / SendGrid |

---

## 🔌 Production Architecture

In a real deployment, this app's logic maps to an n8n/Make workflow:

```
LinkedIn / Website Form
        ↓
   Webhook trigger
        ↓
  Enrich & score node
        ↓
   Groq API node (generate message)
        ↓
  WhatsApp / Email send node
        ↓
   CRM write node (Airtable / HubSpot)
```

---

## 📁 Project Structure

```
ai-lead-gen/
├── index.html       # Full app — single file, no dependencies
└── README.md        # This file
```

---

## 🔧 Customization

| What | Where in index.html |
|---|---|
| Change AI model | `model: 'llama-3.3-70b-versatile'` in `generateMessage()` |
| Adjust scoring logic | `score()` function |
| Add industries / sources | `<select>` dropdowns in the form |
| Change hot lead threshold | Score comparison `>= 70` |

---

## 👤 Author

**Mohanad Moustafa** — AI Engineering Student @ AAST  
[GitHub](https://github.com/mohanadmm) · [Upwork](https://www.upwork.com)

---

## 📄 License

MIT — free to use and modify.
