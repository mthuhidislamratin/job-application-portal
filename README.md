# Job Application Portal (Standalone Frontend + Headless Apps Script API)

A standalone, zero-Google-branding job application portal built with static HTML/Tailwind CSS/JavaScript hosted on **Vercel** (via GitHub) and backed by a **headless Google Apps Script JSON API** (`Code.gs`) connected to **Google Sheets** (database) and **Google Drive** (photo & CV storage).

---

## 1. Architecture Overview

```text
┌────────────────────────────────────────────────────────────────┐
│                  Frontend (Vercel Static Hosting)              │
│   index.html (Portal)  •  details.html (Jobs)  •  admin.html   │
│           vercel.json (Clean URLs, Security & Noindex)         │
└───────────────────────────────┬────────────────────────────────┘
                                │  HTTPS POST (text/plain JSON)
                                ▼
┌────────────────────────────────────────────────────────────────┐
│         Headless Backend (Google Apps Script Web App)          │
│                     Code.gs (doPost Router)                    │
│     Auth & Hashing • Validation • LockService • Drive/Sheets   │
└───────────────┬────────────────────────────────┬───────────────┘
                │                                │
                ▼                                ▼
┌──────────────────────────────┐  ┌──────────────────────────────┐
│     Google Sheets Database   │  │     Google Drive Storage     │
│  • Users tab                 │  │  • Applicant Photos          │
│  • Applications tab          │  │  • Applicant CVs / Biodata   │
└──────────────────────────────┘  └──────────────────────────────┘
