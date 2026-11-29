<div align="center">

<img src="assets/nexora-preview.jpg" alt="Nexora POS Dashboard" width="100%"/>

<br/>

# Nexora ERP · نظام إدارة الأعمال

**نظام ERP متكامل مبني بـ Python + React — يعمل بالكامل بدون إنترنت**

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev)
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=flat-square&logo=sqlite&logoColor=white)](https://sqlite.org)
[![License](https://img.shields.io/badge/License-Proprietary-red?style=flat-square)]()
[![Landing Page](https://img.shields.io/badge/Landing%20Page-Live-6C3CE1?style=flat-square&logo=vercel&logoColor=white)](https://nexora-landing-red.vercel.app/)

</div>

---

## Overview

**Nexora ERP** is a full-featured, offline-first business management system designed for small and medium businesses across Egypt and the Arab world. It combines a **Python FastAPI backend**, a **React + Tailwind web dashboard**, and an installable **Windows desktop application** — all working seamlessly without an internet connection.

The system supports multiple business verticals out of the box: retail, wholesale, pharmacies, restaurants, auto parts, electronics, fashion boutiques, and construction projects.

---

## Key Features

**Point of Sale**
- Express POS counter with barcode scanning and receipt printing
- Shift management with opening/closing reports
- Sales returns and refund workflows

**Inventory & Warehousing**
- Multi-warehouse support with transfer management
- Stocktaking, shelf replenishment, and low-stock alerts
- Product variants: size, color, batch, expiry date

**Finance & Accounting**
- Sales and purchase invoices with VAT support
- Customer and supplier account statements
- Financial reports and trial balance

**CRM & Operations**
- Customer and supplier management
- Quotations, payment tracking, and credit limits
- WhatsApp broadcast notifications

**AI-Powered Features**
- AI Copilot assistant (powered by Google Gemini)
- AI Marketing Studio — auto-generate promotional posters (Cloudflare FLUX.1)
- AI Product Studio — smart product descriptions and pricing suggestions

**Business Verticals**
| Vertical | Modules Included |
|---|---|
| General Retail | POS, Inventory, Finance, CRM |
| Wholesale | Distribution hub, bulk pricing, credit management |
| Pharmacy | Batch tracking, expiry alerts, pharmaceutical catalog |
| Restaurant | Floor plan, KOT kitchen display, table management |
| Auto Parts | Parts catalog, VIN decoder, interchange lookup |
| Electronics | Maintenance tracking, warranty management |
| Fashion | Size/color matrix, boutique tag studio |
| Construction | Project tracking, materials management |

---

## Architecture

```
NexoraPOS/
├── server/                  # Python FastAPI backend
│   ├── api.py               # Main API router
│   ├── vertical_routers.py  # Business-vertical endpoints
│   ├── vertical_seeders.py  # Seed data per vertical
│   ├── advertising_engine.py# AI poster generation engine
│   ├── whatsapp_engine.py   # WhatsApp integration
│   ├── license_engine.py    # License validation
│   └── database.db          # SQLite main database
│
├── web/                     # React 18 + Tailwind dashboard
│   ├── src/
│   │   ├── App.jsx          # Main app (~10,000 lines)
│   │   └── components/      # 60+ UI components
│   └── public/              # Static assets
│
├── desktop_app.py           # Tkinter desktop shell + embedded server
├── modern_installer.py      # Custom installer wizard UI
├── build_editions.py        # Multi-edition build system
├── generate_license.py      # License key generator
└── .env.example             # AI engine configuration
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend API | Python 3.11, FastAPI, SQLite |
| Frontend | React 18, Tailwind CSS, Vite |
| Desktop Shell | Python Tkinter (embedded browser) |
| AI Integration | Google Gemini API, Cloudflare Workers AI, Pollinations AI |
| Packaging | PyInstaller, Inno Setup (Windows installer) |
| WhatsApp | Custom WhatsApp Web automation service |

---

## Editions

The system ships in multiple editions tailored to each business type:

- **Nexora General** — Universal retail and services
- **Nexora Pharmacy** — Pharmaceutical inventory and batch tracking
- **Nexora Restaurant** — Table service and kitchen display
- **Nexora Auto Parts** — Vehicle parts catalog and repair management
- **Nexora Wholesale** — B2B distribution and bulk operations
- **Nexora Fashion** — Boutique and clothing store management
- **Nexora Electronics** — Devices, maintenance, and warranty tracking
- **Nexora Construction** — Projects, materials, and contractor billing

---

## Setup

> The project is currently in active development. Installer and setup instructions will be published upon the stable release.

**Requirements (for development):**
- Python 3.11+
- Node.js 18+
- Windows 10/11 (for desktop build)

**Environment configuration:**

```bash
cp .env.example .env
# Add your API keys for AI features (all optional)
```

**Run the backend:**
```bash
cd server
pip install -r requirements.txt
python api.py
```

**Run the web dashboard:**
```bash
cd web
npm install
npm run dev
```

---

## Live Demo

> **Landing Page:** [nexora-landing-red.vercel.app](https://nexora-landing-red.vercel.app/)

---

## Related Projects

### AuditTrace — Financial Data Validation & REST API

A high-performance financial data pipeline built with Python, FastAPI, and DuckDB. Processes and validates 10,000+ financial transactions with strict schema enforcement using Pydantic and Dead-Letter Queue (DLQ) routing. Benchmarked at 3,200+ records/sec with sub-5ms query response times.

**Stack:** Python · FastAPI · DuckDB · Pydantic · Docker  
**GitHub:** [github.com/AhmedAmrDE/AuditTrace](https://github.com/AhmedAmrDE/AuditTrace)

> This project was built as a backend simulation of the kind of data integrity and audit logging systems found in enterprise ERP platforms — directly relevant to Nexora's financial engine.

---

## Author

**Ahmed Amr** — Computer Science, Modern Academy Maadi

[![LinkedIn](https://img.shields.io/badge/LinkedIn-ahmed--amr--de-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ahmed-amr-de/)
[![Portfolio](https://img.shields.io/badge/Portfolio-ahmedamr022.github.io-6C3CE1?style=flat-square&logo=github&logoColor=white)](https://ahmedamr022.github.io/)
[![GitHub](https://img.shields.io/badge/GitHub-AhmedAmrDE-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/AhmedAmrDE)

---

<div align="center">
<sub>Nexora ERP — Built with Python & React · Cairo, Egypt</sub>
</div>
