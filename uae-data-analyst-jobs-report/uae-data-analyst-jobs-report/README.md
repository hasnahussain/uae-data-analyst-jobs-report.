# 📊 UAE Data Analyst Jobs Report — 2020 to 2026

> **An interactive data dashboard built for beginners entering the UAE data analytics job market.**  
> Covers salaries, top companies, required skills, job platforms, and a step-by-step fresher roadmap.

![Dashboard Preview](docs/preview.png)
[![Open Dashboard](https://img.shields.io/badge/Open%20Dashboard-Live%20HTML-1D9E75?style=flat-square)](./dashboard.html)
[![Tools](https://img.shields.io/badge/Tools-Python%20%7C%20Power%20BI%20%7C%20HTML%2FJS-378ADD?style=flat-square)](./dashboard.html)
[![Region](https://img.shields.io/badge/Region-UAE%20%F0%9F%87%A6%F0%9F%87%AA-BA7517?style=flat-square)](./dashboard.html)

---

## 🎯 Project Purpose

As a data analytics student in the UAE, I built this report to answer the questions every fresher asks:

- Which companies hire freshers, and what do they pay?
- What skills do UAE employers actually want in 2024–2026?
- Where do I find jobs and which platforms work best?
- How do I crack data analyst interviews at tech companies?
- What is a realistic salary progression from fresher to senior?

---

## 📁 Repository Structure

```
uae-data-analyst-jobs-report/
│
├── dashboard.html          # ← Main interactive dashboard (open this)
│
├── data/
│   ├── uae_jobs_2020_2026.csv        # Curated job data (roles, salaries, companies)
│   ├── salary_bands.csv              # Salary ranges by level and company type
│   └── skill_demand_frequency.csv    # Skill frequency in UAE job postings
│
├── analysis/
│   ├── uae_jobs_analysis.ipynb       # Python EDA notebook (Pandas + Matplotlib)
│   └── salary_trends.ipynb           # Salary trend analysis (NumPy + Altair)
│
├── powerbi/
│   └── UAE_Jobs_Dashboard.pbix       # Power BI dashboard file (see instructions below)
│
├── docs/
│   ├── preview.png                   # Dashboard screenshot
│   └── data_sources.md              # Where the data came from
│
└── README.md
```

---

## 🚀 How to Open the Dashboard

### Option 1 — HTML Dashboard (no install needed)
```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/uae-data-analyst-jobs-report.git
cd uae-data-analyst-jobs-report

# Open in browser
open dashboard.html        # macOS
start dashboard.html       # Windows
xdg-open dashboard.html    # Linux
```

### Option 2 — Python Notebook Analysis
```bash
pip install pandas numpy matplotlib altair jupyter

jupyter notebook analysis/uae_jobs_analysis.ipynb
```

### Option 3 — Power BI Dashboard
1. Download and install [Power BI Desktop](https://powerbi.microsoft.com/desktop/)
2. Open `powerbi/UAE_Jobs_Dashboard.pbix`
3. Refresh data sources if prompted

---

## 📊 What the Dashboard Shows

| Tab | Contents |
|-----|----------|
| **Overview** | Job growth 2020–2026, top paying roles, sector breakdown |
| **Companies** | 12 UAE tech companies with fresher-friendliness ratings |
| **Salary Bands** | Fresher to senior salary table + company type comparison |
| **Skills & Tools** | Demand frequency of Python, SQL, Power BI, Pandas, Altair, and more |
| **Job Platforms** | LinkedIn, Bayt, Naukrigulf — ranked by UAE listing volume |
| **Fresher Roadmap** | 6-step, 6-month plan from learning to first offer |
| **Interview Guide** | 4 rounds decoded + top 10 Q&As + CV checklist |

---

## 🛠 Tools & Technologies Used

| Tool | Purpose |
|------|---------|
| **Python** | Data cleaning, EDA, statistical analysis |
| **Pandas / NumPy** | Data manipulation and computation |
| **Matplotlib / Altair** | Charts and visualizations in notebooks |
| **Power BI** | Interactive business intelligence dashboard |
| **HTML / CSS / JavaScript** | Web-based interactive dashboard |
| **Chart.js** | Client-side charting in dashboard.html |
| **Excel** | Initial data collection and cleaning |

---

## 📂 Data Sources

- UAE government open data portal: [data.gov.ae](https://data.gov.ae)
- LinkedIn UAE job postings (manually curated sample, 2020–2026)
- Bayt.com salary reports (MENA region)
- GulfTalent salary surveys (2022–2024)
- Naukrigulf UAE market reports

See [`docs/data_sources.md`](docs/data_sources.md) for full citations.

---

## 💡 Key Insights

1. **Python + SQL + Power BI** appear in 78–92% of UAE data analyst job postings — master these first.
2. **Fresher average salary** is AED 7,500/month (tax-free) and has grown 18% since 2022.
3. **Careem, Noon, G42, Talabat, and Property Finder** are the most fresher-friendly tech companies in UAE.
4. **LinkedIn drives 40% of UAE data hires** — an optimized profile matters more than cold applications.
5. **UAE data roles grew 282%** from 2020 (1,100 roles) to 2026 (4,200+ roles).
6. Learning **bonus skills like Snowflake, dbt, or Spark** can add 20–40% to your salary.

---

## 👤 About the Author

**Hasu** — MSc Data Science & AI student at Middlesex University Dubai  
Background in software engineering, full-stack development, and data analysis.  
Building UAE-focused data projects to break into the analytics industry.

- 📧 [your-email@example.com]
- 💼 [LinkedIn Profile URL]
- 🌐 [Portfolio URL]

---

## 📄 License

This project is open-source under the [MIT License](LICENSE).  
Data is for educational and portfolio purposes only.

---

> ⭐ If this helped you, give the repo a star — it helps other freshers find it!
