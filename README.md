# 🥗 Bellabeat Data Analysis Case Study

## 🎯 1. Ask: Business Task
Analyze smart device usage data from non-Bellabeat consumers to identify behavioral trends in activity, sleep, and wellness. These insights will guide Bellabeat's marketing strategy and unlock new growth opportunities.

**Stakeholders:** Urška Sršen (CCO), Sando Mur (Executive Team), Bellabeat Marketing Analytics Team.

---

## 🛠️ 2. Process: Tools & Data
* **Tools:** **Google Sheets** (Data Cleaning & Auditing) and **Tableau** (Data Visualization).
* **Data Source:** FitBit Fitness Tracker Data (CC0: Public Domain) via Kaggle.
* **Cleaning Highlights:** * Validated 33 unique User IDs across 18 CSV files.
    * Identified and quarantined "Non-Wear" records (0 steps/1,440 sedentary minutes).
    * Merged activity and sleep datasets using a unique Concatenated Key (Id + Date).

---

## 🔍 3. Analyze: Key Findings

### **The Sleep-Activity Paradox**
The data reveals a surprising "Sweet Spot" for health. **Lightly Active** users achieved the highest sleep efficiency (**95%**), while **Very Active** users (12,000+ steps) saw efficiency drop to **81-84%**. Intensity without recovery appears counterproductive to sleep quality.

### **The Weekly Rhythm**
* **Peak Days:** Users reach peak steps on **Tuesdays (8,949)** and peak intensity on **Saturdays**.
* **The Slump:** Activity drops significantly on **Sundays**, representing a critical window for user re-engagement.

### **User Personas**
* **57%** of the community falls into the "Moderate" category (Lightly to Fairly Active).
* **21%** remain **Sedentary**, representing the largest growth opportunity for behavior-change marketing.

---

## 📊 4. Share: Visualization
**[Explore the Interactive Dashboard: Bellabeat Insights](https://public.tableau.com/app/profile/jerome.haynes/viz/Bellabeat_Smart_Device_Analysis/BellabeatInsights)**

![Bellabeat Dashboard](visualizations/Bellabeat_viz.png)

---

## 💡 5. Act: Top 3 Recommendations

### **1. Market "Balanced Wellness"**
Position the **Leaf** and **Time** trackers as tools for "Optimal Recovery." Market to women that moderate movement is the secret to peak sleep quality. Use the app to detect prolonged late-night activity and suggest a "Smart Wind-Down."

### **2. Strategic "Power Day" Triggers**
Capitalize on natural activity spikes. Send **"Prepare for your Peak"** notifications on Monday nights and **"Keep Moving"** nudges on Sunday mornings to bridge the weekend activity gap.

### **3. Gamify "Predictive Burn"**
Leverage the linear correlation between steps and calories. Introduce a feature that tells users: *"Add a 10-minute walk today to burn an extra 80 calories,"* making fitness goals feel attainable and scientifically backed.

---

## 📂 Repository Structure
* `data/data_raw`: Original Kaggle datasets.
* `data/data_process`: Cleaned CSVs exported from Google Sheets.
* `visualizations`: Dashboard screenshots.
* `Bellabeat_Full_Report.pdf`: The complete technical documentation.
