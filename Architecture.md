# AI Incident Resolution Copilot

> Generate a professional PowerPoint presentation from this. Each "Slide" section = one slide. Use modern dark theme, clean layout, icons where possible.

---

## Slide 1: Title

**AI Incident Resolution Copilot**

Intelligent IT Incident Management powered by LLaMA LLM

Automating Root Cause Analysis · Fix Recommendations · Remediation Scripts

**Team**: Wipro

---

## Slide 2: Problem Statement

- IT operations teams spend **4–8 hours per incident** manually investigating issues, reading thousands of log lines, and searching past tickets
- **Knowledge is siloed** — when experienced engineers leave, their troubleshooting expertise is lost forever
- **Repetitive incidents waste time** — 60% of incidents are similar to past ones, yet teams solve them from scratch every time
- **Slow Mean Time to Resolution (MTTR)** leads to prolonged downtime, SLA breaches, and revenue loss
- **No intelligent system** exists to automatically predict what went wrong and how to fix it
- Manual log analysis is **error-prone** — critical errors are missed under thousands of noisy log lines

---

## Slide 3: Our Solution

**AI Incident Resolution Copilot** — an AI-powered full-stack platform that:

- **Automatically analyzes** incident tickets and uploaded logs using LLaMA LLM
- **Predicts root cause** with a confidence score and detailed reasoning
- **Finds similar past incidents** using vector similarity search to reuse historical knowledge
- **Generates fix recommendations** — 3 to 5 actionable remediation steps
- **Auto-generates remediation scripts** — ready-to-run bash, kubectl, or SQL scripts
- **Provides an AI Chat Assistant** — engineers can ask follow-up questions in natural language
- **Tracks feedback** — user ratings measure AI accuracy and improve the system over time

**Goal**: Reduce MTTR from hours to minutes with intelligent automation.

---

## Slide 4: How AI is Used (LLaMA LLM)

Our platform uses **LLaMA Large Language Model** at 5 critical points:

### 1. Root Cause Prediction
AI reads the incident description + parsed log errors + similar past incidents → predicts **what went wrong** with a confidence score and reasoning

### 2. Incident Summarization
AI generates a **1–2 sentence human-readable summary** of the incident for quick understanding

### 3. Fix Recommendations
AI generates **3–5 numbered actionable steps** to remediate the issue based on the predicted root cause

### 4. Script Generation
AI writes a **ready-to-run script** (bash/kubectl/SQL) that engineers can copy-paste to fix the issue

### 5. Context-Aware Chat
AI acts as an **intelligent assistant** — engineers can ask questions like "What caused this?" or "How do I prevent this?" and get answers grounded in the incident data

**Every AI feature has a rule-based fallback** — the system works even if the LLM is unavailable.

---

## Slide 5: Full Architecture Flow

```
┌──────────────────────────────────────────────────────────┐
│                    USER (Browser)                         │
│                                                          │
│   Creates Incident → Uploads Logs → Clicks "Analyze"     │
│   Views Results → Chats with AI → Gives Feedback         │
└─────────────────────────┬────────────────────────────────┘
                          │
                    React Frontend
                  (Dashboard, Incident View,
                   Chat Panel, Log Upload)
                          │
                          ▼
┌──────────────────────────────────────────────────────────┐
│                  FastAPI Backend (Python)                  │
│                                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │              AI Analysis Pipeline                   │  │
│  │                                                    │  │
│  │  Log Parser ──► Severity Detection ──► Vector      │  │
│  │  (extract       (rule-based            Search      │  │
│  │   errors)        keywords)          (find similar) │  │
│  │                                        │           │  │
│  │                    ┌───────────────────┘           │  │
│  │                    ▼                               │  │
│  │  LLaMA LLM ◄── Root Cause + Summary +             │  │
│  │                 Recommendations + Script            │  │
│  └────────────────────────────────────────────────────┘  │
│                                                          │
│  ┌──────────────┐    ┌──────────────────────────────┐   │
│  │ AI Chat       │    │ Feedback & Learning Loop      │   │
│  │ (LLaMA LLM)  │    │ (ratings improve accuracy)    │   │
│  └──────────────┘    └──────────────────────────────┘   │
└──────────┬───────────────────────────────┬───────────────┘
           │                               │
           ▼                               ▼
┌────────────────────┐       ┌──────────────────────────┐
│   MongoDB Atlas     │       │     LLaMA LLM API        │
│                     │       │                          │
│  • Incidents        │       │  • Root Cause Analysis   │
│  • Parsed Logs      │       │  • Summarization         │
│  • Solutions        │       │  • Fix Recommendations   │
│  • User Feedback    │       │  • Script Generation     │
└────────────────────┘       │  • Chat Conversations    │
                              └──────────────────────────┘
```

---

## Slide 6: End-to-End User Flow

```
① Engineer logs an incident ticket
   (title, description, category, affected system)
                    │
                    ▼
② Engineer uploads the log file from the affected system
   → System automatically extracts errors, timestamps, service names
                    │
                    ▼
③ Engineer clicks "Analyze with AI"
   → 6-step AI pipeline runs automatically:
                    │
      ┌─────────────┼─────────────┐
      ▼             ▼             ▼
   Severity      Vector        LLaMA LLM
   Detection     Search        Analysis
   (keywords)    (find 5       (root cause +
                  similar       summary +
                  incidents)    recommendations +
                                script)
      └─────────────┼─────────────┘
                    ▼
④ Results displayed instantly:
   • Predicted Root Cause with confidence %
   • Human-readable Summary
   • 3–5 Fix Steps
   • Copy-paste Remediation Script
   • Similar Past Incidents
                    │
                    ▼
⑤ Engineer chats with AI for follow-up questions
   "Why did this happen?" → AI gives grounded answer
                    │
                    ▼
⑥ Engineer provides feedback (Accept/Reject + Rating)
   → If accepted → Incident marked "Resolved"
   → Resolved incident added to vector index for future matching
   → System gets smarter over time
```

---

## Slide 7: AI Analysis Pipeline — 6 Steps

| Step | What Happens | How It Works |
|------|-------------|--------------|
| **1. Severity Detection** | Assigns Critical / High / Medium / Low | Rule-based keyword matching: "crash", "outage" → Critical; "timeout", "error" → High |
| **2. Similar Incident Search** | Finds top 5 matching past incidents | Sentence-Transformers converts text → vector; cosine similarity against resolved incidents |
| **3. Root Cause Prediction** | Predicts what went wrong + confidence % | LLaMA LLM analyzes ticket + logs + similar incidents; fallback: pattern matching |
| **4. Summarization** | Generates 1–2 sentence summary | LLaMA LLM summarizes incident impact; fallback: extractive from description |
| **5. Fix Recommendations** | Generates 3–5 remediation steps | LLaMA LLM uses root cause + logs to suggest actions; fallback: runbook lookup |
| **6. Script Generation** | Creates ready-to-run script | LLaMA LLM writes bash/kubectl/SQL script; fallback: template-based scripts |

---

## Slide 8: Vector Search — Learning from History

**How the system reuses past knowledge:**

```
   Every resolved incident is converted into a vector embedding
   using Sentence-Transformers (all-MiniLM-L6-v2 model)
                              │
                              ▼
        Stored in an in-memory vector index
        (rebuilt on every application startup)
                              │
   When a new incident comes in:
                              │
                              ▼
        New incident text → vector embedding
                              │
                              ▼
        Cosine similarity against all past incidents
                              │
                              ▼
        Top 5 most similar incidents returned
        (with their root causes and solutions)
                              │
                              ▼
        Fed into LLaMA LLM as context
        → Better, more accurate root cause predictions
```

**Result**: The more incidents are resolved, the smarter the system becomes.

---

## Slide 9: Technology Stack

| Layer | Technology | Why We Chose It |
|-------|-----------|-----------------|
| **Frontend** | React 18 + Vite + Tailwind CSS | Fast, modern, responsive UI with component-based architecture |
| **Charts** | Recharts | Rich dashboard visualizations (pie charts, bar graphs) |
| **Backend** | FastAPI (Python, async) | High-performance async API, auto-documentation, type safety |
| **Database** | MongoDB Atlas (Motor async driver) | Flexible document store, perfect for incident data with varying schemas |
| **LLM** | LLaMA (via API) | Root cause prediction, summarization, recommendations, script generation, chat |
| **Embeddings** | Sentence-Transformers (all-MiniLM-L6-v2) | Fast, lightweight vector embeddings for similar incident search |
| **Validation** | Pydantic v2 | Strict request/response validation for data integrity |

---

## Slide 10: Dashboard & Analytics

The Dashboard gives operations teams **real-time visibility**:

- **Total Incidents** — count of all tickets in the system
- **Open Incidents** — unresolved tickets needing attention
- **Critical Incidents** — highest priority items
- **AI Success Rate** — percentage of AI recommendations accepted by engineers
- **Severity Distribution** (Pie Chart) — visual breakdown of Critical / High / Medium / Low
- **Top Root Causes** (Bar Chart) — most frequently predicted root causes across all incidents
- **Filterable Incident List** — filter by status (Open, In Progress, Resolved) and severity

---

## Slide 11: Live Support — Call Feature

- **One-click call support** button available on every page (bottom-right corner)
- Engineer clicks "Call Support" → instantly connects to a **live video/audio call**
- Shows **real-time call timer** (MM:SS) while connected
- **Disconnect button** to end the call cleanly
- Seamless embedded experience for quick escalation

---

## Slide 12: Key Differentiators

| Feature | Without Our System | With AI Copilot |
|---------|-------------------|-----------------|
| Root Cause Analysis | 2–4 hours manual investigation | **Instant** AI prediction with confidence % |
| Finding Past Solutions | Search through old tickets manually | **Automatic** vector similarity matching |
| Fix Steps | Ask senior engineers or search wikis | **AI generates** 3–5 actionable steps |
| Remediation Scripts | Write from scratch every time | **Auto-generated** copy-paste scripts |
| Log Analysis | Read thousands of lines manually | **Automatic** error extraction and parsing |
| Knowledge Retention | Lost when engineers leave | **Permanently stored** in vector index |
| MTTR | 4–8 hours average | **Under 30 minutes** with AI assistance |

---

## Slide 13: Security & Reliability

- **Graceful Fallbacks** — every AI feature has a rule-based fallback; system works even if LLM is down
- **Environment Variables** — all API keys and secrets stored in `.env`, never hardcoded
- **Input Validation** — Pydantic v2 validates every request and response
- **CORS Protection** — API only accepts requests from authorized frontend origins
- **Async Architecture** — non-blocking I/O handles high concurrency without performance degradation
- **Data Integrity** — MongoDB indexes ensure fast queries and consistent data

---

## Slide 14: Future Enhancements

- **ServiceNow / Jira Integration** — automatic ticket sync with existing ITSM tools
- **Multi-LLM Support** — switch between LLaMA, Mistral, and other models
- **Auto-Execution** — run remediation scripts automatically with approval workflow
- **Real-Time Log Streaming** — live monitoring and alerting
- **Role-Based Access Control** — RBAC for different team roles
- **Trend Prediction** — time-series analysis to predict upcoming incidents
- **Slack / Teams Notifications** — alerts and updates via messaging platforms

---

## Slide 15: Thank You

**AI Incident Resolution Copilot**

*Reducing MTTR from hours to minutes with intelligent automation*

**Built with**: React · FastAPI · MongoDB · LLaMA LLM · Sentence-Transformers

---
