# Power BI Dashboard — Setup Instructions

## File
`UAE_Jobs_Dashboard.pbix`

> **Note:** The `.pbix` file is a binary Power BI Desktop file.  
> To use it, download [Power BI Desktop (free)](https://powerbi.microsoft.com/desktop/) and open the file directly.

---

## How to Recreate This Dashboard from Scratch

If you want to build the Power BI dashboard yourself (great practice!), follow these steps:

### Step 1 — Import Data
1. Open Power BI Desktop
2. Click **Get Data → Text/CSV**
3. Import all three files from the `/data/` folder:
   - `uae_jobs_2020_2026.csv`
   - `salary_bands.csv`
   - `skill_demand_frequency.csv`

### Step 2 — Clean Data in Power Query
```
- Change data types: year → Whole Number, salary columns → Whole Number
- Replace "0-1" → "Fresher" in experience_required column
- Remove any blank rows
- Rename columns to be human-readable
```

### Step 3 — Create Relationships
Link tables on shared fields (no formal FK relationships in this dataset — use merged queries instead).

### Step 4 — Create DAX Measures
```dax
Avg Fresher Salary = 
AVERAGEX(
    FILTER(uae_jobs_2020_2026, uae_jobs_2020_2026[experience_required] = "0-1"),
    uae_jobs_2020_2026[avg_salary_aed]
)

Total Roles by Year = COUNTROWS(uae_jobs_2020_2026)

YoY Growth % = 
VAR current = [Total Roles by Year]
VAR previous = CALCULATE([Total Roles by Year], PREVIOUSYEAR(uae_jobs_2020_2026[year]))
RETURN DIVIDE(current - previous, previous)
```

### Step 5 — Build Visuals
| Page | Visuals |
|------|---------|
| Overview | KPI cards (4x), Clustered Bar (job growth), Donut (sectors) |
| Salary | Matrix table, Grouped bar (by company type), Line chart (trend) |
| Companies | Table with conditional formatting, Slicer by city/sector |
| Skills | Horizontal bar (demand %), Scatter (demand vs salary boost) |

### Step 6 — Apply Theme
Use the UAE flag colors as your theme:
- Primary: `#1D9E75` (green)
- Secondary: `#378ADD` (blue)  
- Accent: `#BA7517` (gold/amber)
- Background: `#F7F6F2`

---

## Power BI Tips for This Project
- Use **Slicers** for: Year, City, Experience Level, Sector
- Add a **Tooltip page** showing company details on hover
- Use **Conditional formatting** on the salary table (green = high, amber = mid)
- Publish to **Power BI Service** (free with Microsoft account) to share a live link
