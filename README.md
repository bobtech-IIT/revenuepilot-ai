# RevenuePilot AI — Plug-and-Play Sales Productivity Suite

> **Zero-Hallucination Enterprise Sales OS** — Save 8–10 hours/week per rep with deterministic sales automation.

![RevenuePilot AI](https://img.shields.io/badge/RevenuePilot_AI-Enterprise_Sales_OS-4f46e5?style=for-the-badge)
![Deploy](https://img.shields.io/badge/Deployed_on-Vercel-000?style=for-the-badge&logo=vercel)
![License](https://img.shields.io/badge/License-Proprietary-333?style=for-the-badge)

## 🚀 Overview

RevenuePilot AI is a **production-ready, plug-and-play** sales productivity suite that ships as a single-file SPA. It contains two core software modules unified under one secure workspace:

### Software 1: Proposal, Quote & RFP Prep Copilot
- **Quote & Slab Configurator** — Auto-applies dealer volume price slabs with 100% deterministic math
- **Proposal, Deck & RFP Studio** — Generates client-ready proposals, 6-slide pitch decks, and RFP compliance matrices
- **Catalog & Pitch Library** — Pre-loaded with Kaggle/Maven Analytics B2B datasets, fully customizable via CSV/XLS/XLSX/JSON upload

### Software 2: Distributor Health & Pipeline Tracker
- **Executive Command Center** — Live KPI dashboards with Chart.js visualizations
- **Primary vs. Secondary Sales** — Weekly sell-in vs. offtake variance tracking with dealer health scoring
- **Stagnant Deals & Competitor Schemes** — CRM pipeline stagnation monitor and field trade intelligence
- **1-Page Monday Brief** — Auto-compiled leadership standup brief

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| **Deterministic Math Engine** | Zero hallucination — every number is calculated, never generated |
| **Universal BYOK AI** | Connect OpenAI, Gemini, Claude, OpenRouter, Groq, DeepSeek, or any custom endpoint |
| **Multi-Format Ingestion** | CSV, XLS, XLSX, ODS, TSV, JSON — auto-maps columns with zero manual formatting |
| **Multi-Currency Support** | USD, INR (₹ · 84x), EUR (€ · 0.92x) |
| **Export Everywhere** | Excel (.xlsx), CSV, HTML, Markdown, Print/PDF |
| **Secure Auth** | SHA-256 salted password hashing, all data stored locally in browser |

## 🔐 Default Login

| Field | Value |
|-------|-------|
| Email | `demo@revenuepilot.ai` |
| Password | `DemoPass@2026` |

> Includes in-app account creation and password reset.

## 🛠️ Tech Stack

- **Frontend:** Vanilla JavaScript (ES6+), Tailwind CSS v3.4 (CDN)
- **Charts:** Chart.js v4.4
- **Icons:** Lucide Icons v0.460
- **Spreadsheets:** SheetJS (xlsx) v0.18
- **Hosting:** Vercel (Edge Network)
- **Auth:** Client-side SHA-256 with Web Crypto API

## 📦 Deployment

This project is deployed on Vercel with optimized headers for security and performance.

```bash
# Clone and deploy
git clone https://github.com/bobtech-IIT/revenuepilot-ai.git
cd revenuepilot-ai
npx vercel --prod
```

## 📄 Project Structure

```
revenuepilot-ai/
├── index.html       # Complete SPA (HTML + CSS + JS)
├── vercel.json      # Vercel deployment config (headers, rewrites, caching)
├── manifest.json    # PWA web app manifest
├── robots.txt       # Search engine directives
└── README.md        # This file
```

## 🔒 Security Headers

| Header | Value |
|--------|-------|
| X-Frame-Options | SAMEORIGIN |
| X-Content-Type-Options | nosniff |
| Referrer-Policy | strict-origin-when-cross-origin |
| X-XSS-Protection | 1; mode=block |
| HSTS | max-age=63072000; includeSubDomains; preload |
| Permissions-Policy | camera=(), microphone=(), geolocation=() |

## 📊 Pre-loaded Datasets

Grounded in **Maven Analytics / Kaggle CRM Sales Opportunities** dataset:
- 7 enterprise hardware SKUs (GTX, MG, GTK series)
- 4-tier dealer volume price slabs
- 10 distributor primary/secondary sales records
- 12 CRM pipeline opportunities
- 4 competitor trade scheme alerts
- 4 past winning pitch case studies

---

**Built with ❤️ by bobtech-IIT**
