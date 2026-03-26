# Marketing-Campaign-Uplift-Segment-Prioritisation
# 📊 Did the Campaign Actually Work?
### A Full-Stack Marketing Analysis — from Raw Data to Uplift Modelling

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10-blue?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Jupyter-Notebook-orange?style=for-the-badge&logo=jupyter&logoColor=white"/>
  <img src="https://img.shields.io/badge/scikit--learn-ML-green?style=for-the-badge&logo=scikit-learn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge"/>
</p>

---

## 🧩 The Problem

A company runs a marketing campaign. It costs money. The results come in.

**But did the campaign *cause* the conversions — or would those customers have bought anyway?**

That's the question this project answers. Using a dataset of **2,212 customers**, I go beyond a simple "did it work?" to ask: *who should we target next time, and why?*

---

## 🗺️ The Journey

```
Raw Data  →  Clean  →  Explore  →  A/B Test  →  Segment  →  Predict  →  Uplift
```

| Step | What I Did |
|------|-----------|
| 🧹 **Data Cleaning** | Fixed missing values, removed 4 outliers (birth years from 1893–1900, income of 666,666) |
| 🔧 **Feature Engineering** | Compressed 6 spending columns → `Total_Spending`, 3 channel columns → `Total_Purchases` |
| 🧪 **A/B Test** | Compared conversion rates between campaign recipients and control group |
| 📐 **Statistical Testing** | Chi-squared test to confirm results aren't due to chance |
| 🔍 **Segmentation** | Broke down performance by age group × income level to find the best-responding segments |
| 🤖 **Baseline ML Model** | Logistic Regression to predict individual conversion probability (ROC-AUC: 0.72) |
| 🎯 **Uplift Model** | Two-model approach to find customers who convert *because* of the campaign |

---

## 📈 Key Results

### The Campaign Worked — Dramatically

> Customers who received the campaign converted at **55.6%**.  
> The control group converted at **12.3%**.  
> That's a **4.5× lift** — and statistically, it's not a fluke (p ≈ 10⁻⁴³).

```
Control group   ████░░░░░░░░░░░░░░░░  12.3%
Treated group   █████████████████████  55.6%
```

---

### But Not All Customers Are Equal

| Segment | Without Campaign | With Campaign | Uplift |
|---------|-----------------|---------------|--------|
| Middle-age, Low income | 13.8% | 100% | **+86.2%** |
| Middle-age, Medium income | 9.1% | 75.0% | **+65.9%** |
| Middle-age, High income | 16.1% | 66.1% | +50.0% |
| Senior, Medium income | 10.4% | 42.9% | +32.5% |
| Senior, High income | 15.7% | 45.9% | +30.2% |

> 💡 **Middle-age customers with low/medium income are the golden segment.**  
> Without the campaign, they rarely convert. With it, almost all of them do.  
> These are the people who *need* to be reached — not the ones who'd buy anyway.

---

### The Uplift Model: Targeting Smarter

The baseline model tells you *who will convert*.  
The uplift model tells you *who will convert because of you*.

By training separate models on treated vs. control customers, I calculate each customer's individual uplift score — the expected increase in conversion probability from receiving the campaign.

**Result:** Targeting the **top 10%** by uplift score delivers a conversion rate of **27.3%** vs. **17.4%** overall — a **1.6× improvement in targeting efficiency**.

In practice: same budget, better ROI, less wasted spend.

---

## 🛠️ Tech Stack

```python
pandas       # data wrangling
numpy        # numerical ops
scipy        # chi-squared significance test
scikit-learn # logistic regression, train/test split, scaling, metrics
matplotlib   # visualisations
seaborn      # heatmaps
```

---

## 📁 Project Structure

```
marketing-campaign-analysis/
│
├── Marketing_Campaign_Analysis.ipynb   # Full analysis notebook
├── marketing_campaign.csv              # Dataset
├── requirements.txt                    # Python dependencies
└── README.md                           # You are here
```

---

## 🚀 Run It Yourself

**1. Clone the repo**
```bash
git clone https://github.com/YOUR_USERNAME/marketing-campaign-analysis.git
cd marketing-campaign-analysis
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

**3. Launch the notebook**
```bash
jupyter notebook Marketing_Campaign_Analysis.ipynb
```

> The notebook is self-contained — just run the cells top to bottom.

---

## 📊 Dataset

[Marketing Campaign Dataset](https://www.kaggle.com/datasets/rodsaldanha/arketing-campaign) — Kaggle

2,240 customers with:
- **Demographics** — age, education, marital status, income, household size
- **Spending history** — across 6 product categories over 2 years
- **Purchase behaviour** — web, catalog, and in-store
- **Campaign history** — responses to 5 previous campaigns + most recent campaign

---



## 👤 Author

Built by **[Pon Hariharan]** — feel free to connect on [LinkedIn](www.linkedin.com/in/pon-hariharan) or explore more projects on [GitHub](https://github.com/PonHariharan77).

---

<p align="center">
  <i>If this project was useful or interesting, a ⭐ is always appreciated!</i>
</p>
