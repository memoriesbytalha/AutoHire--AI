# 🤖 AutoRecruit AI — Autonomous Recruiting Pipeline

> A fully automated AI-powered recruiting system built with n8n, Groq LLaMA 3, and free tools. From CV email intake to candidate scoring — zero manual work.

---

## 🚀 What It Does

When a candidate emails their CV to your inbox, the pipeline:

1. **Detects the email** — Gmail trigger watches inbox 24/7
2. **Checks for attachment** — if no CV attached, auto-replies asking for one
3. **Extracts PDF text** — reads the full CV content automatically
4. **Scores the candidate** — Groq LLaMA 3.3 70B evaluates against your JD (score 1–10)
5. **Makes a decision** — shortlists (7+) or rejects (below 7) automatically
6. **Sends emails** — personalized shortlist or rejection email fires instantly
7. **Logs to Google Sheets** — every candidate tracked with score, verdict, reasons
8. **Alerts you on Slack** — instant notification for every shortlisted candidate

All of this happens within **60 seconds** of receiving a CV email.

---

## 🛠️ Tech Stack

| Tool | Purpose | Cost |
|------|---------|------|
| [n8n](https://n8n.io) | Workflow automation | Free (self-hosted) |
| [Groq API](https://console.groq.com) | LLaMA 3.3 70B scoring | Free tier |
| Gmail API | Email trigger + sending | Free |
| Google Sheets | Candidate tracking | Free |
| Slack | Recruiter alerts | Free |

---

## 📐 Architecture

```
Candidate emails CV
        │
        ▼
  Gmail Trigger
  (watches inbox)
        │
        ▼
  Code Node
  (extract fields)
        │
        ▼
  IF: Has attachment?
   │              │
  NO             YES
   │              │
   ▼              ▼
Gmail: Ask    Extract from File
for CV        (PDF → text)
                   │
                   ▼
              Code Node
              (clean fields)
                   │
                   ▼
              Groq LLaMA 3.3
              (score vs JD)
                   │
                   ▼
              Code Node
              (parse response)
                   │
                   ▼
           IF: Score >= 7?
           │             │
          YES            NO
           │             │
           ▼             ▼
    Google Sheets    Google Sheets
    (Shortlisted)    (Rejected)
           │             │
           ▼             ▼
    Shortlist        Rejection
    Email            Email
           │
           ▼
    Slack Alert
    to Recruiter
```

---

## ⚙️ Setup Guide

### Prerequisites
- n8n running (self-hosted or cloud)
- Google Cloud project with Gmail API enabled
- Groq API key (free at console.groq.com)
- Slack workspace with a bot token

### Step 1 — Gmail OAuth Setup
1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Create a new project → enable **Gmail API**
3. Create OAuth credentials → Web application
4. Add redirect URI: `http://localhost:5678/rest/oauth2-credential/callback`
5. Add your Gmail as a test user under OAuth consent screen
6. Connect in n8n under Credentials → Gmail OAuth2

### Step 2 — Groq Credential
1. Get free API key at [console.groq.com](https://console.groq.com)
2. In n8n → Credentials → New → HTTP Header Auth
3. Name: `Groq API`
4. Header Name: `Authorization`
5. Header Value: `Bearer YOUR_GROQ_KEY`

### Step 3 — Slack Setup
1. Go to [api.slack.com/apps](https://api.slack.com/apps) → Create New App
2. Add Bot Token Scopes: `chat:write`, `channels:read`
3. Install to workspace → copy Bot OAuth Token (`xoxb-...`)
4. In n8n → Credentials → Slack → paste token
5. Create `#recruiting-alerts` channel → invite your bot

### Step 4 — Google Sheets
Create a sheet with these columns:
```
Name | Email | Score | Verdict | Reasons | Date
```

### Step 5 — Import Workflow
1. Download `workflow.json` from this repo
2. In n8n → Workflows → Import
3. Update credentials on each node
4. Paste your Job Description in the Groq HTTP Request node
5. Toggle workflow to **Active**

---

## 📋 Workflow Nodes

| # | Node | Type | Purpose |
|---|------|------|---------|
| 1 | Gmail Trigger | Trigger | Watches inbox every minute |
| 2 | Extract Fields | Code | Pulls email + binary data |
| 3 | Has Attachment? | IF | Splits on attachment presence |
| 4 | Ask for CV | Gmail Send | Auto-reply if no attachment |
| 5 | Extract from File | Extract PDF | PDF → raw text |
| 6 | Clean Fields | Code | Sanitizes email, subject, CV text |
| 7 | Score CV | HTTP Request | Groq LLaMA 3.3 70B scoring |
| 8 | Parse Response | Code | Extracts JSON from Groq reply |
| 9 | Score Gate | IF | Splits on score >= 7 |
| 10 | Log Shortlisted | Google Sheets | Appends shortlisted row |
| 11 | Log Rejected | Google Sheets | Appends rejected row |
| 12 | Shortlist Email | Gmail Send | Personalized invite email |
| 13 | Rejection Email | Gmail Send | Polite rejection email |
| 14 | Slack Alert | Slack | Notifies recruiter instantly |

---

## 🧠 Groq Scoring Prompt

The AI evaluates each CV against your JD and returns:

```json
{
  "score": 9,
  "name": "Muhammad Talha",
  "verdict": "Shortlisted",
  "reasons": [
    "Relevant experience with LLMs and RAG",
    "Familiarity with Docker and REST APIs",
    "Experience with LangGraph which is a plus"
  ]
}
```

To customize for your role, update the job description in the HTTP Request node body.

---

## 🗺️ Roadmap

- [x] Phase 1 — CV email intake + AI scoring
- [x] Phase 1 — Auto shortlist / rejection emails
- [ ] Phase 1 — Google Sheets logging
- [ ] Phase 1 — Slack recruiter alerts
- [ ] Phase 2 — Slack interview bot (text-based questions)
- [ ] Phase 2 — Availability and timing check
- [ ] Phase 2 — Interview summary logging
- [ ] Phase 3 — Voice call bot via Bland.ai
- [ ] Phase 3 — Full candidate dashboard

---

## 🤝 Contributing

Pull requests welcome! If you build on top of this or adapt it for your use case, feel free to open a PR or share what you made.

---

## 📄 License

MIT — free to use, modify, and share.

---

> Built with n8n + Groq + Gmail + Slack. No paid tools. No compromises.