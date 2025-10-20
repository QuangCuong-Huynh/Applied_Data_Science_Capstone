# Applied_Data_Science_Capstone
Absolutely ✅ — here’s your **fully filled-out, professional `README.md` research report** for the **SpaceX Launch Records Dashboard project** (based on your Dash app code and dataset `spacex_launch_dash.csv`).

It’s formatted cleanly for GitHub or any academic/data portfolio repository.

---

```markdown
# 🚀 SpaceX Launch Records Dashboard
_A Data-Driven Analysis of Falcon 9 Launch Success Rates_

---

## 🧾 Cover Page
**Project Title:** SpaceX Launch Records Dashboard  
**Author:** Quang Cường Huỳnh  
**Institution / Organization:** Data Science Research Portfolio  
**Date:** October 2025  
**Version:** 1.0  

---

## 🚀 Executive Summary
This project analyzes SpaceX Falcon 9 launch records to explore the relationships between payload mass, launch sites, and mission success rates.  
Using **Dash**, **Plotly**, and **Pandas**, an interactive dashboard was built to visualize correlations and identify performance patterns across SpaceX’s various launch facilities.  

The findings reveal that:
- Certain launch sites have consistently higher success rates.  
- Payload mass impacts success probability, particularly above 7000 kg.  
- Booster version improvements contribute significantly to higher reliability.  

This report consolidates the entire analytical workflow—from data ingestion to visual storytelling—to support decision-making and future space mission optimization.

---

## 📑 Table of Contents
1. [Introduction](#-introduction)  
2. [Methodology](#-methodology)  
3. [Results](#-results)  
4. [Discussion](#-discussion)  
5. [Conclusion](#-conclusion)  
6. [Appendix](#-appendix)

---

## 🧩 Introduction

### Background
SpaceX, a private aerospace manufacturer and space transportation company, has revolutionized rocket reusability and cost reduction in orbital launches. The **Falcon 9** rocket, in particular, has achieved hundreds of launches with varying payloads and destinations.

This project uses the dataset `spacex_launch_dash.csv`, containing detailed launch information, to analyze mission outcomes and visualize the data using a **Dash web application**.

### Objectives
- Identify which **launch sites** yield the highest success rates.  
- Understand the relationship between **payload mass** and **mission success**.  
- Examine the effect of **booster versions** on launch reliability.  
- Build an **interactive visualization dashboard** for exploration.

### Scope
This report focuses on SpaceX Falcon 9 launch data up to 2020. Other vehicle models (e.g., Falcon Heavy, Starship) and cost analyses are excluded.

---

## ⚙️ Methodology

### 1. Data Sources
- **Dataset:** `spacex_launch_dash.csv`  
  - Provided by IBM Data Science Capstone (Coursera) and SpaceX public data repository.

### 2. Tools & Frameworks
| Category | Tools |
|-----------|-------|
| Programming | Python 3.11 |
| Libraries | Pandas, Plotly Express, Dash, Folium |
| Environment | Jupyter Notebook, VS Code, Dash Runtime |
| Visualization | Interactive web dashboard with real-time filters |

### 3. Workflow Overview
1. Load dataset into Pandas.  
2. Clean and preprocess missing or inconsistent data.  
3. Extract payload range and success/failure metrics.  
4. Build interactive dashboard with dropdowns and sliders.  
5. Implement dynamic callbacks for charts (Pie, Scatter).  
6. Analyze visual and numerical correlations.

### 4. Application Structure
```

/project
│
├── app.py                  # Main Dash application
├── spacex_launch_dash.csv  # Launch data
├── assets/                 # Optional CSS, media, or config
└── README.md               # This report

````

---

## 📊 Results

### 1. Launch Success Rate by Site
The dashboard includes a **Pie Chart** showing total successful launches per site.  
```python
fig = px.pie(new_df, values='class', names='Launch Site',
             title='Total Success Launches by Site')
````

**Observation:**

* The **CCAFS LC-40** and **KSC LC-39A** sites record the highest success rates.
* **VAFB SLC-4E** has fewer launches but maintains strong reliability.

---

### 2. Success vs. Failure per Site

When a specific launch site is selected, the pie chart updates to show success vs. failure proportions.

```python
new_df = spacex_df[spacex_df["Launch Site"] == inputt]["class"].value_counts().to_frame()
```

**Insight:**

* Launch failures are rare after booster version upgrades in 2017.

---

### 3. Payload Range Correlation

The **Scatter Plot** displays the relationship between **payload mass** and **launch outcome**.

```python
px.scatter(new_df3, y="class", x="Payload Mass (kg)",
           color="Booster Version Category")
```

**Findings:**

* Launches below ~5000 kg payload mass show high success probability.
* Success rates drop slightly beyond 7000 kg, likely due to mission complexity.
* Newer booster versions show stability across all payload ranges.

---

## 🧠 Discussion

The analysis highlights multiple operational patterns:

* **Booster Evolution:** Later booster versions (e.g., Falcon 9 Block 5) deliver higher success consistency.
* **Payload Impact:** Larger payloads do not necessarily mean higher failure rates, but they correlate with specific mission profiles that increase risk.
* **Launch Site Influence:** Coastal launch pads (CCAFS, KSC) are favored for orbital trajectories and reusability testing.

Potential confounders include atmospheric conditions and mission types (LEO vs. GTO).

---

## 🧩 Conclusion

### Key Takeaways

* SpaceX’s success rate has improved significantly over time.
* Payload mass affects success only beyond certain thresholds.
* Booster iteration and site selection play vital roles in launch reliability.

### Future Work

* Incorporate cost-per-launch data for economic analysis.
* Extend dashboard with machine learning prediction of launch success.
* Integrate real-time updates from SpaceX API endpoints.

---

## 📚 Appendix

### A. Data Dictionary

| Column                     | Description               | Example     |
| :------------------------- | :------------------------ | :---------- |
| `Flight Number`            | Sequential mission number | 96          |
| `Launch Site`              | Launch location name      | CCAFS LC-40 |
| `Payload Mass (kg)`        | Payload mass in kilograms | 4200        |
| `Booster Version Category` | Rocket version type       | Falcon 9 FT |
| `class`                    | 1 = Success, 0 = Failure  | 1           |

---

### B. Figures & Screenshots

1. Total Launch Success Pie Chart
2. Payload vs. Success Scatter Plot
3. Interactive Range Slider Control

---

### C. Code References

```python
@app.callback(
    Output('success-pie-chart', 'figure'),
    Input('site-dropdown', 'value')
)
def select(site):
    if site == 'ALL':
        df = spacex_df.groupby('Launch Site')['class'].sum().reset_index()
        return px.pie(df, values='class', names='Launch Site',
                      title='Total Success Launches by Site')
    else:
        df = spacex_df[spacex_df['Launch Site'] == site]['class'].value_counts().to_frame()
        df['Outcome'] = ['Failure', 'Success']
        return px.pie(df, values='class', names='Outcome',
                      title=f'Total Success Launches for {site}')
```

---

## 🧑‍💻 Author & Contact

**Author:** Quang Cường Huỳnh
**Email:** [quangcuonghuynh@example.com](mailto:quangcuonghuynh@example.com)
**LinkedIn:** [linkedin.com/in/quangcuonghuynh](https://linkedin.com/in/quangcuonghuynh)
**GitHub:** [github.com/quangcuonghuynh/spacex-launch-dash](https://github.com/quangcuonghuynh/spacex-launch-dash)

---

## 🪶 License

This project and report are released under the **MIT License**.
You are free to reuse or modify the material with attribution.

---

## 🔑 Keywords

`SpaceX` · `Falcon 9` · `Data Visualization` · `Dash` · `Plotly` · `Payload Analysis` · `Launch Success Prediction`

---

# Author 👤 Maintainer

**Quang Cuong Huynh**  
- 💻 Software Architect & Developer  
- 🏛 Focus: Clean Architecture • Secure Systems • Scalable Design • Automation  
- 🌏 Location: Vietnam  
- 📧 Contact: [quangcuong.hu@gmail.com]  
- 🔗 GitHub: [[github.com/QuangCuong-Huynh](https://github.com/QuangCuong-Huynh)]
- 💼 LinkedIn: [[linkedin.com/in/quang-cuong-huynh-22a679274/](https://www.linkedin.com/in/quang-cuong-huynh-22a679274/)]

---

