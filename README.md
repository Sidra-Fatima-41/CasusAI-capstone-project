# CasusAI — Strategic Legal Decision Support System

> *casus* — Latin for legal case

A professional legal-tech SaaS application built with React.  
Multi-agent AI workflow · Case viability scoring · Risk analysis dashboard

---

## 🚀 Quick Start (VS Code)

### Prerequisites
- [Node.js](https://nodejs.org/) v16 or higher
- npm (comes with Node.js)

### Steps

```bash
# 1. Open this folder in VS Code terminal

# 2. Install dependencies
npm install

# 3. Start the development server
npm start
```

The app opens automatically at **http://localhost:3000**

---

## 🔐 Demo Login

| Field    | Value                  |
|----------|------------------------|
| Email    | admin@casusai.com      |
| Password | Demo@1234              |

Or click **"Quick Demo Access"** on the login screen.

---

## 📁 Project Structure

```
casusai/
├── public/
│   └── index.html          # HTML shell
├── src/
│   ├── index.js            # React entry point
│   └── App.jsx             # Full application (all components)
├── package.json
└── README.md
```

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔐 Authentication | Login / Register with session management |
| 📊 Dashboard | KPI cards, bar chart, donut chart, case table |
| ⚖ New Analysis | Case form with multi-agent AI simulation |
| 📋 Legal Clerk | Case summary + legal factors |
| ⚔ Devil's Advocate | Risk bullets + counterarguments |
| 📈 Lead Strategist | Viability score (0–100) + recommendation |
| 🔄 What-If Scenario | Remove contract → recalculate score |
| 🌙 Dark Mode | Full dark theme toggle |
| 📥 Download PDF | Browser print-to-PDF |
| 📱 Responsive | Mobile-friendly layout |

---

## 🎨 Design System

| Token | Value |
|---|---|
| Primary | `#4E342E` Deep Brown |
| Accent | `#C8A951` Gold |
| Secondary | `#D7CCC8` Warm Beige |
| Background | `#FAF6F1` Soft Cream |
| Headings | Playfair Display (serif) |
| Body | DM Sans (sans-serif) |

---

## 🛠 Tech Stack

- **React 18** — UI framework
- **Create React App** — build tooling
- **Inline styles + CSS classes** — no external CSS libraries
- **Google Fonts** — Playfair Display + DM Sans
- **Custom SVG** — scales, gavel, risk gauge icons

---

## 📦 Build for Production

```bash
npm run build
```

Output goes to `/build` folder — ready to deploy on Netlify, Vercel, etc.
