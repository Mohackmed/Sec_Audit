# 🛒 SecAudit — Supermarket IT Audit Dashboard

<div align="center">

![SecAudit Banner](https://img.shields.io/badge/AuditCore-IT%20Audit%20Dashboard-4f8ef7?style=for-the-badge&logo=databricks&logoColor=white)
![Version](https://img.shields.io/badge/version-1.0.0-22d3ee?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-10b981?style=for-the-badge)
![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)

**A professional, enterprise-grade IT Audit Dashboard built for supermarket organizations.**  
Real-time transaction monitoring · Risk scoring · Anomaly detection · Audit findings

[Live Demo](#live-demo) · [Features](#features) · [Getting Started](#getting-started) · [Screenshots](#screenshots)

</div>

---

## 📌 Overview

**SecAudit** is a fully client-side IT Audit Dashboard designed for supermarket finance and IT audit teams. It replicates the look and feel of enterprise SaaS tools like AuditForce and Power BI — with a dark, modern UI, interactive charts, and real-world audit logic baked in.

Built with pure **HTML, CSS, and JavaScript** — zero frameworks, zero build steps, no backend required. Just open the file and it works.

---

## ✨ Features

### 🏠 Dashboard
- **5 KPI Cards** — Total Sales, Transactions, High Risk Count, Duplicates, Pending Approvals
- **Sales by Category** — Bar chart across 7 product departments
- **30-Day Sales Trend** — Smooth line chart with gradient fill
- **Payment Distribution** — Doughnut chart (UPI, Credit, Debit, Cash, Wallet)
- **Risk Score Gauge** — Circular indicator with overall audit health score
- **Risk Heatmap** — Week × Day density grid showing risk event clustering
- **Anomaly Detection Strip** — Live alert banner with critical/warning/info counts

### 💳 Transactions
- Full transaction ledger with 15 sample entries
- **Flagged row highlighting** for suspicious transactions
- **Status badges** — Approved, Flagged, Pending, Review
- **Real-time search** filter across product, category, cashier, ID
- Risk level color-coding (High / Medium / Low)

### ⚠️ Risk Management
- 3-tier risk scorecards (High / Medium / Low transaction counts)
- **Risk Scoring Logic panel** — Rule-based scoring criteria explained
- Stacked bar chart — Risk distribution across 10 weeks
- Dual-line Risk Exposure timeline

### 📋 Audit Reports
- 6 detailed audit findings (Critical × 3, Major × 2, Minor × 1)
- Each finding includes: severity badge, description, and actionable recommendations
- Real-world scenarios: off-hours fraud, duplicate IDs, POS firmware gaps, cash discrepancies

### ⚙️ Settings
- Alert threshold configuration display
- Notification toggles (Email, Slack, SMS)
- Audit rule toggles (auto-approve, dual-auth, real-time AI scoring)
- Compliance info (ISO 27001, AES-256, 7-year retention)

---

## 🚀 Getting Started

### Option 1 — Just open it
```bash
git clone https://github.com/YOUR_USERNAME/auditcore-dashboard.git
cd auditcore-dashboard
open index.html   # macOS
# or double-click index.html on Windows/Linux
```

### Option 2 — Serve locally
```bash
# Using Python
python -m http.server 8080

# Using Node.js (npx)
npx serve .

# Then visit http://localhost:8080
```

> ✅ No npm install. No build step. No dependencies to manage. Works offline (except Google Fonts).

---

## 🗂️ Project Structure

```
auditcore-dashboard/
│
├── index.html          # Complete single-file dashboard (HTML + CSS + JS)
├── README.md           # This file
├── LICENSE             # MIT License
├── .gitignore          # Git ignore rules
└── CONTRIBUTING.md     # Contribution guidelines
```

> The entire dashboard lives in `index.html` — styles, scripts, and markup are co-located for simplicity and portability.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Semantic structure & layout |
| CSS3 | Dark theme, animations, glassmorphism cards |
| Vanilla JavaScript | Navigation, filtering, data rendering |
| [Chart.js 4.4.1](https://www.chartjs.org/) | Bar, Line, Doughnut charts |
| Google Fonts (Syne + DM Sans) | Typography |

**No frameworks. No bundlers. No npm.** Fully self-contained for maximum portability.

---

## 🎨 Design System

| Token | Value | Usage |
|---|---|---|
| `--bg-void` | `#080c14` | Page background |
| `--bg-card` | `#1a2540` | Card surfaces |
| `--accent-blue` | `#4f8ef7` | Primary accent |
| `--accent-cyan` | `#22d3ee` | Secondary highlight |
| `--accent-rose` | `#f43f5e` | Critical / High risk |
| `--accent-amber` | `#f59e0b` | Warning / Medium risk |
| `--accent-emerald` | `#10b981` | Safe / Low risk |

**Fonts:** [Syne](https://fonts.google.com/specimen/Syne) (headings, numbers) + [DM Sans](https://fonts.google.com/specimen/DM+Sans) (body)

---

## 📸 Screenshots

> _Dashboard · Transactions · Risk Management · Audit Reports_

| Dashboard | Transactions |
|<img width="1919" height="968" alt="Screenshot 2026-04-06 195537" src="https://github.com/user-attachments/assets/e0bf107d-c11e-47ce-a219-9909df2447d9" />
|<img width="1919" height="969" alt="Screenshot 2026-04-06 195414" src="https://github.com/user-attachments/assets/a0e17d53-a3a8-4193-9650-60ce95379d17" />
|
| *(screenshot)* | *(screenshot)* |

| Risk Management |
|<img width="1919" height="969" alt="Screenshot 2026-04-06 195414" src="https://github.com/user-attachments/assets/13787617-3d5e-4533-b0b8-4ba2a86191fa" />
| *(<img width="1919" height="969" alt="Screenshot 2026-04-06 195414" src="https://github.com/user-attachments/assets/5f0bac09-fddc-4f88-b214-a6dafae65029" />
)* |

---

## 🔧 Customization

**Change the organization name:**
Search for `FreshMart` in `index.html` and replace with your org name.

**Update KPI values:**
Find the `.kpi-value` content sections and update the hardcoded figures.

**Add real data via API:**
Replace the `txData` array in the `<script>` block with a `fetch()` call to your backend:
```javascript
const res = await fetch('https://your-api.com/transactions');
const txData = await res.json();
renderTransactions(txData);
```

**Change risk thresholds:**
Update the scoring criteria in the Risk Management section and adjust the `risk` field in `txData`.

---

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a pull request.

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m 'Add: your feature'`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.  
Free to use, modify, and distribute for personal and commercial projects.

---

<div align="center">
  <sub>⭐ If this project helped you, consider giving it a star on GitHub!</sub>
</div>
