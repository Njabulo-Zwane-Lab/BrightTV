# BrightTV — Viewership Analytics Case Study

Analysis of BrightTV viewing behaviour to help the **Customer Value Management (CVM)** team meet the CEO's objective: **grow the subscription base this financial year.**

The project turns ~10,000 raw viewing sessions into an interactive Excel dashboard and a 20-minute executive presentation that answers the brief and recommends where to focus to grow users and consumption.

---

## 📋 The brief

> BrightTV's CEO wants to grow the subscription base this financial year and has asked for insights to assist the CVM team. The dataset contains BrightTV user profiles and viewer transactions.

The presentation addresses four questions:

1. **User & usage trends** — what do viewing patterns look like?
2. **Factors that influence consumption** — what drives viewing up or down?
3. **Content for low-consumption days** — what to schedule to lift the quiet days?
4. **Initiatives to grow the user base** — how to acquire and retain subscribers?

**Assignment notes applied**
- Timestamps supplied in **UTC** are converted to **SA Standard Time (SAST, UTC+2)** before any time-of-day or day-of-week analysis.
- **Consumption is measured per session** — one record = one session.
- Additional derived fields (daypart, day-of-week, session-length bands) are added to support the analysis.

---

## 📊 Overview

| | |
|---|---|
| **Viewing sessions** | 10,000 |
| **Unique viewers** | 4,080 |
| **Channels tracked** | 19 |
| **Total viewing time** | ~1,523 hours |
| **Avg / median session** | 9.1 min / 1.8 min |
| **Time basis** | SAST (converted from UTC) |

---

## 📁 Repository structure

```
.
├── data/
│   └── BrightTV_dataset.xlsx        # Raw user profiles + viewer transactions
├── dashboard/
│   └── BrightTV_Dashboard.xlsx      # Interactive dashboard (Dashboard · Pivots · Data)
├── presentation/
│   └── BrightTV_Viewership_Review.pptx   # 20-min executive deck (+ PDF export)
└── README.md
```

> File names are indicative — adjust to match your repo.

---

## 🧱 Deliverables

### 1. Excel dashboard — `BrightTV_Dashboard.xlsx`
A three-sheet workbook that recalculates end-to-end:
- **Dashboard** — KPI cards and six charts (monthly trend, top channels, dayparts, hour-of-day, day-of-week, province).
- **Pivots** — pivot-style summary tables driven by live `COUNTIFS` / `SUMIFS` / `AVERAGEIFS` formulas; change the data and every chart updates.
- **Data** — the raw sessions with derived SAST time fields.

### 2. Executive presentation — `BrightTV_Viewership_Review`
A broadcast-themed deck taking leadership from headline numbers through the four brief questions to recommendations and a 90-day roadmap for the CVM team.

---

## 🔎 Findings — mapped to the brief

### 1 · User & usage trends
- Viewing **grew strongly across the period** (recorded sessions up ~119% month on month). *Read with care:* part of this likely reflects wider data capture over time — validate against subscriber/billing records before claiming organic growth.
- **Sport & music drive the schedule** — the top two channels hold ~48% of all viewing hours; 9 of 19 channels drew under 50 hours (a long tail).
- Consumption concentrates in a **daytime plateau (10:00–18:00 SAST)** and fades through the evening.
- **Weekend and midweek peak; Monday is the quietest day.**
- Audience is **concentrated in Gauteng + Western Cape (~55%)** and the **25–44 age group**.

### 2 · Factors that influence consumption
Consumption rises and falls with:
- **Time of day** — strong daytime plateau, soft prime time.
- **Day of week** — Wed–Sat high, Monday low.
- **Content type / channel** — live sport and music pull the most hours.
- **Region & age** — heavily skewed to Gauteng and 25–44.
- **Session engagement** — most sessions are very short (median 1.8 min; 60.6% end within 5 minutes), so content that holds attention compounds consumption.

### 3 · Content for low-consumption days
Lift the quiet windows — **Mondays, and the evening/night dayparts**:
- Anchor **Monday-evening appointment viewing** with a flagship series premiere or a recurring marquee slot.
- Schedule **live sport & music tentpoles** (the proven consumption drivers) into the softest evenings rather than letting them cluster in already-busy dayparts.
- Use **cross-promotion** from high-traffic afternoon viewing to trail evening/Monday content.

### 4 · Initiatives to grow the user base
For the CVM team:
- **Program to the peaks** — concentrate marquee content and campaigns in the 10:00–18:00 plateau and the Wed–Sat window.
- **Rebuild prime time** — test stronger 18:00–21:00 line-ups to capture and retain evening audiences.
- **Close the engagement gap** — stronger openings, better on-screen guide/recommendations, and fewer zero-duration tune-ins to reduce churn.
- **Grow beyond the core** — defend Gauteng / 25–44 while targeting under-served provinces and younger/older segments for acquisition.
- **Manage the channel tail** — double down on sport & music; review low-contribution channels.
- **Fix the measurement** — clean demographic and duration capture so CVM targeting can be trusted (see caveats).

---

## ⚠️ Data-quality caveats

The behavioural data is solid; the demographic fields need caution before targeting decisions:
- Gender is ~88% "Male" — implausibly skewed as recorded.
- ~10% of records miss race or province; 260 ages logged as 0 and a few over 100.
- 855 zero-duration sessions inflate session counts.

Fix audience-data capture **before** over-indexing on demographic targeting.

---

## 🛠️ Tools & methods

- **Python (pandas, openpyxl)** — data cleaning, UTC→SAST conversion, aggregation and figure generation.
- **Microsoft Excel** — pivot-style summary tables, formula-driven charts, dashboard layout.
- **Method** — clean & convert timestamps → derive daypart / day-of-week / session bands → aggregate by channel, time and demographic → visualise → executive narrative mapped to the brief.

---

## 🚀 How to use

1. Open `dashboard/BrightTV_Dashboard.xlsx` in Excel.
2. The **Dashboard** sheet is the summary view; **Pivots** holds the live tables behind each chart.
3. To refresh with new data, replace the rows on the **Data** sheet — formulas and charts update automatically.
4. Open the presentation for the narrated findings and recommendations.

---

## 📌 Notes

- All times are **SAST (UTC+2)**; consumption is counted **per session**.
- Trends are directional; validate against official subscriber/billing records before operational decisions.

---

*Author: Njabulo Zwane*
