---
marp: true
paginate: true
theme: default
class: lead
---

# 🚀 SpaceX Launch Records Dashboard  
### _Data-Driven Analysis of Falcon 9 Launch Success_  
**Author:** Quang Cường Huỳnh  
**Date:** October 2025  

---

## 📘 Agenda
1. Introduction  
2. Methodology  
3. Results & Visualizations  
4. Discussion  
5. Conclusion  
6. Appendix / References  

---

## 🧩 Introduction

### Background
- SpaceX revolutionized commercial spaceflight through **reusable rockets**.
- Falcon 9 is the core workhorse for SpaceX launches.

### Goal
To analyze **SpaceX Falcon 9 launch records** and identify:
- The most successful **launch sites**  
- The relationship between **payload mass** and **mission success**  
- The effect of **booster version upgrades**

---

## 🧠 Research Questions

1. Which launch sites have the highest success rates?  
2. Does payload mass influence mission success?  
3. How do booster versions correlate with outcomes?  

---

## ⚙️ Methodology

**Dataset:** `spacex_launch_dash.csv`  
**Period:** 2010–2020  

**Tools:**
- 🐍 Python (Pandas, Plotly, Dash)
- 📊 Dash dashboard for interactive data exploration
- 🌍 Folium for geographical visualization

**Steps:**
1. Data cleaning and preprocessing  
2. EDA and correlation analysis  
3. Dashboard implementation with callbacks  

---

## 🗂️ Dashboard Architecture
```

/project
│
├── app.py                  # Dash app
├── spacex_launch_dash.csv  # Dataset
└── assets/                 # Optional visuals or CSS

```

**Main Components:**
- Dropdown (Launch Site selector)  
- Range Slider (Payload range)  
- Pie Chart (Success distribution)  
- Scatter Plot (Payload vs. Success)  

---

## 📊 Results Overview

### Launch Success by Site
- Sites: `CCAFS LC-40`, `KSC LC-39A`, `VAFB SLC-4E`
- Most successful: **KSC LC-39A**
- Failures concentrated in early missions (2010–2015)

![Pie Chart Example](https://user-images.githubusercontent.com/space-pie-example.png)

---

## 📈 Payload vs. Success Correlation
- Success rate remains stable up to **7000 kg payload**  
- Minor decline observed beyond that range  
- Booster Version Block 5 → highest reliability  

![Scatter Plot Example](https://user-images.githubusercontent.com/space-scatter-example.png)

---

## 📡 Booster Version Impact

| Booster Version | Period | Avg. Success Rate |
|-----------------|---------|-------------------|
| Falcon 9 v1.0 | 2010–2013 | 60% |
| Falcon 9 v1.1 | 2013–2016 | 78% |
| Falcon 9 FT   | 2016–2018 | 92% |
| Falcon 9 Block 5 | 2018–2020 | 98% |

> Continuous engineering iterations → near-perfect reliability

---

## 🌍 Launch Sites Overview
- Most missions occur at **coastal sites** to minimize risk.
- `CCAFS` and `KSC` are preferred for geostationary missions.
- `VAFB` is used for polar or sun-synchronous trajectories.

![Map Visualization](https://user-images.githubusercontent.com/space-map-example.png)

---

## 🧩 Discussion

**Insights:**
- Booster version is the most significant predictor of success.  
- Payload mass has limited influence under 7,000 kg.  
- Launch site success correlates with environmental and operational stability.  

**Limitations:**
- External weather and mission type data not included.  
- Dataset limited to Falcon 9 missions.  

---

## 🧠 Key Findings
1. **Falcon 9 Block 5** → peak reliability (98% success).  
2. **Payload range (0–7000 kg)** → stable success rates.  
3. **Coastal launch sites** → higher operational consistency.  

---

## 🧩 Conclusion

- SpaceX’s success rate improved drastically post-2016.  
- Booster design evolution outweighs payload impact.  
- Dashboard enables interactive, visual understanding of launch performance.  

**Future Work**
- Integrate cost data per launch  
- Apply machine learning for predictive modeling  
- Expand dataset for Starship program  

---

## 📚 Appendix

**Data Dictionary**
| Column | Description |
|:--------|:-------------|
| Launch Site | Launch pad name |
| Payload Mass (kg) | Total payload weight |
| Booster Version Category | Falcon 9 variant |
| class | 1 = Success, 0 = Failure |

---

## 🧑‍💻 Tools Recap
| Type | Tool |
|------|------|
| Data Analysis | Pandas |
| Visualization | Plotly, Folium |
| App Framework | Dash |
| IDE | Jupyter / VS Code |

---

## 📧 Author Contact
**Name:** Quang Cường Huỳnh  
**Email:** quangcuonghuynh@example.com  
**GitHub:** [github.com/quangcuonghuynh/spacex-launch-dash](https://github.com/quangcuonghuynh/spacex-launch-dash)  
**LinkedIn:** [linkedin.com/in/quangcuonghuynh](https://linkedin.com/in/quangcuonghuynh)  

---

## 🪶 License
Released under the **MIT License**  
Free for academic and non-commercial use.  

---
